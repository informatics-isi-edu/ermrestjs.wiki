_work in progress_

# Filter in source

- **related to syntax, we never discussed the operator.. I'm assuming we should just use them as is. right?** so https://github.com/informatics-isi-edu/ermrest/blob/238c3ef3ee09fbe682cb5b63782d0f8a10ecdff9/docs/api-doc/data/naming.md#binary-filter-predicate


In this document I'll go over the impact of adding `filter` support for each source type that we have. So let's assume the following is how the database looks like:

![](https://i.imgur.com/FdDZJpv.png)

And we're looking at record page of main table with `RID=v1`. In case of recordset assume we're just looking at recordset of table main without any filters.

## All-outbound paths

```js
{
  "source": [
    {"outbound": ["s", "main_a_fk"]},
    {"outbound": ["s", "a_b_fk"]},
    "RID"
  ]
}
```

These columns will not produce a secondary request and we're including them in the main entity request, so in this case it would be:

```
M:=s:main
         /left(fk_to_A)=(A:RID)/F1:=left(fk_to_B)=(B:RID)/$M
         /RID;F1:=array(F1:*)
```

### Adding filter

But if we add `filter` to any parts of this path, then ERMrest won't allow us to present that query inline with the main query, and therefore we have to send an extra query.


## Aggregate

```js
{
  "source": [
    {"inbound": ["s", "e_main_fk"]},
    {"inbound": ["s", "f_e_fk"]},
    "f_col"
  ],
	"aggregate": "cnt"
}
```
we're sending secondary requests to fetch the aggregates. For the secondary request we're using outer join:

```
T:=s:F/left(fk_to_E)=(E:RID)/M:=left(fk_to_main)=(main:RID)/RID=v1/c:=M:RID;v:=cnt(T:f_col)
```

Which is in the format of
```
<aggregate table>/<path from agg table to main>/<key values of main>/<group by main key>;<aggregate fn>
```

### Adding filter

Can we simply add filter to this?
```js
{
  "source": [
    {"inbound": ["s", "e_main_fk"]},
    {"filter": "e_col", "operator": "::gt::", "operand": "3"},
    {"inbound": ["s", "f_e_fk"]},
    "f_col"
  ]
}
```

```
T:=s:F/left(fk_to_E)=(E:RID)/e_col::gt::3/M:=left(fk_to_main)=(main:RID)/RID=v1/c:=M:RID;v:=cnt(T:f_col)
```


## One-hop related entity

```js
{
  "source": [
    {"inbound": ["s", "c_main_fk"]},
    "f_col"
  ]
}
```

- Request to fetch the entities (uses the reverse path as above) as well as the "explore" link:

```
s:C/<facet-blob>
```
Where `<facet-blob>` is reverse path filtered by the shortestkey value of main:

```js
{
  "and": [
    {
      "source": [
        {"outbound": ["s", "c_main_fk"]},
        "RID"
      ],
      "choices": ["v1"]
    }
  ]
}
```

Which would be the following request to ermrest:

```
M:=S:C/(fk_to_main)/(main:RID)/RID=v1/$M
```

- Add button: we're creating a cookie with some information so we can "pre-fill" and disable inputs. For this, we're pre-filling foreignkeys that are superset of the "related table foreignkey", and extra columns are not-null. More info [here](https://github.com/informatics-isi-edu/chaise/issues/1725#issuecomment-465771195) and [here](https://github.com/informatics-isi-edu/chaise/blob/master/record/record.controller.js#L285,L320)

### Adding filter


- Request to fetch the entities (uses the reverse path as above) as well as the “explore” link should just take the filter into account regardless of where the filter is:

```js
{
  "source": [
    {"filter": "main_col", "operand": "c1"},
    {"inbound": ["s", "c_main_fk"]},
    "f_col"
  ]
}
```

the facet blob would be
```js
{
  "and": [
    {
      "source": [
        {"outbound": ["s", "c_main_fk"]},
        {"filter": "main_col", "operator": "::gt::", "operand": "3"},
        "RID"
      ],
      "choices": ["v1"]
    }
  ]
}
```

And the ermrest request:

```
M:=S:C/(fk_to_main)/(main:RID)/main_col::gt::3/RID=v1/$M
```

- Display: Although the location of filter doesn't affect the type of request that we're genrating, we might want to change the display heuristics depending on the filter position.
  - If filter is defined prior to the foreign key path: If the request didn't return any values, we should completely hide the related table.

- Add button:
  - Data-modelers should be able to disable the "add" button. To allow this, we might want to add a general "acl" support to pseudo-columns. **But what does that exactly mean**? **Can they 

  - Apart from the prefilled foreign key data, we should send more information to allow us to enforce the filters in recordedit as well. This could be an option to choose any of hte following:
    - aa

  - We discussed about the posibility of allowing different filter for "add". But given that requires a different syntax we decided to not pursuit it for now. 



## Pure and binary association

## Free-form related entity

## Facet

