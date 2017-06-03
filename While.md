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