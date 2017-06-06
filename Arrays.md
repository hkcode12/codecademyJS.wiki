## Arrays basic

```
var languages = ["HTML", "CSS", "JavaScript", "Python", "Ruby"];

console.log(languages[2]);
console.log(languages.length);
```

## iterating over the array

```
var languages = ["HTML", "CSS", "JavaScript", "Python", "Ruby"];

for (var i = 0; i < 5; i++) {
    console.log(languages[i]);
}
```

## arrays of arrays, jagged array

```
var newArray = [[1,2,3], [true, false, "whatever"], ["abc", "def", "ghi"]];
var jagged = [[1,2], [3]];
```


## here- arrays

```
// *Missed try*
// var myArray = {
//     number: 1,
//     boolean: true,
//     string: "string"
// };


// var myArray = [];

// myArray.


var number = 123;
var boolean = true;
var string = "str";
var object = {};

object.project = "KIRI";
object.code = "KR";

var myArray = [number, boolean, string, object];

console.log(myArray);
```

## multidimensional arrays

```
var object = {
    ob1: "two",
    ob2: "three"
};

var newArray = [[1,2,3], [object]];

console.log(newArray);
```

## Editing an existing object

```
var myArrays = [myThings, "arrays", 1];
var myThings = {};

myThings.trying = "Coding";
myThings["whenhard"] = "Rest";

// console.log(myThings);

var myObject = {
  name: 'Eduardo',
  type: 'Most excellent',
  // Add your code here!
  interests: myArrays
};

console.log(myObject);
```

arrays 안에 object 가 못들어가나?

## creating object

```
var myOwnObject = {
    test1: 1,
    test2: 2,
    test3: "comma!"
};

myOwnObject.name = "name";
myOwnObject["sound"] = "Hooray~";
myOwnObject.arrays = ["you", "raise", "me", "up"];

console.log(myOwnObject);
```
object 안에 arrays 는 들어갈 수 있음 (key: value)