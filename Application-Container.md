Each of apps registered at _Typhoon_ **must be** create their own main container class that extend from `core.Container`.  Example : 

```python
class HelloApp(Container):

    @property
    def commands(self):
        return [hello.cli]

    def routes(self):
        routes = [(r"/hello", MainHandler)]
        return routes

    def name(self):
        return "HelloApp"
```

And provide these three informations about your app : 

- commands (property base) : If you need a custom cli commands, more detail about [custom cli commands](https://github.com/hiraq/typhoon/wiki/Custom-CLI-Commands)
- routes : Your endpoint routes, please read more detail about [routes](https://github.com/hiraq/typhoon/wiki/Application-Routes)
- name : Your app name, you **must** give this information