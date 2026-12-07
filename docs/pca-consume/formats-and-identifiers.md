---
title: Identifiers and representations
description: Resolve PCA and supported legacy RDS identifiers and request the correct HTML, JSON, or RDF representation.
---

You may encounter a PCA resource in a browser, a search result, an API response, or an
RDF graph. Two related values help you refer to and retrieve it correctly:

- the **identifier** is the durable IRI that identifies a resource; and
- the **access URL** is the environment-specific address used to retrieve a representation.

## Identifiers

Store and exchange the identifier returned in the resource data. It identifies the
resource independently of the server that currently delivers it. The access URL can be
different: it tells your browser or API client where to request a representation.

For recognized PCA resources, the platform resolves the requested path to the canonical
IRI and returns a representation of that resource. This means a browser can show the
current HTTPS host while the page or RDF still presents an older IRI as the resource's
identifier.

Always use HTTPS when making a request to PCA. Some historical identifiers begin with
`http://`, but that is part of the identifier and does not mean that you should make an
insecure HTTP request. An HTTP request may return only a redirect; it should not be
relied on to retrieve the representation.

## Production and development environments

In production, follow the access link returned by PCA. When you work against another
environment, send requests to that environment instead:

```text
https://<environment>.posccaesar.org/<resource-path>
```

The representation can still contain the resource's canonical production or legacy
identifier. Preserve that identifier in your data. When you use a returned PCA resource
as the target of a subsequent request, use the environment-specific `Link` where one is
provided, or change the hostname of the request URL to the environment you are testing.
Do not replace identifiers throughout stored RDF or change external identifiers.

Swagger UI is already connected to the environment where it is hosted. It sends the
request to that environment, so you can keep canonical identifiers in request fields
unless an endpoint says otherwise.

## Resolving legacy `rds.posccaesar.org` identifiers

PCA has moved the service that answers selected legacy RDS identifiers to the current
PCA host. DNS and web routing keep the old addresses usable: a request to the legacy
HTTPS host is redirected automatically to the corresponding path on the current host.

This change does not create a new identifier and does not require existing data,
mappings, or citations to be rewritten. For example, the IDO core ontology can be
requested through its familiar RDS address:

```text
https://rds.posccaesar.org/ontology/lis14/ont/core
```

The request is redirected to the current access URL:

```text
https://posccaesar.org/ontology/lis14/ont/core
```

The current host serves the representation, but the ontology keeps its canonical
identifier:

```text
http://rds.posccaesar.org/ontology/lis14/ont/core
```

You can therefore continue to use the existing identifier without changing data,
mappings, or citations. A browser follows the host redirect and shows the current URL;
the content page still shows the canonical RDS identifier. API clients must be
configured to follow the redirect.

### Legacy identifier families covered by the routing

Legacy resources that have moved from `rds.posccaesar.org` to `posccaesar.org`, while
keeping their original identifiers, include:

- any resource below `http://rds.posccaesar.org/ontology/lis14/rdl/`;
- any resource below `http://rds.posccaesar.org/ontology/plm/rdl/`;
- the unversioned LIS14 core ontology IRI; and
- the recognized unversioned PLM ontology IRIs for core, CHEBI adaptation, document,
  process, equipment, UoM, datasheet, NORSOK Z-001, and core collect.

For IDO core, the unversioned path identifies the latest release. Use
`/ontology/lis14/ont/core/4.1` or `/ontology/lis14/ont/core/4.2` when you need
that specific published ontology. Both paths support machine-readable formats.
Use the unversioned page to browse IDO in HTML. For other legacy identifiers,
follow the access link supplied by PCA and keep the original IRI in your data.

## Human-readable and machine-readable views

The same resource path can negotiate different views:

- as a human-readable HTML page in the browser
- as JSON or an RDF representation for software

## Representations

For a direct resource request, send an explicit `Accept` header. These reads work
without signing in.

| Representation | `Accept` |
|---|---|
| Browser page, where available | `text/html` |
| JSON for the resource type | `application/json` |
| RDF | `text/turtle`, `application/ld+json`, `application/rdf+xml`, `application/n-triples`, `application/trig` |

For example, use the current access URL to read the IDO Activity resource as Turtle.

```bash
curl --header 'Accept: text/turtle' \
  'https://posccaesar.org/ontology/lis14/rdl/Activity'
```

If none of your requested formats is available, the resource request returns
`406 Not Acceptable`. For example, a direct request for `application/n-quads` receives
`406`. The latest IDO core ontology and its 4.1 and 4.2 releases also offer
`text/owl-manchester` when you omit `detailLevel`. Requesting only HTML at the
4.1 or 4.2 document URL returns `406`.

Some SKOS, DCAT and SHACL resources have an external IRI and a PCA access link of the
form `/resource?iri=…`. Follow that link for HTML or JSON. It works for supported
resources already available in PCA. Keep the original IRI when citing the resource.

## Practical advice

1. Use HTML first if you are unsure about meaning or status.
2. Preserve the IRI supplied by the content.
3. Request an explicit representation and handle `406`.
4. Allow the known PCA legacy-host redirect, and otherwise follow returned links instead
   of guessing environment hosts.
5. Cache with care: Draft and Submitted content can still change or receive an outcome,
   and new versions of resources can be published.

## See also

- [Use content in the browser](get-content-through-the-ui.md)
- [Find and retrieve data through the API](get-content-through-the-api.md)
- [Read and assess content pages](../pca-explore/understand-content-pages.md)
