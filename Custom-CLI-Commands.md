Since version _0.6.0_ , now we can create custom cli commands from our apps.  We know that each of apps should extend `core.Container` abstract class.  Previous state, `Container` class only provide two informations : 

- routes
- name

Now, there is additional information that should be filled by app, and it is a `commands`.  Lets look our `hello` example : 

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

`hello.cli` is a simple function that located at `hello.commands.hello` : 

```python
import click

@click.command('hello:hello')
def cli():
    """
    This cli apps used to give an example creating
    custom command from apps
    """
    click.echo('hello world')
```

> If our apps doesn't need any custom cli commands, just return an empty list.

If we have registered our apps at `apps.registry` , our custom cli commands will auto loaded
by `typhoon.py`.

***

And if we run our commands : `python typhoon.py` , it will produce output like these : 

```
Usage: typhoon.py [OPTIONS] COMMAND [ARGS]...

  Main cli apps runner for Typhoon.  All core and apps commands should be
  listed here.

Options:
  --help  Show this message and exit.

Commands:
  core:builder  This core cli apps used to create skeleton...
  core:routes   This core cli apps used to list all...
  hello:hello   This cli apps used to give an example...
```

It's easy to create our cli commands right? :) 

And if we run our commands like `python typhoon.py hello:hello`, it will produce result like this : 

```
(venv) vagrant@vagrant:/vagrant/typhoon$ python typhoon.py hello:hello
hello world
```