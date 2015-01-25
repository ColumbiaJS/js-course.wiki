[[◄ Back (Functions)|Functions]]

### Objects

JavaScript is an object-oriented language, but objects in JavaScript work quite differently than they do in other languages?

In JavaScript, an object is a collection of properties.  Every property in a JavaScript object has a key that can be represented by a string, and that key is unique.  You cannot have two properties with the same key. The key is used to retrieve the value of a given property:

```js
var dog = {
  breed: 'Golden Retriever', // we can either specify the key without quotes,
                             // in which case we can access the property using
                             // dot or bracket notation.  If we specify the property
                             // as a string with spaces in it than
                             // bracket notation must be used
  name: 'Cody'
};

console.log(dog.name);    // prints Cody
console.log(dog['name']); // also prints Cody
```

Creating objects in this way is called using an object initializer and the syntax is known as using object literal notation.  The exact syntax is:

```js
var obj = {
  property1:   value_1,   // property_# may be an identifier...
  2:            value_2,   // or a number... must be accessed with brackets obj[2]
  // ..., more properties here
  'property n': value_n }; // or a string... must be accessed with brackets obj['property n']
```

where obj is the name of the new object, each property is an identifier (either a name, a number, or a string literal), and each value is an expression whose value is assigned to the property.  For more on objects, see https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects

You can use dot or bracket notation to get or set the value of an object's property.

```js
dog.name = 'Repl';
console.log(dog.name);    // prints Repl
dog['name'] = 'Knuthy';
console.log(dog['name']); // prints Knuthy
console.log(dog.name);    // also prints Knuthy
```

You can delete an object property using the delete keyword:

```js
delete dog.name;          // this removes this property from the object
                          // you won't need this all that often
console.log(dog.name);    // prints undefined
```

Objects can inherit directly from other objects.