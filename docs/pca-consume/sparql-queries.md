---
title: Run a read-only SPARQL query
description: Query PCA data with SPARQL Reader access and choose a result format for a table or an RDF graph.
---

Use SPARQL when you need to find relationships across resources or customize the search
to or response from the service. For example, you can
list the terms defined by a particular ontology. Request **SPARQL Reader**
(`SparqlReader`) access for the environment you intend to query. This is a separate
permission from Reader. [Get access and support](../pca-empower/get-access-and-support.md)
explains how to request it.

Send the query to `POST /rdf/query?server=main` with a bearer access token. This
example asks for up to ten terms defined by CFIHOS v2.0 and returns a table as SPARQL
results JSON.

```bash
curl 'https://posccaesar.org/rdf/query?server=main' \
  --header 'Authorization: Bearer <access-token>' \
  --header 'Content-Type: application/sparql-query' \
  --header 'Accept: application/sparql-results+json' \
  --data-binary 'SELECT DISTINCT ?term WHERE {
    ?term <http://www.w3.org/2000/01/rdf-schema#isDefinedBy>
          <https://posccaesar.org/ontologies/cfihos/v2.0> .
  } ORDER BY ?term LIMIT 10'
```

Use `SELECT` for rows, `ASK` for a yes/no result, and `CONSTRUCT` or `DESCRIBE`
for a graph. For a graph, request an RDF format such as `text/turtle`. The shared
graph can contain Drafts and historical data. Include status conditions when your
use case calls for approved content.

Queries run against the shared default graph. Updates, `SERVICE`, `FROM` and
`FROM NAMED` are unsupported. If a query or result exceeds a limit, narrow the
pattern or split the input. A `429` means other queries are still running. A
`504` means the query timed out. See the [API error reference](api-reference.md#common-response-behavior).
