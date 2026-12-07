---
title: Find and retrieve data through the API
description: Find an identifier, look up an external reference, retrieve an ontology, or download a collection.
---

If you know the resource IRI, follow its HTTPS access link and request the format you
need. If you only have a name or an external catalogue code, find the PCA identifier first.

## Find a resource by name or external reference

Use `GET /search/search-index` for discovery. Compare labels, types, collections and
status, then follow the access link for the resource you chose. See
[Identifiers and representations](formats-and-identifiers.md) if you work in more than
one PCA environment.

For an **exact external code or URI**, use one of these lookups.

| What you know | Request |
|---|---|
| An identifier at either end of a recorded mapping | `GET /search/mappings` |
| A cited definition source, a mapping, or either kind of reference | `GET /search/references` |

Both routes use the same access as the search index in your environment. For a protected
integration, send the bearer token supplied for that access. Supply exactly one of `code` and `uri`. For example, to find resources whose definition
cites code `00123` in a particular catalogue and release, substitute the catalogue
name and release in this example.

```bash
curl --get 'https://posccaesar.org/search/references' \
  --header 'Authorization: Bearer <access-token>' \
  --data-urlencode 'code=00123' \
  --data-urlencode 'catalog=Catalog A' \
  --data-urlencode 'version=1' \
  --data-urlencode 'referenceType=definition-source'
```

- Exact lookup preserves case, spaces and leading zeros. `123` can therefore miss a
  match for `00123`. Omit `version` to include all recorded versions and references
  with no version.
- `referenceType` accepts `definition-source`, `mapping`, or `all` (the default).
  A citation returns the resource whose definition cites the source. A mapping retains
  its recorded direction even when the identifier matched the target.
- Check `outcome` (`none`, `single` or `multiple`) and inspect each candidate's
  matches. Several resources can refer to the same code. A citation consisting only
  of text can be found in browser Search, but has no code for exact lookup.

## Read an ontology

For an ordinary OWL ontology, omit `detailLevel` to retrieve its own content. In RDF
this includes the ontology declaration, its outgoing imports and the terms it defines.
In JSON you get member summaries with identifiers, labels and recorded workflow status
where available. A term can have a different status from its library.

For example, to retrieve the IDO core ontology as Turtle, send a direct request without
a token.

```bash
curl --header 'Accept: text/turtle' \
  'https://posccaesar.org/ontology/lis14/ont/core'
```

Choose an explicit level when you need a different scope for an ontology RDF request.

| `detailLevel` | When to use it |
|---|---|
| `Summary` or `1` | You need a short description. |
| `Relations` or `2` | You need surrounding relationships, including other ontologies that import this one. |
| `Complete` or `3` | You need the wider RDF description, including members and related context. |

For example, append `?detailLevel=Relations` to an ordinary ontology URL when looking
for incoming imports. JSON fields depend on the resource type. For Schedule Exchange,
use its [term and collection examples](schedule-exchange.md).

## Download a collection

Use `GET /api/collections/download` with the collection's absolute IRI in `id` and a
supported `format`. For example, this downloads the CFIHOS v2.0 base collection as
Turtle without a token.

```bash
curl --fail --get 'https://posccaesar.org/api/collections/download' \
  --data-urlencode 'id=https://posccaesar.org/ontologies/cfihos/v2.0' \
  --data-urlencode 'format=ttl' --output cfihos-v2.ttl
```

The available formats depend on the collection. See
[Use content in the browser](get-content-through-the-ui.md#download-a-collection)
for Excel eligibility and the ISO FDIS download.

## Retrieve symbols or complete IMF SHACL

Use `GET /esl/engineeringSymbols` for the engineering-symbol list. To retrieve
complete IMF SHACL, use `GET /api/blocks/complete-imf-shacl?blockId=<lowercase-guid>`
or `GET /api/terminals/complete-imf-shacl?terminalId=<lowercase-guid>`. Pass the
lowercase GUID from the IMF identifier. For formats and response codes, see the
[API endpoint and error reference](api-reference.md).
