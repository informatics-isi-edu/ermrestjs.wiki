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
