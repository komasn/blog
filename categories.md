---
title: Categories
---
<h2>カテゴリ別一覧</h2>

<div class="jump-pills" id="category-index">
  {% for category in site.categories %}
    <a class="jump-pill" data-count="{{ category[1].size }}" href="#cat-{{ category[0] | slugify: 'raw' }}">{{ category[0] }} ({{ category[1].size }})</a>
  {% endfor %}
</div>

<div class="category-list">
  {% for category in site.categories %}
    {% assign sorted_posts = category[1] | sort: 'date' | reverse %}
    <section class="category-block" id="cat-{{ category[0] | slugify: 'raw' }}" data-count="{{ category[1].size }}">
      <h3>{{ category[0] }} <span class="count-badge">{{ category[1].size }}件</span></h3>
      <ul>
        {% for post in sorted_posts %}
          <li>
            <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            <span>{{ post.date | date: "%Y-%m-%d" }}</span>
          </li>
        {% endfor %}
      </ul>
    </section>
  {% endfor %}
</div>

<script>
  (function () {
    function sortByCount(containerSelector, itemSelector) {
      var container = document.querySelector(containerSelector);
      if (!container) return;
      var items = Array.prototype.slice.call(
        container.querySelectorAll(itemSelector)
      );
      items
        .sort(function (a, b) {
          return Number(b.dataset.count) - Number(a.dataset.count);
        })
        .forEach(function (item) {
          container.appendChild(item);
        });
    }

    sortByCount('#category-index', '.jump-pill');
    sortByCount('.category-list', '.category-block');
  })();
</script>
