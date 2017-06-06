## Syntax

```
switch (/*Some expression*/) {
    case 'option1':
        // Do something
        break;
    case 'option2':
        // Do something else
        break;
    case 'option3':
        // Do a third thing
        break;
    default:
       // Do yet another thing
}
```


## introduction to object1
https://www.codecademy.com/courses/spencer-sandbox/0/4?curriculum_id=506324b3a7dffd00020bf661#

```
var getReview = function (movie) {
    switch(movie) {
        case "Toy Story 2":
            return "Great story. Mean prospector."
        case "Finding Nemo":
            return "Cool animation, and funny turtles."
        case "The Lion King":
            return "Great songs."
        default:
            return "I dont' know!"
    }
};
```

Because we are defining a function, we can make use of the return keyword!
Make sure that what you return matches the case of the review text