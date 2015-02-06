# Logging
JActiveRecord now has its own logging-package.
Don't worry, this is not another incompatible logging-API. Its only a few classes to map to whatever loging-API you want to use.
## How to redirect logs-output to API of choice?
This part is very easy.
Just implement **LoggingAdapter** with an adapter-class that writes to your logging API of choice. Now, all that is left to do is to set your logging-adapter via **Logging.setLogger()** at some point in your code, preferably before JActiveReocrd is used the first time.