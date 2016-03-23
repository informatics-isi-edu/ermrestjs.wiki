# ERMrest Programmatic API Sketch

This outline focuses on the application-side APIs, e.g. those used by
a data or model-consuming client application.  It ignores internal
APIs needed to help implement the behaviors.

Some idioms assumed in this sketch:

1. Using nested object structures to group API behaviors rather than using longer method names.
  - See the `entity`, `attribute`, and `attributegroup` sub-APIs on datapath.
2. Using container-like objects at branching points in the object tree with common signatures.
  - See `schemas`, `tables`, `columns`, etc.
  - Having `.by_position` and `.by_name` member access mechanisms, etc.
  - Assuming idioms for checking length, iterating, etc. (Implied rather than sketched out.)
3. Putting management methods on the object being managed.
  - Having `.delete()` on the object itself
  - Having `.create()` on the container-like object where new members are being added.
4. Assuming Python-like semantics for sets, lists, tuples. Might need to adapt for Javascript.

## Catalog and Model Access Object Signatures

A server is bound to a URL, and session credentials are
established. Catalogs can be managed or bound to then work in a
particular dataset.

A table object from the schema exposes both model access features and
basic data access for the single table on the server.

The Dataquery() constructor instantiates a logical data access
object. Many such objects can be instantiated from the same catalog to
manage different data access tasks concurrently.

- ermrestFactory
  - .getServer(url) -> returns a new or cached instance of a server
- server = Server(url)
  - .session.client
  - .session.attributes
  - .session.expires
  - .session.login()... only when currently logged out
  - .session.logout()... only when currently logged in
  - .session.extend()... only when currently logged in
  - .catalogs.create( catalogParams ) -> catalog
  - .catalogs.length() -> count
  - .catalogs.names() -> sequence of id
  - .catalogs.get( id ) -> catalog
- catalog
  - .server
  - .id
  - .delete()
  - .schemas.create( schemaParams ) -> schema
  - .schemas.length() -> count
  - .schemas.names() -> sequence of schemaName
  - .schemas.get( schemaName ) -> schema
  - TODO: owner, ACLs?
- schema
  - .catalog
  - .name
  - .delete()
  - .tables.create( tableParams ) -> table
  - .tables.length() -> count
  - .tables.names() -> sequence of tableName
  - .tables.get( tableName ) -> table
  - .annotations.create( annotationParams ) -> annotation
  - .annotations.length() -> count
  - .annotations.names() -> sequence of uri
  - .annotations.get( uri ) -> annotation
- table
  - .schema
  - .name
  - .delete()
  - .columns.create ( columnParams ) -> column
  - .columns.length() -> count
  - .columns.names() -> sequence of columnName ordered by position
  - .columns.get( columnName ) : column
  - .columns.getByPosition( index ) -> column
  - .keys.create( keyParams ) -> key
  - .keys.length() -> count
  - .keys.columnsets() -> sequence of colset
  - .keys.get( colset ) -> key
  - .foreignkeys.create( fkeyParams ) -> foreignkeyref
  - .foreignkeys.length() -> count
  - .foreignkeys.mappings() -> sequence of mapping
  - .foreignkeys.get( mapping ) -> foreignkeyref
  - .annotations.create( annotationParams ) -> annotation
  - .annotations.length() -> count
  - .annotations.names() -> sequence of uri
  - .annotations.get( uri ) -> annotation
  - .entity.get( filter=null ) -> rowSet
  - .entity.delete( filter=null ) : void
  - .entity.put( rowSet ) -> rowSet
  - .entity.post( rowSet ) -> rowSet
  - .attribute.get( projection, filter=null ) -> rowSet
  - .attribute.delete( projection, filter=null ) : void
  - .attributegroup.get( grouping, projection, filter=null ) -> rowSet
  - .attributegroup.put( grouping, projection, rowSet ) -> rowSet
- column
  - .table
  - .name
  - .type
  - .delete()
  - .annotations.create( annotationParams ) -> annotation
  - .annotations.length() -> count
  - .annotations.names() -> sequence of uri
  - .annotations.get( uri ) -> annotation
- type
  - .name
  - .is_array : boolean
  - .base_type
