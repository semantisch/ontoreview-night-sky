<a id="quality"></a>
# 4 Quality report

1 check ran on this version and found 2 distinct problems: **2** suggestions.

<a id="quality-issues"></a>
## Issues at a glance

*Each problem once, with the checks that reported it. The sections below keep each check's own report.*

| Problem | Severity | Affected | Found by |
| --- | --- | --- | --- |
| Possible re-definition of a standard term | suggestion | [Observation](classes.md#observation), [Star](classes.md#star) | [OntoReview](#quality) |
| No version information | suggestion | *the ontology as a whole* | [OntoReview](#quality) |

**info** · No version information (1) `OR004`

*Add owl:versionInfo and owl:versionIRI to make releases citable and comparable.*

- No owl:versionIRI.

**info** · Possible re-definition of a standard term (2) `OR029`

*A term defined here has the same label or name as a term of a widely reused vocabulary (the term database and, when online, OLS and BioPortal). Reusing the standard IRI, or declaring the two equivalent, makes the ontology interoperable with data that already uses it.*

- “Observation” has the same name as `http://www.cidoc-crm.org/extensions/crmsci/S27_Observation`, `https://w3id.org/biolink/vocab/KnowledgeLevelEnum#observation`, `qb:Observation`; if it means the same thing, consider reusing it. ([§](classes.md#observation))
- “Star” has the same name as `http://dbpedia.org/ontology/Star`; if it means the same thing, consider reusing it. ([§](classes.md#star))
