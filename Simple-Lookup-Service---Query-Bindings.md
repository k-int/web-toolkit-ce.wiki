In order to quickly expose a domain class in a way that follows some of the idiomatic conventions of the FOLIO project, resource based controllers which extend com.k_int.web.toolkit.rest.RestfulController or TenantAwareRestfulController in the same package, will automatically receive an index method which supports the out of the box behavior of a standard FOLIO 3-column layout search pane.

The parameters are
| Parameter | description| 
|--|--|
| offset | Search result offset |
| perPage | how many items to return per paginated page |
| page | if supplied explicit page number, if not calculated from offset and perPage |
| filters | *Repeatable* Additional filters applied by the query builder |
| term | The primary search string - corresponding to the text input control in the search pane |
| match | what field to use for the primary search string |
| sort | what field to sort on and direction |
| stats | Set to true to return hit counts and additional statistics ||--|--|
|--|--|

"filters" syntax - the filters field provides a limited query language to build arbitrary expressions. N.B. this is provided as a convenience and is not intended to replace a full query implementation. Devs should also be cognizant of the tradeoffs of using fielded search APIs vs general query languages.

Query is implemented in com.k_int.web.toolkit.SimpleLookupService and is structured as

    query ::= <clause> [ <booleanOp> <query> ]
    clause ::= <term> <op> <value>
    booleanOp ::= && | || 
    op ::= = | == | =!= | != | < | > | <= | >= !~ | =~ | =i=
    term :: domain-model-property[.term]

Examples

| description | filter string |
|--|--|
| Exact match on title | title=="Quoted String" |
| Exact match on author of title | title.author.name="Some title" |
| Wildcard match | title=="%QuotedString%"
