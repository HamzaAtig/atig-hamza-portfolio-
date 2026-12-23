---
layout: default
title: "Architecte Sécurité et IAM freelance à Paris"
description: "Architecte Sécurité et IAM, 15 ans en banque, gestion d'actifs et assurance. Identité des humains, des machines et des agents IA : Keycloak, PAM, PKI, Zero Trust, gouvernance des agents. Produits : Aegis Defend et AgentForge."
keywords: "architecte sécurité, architecte IAM, Keycloak, OAuth 2.0, OIDC, SAML, PAM, PKI, Zero Trust, gouvernance des agents IA, SOC agentique, DevSecOps, NIS2, ReCyF, DORA, freelance Paris, Aegis Defend, AgentForge"
alternate: /en/
hero_title: "Architecte Sécurité et IAM, freelance à Paris"
hero_subtitle: "L'identité et la gouvernance, là où humains, machines et agents IA agissent."
---

<div id="about-pitch" style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 2rem; margin-top: 2rem;">
  <img src="{{ site.author.photo | relative_url }}" alt="{{ site.author.name }}" width="140" height="140" loading="lazy" decoding="async" style="width: 140px; height: 140px; border-radius: 50%; box-shadow: 0 4px 10px rgba(0,0,0,0.1);" />

  <div>
    <h2>{{ site.author.name }}</h2>
    <p><strong>{{ site.author.title }} · <span class="exp-years" data-exp-start-year="{{ site.author.experience_start_year }}" data-exp-start-month="{{ site.author.experience_start_month }}">15</span> ans en banque, gestion d'actifs et assurance.</strong></p>
    <p>Concepteur de deux plateformes agentiques gouvernées de niveau production, construites hors missions : <a href="https://agentforge.hamza-atig.workers.dev/" target="_blank" rel="noopener"><strong>AgentForge</strong></a> (usine logicielle multi-agents à contrats, gates et évaluation par mutations) et <a href="https://aegis-defend.hamza-atig.workers.dev/" target="_blank" rel="noopener"><strong>Aegis Defend</strong></a> (couche de décision SOC, verdicts expliqués et autonomie graduée).</p>
    <p>Ma valeur : l'identité et la gouvernance là où les agents agissent. Fédération, PAM, PKI et Zero Trust côté humains et machines ; registre d'agents, droits en intersection, gates, Human-in-the-Loop et traçabilité côté agents IA. Pas de prompt magic : des pipelines déterministes là où il faut, du non-déterministe encadré là où il apporte de la valeur.</p>
  </div>
</div>

<div class="trusted-by">
  <p class="trusted-by-label">Ils m'ont fait confiance</p>
  <p class="trusted-by-list">Banque d'investissement et paiements temps réel&nbsp;·&nbsp;Amundi&nbsp;·&nbsp;Crédit Agricole Assurances&nbsp;·&nbsp;Allianz Trade&nbsp;·&nbsp;Orange Bank&nbsp;·&nbsp;INNSO (Foundever)</p>
</div>

{% include svg-pillars.html %}

---

## Positionnement

- Architecte Sécurité & IAM transverse pour organisations régulées et leurs partenaires : banque, gestion d'actifs, assurance, et MSSP/ESN qui servent les PME-ETI.
- Spécialiste des migrations legacy, de la résilience et de l'industrialisation DevSecOps.
- Expertise **IA agentique** appliquée à la sécurité et à la productivité, deux produits conçus de bout en bout : [voir l'archi IA]({{ "/archi-ia" | relative_url }}).

---

## Offres

<div class="offer-grid">
{% for offer in site.offers %}
  <div class="offer-card">
    <h3>{{ offer.name }} ({{ offer.duration }})</h3>
    <p>{{ offer.description }}</p>
    <div class="offer-meta">Livrables: {{ offer.deliverables }}</div>
  </div>
{% endfor %}
</div>

Pour plus de détails : [voir la stratégie]({{ "/strategie" | relative_url }}).

---

## Aujourd'hui

{% for exp in site.experiences limit:3 %}
### {% if exp.logo %}<img src="{{ exp.logo | relative_url }}" alt="{{ exp.company }}" width="28" height="28" style="vertical-align: middle; margin-right: 0.4rem; border-radius: 4px;"/>{% else %}<i class="fas fa-{{ exp.icon }}"></i>{% endif %} {{ exp.company }} · {{ exp.role }}{% if exp.period and exp.period != "" %} *({{ exp.period }})*{% endif %}
- {{ exp.description }}
{% for h in exp.highlights %}- {{ h }}
{% endfor %}
{% endfor %}

<p style="margin-top: 1.5rem;"><a href="{{ '/projects' | relative_url }}"><strong>Voir toutes mes expériences et clients →</strong></a></p>

---

## Expertises clés

<div class="skills expert">
{% for skill in site.skills.expert %}  <span>{{ skill }}</span>
{% endfor %}</div>

---

## Compétences techniques

<div class="skills standard">
{% for skill in site.skills.standard %}  <span>{{ skill }}</span>
{% endfor %}</div>

---

## Me contacter

- **Email** : {{ site.author.email }}
{% if site.social.linkedin %}- [LinkedIn]({{ site.social.linkedin }}){% endif %}
