## Routes CLI

Used to list of all registered routes from all apps.

Command line :

```
python routes.py list
```

example result :

```
| APPLICATION NAME   | PATH   | HANDLER     | METHOD   |
|--------------------+--------+-------------+----------|
| HelloApp           | /hello | MainHandler | GET      |
| PingApp            | /ping  | PingHandler | GET      |
| PingApp            | /pong  | PongHandler | GET      |
```
