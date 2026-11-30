---
layout: default
---

<h1>Some Fun Papers</h1>

<p class="lead">A collection of papers I find interesting and want to keep handy for future reference, with some notes quickly taken.</p>

<p class="updated">Last updated: {{ site.time | date: "%B %-d, %Y" }}</p>

<div class="search">
  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg>
  <input type="text" id="searchInput" oninput="searchPapers()" placeholder="Search by title, author, or keyword..." aria-label="Search publications">
</div>

<div id="noResultsMessage" class="empty">No publications found matching your search.</div>

<nav class="category-nav" aria-label="Categories">
{% for dataset in site.data %}
  {% assign category_slug = dataset[0] %}
  {% if category_slug == 'dream_publications' %}{% continue %}{% endif %}
  {% assign category_name = category_slug | replace: '_', ' ' | capitalize %}
  {% if category_slug == 'generic_detector_rd' %}{% assign category_name = 'Generic Detector R&D' %}{% endif %}
  <a href="#{{ category_slug }}">{{ category_name }}</a>
{% endfor %}
</nav>

<div id="paperList">
{% for dataset in site.data %}
  {% assign category_slug = dataset[0] %}
  {% if category_slug == 'dream_publications' %}{% continue %}{% endif %}
  {% assign category_papers = dataset[1] %}
  {% assign category_name = category_slug | replace: '_', ' ' | capitalize %}
  {% if category_slug == 'generic_detector_rd' %}{% assign category_name = 'Generic Detector R&D' %}{% endif %}

  <section class="category-section" id="{{ category_slug }}">
    <h2>{{ category_name }}</h2>
    <ul class="paper-list">
    {% assign sorted_papers = category_papers | sort: "year" | reverse %}
    {% for paper in sorted_papers %}
      <li class="paper-item">
        <a href="{{ paper.url }}" target="_blank" class="paper-title">{{ paper.title }}</a><span class="paper-year">({{ paper.year }})</span>
        {% if paper.authors or paper.journal %}
        <div class="paper-meta">
          {% if paper.authors %}<em>{{ paper.authors }}</em>{% endif %}
          {% if paper.authors and paper.journal %}<br>{% endif %}
          {% if paper.journal %}Published in: {{ paper.journal }}{% endif %}
        </div>
        {% endif %}
        {% if paper.notes %}
        <div class="paper-notes">
          <div class="h">Notes</div>
          {{ paper.notes | markdownify }}
        </div>
        {% endif %}
      </li>
    {% endfor %}
    </ul>
  </section>
{% endfor %}
</div>

<button onclick="scrollToTop()" id="backToTopBtn" title="Go to top">↑ Top</button>

<script>
function searchPapers() {
  const input = document.getElementById('searchInput').value.toLowerCase();
  const items = document.getElementsByClassName('paper-item');
  const sections = document.getElementsByClassName('category-section');
  let anyVisible = false;

  for (const item of items) {
    item.hidden = !item.innerText.toLowerCase().includes(input);
  }
  for (const section of sections) {
    const visible = section.querySelectorAll('.paper-item:not([hidden])').length > 0;
    section.hidden = !visible;
    anyVisible = anyVisible || visible;
  }
  document.getElementById('noResultsMessage').style.display = anyVisible ? 'none' : 'block';
}

const topButton = document.getElementById('backToTopBtn');
window.addEventListener('scroll', function () {
  topButton.style.display = document.documentElement.scrollTop > 300 ? 'block' : 'none';
});

function scrollToTop() {
  window.scrollTo({ top: 0 });
}
</script>
