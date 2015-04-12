### RabbitMQ

RabbitMQ is message broker that implements AMQP (<http://en.wikipedia.org/wiki/Advanced_Message_Queuing_Protocol>) protocol that EnvayaSMS knows howto use. This way we can send SMS messages to mobile phones as soon as they reach GlogSMS, instead of waiting for next pool interval.

Install RabbitMQ with this command

`sudo apt install rabbitmq-server`

Enable management web interface

`sudo rabbitmq-plugins enable rabbitmq_management`

And restart RabbitMQ service

`sudo service restart rabbitmq-server`

Now you have functional RabbitMQ server. Web interface is on listening on http://[your server's IP]:15672/, username and password are **guest**. I would advice on changing guest password. You can do that by logging in to web management interface, the same interface where you need to add new user, and virtual host.

