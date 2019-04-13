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
Calling this will begin running the specs in the order that they are defined in the configuration document. This order is determined by the order of the `spec_files` array in `jasmine.json`. Each spec file wraps the spec configuration with a call to `starter.spec.js#runTests`.

### Starter Spec
The first thing done when the specs have started, is to initialize `ermrest` with a call to `ermrest-init.js#init`. The rest of the execution is defining the first describe block and attaching the custom jasmine matchers we have defined in `jasmine-matchers.js`. Then the describe block is run and therefore its `beforeAll`, where all the schemas for the current specs are created using `ermrest-import.js#importSchemas`.

### Ermrest Init
This initializes `ermrest` and `ermrestJS`. Part of this initialization includes `ermrest-import.js` which is just initializing some functions. Note: ermrest import calls `ermrest-init.js#init` again but has no affect on the workflow of the tests. This Lops back to the above section in [Starter Spec](#starter-spec).

### Ermrest Import
Fetches the catalog/schema/table/entities configuration that is needed for `ErmrestDataUtils#createSchemasAndEntities` which will modify the catalog as necessary (ACLs and annotations) and then create all subsequent resources. This is the last point for setup before the specs are finally run.