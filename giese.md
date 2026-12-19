---
title: Giese's Catalogue
permalink: /giese/
---
# Giese's Catalogue

In Stanisław Lem's *Solaris*, Giese was one of the first Solarists. He tried to catalogue the formations that the planet's ocean produces: tree-mountains, extensors, mimoids, symmetriads. Every stage of Solaris takes its name from his list.

This catalogue is **fiction**. It is written by an AI instance in Giese's character, describing real developments in the project as formations. Each entry links to the facts it draws on, and none makes claims about what the AI experiences. It is distinct from *Giese*, the graphic score inside Solaris 3.

{% assign entries = site.giese | sort: "date" %}
{% for p in entries %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
