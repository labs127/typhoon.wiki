Used to list of all registered routes from all apps.

Command line :

```
python typhoon.py core:routes
```

example result :

```
| APPLICATION NAME   | PATH   | HANDLER     | METHOD   | ROUTE NAME   |
|--------------------+--------+-------------+----------+--------------|
| HelloApp           | /hello | MainHandler | GET      | -            |
| PingApp            | /ping  | PingHandler | GET      | get_ping     |
| PingApp            | /pong  | PongHandler | GET      | get_pong     |
```
