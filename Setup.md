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

* IDE Plugins
    - Intellij Gauge Plugin
    - Visual Studio Gauge Plugin

* Other Plugins
    - Maven Plugin
    - Gradle Plugin

## Language Plugins

Refer to individual project README for instruction to setup, build and test the plugins.

## Reporting Plugins

Refer to individual project README for instruction to setup, build and test the plugins.

## IDE Plugins

### Intellij IDEA

This plugin helps to create and execute Gauge project in IntelliJ.

#### Setting up

 * Install the intelliJ SDK
 * Install necessary plugins Grammar-kit, PsiViewer
  http://www.jetbrains.org/intellij/sdk/docs/tutorials/custom_language_support/prerequisites.html
 * Create a run configuration (Plugin -> Use Classpath of module -> Choose the current module), hit run
 * A new instance of IntelliJ will be launched with the plugin installed

#### Lexing and parsing

 * The lexing rules are defined in `_SpecLexer.flex` and `_SpecLexer.java` is generated using JFlex
 * The grammar rules are defined in `specification.bnf` and `SpecParser.java` is generated using grammar kit
   SpecParser builds an structure with PsiElements and we can add custom behavior for each element (eg. step has get specstep has getStepValue)

#### Available Features

 * Project Creation
 * Syntax Highlighting
 * Auto completion
 * Navigation from step to implementation
 * Quick Fix for unimplemented steps
 * Find Usages
 * Formatting Specification
 * Refactoring


#### Interacting with the core

Auto completion,step value extraction and other api calls are made from the plugin. Each module is associated with an api connection(GaugeConnection).
This Gauge connection is created during the module initialization phase after the gauge process is started in background. Gauge connection talks to the core using protobuff.

#### Some useful links

[Antlr guy's tips](https://github.com/antlr/jetbrains/blob/master/doc/plugin-dev-notes.md)

[Psi Cook book](http://www.jetbrains.org/intellij/sdk/docs/basics/psi_cookbook.html)

### Visual Studio

[TODO]