The stylecow parser converts a string with css code to an object oriented structure. Each object represents a css element (a rule, a declaration, a value, a selector, etc) and it's like an array, containing children. Let's take, for example, the following code:

```css
body {
    font-family: Arial, Helvetica;
    color: black;
    margin: 10px 20px;
}
```

The object oriented representation is:

```
Root
  0. Rule
     0. Selector
        0. Keyword: body
     1. Declaration: font-family
        0. Value
           0. Keyword: Arial
        1. Value
           0. Keyword: Helvetica
     2. Declaration: color
        0. Value
           0. Keyword: black
     3. Declaration: margin
        0. Value
           0. Keyword: 10px
           1. Keyword: 20px
```

Because all objects extend the Array.prototype you can iterate with the css code in the following way:

```js
var stylecow = require('stylecow');
var code = stylecow.parseFile('styles.css');

console.log(code.type); //Root
console.log(code[0].type); //Rule
console.log(code[0][0].type); //Selector
console.log(code[0][1].type); //Declaration
console.log(code[0][1].name); //font-family

//you can use all Array.prototype methods to iterate with the code (forEach, some, every, filter, etc)
code.forEach(function (child) {
    console.log(child.type);
});

var hasSelector = code[0].some(function (child) {
    return child.type === 'Selector';
});

if (hasSelector) {
    console.log('The first rule has a selector');
}
```

There are also several extra methods to manipulate and traversing the css elements:

## .is()

Check whether the element matches with the provided conditions. The conditions are defined in an object with the following properties:

* type: to test the element type (Rule, Declaration, Function, etc)
* name: to test the element name (some elements like Rule or Selector has not name)
* vendor: to test the element vendor prefix

Usage example:

```css
body {
    border-radius: 3px;
    font-size: 1em;
    border-color: rgba(2, 34, 255, 0.5);
    border-radius: 4px;
}
```

```js
//Parse the code:
var code = require('stylecow').parseFile('styles.css');

//Get the first rule:
var rule = code[0];

//Check the declarations named "border-radius" in the rule
rule.forEach(function (child) {
   console.log(child.is({type: 'Declaration', name: 'border-radius'}));
});

/*
true
false
false
true
*/
```

You can provide also arrays to search between various values or even a regular expression:
```js
//Check if the declarations are border-radius or font-size:
rule.forEach(function (child) {
   console.log(child.is({type: 'Declaration', name: ['border-radius', 'font-size']}));
});

/*
true
true
false
true
*/

//Check if the declarations starts by "border-"
rule.forEach(function (child) {
   console.log(child.is({type: 'Declaration', name: /^border-/'}));
});

/*
true
false
true
true
*/

```

## .search()

Searches and returns elements from the css tree. The conditions are provided in the same way than `.is()`:

```css
body {
    border-radius: 3px;
    background-color: rgba(2, 34, 255, 0.5);
}
```

```js
//Parse the code:
var code = require('stylecow').parseFile('styles.css');

//Search all declarations:
var result = code.search({type: 'Declaration'});
console.log(result.length); //2

//Search all declarations with name "border-radius"
var result = code.search({type: 'Declaration', name: 'border-radius'});
console.log(result.length); //1

//Search all rgba functions and change its name to "myRgba":
code.search({type: 'Function', name: 'rgba'}).forEach(function (fn) {
    fn.name = 'myRgba';
});
```

The array returned by `search` is an instance of Collection, that provides the method `search`, `searchFirst`, `has`, `children`, `childrenFirst` and `hasChild`, to allow chaining various searches:

```js
//Search all rgba functions inside background-color:
var result = code.search({type: 'Declaration', name: 'background-color'}).search({type: 'Function', name: 'rgba'});
console.log(result.length); //1

//Search all rgba functions inside border-color declarations:
var result = code.search({type: 'Declaration', name: 'border-color'}).search({type: 'Function', name: 'rgba'});
console.log(result.length); //0
```

## .clone()

Creates an returns a copy of the element:

```js
var rule = code[0];
var newRule = rule.clone();
```

## .cloneBefore()

It's like `.clone()` but insert the cloned element just before the original. For example, let's say we have the following css code:

```css
body {
    border-radius: 3px;
}
```
And we want to add the `-webkit-` vendor prefix. With stylecow we can do:

```js
//Parse the code:
var code = require('stylecow').parseFile('styles.css');

//Search all border-radius declarations:
code.search({type: 'Declaration', name: 'border-radius'}).forEach(function (borderRadius) {

    //Create a clone just before:
    var webkitBorderRadius = borderRadius.cloneBefore();

    //Modify the name to add the vendor prefix:
    webkitBorderRadius.name = '-webkit-' + webkitBorderRadius.name;
});
```

Now, the result code is:

```css
body {
    -webkit-border-radius: 3px;
    border-radius: 3px;
}
```

## .cloneAfter()

It's like `.cloneBefore()` but insert the cloned element just after the original

## .index()

Returns the position of the element in its parent.

## .next()

Returns the next sibling item. If the current item is the latest, returns `undefined`. For example:

```css
body {
    color: blue;
    font-size: 1em;
}
```

```js
//Parse the code:
var code = require('stylecow').parseFile('styles.css');

//Search the first "color" declaration
var declaration = code.searchFirst({type: 'Declaration', name: 'color'});

console.log(declaration.name); //color
console.log(declaration.next().name); //font-size
```

## .prev()

Returns the previous sibling item. If the item is the first, returns `undefined`.