- key
  - .columns : colset
  - .annotations.create( annotationParams ) -> annotation
  - .annotations.length() -> count
  - .annotations.names() -> sequence of uri
  - .annotations.get( uri ) -> annotation
- colset: is a mathematical set of columns, i.e. all colsets containing the same N columns are equivalent
  - .length() -> count
  - .columns() -> sequence of columns
- mapping: is a mathematical functional map, i.e. a mathematical set of (from -> to) column pairings
  - .length() -> count
  - .domain() -> sequence of fromColumn
  - .get( fromColumn ) -> toColumn
- foreignkeyref
  - .columns : colset of referencing columns
  - .key : key being referenced
  - .mapping
  - .delete()
  - .annotations.create( annotationParams ) -> annotation
  - .annotations.length() -> count
  - .annotations.names() -> sequence of uri
  - .annotation.get( uri ) -> annotation
- annotation
  - .subject : schema|table|column|key|foreignkeyref
  - .uri
  - .content
  - .delete()

## Data Access Object Signatures

The objects above are relatively static, corresponding to server,
database, and model resources.  The `table` objects include basic data
access methods already outlined above and operate on one server-side
table at a time.

The objects below are dynamic views/wrappers over the database. A
`pathtable` is a table instance in a particular query while `table` is
an element of the database schema. A `pathcolumn` is a column from one
table instance, while a `column` is an element of the database schema.

A `datapath` represents a particular dataset in an ERMrest catalog. It
combines one or more `pathtable` instances linked into a relational
join and denoting a particular entity context. The `datapath.copy()`
method creates a shallow copy of a datapath such that further
extension of either copy will happen independently while they share
the `pathtable` instances and relationships they both held at the time
of copy. The `datapath.filter()` method also produces a shallow copy
but introduces a new filter constraint on the returned copy.

- datapath = Datapath(table)
  - .catalog
  - .context : pathtable
  - .copy() -> datapath shallow copy
  - .filter( filter ) -> datapath shallow copy with filter
  - .extend(table, context=null, link=null) -> pathtable
  - .entity.get( filter=null ) -> rowSet
  - .entity.delete( filter=null ) : void
  - .attribute.get( projection, filter=null ) -> rowSet
  - .attribute.delete( projection, filter=null ) : void
  - .attributegroup.get( grouping, projection, filter=null ) -> rowSet
  - .aggregate.get( projection, filter=null ) -> rowSet
- pathtable
  - .datapath
  - .table
  - .columns.length() -> count
  - .columns.names() -> sequence of names ordered by position
  - .columns.get( columnName ) -> pathcolumn
  - .columns.getByPosition( index ) -> pathcolumn
- pathcolumn
  - .pathtable
  - .column
  - .operators.length() -> count
  - .operators.names() -> sequence of operatorName
  - .operators.get( operatorName )( rvalue=null ) -> filter
- filter = Negation(filter)
  - .filter
- filter = Conjunction([ filter, ... ])
  - .filters : list of filters
- filter = Disjunction([ filter, ... ])
  - .filters : list of filters
- filter = UnaryPredicate(pathcolumn | column, operator)
  - .column : pathcolumn | column
  - .operator : operatorName
- filter = BinaryPredicate(pathcolumn | column, operator, rvalue)
  - .column : pathcolumn | column
  - .operator : operatorName
  - .rvalue : literal

## Facet-based Abstract Data Access Object Signatures

This is a variant or wrapper for datapath that discovers facets
automatically and handles the linkage of facet source tables to the
main context table rather than the client building up the path
structure.

- facetpath = Facetpath(table)
  - .catalog
  - .context : pathtable
  - .facets.length() -> count
  - .facets.names() -> sequence of facetName
  - .facets.get( facetName ) : pathcolumn
  - .facets.getByPosition( index ) : pathcolumn
  - .entity.get() -> rowSet
  - .attribute( projection ).get() -> rowSet
  - .attributegroup( grouping )( projection ).get() -> rowSet
  - .aggregate( projection ).get() -> rowSet
- filterpath
  - .datapath
  - .filter
  - .entity.get() -> rowSet
  - .entity.delete() : void
  - .attribute( projection ).get() -> rowSet
  - .attribute( projection ).delete() : void
  - .attributegroup( group )( projection ).get() -> rowSet
  - .aggregate( projection ).get() -> rowSet
