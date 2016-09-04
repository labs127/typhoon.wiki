Since version _0.6.0_ , we will using `Makefile` to automate some routines. For now, current `Makefile` only to build our docker image.  Current `Makefile` : 

```makefile
IMAGE_NAME ?= typhoon
IMAGE_VERSION ?= 0.6.0
IMAGE_BUILD = $(IMAGE_NAME):$(IMAGE_VERSION)

.PHONY: build

build:
	docker build -t $(IMAGE_BUILD) .
```

It's simple right (at least for now).  Now we can build our docker image using : 

```
make build
```

**Note**

> You can modify this file to fill your needs