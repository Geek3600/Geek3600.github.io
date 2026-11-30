---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Downloadable CV

<p><a href="{{ base_path }}/files/Academic_CV.pdf" class="btn btn--primary">Open CV PDF</a></p>

<iframe
  src="{{ base_path }}/files/Academic_CV.pdf#view=FitH"
  title="Huayang Yuan CV"
  width="100%"
  height="1100"
  style="border: 1px solid var(--global-border-color); border-radius: 4px;">
  <p>Your browser cannot display the PDF preview. <a href="{{ base_path }}/files/Academic_CV.pdf">Open the CV PDF</a>.</p>
</iframe>

Education
======
* M.S. in School of Computer Science, Fudan University, 2025-present
* B.S. in School of Communication Engineering, Xidian University, 2021-2025


Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Service and leadership
======
* Currently signed in to 43 different slack teams
