Since version _0.6.0_ , we know can run our _Typhoon_ application using docker.  For now, `Dockerfile` will look like this : 

```dockerfile
FROM python:2.7.12-alpine
MAINTAINER hiraq <hrxwan@gmail.com>
LABEL typhoon.version="0.6.0"

RUN apk add --update python python-dev bash gcc build-base && rm -rf /var/cache/apk/*
RUN mkdir /typhoon

COPY . /typhoon/
WORKDIR /typhoon

COPY env.sample .env
RUN pip install -r requirements.txt

ENTRYPOINT ["python", "./main.py"]
```

After we build our docker image, we can run our container like this : 

```
docker run --name typhoonapps -p 8080:8080 -d typhoon --logging=debug --addr=0.0.0.0
```

**Note**

> Please keep in mind that since version _0.6.0 , _Typhoon_ will only focus on docker flows to run application for any environment, dev, stage, test and production