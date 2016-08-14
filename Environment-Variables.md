Please look at more detail at `env.sample`.  Just use this file and add more configuration such as:

```
ENV_NAME=DEV
STATIC_PATH="assets"
STATIC_URL_PREFIX="/statics"
MONGO_URI="mongodb://localhost:27017"
SESSION_ENGINE="redis"
SESSION_REDIS_HOST="localhost"
SESSION_REDIS_PORT=6379
SESSION_REDIS_DB=0
SESSION_MEMCACHE_HOST="localhost"
SESSION_MEMCACHE_PORT=11211
```

Since version `0.5.0` , now we have specific environment yaml, `env.yaml`, used to manage any environment
configuration based on used environment such as DEV, STAGING or PRODUCTION.

```yaml
DEV:
  DEBUG: !!bool true
  XSRF: !!bool false
  STATIC_HASH_CACHE: !!bool false
  COMPRESS_RESPONSE: !!bool false
STAGING:
  DEBUG: !!bool true
  XSRF: !!bool false
  STATIC_HASH_CACHE: !!bool true
  COMPRESS_RESPONSE: !!bool true
PRODUCTION:
  DEBUG: !!bool false
  XSRF: !!bool true
  STATIC_HASH_CACHE: !!bool true
  COMPRESS_RESPONSE: !!bool true
```

**Note** : 

- You need to copy `env.sample` to `.env` to run application.  Your `.env` file has been added to `.gitignore`
- Since we are using `os.environ`, there is no need to create `.env` file in your production environment, just 
set all needed variable using `export`, and your application still running.
- We still need to put `env.yaml` to our repo history, this file used as main environment configuration
