https://www.codecademy.com/en/courses/javascript-beginner-en-qDwp0/2/1?curriculum_id=506324b3a7dffd00020bf661


## And

```
// Declare your variables here!
var hungry = true;
var foodHere = true;

var eat = function() {
  // Add your if/else statement here!
  if (hungry && foodHere) {
      return true;
  } else {
      return false;
  }
};
```

## Or

```
// Declare your variables here!
var tired = true;
var bored = false;

var nap = function() {
  // Add your if/else statement here!
  if (tired || bored) {
      return true;
  } else {
      return false;
  }
};
```

## Not

```
// Declare your variables here!
var programming = false;

var happy = function() {
  // Add your if/else statement here!
  if (!programming) {
      return true;
  } else {
      return false;
  }
};
```