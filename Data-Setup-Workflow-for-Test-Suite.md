This wiki page details the way the code in `emrestJS` interacts with [ErmrestDataUtils](https://github.com/informatics-isi-edu/ErmrestDataUtils).

### Jasmine Runner
The entry point for the test environment is generally `jasmine-runner.js`, the exception is when we want to run only a set of specific tests which means the entry point is `single-test-runner.js` instead. Both call `jasmine-wrapper.js#run` with the given configuration document
  - in the general case, this document is `jasmine.json`

### Jasmine Wrapper
In `jasmine-wrapper.js#run`, we check if it's travis or not because Travis requires some more setup, but both call `setRestrictedUserId()`. This function checks if you have the restricted auth user available to run tests as a user that doesn't have certain permissions and `runSpecs()` is called which just calls `jasmine-runner-utils.js#run`.

### Jasmine Runner Utils
In `jasmine-runner-utils.js#run`, we do the setup for the `Jasmine` library. The catalog object is then created. The catalog that is created is created with a default enumerate ACL `acls: { 'enumerate': ['*'] }`. Then the jasmine environment is executed (`Jasmine.exceute()`).
  - `Jasmine.loadConfig()`
  - `Jasmine.configureDefaultReporter()`
  - `Jasmine.addReporter()`
  - `Jasmine.onComplete()`

### Jasmine execute
Calling this will begin running the specs in the order that they were defined during configuration. This order is determined by the order of the `spec_files` array in `jasmine.json`.