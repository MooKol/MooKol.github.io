---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a researcher at the [Chair of Computing in Civil and Building Engineering](https://www.cee.ed.tum.de/ccbe/) at the Technical University of Munich. My work focuses on construction robotics, physics-based robotic simulation and control, BIM-driven task planning, and autonomous data acquisition for the built environment.

## Publications

<div class="profile-publications">
{% assign profile_publications = site.publications | sort: "date" | reverse %}
{% for post in profile_publications %}
  {% include archive-single.html %}
{% endfor %}
</div>

[View all publications]({{ base_path }}/publications/){: .btn .btn--primary}
