Example routes from `HelloApp` : 

```python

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

```python
routes = [(r"/hello", MainHandler, "GET")]
```

We need to set tupple that consist of:

1. Url pattern
2. Handler object
3. Route name (optional)

You can add optional argument as your route name to the fourth parameter, like this:

```python
routes = [(r"/hello", MainHandler, "get_hello")]
```

Router DSL & Grouping

```python

from core.router import Router

# without grouping
with Router(handler=MainHandler) as routes:
    routes.register(r'/hello')

# with grouping
with Router(handler=MainHandler, grouping='/v1/') as routes:
    routes.register(r'/hello')
```

Current version, you still can't add route name if using router dsl.
