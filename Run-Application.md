```
python main.py --port=8080 # default port 8080
python main.py --port=8000 --logging=debug # default logging is info
python main.py --port=8001 --env=.env.staging # default env file is .env
```

Available options : 

- port : Set which port typhoon should listening to (default: 8080)
- addr : Set which ip address typhoon should listening to (default: localhost)
- env : Set which env file typhoon should be read (default: .env)

This command will run your application on port `8080` (default: `8080`)
