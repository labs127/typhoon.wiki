Example routes from `HelloApp` : 

```
from core.base import BaseRequestHandler
from core.container import Container

class MainHandler(BaseRequestHandler):
    def get(self):
        self.write('Hello World')

class HelloApp(Container):

    def routes(self):
        routes = [(r"/hello", MainHandler, "GET")]
        return routes

    def name(self):
        return "HelloApp"

app = HelloApp()
```

At this example, we can see how to manage our routes : 

```
routes = [(r"/hello", MainHandler, "GET")]
```

We need to set tupple that consist of:

1. Url pattern
2. Handler object
3. HTTP Method (GET, POST, PUT, DELETE)

You can add optional argument as your route name for the fourth parameter, like this:

```
routes = [(r"/hello", MainHandler, "GET", "get_hello")]
```
