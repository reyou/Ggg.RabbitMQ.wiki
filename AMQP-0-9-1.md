* https://www.rabbitmq.com/tutorials/amqp-concepts.html#what-is-amqp

AMQP 0-9-1 (**Advanced Message Queuing Protocol**) is a messaging protocol that enables conforming client applications to communicate with conforming messaging middleware brokers.

Since it is a **network protocol**, the publishers, consumers and the broker can all reside on different machines.

The AMQP 0-9-1 Model has the following view of the world: messages are published to exchanges, which are often compared to post offices or mailboxes. Exchanges then distribute message copies to queues using rules called bindings. Then AMQP brokers either deliver messages to consumers subscribed to queues, or consumers fetch/pull messages from queues on demand.

![](https://www.rabbitmq.com/img/tutorials/intro/hello-world-example-routing.png)

**Networks are unreliable and applications may fail to process messages** therefore the AMQP model has a notion of **message acknowledgements**: when a message is delivered to a consumer the consumer notifies the broker, either automatically or as soon as the application developer chooses to do so. When message acknowledgements are in use, a broker will only completely remove a message from a queue when it receives a notification for that message (or group of messages).

**Queues, exchanges and bindings** are collectively referred to as AMQP entities.

AMQP 0-9-1 brokers provide **four exchange types**:

![](https://i.imgur.com/s4kJrCh.png)

***
Consumer applications – applications that receive and process messages – may occasionally fail to process individual messages or will sometimes just crash. There is also the possibility of network issues causing problems. This raises a question: **when should the AMQP broker remove messages from queues**? The AMQP 0-9-1 specification proposes two choices:

1. After **broker sends a message to an application** (using either basic.deliver or basic.get-ok AMQP methods).
1. After **the application sends back an acknowledgement** (using basic.ack AMQP method).

