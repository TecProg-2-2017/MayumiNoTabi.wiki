
![](https://raw.githubusercontent.com/wiki/TecProg-2-2017/MayumiNoTabi/images/logo_doxygen.png)

# Summary

- [*1. Introduction*](#introduction) 
- [*3. Installing Doxygen*](#installing)
- [*2. Documenting the source code with Doxygen*](#documentation)
- [*3. Use and configuration of a Doxygen project*](#use-configuration)

<h1 name="introduction"> 1. Introduction 

<h2> Importance of documenting a code </h2>

* Facilitate reuse and maintenance of source code
* Provide professional library documentation for software users
* Contribute to knowledge management

<h2 name="installing"> Installing </h2>

    $ sudo apt-get install doxygen
    $ sudo apt-get install doxygen-gui 
 

<h2> What's Doxygen? </h2>

* It is a flexible system of source code documentation, multi-language, cross-platform and multi-output.
* Supported languages: C++, C, Java, Objective-C, Python, IDL, PHP, C# e D.
* Supported Platforms: GNU/Linux (Unix), Mac OS X, Windows.
* Supported Outputs: HTML, Latex, RTF, PostScript, PDF, XML, compressed HTML(CHM), Unix man pages.

<h2> Information Sources to Generate Documentation </h2>

* Doxygen searches for documentation tags in source code (case: new projects)
* Is able to extract non-source information documented (case: old projects)
* Automatically generates various UML charts according to the relationship of the entities involved
* You can write common documentation and link it to the doxygen documentation

<h1 name="documentation"> 2. Documenting the source code with Doxygen

<h2> Documentation style </h2>

<h3> Most Common Styles: next to Entities </h3>

* ```//!``` Single one-line documentation (before)
* ```/ *! ... * /``` Multiple line documentation (before)
* ```//!``` <Simple one-line documentation (after)
* ```/ *! <... * /``` Multiple line documentation (afterwards)
* ```///``` Even behavior of //!
* ```/ ** ... * /``` Same behavior of ```/*! ... */``` 
* ```///``` <Same behavior of ```//! <```
* ```/ ** <... * /``` Same behavior of ```/*! <... * /```

<h2> Auxiliary Documentation Blocks </h2>

* ```\ brief, @brief```: A simple line of documentation
* ```\ param, @param```: Parameter of a function
* ```\ return, @return```: Return value of a function
* ```\ sa, @sa``` Advised: auxiliary documentation (see also)
* ```\ warning, @warning```: Documentation of user warnings

<h2> Special Styles: Distant from Entities </h2>

* ```\ class, @class```: Classes
* ```\ struct, @struct```: Structures
* ```\ union, @union```: Unions
* ```\ enum, @enum```: Enumerations
* ```\ fn, @fn```: Functions
* ```\ var, @var```: Variables
* ```\ def, @def```: #define
* ```\ file, @file```: Files
* ```\ namespace, @namespace```: Namespaces
* ```\ package, @package```: Packages
* ```\ interface, @interface```: Interfaces

<h1 name="use-configuration"> 3. Use and configuration of a Doxygen project

<h2> Doxygen on the Command Line</h2>

* ```$ doxygen --help```: Show a guide for the user. It contais some commands.
* ```$ doxywizard```: Displays a window that facilitates interaction with Doxygen features

<h2>Configuration File Example </h2>

```cpp
# Arquivo de configuracao Doxygen
PROJECT_NAME = " LmaTimer : timer−cpp "
PROJECT_NUMBER = 0.9
OUTPUT_DIRECTORY = / home / axpavim / exemplos−treinamento / timer−cpp / doc /
OUTPUT_LANGUAGE = English
FULL_PATH_NAMES = YES
STRIP_FROM_PATH = / home / axpavim / exemplos−treinamento / timer−cpp /
INPUT = / home / axpavim / exemplos−treinamento / timer−cpp
FILE_PATTERNS = ∗. c \
∗. cc \
∗. cpp \
∗. java \
∗. h \
∗. hpp \
∗. cs \
∗. py
GENERATE_HTML = YES
HTML_OUTPUT = html
HTML_FILE_EXTENSION = . html
CLASS_DIAGRAMS = YES
CLASS_GRAPH = YES
COLLABORATION_GRAPH = YES
GROUP_GRAPHS = YES
```