---
title: Read and assess content pages
description: Interpret PCA resource pages, provenance, status, hierarchy, mappings, and version relationships before reuse.
---

A content page turns a PCA resource into a human-readable view. Use it to understand the
resource itself and the context around it—its identifier, owning collection, hierarchy,
provenance, lifecycle status, mappings, and historical or replacement information.

## Read a content page

1. Open the content page from search or from a known link.
2. Confirm the IRI, label, type, and owning collection. Similar labels can identify
   different concepts.
3. Read the definition and any stated source. A definition source is evidence for the
   wording; it is not the same as a semantic mapping.
4. Inspect parent, child, property, dependency, and related-term links.
5. Check status and version information. Prefer a replacement over a Deprecated item.
6. Assess external mappings and their relationship type before treating identifiers as
   equivalent.
7. Choose the next action: follow links, retrieve a representation, edit a Draft if you
   have Creator access, or submit it for review.

## Choose the information view

**Domain** opens with **Overview** expanded. Read the definition, sources and mappings
there. On collection pages, **Makes use of** and **Requires** point to collections
this one uses. **Used by** and **Required by** show the other direction. These are
direct relationships. For example, if B requires A and C requires B, open B to follow
the connection from C to A.

Expand **Additional information** for other names and translations, **Hierarchy
and usage** for related resources, and **History** for recorded changes. The sections
available depend on the resource.

Choose **Technical** when you need formal identifiers, rule sources or SHACL constraints.
For example, a class property table shows **Defined on** so you can tell whether a
property is declared on this class or inherited from a named parent. A term with value
requirements can distinguish a required field, a recommended format and a published
list of choices. If a rule summary is incomplete, follow the rule source before using
it for validation.

**Content language** changes names and descriptions where translations exist. If a
translation is missing, PCA looks for a related language variant, then English,
untagged text and other available languages. The interface labels stay in English.

## Follow the collection menu

- In CFIHOS+, expand **Equipment class** or **Tag class**. Turn on **Show other
  resources** to find properties, picklists, dimensions and units. Open a picklist
  to see its values. On a dimension page, open **Hierarchy and usage** to find its
  units. For pressure, the name **bar** and its recorded **ID in CFIHOS** both open
  the same unit. A unit without a CFIHOS ID can still be opened by name.
- In a SKOS concept scheme, follow broader or narrower concepts. A DCAT dataset can
  list distributions with access or download links. A SHACL shape describes rules
  for values. Follow the links provided by the resource.
- In Schedule Exchange, you can switch between descriptive names and the names used
  in a schedule. See [Use Schedule Exchange](../pca-consume/schedule-exchange.md).

## Interpret the actions on a page

- **Edit this resource** is available for supported Draft types to a Creator.
- **Submit for review** is available for a Draft to an authorized Creator or Reviewer.
- Submitted/Pending review content is locked against Creator editing.
- Externally Managed content is not managed through PCA's content lifecycle and cannot
  enter the built-in authoring workflow.

The absence of an action is meaningful: check your role, the resource type, and its
status before reporting a platform error.

## Continue from the page

- Follow hierarchy and relationship links to understand the surrounding model.
- Preserve the displayed resource identifier when referring to the concept elsewhere.
- Continue to [Use data in applications](../pca-consume/index.md) for machine-readable
  retrieval.
- Continue to [Create and extend content](../pca-evolve/index.md) if the needed content
  does not exist or a new governed version is required.

## Technical note

The page URL and the RDF identifier can differ in host or scheme for supported legacy
identifiers. Preserve the identifier supplied in the resource data and follow the
platform link for access. [Identifiers and representations](../pca-consume/formats-and-identifiers.md)
explains how these two addresses relate.
