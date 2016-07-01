This issue extends the original API sketch, and replaces the `Datapath` portion of the API. It will also affect some of the model introspection aspects at some point.

### Record display
This sketch is centered on the use case of "record display." As such it does not yet (fully) delve into topics of record entry, record set display, or faceting.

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
5. it may need to display an 'edit' button
 - is the client permitted to update the row?
6. it then needs to display links and preview to related entities (from related classes of entities)
 - first, what are those related classes of entities?
 - then it needs a way to introspect them, get data; basically many of the things described above

### API sketch

_Note: this is my first transcription of my notes. I plan to add more detail later._

1. `ermrestFactory.resolve(uri)`
 - `ermrestFactory`: a factory the bootstraps a client's access to the ermrest client bindings
 - `.resolve(uri) -> promise for a reference`: parses an ermrest uri and returns a `Reference` instance
   - internally, it will first check the syntax of the uri
   - it will get the catalog schema, and do a first pass of introspection
   - it will resolve the uri expression against the model
   - returns a promise for a `Reference`
 - `Reference` is a _handle_-like object into the api from which most of the useful calls are initiated
2. `Reference.validateIsSingleRow`
 - _we need a better name for this method_
 - this method uses the introspected model to immediately validate that the uri identifies a single row in the catalog
3. _contextualized_ `Reference`
 - we will wrap `Reference`s in order to _contextualize_ them for use within a particular mode like _record display_, _record edit_, _record set display_, _faceting_, etc.
 - When a reference is contextualized all of its introspected elements (like table display names, foreign key names, column orders, column visibility, etc.) will appear in a way appropriate to the usage context
 - The method for this may be like `Reference.contextualize(mode) -> returns wrapper Reference instance`
 - `Reference.model`: in the case of this example the `model` property will be the introspected `Table` instance
  - `.name`, `.displayname`,...
  - `.columns` a container of column definitions
    - `.all() -> [column,...]` returns all column defs in contextualized order and visibility
4. ... in progress