##ERMrest.js
ERMrest.js is a JS library for REMrest services. It uses container-like objects (Schema, Table, Column...) and puts management methods on them. For example, `Schema.delete()` is used to delete this schema. The API sketch can be viewed here: https://github.com/informatics-isi-edu/ermrestjs/wiki/ERMrest-Programmatic-API-Sketch

##What to test
For now, only unit test is used in ermrest.js. Some examples of what might be tested:

1. Objects shall be created correctly. 

  - According to API, `delete()` method is expected to be defined on `Schema` object.

2. Methods shall generate correct URI path.
  - There is a `Schema` object with URI `https://dev.isrd.isi.edu/ermrest/catalog/1/schema/legacy`. When it is used to retrieve a `Table` object (using `Schema.getTable(‘dataset’)`), the `Table` object should initialize its URI to be `https://dev.isrd.isi.edu/ermrest/catalog/1/schema/legacy/table/dataset`.

##Fake Backend
Since we only want to unit test the front end, a fake backend is recommended (by AngularJS testing team). That means data returned from the server has to be manually defined in test files (.json).

Pros: 
-  A fake backend is faster than requesting to the server
-  It avoids testing things twice (assuming ERMrest backend service has been well tested)

Cons:
-  It's time-consuming to configure every scenario

##Tools and libraries used
- **Makefile**: to invoke NPM, Bower to install packages necessary for running tests and invoke Karma (which will run the tests).
- **NPM**: to install necessary NodeJS package, such as Karma and Bower.
- **Bower**: to install necessary JS libraries, such as Angular and jQuery.
- **Karma**: Karma is a JavaScript command line tool that can be used to spawn a web server which loads your application's source code and executes your tests. You can configure Karma to run against a number of browsers, which is useful for being confident that your application works on all browsers you need to support. Karma is executed on the command line and will display the results of your tests on the command line once they have run in the browser.
- **Jasmine**: Jasmine provides functions to help with structuring your tests and also making assertions.

More about Karma and Jasmine: https://docs.angularjs.org/guide/unit-testing

- **Angular**: AngularJS framework, installed by Bower
- **Angular-mocks**: provides `ngMock` module in AngularJS, used to inject and mock Angular services within unit tests, installed by Bower
- **jQuery**: to enable easier server returned data configuration
- **Travis CI**: to automatically run tests on Travis servers every time a commit is pushed

##File structure
Most of the test-related code have been written in `/test`. `/test/*.spec.js` are the test files, `test/karma.conf.js` is the conf file of Karma, `/test/mock_data/*.json` are fake backend data to be returned.

```sh
/ermrestjs
    /node_modules
    ...
    /test
        01.client.spec.js
        02.schema.spec.js
        karma.conf.js
        /mock_data
            catalog.1.schema.data.json
```
##Karma configuration
The tests will be run using (which is specified by Makefile and wrapped in `npm test`)
```sh
node_modules/.bin/karma start test/karma.conf.js
```
`karma.conf.js` specifies what browsers (Chrome, Firefox...) to be used to test, what files (libraries and test files) to be loaded in the browser and testing framework (Jasmine) to be employed, etc.

##How to write tests
####Including AngularJS modules
Ermrest.js will be wrapped in an AngularJS module `ERMrest` and configured to use AngularJS' service `$http` and `$q`.

In unit tests, modules `ERMrest` and `ngMock` are used. `ERMrest` provides the functionalities of ermrest.js, which is our testing target. `ngMock` exposes services like `$httpBackend` so that fake backend data can be mocked. The modules are included using:
```sh
beforeEach(module('ERMrest'));
```
####Injecting AngularJS services (dependencies)
After including the modules, we can utilize the services in them to write test. A heavily used service is `$httpBackend` which can be injected using:
```sh
beforeEach(inject(function ($injector) {
        $httpBackend = $injector.get('$httpBackend');
}
```
More on how to inject dependencies: https://docs.angularjs.org/api/ngMock/function/angular.mock.inject
####$httpBackend, flush() and JSONFixtures
#####$httpBackend
`$httpBackend` can be configured to respond requests with fake data. Code below shows how to configure fake data response for GET method requesting URL `http://sample/resource`:
```js

//Set up GET URL
$httpBackend.whenGET('http://sample/resource').respond({data: "Hello"});
//....
//requesting the set up URL
$http.get('http://sample/resource').then(function(response) {
    //response.data = "Hello"
});
```

#####flush()
`flush()` is used to resolve Promise (and other async operations) and is provided by `$httpBackend`.
```js
$httpBackend.whenGET('http://sample/resource').respond({data: "Hello"});
//....
//requesting the set up URL
$http.get('http://sample/resource').then(function(response) {
    //response.data = "Hello"
});
//resolve the Promise generated by $http.get()
$httpBackend.flush();
```
Without `$httpBackend.flush()`, the `response` will not be resolved and the mock data will not be retrieved. Usually when making async calls to server, JS would request first, wait for the server's response to arrive and then invoke the callback functions. In our tests, the mock data is always there but we still need a way to tell JS that the response has arrived. `flush()` is the `ngMock's` way of telling JS that the response has arrived and to resolve the Promise. More on `flush()`: https://docs.angularjs.org/api/ngMock/service/$httpBackend

#####JSONFixtures
Manually input the data (such as `{data: "Hello"}`) is cumbersome. `JSONFixtures` provides a way to respond a file as response. The previous code can be rewritten as:
```js
$httpBackend.whenGET('http://sample/resource').respond(getJSONFixture('catalog.1.schema.data.json'));
```
To set up fixtures requires some configuration in `karma.conf.js` (Karma's conf file) and some libraries be included (`jQuery`, `jasmine-jquery`). Comments in `karma.conf.js` are self-explanatory as to how to configure fixtures.

##Some thoughts
