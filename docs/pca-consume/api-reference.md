---
title: API endpoint and error reference
description: Public and role-specific endpoints, methods, content types, statuses, and errors for PCA integrations.
---

All routes are relative to the base URL for your PCA environment. Use Swagger for
request schemas and examples. The search index is omitted from Swagger.

## Read endpoints

| Method and route | Access | Purpose and formats |
|---|---|---|
| `GET /<recognized-content-path>` | No PCA role | Request HTML, JSON, JSON-LD, Turtle, TriG, N-Triples or RDF/XML with `Accept`. Formats vary by resource. |
| `GET /resource?iri=<encoded-IRI>` | No PCA role | Open a supported SKOS, DCAT or SHACL resource available in PCA as HTML or JSON. Use an absolute HTTP(S) IRI. |
| `GET /api/collections/download?id=<encoded-IRI>&format=<format>` | No PCA role | Download an eligible collection as `ttl`, `jsonld`, `trig`, `nt` or `xlsx`, according to the [collection's available formats](get-content-through-the-ui.md#download-a-collection). |
| `GET /search/search-index` | Use Reader or Creator credentials where required by your environment | Retrieve the search index with identifiers, labels, types, collections and status where available. |
| `GET /search/mappings` or `GET /search/references` | Same as search index | [Look up an exact code or URI](get-content-through-the-api.md#find-a-resource-by-name-or-external-reference). Add `catalog` and `version` to distinguish matches. |
| `POST /rdf/query?server=main` | SPARQL Reader | Run a [read-only SPARQL query](sparql-queries.md). |
| `GET /esl/engineeringSymbols` | Reader or Creator | Retrieve engineering symbols as JSON, JSON-LD, or Turtle. |
| `GET /api/blocks/complete-imf-shacl` | Reader or Creator | Assemble complete block SHACL. `blockId` is a lowercase GUID; supports JSON-LD, plain text, Turtle, or TriG. |
| `GET /api/terminals/complete-imf-shacl` | Reader or Creator | Assemble complete terminal SHACL. `terminalId` is a lowercase GUID; supports JSON-LD, plain text, Turtle, or TriG. |

For an ordinary OWL ontology, omitting `detailLevel` returns its declaration and owned
content, including recorded term statuses. Request `Relations` for incoming imports
and `Complete` for a wider RDF description. Named levels and `1`, `2`, `3` are
accepted. For compact Schedule Exchange term JSON, omit the level. Add
`valueLists=summary` when you only need list names, identifiers and counts.

## Creator write endpoints

Each supported family uses `POST` to create and `PUT ...?iri=<encoded-IRI>` to update a
Draft. Request bodies differ by resource type; use Swagger for the deployed schema.

| Route | Resource family |
|---|---|
| `/ontologies/domains` | Reference-data library or ontology |
| `/rdl/terms/subclass` | Reference-data class |
| `/general/property` | Reference-data or CFIHOS property |
| `/cfihos/entity` | CFIHOS+ equipment or tag class |
| `/cfihos/picklist` | CFIHOS+ picklist and its values as an aggregate |
| `/cfihos/picklistvalue` | Picklist value API; normally manage values through the parent picklist |
| `/cfihos/unitofmeasure` | Unit of measure |
| `/cfihos/dimension` | UoM dimension |
| `/imf/attributetypes` | IMF attribute type |
| `/imf/terminaltypes` | IMF terminal type |
| `/imf/blocktypes` | IMF block type |
| `/esl/engineeringSymbols` | Engineering symbol |

Successful creation returns `201 Created` and saves a Draft resource. It does not submit
that Draft for review. A successful update returns `204 No Content`. Update is only
supported while the target is Draft and requires a change justification.

## Creator request model

Use the following fields when preparing a JSON request. The Swagger schema lists the
required fields for each resource type.

| Common field | Meaning |
|---|---|
| `changeJustification` | Required human-readable reason for creation or for the current update. |
| `name` | Required preferred human-readable name. |
| `description` | Required definition or extended description. |
| `ontology` | Target library IRI for a term; normally omitted for the ontology/library being created. |
| `replaces` | Optional exact prior resource IRI. This can deprecate the referenced resource. |
| `packageName` | Optional review grouping label with no semantic effect. |
| `relatedTerms` | Mappings with `relationType`, `targetLibrary`, `targetIdentifier`, optional `targetVersion`, and optional `targetSourceName`. |
| `definitionSources` | Either `sourceIri`, or structured `sourceName`, `sourceId`, `sourceUrl`, and optional `version`. Do not combine canonical and structured forms in one source. |

Type-specific fields are added to that common model:

| Resource | Type-specific request fields |
|---|---|
| Library/ontology | `upperOntologies`, `cfihosPrefix` and `cfihosIdentityMode` for CFIHOS+ numbering, optional `backupFrequency` |
| Reference-data class | `subClassOf` |
| Property | `range`, `types` |
| CFIHOS equipment/tag class | `entityType` (`equipment` or `tag`), `superEntity`, `propertyReferences`; flags `requiresSparePartInformation`, `installedIndicator`, `isAbstract` |
| CFIHOS property reference | `propertyUri`, `minCardinality`, `maxCardinality`, optional `siUnitOfMeasureRef` and `imperialUnitOfMeasureRef` |
| CFIHOS picklist aggregate | `subClassOf`, optional complete `picklistValues` array; each value has optional existing `id`, `name`, and `description` |
| Standalone picklist value | `picklist` parent IRI |
| Unit of measure | `dimensionRef`, `measurementSystem`, `symbol` |
| UoM dimension | `dimensionCode` |
| IMF attribute | `exactMatch`, required `predicate`, optional `uom`, `concerns`, and qualifier IRIs in `provenanceQualifier`, `rangeQualifier`, `regularityQualifier`, `scopeQualifier` |
| IMF terminal | optional `classification`, required `aspect`, `direction`, `referenceTerms`, `attributeReferences` |
| IMF block | optional `classification`, required `aspect`, `referenceTerms`, `attributeReferences`, `terminalReferences`, `hasPartBlockReferences` |
| IMF entity reference | `entityUri`, `minCardinality`, `maxCardinality` |
| Engineering symbol | `dcIdentifier`, `height`, `width`, required `shape`, required-for-editor `centerOfRotation`, and `connectionPoints` |

For controlled manual CFIHOS+ numbering, supply `cfihosIdentifierNumber` on creation,
including for each new picklist value. Omit this field for automatic numbering. A
library created through an older integration with no CFIHOS numbering scheme can
return a GUID-based IRI. Store the returned identifier in either case. See [CFIHOS+ extensions](../pca-evolve/cfihos-extensions.md#cfihos-identifier-numbers).

For a symbol, `shape` contains geometry; center and connection-point objects carry X/Y
positions, and a connection point also carries `id` and integer `direction`. Use Swagger
for URI constants, exact requiredness, enums, and complete examples. Do not copy fields
between specialized DTOs merely because they share the common model.

Routes sometimes shown in older examples for `/rdl/terms/annotationproperty` and
`/rdl/shapes` are not supported authoring endpoints and must not be used.

## Submit a Draft

Use:

```http
PUT /status/submit?iri=<encoded-resource-IRI>
Authorization: Bearer <creator-or-reviewer-access-token>
```

Create or update the Draft first, then submit its returned IRI with the separate request
above. The resource must still be Draft. A successful submit returns `204 No Content`
and changes that resource to Submitted, labelled **Pending review** in the UI. It does
not create a separate submission resource.

The UI can present saving and submitting as one continuous action, but the API still
performs the save and status change separately. If the submit request fails, the saved
Draft remains available so you can correct the problem and try again. For a picklist,
submit the parent aggregate; every value must still be Draft.

## Common response behavior

| Status | Meaning and response |
|---|---|
| `200 OK` | Successful retrieval. |
| `201 Created` | Resource created as Draft; follow the returned resource link or IRI. |
| `204 No Content` | Draft updated or submitted successfully. |
| `400 Bad Request` | Invalid parameter, unsupported value, or domain validation failure. Correct the request before retrying. |
| `401 Unauthorized` | Missing, invalid, or expired authentication. |
| `403 Forbidden` | Caller is authenticated but lacks the required role. |
| `404 Not Found` | Route or resource was not found. Check environment and IRI. |
| `406 Not Acceptable` | The requested representation is not supported. Change `Accept`. |
| `409 Conflict` | Duplicate resource, invalid lifecycle transition, or concurrent change. Reload current state before retrying. |
| `413 Payload Too Large` | Reduce the SPARQL request size. |
| `422 Unprocessable Entity` | The requested collection export exceeds a limit or cannot be produced. Read the response detail. |
| `429 Too Many Requests` | A download or query is busy. Honor `Retry-After` when supplied and retry later. |
| `504 Gateway Timeout` | Retry a timed-out download later or narrow a SPARQL query. |
| `500 Internal Server Error` | Unexpected failure or detected reference-data integrity problem. Record the `traceId`. |
| `503 Service Unavailable` | Search is temporarily unavailable. Honor `Retry-After`—currently 60 seconds—and use `traceId` for support. |

When requesting support, record the HTTP status, Problem Details type and title, safe
request context, and `traceId` where available. Never include the bearer token.

## Authoring references

- [Prepare to create content](../pca-evolve/prepare-to-create-content.md)
- [Definition sources and external mappings](../pca-evolve/definition-sources-and-mappings.md)
- [Work with drafts and submit content](../pca-evolve/drafts-and-submission.md)
