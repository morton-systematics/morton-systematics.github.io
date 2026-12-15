---
# Built by Claude (Claude Code, claude-opus-5-5) in an interactive session with Andrew Hipp, 2026-12-14.
permalink: /news/
title: News
---

<ul class="post-list">
{% for post in site.posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  <p class="entry-meta">{{ post.date | date: "%B %-d, %Y" }}</p></li>
{% endfor %}
</ul>
