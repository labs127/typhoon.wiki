### CookieCutter

You need to install [Cookiecutter](https://github.com/audreyr/cookiecutter) before using this template project.

```
cookiecutter https://github.com/hiraq/cookiecutter-typhoon
```

This command will automatically setup your initial project using _Typhoon_ template.

### Manual

Just clone this repo :

```
git clone https://github.com/hiraq/typhoon
```

Dont forget to use your [VirtualEnv](https://github.com/pypa/virtualenv) :

Create your first `env`:

```
virtualenv env
```
Activate your env:

```
source env/bin/activate
```

Install dependencies:

```
pip install -r requirements.txt
```

After you have done, just look at the structure.  I'll try to create the structure as simple as possible.

### Application Structures

Current _Typhoon_ folder structures:

```
.
├── apps
├── assets
├── builder.py
├── env
├── env.yml
├── helpers
├── images
├── LICENSE
├── main.py
├── README.md
├── requirements.txt
└── routes.py
```

Put your apps in `apps` folder or just follow the `HelloApp` or `PingApp` as your guidance....and dont forget to use your imagination too :) .

Current `apps` folder:

```
apps
├── hello
│   ├── __init__.py
│   ├── routes.py
├── ping
│   ├── __init__.py
│   ├── routes.py
├── registry.py
├── container.py
├── __init__.py
```

Register your routes inside your application container.  You must create your own container class that inherit from
`Container` abstract class, and define your routes and name there.
Register your application container into `Registry`  in `apps/registry.py`.

There are no rules how to manage your `app`, but for basic idea i just provide two files inside your `app` folder, and these two files *must be* exists inside your `app` folder:
- `__init__.py`
- `routes.py`

You can create your own structures inside your `app` folder.

Please remember, that _Typhoon_ is about skeleton or bootstrapper. Feel free to modify the _main.py_ , _container.py_ , or _registry.py_ and use them to fullfill your needs.
