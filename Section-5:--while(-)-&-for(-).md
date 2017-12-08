## Section 5: ``while()`` and ``for()`` Loops

###Section 5.a: ``while(){  }``

Similar to ``if()``, ``while()`` will also provide a conditional check against a logic condition. The difference is that with ``if()`` the check only happens as the code passes by the if statement in our draw loop, and excecutes whatever happens in that code block or whatever is in the else block depending on which conditions are met. Afterward, it continues on through the code that comes after those blocks if there is any, and eventually when it reaches the end of the ``draw()`` loop it starts over at the beginning of the ``draw()`` loop. 

On the otherhand with ``while()``, as long as the condition that we are checking are met, a ``while()`` loop will continue indefinitely, preventing any code outside of the scope of the ``while()`` block from excecuting. If the condition never changes, the program can be trapped forever. Sometimes you want this, but it can be a very serious pitfall. 


```
while(condition){
  do something until the condition is no longer met
}
```

An simple program with example of using ``while()`` in a way that is problematic:

```
function setup(){

}

function draw() {
  let my_condition = false;
  let my_counter = 0;
  
  while(my_condition != true){
    my_counter = my_counter + 1;  //as long as my_condition is false 
    console.log(my_counter);
  }

  if (my_counter > 20000){
    my_condition = true;
  }
}
```
So problematic it could even crash your browser window. The problem with this code is that despite the fact that the variable ``my_counter`` will keep incrementing, the program will never leave the while loop, and the logical test that we have on the next line to check if ``my_counter`` is greater than 20,000 will never be excecuted – thus leaving our poor variable my_counter to increment indefinitely until it runs out of memory and the browser crashes. A while loop that has no condition causing it to exit will run forever. Sort of like ``draw()``.

The same code with the ``if()`` statement inside the ``while()`` loop, ***will*** work however because our conditional check happens ***during our while condition***. 

```javascript
function setup(){

}

function draw() {
  let my_condition = false;
  let my_counter = 0;
  
  while(my_condition != true){
    my_counter = my_counter + 1;
    console.log(my_counter);
    if (my_counter > 20000){
      my_condition = true;
    }
  }
}
```

###Section 5.b: for( )
Sometimes, you just need to do something more than once, but only ``n`` number of times. Similar, but more commonly used than ``while()`` is the iterative ``for()`` loop. This is where programming really starts to get interesting. Unlike the potentially infinite ``while()`` loop, the ``for()`` loop takes a set of parameters that allow us finite control over how many times it runs. Each time it runs we also have a magical number that we can use if we want to (or not – totally optional).


```
for(var i = 0; i < 10; i++){
  console.log(i);
}
```

The above for loop will run exactly 10 times and then exit. Let's take a look at what is happening. 

Inside the parenthesis where we give ``for`` our parameters, we are declaring a new variable, (in this case ``i``, but it could be called anything), and i gets the value of zero. Then, in some slightly more confusing syntax, we check if i is less than 10 and if it is, we ``+ 1`` to the value of ``i``. This is sort of like an if statement with a built in counter that exits when it is reaches a maximum.

We can also start with any number, check against any number and use any math operator in the iterator;

```
for(var i = 100; i >= 0; i-=2){
  console.log(i);
}
```

notice a particularly confounding exception to the "var vs. let" rule. Use var inside of a ``for`` loop.
