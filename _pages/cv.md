---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D. candidate in Civil Engineering, Institute of Rock and Soil Mechanics, Chinese Academy of Sciences, 2024 – present
* B.Eng. in Exploration Technology and Engineering (drilling engineering direction), China University of Geosciences (Wuhan), 2020 – 2024

Research interests
======
* Slope disaster monitoring and prevention
* Relationship between electrical resistivity and rock strength
* Clustering-based zoning for slope stability assessment
* Geotechnical numerical modeling and scientific visualization

Skills
======
* Numerical modeling: Phase2 (RS2), FLAC3D, GeoStudio, Abaqus
* Programming and analysis: Python, MATLAB
* Visualization and plotting: Matplotlib, Origin, ParaView
* Academic writing and engineering analysis

Publications
======
  <ul>{% for post in site.publications %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
