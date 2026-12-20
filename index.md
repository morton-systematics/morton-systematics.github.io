---
# Built by Claude (Claude Code, claude-opus-5-5) in an interactive session with Andrew Hipp, 2026-12-14.
# Text from the WordPress site's "Welcome" page (database export, 2026-12-14).
title: Home
---

Welcome to the Systematics Lab and Herbarium of [The Morton Arboretum](https://mortonarb.org). We are a group with diverse interests in plant biodiversity science, united by an interest in the diversification and evolution of plant lineages, investigated using the tools of molecular phylogenetics, population genetics, cytogenetics, and herbarium study. We welcome visiting researchers at the undergraduate, graduate, and postgraduate level to collaborate in ongoing projects or develop new projects. Please email [Andrew](mailto:ahipp@mortonarb.org) (the Lab PI) to discuss opportunities, or reach out to [any of us](/people/) if you have questions.

<div class="columns">
<div class="box box-dark" markdown="1">
## Lab Mission

<!-- The Plant Systematics Lab asks three fundamental questions: *When and how did plant species and lineages arise? What genetic and physical traits delimit plant species and lineages? How do species' attributes shape our world?* -->

The Plan Systematics Lab asks three fundamental questions: *How does introgressive gene flow shape terrestrial biodiversity? How does the tree of life shape the assembly of biotic communities and inform management? What are the units and drivers of biodiversity?* Together, these questions allow us to investigate how biodiversity shapes our world.

Rooted in systematics and specimen-based natural history, we work at the interface of species, clades, communities, and genomes. We integrate our research with mentorship across all levels of experience, with the goal of cultivating scientific identity and the habits of close observation.
</div>
<div class="box box-light" markdown="1">
## Lab Vision

We envision our research group as a hub connecting diverse disciplines through systematics, and connecting and enabling the work of diverse researchers.

We envision our research as a foundation for biodiversity stewardship and appreciation of the natural world.

We aim to create an environment of informal knowledge-sharing among students, postdocs, and staff to promote best research practices and inspire excellent work across backgrounds and professional levels.
</div>
</div>

## Recent news

<ul class="post-list">
{% for post in site.posts limit:5 %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  <p class="entry-meta">{{ post.date | date: "%B %-d, %Y" }}</p></li>
{% endfor %}
</ul>

[All news](/news/)
