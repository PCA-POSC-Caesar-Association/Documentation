---
title: Use content in the browser
description: Find, inspect, compare, and reference PCA content in the browser without writing code.
---

Use the browser when you need to understand a resource, compare alternatives, follow its
relationships, or copy a stable identifier without writing code. Libraries, Search,
and HTML content pages are available without a PCA role.

## Find and assess the content

1. Use [Find and understand data](../pca-explore/index.md) to locate the content you need.
2. Open the content page for the relevant item.
3. Confirm that the item is the correct concept, type, or resource.
4. Check status, source, mappings, and replacement links.
5. Copy the resource identifier—not only the browser address—when recording a semantic reference.
6. If you need the content in another system, continue to the API guides in this section.

Before copying the identifier, decide whether you need one item, a whole collection, or
broader ontology context. When software needs the result, continue to
[Find and retrieve data through the API](get-content-through-the-api.md) and
[Identifiers and representations](formats-and-identifiers.md).

## Download a collection

Open the collection's page and select **Download** to see the available formats.
You can download these files without signing in.

| Collection | What you can download |
|---|---|
| CFIHOS v2.0 base collection | Turtle, JSON-LD, TriG or N-Triples |
| CFIHOS+ library created through PCA that imports CFIHOS v2.0 directly or through another library | Excel or any of the four RDF formats. Externally Managed collections are excluded. |
| IDO core | Choose **Download ISO FDIS version**, then **Download Turtle file** for the copy submitted to ISO at the FDIS stage. For the current public ontology, use its resource IRI. |

Choose Excel to work with the members defined directly in a CFIHOS+ library.
For example, an equipment class appears on **Equipment classes**, and the properties
assigned to it appear on **Property assignments**. A property imported from another
library can appear there as a reference without becoming a row on **Properties**.
Check each member's recorded status before reuse. The workbook can include Drafts.

If the page has no download control, you can still request a supported representation
of its IRI. If a download is busy or times out, try again later. To request the same
attachment from software, see [Download a collection through the API](get-content-through-the-api.md#download-a-collection).
