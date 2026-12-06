---
layout: archive
title: "Repositories GitHub"
permalink: /repositories/
author_profile: true
---

Retrouvez ci-dessous mes dépôts publics de code, scripts d'analyse et ressources partagées sur GitHub :

<div id="github-repos">Chargement des dépôts...</div>

<img src="data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7" style="display:none;" onload="
  fetch('https://github.com')
    .then(function(res) { return res.json(); })
    .then(function(repos) {
      var container = document.getElementById('github-repos');
      if (!Array.isArray(repos)) {
        container.innerHTML = '<p>Impossible de joindre GitHub pour le moment. <a href=\'https://github.com\' target=\'_blank\'>Voir mes dépôts directement sur GitHub</a>.</p>';
        return;
      }
      var filtered = repos.filter(function(r) { return r.name !== '1969Francois.github.io'; });
      if (filtered.length === 0) {
        container.innerHTML = '<p>Aucun autre dépôt public disponible pour le moment. <a href=\'https://github.com\' target=\'_blank\'>Voir mon profil GitHub</a>.</p>';
        return;
      }
      container.innerHTML = filtered.map(function(r) {
        return '<div style=\'border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; margin-bottom: 16px;\'>' +
          '<h3 style=\'margin-top: 0;\'><a href=\'' + r.html_url + '\' target=\'_blank\'>' + r.name + '</a></h3>' +
          '<p>' + (r.description || 'Aucune description fournie.') + '</p>' +
          '<small><strong>Langage :</strong> ' + (r.language || 'Non spécifié') + ' • ⭐ ' + r.stargazers_count + '</small>' +
        '</div>';
      }).join('');
    })
    .catch(function() {
      document.getElementById('github-repos').innerHTML = '<p>Erreur de chargement. <a href=\'https://github.com\' target=\'_blank\'>Voir mes dépôts sur GitHub</a>.</p>';
    });
" />
