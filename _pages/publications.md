---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: false
---

<div class="rd-pubs">

<h2>Publications</h2>
<p>You can also find my articles on <a href="https://scholar.google.com/citations?view_op=list_works&hl=en&user=ihmVN2EAAAAJ">my Google Scholar profile</a>.</p>

{% assign pubs = site.publications | sort: "date" | reverse %}
{% assign years = pubs | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in years %}
<h2>{{ year.name }}</h2>
<div class="rd-grid">
  {% for post in year.items %}
  <a class="rd-card rd-c-{{ post.color | default: 'teal' }}" href="{% if post.paperurl %}{{ post.paperurl }}{% else %}{{ post.url }}{% endif %}">
    <div class="rd-cover"><span>{{ post.title }}</span></div>
    <div class="rd-card-body">
      <span class="rd-badge">{{ post.badge | default: post.venue }}</span>
      {% if post.authors %}<div class="rd-card-authors">{{ post.authors }}</div>{% endif %}
      <div class="rd-card-desc">{{ post.venue }}, {{ post.date | date: "%Y" }}</div>
    </div>
  </a>
  {% endfor %}
</div>
{% endfor %}

</div>
