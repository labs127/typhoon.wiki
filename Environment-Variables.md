Please look at more detail at `env.sample`.  Just use this file and add more environments such as:

- PRODUCTION
- TESTING
- STAGING

**Note** : You need to copy `env.sample` to `.env` to run application.

And set your configuration key and values based on environment.  Example:

```
DEV:
  DEBUG: true
  XSRF: false
  STATIC_HASH_CACHE: false
  COMPRESS_RESPONSE: false

PRODUCTION:
  DEBUG: false
  XSRF: true
  STATIC_HASH_CACHE: true
  COMPRESS_RESPONSE: true
```

Thanks for [MotherNature](https://github.com/femmerling/mothernature) for simple and usefull library ;) .
