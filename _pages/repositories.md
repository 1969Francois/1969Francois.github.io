---
layout: archive
title: "Repositories GitHub"
permalink: /repositories/
author_profile: true
---

Retrouvez ci-dessous mes dépôts publics de code, scripts d'analyse et ressources partagées sur GitHub :

<div id="github-repos">Chargement des dépôts...</div>

<script>
  fetch('https://github.com')
    .then(res => res.json())
    .then(repos => {
      const container = document.getElementById('github-repos');
      const filtered = repos.filter(r => !r.fork && r.name !== '1969Francois.github.io');
      if (filtered.length === 0) {
        container.innerHTML = '<p>Aucun autre dépôt public disponible pour le moment.</p>';
        return;
      }
      container.innerHTML = filtered.map(r => `
        <div style="border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; margin-bottom: 16px;">
          <h3 style="margin-top: 0;"><a href="${r.html_url}" target="_blank">${r.name}</a></h3>
          <p>${r.description || 'Aucune description fournie.'}</p>
          <small><strong>Langage :</strong> ${r.language || 'Non spécifié'} • ⭐ ${r.stargazers_count}</small>
        </div>
      `).join('');
    });
</script>

