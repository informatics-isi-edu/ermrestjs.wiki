We are planning to change the object that you can access to in your pattern annotations (`markdown_pattern`, `url_pattern`, etc.). In this document we will try to explain the change and compare the old and new syntax. 


## ERD
Assume the following is the ERD and we're writing these annotations for the table `main`.

![](https://dev.isrd.isi.edu/~ashafaei/wiki-images/pseudo_column_in_pattern.png)

## Old Syntax

Based on the given ERD, the following will be the object that you have access to in your annotation.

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

With the new syntax, our goal is to allow data-modelers to access more data and also let them define the list of foreign-keys to avoid adding unnecessary out-bound foreign-keys to the main request. So this will directly affect the performance. As we discussed in the issue, we are planning on introducing a new table-level annotation to define the data that you want to be available in any pattern environment within that table. It will allow you to define the pseudo-columns that you want to access their data. For backward-compatibility purpose you can also define the list of `fkeys` that will be accessible using the old `$fkeys.schema.constraint` syntax. To give you an example, assume that the following are annotations for `main` and `f2` tables:

```json
"tables": {
  "main": {
    "annotations": {
      "tag:isrd.isi.edu,2019:environments":{
        "definitions": {
          "columns": ["text_col", "jsonb_col", "array_col"],
          "fkeys": [["schema", "fk1_cons"]],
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
          "columns": true,
          "fkeys": true,
          "sourcekeys": [
            "all-outbound-custom-name", "entity_set-custom-name", "entity_array_aggregate-custom-name", 
            "scalar_array_aggregate-custom-name", "min_aggregate-custom-name"
          ]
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
          "fkeys": true,
          "sourcekeys": ["all_outbound_defined_on_f2"]
        }
      }
    }
  }
}
```

Therefore this will be the object that you have access to in your patterns:

```json
{
  "text_col": "test",
  "_text_col": "test",
  "jsonb_col": "\n{\"a\": 1\n}",
  "_jsonb_col": {
    "a": 1
  },
  "array_col": "1,234, 1,235, 1,236",
  "_array_col": [1234, 1235, 1236],
  "$fkey_schema_fk1_cons": {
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
        "$fkeys_schema_fk3_cons": {
           "values": {
             "f3_id": 1234,
             "_f3_id": 1234
           },
           "uri": {"detailed": ""},
           "rowName": ""
        },
        "all_outbound_defined_on_f2": {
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
- When a source is defining a row, alongside its columns value we should get all the all-outbound sources of that table that is defined on its list of environments. **TBD** the requirement currently is just for the related tables. But I feel like we should generalize this rule.
- The query generation in ermrestjs should be based on the unique hash-name that is generating based on source definition. This means if there are source definitions that look the same but data-modeler gave them different names should not generate multiple request. We should do one request but the same data should be available in those given key names.
- We should allow `sourcekey` in visible-columns and visible-foreign-keys. To allow users to refer to one of the existing environment definitions. `source` and `sourcekey` should not co-exist. We are going to consider that pseudo-column invalid if both of them are present.
- What's going to be available to the pattern is the union of visible-columns and "active" environments. 
  - **TBD** Does that mean that you can define `key` in visible-columns too? what about visible-foreign-keys?
- **TBD** We could turn the `sources` array into an object. This will remove the `key` from source definition. But what about the previous point?
  ```
   "definitions": {
     "sources": {
       "key": {"source": [{"inbound": ["schema", "constraint"]}]}
     }
   }
  ```
- **TBD** (Requires) There should be a way to inform ermrestjs that the data is now available and we can do the pattern rendering now. We need this because we want to have an indicator to show that the data is final and it won't be updated. We could render all the templates after getting any of the individual requests but that would be confusing since users won't know where the page is in its final state.
- **TBD** You should be able to define a pseudo-column with only display. But should source and display co-exist in a pseudo-column? We need this for the related entities. There should be a way to define the related table for the tabular mode. And also display for the markdown mode.
- **TBD** What's the point of having `columns` and `fkeys` in the definitions? If columns in the active set is defining a bigger list than the definitions, should we ignore them? 
- **TBD** For now, we decided flatten the $fkeys object. So that if it used to be `$fkeys.schema.constarint` will be changed to `$fkey_schema_constraint`.


