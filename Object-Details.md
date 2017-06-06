## Properties

Let's review what we previously covered. Each piece of information we include in an object is known as a property. Think of a property like a category label that belongs to some object. When creating an object, each property has a name, followed by : and then the value of that property. For example, if we want Bob's object to show he is 34, we'd type in age: 34.

age is the property, and 34 is the value of this property. When we have more than one property, they are separated by commas. The last property does not end with a comma.

```
var Spencer = {
  age: 22,
  country: "United States"
};

// make your own object here called me
var me = {
    age: 26,
    country: "South Korea"
};
```

### Accessing Properties

```
// Take a look at our next example object, a dog
var dog = {
  species: "greyhound",
  weight: 60,
  age: 4
};

var species = dog["species"];
// fill in the code to save the weight and age using bracket notation
var weight = dog.weight;
var age = dog["age"];
```

// objectName.key Accessing 말고 add 관련해서 방식이 비슷하다는 느낌..? 확인필요