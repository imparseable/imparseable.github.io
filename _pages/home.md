---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/research' | relative_url }}" class="chip">Computational Social Science</a>
<a href="{{ '/research' | relative_url }}" class="chip">AI for Good</a>
</div>

My research explores how knowledge is created, organized, represented, and communicated in an increasingly digital world. I pay particular attention to the systems and technologies that shape what we know and how we know it.

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

## About me

I'm Laura Ridenour, an Assistant Professor at the iSchool at the University of Missouri. My research explores how knowledge is created, organized, represented, and communicated. I pay particular attention to the systems and technologies that shape what we know and how we know it.
