## if/else if/else

```
var isEven = function(number) {
  // Your code goes here!
  if (number % 2 === 0) {
      return true;
  } else if (isNaN(number)) {
      return "their input isn't a number.";
  } else {
      return false;
  }
};
```

## For or while

https://www.codecademy.com/courses/javascript-beginner-en-qDwp0/0/3?curriculum_id=506324b3a7dffd00020bf661#

```
// Write your loop below!

// var test = true;
// var mathMagic = Math.random();
// console.log(mathMagic);

// if (mathMagic * 2 === 1) {
//     for (var i = 1; i < 10; i++) {
//         console.log("HAHA I WIN");
//     }
// } else {
//     while(test)
//     console.log("GG");
//     test = false;
// }

for (var i = 1; i < 10; i++) {
    if (i < 5) {
        console.log("The number is " + i + "and smaller than 5");
    } else {
        console.log("The number is " + i + "and bigger than 5");
    }
}


var condition = true
while(condition) {
    console.log("Hello")
    condition = false;
}
```