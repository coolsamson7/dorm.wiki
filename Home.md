# Introduction

_dOrm_ is a complete dynamic orm ( Object Relational Mapper ), that doesn't require to setup custom table structures per entity but is able to map
dynamic entities on a database based on a couple of technical tables only.

## What's the problem anyway...

Before we describe the solution, let's figure out what the problem is....

Typical applications use the normal ORMs that persist entities on table structures that are known at compile time predefined in the underlying dbms. 
While this is fine for most cases, there are some situations, where we need to configure entities dynamically.
Think of a custom workflow definition ( e.g. with Camunda ) that wants to persist some complex internal state, which is not known upfront.

Exactly this problem is solved by the current implementation.

## Sample 
Let's look a simple example first:

Assuming we have an injected `ObjectManager` which is responsible for transaction and object lifecycle management, we are able to
specify an entity by defining the attributes including type and type constraint information


```Kotlin
personDescriptor = manager.type("person")
   .add(attribute("name").type(string().length(100))) // string with length constraint
   .add(attribute("age")type(int().greaterThan(0)))
   .add(relation("parents").target("person").multiplicity(Multiplicity.ONE_OR_MANY).inverse("children"))
   .add(relation("children").target("person").multiplicity(Multiplicity.ZERO_OR_MANY).inverse("parents"))

   ...
   .register()
``` 

With this structural information - which is also persisted in the database - we can create and access `DataObject` instances, that carry the payload information

        
```Kotlin
manager.begin()
try {
    val parent = manager.create(personDescriptor)

    // set some values by the custom get and set operators
    
    person["name"] = "Andi"
    person["age"] = 58

   val child = manager.create(personDescriptor)

    // set some values by the custom get and set operators
    
    child["name"] = "Nika"
    child["age"] = 14

    // add relation

    parent.relation("children").add(child)

}
finally {
    manager.commit() // will create!
}
``` 

Let's query all persons persisted so far...

```Kotlin
val queryManager = manager.queryManager()
manager.begin()
try {
    val person = queryManager.from(personDescriptor)
    val query = queryManager
        .create()
        .select(person)
        .from(person)

    val queryResult = query.execute().getResultList()

    val name = queryResult[0]["name"]

    // let's modify values

    queryResult[0]["age"] = 30 // better!
}
finally {
    manager.commit() // will update all dirty objects
}
``` 

Since the objects are managed by the `ObjectManager` we can update values easily. The manager will know about any changes and will
persist them at the end of the transaction.

Projections are possible as well, as seen here

```Kotlin
val queryManager = manager.queryManager()
manager.begin()
try {
    val person = queryManager.from(personDescriptor)
    val children = person.join("children")
    val query = queryManager
        .create()
        .select(person.get("age"), person.get("name")
        .where(eq(children.get("name"), "Nika"))

    val tupleResult = query.execute().getResultList()

    val name = tupleResult[0][1]
}
finally {
    manager.commit()
}
``` 

In addition to a criteria api like query, we are of course able to specify hql like queries as well:

```Kotlin
val queryManager = manager.queryManager()

manager.begin()
try {
    val query = manager.query<DataObject>("SELECT p.name FROM person AS p JOIN p.children as children WHERE children.name = :name")

    val queryResult = query.executor()
        .set("name", "NIka")
        .execute()
        .getResultList()

        ...
}
finally {
    manager.commit() // will update
}
```
# Solution design

The solution is pretty straight forward. Entities are stored as a combination of two technical tables
* `ENTITY` a table referencing the entity definition and a generated primary key
* `PROPERTY` a table that will store single attributes of an entity

The property table defines the columns

* `TYPE` the id of the entity structure
* `ENTITY` the id of the corresponding entity
* `PROPERTY` the property name

and a number of columns that are able to store payload data with respect to the supported low-level data types
* `STRING_VALUE` a string value
* `INT_VALUE` a int value ( stores boolean values well )
* `DOUBLE_VALUE` a floating point value

In order to model relations, the property table has a reflexive relation that expresses relationships stpored in a bridge table.

As the definition of an entity is known, the engine will know which attributes are stored in which columns.

Let's look at a simple query, that will read a single person.

```Sql
  select
        p.PROPERTY,
        p.ENTITY,
        p.DOUBLE_VALUE,
        p.INT_VALUE,
        p.STRING_VALUE,
        p.TYPE 
    from
        PROPERTY p 
    where
        p.ENTITY=?
```

After reading the result set, the engine will create the appropriate `DataObject` instance and store the appropriate values in the correct places.

If we talk about queries, that code gets a little bit more complicated. Querying for an integer attribute "age" with the operator "=" will result in something like
```Sql
select
        p1_0.ATTRIBUTE,
        p1_0.ENTITY,
        p1_0.DOUBLE_VALUE,
        p1_0.INT_VALUE,
        p1_0.STRING_VALUE,
        p1_0.TYPE 
    from
        PROPERTY p1_0 
    where
        p1_0.ENTITY in (
            (select distinct p2_0.ENTITY 
               from PROPERTY p2_0 
              where
                    p2_0.TYPE=? 
                    and p2_0.ATTRIBUTE=? 
                    and p2_0.INT_VALUE=?)) 
    order by
        p1_0.ENTITY
```

# Reference

## Type Definition

Attribute definitions rely on a type concept that specifies base types ( e.g. integer vs. string ) including possible constraints.

The abstract base class

```Kotlin
abstract class Type<T:Any>(val baseType: Class<T>) 
```

covers the information including a list of tests that will be executed, while validating a value. These tests are specified with a fluent syntax using methods of the base class and derived classes, which cover all Kotlin types, which are
* `BooleanType`
* `CharacterType`
* `StringType`
* `ShortType`
* `IntType`
* `LongType`
* `FloatType`
* `DoubleType`

Corresponding global functions - e.g. * `int()` - are defined that instantiate a new instance.

### Constraint Specification


* `seal()` disallows any additional constraint specifications.

**Base Constraints**

* `required()` specifies that `null`s are not allowed
* `optional()` specifies that `null`s are allowed

**String Constraints**

* `fun length(length: Int) : StringType` specifies the maximum length
* `fun matches(expression: String) : StringType` specifies a regular expression that needs to match

**Boolean Constraints**

*`fun isTrue() : BooleanType ` only accepts `true`
*`fun isFalse() : BooleanType ` only accepts `false`

**Character Constraints**

**Numeric Constraints**

* `fun min(min: <Numeric>) : <Numeric>Type` the minimum value
* `fun max(max: <Numeric>) : <Numeric>Type` the maximum value
* `fun lessThan(min: <Numeric>) : <Numeric>Type` the value needs to be < the passed value
* `fun lessEqual(min: <Numeric>) : <Numeric>Type` the value needs to be <= the passed value
* `fun greaterThan(min: <Numeric>) : <Numeric>Type` the value needs to be > the passed value
* `fun greaterEqual(min: <Numeric>) : <Numeric>Type` the value needs to be >= the passed value

### Validation

Two main methods are implemented
* `validate(obj: Any)`
   validates the passed value and throws a `ValidationError` if at least one test fails.
* `isValid(obj: Any) : Boolean`
   returns `true`, if the value is valid, `false` otherwise

The ´ValidationError´ includes a list of violations, that contain
* `type: Class<Any>` the expected base type
* `name: String` the violated constraint which is always the same as the called methods ( e.g. ´lessThan´) 
* `parameter: Any?` any parameter passed to the constraint
* `value: Any` the actual value

## Object Definition

## Lifecycle

## Query

### HQL

### API

