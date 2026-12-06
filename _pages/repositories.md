---
layout: archive
title: "Repositories GitHub"
permalink: /repositories/
author_profile: true
---

Retrouvez ci-dessous mes dépôts publics de code, scripts d'analyse et ressources partagées sur GitHub :

{% assign repos = site.github.public_repositories | sort: "pushed_at" | reverse %}
{% for repo in repos %}
  {% unless repo.fork or repo.name == "1969Francois.github.io" %}
    <div style="border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; margin-bottom: 16px;">
      <h3 style="margin-top: 0;"><a href="{{ repo.html_url }}" target="_blank">{{ repo.name }}</a></h3>
      <p>{{ repo.description | default: "Aucune description fournie." }}</p>
      <small><strong>Langage :</strong> {{ repo.language | default: "Non spécifié" }} &bull; &#11088; {{ repo.stargazers_count }}</small>
    </div>
  {% endunless %}
{% endfor %}

<p><a href="https://github.com" target="_blank">Voir tous mes dépôts directement sur GitHub &rarr;</a></p>

