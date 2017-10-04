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

- Alternative tables should not be considered as related entities of the base table.
- Since alternative table cannot have any inbound foreignkeys, the related entities for an alternative table always returns an empty list (In the future we can change this behavior to return the related entities of the base table).


## Faceting

### Alternative Table For Main Table

The following sections are based on this Entity Relationship diagram, and also the `table-alternatives` annotation on `base` table:

![ER Diagram 01](https://dev.isrd.isi.edu/~ashafaei/wiki-images/alt_in_main_1.png)

```json
"tag:isrd.isi.edu,2016:table-alternatives": {
    "compact": [ "schema", "compact alt"]
}
```
Therefore we have to show `detailed alt` in `detailed` context, and `compact alt` in `compact`.

#### Scenario 1 - Faceting Annotation
In chaise, we are using `compact` context for recordset app, which has the faceting features. If you have defined an alternative table for the `compact` context and navigate to the base table, the facet list comes from the list defined on the alternative table. Therefore you have to define the facet list on the **alternative table**. The facet list on the base table will be ignored.

> The `filter` context is not supported under the `alternative-table` annotation.

The following is an example of how we can define facet annotation in alternative tables. This annotation MUST be defined on `compact alt` table. As you can see the source path starts from `compact alt`. 
```json
"annotations": {
    "tag:isrd.isi.edu,2016:visible-columns": {
        "filter": {
            "and": [
                {
                    "source": [{"outbound": ["schema", "fk1"]},  "col"], 
                    "markdown_name": "Column in Main Table"
                },
                {
                    "source": [{"outbound": ["schema", "fk1"]},  {"inbound": ["schema", "fk3"]}, "related_ID"], 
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
```
This will result in showing three facets: `col` (from `base` table), `related_ID` (from `related_table` table) , `compact col` (from `comp alt` table).

#### Scenario 2 - Heuristics (Without Faceting annotation)

If the annotation was not defined, ermrsetjs will apply the following heuristics for generating the facet list:

   1. Create facets for visible columns in `compact` context. Columns participating in outbound fks will be presented as an entity facet (instead of scalar facet).
   2. Create facets for related entities in `detailed` context. For each of the related tables R, 
        - If there isn't an alternative table defined for `detailed` context: Create an entity facet based on R.
        - If there is an alternative table defined for `detailed` context: Since alternative tables don't have any related entities, no extra facet control will be added (until we change the heuristics to automatically derived proper related tables based on the base table mentioned above).

Hence, in our given example if you don't use facet annotation you will see two facets:  `compact col` (from `comp alt` table), `related_ID` (from `related_table` table).

#### Scenario 3 - Heuristics (Without Faceting annotation), With Alternative Table for `detailed`

Assume that the following is the ERD, and the alternative-table annotation:

![ER Diagram 01](https://dev.isrd.isi.edu/~ashafaei/wiki-images/alt_in_main_2.png)

```json
"tag:isrd.isi.edu,2016:table-alternatives": {
    "compact": [ "schema", "compact alt"],
    "compact": [ "schema", "detailed alt"]
}
```

Based on the explanation of previous scenario, *since alternative tables don't have any related entities, no extra facet control will be added (until we change the heuristics to automatically derived proper related tables based on the base table mentioned above)*. So you will only see `compact col` (`comp alt` table) in the list of facets.

### Alternative Table in Facet List

**In entity mode**, what users will see is some rows from the table that you have defined a path to in the annotation. The context that is being used for these rows is `compact/select`. Therefore, if you have defined an alternative table for one of the facet tables in this context, we are going to show the alternative table. This might cause a problem. To better understand this issue, let's explain based on different scenarios.

> This is just for entity mode. In scalar mode we're not changing the table and alternative table logic is not going to be applied.

#### Scenario 1: Table With Alternative For compact/select, Facet on Base Table

Entity Relationship Diagram:

![ER Diagram](https://dev.isrd.isi.edu/~ashafaei/wiki-images/alt_in_facet_1_1.png)


Facet List for table `main`:
```json
"filter": {
    "and": [
        {"source": [{"inbound": ["schema", "FK1"]}, "ID_base"]}
    ]
}
```

Since we're going to show the table in `compact/select`, instead of seeing `base`, you will see `compact alt` in your list of facets. ERMrestjs is capable of doing this automatically since we defined our filter based on the key column that is being used by alternative table. 

**Invalid facet source path**:
In the following scenario, ERMrestjs cannot change the table and will just ignore this entry from facet list.

![ER Diagram 03](https://dev.isrd.isi.edu/~ashafaei/wiki-images/alt_in_facet_1_2.png)
```json
"filter": {
    "and": [
        {"source": [{"inbound": ["schema", "FK1"]}, "mainanother ID"]}
    ]
}
```

#### Scenario 2: Table With Alternative For compact/select, Facet on Another Alternative Table (Not supported)

Entity Relationship Diagram:

![ER Diagram 04](https://dev.isrd.isi.edu/~ashafaei/wiki-images/alt_in_facet_3.png)
```json
"filter": {
    "and": [
        {"source": [{"inbound": ["schema", "FK1"]}, "ID"]}
    ]
}
```
In this scenario, we are faceting based on `detailed alt` table. ERMrestjs is not supporting this case, and if encounters this scenario will ignore this entry from facet list.

#### Scenario 3: Table Without Alternative For compact/select, Facet on Another Alternative Table (Not supported)

Entity Relationship Diagram:
![ER Diagram 04](https://dev.isrd.isi.edu/~ashafaei/wiki-images/alt_in_facet_2.png)
```json
"filter": {
    "and": [
        {"source": [{"inbound": ["schema", "FK1"]}, "ID"]}
    ]
}
```
In this scenario, we are faceting based on `detailed alt` table. ERMrestjs is not supporting this case, and if encounters this scenario will ignore this entry from facet list.

**All not-supported cases and invalid cases will be ignored!**
