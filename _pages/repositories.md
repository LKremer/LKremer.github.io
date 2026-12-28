---
layout: page
permalink: /software/
title: software
nav: true
nav_order: 3
_styles: |
  .software-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 20rem), 1fr));
    gap: 1rem;
    margin: 1rem 0 2rem;
  }

  .software-card {
    display: flex;
    flex-direction: column;
    padding: 1rem 1.25rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
    background: var(--global-card-bg-color);
    overflow-wrap: anywhere;
  }

  .software-repository {
    display: grid;
    grid-template-columns: 1.25rem minmax(0, 1fr);
    gap: 0.75rem;
  }

  .software-repository-content {
    display: flex;
    flex-direction: column;
  }

  .software-github-mark {
    width: 1.25rem;
    height: 1.25rem;
  }

  html[data-theme="dark"] .software-github-mark {
    filter: invert(1);
  }

  .software-card h3 {
    font-size: 1.05rem;
    margin: 0 0 0.5rem;
  }

  .software-card a {
    color: var(--global-text-color);
    text-decoration: underline;
    text-underline-offset: 0.15em;
  }

  .software-card dl {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1.25rem;
    margin: auto 0 0;
    font-size: 0.9rem;
  }

  .software-card dt,
  .software-card dd {
    display: inline;
    margin: 0;
  }
---

I develop open source software for data visualization and the analysis of [omics](https://en.wikipedia.org/wiki/Omics) data.
Below you can find a selection of these tools.
More software can be found on [my GitHub page](https://github.com/LKremer).

## Selected GitHub repositories

<div class="software-grid">
  {% for repository in site.data.repositories.repositories %}
    <article class="software-card software-repository">
      <img class="software-github-mark" src="{{ '/assets/img/software/github.svg' | relative_url }}" alt="" width="20" height="20">
      <div class="software-repository-content">
        <h3><a href="https://github.com/{{ repository.name | escape }}">{{ repository.name | escape }}</a></h3>
        <p>{{ repository.description | escape }}</p>
        <dl>
          <div><dt>Language</dt> <dd>{{ repository.language | escape }}</dd></div>
          <div><dt>Stars</dt> <dd>{{ repository.stars }}</dd></div>
          <div><dt>Forks</dt> <dd>{{ repository.forks }}</dd></div>
        </dl>
      </div>
    </article>
  {% endfor %}
</div>

## GitHub user stats

{% assign profile = site.data.repositories.profile %}
<div class="software-card">
  <h3><a href="https://github.com/{{ profile.username | escape }}">@{{ profile.username | escape }}</a></h3>
  <dl>
    <div><dt>Public repositories</dt> <dd>{{ profile.public_repos }}</dd></div>
    <div><dt>Total stars</dt> <dd>{{ profile.total_stars }}</dd></div>
    <div><dt>Followers</dt> <dd>{{ profile.followers }}</dd></div>
    <div><dt>Following</dt> <dd>{{ profile.following }}</dd></div>
  </dl>
</div>

GitHub counts as of {{ site.data.repositories.updated | date: "%B %-d, %Y" }}.
