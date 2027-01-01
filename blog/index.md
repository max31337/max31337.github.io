---
layout: default
title: Engineering journal
description: Notes and case studies on backend systems, APIs, and enterprise integration.
---
<section class="journal-page" aria-labelledby="journal-title">
  <header class="journal-index-heading">
    <div class="journal-heading-copy">
      <p class="section-kicker">07 / Engineering journal</p>
      <h1 id="journal-title">Notes on systems <span>that connect.</span></h1>
      <p class="journal-intro">Short write-ups on backend systems, integration, and the decisions that help services stay dependable.</p>
    </div>
    <a class="journal-subscribe" href="{{ '/rss/' | relative_url }}">Subscribe via RSS <span aria-hidden="true">↗</span></a>
  </header>

  <div class="journal-feed" aria-label="Journal entries">
    {% for post in site.posts %}
      {% assign words = post.content | strip_html | strip_newlines | replace: '  ', ' ' | split: ' ' | size %}
      {% assign minutes = words | divided_by: 200 | plus: 1 %}
      <article class="journal-entry">
        <div class="journal-entry-meta">
          <span class="journal-entry-index">{{ forloop.index | prepend: '0' }}</span>
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %d, %Y" }}</time>
          <span>{{ minutes }} min read</span>
        </div>
        <div class="journal-entry-body">
          <p class="journal-entry-type">Engineering note</p>
          <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
          <p class="journal-entry-excerpt">{{ post.excerpt | strip_html | truncate: 160 }}</p>
          {% if post.tags %}
          <ul class="journal-tags" aria-label="Topics">
            {% for tag in post.tags %}<li>{{ tag }}</li>{% endfor %}
          </ul>
          {% endif %}
        </div>
        <a class="journal-entry-open" href="{{ post.url | relative_url }}" aria-label="Read {{ post.title }}"><span aria-hidden="true">↗</span></a>
      </article>
    {% endfor %}
  </div>
</section>
