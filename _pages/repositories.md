---
layout: archive
title: "Repositories GitHub"
permalink: /repositories/
author_profile: true
---

Retrouvez ci-dessous mes dépôts publics de code, scripts d'analyse et ressources partagées sur GitHub :

<div id="github-repos">Chargement des dépôts...</div>

<script>
document.addEventListener("DOMContentLoaded", function() {
  fetch("https://github.com")
    .then(function(response) {
      return response.json();
    })
    .then(function(repos) {
      var container = document.getElementById("github-repos");
      var list = repos.filter(function(r) {
        return r.name !== "1969Francois.github.io";
      });
      if (list.length === 0) {
        container.innerHTML = "<p>Aucun autre dépôt public disponible pour le moment.</p>";
        return;
      }
      var html = "";
      for (var i = 0; i < list.length; i++) {
        var r = list[i];
        var desc = r.description ? r.description : "Aucune description fournie.";
        var lang = r.language ? r.language : "Non spécifié";
        html += "<div style='border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; margin-bottom: 16px;'>";
        html += "<h3 style='margin-top: 0;'><a href='" + r.html_url + "' target='_blank'>" + r.name + "</a></h3>";
        html += "<p>" + desc + "</p>";
        html += "<small><strong>Langage :</strong> " + lang + " &bull; &#11088; " + r.stargazers_count + "</small>";
        html += "</div>";
      }
      container.innerHTML = html;
    });
});
</script>
