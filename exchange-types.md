* https://www.rabbitmq.com/tutorials/tutorial-three-dotnet.html

There are a few exchange types available: **direct, topic, headers and fanout**.

In the .NET client, when we supply no parameters to QueueDeclare() we create a non-durable, exclusive, autodelete queue with a generated name:

```
var queueName = channel.QueueDeclare().QueueName;
```

### Fanout
The fanout exchange is very simple. As you can probably guess from the name, **it just broadcasts all the messages it receives to all the queues it knows**. And that's exactly what we need for our logger.

### Direct 
* https://www.rabbitmq.com/tutorials/tutorial-four-dotnet.html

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

