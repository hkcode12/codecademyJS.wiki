## if/else if/else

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