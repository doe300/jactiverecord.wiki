Some of you might know of [ActiveJDBC](https://github.com/javalite/activejdbc).
Though both libraries might seem to do exactly the same - implement ActiveRecord in Java - their approach is different. Here I want to list some differences or similarities.

NOTE: Some statements may seem incorrect or judgmental to you. If that is the case, I apologize and ask you to contact me about it.
## Features
ActiveRecord seems to translate the philosophy and features of Ruby's ActiveRecord Pattern into Java. JActiveRecord is inspired by Ruby's library but goes its own way of doings things, mainly because I like it better.

JActiveRecord aims to hide the database, even from the developer. While Ruby's ActiveRecord generates model-objects and their methods out of the database, JActiveRecord generates the database from the model-classes.
Thus attempting to hide every bit of SQL code in its library.

| Feature | JActiveRecord | ActiveJDBC |
| ------- | ------------- | ---------- |
| Records | Records extend abstract class Model | Records implement interface ActiveRecord |#
| Database |
| Attributes | object-oriented getter/setter | String-based get(key), set(key,value) |
| Validation | ValidatedRecord and method overriding | Validator-objects |
| to be continued | | |
## Performance
## Usability
## Configurability