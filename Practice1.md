https://www.codecademy.com/courses/spencer-sandbox/0/3?curriculum_id=506324b3a7dffd00020bf661#

```
for (var number = 1; number < 21; number++) {
    if (number % 3 === 0) {
        console.log("Fizz");
    } else if (number % 5 === 0) {
        console.log("Buzz");
    } else if (number % 3 === 0 && number % 5 === 0) {
        console.log("FizzBuzz");
    } else { 
        console.log(number);
    }
}
```

```
for (var number = 1; number < 21; number++) {
    if (number % 3 === 0 && number % 5 !== 0) {
        console.log("Fizz");
    } else if (number % 5 === 0 && number % 3 !== 0) {
        console.log("Buzz");
    } else if (number % 3 === 0 && number % 5 === 0) {
        console.log("FizzBuzz");
    } else { 
        console.log(number);
    }
}
```