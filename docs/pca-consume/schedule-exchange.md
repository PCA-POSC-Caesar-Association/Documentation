---
title: Use Schedule Exchange
description: Find Schedule Exchange terms, read their value requirements, and retrieve published lists through the API.
---

Open **Schedule Exchange** in Libraries to find the terms used in a schedule exchange.
Choose **SchedEx names** in the menu if you know the names used in a schedule, or
**Descriptive names** if you are learning the terminology. When a term has only one
name, both settings show it.

## Read a term and its requirements

Open **Country** and expand its published list. The entry for Norway gives the code
`NOR`, the description `Norway` and the original EU country IRI. Select the code to
open the entry in PCA.

Use the list to find a reference value. To check a value you supply, read the term's
requirements. Country requires a three-letter uppercase code, a description and a
country IRI. The exchange determines whether a schedule needs Country at all.

Other terms can show a recommended format alongside required fields. Choose
**Technical** to inspect the format or follow the rule source to the SHACL shape.

## Retrieve a collection or term

Request `application/json` from the Schedule Exchange collection to get its metadata
and a list of member identifiers and labels. Follow a **term's** IRI to get its
definition, examples, requirements and published lists. These requests are public.

```bash
curl --header 'Accept: application/json' \
  'https://posccaesar.org/collection/schedule-exchange'

country='https://posccaesar.org/collection/schedule-exchange/R-f5cf755a-7dab-4391-bf5e-c59ec04f3730'
curl --header 'Accept: application/json' "$country"
curl --header 'Accept: application/json' "$country?valueLists=summary"
```

Omit `detailLevel` for compact JSON. By default, each published list on a term
includes its entries with `Code`, `Description` and `Iri`. Add `valueLists=summary`
when you need only the list identifier, label and count. For example, use the summary
to show how many country choices are available before loading the entries.

If `NeedsFullRules` is true, follow `RuleIris` or request `text/turtle` from the term
to read constraints beyond the short JSON description. Within `AnyOf`, at least one
of the listed alternatives must apply.
