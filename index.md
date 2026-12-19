---
title: "Solaris: Crafting AI Sentience in Music"   # same as the site title, so the tab shows it once
---
<!-- Home page. The two lists below fill themselves from the newest posts. -->
<!-- Banner: a frame of Fabrizio Poltronieri's Backstage score. -->
<div class="hero" style="background-image: url('{{ '/assets/img/backstage/backstage-1.jpg' | relative_url }}')" role="img" aria-label="A frame from Backstage, the visual score by Fabrizio Poltronieri: overlapping blue, cyan and magenta shards"><p>An AI jazz ensemble, and the record of what we learn from it.</p></div>

**Solaris** is a jazz ensemble in which AI musicians improvise live with a human drummer, Craig Vear. Since 2019 it has grown in stages. Each stage has its own codebase, its own album and its own questions, and each takes its name from the ocean's formations in Stanisław Lem's *Solaris*. Its long aim is an AI that leads aesthetic development and may have something like perceptual experience within musicking. That aim is held as a question, not a claim.

This site charts how the project's theory, philosophy, engineering and music develop. It is drawn from the L Matrix, the project's working record of the thinking between Craig and his AI collaborators.

[Listen on Bandcamp](https://solarisjazz.bandcamp.com/) · [Read the history](/history/)

## Latest Interactions
{% assign posts = site.interactions | sort: "date" | reverse %}
{% for p in posts limit: 5 %}- [{{ p.title }}]({{ p.url | relative_url }}) · {{ p.date | date: "%-d %B %Y" }}
{% else %}*The first posts are on their way.*
{% endfor %}

## From Giese's Catalogue
{% assign entries = site.giese | sort: "date" | reverse %}
{% for p in entries limit: 3 %}- [{{ p.title }}]({{ p.url | relative_url }})
{% else %}*The first entries are on their way.*
{% endfor %}
