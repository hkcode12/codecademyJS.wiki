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
// -> var object = new Object(); 필수인지?

```
var object3 = new Object();
object3["name"] = "hans";
object3["age"] = 26;
```

## ??

Example

```
var friends = {};
friends.bill = {
  firstName: "Bill",
  lastName: "Gates",
  number: "(206) 555-5555",
  address: ['One Microsoft Way','Redmond','WA','98052']
};
friends.steve = {
  firstName: "Steve",
  lastName: "Jobs",
  number: "(408) 555-5555",
  address: ['1 Infinite Loop','Cupertino','CA','95014']
};

var list = function(obj) {
  for(var prop in obj) {
    console.log(prop);
  }
};

var search = function(name) {
  for(var prop in friends) {
    if(friends[prop].firstName === name) {
      console.log(friends[prop]);
      return friends[prop];
    }
  }
};

list(friends);
search("Steve");
```
https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/keys


1st try
```
var friends = {
    bill: {
        firstName: "Bill",
        lastName: "Gates",
        number: "(123) 456-7890",
        address: ['One Microsoft Way','Redmond','WA','98052']
        },
    steve: {
        firstName: "Steve",
        lastName: "Jobs",
        number: "(098) 765-4321",
        address: ['One Apple Way','Valley','SV','719183']
        }
};

// var list = function(
//     for (var key in friends) {
//         console.log(key);
//     }
// );
// *Missed try*

var list = function(obj) {
    for (var friend in friends) {
      console.log(friend);  
    }
};

var search = function(name) {
    for (var prop in friends) {
        if(friends[prop].firstName === name) {
            console.log(friends[prop]);
            return friends[prop];
        } else {
            console.log("There's no contact.");
        }
    }
};


// list();
// search("Steve");        
```


https://www.codecademy.com/courses/spencer-sandbox/0/4?curriculum_id=506324b3a7dffd00020bf661
1st & 2nd try

```
// var movies = {
//     "Toy Story 2": "Great story. Mena prospector.",
//     "Finding Nemo": "Cool animation, and funny turtles.",
//     "The Lion King": "Great songs."
// };

// var getReview = function (movie) {
//     for (var movie in movies) {
//         console.log(movies[]
    
//     return movies[]
// };
var movies = {};

movies.movie1 = {
    title: "Toy Story 2",
    review: "Great story. Mena prospector."
};
movies.movie2 = {
    title: "Finding Nemo",
    review: "Cool animation, and funny turtles."
};
movies.movie3 = {
    title: "The Lion King",
    review: "Great songs."
};

var getReview = function (movie) {
    for (var prop in movies) {
        if (movies[prop].title === movie) {
            console.log(movies[prop].review)
        } else {
            console.log("I don't know!")
        }
    }
};

getReview("The Lion King");
```

### properties ?