# Model-based Logic and Heuristics

<!-- This document summarized some of the logic and heuristics that ermrestjs is applying to ermrest schema and data to ... -->

## Table of Contents

## Terminology

- **Column**: 
- **Foreign Key**:
- **Key**:
- **Simple vs. Composite**:
- **Pseudo-Column**:
- **Reference**: 
- **Related Reference**:

## Columns List
1. If [`visible-columns`](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-visible-columns) annotation is defined for current context:
    1.1. Avoid duplicate values.
    1.2. Validate the values to be part of the current table.
    1.3. In case of related tables, we should ignore the foreign key that has created the link.
2. Otherwise, go through the defined columns in schema and:
    2.1. Create a pseudo-column for key if a key with `not-null` columns exists and context is not `detailed`, `entry`, `entry/create`, or `entry/edit`.
    2.2. Do not add columns that are `serial` typed and part of a simple key.

## Column

- **displayname**: Use the [display annotation](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2015-display),


## Pseudo-Column


### Foreig key


### Key


## Related References


