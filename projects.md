---
layout: default
title: "Projets et parcours : IAM, banque, assurance, plateformes agentiques"
permalink: /projects
description: "Projets récents et missions par client, orientés modernisation, sécurité et intégration."
alternate: /en/projects
hero_title: "Projets de modernisation et sécurité cloud"
hero_subtitle: "Finance, assurance, SaaS et plateformes B2B"
---

## Dernières expériences (extraits)

{% for exp in site.experiences %}
### {% if exp.logo %}<img src="{{ exp.logo | relative_url }}" alt="{{ exp.company }}" width="28" height="28" style="vertical-align: middle; margin-right: 0.4rem; border-radius: 4px;"/>{% endif %}{{ exp.company }} · {{ exp.role }}{% if exp.period != blank %} ({{ exp.period }}){% endif %}
- {{ exp.description }}
{% for h in exp.highlights %}- {{ h }}
{% endfor %}
{% endfor %}

---

## Clients & missions

| Client | Secteur | Type de mission |
|---|---|---|
{% for project in site.projects %}| {{ project.client }} | {{ project.sector }} | {{ project.mission }} |
{% endfor %}

---

## Produits en propre

Plateformes personnelles construites hors missions, démarrées pendant la période Amundi et développées sur plusieurs années.

{% for solution in site.ai_solutions %}{% if solution.product_url %}
### {{ solution.name }}
- {{ solution.tagline }}
- [{{ solution.product_label }}]({{ solution.product_url }})
{% endif %}{% endfor %}

---

## Exemples de travaux

Une étude de benchmark (Java, Go, Rust et Spring Boot, mesures et graphiques) et d'autres cas concrets sont détaillés dans les [cas d'usage]({{ "/cas-usage#benchmark" | relative_url }}).
