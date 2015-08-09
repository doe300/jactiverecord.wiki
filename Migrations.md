# Migrations
JActiveRecord provides classes to execute migrations. Migrations are called to modify (create, update or drop) the structure of a DB table. JActiveRecord provides two types of migrations.

A migration supports 3 types of actions:
* **apply**: Builds the data-structure, i.e. executes a SQL CREATE TABLE statement
* **revert**: Reverts the actions from **apply**, i.e. DROP TABLE
* **update**: Updates the structure, i.e. by adding or removing columns

## AutomaticMigration
As the name suggests, this migration automates things. More precise, it automatically generates the code to create (**apply**), update (**update**) or drop (**revert**) a table based on the record-type and its attributes.

For this purpose, there is a new annotation **Attribute** to specify the column-name and type for any attribute.
This can be used as an extension or instead of the annotations **AttributeGetter** and **AttributeSetter**.

The **AutomaticMigration** will check the record-type and its methods for following annotations in this order:
* **RecordType** to retrieve the table-name and the primary column
* **Attribute** for the column-name and its SQL type as well as additional flags (**NULL**, **DEFAULT**)
* _default_, _static_ and non-_public_ methods are ignore
* **ExcludeAttribute** to exclude a method from being processed as attribute getter or setter
* **AttributeGetter** to retrieve the column-name and try to guess the SQL type based on the return-type
* **AttributeSetter** to retrieve the column-name and try to guess the SQL type based on the parameter-type
* bean-style attribute-getters and setters the bean-style attribute-name is used as column-name and theirs return-value / parameter-type mapped to SQL type.
* If the record-type is a **TimestampedRecord**, the timestamp-columns are added automatically

This migration will also add any **Index** specified on the record-class.

**NOTE**: SQL created by this migration is not guaranteed to be accurate!
Also the **revert** action drops the table, destroying all of its data!

### Update
The **update** action of the AutomaticMigration adds additional columns (i.e. if the record-type was extended), existing columns will not be modified. If configured, it will also drop any column it deems unused!

## ManualMigration
This migration accepts 3 custom SQL-commands for the **apply**, **revert** and **update** action. Only the **apply**-command is required to be set.