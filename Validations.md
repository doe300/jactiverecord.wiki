# Validations
**JActiveRecord** supports validation of attributes in record-types.

There are several ways to implement validation:
## Setter-Validation
These validations are only run on a specifiy setter-method.
#### Proxy-based Records
The **AttributeSetter** annotation lets you specify a _validatorClass_ and a _validatorMethod_. This method **must** accept a single parameter of type Object (the value to validate). It checks the parameter for validity and throws an **ValidationFailed** if the object is invalid.
#### POJO-based Records
_POJO-based_ Records can easily call own validations by executing them in their setter-methods.

## Validation on Save
The **ValidatedRecord** interface provides methods to validate the attributes of a record. The _validate()_ method is automatically called on saving a record via its **RecordBase**.
#### Overriding validation-methods
**ValidatedRecords** can override _isValid()_ and _validate()_ in order to provide custom checks for validation. This works for _proxy-based_ and _POJO-based_ Records.
#### Generating validation-methods
A _proxy-based_ record-type (extending **ValidatedRecord**) can be annotated with **Validate**, or the _@Repeatable_ version **validates**. This annotation specifies a single validation for one attribute. Besides some predefined validation, a custom validation-method can be set (much like **AttributeSetter**). 

When the **RecordBase** for this type is built with **ValidationHandler**, the _isValid()_ and _validate()_ methods are automatically generated according to the rules in the annotations.

NOTE: Currently, if any of the validation-methods is overridden, the **ValidationHandler** will not handle it, but the overriding method will be called.