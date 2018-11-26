* https://www.rabbitmq.com/tutorials/amqp-concepts.html#what-is-amqp

AMQP 0-9-1 (**Advanced Message Queuing Protocol**) is a messaging protocol that enables conforming client applications to communicate with conforming messaging middleware brokers.

**AMQP connections are typically long-lived**. AMQP is an application level protocol that uses TCP for reliable delivery. AMQP connections use authentication and can be protected using TLS (SSL). When an application no longer needs to be connected to an AMQP broker, it should gracefully close the AMQP connection instead of abruptly closing the underlying TCP connection.

* https://en.wikipedia.org/wiki/Transmission_Control_Protocol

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

### Rejecting Messages
When a consumer application receives a message, processing of that message may or may not succeed. An application can indicate to the broker that message processing has failed (or cannot be accomplished at the time) by rejecting a message. When rejecting a message, an application can ask the broker to discard or requeue it. When there is only one consumer on a queue, **make sure you do not create infinite message delivery loops by rejecting and requeueing a message from the same consumer over and over again**.

### Negative Acknowledgements
Messages are rejected with the **basic.reject** AMQP method. There is one limitation that basic.reject has: **there is no way to reject multiple messages as you can do with acknowledgements**. However, if you are using RabbitMQ, then there is a solution. RabbitMQ provides an AMQP 0-9-1 extension known as negative acknowledgements or nacks. For more information, please refer to the the help page. 

* https://www.rabbitmq.com/nack.html

Having acknowledgements built into the protocol helps developers to build more robust software.

### AMQP 0-9-1 Methods

It includes the following operations:

1. exchange.declare
1. exchange.declare-ok
1. exchange.delete
1. exchange.delete-ok

### Virtual Hosts
* https://www.rabbitmq.com/tutorials/amqp-concepts.html#amqp-vhosts

To make it possible for a single broker to host multiple isolated "environments" (groups of users, exchanges, queues and so on), AMQP includes the concept of virtual hosts (vhosts). They are similar to virtual hosts used by many popular Web servers and provide completely isolated environments in which AMQP entities live. AMQP clients specify what vhosts they want to use during AMQP connection negotiation.
