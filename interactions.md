---
title: Interactions
permalink: /interactions/
---
# Interactions

Posts drawn from the working record between Craig Vear and the AI instances he works with, and from the papers, code and works that led to Solaris. They are listed by the **period** each post is about, oldest first, so the page reads as a timeline. Each post cites its sources: papers and code for the years before the L Matrix, and corpus session records (such as S-20261214-A0-1) and units (positions P-, questions Q-, decisions D-) after it.

Each claim carries a marker of how strong it is:

- *tested in code*: true of the code at the cited file
- *observed in a recording*: seen in logs or recordings
- *Craig's view*: his stated position
- *from a paper*: a cited text, with its authors named when it is co-authored
- *argued* or *contested*: reasoned but not tested, or disputed by a collaborator
- *speculative*: an open idea offered to provoke thought, not yet argued in full

<!-- Posts are sorted by their `order` number (chronological: 100 = 2014, and so on).
     `period` is the label shown. -->
{% assign posts = site.interactions | sort: "order" %}
| Period | Post |
| --- | --- |
{% for p in posts %}| {{ p.period }} | [{{ p.title }}]({{ p.url | relative_url }}) |
{% endfor %}
