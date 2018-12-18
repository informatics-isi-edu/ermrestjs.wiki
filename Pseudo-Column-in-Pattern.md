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

With the new syntax, our goal is to allow data-modelers to access more data and also let them define the list of foreign-keys to avoid adding unnecessary out-bound foreign-keys to the main request. So this will directly affect the performance. As we discussed in the issue, we are planning on introducing a new table-level annotation to define the data that you want to be available in any pattern environment within that table. It will allow you to define the pseudo-columns that you want to access their data. For backward-compatibility purpose you can also define the list of `fkeys` that will be accessible using the old `$fkeys.schema.constraint` syntax. To give you an example, assume that the following is your `logical-columns` annotations:

```
"tag:isrd.isi.edu,2018:logical-columns":{
  "detailed": {
    "columns": ["text_col", "jsonb_col", "array_col"],
    "fkeys": false,
    "sources": [
      {
        "source": [{"outbound": ["schema", "fk1_cons"]}, "f1_id"], 
        "entity": true, 
        "key": "all-outbound"
      },
      {
        "source": [{"inbound": ["schema", "fk2_cons"]}, "id"], 
        "entity": true, 
        "key": "entity_set"
      },
      {
        "source": [{"inbound": ["schema", "fk2_cons"]}, "id"], 
        "entity": true, 
        "aggregate": "array"
        "key": "entity_array_aggregate"
      },
      {
        "source": [{"inbound": ["schema", "fk2_cons"]}, "f2_text"], 
        "entity": false,
        "aggregate": "array" 
        "key": "scalar_array_aggregate"
      },
      {
        "source": [{"inbound": ["schema", "fk2_cons"]}, "f2_text"], 
        "entity": false,
        "aggregate": "array" 
        "key": "min_aggregate"
      }
    ]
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
  "all_outbound": {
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
  "entity_set": [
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
      "rowName": "row_1",
      "fkeys": {
        "schema": {
          "fk3_cons": {
            "values": {},
            "uri": {},
            "rowName": ""
          }
        },
      }
    }
  ],
  "entity_array_aggregate": [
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
  "scalar_array_aggregate": "t1, t2",
  "_scalar_array_aggregate": ["t1", "t2"],
  "min_aggregate": "t1",
  "_min_aggregate": "t1",
}
```


## Issues

There are still a few issues that we need to discuss.

1. Currently for the related entities (inline or not), we show a markdown-display mode. This is using the `table-display` that is define on the related entity. In that annotation you have access to the data of the related entity plus its outbound foreign-keys. To make sure we still going to have the same features in the entity set data we are going to include `$fkeys` as well. Should we? which foreign-keys should we include here? Do we allow data-modelers to define the fkeys for the pseudo-columns as well? do we derive it from the table that the pseudo-column is representing? If we're adding `fkeys` here, we should add it to `all-outbound` and `entity_array_aggregate` too (anywhere that is representing a row of data).

2. In this examples I used the current pattern that we have for raw and display values (assuming `col` is the name of column, `"col"` key name will return the display value and `"_col"` the raw value). We could change this to be more explicit. We could use two different key names of `raw` and display to distinguish them (`col.raw` returns raw and `col.display` returns the formatted value). But that would break the backward compatibility and almost all of the existing templates should change.

