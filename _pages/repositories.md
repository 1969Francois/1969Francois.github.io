---
layout: archive
title: "Repositories GitHub"
permalink: /repositories/
author_profile: true
---

Retrouvez ci-dessous mes dépôts publics de code, scripts d'analyse et ressources partagées sur GitHub :

<div id="mes-depots-auto">
  <p><em>Chargement automatique des dépôts publics...</em></p>
</div>

<p style="margin-top: 20px;"><a href="https://github.com" target="_blank" class="btn btn--primary">Voir tous mes dépôts sur GitHub &rarr;</a></p>

<script>
fetch('https://github.com')
  .then(r => r.json())
  .then(data => {
    const box = document.getElementById('mes-depots-auto');
    const repos = data.filter(repo => repo.name !== '1969Francois.github.io');
    if (repos.length === 0) {
      box.innerHTML = '<p>Aucun autre dépôt public n\'est encore partagé.</p>';
      return;
    }
    box.innerHTML = repos.map(repo => `
      <div style="border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; margin-bottom: 16px;">
        <h3 style="margin-top: 0;"><a href="${repo.html_url}" target="_blank">${repo.name}</a></h3>
        <p>${repo.description || 'Aucune description fournie.'}</p>
        <small><strong>Langage :</strong> ${repo.language || 'Non spécifié'} &bull; &#11088; ${repo.stargazers_count}</small>
      </div>
    `).join('');
  })
  .catch(() => {
    document.getElementById('mes-depots-auto').innerHTML = '<p>Cliquez sur le bouton ci-dessous pour consulter mes dépôts directement sur GitHub.</p>';
  });
</script>
