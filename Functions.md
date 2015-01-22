Now that we've reviewed the basic features of the JavaScript language, and saw some pretty complicated functions in class, let's take a step back and focus on creating some very simple, useful functions that we can keep as reference points as functions get more complicated.

Functions can be created either with a function declaration or with a function expression.

This is a function declaration:

```js
function add(a, b) {
  var sum = a + b;
  console.log('The sum is ' + sum);
  return sum;
} 
```

This is a function expression:
```js
var add = function(a, b) {
  var sum = a + b;
  console.log('The sum is ' + sum);
  return sum;
};
```

The function here is anonymous - it doesn't have a name associated with it.  The variable add will now reference a function which does the same computation and returns the same result as the add function we declared above.  We could, if we wanted to, also name this function:

```js
var add = function namedAddFunction(a, b) {
  var sum = a + b;
  console.log('The sum is ' + sum);
  return sum;
};
```

Since functions can be passed around in the same way that other values can be passed around in JavaScript, we can just assign functions to variables as we see fit.

Let's build a calculator from the ground up, starting with a few of the functions we might need:

```js
function add(a, b) { return a + b; }
function subtract(a, b) { return a - b; }
function divide(a, b) { return a / b; }
function multiply(a, b) { return a * b; }
```

Now what if we wanted to store these functions in some kind of calculator object?  In many languages, this is where we would want to create a Calculator class, but not in JavaScript.  In JavaScript there are several ways to do this.  One way is to create a Calculator function with properties to functions used to carry out the desired computations.  Here we use `this` to refer to the Calculator object that has been created and `new Calculator()` to create a new calculator object.

```js
// when we declare a function by beginning with the function keyword,
// we don't use a semicolon at the end of the function definition
// at all other times we do
function Calculator() {
  this.lastResult = null; // notice the ;
  this.add = function(a, b) { return a + b; }; // notice the ;
  this.subtract = function(a, b) { return a - b; };
  this.divide = function(a, b) { return a / b; };
  this.multiply = function(a, b) { return a * b; };
}

var calc = new Calculator();

calc.add(3,2));  // this will equal 5
calc.subtract(3,2));  // this will equal 1
calc.divide(3,2));  // this will equal 1.5
calc.multiply(3,2));  // this will equal 6
```