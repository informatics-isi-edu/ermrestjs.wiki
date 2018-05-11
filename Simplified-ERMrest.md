In this document we try to summarize some parts of ERMres and how ERMrestJS is communicating with it. We try to keep the explanation simple and short. To find more about ERMrest you can refer to the [ERMrest repository and documents](https://github.com/informatics-isi-edu/ermrest).

> - This document is written by ERMrestJS/Chaise developers and from the point of view of these applications. Some of the points that we are explaining here might not be the complete set of features in ERMrest. The terminology used to explain some parts might not be what is exactly used in ERMrest, but we tried to keep it aligned as much as possible. The point of this document is to provide a simple ERMrest explanation.

## Introduction

ERMrest (rhymes with "earn rest") is a general relational data storage service for web-based, data-oriented collaboration. It allows general entity-relationship modeling of data resources manipulated by RESTful access methods.

## Terminology

To find the complete list of terminologies in ermrest please refer to [this document](https://github.com/informatics-isi-edu/ermrest/blob/master/api-doc/index.md#graph-of-web-resources), in the following we will explain some of them.

- **Catalog**: a particular dataset. A catalog can have multiple schemas.
- **Schema**: entire data model of a dataset. A schema can have multiple tables. In ermrest, schemas can be defined with a JSON object. To find some examples please refer to schema document
- **Model Annotation**: machine-readable documentation. In other words, in some cases we want to tell the client (in our case ermrestjs/chaise) to interpret the model in a different way. The annotations don't affect the behavior of ERMres but merely inform clients about intended use beyond that captured in the entity-relationship model. For example, assume that you don't want to change the column name in database, but you want users to see another name for the column. You could use apporpriate annotations to achieve this. For more information please refer to [annotation document in ermrest](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md).
- **Entity**: a set of data tuples corresponding to a (possibly filtered) table.
- **Attribute**: a set of data tuples corresponding to a (possibly filtered) projection of a table
- **Attribute group**: a set of data tuples corresponding to a (possibly filtered) projection of a table grouped by group keys. 


## Schema Document
You can define all of your models in your schema (table, column, foreignkey) in a JSON object. We don't want to go into detail of what are the different attributes of this object. The bare minimum of schema document looks like the following.

```json
{
    "comment": "SCHEMA_COMMENT (optional)",
    "schema_name": "SCHEMA_NAME",
    "tables": [
        {
            "kind": "it can be `view` or `table`",
            "table_name": "TABLE_NAME",
            "schema_name": "SCHEMA_NAME",
            "comment": "TABLE_COMMENT (optional)",
            "keys": [
                {
                    "comment": "KEY_COMMENT (optional)",
                    "unique_columns": ["PK_COL_NAME"]
                }
            ],
            "column_definitions": [
                {
                    "comment": "COLUMN_COMMENT",
                    "name": "PK_COL_NAME",
                    "nullok": false,
                    "type": {
                        "typename": "serial4"
                    }
                }
            ],
            "foreign_keys": [],
            "annotations": {}
        }
    ]

}
```
You can find a better and more in-depth explanation of schema document in the [Table Creation document in ERMrset](https://github.com/informatics-isi-edu/ermrest/blob/f42242fc682b9ef28a6a8e93f2a491d39e8d0c70/api-doc/model/rest.md#table-creation). You can also take a look at different deployments to find more examples (for example in [dev.facebase](https://dev.facebase.org/ermrest/catalog/1/schema/isa)), or [the schemas](https://github.com/informatics-isi-edu/ermrestjs/blob/master/test/specs/column/conf/columns_schema/schema.json) that we are using for testing purposes.


## Simple ERMrest API Usage

ERMrest has a lot of in depth documentations about its huge amount of features. You can always refer to [those](https://github.com/informatics-isi-edu/ermrest/tree/master/api-doc) for more information. Here we will list some of the more common usages of model and data API in ermrest. 

Since ERMrset model resources belong to a specific catalog, they always start with the catalog ID. Both model and data retrieval resources are following this rule. The resources are always under `SERVICE/catalog/CATALOG_ID/`.

### Model Retrieval

You can use ERMrest REST API to take a glance at your model definitions. To access your model definitions you can follow the hierarical pattern of models:

- `SERVICE/catalog/CATALOG_ID/schema`: definition of all the schemas in catalog.
- `SERVICE/catalog/CATALOG_ID/schema/SCHEMA_NAME`: defintion of the schema.
- `SERVICE/catalog/CATALOG_ID/schema/SCHEMA_NAME/table/TABLE_NAME`: defnition of table.
- To find more refer to [ERMrest document](https://github.com/informatics-isi-edu/ermrest/blob/master/api-doc/model/naming.md).


### Data Retrieval

Data retrival resources are a bit more complicated. The resources are under `SERVICE/catalog/CATALOG_ID/ERMREST_API` where `ERMREST_API` can be any of 

- `entity`
- `aggregate`
- `attribute`
- `attributegroup`


_WORK IN PROGRESS, NEEDS MORE INFO ABOUT THE PATH_