## Section 4: Conditional If( ) / Then / Else statements

If statements are much like functions. They take some conditional arguments and then test those arguments. If the condition matches the assertion that we're testing, then we will excecute some code. The idea behind ``if()`` statements is that we are asking the program to test something.

so far we've seen arguments to 

### Booleans
Boolean logic is based on the idea of a binary difference between zero and one. Or in more english like logical terms a test of "true" and "false"

### Comparison Operators
Unlike when we set a variable using the = symbol, when we ask our browser to evaluate if two values are equal to each other we use ==.

* ``==`` equals
* ``!=`` does not equal
* ``<`` is less than
* ``<=`` is less than or equal to
* ``>`` is greater than
* ``>=``is greater than or equal to

[W3 Schools more complete reference](https://www.w3schools.com/js/js_comparisons.asp)

### ``if(){}``
When we write an if statement, it sort of looks like the *function* declarations that we've seen so far (except without the word *function* in front of it).

if statements can go inside your setup or your draw loop, depending on how you want them to behave.

for a simple test, consider this bit of code:

```
  if(x > width+100){
      x = -100;
  }
```
Here, we are asking computer take a look at variable named *x*, and see if the value of *x* is more than the width of our canvas plus 100 (or the width of our shape). This condition will not be met until our draw loop has incremented x enough times to get it there. Each time the draw loop lands on this check, if the condition is not met, it skips over anything code inside the curly braces. If the condition ever returns true however, the line of code inside the curly braces will execute.

Full example in context:

```javascript
var x = -100;

function setup(){
  createCanvas(640,480,P2D)
}

function draw(){
  frameRate(24);
  background(255,0, 200, 20); 

  push();  
    fill(random(255),random(255),random(255));
    stroke(255);
    strokeWeight(10);
    rect(width/2-25,height/2-25,50,50);
  pop();
   
  push();    
    noFill();
    stroke(random(150,250),255,0);
    strokeWeight(20);
    ellipse(x+=12, height/2+random(-5,5), 100, 100);
  pop();
    
  if(x > width+100){
      x = -100;
  }

}
```  
We are not restricted to one line instruction in an ``if()`` statement, we can put as many instructions as we want inside the curly braces. For example, we can make a new global variable called ``stroke_weight`` for our rect, and then also randomly change that value in our if statement when condition is met.

```javascript
var x = -100;
var stroke_weight = 0;

function setup(){
  createCanvas(640,480,P2D)
}

function draw(){
  frameRate(24);
  background(255,0, 200, 20); 

  push();  
    fill(random(255),random(255),random(255));
    stroke(255);
    strokeWeight(stroke_weight);
    rect(width/2-25,height/2-25,50,50);
  pop();
   
  push();    
    noFill();
    stroke(random(150,250),255,0);
    strokeWeight(20);
    ellipse(x+=12, height/2+random(-5,5), 100, 100);
  pop();
    
  if(x > width+100){
    x = -100;
    stroke_weight = random(30);
  }

}
```  
#### }else{ 

Else is sort of like the opposite of if. It is not necessary, but it is useful used in conjunction with if. The basic underlying logic is –whenever the condition that we want to test ***ISN'T TRUE***, do this other bit of code. But don't do it if our initial condition ***IS TRUE*** It cannot be used without a precluding if statement, and unlike if, there are no parenthesis or arguments.

In order to use them together, the syntax looks like this:

```javascript
if(condition){
  //do this if our condition is met
}else{
  //do something else
}

```
an example of changing the background color depending on which side of the screen our ellipse is on: 

```javascript
if(x < width/2){
  background(20,20,255,80);
}else{
  background(255,0, 200, 80);
}

```
Side note... for best results, don't call ``background()`` anywhere else in the script.

#### multiple if() statements before an else clause

Futhermore, we can check *multiple* conditions in a myriad of ways

```javascript
if(condition){
  //do this if our condition is met
}else if(second condition){
  //do this if our second condition is met – 
}else{
  //do something else
}
```

Although it's not terribly common to have lots and lots, it is possible to have as many else if statements as you want.

Also, depending on what conditions you are checking, the second if statement may happen if both conditions are true, OR if only the second condition is true. This is great, except in cases where you may want to be explicit about whether the first condition is met and/or the second condition is met.

### Logic Operators for multiple conditions ``if(condition_1 && condition_2)``

#### Logic Operators

* ``&&`` and
* ``||`` or

Consider an where we test if our ``ellipse();`` x location is greater than 1/3 of the canvas but less than 2/3 of the canvas:

```javascript
if(x > width/3 && x < width*2/3){
  background(20,20,255,80);
}else{
  background(255,0, 200, 80);
}
```