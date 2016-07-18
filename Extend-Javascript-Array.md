# Problem
We want to create classes that are Array in nature, but have other methods and functionalities. In other words, we want to be able to add methods to Array class.

# Chosen Solution
We decided to go with the [easiest solution(Add Functions Directly)](#4-add-functions-directly) for now. If it wasn't sufficient enough, other options would be [Delegation](#2-delegation) and [Implementing Extend Function](#12-implementing-extend-function).

# Solutions

## 1. Subclass Array

### 1.1. ~~Extends~~
Using [extends](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends) we can easily implement subclasses

<span style="color:darkred">Cons:</span> 
  - It's not supported by [most of the browsers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends#Browser_compatibility).
<br/>

### 1.2. Implementing Extend Function
- Using the `goog.inherits` impelementation. We should first add [these](https://github.com/google/closure-library/blob/master/closure/goog/base.js#L2364,L2419) lines of code to our project, then
```javascript
function MyArray(){
  MyArray.base(this, 'constructor');
  
  this.extraFunction = function(){
    return "Extra";
  }
}
goog.inherits(MyArray, Array);

var arr = new MyArray();
arr.push(1,2);
console.log(arr.length);
console.log(arr.extraFunction());

```
- We can also use [this](https://github.com/chiragsanghvi/JavascriptSDK/blob/master/lib/extend.js#L71) function that chirag has implemented. It's similar to `goog.inherits`.

<span style="color:darkred">Cons:</span> 
  - Extra helper functions should be added to the implementation.
<br/>

### 1.3. ~~Extend Alternatives~~
- [This](http://perfectionkills.com/how-ecmascript-5-still-does-not-allow-to-subclass-an-array) article is pretty useful. In [here](https://github.com/jokeyrhyme/js-sub-array-tests/tree/master/lib) you can find the implementation of them.


<span style="color:darkred">Cons:</span> 
  - All of them are a bit complicated and not worth the effort.
  - Using these we can just create some Array-like objects, not subclassing or extending Array class.

<br/>

## 2. Delegation

Creating a wrapper class for arrays and implementing functions that we might need.

```javascript
function MyArray(){
  this._data = [];
  Array.prototype.push.apply(this._data, arguments);
}
MyArray.prototype = {
  constructor: MyArray,
  length: function(){
    return this._data.length;
  },
  push: function(){
    return Array.prototype.push.apply(this._data, arguments);
  },
  get: function(index){
    return this._data[index];
  } 
}
```
<span style="color:darkred">Cons:</span> 
- We have to define all the functions that we need.
<br/>

## ~~3. Modify Array Prototype~~

```javascript
Array.prototype.foo = function(){return "foo";}
var arr = [1,2,3];
console.log(arr.foo());

//using defineProperty:
//https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty
```
<span style="color:darkred">Cons:</span> 
- [Affects all Array objects.](http://stackoverflow.com/a/948379/1662057)
<br/>

## 4. Add Functions Directly
```javascript
var arr = [1,2,3];
arr.foo = function(){return "so easy";}
console.log(arr.foo());
```
<span style="color:darkred">Cons:</span> 
- It may cause some confusion with `for(var i in arr)`.
- We want a class that can be used in different places. This solution just works for a single object.