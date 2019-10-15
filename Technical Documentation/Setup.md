# Gauge Setup

Gauge can be installed by
* [Downloading Executables](https://docs.gauge.org/getting_started/installing-gauge.html)
* Building from source


## Building from source

#### Prerequisite Tools
* [golang](http://golang.org/)

Ensure golang dev environment is setup. [GOPATH](https://golang.org/doc/code.html#GOPATH) environment variable should be set. Add ```$GOPATH/bin``` to ```$PATH```

* Clone the [gauge repository](https://github.com/getgauge/gauge.git) to ```$GOPATH/src/github.com/getgauge/gauge```

* Gauge uses submodules. So issue the following commands before you attempt to build

```
  git submodule init
  git submodule update
```

Fetch all dependencies using
```
  go get ./...
```

### Building

````
go run build/make.go
````

This will generate gauge in the bin directory

### Running Tests

````
go test -v ./...
````
or 
````
go run build/make.go --test
````
With Test coverage
````
go run build/make.go --test --coverage
````

### Installing

#### MacOS and Linux

````
go run build/make.go --install
````

This installs gauge into __/usr/local__ by default.
To install into a custom location use a prefix for installation

````
go run build/make.go --install --prefix CUSTOM_PATH
````

#### Windows

````
go run build\make.go --install --prefix CUSTOM_PATH
````

Refer [here](https://docs.gauge.org/getting_started/installing-gauge.html) for more information on installing plugins, initialising a project, other installation methods etc.