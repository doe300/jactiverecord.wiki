# Migrations
JActiveRecord provides classes to execute migrations. Migrations are called to modify (create, update or drop) the structure of a DB table. JActiveRecord provides two types of migrations.


## AutomaticMigration
As the name suggests, this migration automates things. More precise, it automatically generates the code to create, update or drop a table based on the record-type and its attributes.
**NOTE**: SQL created by this migration is not guaranteed to be accurate!

For this purpose, there is a new annotation **Attribute** to specify the column-name and type for any attribute.
This can be used as an extension or instead of the annotations **AttributeGetter** and **AttributeSetter**.

The **AutomaticMigration** will check the record-type and its methods for following annotations in this order:
* **RecordType** to retrieve the table-name and the primary column
* **Attribute** for the column-name and its SQL type as well as additional flags (**NULL**, **DEFAULT**)
* _default_, _static_ and non-_public_ methods are ignore
* **AttributeGetter** to retrieve the column-name and try to guess the SQL type based on the return-type
* **AttributeSetter** to retrieve the column-name and try to guess the SQL type based on the parameter-type
* bean-style attribute-getters and setters the bean-style attribute-name is used as column-name and theirs return-value / parameter-type mapped to SQL type.
* If the record-type is a **TimestampedRecord**, the timestamp-columns are added automatically