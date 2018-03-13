# Model-based Logic and Heuristics

<!-- This document summarized some of the logic and heuristics that ermrestjs is applying to ermrest schema and data to ... -->

## Table of Contents

## Terminology

- **Reference**: 

    This object encapsulates the underlying reference to server-side resources. These resources belong to a  Table (Reference represents a table), but are not necessarily all the columns or rows that are available in the database for that table. References are represented by an ERMrest URI. Find out more about the API in [here](https://github.com/informatics-isi-edu/ermrestjs/blob/master/doc/api.md#ERMrest.Reference).

- **Related Reference**:

    As its name suggests, a Related Reference is defined based on a relationship with another reference. Let's assume that current Reference (`R1`) is encapsulating the Table `T1`. Then related References for this `R1` encapsulates all the tables that have foreign key to `T1`. 

    Current implementation of related references also supports [associative entities](https://en.wikipedia.org/wiki/Associative_entity) which are entities in another table that establish _many-to-many_ relationships between entities. To illustrate this, let's assume table `A` has two foreign keys, one to table `B` and another to `C` (`B <- A -> C`). Then we can say that `C` and `B` are in associative relationship and for a reference that encapsulates `B`, a reference that encapsulates `C` is a related reference. Table `A` must have the following properties to be counted as associative table:
    1. Should have only two foreign keys (binary).
    2. Must have a unique constraint key of the foreign key columns.
    3. Cannot have any other unique constraint key (As an exception to this rule, table can have an extra key that is made of one `serial` type column.).

- **Column**:  
    Actual column in the database.

- **Pseudo-Column**:
    Pseudo column has been used when we want to add something to the list of columns that is not an actual database column. `PseudoColumn` usually encapsulate one or more columns. To define a general pseudo-column, you need to be familiar with the [facet `data source` syntax](https://github.com/informatics-isi-edu/ermrestjs/wiki/Facets-JSON-Structure#data-source). [Here](TODO link to PseudoColumn) is the document for these type of columns. Other more specific pseudo-column types are:
    1. Foreign Key
    2. Key
    3. Inbound Foreign Key
    4. Asset

- **Alternative Table**:

- **Facet Column**: The facets that will be displayed for filtering the results.

## Columns List

The logic is as follows:

1. check if visible-column annotation is present for this context, go through the list,
  1. if it's an array (constraint name),
    1. find the corresponding foreign key or key.
    2. check if it's part of the table and valid.
    3. avoid duplicate foreign keys.
    4. make sure it is not hidden(+).
  2. If it's an object (JSON),
    1. Make sure it has a valid syntax and path.
    2. Generate a hash name based on its `source` and `entity` fields. Make sure this hash 1. is not name of a column, 2. has not been seen before in the visible columns list.
    3. Create a PseudoColumn for it.
  2. otherwise find the corresponding column if exits and add it (avoid duplicate).

2.otherwise go through list of table columns
  1. create a pseudo-column for key if context is not detailed, entry, entry/create, or entry/edit and we have key that is notnull and notHTML
  2. check if column has not been processed before.
  3. hide the columns that are part of origFKR.
  4. if column is serial and part of a simple key hide it.
  5. if it's not part of any foreign keys add the column.
  6. go through all of the foreign keys that this column is part of.
    1. make sure it is not hidden(+).
    2. if it's simple fk, just create PseudoColumn
    3. otherwise add the column just once and append just one PseudoColumn (avoid duplicate)

NOTE:
- If this reference is actually an inbound related reference, we should hide the foreign key (and all of its columns) that created the link.


## Table

### rowname
1. If `row_markdown_pattern` was defined under `row_name` context in [table-display annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-table-display), use it as rowname.
2. Otherwise, if table has any of 'title', 'name', 'term', 'label', 'accession_id', or 'accession_number' columns; use value of that as rowname.
3. Otherwise, if there is a `id` column that is not `int` or `serial` typed; use value of that as rowname.
4. Otherwise, append value of shortest key with `:` and use that as rowname.

## Column

### Displayname
Refer to [annotation document in ermrest](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2015-display).

### Value
1. If `markdown_pattern` in [`column display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-column-display) is available, use it to generate the value.
2. Otherwise return the raw value of column.

NOTE: If the outcome of one of these step is a `null` or empty value, use `show_nulls` defined in [`display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2015-display) to determine the null value.

### Sort
1. If `column_order` in [`column display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-column-display) is available, use it.
  1. If its value is false, disable the sort.
  2. Otherwise use the list of provided columns to sort (validate the columns to avoid duplicate and invalid).
2. Otherwise, it column is `json` or `jsonb` type, disable the sort. 
3. Otherwise, sort based on column's actual value.

## Pseudo-Column

### General Pseudo Column


1.

### Foreign key

#### Displayname
1. If `to_name` in [`foreign key` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-foreign-key) is available, use it as the displayname.
2. Otherwise,
   1. If foreign key is simple, use columns' displayname.
      - If constituent column of foreign key is part of other foreign keys, use column's displayname disambiguated with table's displayname, i.e. `col_1 (table_1)`.
   2. Otherwise, use table's displayname.
      - If there are multiple composite foreign keys without `to_name` to the table, use table's displayname disambiguated with columns' displayname, i.e. `table_1 (col_1, col_2)`.

#### Value

Since foreign key is representing a row in another table, it's value should reflect that. Therefore the logic is:

1. Use table's [rowname](#rowname).
2. If rowname was empty, append foreign key constituent column values with `:`, i.e. `col_1:col_2` where `col_1` and `col_2` are value of foreign key columns.

NOTE: 
1. If the outcome of one of these step is a `null` or empty value, use `show_nulls` defined in [`display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2015-display) to determine the null value.

#### Sort
1. If `column_order` in [`foreign key` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-foreign-key) is available, use it.
  1. If its value is false, disable the sort.
  2. Otherwise use the list of provided columns to sort (validate the columns to avoid duplicate and invalid).
2. Otherwise, If table has `row_order` in [`table display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-table-display), use it.
3. Otherwise, If simple foreign key use constituent column's sort settings.
4. Otherwise, disable it.

### Key

### Displayname
1. Use [`display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2015-display), if it's available.
2. Otherwise, append constituent columns displayname with `:`, i.e. `col_1:col_2:col_3`.

### Value

NOTE: If the outcome of one of these step is a `null` or empty value, use `show_nulls` defined in [`display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2015-display) to determine the null value.

#### Sort
1. If `column_order` in [`key display` annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2017-key-display) is available, use it.
  1. If its value is false, disable the sort.
  2. Otherwise use the list of provided columns to sort (validate the columns to avoid duplicate and invalid).
2. Otherwise, If key is simple use constituent column's sort settings.
3. Otherwise, disable it.

## Related References


## Alternative Table


