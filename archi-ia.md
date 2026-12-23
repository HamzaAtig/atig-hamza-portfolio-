---
layout: default
title: "Gouvernance des agents IA : identité, gates, évaluation · AgentForge et Aegis Defend"
permalink: /archi-ia
lang: fr
description: "Gouvernance des agents IA appliquée à la sécurité : identité des agents, droits, gates, HITL, évaluation, observabilité, coûts. AgentForge (usine logicielle gouvernée) et Aegis Defend (couche de décision SOC). LangGraph, RAG pgvector, multi-LLM."
keywords: "gouvernance des agents IA, identité des agents, NHI, gates, HITL, évaluation par mutations, OWASP LLM & Agentic, NIST AI RMF, AI Act, DORA, LangGraph, RAG pgvector, multi-LLM, AgentForge, Aegis Defend, SOC agentique, architecture IA Paris"
alternate: /en/ai-architecture
hero_title: "Gouvernance des agents IA : identité, gates, évaluation"
hero_subtitle: "Mettre des agents en production sous contrôle : identité, droits, gates, évaluation, observabilité, coûts"
---

## Pourquoi une expertise gouvernance des agents distincte

L'IA générative est devenue accessible. Mais passer d'une démonstration d'agents à une plateforme gouvernée, évaluable et exploitable en environnement régulé reste un sujet d'architecture : identité des agents, droits, gates, évaluation, observabilité, coûts.

Avec **<span class="exp-years" data-exp-start-year="{{ site.author.experience_start_year }}" data-exp-start-month="{{ site.author.experience_start_month }}">15</span> ans d'expérience** en banque, gestion d'actifs et assurance, et deux produits IA conçus de bout en bout, j'apporte une lecture archi-first des systèmes agentiques : **pas de prompt magic, des pipelines déterministes là où il faut, du non-déterministe encadré là où il apporte de la valeur.**

---

## Principes d'architecture

- **Orchestration explicite** : graphes d'agents (LangGraph), états persistants, routes conditionnelles traçables.
- **Human-in-the-Loop** : l'humain reste décisionnaire sur les actions sensibles, avec reprise d'état fiable.
- **Guardrails multi-couches** : détection d'injection prompt, validation de sortie, budget de tokens, défense en profondeur.
- **RAG ancré dans le métier** : corpus vectorisés (pgvector) pour éviter l'hallucination et tracer les sources.
- **Multi-LLM par défaut** : pas de dépendance à un seul fournisseur (OpenAI, Anthropic, Mistral, Ollama).
- **Observabilité native** : logs structurés, métriques Prometheus, audit trail des décisions.
- **Identité des agents** : registre, responsable nommé, droits en intersection, credentials courts, révocation.
- **Évaluation continue** : mutations, métriques de détection, gates sur données, pas d'auto-validation.
- **Coûts gouvernés** : plafonds, quotas, coût par run, pause humaine plutôt que dérive.

---

## Stack de référence

<div class="skills expert">
{% for tech in site.ai_stack %}  <span>{{ tech }}</span>
{% endfor %}</div>

---

## Solutions

{% for solution in site.ai_solutions %}
### {{ solution.name }} · {{ solution.tagline }}

<p><strong>Statut :</strong> {{ solution.status }}</p>

{{ solution.description }}

{% if solution.id == "aegis-defend" %}
{% include svg-aegis.html %}
{% elsif solution.id == "agentforge" %}
{% include svg-agentforge.html %}
{% endif %}

**Capacités clés**
{% for cap in solution.capabilities %}
- {{ cap }}
{% endfor %}
{% if solution.product_url %}
<p><a href="{{ solution.product_url }}" target="_blank" rel="noopener"><strong>{{ solution.product_label }} →</strong></a></p>
{% endif %}

---
{% endfor %}

## Offres pilotes

<div class="offer-grid">
{% for offer in site.ai_offers %}
  <div class="offer-card">
    <h3>{{ offer.name }} ({{ offer.duration }})</h3>
    <p><strong>Pour qui :</strong> {{ offer.for_whom }}</p>
    <p><strong>Périmètre :</strong> {{ offer.scope }}</p>
    <div class="offer-meta">
      <strong>Livrables :</strong>
      <ul style="margin: 0.5rem 0 0 0; padding-left: 1.2rem;">
        {% for d in offer.deliverables %}<li>{{ d }}</li>{% endfor %}
      </ul>
    </div>
    {% if offer.note %}<p style="margin-top: 0.8rem; font-style: italic; opacity: 0.85;">{{ offer.note }}</p>{% endif %}
  </div>
{% endfor %}
</div>

---

## Et au-delà des produits

L'expertise IA agentique se transpose sur vos propres cas d'usage internes : assistant SOC, copilote dev, génération de documentation, automatisation conditionnelle de tickets, RAG métier. Le socle technique reste le même : orchestration, contrôle humain, observabilité, sécurité.

[Discutons d'un cas d'usage]({{ "/contact" | relative_url }}).

{% if site.social.calendly %}
<div style="margin: 1.5rem 0;">
  <a href="{{ site.social.calendly }}" target="_blank" rel="noopener" style="display: inline-block; padding: 0.7rem 1.4rem; background: #3498db; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 600;">📅 Premier échange de 30 minutes</a>
</div>
{% endif %}
