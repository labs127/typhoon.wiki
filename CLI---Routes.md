Used to list of all registered routes from all apps.

Command line :

```
python typhoon.py core:routes
```

example result :

```
+--------------------+--------+--------------+--------------+
| APPLICATION NAME   | PATH   | HANDLER      | ROUTE NAME   |
|--------------------+--------+--------------+--------------|
| HelloApp           | /hello | MainHandler  | -            |
| PingApp            | /ping  | PingHandler  | get_ping     |
| PingApp            | /pong  | PongHandler  | -            |
| MongoApp           | /mongo | MongoHandler | -            |
+--------------------+--------+--------------+--------------+
```
