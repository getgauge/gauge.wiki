# Gauge Setup

Gauge can be installed by
* [Downloading Executables](http://getgauge.io/get-started/index.html)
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

* Gauge uses [godep](https://github.com/tools/godep) to manage Go dependencies.
Install godep by running 

````
go get github.com/tools/godep
````

* To fetch all dependencies, in the gauge repository run

````
go get github.com/tools/godep
godep restore
````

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

Set environment variable GAUGE_ROOT to the CUSTOM_PATH

## Initializing a project

In an empty directory initialize a gauge project based on required language.

````
gauge --init java
````
For a gauge ruby project
````
gauge --init ruby
````

## Executing Specifications

Inside the project directory

To execute all specifications:
````
gauge specs/
````

To execute a single specification:
````
gauge specs/hello_world.spec
````
To execute a single scenario of a specification:
````
gauge specs/hello_world.spec:2
````
where 2 is index of scenario to be executed

# Plugins Setup

Below are the type of plugins present in Gauge :

* Langauge Plugins
    - [Java](https://github.com/getgauge/gauge-java/blob/master/README.md)
    - [CSharp](https://github.com/getgauge/gauge-csharp/blob/master/README.MD)
    - [Ruby](https://github.com/getgauge/gauge-ruby/blob/master/README.md)

* Reporting Plugins
    - [HTML-Report](https://github.com/getgauge/html-report/blob/master/README.md)
    - [XML-Report](https://github.com/getgauge/xml-report/blob/master/README.md)

* Documentation Plugins
    - [Spectacle](https://github.com/getgauge/spectacle/blob/master/README.md)
* IDE Plugins
    - [Intellij Gauge Plugin](https://github.com/getgauge/Intellij-Plugin/)
    - [Visual Studio Gauge Plugin](https://github.com/getgauge/gauge-visualstudio)

* Other Plugins
    - [Maven Plugin](https://github.com/getgauge/gauge-maven-plugin)

## Language Plugins

Refer to individual project README for instruction to setup, build and test the plugins.

## Reporting Plugins

Refer to individual project README for instruction to setup, build and test the plugins.

## Documentation Plugins

### Spectacle

Refer to individual project README for instruction to setup, build and test the plugins.

## IDE Plugins

### Intellij IDEA

This plugin helps to create and execute Gauge project in IntelliJ.

Refer to the [Dev Guide](https://github.com/getgauge/Intellij-Plugin/blob/master/devguide.md) and for pointers and instructions.

### Visual Studio

[TODO]