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