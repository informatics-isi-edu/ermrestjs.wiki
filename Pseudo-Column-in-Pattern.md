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

- Entity Array aggregate:

```json
{
  "entity_arr_agg": [
    {
      "values": {
        "col": "1,234",
        "_col": 1234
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
        "col": "1,234",
        "_col": 1234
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
      "col": "1,234",
      "_col": 1234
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
  "col": "1,234",
  "_col": 1234,
  "array_col": "1, 2, 3",
  "_array_col": [1, 2, 3],
  "jsonb_col": "{\n\"test\": \"1\"}\n",
  "_jsonb_col": {
    "tes": "1"
  }
}
```

- Count/Min/Max aggregate:

```json
{
  "count_agg":2
}
```

In this examples I used the current pattern that we have for raw and display values (assuming `col` is the name of column, `"col"` key name will return the display value and `"_col"` the raw value). We could change this to be more explicit. We could use two different key names of `raw` and display to distinguish them (`col.raw` returns raw and `col.display` returnes the formatted value). But that would break the backward compatibility and almost all of the existing templates should change.