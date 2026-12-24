---
title: Search
---
<h2>記事検索</h2>

<div class="search-controls">
  <input
    type="search"
    id="search-input"
    class="search-input"
    placeholder="キーワードを入力（スペース区切りでAND検索）"
    aria-label="記事を検索"
    autocomplete="off"
  >
  <select id="search-category" class="search-select" aria-label="カテゴリで絞り込み">
    <option value="">すべてのカテゴリ</option>
  </select>
</div>

<p id="search-status" class="search-status">読み込み中...</p>
<ul id="search-results" class="archive-list"></ul>

<script>
  (function () {
    var input = document.getElementById('search-input');
    var catSelect = document.getElementById('search-category');
    var statusEl = document.getElementById('search-status');
    var resultsEl = document.getElementById('search-results');
    var posts = [];

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function populateCategories(items) {
      var counts = {};
      items.forEach(function (post) {
        (post.categories || []).forEach(function (cat) {
          counts[cat] = (counts[cat] || 0) + 1;
        });
      });
      Object.keys(counts)
        .sort(function (a, b) {
          return counts[b] - counts[a];
        })
        .forEach(function (cat) {
          var opt = document.createElement('option');
          opt.value = cat;
          opt.textContent = cat + ' (' + counts[cat] + ')';
          catSelect.appendChild(opt);
        });
    }

    function render() {
      var raw = input.value.trim().toLowerCase();
      var terms = raw ? raw.split(/\s+/) : [];
      var selectedCat = catSelect.value;

      var matched = posts.filter(function (post) {
        if (selectedCat && (post.categories || []).indexOf(selectedCat) === -1) {
          return false;
        }
        if (terms.length === 0) return true;
        var haystack = [
          post.title || '',
          (post.categories || []).join(' '),
          (post.tags || []).join(' '),
          post.excerpt || ''
        ]
          .join(' ')
          .toLowerCase();
        return terms.every(function (term) {
          return haystack.indexOf(term) !== -1;
        });
      });

      if (terms.length === 0 && !selectedCat) {
        statusEl.textContent = '全 ' + posts.length + ' 件中、最新20件を表示しています（キーワードまたはカテゴリで絞り込めます）。';
        matched = matched.slice(0, 20);
      } else {
        statusEl.textContent = matched.length + ' 件の記事が見つかりました。';
      }

      if (matched.length === 0) {
        resultsEl.innerHTML = '<li class="search-empty">該当する記事が見つかりませんでした。</li>';
        return;
      }

      resultsEl.innerHTML = matched
        .map(function (post) {
          var cats = (post.categories || [])
            .map(function (c) {
              return '<span class="post-category">' + escapeHtml(c) + '</span>';
            })
            .join(' ');
          return (
            '<li class="archive-item">' +
            '<div class="archive-item-main">' +
            '<span class="archive-date">' + escapeHtml(post.date) + '</span>' +
            '<a class="archive-title" href="' + escapeHtml(post.url) + '">' + escapeHtml(post.title) + '</a>' +
            '</div>' +
            (cats ? '<div class="archive-cats">' + cats + '</div>' : '') +
            '</li>'
          );
        })
        .join('');
    }

    var params = new URLSearchParams(window.location.search);
    var initialQ = params.get('q') || '';
    var initialCat = params.get('cat') || '';

    fetch('{{ "/search.json" | relative_url }}')
      .then(function (res) {
        if (!res.ok) throw new Error('HTTP ' + res.status);
        return res.json();
      })
      .then(function (data) {
        posts = data;
        populateCategories(posts);
        if (initialQ) input.value = initialQ;
        if (initialCat) catSelect.value = initialCat;
        render();
      })
      .catch(function () {
        statusEl.textContent = '検索インデックスの読み込みに失敗しました。';
      });

    input.addEventListener('input', render);
    catSelect.addEventListener('change', render);
  })();
</script>
