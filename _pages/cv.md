---
title: "CV"
permalink: /cv/
description: "CV of Hansani Kaumadi: experience, education, awards, skills and certificates."
---

<p class="hang"><a href="{{ '/files/Hansani_Kaumadi_CV.pdf' | relative_url }}">Download the PDF</a></p>

<h2 class="hang">Experience</h2>

{% include entries.html items=site.data.profile.experience %}

<h2 class="hang">Education</h2>

{% include entries.html items=site.data.profile.education %}

<h2 class="hang">Awards</h2>

{% include entries.html items=site.data.profile.awards %}

<h2 class="hang">Skills</h2>

{% include skills.html %}

<h2 class="hang">Volunteering</h2>

{% include leadership.html %}

<h2 class="hang">Certificates</h2>

{% for c in site.data.profile.certifications %}<div class="row entry"><h3 class="side">{{ c.name }}<br><span>{{ c.org }}</span></h3><ul class="dated">{% for r in c.courses %}<li>{{ r.title }} <span>{{ r.date }}</span></li>{% endfor %}</ul></div>
{% endfor %}
