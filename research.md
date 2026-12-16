---
# Built by Claude (Claude Code, claude-opus-5-5) in an interactive session with Andrew Hipp, 2026-12-14.
# Text from the WordPress site's "Research" page (database export, 2026-12-14).
permalink: /research/
title: Research
---

Research in our lab focuses on the diversification and evolution of plant lineages. We use the tools of molecular phylogenetics, phylogenomics, morphometrics, population genetics and field ecology to address foundational questions regarding the origins and maintenance of plant biodiversity, often with conservation implications. Our work is mostly strongly specimen-based and linked to our role as one of the Chicago Region's leading herbaria.

**Our projects address (and generally integrate across) three overarching questions:**

***How does introgressive gene flow shape terrestrial biodiversity?*** Oaks are foundation species, disproportionately impacting the ecosystems in which they grow. They also hybridize readily, sharing genes among species without losing their ecological and genetic cohesiveness as species. They thus serve as a model to disentangle the effects of introgression, phylogeny, natural selection, and environmental context on the evolution of plant diversity. My lab group focuses on oaks for much of our work but has also investigated how introgressive gene flow (hybridization followed by a history of backcrossing) moves genes between lineages and thus shapes diversification in *Bejaria*, *Tilia*, *Malus*, *Ficus*, *Carex*, and other genera. We aim to understand the importance of introgression to both lineage diversification and adaptation of individual species.

***How does the tree of life shape the assembly of biotic communities and inform management?*** My lab approaches plant biodiversity from the perspectives of the biotic community, the population, and the clade. Our work asks: *How does the phylogenetic diversity of a restored prairie influence microbial communities? How has the evolution of oaks and sedges shaped regional floras? What is the influence of vascular plant evolutionary history on leaf decomposition rates, plant productivity, vulnerability of forest plots to deer browse?* We aim to clarify how plant evolutionary history shapes and enables us to conserve and restore resilient biotic communities.

***What are the units and drivers of biodiversity?*** My lab group works across the tree of life to investigate the mechanisms underlying diversity at both macroevolutionary and microevolutionary scales. Our work aims to understand what species and lineages compose our world, how they come into existence and persist over time, and how we can use that information to develop useful classifications, identification resources, and management recommendations.

## Projects and areas of ongoing research

{% comment %}
This list builds itself from the .md files in the research/ folder, using each file's title.
Files with "order: 1", "order: 2", ... in their front matter come first; the rest follow alphabetically.
{% endcomment %}
{%- assign projects = site.pages | where_exp: "p", "p.path contains 'research/'" -%}
{%- assign ordered = projects | where_exp: "p", "p.order" | sort: "order" -%}
{%- assign unordered = projects | where_exp: "p", "p.order == nil" | sort: "title" -%}
{%- assign projects = ordered | concat: unordered %}
{% for p in projects %}
- [{{ p.title }}]({{ p.url | relative_url }})
{%- endfor %}

R code from our earlier publications is on the [Data & Code](/data-and-code/) page.
