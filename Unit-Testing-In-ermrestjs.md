# Terminology
- Test Spec: Another name for [Test Suite](https://en.wikipedia.org/wiki/Test_suite). In jasmine terminology, test spec is a `describe` that can contains hierarchy of `describe` and multiple `it`.
- [Test Case](https://en.wikipedia.org/wiki/Test_case): The small unit tests. In definition each test spec contains several test cases. In jasmine terminology, test case can be several`it`, or a `describe` that contains several `it`.
- Schema: The exact schema that we have in ermrest. It contains the definition of all tables. For example this [file](https://dev.isrd.isi.edu/ermrest/catalog/1/schema/public) defines a schema.

# File Structure
All files that are related to automated testing can be found under [`test`](https://github.com/informatics-isi-edu/ermrestjs/tree/master/test) folder. UPPER CASE are actual developer-defined names while lower cases are literal values and should not be changed. You can have multiple of these UPPER CASE files and folders.

**Please exactly follow this file structure.**
```
test/
|-- specs
|   |-- SPEC_NAME
|   |   |-- conf
|   |   |   |-- SCHEMA_NAME
|   |   |   |   |-- data                # Data
|   |   |   |   |   `-- TABLE_NAME.json 
|   |   |   |   `-- schema.json         # Schema Definition
|   |   |-- SCHEMA_NAME.conf.json       # schema configuration files
|   |   `-- spec.js                     # include TEST_CASE.js files here                 
|-- support
|   `-- jasmine.json                    # change spec_files to include your spec
|-- utils
|   `-- ermrest-init.js
`-- jasmine-runner.js                   # run this file with node, to run all test specs
```

# How to write Tests

To write a new test case, use following instructions.

## 1. Configuration

You need to create a schema and data that will be used in your test cases. Use [this](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/specs/sample/product.conf.json) sample to setup your schema and data. Use the [File Structure](#file-structure) to create the apropriate conf folder. [Here](https://github.com/informatics-isi-edu/ermrestjs/tree/master/test/specs/sample/conf/product) is a sample conf folder and here is list of available options in `SCHEMA_NAME.conf.js`:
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
- If your test case is related to one of the currently implemented test specs,
  - If they can share the same schema, you can modify its schema to cover your case too and add your test case to the corresponding test spec (Instead of creating a new configuration and test spec).
  - Although it's preferable to not modify other schemas and create your very own schema that covers some specific test cases.


## 2. Test Spec
Now that you have your sample data, you can go ahead and create your unit tests. Create a `spec.js` file in the spec folder that you created using the following template. Take a look at [this](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/specs/sample/spec.js) example. 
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
            setup: require('./TEST_SPEC.conf.json'),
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
            setup: require('./TEST_SPEC.conf.json'),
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

**Don't forget to add your spec to `spec_files` in [`support/jasmin.json`](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/support/jasmine.json).**

Notes:
- Seperate specific test cases into different `it` functions.
- Avoid using too generic or too specific descriptions for test cases.

  ```javascript
  it('schema should use heuristics', function(){}); //too generic
  it('`schema_with_underline` displayname should be `schema with underline` because it has only `underline_space` in its `tag:misd.isi.edu,2015:display` annotation.', function(){}); //too specific
  it('schema should use name styles (`underline_space`, `title_case`) that are defined in its display annotations.', function(){}); //✓
  ```
- If your test case is not asynchronous, 
  - You don't need to specify `done` as the parameter of your callback in `it`. Leave it blank like [this](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/specs/sample/spec.js#L74,L77) function.
- If your test case is asynchronous,
  -  You have to put `done` as a paramater.  Don't forget to call the `done()` function at the end of your test csae. You can also call `done.fail()` to avoid other testcases from running. Take a look at [this](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/specs/sample/spec.js#L58,L72) example.
- You can find more info about how to write unit tests with jasmine in [its documentation page](http://jasmine.github.io/edge/introduction.html). 


# How To Run Tests

Before running the test cases you need to set `ERMREST_URL` and `AUTH_COOKIE`  environment variables.

```sh
export ERMREST_URL=YOUR_ERMREST_URL
export AUTH_COOKIE=YOUR_ERMREST_COOKIE
```

To execute test case run the following command

```sh
$ make test
```

This command internally invokes the `node test/jasmine-runner.js` script.

## How To Get Your AUTH_COOKIE

1. Open up [https://dev.isrd.isi.edu/chaise/search/](https://dev.isrd.isi.edu/chaise/search/) website. 
2. Login. The account that you are using must have delete and create access. We use this cookie to create and delete catalogs.
3. Open the Developer tools in your browser.
4. Go to the console section and write `$.cookie("webauthn")`.
6. voilà! :satisfied:

## Sample Enviroment Variables
```sh
export ERMREST_URL="https://dev.isrd.isi.edu/ermrest" # No trailing `/`
export AUTH_COOKIE="webauthn=PutYourCookieHere;"; # You have to put `webauthn=` at the beginging and `;` at the end.
```