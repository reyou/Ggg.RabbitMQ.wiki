* https://www.rabbitmq.com/tutorials/tutorial-three-dotnet.html

There are a few exchange types available: **direct, topic, headers and fanout**.

In the .NET client, when we supply no parameters to QueueDeclare() we create a non-durable, exclusive, autodelete queue with a generated name:

```
var queueName = channel.QueueDeclare().QueueName;
```

### fanout
The fanout exchange is very simple. As you can probably guess from the name, **it just broadcasts all the messages it receives to all the queues it knows**. And that's exactly what we need for our logger.

