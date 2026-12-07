---
title: Use SchedEx
description: Find SchedEx terms, read their value requirements, and retrieve published lists through the API.
---

!!! note "Available for testing only"
    SchedEx is under development. Its terms, requirements and API responses may change.

Open **SchedEx** in Libraries to find its terms.
Choose **SchedEx names** in the menu if you know the names used in a schedule, or
**Descriptive names** if you are learning the terminology. When a term has only one
name, both settings show it.

## Read a term and its requirements

Read the definition and value requirements as you would on other PCA content pages.
The requirements describe the value to supply **if the term is used**. The exchange
determines which terms the schedule needs. Check which fields are required and
whether a format is required or recommended. Choose **Technical** to inspect a
format or follow its rule source to the SHACL shape.

The value you supply depends on the term. For example, **Hot work required** takes
a true or false value. Two terms also have published reference lists.

- **Country** requires a three-letter uppercase code, a description and a country IRI.
  Its list is advisory. For example, the entry for Norway gives `NOR`, `Norway` and
  the original EU country IRI. Select the code to open the entry in PCA.
- **Decision gate milestone** has a list of decision gates. Use it to look up a gate
  code such as `DG2` and its description.

## Retrieve a collection or term

Request `application/json` from the SchedEx collection to get its metadata
and a list of member identifiers and labels. Follow a **term's** IRI to get its
definition, examples, requirements and published lists. These requests are public.

```bash
curl --header 'Accept: application/json' \
  'https://posccaesar.org/collection/schedule-exchange'

country='https://posccaesar.org/collection/schedule-exchange/R-f5cf755a-7dab-4391-bf5e-c59ec04f3730'
curl --header 'Accept: application/json' "$country"
curl --header 'Accept: application/json' "$country?valueLists=summary"
```

SchedEx terms return more compact JSON than other content by default. Include
`detailLevel` for the same type of response as for other content.

By default, a term's list of allowed values returns a reference for each entry. Add
`valueLists=summary` when you only need the identifier, label and count for the list
itself. For example, use the summary to show how many country choices are available
before loading the entries.

If `NeedsFullRules` is true, follow `RuleIris` or request `text/turtle` from the term
to read constraints beyond the short JSON description. Within `AnyOf`, at least one
of the listed alternatives must apply.
