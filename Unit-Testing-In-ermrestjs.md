# Unit Testing in ermrestjs

## File Structure
All files that are related to automated testing can be found under [`test`](https://github.com/informatics-isi-edu/ermrestjs/tree/master/test) folder.
```
test
|-- configuration
|   |-- *.spec.conf           # schema and data fiels
|   |   |-- data               
|   |   |   `-- table_name
|   |   |       `-- data.json   
|   |   `-- product.json
|   `-- *.conf.json            # Test configurations
|-- specs                      
|   |-- *.spec.js              # Test Suites(Specs)
|-- support
|   `-- jasmine.json
|-- utils
|   `-- ermrest-init.js
`-- jasmine-runner.js          # run this file with node, to run all test specs
```

## How to write Tests

To write a new test case, go through following instructions.

### 1. Configuration

First you need to create a schema and data that will be used in your testcases. Use [this](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/configuration/sample.spec.conf.json) sample to setup your schema and data. Put your data in the path that you specified in this file. Here are list of available options in this file:
```javascript
{
  "catalog": {
    //"id": 1  //existing id of a catalog 
  },
  "schema": {
    "name": "product",
    "createNew": true, // change this to false to avoid creating new schema 
    "path": "schema/product.json" // path of the schema json file in the current working directory folder 
  },
  "tables": {
    "createNew": true, // Mention this to be true to allow creating new tables 
  },
  "entities": {
    "createNew": true, // Mention this to be true to allow creating new entities 
    "path": "data/product", // This is the path from where the json for the entities will be picked for import 
  },
}
```

Things to consider while creating schema:
- Cover as much different scenarios as possible.
- Keep your schema as simple as possible.
- Use names that describe the situation you are trying to recreate. For instance if you are testing the annotations and you want to create a table with annotation 'x' just name the table `table_with_x`. This way we can easily look at the schema and understand which cases are covered in that schema.
- If your test case is related to one of the currently impemented test specs, you can modify its schema to cover your case too and add your test case to the corresponding test spec (Instead of creating a new configuration and test spec).


### 2. Test Spec
Now that you have your sample data, you can go ahead and create your unit tests. Create a new spec file under `test/specs`. Use `##.TESTNAME.spec.js` template for its name. [Here](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/specs/sample.spec.js) is an example and this is the skeleton of all our spec files:
```javascript

var includes = require(__dirname + '/../utils/ermrest-init.js').init();

var server = includes.server;
var ermRest = includes.ermRest;
var ermrestUtils = includes.ermrestUtils;

describe('In This Spec,', function () {
    var catalog_id, schemaName, schema, catalog;
    
    // This function should be present in all spec files. It will add sample database and configurations.
    beforeAll(function (done) {
        ermrestUtils.importData({
            setup: require('../configuration/YOUR_CONFIG.conf.json'),
            url: includes.url ,
            authCookie : includes.authCookie
        }).then(function(data) {
            catalog_id = data.catalogId;
            schemaName = data.schema.name;
            console.log("Data imported with catalogId " + data.catalogId);
            done();
        }, function(err) {
            console.log("Unable to import data");
            console.dir(err);
            done.fail();
        });
    });

    // TODO Test Cases


    // This function should be present in all spec files. It will remove the newly created catalog
    afterAll(function(done) {
        ermrestUtils.tear({
            setup: require('../configuration/YOUR_CONFIG.conf.json'),
            catalogId: catalog_id,
            url:  includes.url ,
            authCookie : includes.authCookie
        }).then(function(data) {
            done();
        }, function(err) {
            console.log("Unable to import data");
            console.dir(err);
            done.fail();
        });
    })
});
```
The `beforeAll` function is used to create the schema and import data. `afterAll` deletes them. You need to change `YOUR_CONFIG.conf.json` to point out to the configuration file you created in previous step.

Things to consider:
- Seperate specific test cases into different `it` functions.
- Avoid using too generic or too specific descriptions for test cases.

  ```javascript
  it('schema should use heuristics', function(){}); //too generic
  it('`schema_with_underline` displayname should be `schema with underline` because it has only `underline_space` in its `tag:misd.isi.edu,2015:display` annotation.', function(){}); //too specific
  it('schema should use name styles (`underline_space`, `title_case`) that are defined in its display annotations.', function(){}); //✓
  ```
- You can find more info about how to write unit tests with jasmine in [its documentation page](http://jasmine.github.io/edge/introduction.html). 


## How to run Tests

Before running the test cases you need to set `ERMREST_URL` and `AUTH_COOKIE`  environment variables.

```sh
export ERMREST_URL=YOUR_ERMREST_URL
export AUTH_COOKIE=YOUR_ERMREST_COOKIE
```
> Make sure the account you are using has create and delete access.

To execute test case run the following command

```sh
$ make test
```

This command internally invokes the `node test/jasmine-runner.js` script.