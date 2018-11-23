When RabbitMQ quits or crashes it will forget the queues and messages unless you tell it not to. 

Two things are required to make sure that messages aren't lost: 
**we need to mark both the queue and messages as durable**.

First, we need to make sure that RabbitMQ will never lose our queue. 
In order to do so, we need to declare it as durable:

```
channel.QueueDeclare(queue: "hello",
                     durable: true,
                     exclusive: false,
                     autoDelete: false,
                     arguments: null);
```

Although this command is correct by itself, **it won't work in our present setup**. That's because we've already defined a queue called hello which is not durable. RabbitMQ **doesn't allow you to redefine an existing queue with different parameters and will return an error to any program that tries to do that**. But there is a quick workaround - let's declare a queue with different name, for example task_queue:

```
channel.QueueDeclare(queue: "task_queue",
                     durable: true,
                     exclusive: false,
                     autoDelete: false,
                     arguments: null);

```
This **QueueDeclare change needs to be applied to both the producer and consumer code**.

At this point we're sure that the `task_queue` queue **won't be lost** even if RabbitMQ restarts. Now we need to mark our messages as **persistent**- by setting IBasicProperties.SetPersistent to true.

```
var properties = channel.CreateBasicProperties();
properties.Persistent = true;
```

### Note on message persistence
Marking messages as **persistent doesn't fully guarantee that a message won't be lost**. Although it tells RabbitMQ to save the message to disk, there is still a **short time window when RabbitMQ has accepted a message and hasn't saved it yet**. Also, RabbitMQ doesn't do fsync(2) for every message -- it may be just saved to cache and not really written to the disk. The persistence guarantees aren't strong, but it's more than enough for our simple task queue. If you need a stronger guarantee then you can use **publisher confirms**.

