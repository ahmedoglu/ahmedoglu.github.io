---
title: "Conferences & Workshops"
permalink: /talks/
class: talks-page
lead: Conference and workshop presentations and invited working groups on defense procurement, security cooperation, European defense discourse, and defense innovation.
description: Conference and workshop presentations and invited working groups of Mümin Ahmedoğlu on defense procurement, security cooperation, and European defense.
banner: /images/speaking.jpg
banner_webp: /images/speaking.webp
banner_alt: Mümin Ahmedoğlu speaking at a podium
banner_position: 35% 30%
---

<div class="talk-list">
{%- assign _talks = site.talks | sort: "date" | reverse -%}
{%- for t in _talks %}
{% include talk-item.html t=t %}
{%- endfor %}
</div>
