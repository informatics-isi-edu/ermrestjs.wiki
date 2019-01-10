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
"tag:isrd.isi.edu,2019:environments": {
  "columns": true, // list of columns. True means all the columns. False/undefined means no column.
  "fkeys": true, // list of fkeys. true means all the fkeys. False/undefined means no column.
   "sources": {} // an object, defining the available pseudo-columns. the key will be used for referring to them in template
}
```
For backward-compatibility purpose you can also define the list of `fkeys` that will be accessible using the `$fkeys_schema_constraint` syntax. To give you an example, assume that the following are annotations for `main` and `f2` tables:

```
"tables": {
  "main": {
    "annotations": {
      "tag:isrd.isi.edu,2019:environments":{
        "columns": ["text_col", "jsonb_col", "array_col"], // or true for all columns; default is true
        "fkeys": [["schema", "fk1_cons"]], // or true for all outbound fks; default is true
        "sources": {
          "all-outbound-custom-name": {
            "source": [{"outbound": ["schema", "fk1_cons"]}, "f1_id"], 
            "entity": true
          },
          "entity_set-custom-name": {
            "source": [{"inbound": ["schema", "fk2_cons"]}, "id"], 
            "entity": true,
          },
          "entity_array_aggregate-custom-name": {
            "source": [{"inbound": ["schema", "fk2_cons"]}, "id"], 
            "entity": true, 
            "aggregate": "array"
          },
          "scalar_array_aggregate-custom-name": {
            "source": [{"inbound": ["schema", "fk2_cons"]}, "f2_text"], 
            "entity": false,
            "aggregate": "array"
          },
          "min_aggregate-custom-name": {
            "source": [{"inbound": ["schema", "fk2_cons"]}, "f2_text"], 
            "entity": false,
            "aggregate": "min"
          }
        }
      }
    }
  },
  "f2": {
    "annotations": {
      "tag:isrd.isi.edu,2019:environments":{
        "columns": true,
        "fkeys": [["schema", "fk3_cons"]],
        "sources": {
          "all_outbound_defined_on_f2": {
            "source": [{"outbound": ["schema", "fk3_cons"]}, "f3_id"]}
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

## Integration with visible columns and visible fks
```
"tag:isrd.isi.edu,2016:visible-columns": {
  "detailed": [
      {
        "source": null, // source or sourcekey have to be defined
        "waitfor": ["key1"], // inform data dependency. List all keys (except columns) used in template 
        "display": { 
          // All columns defined in the main table active list, 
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


## Rules

- `sourcekey` can be defined in visible-columns and visible-foreign-keys. This will allow data-modelers to refer to one of the existing environment definitions. 
   -`source` and `sourcekey` should not co-exist and we are going to consider that pseudo-column invalid if both of them are present.
   - We are going to continue detecting duplicates. Duplicate detection should continue using the internal hash which is solely based on source definition (even if you use different `sourcekey`s, only one is allowed in visible-columns).

- Should `source` and `sourcekey` be optional?
  - visible-column: 2 options 
    - optional (preferred). If there is no `markdown_name` then column header is empty. If there is no `markdown_pattern`, the content is empty.  
    - `markdown_name` and `markdown_pattern` have to be defined if source/sourcekey is missing. 
  - visible-fk: either source or sourcekey needs to be defined (for simplicity and consistent experience of tabular mode).

- We should allow `display` and other visible-columns/fks attribute (`markdown_name`, etc.) in the definition list. If the same attribute is defined on the visible-column/fk, it will overwrite that attribute.
  - Column display heuristics:
    - Use the display defined on the visible_column/visible_fks definition.
    - Use the display defined on the environment definition.
    - Use the old display settings (scalar -> column-display, entity -> table-display, etc.).
  - Note: Record page supports both nested table and array_agg (not recommended). In the array_agg case, the array display is performed by the client side on the returned result. In the nested table case, this is used to formulate the server requests for row order and page size. Therefore, if the visible columns or visible fk definition has display defined, then it is overwriting the table-display definition for tabular mode. 

- In case of array aggregate and inline table in record, we should allow `row_order` and `page_size` in display settings.
  - When these attributes are defined for the nested table in detailed page, they will override the table-display too. They will affect both tabular and markdown displays.
  - Should we have these settings directly under the `display`? other options: `display.preformat`, `display.array_format`
  ```javascript
  "compact": [
    { 
      // source definition attributes
      "source": [],
      "entity": boolean,
      "aggregate": "ag_fn", 
      // available optional display attributes
      "markdown_name": "",
      "comment": "",
      "array_display": "csv" //olist, ulist, csv, raw
      // proposed attributes:
      "display": { // support for all columns and pseudo-columns (e.g. non-facet)
        "markdown_pattern": "",
        "array_display_mode": "csv" // currently these are defined under array_display, same level as source
        "array_format": { // only support for array_agg (both scalar and entity)
          "order": [],  // follow column order syntax. 
          "max_length": 1,
        }
      }
    }
  ],
  "filter": {
    // facet specific attributes:
    "choices": [],
    "ranges": [],
    "not_null": false,
    "open": false,
    "ux_mode": "", //choices, ranges, check_presence
    "hide_null_choice": false,
    "hide_not_null_choice": false,
    "bar_plot": {
      "n_bins": 1
    },
    "order": [ // only used for scalar facets. entity facets are honoring the row_order
      {"num_occurences": true, "descending": true},
      {"column": "col", "descending": false} // can be any column in the table that the scalar facet column is from
    ]
  }
  ```
  With this approach, we can later add other preformat settings to this object.

- The query generation in ermrestjs should be based on the unique hash-name that is generated based on the source definition. This means that source definitions that look the same but data-modeler gave them different names, should not generate multiple request. We should do one request but the same data should be available in those given key names.

- ermerstjs/chaise must dynamically determine which environment variables are used in order to get their data. Apart from the used environment variables, we have to generate requests for all the sources defined on visible-columns and visible-foreignkeys (depending on the app).

- For pseudo-columns that define an inline table in record page, we are going to get the data for all of its outbound foreignkeys too. We are going to use its environment list for getting this set of foreignkeys. there's no active list, so it will be all of them. What about performance? (_Refer to Example_)

- There should be a way to inform ermrestjs that the data is available and render the pattern. We need this because we want to have an indicator to show that the data is finalized and it won't be updated. We could render all the templates after getting any of the individual requests but that would be confusing since users won't know when the page has finished loading. For that, we have added the `waitfor` field. 
   - It's an array of dependencies. We are going to render the pattern as soon as we got the request for all the dependencies.
  - if it's null, then the templating env only have access to all columns defined in the main table. 
  - **TBD** should we still have access to all the fkeys too? is waitfor only for the secondary requests?

- display ordering (**TBD** since `waitfor` is only used for `display`, should we move it inside the display?): 
  1. All native and all-outbound columns without `waitfor` attribute.
  2. All columns that have `waitfor` attribute will be displayed gradually as soon as all their dependencies are finished getting the data.
  3. All pseudo-columns without `waitfor` and `display`.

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

## Examples (GUDMAP)
- displaying min TS and Max TS on the Gene Page
