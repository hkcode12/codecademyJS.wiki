https://www.codecademy.com/courses/spencer-sandbox/0/1?curriculum_id=506324b3a7dffd00020bf661

# Term

```
Until now, our nouns (data, such as numbers, strings, or variables) and verbs (functions) have been separate.

No longer!

Using objects, we can put our information and the functions that use that information in the same place.

You can also think of objects as combinations of key-value pairs (like arrays), only their keys don't have to be numbers like 0, 1, or 2: they can be strings and variables.
```

## Syntax

```
var myObject = {
    key: value,
    key: value,
    key: value
};
```

## Creating new object

```
var me = new Object();

me["name"] = "hans";
me.age = 26;
```

### literal notation

```
var object1 = {
    name: "hans",
    age: 26
};

var object2 = {};
object2.name = "hans";
object2.age = 26;
```

### Object constructor

```
var object3 = new Object();
object3["name"] = "hans";
object3["age"] = 26;
```