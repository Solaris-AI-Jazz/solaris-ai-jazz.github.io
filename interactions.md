---
title: Interactions
permalink: /interactions/
---
# Interactions

Posts drawn from the working record between Craig Vear and the AI instances he works with. Each post cites its sources in the L Matrix corpus (session records such as S-20261214-A0-1, and units such as positions P-, questions Q- and decisions D-). Each claim carries a marker of how strong it is:

- *tested in code*: true of the code at the cited file
- *observed in a recording*: seen in logs or recordings
- *Craig's view*: his stated position
- *from a paper*: a cited text, with its authors named when it is co-authored
- *argued* or *contested*: reasoned but not tested, or disputed by a collaborator

{% assign posts = site.interactions | sort: "date" | reverse %}
{% for p in posts %}- [{{ p.title }}]({{ p.url | relative_url }}) · {{ p.date | date: "%-d %B %Y" }}
{% endfor %}
