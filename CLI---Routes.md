Used to list of all registered routes from all apps.

Command line :

```
python routes.py list
```

example result :

```
| APPLICATION NAME   | PATH   | HANDLER     | METHOD   | ROUTE NAME   |
|--------------------+--------+-------------+----------+--------------|
| HelloApp           | /hello | MainHandler | GET      | -            |
| PingApp            | /ping  | PingHandler | GET      | get_ping     |
| PingApp            | /pong  | PongHandler | GET      | get_pong     |
```
