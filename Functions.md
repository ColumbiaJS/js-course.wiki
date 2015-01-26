[[◄ Back (The Basics)|The Basics]] `      ` [[Next (Objects) ►|Objects]]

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

var calc = new Calculator(); // create a new calculator object

calc.add(3,2));       // this will equal 5
calc.subtract(3,2));  // this will equal 1
calc.divide(3,2));    // this will equal 1.5
calc.multiply(3,2));  // this will equal 6
```

In JavaScript, when we use the new keyword with a function to create a new object, this object's prototype is set to that function's prototype, so another way to accomplish the same thing would be to add our calculating "methods" to the Calculator function's prototype:

```js
function Calculator() {}              // here our function definition is empty

// we use the calculator prototype to add the desired functionality to Calculator
Calculator.prototype.add = function(a, b) { return a + b; };
Calculator.prototype.subtract = function(a, b) { return a - b; };
Calculator.prototype.divide = function(a, b) { return a / b; };
Calculator.prototype.multiply = function(a, b) { return a * b; };

// and everything will now work exactly the same way as before
var calc = new Calculator();

calc.add(3,2));       // this will equal 5
calc.subtract(3,2));  // this will equal 1
calc.divide(3,2));    // this will equal 1.5
calc.multiply(3,2));  // this will equal 6
```

Ok, great, well then what's the difference?  One difference is that a function's prototype has access to that function's `this` property, but it doesn't have access to variables set inside the function itself.  Let me show you what I mean.  Consider the case where we want our Calculator function to store the last result calculated.  How can we do this?

```js
function Calculator() {
  this.lastResult = null;
  // notice that whenever we use more than one line we keep the
  // opening braces on the right and start indented on the next line
  this.add = function(a, b) {
    var result = a + b;
    this.lastResult = result;
    return result;
  }; // notice the ;
  this.subtract = function(a, b) {
    this.lastResult = a - b; // we could also just set last result
                             // immediately and return it
    return this.lastResult;
  };
  this.divide = function(a, b) {
    // we could even set this.lastResult in our return but this is
    // much less clear
    return this.lastResult = a / b;
  };
  // and making it one line makes it even less clear!
  this.multiply = function(a, b) { return this.lastResult = a * b; };
}  // no ; here

var calc = new Calculator();

calc.lastResult;     // null
calc.add(3,2));      // 5
calc.lastResult;     // 5
calc.subtract(3,2)); // 1
calc.lastResult;     // 1
calc.divide(3,2);    // 1.5
calc.lastResult;     // 1.5
calc.multiply(3,2);  // 6
calc.lastResult;     // 6
```

We could also set the lastResult variable using `this`, as above, and then access it in our function's prototype:

```js
function Calculator() {
  this.lastResult = null;
}

Calculator.prototype.add = function(a, b) {
  var result = a + b;
  this.lastResult = result;
  return result;
};
Calculator.prototype.subtract = function(a, b) {
  this.lastResult = a - b;
  return this.lastResult;
};
Calculator.prototype.divide = function(a, b) {
  this.lastResult = a / b;
  return this.lastResult;
};
Calculator.prototype.multiply = function(a, b) {
  this.lastResult = a * b;
  return this.lastResult
};

var calc = new Calculator();

calc.lastResult;     // null
calc.add(3,2));      // 5
calc.lastResult;     // 5
calc.subtract(3,2)); // 1
calc.lastResult;     // 1
calc.divide(3,2);    // 1.5
calc.lastResult;     // 1.5
calc.multiply(3,2);  // 6
calc.lastResult;     // 6
```

This works exactly the same way as before.

Another way to achieve the same effect is to store the lastResult in a variable set inside the Calculator function and then access that variable from outside the function using a getter function:

```js
function Calculator() {
  var lastResult = null; // this variable is not a property of the
                         // object returned from new Calculator()
                         // so we cannot access it from outside the
                         // function

  // we need to use an accessor function like this to get it
  this.getLastResult = function () { return lastResult; };
  this.add = function(a, b) {
    var result = a + b;
    lastResult = result; // we no longer use this to set lastResult,
    return result;
  }; // notice the ;
  this.subtract = function(a, b) {
    lastResult = a - b; // we could also just set last result
                             // immediately and return it
    return lastResult;
  };
  this.divide = function(a, b) {
    // we could even set lastResult in our return but this is
    // much less clear
    return lastResult = a / b;
  };
  // and making it one line makes it even less clear!
  this.multiply = function(a, b) { return lastResult = a * b; };
}  // no ; here

var calc = new Calculator();

calc.getLastResult();  // null
calc.add(3,2);         // 5
calc.getLastResult();  // 5
calc.subtract(3,2);    // 1
calc.getLastResult();  // 1
calc.divide(3,2);      // 1.5
calc.getLastResult();  // 1.5
calc.multiply(3,2);    // 6
calc.getLastResult();  // 6
```

In other words, here we no longer have a `calc.lastResult` property available to us, since the lastResult is not set on `this` but is instead a simple variable inside of the function's scope.  The only way to access it is to provide a function that is set on the function's `this` property and use that function, `getLastResult()`, to get the value of the lastResult variable.

Doing it this way has the advantage of "hiding" that value from the user so that they can't change the value of lastResult (either accidentally or intentionally) except by using one of the calculator's functions, they can only ask for its value.  This won't work, however, if we try to use the prototype property to set up the functionality we need:

```js
function Calculator() {
  var lastResult = null; // this variable is not accessible outside
                         // this function
}

// NONE OF THESE FUNCTIONS WILL WORK, SINCE THEY ONLY HAVE ACCESS
// TO PROPERTIES OF THE CALCULATOR FUNCTION (ACCESSED BY this)
// AND NOT TO VARIABLES STORED WITHIN THE FUNCTION ITSELF
Calculator.prototype.getLastResult = function() {
  return lastResult; // this causes an error at compile time
};
Calculator.prototype.add = function(a, b) {
  var result = a + b;
  lastResult = result;
  return result;
};

// we can no longer create a new Calculator objects without causing a
// reference error (lastResult is not defined)
// var calc = new Calculator();
```
