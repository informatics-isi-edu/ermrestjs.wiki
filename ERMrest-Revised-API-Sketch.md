This issue extends the original API sketch, and replaces the `Datapath` portion of the API. It will also affect some of the model introspection aspects at some point.

### Record display scenario
This sketch is centered on the use case of "record display." As such it does not yet (fully) delve into topics of record entry, record edit, record set display, or faceting.

Aggregate record display, as we've defined it, involves presentation of a _primary entity_ and additional information from its _related_ entities. In the model-driven approach we've defined in ERMrest, we also augment the model with annotations that may alter how clients interact with data defined by said model. A simple overview for what is involved in record display is:

- a record display is centered on some primary entity (one row from one table)
- the app displays the columns and data values for the columns for the primary entity
 - this may involve some transformations of raw data values
 - it may also involve hiding some columns
 - in some cases it even involves aggregating some columns (e.g., a synthetic "url" column composed of values drawn from distinct columns of the row)
- the app displays links to related entity sets
- the app displays previews of related entity sets
 - these previews involve most of the same substeps as displaying the primary entity

The API below is sketched out and mapped according to the use case for record display, outlined here:

1. a record app starts with a URI
 - it needs to validate the syntax
 - it needs to validate the model references
2. since a record app by definition is centered on one primary entity, it needs to validate that the URI references a single entity
 - this can be inferred from the model by validating that the URI filters based on a key or keys
3. it needs to do some introspection of the model to set up the outline of the page
 - what is the user-friendly display name of the table (from which the primary entity is retrieved)?
 - what are the columns and how to display them?
   - visibility, order, type, tool tips, etc.
4. it needs to get the data for the primary entity (aka, the row)
 - first, does the data (the row) exist?
 - it also needs to get that row's name to display as a title for the page
 - it needs the values corresponding to each column of the row
   - it also needs to format the values appropriately for their type, heuristics, and modifying annotations
5. it may need to display 'edit' and/or 'delete' buttons
 - is the client permitted to update or delete the row?
6. it then needs to display links and preview to related entities (from related classes of entities)
 - first, what are those related classes of entities?
 - then it needs a way to introspect them, get data; basically many of the things described above

### API sketch

_Note: this is my first transcription of my notes. I plan to clean it up more._

1. `.resolve(uri) -> promise for a reference`: parses an ermrest uri and returns a `Reference` instance
  - internally, it will first check the syntax of the uri
  - it will get the catalog schema (network call)
  - and do a first pass of introspection
  - it will validate the uri expression against the model
  - returns a promise for a `Reference`
  - `Reference` is a _handle_-like object into the api from which most of the useful calls are initiated
    - References will be _immutable_. We will not allow them to be changed by say joining in new tables or adding filters. Any operations that we define on references in the future will copy on write.
2. `Reference.isUnique -> boolean`: tests if this reference is to an inherently unique element
  - _is this property name good enough?_
  - this property uses the introspected model to immediately validate that the uri identifies a single unique row in the catalog
  - however, this does not guarantee that the element exists, only that the reference is to a unique (single) element
3. `Reference.contextualize(mode) -> Reference instance`
  - this method will return a reference that has been _contextualized_ for a particular _mode_ where mode may be _record display_, _record edit_, _record set display_, _faceting_, etc. (These are just to illustrate the point, the real mode names should not be the names of our chaise apps)
  - when a reference is contextualized all of its introspected elements (like table display names, foreign key names, column orders, column visibility, etc.) will appear in a way appropriate to the usage context
  - the implementation may only wrap the original reference (that is, we don't need to make a deep copy of it, it just needs to act as a facade over the underlying reference)
  - `Reference.model`: the model definition that the reference relates to
    - in the case of the reference for a single entity (as in the case of the Record app use case), the `model` property will be the introspected `Table` definition, and will have methods similar to the current api:
    - `.name`, `.displayname`,...
    - `.columns` a container of column definitions
      - `.all() -> [column,...]` returns all column defs in contextualized order and visibility
4. `Reference.read(limit=N) -> promise for a page of results`
  - _I dropped the `.rows` and changed `.get` to `.read` to match CRUD semantics rather than HTTP protocol methods_
  - retrieves up to `limit` rows from the catalog.
  - `Page`: what is returned from above method is functionally similar to the current `Rows` class
    - `.data[]`: the objects as returned by the server, not modified by the api (?)
    - `.tuple -> tuple[]`: a _getter_ that returns an array of `Tuple` instances
      - usage: `page.tuple[i]` gets the _i_ th tuple instance
    - `Tuple`: the tuple instance
      - the constructor for this should add minimal overhead; all properties of `Tuple` will likely be getters that only do transformations of the underlying data on demand
      - `.name`: the _row name_ as determined by heuristics and/or annotations
      - `._data`: "private" property of the raw returned data for the tuple, should not be directly accessed by client
      - `.data -> object[]`: a getter that returns a shallow copy of the unprocessed tuples from the private `._data`
        - when editing (updating), the client will change `.data` and internally we can compare `.data` to `._data` to compute the differences (for example if keys were changed)
      - `.values -> object[]`: a getter that returns the processed tuple values
        - usage: `row.values['column_name']` get value by column name
        - setting indexed values will not change the hidden `_data` since we (currently) don't support mutable types (but we should be careful this is always true, or we will need `.values` to make a deeper copy)
      - to get a formatted version of the value...
        - either `row.value[i]` should just be the formatted value or
        - `reference.model.columns.byName('column_name').prettyprint(row.value[i])` ?
        - do we ever need the non-formatted value, if we are anyway contextualized to a record display mode?
      - FOR EDIT SCENARIO: `.update() -> promise`: makes an update request to the server
        - relevant to a _record edit_ scenario
        - deals with the complexities of updating a row of a table
        - it can take the updated `.values` and compare them to the original `._data` and make a safe update request to the server, without the client being aware of the nuances of these whole entity updates
5. `Row.canUpdate` and `Row.canDelete`: a getter to test the write and delete permissions for this row
  - _Should the `Reference` also have `canXYZ` methods on it?_
    - Seems like `canRead` and `canCreate` tests belong on the reference
6. `Reference.relatedReferences -> Reference[]`
  - this getter will return an array of `Reference` instances to related entity sets
  - for simplicity, the implementation can do this based on "inbound" foreign key references discovered in introspection
  - everything else the client needs for displaying related entities, simply falls out of the same Reference interfaces described above
  - and it is contextualized for the related entities scenario
    - for example, `Reference.model.displayname` -> would be based on the `from_name` annotation on the `ForeignKeyRef` that referenced the initial table