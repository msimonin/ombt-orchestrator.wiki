Oslo messaging / RabbitMQ
==========================

> TODO

General informations gathered by running the framework.

RabbitMQ Resources
------------------

Exchanges
~~~~~~~~~

.. code-block:: none

  #exchanges = 1 + #topics + #clients

(we omit the default exchanges created by rabbitmq).

- `1`: 1 topic exchange for anycast/unicast communication (routing key is used to differentiate between topics)
```
topic exchange
             |---- topic-0 (anycast on topic-0)
             |---- topic-1
             |---- ....
             |---- topic-n
             |
             |---- topic-0-server-0 (unicast for server-0 in topic-0)
             |---- topic-0-server-1 
```

* `#topics`: #topics fanout exchanges used for broadcasting in a topic group (as many queues as servers in the topic groups is bound to this exchange)

* `#clients`: #clients direct exchanges used for the replies.


Queues
~~~~~~

.. code-block:: none

  #queues = f(#topics, #servers, #clients)
