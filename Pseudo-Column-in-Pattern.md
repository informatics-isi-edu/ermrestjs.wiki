In this document we will summarize what the object that is going to be available in mustache/handlebars environment look like. 

Currently this is how the object looks like:

```json
{
 "columnName": "formatted",
 "_columnName": "raw",
 "$fkeys": {
    "schema-name": {
      "constraint": {
        "values": {
          "columnName": "formatted",
          "_columnName": "raw"
        },
        "rowName": "",
        "uri": {
          "detailed": "link to record"
        }
      }
    }
  }
}
```
And these are a few examples of how you would access the data in your template:
```
{{{columnName}}} {{{_columnName}}}
{{{$fkeys.schema.constraint.values.RCT}}} {{{$fkeys.schema.constraint.values._RCT}}}
```

Since we are going to be explicit and define the key names ourself. We also propose being explicit about the raw vs. display value. So instead of `{{{column}}}` for display value you have to say `{{{column.display}}}`, and `{{{_column}}}` would change to `{{{column.raw}}}`. Therefore the whole structure of the object for different column types would look like the following:

- Entity Array aggregate:

```json
{
  "entity_arr_agg": [
    {
      "values": {
        "col": {
          "raw": {
            "v": "1"
          },
          "display": ""
        }
      },
      "uri": {
        "detailed": ""
      },
      "rowName": ""
    }
  ],
}
```

- Inline tables in record page:

```json
{
  "inline_entity_set": [
    {
      "values": {
        "col": {
          "raw": {
            "v": "1"
          },
          "display": ""
        }
      },
      "uri": {
        "detailed": ""
      },
      "rowName": "",
      "fkeys": {
        "schema": {
          "constraint": {
            "values": {},
            "uri": {},
            "rowName": ""
          },
        },
      }
    }
  ],
}
```

- All outbound entity:

```json
{
  "outbound_only": {
    "values": {
      "col": {
        "raw": {
          "v": "1"
        },
        "display": ""
      }
    },
    "uri": {
      "detailed": ""
    },
    "rowName": ""
  },
}
```

- Scalar array aggregate:
```json
  "scalar_arr_agg": [
    {
      "raw": 1,
      "display": 1
    }
  ],
}
```

- Scalar column:
```json
{
  "col": {
    "raw": 123,
    "display": "123" 
  },
  "array_col": {
    "raw": [1, 2, 3],
    "display": "1, 2, 3" 
  },
  "jsonb_col": {
    "raw": {
      "test": 1
    },
    "display": "{\"test\": 1}" 
  }
}
```

- Count/Min/Max aggregate:

```json
{
  "count_agg": {
    "raw": 2,
    "display": "2"
  }
}
```