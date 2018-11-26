* https://www.rabbitmq.com/tutorials/amqp-concepts.html#queues

Queues share some properties with exchanges, but also have some additional properties:

1. Name
1. Durable (the queue will survive a broker restart)
1. Exclusive (used by only one connection and the queue will be deleted when that connection closes)
1. Auto-delete (queue that has had at least one consumer is deleted when last consumer unsubscribes)
1. Arguments (optional; used by plugins and broker-specific features such as message TTL, queue length limit, etc)

**Before a queue can be used it has to be declared**. Declaring a queue will cause it to be created if it does not already exist. The declaration will have no effect if the queue does already exist and its attributes are the same as those in the declaration. When the existing queue attributes are not the same as those in the declaration a channel-level exception with code 406 (**PRECONDITION_FAILED**) will be raised.

Queue names starting with "**amq.**" are reserved for internal use by the broker. Attempts to declare a queue with a name that violates this rule will result in a channel-level exception with reply code 403 (**ACCESS_REFUSED**).

**Durability** of a queue does not make messages that are routed to that queue durable. If broker is taken down and then brought back up, durable queue will be re-declared during broker startup, however, **only persistent messages will be recovered**.

If AMQP message cannot be routed to any queue (for example, because there are no bindings for the exchange it was published to) it is either dropped or returned to the publisher, depending on message attributes the publisher has set.



