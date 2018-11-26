* https://www.rabbitmq.com/tutorials/tutorial-three-dotnet.html

There are a few exchange types available: 

1. direct
2. topic
3. headers 
4. fanout

In the .NET client, when we supply no parameters to QueueDeclare() we create a non-durable, exclusive, autodelete queue with a generated name:

```
var queueName = channel.QueueDeclare().QueueName;
```

## Default Exchange
* https://www.rabbitmq.com/tutorials/amqp-concepts.html#exchange-default

The default exchange is a direct exchange with no name (empty string) **pre-declared by the broker**. It has one special property that makes it very useful for simple applications: **every queue that is created is automatically bound to it with a routing key which is the same as the queue name**.

For example, when you declare a queue with the name of "**search-indexing-online**", the AMQP 0-9-1 broker will bind it to the default exchange using "**search-indexing-online**" as the routing key. Therefore, a message published to the default exchange with the routing key "**search-indexing-online**" will be routed to the queue "**search-indexing-online**". In other words, the default exchange makes it seem like it is possible to deliver messages directly to queues, even though **that is not technically what is happening**.

## Fanout exchange
The fanout exchange is very simple. As you can probably guess from the name, **it just broadcasts all the messages it receives to all the queues it knows**. And that's exactly what we need for our logger.

A fanout exchange routes messages to all of the queues that are bound to it and the **routing key is ignored**. If N queues are bound to a fanout exchange, when a new message is published to that exchange a copy of the message is delivered to all N queues. Fanout exchanges are **ideal for the broadcast** routing of messages.

Because a fanout exchange delivers a copy of a message to every queue bound to it, its **use cases** are quite similar:

1. Massively multiplayer online (MMO) games can use it for **leaderboard updates** or other global events
1. Sport news sites can use fanout exchanges for **distributing score updates** to mobile clients in near real-time
1. Distributed systems can broadcast various state and **configuration updates**
1. Group chats can distribute messages between participants using a fanout exchange (although AMQP does not have a built-in concept of presence, so **XMPP** may be a better choice)

* https://xmpp.org/

A fanout exchange can be represented graphically as follows: 
exchange delivering messages to three queues

