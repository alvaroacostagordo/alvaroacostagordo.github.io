---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 3
---

{% assign cv = site.data.cv.cv %}
<div class="portfolio-cv">
  <section class="card cv-section" aria-labelledby="cv-contact">
    <h2 id="cv-contact">Contact Information</h2>
    <p><strong>{{ cv.name | escape }}</strong><br>{{ cv.label | escape }}</p>
    <p><a href="mailto:{{ cv.email | escape }}">{{ cv.email | escape }}</a> · {{ cv.location | escape }}</p>
  </section>

  {% for section in cv.sections %}
    {% assign section_name = section[0] %}
    {% assign section_id = section_name | slugify | prepend: 'cv-' %}
    <section class="card cv-section" aria-labelledby="{{ section_id }}">
      <h2 id="{{ section_id }}">{{ section_name | escape }}</h2>
      {% if section_name == 'Certificates' or section_name == 'Languages' %}
        <ul class="cv-details">
          {% for entry in section[1] %}
            <li><strong>{{ entry.name | escape }}</strong> · {{ entry.issuer | default: entry.summary | escape }}</li>
          {% endfor %}
        </ul>
      {% else %}
        {% for entry in section[1] %}
          {% assign title = entry.position | default: entry.name %}
          {% if entry.studyType %}
            {% assign title = entry.studyType | append: ' in ' | append: entry.area %}
          {% endif %}
          {% assign organisation = entry.institution | default: entry.company | default: entry.event %}
          {% assign start_month = entry.start_date | default: entry.date %}
          {% assign start_date = start_month | append: '-01' %}
          {% assign end_year = entry.end_date | slice: 0, 4 %}
          {% assign start_year = start_month | slice: 0, 4 %}
          <article class="cv-entry">
            <header class="cv-entry-header">
              <div>
                <h3>
                  {% if entry.program_url %}
                    <a href="{{ entry.program_url | escape }}">{{ title | escape }}</a>
                  {% else %}
                    {{ title | escape }}
                  {% endif %}
                </h3>
                <p class="cv-affiliation">
                  {% if entry.url %}<a href="{{ entry.url | escape }}">{{ organisation | escape }}</a>{% else %}{{ organisation | escape }}{% endif %}
                  {% if entry.location %}<span> · {{ entry.location | escape }}</span>{% endif %}
                </p>
              </div>
              {% if start_month %}
                <p class="cv-date">
                  {% if entry.end_date == 'present' %}
                    <time datetime="{{ start_month }}">{{ start_date | date: '%b %Y' }}</time> – Present
                  {% elsif entry.end_date and start_month != entry.end_date %}
                    {% assign end_date = entry.end_date | append: '-01' %}
                    {% if start_year == end_year %}
                      <time datetime="{{ start_month }}">{{ start_date | date: '%b' }}</time>–<time datetime="{{ entry.end_date }}">{{ end_date | date: '%b %Y' }}</time>
                    {% else %}
                      <time datetime="{{ start_month }}">{{ start_date | date: '%b %Y' }}</time> – <time datetime="{{ entry.end_date }}">{{ end_date | date: '%b %Y' }}</time>
                    {% endif %}
                  {% else %}
                    <time datetime="{{ start_month }}">{{ start_date | date: '%b %Y' }}</time>
                  {% endif %}
                </p>
              {% endif %}
            </header>
            {% if entry.summary %}<p class="cv-summary">{{ entry.summary | escape }}</p>{% endif %}
            {% if entry.highlights %}
              <ul class="cv-highlights">
                {% for highlight in entry.highlights %}<li>{{ highlight | markdownify }}</li>{% endfor %}
              </ul>
            {% endif %}
          </article>
        {% endfor %}
      {% endif %}
    </section>
  {% endfor %}
</div>
