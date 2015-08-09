Some of you might know of [ActiveJDBC](https://github.com/javalite/activejdbc).
Though both libraries might seem to do exactly the same - implement ActiveRecord in Java - their approach is different. Here I want to list some differences or similarities.

NOTE: Some statements may seem incorrect or judgmental to you. If that is the case, I apologize and ask you to contact me about it.
## Features
ActiveJDBC seems to translate the philosophy and features of Ruby's ActiveRecord Pattern into Java. JActiveRecord is inspired by Ruby's library but goes its own way of doings things, mainly to be more type-safe and to be handled like "simple" objects.

JActiveRecord aims to hide the database, even from the developer. While Ruby's ActiveRecord generates model-objects and their methods out of the database, JActiveRecord generates the database from the model-classes.
Thus attempting to hide every bit of SQL code in its library.

| Feature | JActiveRecord | ActiveJDBC |
| ------- | ------------- | ---------- |
| Records | Records implement interface ActiveRecord | Records extend abstract class Model |#
| Database | Supports any JDBC database | Supports any JDBC database |
| Attributes | object-oriented getter/setter | String-based get(key), set(key,value) |
| Validation | ValidatedRecord and method overriding | Validator-objects |
| Automation | Automatic table creation | ... |
| to be continued | | |
## Performance
## Usability
## Configurability