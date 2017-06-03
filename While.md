Brevity is the soul of programming

var bool = 1;

while(bool){
    console.log("Less is more!");
    bool = 0;
}



while(condition){
    // Do something!
}



//Remember to set your condition outside the loop!

var count = 0;
var loop = function(){
	while(count < 3){
		//Your code goes here!
		console.log("I'm looping!");
		count++;
	}
};

loop();



//Remember to make your condition true outside the loop!
var a = 1
var soloLoop = function(){
  //Your code goes here!
  while(a > 0) {
      console.log("Looped once!");
      a-=1;
  }
};

soloLoop();



var abc = function() {
    for (var i = 1; i < 10; i++) {
        console.log("for loop test!");
    }
}
abc();    


var i = 1;
var def = function() {
    while(i < 10) {
        console.log("while loop test!");
        i++;
    }
};
def();


## do/while
var getToDaChoppa = function(){
  // Write your do/while loop here!
  do {
      var i = false;
      console.log("once" + i);
  } while(i);
};

getToDaChoppa();



## for, while, do/while loop syntax

Remember your loop syntax!

### For example:

for (var i = 1; i < 11; i++) {
    // Prints numbers 1 - 10
    console.log(i);
}

### While example:

var condition = true;
while(condition) {
    console.log("Hello!");
    // Avoid infinite loops!
    condition = false;
}

### Do/while example:

// Can be false from the start, since
// do/while runs at least one time
var condition = false;
do {
    console.log("I'm printed once!");
} while(condition);


## Final

// Write your code below!

for (var i = 1; i < 10; i++) {
    console.log(i);
}


var count = 1;
var def = function() {
    while(count < 10) {
    console.log("This is while test");
    count++;
    }
}
def();



var falseparta = false;
do {
    console.log("This is " + falseparta);
} while(falseparta);