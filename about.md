---
layout: default
title: "À propos : Hamza Atig, architecte Sécurité & IAM"
permalink: /about
description: "Hamza Atig, architecte Sécurité et IAM, 15 ans en banque, gestion d'actifs et assurance. Identité des humains, des machines et des agents IA : IAM, PAM, PKI, Zero Trust, gouvernance des agents. Concepteur d'Aegis Defend et AgentForge."
keywords: "Hamza Atig, architecte sécurité, architecte IAM, Keycloak, PAM, PKI, Zero Trust, gouvernance des agents IA, 15 ans, banque, assurance, Paris, Aegis Defend, AgentForge"
alternate: /en/about
hero_title: "Architecte Sécurité et IAM"
hero_subtitle: "<span class=\"exp-years\" data-exp-start-year=\"2011\" data-exp-start-month=\"7\">15</span> ans en banque, gestion d'actifs et assurance : sécurité et IAM"
---

<div style="display: flex; align-items: center; gap: 2rem; margin-top: 2rem;">
  <img src="{{ site.author.photo | relative_url }}" alt="{{ site.author.name }}" width="140" height="140" loading="lazy" decoding="async" style="width: 140px; height: 140px; border-radius: 50%; box-shadow: 0 4px 10px rgba(0,0,0,0.1);" />

  <div>
    <h2>À propos de moi</h2>
    <p>Architecte Sécurité & IAM, <span class="exp-years" data-exp-start-year="{{ site.author.experience_start_year }}" data-exp-start-month="{{ site.author.experience_start_month }}">15</span> ans en banque, gestion d'actifs et assurance. Je conçois l'identité des humains, des machines et des agents IA là où l'erreur devient incident : fédération, PAM, PKI, Zero Trust, et gouvernance des agents en production.</p>
    <p>Mon rôle : stabiliser le run, sécuriser les échanges et construire des trajectoires de modernisation réalistes, sans rupture de service.</p>
    <p>Avec deux produits IA agentique conçus de bout en bout (Aegis Defend, AgentForge), j'apporte aussi une lecture archi-first des systèmes LLM : orchestration, contrôle humain, observabilité, sécurité.</p>
  </div>
</div>

---

## Ce que j'apporte

- **Modernisation pragmatique** : passage legacy vers architectures cloud-ready, découplage, industrialisation.
- **IAM et fédération** : Keycloak à grande échelle, OAuth 2.0, OpenID Connect, SAML 2.0, identity brokering LDAP/Active Directory, MFA et WebAuthn, migration de plus de vingt applications. PAM et secrets : moindre privilège, Just-in-Time, Zero Standing Privileges, break-glass, vaults et rotation. PKI et mTLS de bout en bout, architecture Zero Trust des API.
- **Intégration & interopérabilité** : API design, event-driven, médiation et échanges B2B.
- **Observabilité & fiabilité** : métriques, logs, alerting, SLO et plans de stabilisation.
- **Gouvernance des agents IA** : registre d'agents et responsables nommés, identité propre à chaque agent, droits en intersection, policy gates avant exécution d'outil, Human-in-the-Loop gradué selon criticité et réversibilité, évaluation par mutations et métriques, observabilité et coût par run. Deux plateformes construites hors missions en sont la preuve : AgentForge et Aegis Defend.

---

## IA agentique & qualité

J'ai conçu et développé deux produits IA agentiques (Aegis Defend, AgentForge) avec une approche archi-first : LangGraph, RAG pgvector, HITL, guardrails. Cette expertise transfère sur vos propres cas d'usage : assistant SOC, copilote dev, RAG métier.

Au quotidien, j'utilise aussi l'IA pour accélérer l'analyse, fiabiliser les diagnostics et améliorer la qualité des livrables. L'IA est un accélérateur, pas un substitut : chaque recommandation est validée techniquement.

[Voir l'expertise et les solutions IA]({{ "/archi-ia" | relative_url }})

---

## Mon approche

- Diagnostic rapide et factuel, pas de tunnel
- Blueprint d'architecture et priorisation des quick wins
- Archi-first sur les sujets IA : orchestration, HITL, guardrails, observabilité, pas de prompt magic
- Livraison par paliers, avec transfert d'exploitation
- Mesure d'impact : SLO, métriques de remédiation, audit trail

---

## Secteurs servis

Finance & asset management · Assurance · Banque en ligne · SaaS B2B · Cybersécurité PME

Parcours récent : architecte SI transverse en banque d'investissement depuis mai 2026, trade finance, paiements temps réel, gouvernance IA ; trois ans à Amundi, 2023-2026, IAM Keycloak, mTLS, PKI ; Crédit Agricole Assurances, Orange Bank, Allianz Trade, INNSO.

---

## Infos complémentaires

- **Localisation** : {{ site.author.location }}
- **Statut** : {{ site.author.status }}
- **Formats** : missions d'architecture, diagnostics et cadrages forfaitaires, pilotes encadrés, interventions via partenaires MSSP/ESN
- **Langues** : Français / Anglais

---

## Formation

{% for edu in site.education %}
- **{{ edu.year }}** : {{ edu.degree }}{% if edu.school %}, {{ edu.school }}{% endif %}
{% endfor %}

---

## Certifications

{% for cert in site.certifications %}
- **{{ cert.name }}** : {{ cert.description }}
{% endfor %}

---

## Télécharger mon CV ou réserver un créneau

<div style="display: flex; gap: 1rem; flex-wrap: wrap; margin-top: 1rem;">
  <a href="{{ '/assets/cv/cv-hamza-atig-fr.pdf' | relative_url }}" target="_blank" style="display: inline-block; padding: 0.6rem 1.2rem; background: #2c3e50; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 500;">CV Français (PDF)</a>
  <a href="{{ '/assets/cv/cv-hamza-atig-en.pdf' | relative_url }}" target="_blank" style="display: inline-block; padding: 0.6rem 1.2rem; background: #2c3e50; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 500;">CV English (PDF)</a>
  {% if site.social.calendly %}<a href="{{ site.social.calendly }}" target="_blank" rel="noopener" style="display: inline-block; padding: 0.6rem 1.2rem; background: #3498db; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 600;">📅 Réserver un créneau (Calendly)</a>{% endif %}
</div>

---

Merci de votre visite sur mon portfolio. N'hésitez pas à me contacter pour échanger sur vos enjeux techniques.
