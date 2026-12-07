---
title: CFIHOS+ extensions
description: Choose and complete a Creator workflow for CFIHOS+ classes, properties, picklists, units, and dimensions.
---

Use CFIHOS+ when standard CFIHOS content does not cover a governed need and the new
resource must remain connected to the CFIHOS structure. Start by identifying what is
missing; each resource has different parent, value, and review rules.

## Choose the resource to create

| If you need to add... | Continue to | Important context |
|---|---|---|
| An equipment or tag classification | [Equipment and tag classes](cfihos-equipment-and-tag-classes.md) | Choose the right hierarchy and distinguish inherited from direct properties. |
| A value carried by a class | [Properties](cfihos-properties.md) | Decide whether the value is numeric, controlled text, free text, or Boolean. |
| A governed list of allowed values | [Picklists](cfihos-picklists.md) | The parent and its values are one review aggregate. |
| A physical quantity model or measurement expression | [Units and dimensions](cfihos-units-and-dimensions.md) | Create or select the dimension before the unit and numeric property. |

## CFIHOS identifier numbers

The target library determines how a CFIHOS+ identifier is assigned. With automatic
numbering, save the Draft to receive its IRI. With controlled manual numbering,
enter the eight digits assigned by your organization in **CFIHOS identifier number**.
The form shows the complete identifier. For example, equipment number `30000042` in
a library with prefix `ORG` gives `https://posccaesar.org/cfihos-plus/ORG-30000042`.

| Content type | First two digits |
|---|---|
| Equipment or tag class | `30` |
| Property | `40` |
| UoM dimension | `45` |
| Picklist | `50` |
| Picklist value | `60` |
| Unit of measure | `65` |

Enter digits only. An assigned number can skip a gap but must be unused for that
prefix and belong to the correct series. The number is fixed after the first Draft
save. In a manually numbered picklist, each new value needs its own assigned number.

## How the workflow fits together

First [prepare the common authoring information](prepare-to-create-content.md), then use
the selected guide for its specific fields and relationships. All of the guides cover
the PCA form and the relevant Creator routes. Equipment and tag class authoring can also
look up properties inherited from a chosen parent; that lookup supports the authoring
form and is not a general consumer endpoint.

After saving, inspect the generated Draft and use
[Work with drafts and submit content](drafts-and-submission.md) when it is complete.
[Definition sources and external mappings](definition-sources-and-mappings.md) explains
the evidence and mapping choices shared by these resources.
