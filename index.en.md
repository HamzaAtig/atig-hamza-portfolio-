---
layout: default
title: "Security & IAM architect, freelance in Paris"
permalink: /en/
lang: en
description: "Security and IAM architect, 15 years in banking, asset management and insurance. Identity for humans, machines and AI agents: Keycloak, PAM, PKI, Zero Trust, agent governance. Products: Aegis Defend and AgentForge."
keywords: "security architect, IAM architect, Keycloak, OAuth 2.0, OIDC, SAML, PAM, PKI, Zero Trust, AI agent governance, agentic SOC, DevSecOps, NIS2, DORA, freelance Paris, Aegis Defend, AgentForge"
alternate: /
hero_title: "Security & IAM architect, freelance in Paris"
hero_subtitle: "Identity and governance, where humans, machines and AI agents act."
---

<div id="about-pitch" style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 2rem; margin-top: 2rem;">
  <img src="{{ site.author.photo | relative_url }}" alt="{{ site.author.name }}" width="140" height="140" loading="lazy" decoding="async" style="width: 140px; height: 140px; border-radius: 50%; box-shadow: 0 4px 10px rgba(0,0,0,0.1);" />

  <div>
    <h2>{{ site.author.name }}</h2>
    <p><strong>{{ site.author.title_en }} · <span class="exp-years" data-exp-start-year="{{ site.author.experience_start_year }}" data-exp-start-month="{{ site.author.experience_start_month }}">15</span> years in banking, asset management and insurance.</strong></p>
    <p>Builder of two production-grade governed agentic platforms, developed outside client engagements: <a href="https://agentforge.hamza-atig.workers.dev/en/" target="_blank" rel="noopener"><strong>AgentForge</strong></a> (a multi-agent software factory with contracts, gates and mutation-based evaluation) and <a href="https://aegis-defend.hamza-atig.workers.dev/en/" target="_blank" rel="noopener"><strong>Aegis Defend</strong></a> (a SOC decision layer with explained verdicts and graduated autonomy).</p>
    <p>What I deliver: identity and governance where agents act. Federation, PAM, PKI and Zero Trust for humans and machines; agent registry, intersected permissions, gates, Human-in-the-Loop and traceability for AI agents. No prompt magic: deterministic pipelines where they belong, bounded non-determinism where it adds value.</p>
  </div>
</div>

<div class="trusted-by">
  <p class="trusted-by-label">Trusted by</p>
  <p class="trusted-by-list">Investment banking and real-time payments&nbsp;·&nbsp;Amundi&nbsp;·&nbsp;Crédit Agricole Assurances&nbsp;·&nbsp;Allianz Trade&nbsp;·&nbsp;Orange Bank&nbsp;·&nbsp;INNSO (Foundever)</p>
</div>

{% include svg-pillars.html %}

---

## Positioning

- Transversal Security & IAM Architect for regulated organizations and their partners: banking, asset management, insurance, and MSSPs/ESNs serving SMEs and mid-caps.
- Specialist in legacy migrations, resilience, and DevSecOps industrialization.
- **Agentic AI** expertise applied to security and productivity, two products designed end to end: [see the AI architecture]({{ "/en/ai-architecture" | relative_url }}).

---

## Offers

<div class="offer-grid">
{% for offer in site.offers %}
  <div class="offer-card">
    <h3>{{ offer.name_en }} ({{ offer.duration_en }})</h3>
    <p>{{ offer.description_en }}</p>
    <div class="offer-meta">Deliverables: {{ offer.deliverables_en }}</div>
  </div>
{% endfor %}
</div>

More details: [see the strategy]({{ "/en/strategy" | relative_url }}).

---

## Today

{% for exp in site.experiences limit:3 %}
### {% if exp.logo %}<img src="{{ exp.logo | relative_url }}" alt="{{ exp.company }}" width="28" height="28" style="vertical-align: middle; margin-right: 0.4rem; border-radius: 4px;"/>{% else %}<i class="fas fa-{{ exp.icon }}"></i>{% endif %} {{ exp.company_en | default: exp.company }} · {{ exp.role_en }}{% if exp.period_en and exp.period_en != "" %} *({{ exp.period_en }})*{% endif %}
- {{ exp.description_en }}
{% for h in exp.highlights_en %}- {{ h }}
{% endfor %}
{% endfor %}

<p style="margin-top: 1.5rem;"><a href="{{ '/en/projects' | relative_url }}"><strong>See all my experiences and clients →</strong></a></p>

---

## Core expertise

<div class="skills expert">
{% for skill in site.skills.expert_en %}  <span>{{ skill }}</span>
{% endfor %}</div>

---

## Technical skills

<div class="skills standard">
{% for skill in site.skills.standard %}  <span>{{ skill }}</span>
{% endfor %}</div>

---

## Contact

- **Email**: {{ site.author.email }}
{% if site.social.linkedin %}- [LinkedIn]({{ site.social.linkedin }}){% endif %}
