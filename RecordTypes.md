# RecordTypes
A *Record-Type* is any type extending *ActiveRecord* which can thus be used as an ORM to access data in the data-base.

Currently there are two ways to create a Record-Type:

**NOTE**: As of version *0.4*, additional attributes and associations can easily be specified per annotations, for which JActiveRecord will automatically generate the boilerplate code, see [[Generators]].

### Interface-based
Declare an interface extending *ActiveRecord*. Now you can start adding attributes by using one of the provided annotations or adding *default* methods to your interface, like that:

    public interface MyRecord extends ActiveRecord
    {
        @Attribute(name="attr1", type = java.sql.Types.INTEGER)
        public void setAttribute1(int value);
        
        public default float getAttribute2() {
            return Float.class.cast(getBase().getStore().getValue(getBase(), getPrimaryKey(), "attr2"));
        }
        ...
    }

The standard *ActiveRecord*-methods are implemented automatically.

**NOTE**: This may be the easiest way to write a record-type, but due to the required proxying it is also the slowest.

### POJO-based
Plain-old-java-objects can also be used as a record-type. For that, they have to implement *ActiveRecord* with all its methods and provide a constructor with the following signature:

    public MyRecord(int primaryKey, POJOBase<MyRecord> base)

This method also supports single-table-inheritance for record-types.