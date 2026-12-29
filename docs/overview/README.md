# DOLCE at a glance

![DOLCE overview: Endurants; Perdurants; Qualities; Regions](overview.svg)

Drawn from DOLCEbasic 3.5, Laboratory for Applied Ontology. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Endurants | Physical object (3), Social object (5), Mental object (1), Amount of matter (1), Feature (1) |
| Perdurants | Event (3), Stative (3) |
| Qualities | Physical quality (2), Temporal quality (2), Abstract quality (1) |
| Regions | Physical region (2), Temporal region (2), Abstract region (1) |

## Relationships on the map

- Physical region → `constant quale of` → Physical quality
- Abstract region → `constant quale of` → Abstract quality
- Mental object → `specifically depends on` → Physical object
- Physical region → `constant quale of` → Abstract quality
- Temporal region → `quale of` → Temporal quality
- Abstract region → `constant quale of` → Physical quality

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
