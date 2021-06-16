We should eventually add TypeScript to this project. I created this issue so we can keep track of our findings regarding that. We're not necessarily jumping into it and this is just a placeholder. 

## How we're currently doing things

### Build

Currently we're concatenating all the files under `js` folder into a `ermrest.js` file which has the following format:

```javascript
var ERMrest = (function (module) {
   
  // in different files we're using `module` to access the ERMrest "global" variable.


  return module;
})(ERMrest || {});
``` 

And then using `uglifyjs` we're creating the minified `ermrest.min.js` file. To make sure the `vendor` files are also bundled we're creating a `ermrest.vendor.min.js`. 

### Managing dependencies

To make sure the dependencies are properly injected in both browser and nodejs environments we're doing the following in [node.js](https://github.com/informatics-isi-edu/ermrestjs/blob/master/js/setup/node.js):

```javascript
if (typeof module === 'object' && module.exports && typeof require === 'function') {
  // ...
  
  ERMrest._moment = require('moment-timezone');
  
  // ...
  
} else {

  // ...

  // dynamically load dependencies if ermrest.min.vendor.js is not included
  loadScripts(
    [
      ermrestjsBuildVariables.ermrestjsBasePath + "ermrest.vendor.min.js"
    ],
    function() {
      ERMrest._moment = window.moment;

      // ... 
    }
  );

}

```

### Creating AngularJS factory

In the [`ng.js`](https://github.com/informatics-isi-edu/ermrestjs/blob/master/js/setup/ng.js) file we're creating proper AngularJS factories that are used in Chaise.


