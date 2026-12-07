---
title: Search and filter
description: Use PCA search to find resources, narrow results, check status, and avoid duplicate proposals.
---

Use Search to move from a name, phrase, or identifier to a resource you can assess. It
is useful both when you know exactly what you need and when you are still comparing
possible terms, types, properties, symbols, or libraries. Libraries and Search are
available without a PCA role.

## Browse a collection

Open **Libraries** and find **Our collections**. Enter a name in **Find a collection**,
or expand a content category and its folders. A folder's count includes collections
in its subfolders. The same collection can appear in more than one folder and counts
once in the overall total.

Choose **Content category** to narrow the list to one branch. Use **Collection type**
when available, or **Clear filters** to start again. A visible collection without a
folder can appear under **Unfiled collections**. If a collection is absent from the
overview, try Search or open its known IRI.

## Find a resource or an external code

1. Open **Search**. Enter a name, synonym, IRI or external catalogue code.
2. Narrow the results with **Collections**, **Status** or **Type**. Selecting two
   collections includes results from either collection.
3. To find out how an external code relates to the result, expand its **Mapping** or
   **Definition source** explanation. A mapping shows the direction and kind of
   relationship. A definition source identifies evidence for the wording.
4. Open a result and compare its definition, collection and status before reuse.

For example, a search for `00123` might find a class mapped to that external code
and a different class whose definition cites it. Under **Reference type**, choose
**Mappings** or **Definition sources** to narrow the results. With both selected,
either kind qualifies. Clear both to include ordinary text matches again.

Under **Catalogue / source**, select a source to include all its releases or expand it
to select a specific release. **Version not specified** means the reference has no
recorded version. A result with several matching references appears once. Mappings
and citations involving known Rejected or Deprecated resources are excluded from
reference matches.

## Read the results in context

A matching label is only a starting point. Open plausible results and compare:

- the preferred label or other labels
- the type of content you are looking at
- the ontology or collection it belongs to
- status, especially Draft, Pending review or Externally managed
- replacement links and external mappings.

Search broadly first and narrow the wording as you learn the terminology. If several
results look similar, compare their definitions and relationships rather than choosing
by label alone. Creators should do this before authoring: the platform may perform its
own checks, but it cannot decide that two differently worded concepts mean the same
thing.

## Search from an application

For code, a Reader or Creator can use `GET /search/search-index` to obtain identifiers
and context for the next retrieval step. The route may be omitted from Swagger; the
[API endpoint and error reference](../pca-consume/api-reference.md) describes its access
and response behavior. To interpret a result before retrieving it, continue to
[Read and assess content pages](understand-content-pages.md).
