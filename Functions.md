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