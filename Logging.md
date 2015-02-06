# Logging
JActiveRecord now has its own logging-package.
Don't worry, this is not another incompatible logging-API. Its only a few classes to map to whatever loging-API you want to use.
## Supplied Loggers
JActiveRecord supports logging to the Java Logging API (**java.util.logging**) and a simple logger writing to **System.out** and **System.err** out of the box. There is also a class called **NoLogger** to disable logging.
## How to redirect logs-output to API of choice?
This part is very easy.
Just implement **LoggingAdapter** with an adapter-class that writes to your logging API of choice. Now, all that is left to do is to set your logging-adapter via **Logging.setLogger()** at some point in your code, preferably before JActiveReocrd is used the first time.
## What log levels are supported?
JActiveRecord uses these log levels:
* debug: most verbose output, i.e. logs every SQL query
* info: _standard_ level, i.e. creation of new record-core
* error: anything that is an unexpected behavior of the program