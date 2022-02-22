In order to quickly expose a domain class in a way that follows some of the idiomatic conventions of the FOLIO project, resource based controllers which extend com.k_int.web.toolkit.rest.RestfulController or TenantAwareRestfulController in the same package, will automatically receive an index method which supports the out of the box behavior of a standard FOLIO 3-column layout search pane.

The parameters are
| Parameter | description| 
|--|--|
| offset (optional) | Search result offset |
| perPage (optional) | how many items to return per paginated page |
| page (optional) | if supplied explicit page number, if not calculated from offset and perPage |
| filters (optional) | *Repeatable* Additional filters applied by the query builder |
| term (optional) | The primary search string - corresponding to the text input control in the search pane. Searches can be executed using filters only |
| match (optional) | what field to use for the primary search string |
| sort (optional) | what field to sort on and direction |
| stats (optional) | Set to true to return hit counts and additional statistics ||--|--|


"filters" syntax - the filters field provides a limited query language to build arbitrary expressions. N.B. this is provided as a convenience and is not intended to replace a full query implementation. Devs should also be cognizant of the tradeoffs of using fielded search APIs vs general query languages.

Query is implemented in com.k_int.web.toolkit.SimpleLookupService. Filters can be repeated, multiple filters are ANDed together and each filter is structured as

    filters ::= <clause> [ <booleanOp> <query> ]
    clause ::= <term> <op> <value>
    booleanOp ::= && | || 
    op ::= = | == | =!= | != | < | > | <= | >= !~ | =~ | =i=
    term :: domain-model-property[.term]

Examples

| description | filter string | Notes |
|--|--|--|
| Exact match on title | filters=title%3d%3d"Quoted String" | Note = No use of term of match - just use filters for an exact match |
| Exact match on author of title | filters%3d%3dtitle.author.name="Some title" | |
| Wildcard match | filters=title%3d%3d"%QuotedString%" | |
| Text match on title in search input box | term=wibble&match=title | |
| Match on ID | filters=id%3d%3d1234 | | 

