* https://www.rabbitmq.com/tutorials/tutorial-six-dotnet.html

The AMQP 0-9-1 protocol pre defines a set of 14 properties that go with a message. **Most of the properties are rarely used**, with the exception of the following:

**Persistent**: : Marks a message as persistent (with a value of 2) or transient (any other value). Take a look at the second tutorial.  

**DeliveryMode**: those familiar with the protocol may choose to use this property instead of Persistent. They control the same thing with Persistent property.  

**ContentType**: Used to describe the mime-type of the encoding. For example for the often used **JSON** encoding it is a good practice to set this property to: **application/json**.  

**ReplyTo**: Commonly used to name a callback queue.  

**CorrelationId**: Useful to correlate **RPC** responses with requests.
