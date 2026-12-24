---
title: Archive
---
<h2>記事アーカイブ（全 {{ site.posts.size }} 件）</h2>

{% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}

<div class="jump-pills">
  {% for year in posts_by_year %}
    <a class="jump-pill" href="#year-{{ year.name }}">{{ year.name }}年 ({{ year.items.size }})</a>
  {% endfor %}
</div>

{% for year in posts_by_year %}
  <section class="archive-year" id="year-{{ year.name }}">
    <h3>{{ year.name }}年 <span class="count-badge">{{ year.items.size }}件</span></h3>
    {% assign posts_by_month = year.items | group_by_exp: "post", "post.date | date: '%m'" %}
    {% for month in posts_by_month %}
      <h4 class="archive-month">{{ year.name }}年{{ month.name }}月 ({{ month.items.size }})</h4>
      <ul class="archive-list">
        {% for post in month.items %}
          <li class="archive-item">
            <div class="archive-item-main">
              <span class="archive-date">{{ post.date | date: "%Y-%m-%d" }}</span>
              <a class="archive-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
            </div>
            {% if post.categories.size > 0 %}
              <div class="archive-cats">
                {% for category in post.categories %}
                  <a class="post-category" href="{{ '/categories.html' | relative_url }}#cat-{{ category | slugify: 'raw' }}">{{ category }}</a>
                {% endfor %}
              </div>
            {% endif %}
          </li>
        {% endfor %}
      </ul>
    {% endfor %}
  </section>
{% endfor %}
