---
title: "CV"
permalink: /cv/
description: "CV of Hansani Kaumadi: experience, education, awards, leadership and certifications."
---

<p><a class="btn" href="{{ '/files/Hansani_Kaumadi_CV.pdf' | relative_url }}">Download CV (PDF)</a></p>

## Experience

{% include entries.html items=site.data.profile.experience %}

## Education

{% include entries.html items=site.data.profile.education %}

## Awards

{% include entries.html items=site.data.profile.awards %}

## Skills

{% include skills.html %}

## Leadership and volunteering

{% include leadership.html %}

## Certifications

<div class="groups">
{% for c in site.data.profile.certifications %}<section><h3>{{ c.name }}</h3><p class="org">{{ c.org }}</p><ul>{% for r in c.courses %}<li><span>{{ r.title }}</span><span class="date">{{ r.date }}</span></li>{% endfor %}</ul></section>
{% endfor %}</div>
