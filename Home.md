***
1. https://www.rabbitmq.com/tutorials/tutorial-two-dotnet.html
***
localhost
  * http://localhost:15672/#/
***
### Start RabbitMQ Server - Powershell
```
RabbitMQ-Start.ps1
$ Set-ExecutionPolicy RemoteSigned
```
```
cd "C:\Program Files\RabbitMQ Server\rabbitmq_server-3.7.8\sbin"
Start-Process "rabbitmq-server" "—start"
Start-Process "chrome" "http://localhost:15672/#/"
```
```
$ get-service | Where-Object {$_.Name.Contains("Rabbit")} | format-list

Name                : RabbitMQ
DisplayName         : RabbitMQ
```
```
$ restart-service RabbitMQ
```
***
https://www.rabbitmq.com/tutorials/tutorial-three-dotnet.html
1. **A producer** is a user application that **sends** messages.
1. **A queue** is a **buffer that stores** messages.
1. **A consumer** is a user application that **receives** messages.

***
**Queue** is like your destination in New York city  
**Exchange** is like JFK airport  
**Bindings** are routes from JFK to your destination. There can be zero or many ways to reach it  
***
RabbitMQ is a **message broker**: it accepts and forwards messages. You can think about it as a **post office**: when you put the mail that you want posting in a post box, you can be sure that Mr. or Ms. Mailperson will eventually deliver the mail to your recipient. In this analogy, **RabbitMQ is a post box, a post office and a postman**.
***
The core idea in the messaging model in RabbitMQ is that the **producer never sends any messages directly to a queue**. Actually, quite often the producer doesn't even know if a message will be delivered to any queue at all.
Instead, the **producer can only send messages to an exchange**. 
An exchange is a very simple thing. On one side it receives messages from producers and the other side it pushes them to queues. The exchange must know exactly what to do with a message it receives. Should it be appended to a particular queue? 
Should it be appended to many queues? Or should it get discarded. The rules for that are defined by the exchange type.
***
**The default exchange is implicitly bound to every queue**, with a **routing key** equal to the queue name. It is not possible to explicitly bind to, or unbind from the default exchange. It also cannot be deleted.
***
Two things are required to make sure that messages aren't lost: **we need to mark both the queue and messages as durable**.
***
### Default exchange
The default exchange is implicitly bound to every queue, **with a routing key equal to the queue name**. 

It is not possible to explicitly bind to, or unbind from the default exchange. **It also cannot be deleted**.

![](https://res.cloudinary.com/foodception/image/upload/v1539282520/Ggg.Github/Ggg.RabbitMQ/Capture.png)

***
### Queue hello in virtual host /
![](https://res.cloudinary.com/foodception/image/upload/v1539282752/Ggg.Github/Ggg.RabbitMQ/Capture_2.png)
***
### Message acknowledgment
If a consumer dies (its channel is closed, connection is closed, or TCP connection is lost) without sending an ack, RabbitMQ will understand that a message wasn't processed fully and will re-queue it. If there are other consumers online at the same time, it will then quickly redeliver it to another consumer. That way you can be sure that no message is lost, even if the workers occasionally die.
***
### Forgotten acknowledgment
It's a **common mistake to miss the BasicAck**. It's an easy error, but the consequences are **serious**. Messages will be redelivered when your client quits (which may look like random redelivery), but RabbitMQ will **eat more and more memory** as it won't be able to release any unacked messages.

In order to debug this kind of mistake you can use rabbitmqctl to print the messages_unacknowledged field:  
`$ sudo rabbitmqctl list_queues name messages_ready messages_unacknowledged`

On Windows, drop the sudo:  
`$ rabbitmqctl.bat list_queues name messages_ready messages_unacknowledged`
***