![](https://www.rabbitmq.com/img/tutorials/intro/exchange-fanout.png)

## Direct exchange
* https://www.rabbitmq.com/tutorials/tutorial-four-dotnet.html

1. A **queue binds to the exchange** with a routing key K
1. When a new message with routing key R arrives at the direct exchange, 
the exchange routes it to the queue if K = R

Direct exchanges are **often used to distribute tasks between multiple workers** (instances of the same application) in a round robin manner. When doing so, it is important to understand that, in AMQP 0-9-1, **messages are load balanced between consumers and not between queues**.

A direct exchange can be represented graphically as follows: 
exchange delivering messages to  queues based on routing key

![](https://www.rabbitmq.com/img/tutorials/intro/exchange-direct.png)

Our logging system from the previous tutorial broadcasts all messages to all consumers. We want to extend that to allow filtering messages based on their severity. For example we may want the script which is writing log messages to the disk to only receive critical errors, and not waste disk space on warning or info log messages.

We were using a fanout exchange, which doesn't give us much flexibility - it's only capable of mindless broadcasting.

We will use a direct exchange instead. **The routing algorithm behind a direct exchange is simple - a message goes to the queues whose binding key exactly matches the routing key of the message**.

To illustrate that, consider the following setup:

![](https://www.rabbitmq.com/img/tutorials/direct-exchange.png)

In this setup, we can see the **direct exchange X with two queues bound to it**. The first queue is bound with binding key **orange**, and the second has two bindings, one with binding key **black** and the other one with **green**.

In such a setup a message published to the exchange with a routing key **orange will be routed to queue Q1**. Messages with a routing key of **black or green will go to Q2**. **All other** messages will be **discarded**.

#### Direct - Multiple bindings

It is perfectly legal to bind multiple queues with the same binding key. In our example we could add a binding between X and Q1 with binding key black. In that case, the direct exchange will behave like fanout and **will broadcast the message to all the matching queues**. A message with routing key black will be delivered to both Q1 and Q2.

![](https://www.rabbitmq.com/img/tutorials/direct-exchange-multiple.png)

Another Example:

![](https://www.rabbitmq.com/img/tutorials/python-four.png)

## Topic exchange

* https://www.rabbitmq.com/tutorials/tutorial-five-dotnet.html

Topic exchange is **powerful and can behave like other exchanges**.

When a queue is bound with "#" (hash) binding key - **it will receive all the messages**, regardless of the routing key - like in fanout exchange.

When special characters "*" (star) and "#" (hash) aren't used in bindings, the topic exchange **will behave just like a direct one**.

Messages sent to a topic exchange can't have an arbitrary routing_key - it must be a list of words, **delimited by dots**. The words can be anything, but usually they specify some features connected to the message. A few valid routing key examples: "**stock.usd.nyse**", "**nyse.vmw**", "**quick.orange.rabbit**". There can be as many words in the routing key as you like, up to the limit of 255 bytes.

The binding key must also be in the same form. The logic behind the topic exchange is similar to a direct one - **a message sent with a particular routing key will be delivered to all the queues that are bound with a matching binding key**. However there are two important special cases for binding keys:

`*` (star) can substitute for exactly one word.  
`#` (hash) can substitute for zero or more words.  
It's easiest to explain this in an example:

![](https://www.rabbitmq.com/img/tutorials/python-five.png)

In this example, we're going to send messages which all describe animals. The messages will be sent with a routing key that consists of three words (two dots). The first word in the routing key will describe **speed**, second a **colour** and third a **species**: "<speed>.<colour>.<species>".

We created three bindings: Q1 is bound with binding key "*.orange.*" and Q2 with "*.*.rabbit" and "lazy.#".

These bindings can be summarised as:

Q1 is interested in all the orange animals.  
Q2 wants to hear everything about rabbits, and everything about lazy animals.  

* A message with a routing key set to "**quick.orange.rabbit**" **will be delivered to both queues**. 
* Message "**lazy.orange.elephant**" also will go to both of them. 
* On the other hand "**quick.orange.fox**" will only go to the first queue, and "**lazy.brown.fox**" only to the second. 
* "**lazy.pink.rabbit**" will be delivered to the second queue only once, even though it matches two bindings. "**quick.brown.fox**" doesn't match any binding so it will be discarded.

What happens if we break our contract and send a message with one or four words, like "**orange**" or "**quick.orange.male.rabbit**"? Well, these messages won't match any bindings and **will be lost**.

On the other hand "**lazy.orange.male.rabbit**", even though it has four words, **will match the last binding** and will be delivered to the second queue.

![](https://i.imgur.com/yzu1z4r.png)

Example uses:

1. Distributing data relevant to **specific geographic location**, for example, points of sale
1. Background task processing done by **multiple workers**, each capable of handling specific set of tasks
1. **Stocks price updates** (and updates on other kinds of financial data)
1. **News updates that involve categorization** or tagging (for example, only for a particular sport or team)
1. Orchestration of services of different kinds in the cloud
1. **Distributed architecture/OS-specific software builds** or packaging where each builder can handle only one architecture or OS

### Headers Exchange

A headers exchange is **designed for routing on multiple attributes** that are more easily expressed as message headers than a routing key. **Headers exchanges ignore the routing key attribute**. Instead, the **attributes used for routing are taken from the headers attribute**. A message is considered matching if the value of the header equals the value specified upon binding.

It is possible to **bind a queue to a headers exchange using more than one header for matching**. In this case, the broker needs one more piece of information from the application developer, namely, should it consider messages with any of the headers matching, or all of them? This is what the "**x-match**" binding argument is for. When the "x-match" argument is set to "**any**", just one matching header value is sufficient. Alternatively, setting "x-match" to "**all**" mandates that all the values must match.

**Headers exchanges can be looked upon as "direct exchanges on steroids"**. Because they route based on header values, they can be used as direct exchanges where the routing key does not have to be a string; it could be an integer or a hash (dictionary) for example.


