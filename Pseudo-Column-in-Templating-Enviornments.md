We are going to describe the set of changes that is required for [allowing pseudo columns in templating environments](https://github.com/informatics-isi-edu/ermrestjs/issues/617). With these changes we can access any pseudo column data in pattern annotations (`markdown_pattern`, `url_pattern`, etc.). For an easier explanation we are going to focus on an example. We are going to show the structure of object that is accessible through pattern annotations.

## Table of Contents

- [ERD](#erd): Relationship of tables used in this example
- [Old Syntax](#old-syntax): The available data in templating based on current implementation.
- [New Syntax](#new-syntax): Desired available data in templating.
- [Rules](#rules)
- [Integration with visible columns and visible fks](#integration-with-visible-columns-and-visible-fks)
- [default fkey syntax](#default-fkey-syntax): Old vs. new fkeys syntax.

## ERD
Assume the following is the ERD and we're writing these annotations for the table `main`.

![](https://dev.isrd.isi.edu/~ashafaei/wiki-images/pseudo_column_in_template_erd.png)

## Old Syntax

Based on the given ERD, the following will be the object available in templating environments.

```json
{
  "id": 1234,
  "_id": "1234",
  "text_col": "abc",
  "_text_col": "abc",
  "array_col": "1,234, 1,235, 1,236",
  "_array_col": [1234, 1235, 1236],
  "jsonb_col": "{\n\"test\": \"1\"}\n",
  "_jsonb_col": {
    "tes": "1"
  },
  "fk_to_f1": 1,
  "_fk_to_f1": "1",
  "$fkeys": {
    "schema": {
      "fk1_cons": {
        "values": {
          "id": 1,
          "_id": 1,
          "f1_text": "t",
          "_f1_text": "t"
        },
        "rowName": "row name of 1",
        "uri": {
          "detailed": "link to record"
        }
      }
    }
  }
}
```

To give you an example of what that means, the following are some ways of accessing this data:

```
{{{text_col}}} {{{_array_col}}}
{{{$fkeys.schema.fk1_cons.values.f1_int}}} {{{$fkeys.schema.fk1_cons.values._f1_int}}}
```


## New Syntax

With the new syntax, our goal are to allow data-modelers to 
- access pseudo-columns in templating environment, and 
- explicitly define the list of foreign-keys to address performance issue (e.g. use this feature to avoid adding unnecessary out-bound foreign-keys to the main request). 

As we discussed in the issue, we are planning on introducing a new table-level annotation `tag:isrd.isi.edu,2019:environments` to define the data that you want to be available in any pattern environment within that table. 
```
tag:isrd.isi.edu,2019:environments : {
  definition : {}, // define variable definition 
  active : {} // identify an active list of variables for different contexts
}
```
For backward-compatibility purpose you can also define the list of `fkeys` that will be accessible using the `$fkeys_schema_constraint` syntax. To give you an example, assume that the following are annotations for `main` and `f2` tables:

```
"tables": {
  "main": {
    "annotations": {
      "tag:isrd.isi.edu,2019:environments":{
        "definitions": {
          "columns": ["text_col", "jsonb_col", "array_col"], // or true for all columns; default is true
          "fkeys": [["schema", "fk1_cons"]], // or true for all outbound fks; default is true
          "sources": [
            {
              "source": [{"outbound": ["schema", "fk1_cons"]}, "f1_id"], 
              "entity": true, 
              "key": "all-outbound-custom-name"
            },
            {
              "source": [{"inbound": ["schema", "fk2_cons"]}, "id"], 
              "entity": true, 
              "key": "entity_set-custom-name"
            },
            {
              "source": [{"inbound": ["schema", "fk2_cons"]}, "id"], 
              "entity": true, 
              "aggregate": "array",
              "key": "entity_array_aggregate-custom-name"
            },
            {
              "source": [{"inbound": ["schema", "fk2_cons"]}, "f2_text"], 
              "entity": false,
              "aggregate": "array",
              "key": "scalar_array_aggregate-custom-name"
            },
            {
              "source": [{"inbound": ["schema", "fk2_cons"]}, "f2_text"], 
              "entity": false,
              "aggregate": "min",
              "key": "min_aggregate-custom-name"
            }
          ]
        },
        "active": {
          "*" : {
            "columns": true, // all columns defined in the env? 
            "fkeys": true, // all fks defined in the env?
            "sourcekeys": [ // contain any keys or just from the source list above? 
              "all-outbound-custom-name", "entity_set-custom-name", "entity_array_aggregate-custom-name", 
              "scalar_array_aggregate-custom-name", "min_aggregate-custom-name"
            ]
          }
        }
      }
    }
  },
  "f2": {
    "annotations": {
      "tag:isrd.isi.edu,2019:environments":{
        "definitions": {
          "fkeys": [["schema", "fk3_cons"]],
          "sources": [
            {"source": [{"outbound": ["schema", "fk3_cons"]}, "f3_id"], "key": "all_outbound_defined_on_f2"}
          ]
        },
        "active": {
          "*" : {
            "fkeys": true,
            "sourcekeys": ["all_outbound_defined_on_f2"]
          }
        }
      }
    }
  }
}
```

Therefore this will be the object that you have access to in templates written for table `main` (`visible-columns`, `visible-foreign-keys`, etc.):

```
{
  "text_col": "test",
  "_text_col": "test",
  "jsonb_col": "\n{\"a\": 1\n}",
  "_jsonb_col": {
    "a": 1
  },
  "array_col": "1,234, 1,235, 1,236",
  "_array_col": [1234, 1235, 1236],
  "$fkey_schema_fk1_cons": {  // requires refactoring annotation to flatten the new default key names (see issues below)
     "values": {
      "f1_id": 1234,
      "_f1_id": 1234,
      "f1_text": "t",
      "_f1_text": "t"
    },
    "uri": {
      "detailed": ""
    },
    "rowName": ""
  },
  "all_outbound-custom-name": {
    "values": {
      "f1_id": 1234,
      "_f1_id": 1234,
      "f1_text": "t",
      "_f1_text": "t"
    },
    "uri": {
      "detailed": ""
    },
    "rowName": ""
  },
  "entity_set-custom-name": [
    {
      "values": {
        "id": 1,
        "_id": 1,
        "fk_to_main": 1,
        "_fk_to_main": "1",
        "f2_text": "t1",
        "_f2_text": "t1",
        "$fkeys_schema_fk3_cons": { // through fkey definition; not available in arr_agg
           "values": {
             "f3_id": 1234,
             "_f3_id": 1234
           },
           "uri": {"detailed": ""},
           "rowName": ""
        },
        "all_outbound_defined_on_f2": { // through source definition; not available in arr_agg
          "values": {
            "f3_id": 1234,
            "_f_id": 1234
          },
          "uri": {"detailed": ""},
          "rowName": ""
        }
      },
      "uri": {
        "detailed": ""
      },
      "rowName": "row_1",
    }
  ],
  "entity_array_aggregate-custom-name": [
    {
      "values": {
        "id": 1,
        "_id": 1,
        "fk_to_main": 1,
        "_fk_to_main": "1",
        "f2_text": "t1",
        "_f2_text": "t1"
      },
      "uri": {
        "detailed": ""
      },
      "rowName": "row_1"
    }
  ],
  "scalar_array_aggregate-custom-name": "t1, t2",
  "_scalar_array_aggregate-custom-name": ["t1", "t2"],
  "min_aggregate-custom-name": "t1",
  "_min_aggregate-custom-name": "t1",
}
```


## Rules

- `"sourcekeys"` can be the name of column or fkeys too.
- **TBD** What's the point of having `columns` and `fkeys` in the definitions? If columns in the active set is defining a bigger list than the definitions, should we ignore them? 
- The query generation in ermrestjs should be based on the unique hash-name that is generated based on the source definition. This means that source definitions that look the same but data-modeler gave them different names, should not generate multiple request. We should do one request but the same data should be available in those given key names.
- We should allow `sourcekey` in visible-columns and visible-foreign-keys. To allow users to refer to one of the existing environment definitions. `source` and `sourcekey` should not co-exist and we are going to consider that pseudo-column invalid if both of them are present.
- **TBD** We could turn the `sources` array into an object. This will remove the `key` from source definition and will avoid the confusion that you can define `key` on any source-definition.
  ```
   "definitions": {
     "sources": {
       "key": {"source": [{"inbound": ["schema", "constraint"]}]}
     }
   }
  ```

## Integration with visible columns and visible fks
```
"tag:isrd.isi.edu,2016:visible-columns": {
  "detailed": [
      {
        "source": null, // source or sourcekey have to be defined
        "required_sourcekeys": ["key1"], // inform data dependency 
        "display": { 
          // All columns, fks defined in the main table active list, 
          // and required_sourcekeys are allowed in templating 
          "markdown_pattern": "<prefix>{{{key1.0.rowName}}} <suffix> {{{key1.0.values.RID}}}",
          "page_size" : 10,
          "row_order" : [{"column": col_name, "descending": true}]
        }
      },
      {
        "sourcekey": "key1"
      }
   ]
}
```


- **TBD** You should be able to define a pseudo-column with only display. But should source and display co-exist in a pseudo-column? We need this for the related entities. There should be a way to define the related table for the tabular mode. And also display for the markdown mode.
  - source and display are independent
  - source or sourcekey has to be defined (use for default)
- ermrestjs will make a union of active list and what's defined in visible-column and visible-fk-columns. 
- **TBD** (Requires) There should be a way to inform ermrestjs that the data is available and render the pattern. We need this because we want to have an indicator to show that the data is finalized and it won't be updated. We could render all the templates after getting any of the individual requests but that would be confusing since users won't know when the page has finished loading.
  - if required_sourcekeys is null, then the templating env only have access to all columns and fks defined in the main table active list. 
- display ordering: 
  - Native columns get displayed first 
  - All psuedo columns get 

## default fkey syntax
- **TBD** For now, we decided to flatten the $fkeys object. So that if it used to be accessible with `$fkeys.schema.constarint` syntax, we need to change it to `$fkey_schema_constraint`.
  - the current format is hierarchical and is not consistent with the self-defined key (which is flat). For consistency, can we change the syntax to be the flatten name?
```
{
  "text_col": "test",
  "_text_col": "test",
  ...
  "$fkey_schema_fk1_cons": {  // requires refactoring annotation to flatten the new default key names (see issues below)
     "values": {
      "f1_id": 1234,
      "_f1_id": 1234,
      "f1_text": "t",
      "_f1_text": "t"
    },
    "uri": {
      "detailed": ""
    },
    "rowName": ""
  }
  ...
}
vs
{
  "text_col": "test",
  "_text_col": "test",
  ...
  "$fkeys": {
    "schema": {
      "fk1_cons": {
        "values": {
          "id": 1,
          "_id": 1,
          "f1_text": "t",
          "_f1_text": "t"
        },
        "rowName": "row name of 1",
        "uri": {
          "detailed": "link to record"
        }
      }
    }
  }
  ...
}
```

## Other issues:
- When a source is defining a row, alongside its columns value we should get all the all-outbound sources of that table that is defined on its list of environments. **TBD** the requirement currently is just for the related tables. But I feel like we should generalize this rule.

## Examples (GUDMAP)
- displaying min TS and Max TS on the Gene Page
