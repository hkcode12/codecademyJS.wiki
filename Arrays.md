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


