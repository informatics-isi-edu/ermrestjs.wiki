## Alternative Table

By using [`table-alternatives` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-table-alternatives), data modelers can define alternative table (or view) for different contexts. By definition, the table that you are adding this annotation to will be the base table and all the listed tables are alternative tables for this base table ([Link to the initial issue](https://github.com/informatics-isi-edu/ermrestjs/issues/170)).

The following are constraints for alternative tables:

1. Alternative tables cannot have any inbound foreignkeys.
2. A base table cannot be an alternative table for other base tables (i.e. flat 2-level forest).
3. Alternative table has exactly one base table.
4. Alternative table must have exactly one not-null unique key that is a foreign key to the base table.
5. All alternative tables associated with the base table have not-null unique keys that are foreign keys to the SAME primary keys of the base table.

## ERMrestJS Restrictions

Some of the ERMrestjs APIs are working based on relationship of different tables. For instance the related entities, and faceting APIs. In these cases, we should have extra logic to deal with alternative tables.

## Related Entities

- Alternative tables should not be considered as related entites of the base table.
- Since alternative table cannot have any inbound foreignkeys, the related entities for an alternative table always returns an empty list (In the future we can change this behaviour to return the related entities of the base table).


## Faceting

In chaise, we are using `compact` context for recordset app, which has the faceting features. If you have defined an alternative table for `compact` context and navigate to the base table, the facet list comes from the list defined on the alternative table. Therefore you have to define the facet list on the alternative table.

If the annotation was not defined, ermrsetjs will apply the following logic for generating the facet list:

   1. Create facet for visible columns in `compact` context.
   2. Create facet for related entities in `detailed` context. 
        - If we don't have any alternative tables for `detailed` context: Create facets for related entities of the main table.
        - If we have alternative table defined for `detailed` context: Since alternative tables don't have any related entities, no extra facet control will be added.

As an example, take a look at the following schema definition. In this example, table `base` has a related table `related_table`, and an alternative table in `compact` context called `compact alt`. As you can see, we have defined the facet list on the alternative table, and the path starts from `compact alt`. This is the facet list that would be created in different scenarios:

1. [Current scenario](https://dev.isrd.isi.edu/~ashafaei/chaise/recordset/#34126/schema:base): `col` (`base` table) - `related_ID` (`related_table` table) - `compact col` (`comp alt` table)
2. [Without faceting annotation, having alternative table for `detailed`](https://dev.isrd.isi.edu/~ashafaei/chaise/recordset/#34155/schema:base):`compact col` (`comp alt` table)
2. [Without faceting annotation, without alternative table for `detailed`](https://dev.isrd.isi.edu/~ashafaei/chaise/recordset/#34150/schema:base): `compact col` (`comp alt` table) - `related_ID` (`related_table` table).

```json
{
    "schema_name": "schema",
    "tables": {
        "base": {
            "kind": "table",
            "table_name": "base",
            "schema_name": "schema",
            "column_definitions": [
                {
                    "name": "ID",
                    "type": {
                        "typename": "serial4"
                    }
                },
                {
                    "name": "col",
                    "type": {
                        "typename": "text"
                    }
                }
            ],
            "keys": [{"unique_columns": ["ID"]}],
            "annotations": {
                "tag:isrd.isi.edu,2016:table-alternatives": {
                    "compact": [ "schema", "compact alt"]
                }
            }
        },
        "related_table": {
            "kind": "table",
            "table_name": "related_table",
            "schema_name": "schema",
            "column_definitions": [
                {
                    "name": "related_ID",
                    "type": {
                        "typename": "serial4"
                    }
                }
            ],
            "keys": [{"unique_columns": ["related_ID"]}],
            "foreign_keys": [
                {
                    "names": [
                        ["schema", "related_fk_to_base"]
                    ],
                    "foreign_key_columns": [
                        {
                            "table_name": "related_table",
                            "schema_name": "schema",
                            "column_name": "related_ID"
                        }
                    ],
                    "referenced_columns": [
                        {
                            "table_name": "base",
                            "schema_name": "schema",
                            "column_name": "ID"
                        }
                    ]
                }
            ]
        },
        "compact alt": {
            "kind": "table",
            "table_name": "compact alt",
            "schema_name": "schema",
            "column_definitions": [
                {
                    "name": "ID",
                    "type": {
                        "typename": "serial4"
                    }
                },
                {
                    "name": "compact col",
                    "type": {
                        "typename": "text"
                    }
                }
            ],
            "keys": [{"unique_columns": ["ID"]}],
            "foreign_keys": [
                {
                    "names": [
                        ["schema", "alternative_fk_to_base"]
                    ],
                    "foreign_key_columns": [
                        {
                            "table_name": "compact alt",
                            "schema_name": "schema",
                            "column_name": "ID"
                        }
                    ],
                    "referenced_columns": [
                        {
                            "table_name": "base",
                            "schema_name": "schema",
                            "column_name": "ID"
                        }
                    ]
                }
            ],
            "annotations": {
                "tag:isrd.isi.edu,2016:visible-columns": {
                    "filter": {
                        "and": [
                            {
                                "source": [
                                    {"outbound": ["schema", "alternative_fk_to_base"]}, 
                                    "col"
                                ], 
                                "markdown_name": "Column in Main Table"
                            },
                            {
                                "source": [
                                    {"outbound": ["schema", "alternative_fk_to_base"]}, 
                                    {"inbound": ["schema", "related_fk_to_base"]},
                                    "related_ID"
                                ], 
                                "markdown_name": "Related Entity"
                            },
                            {
                                "source": "compact col",
                                "markdown_name": "Column in Alternative Table"
                            }
                        ]
                    }
                }
            }
        }
    }
}
```