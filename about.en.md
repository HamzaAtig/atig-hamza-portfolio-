---
layout: default
title: "About: Hamza Atig, Security & IAM architect"
permalink: /en/about
lang: en
description: "Hamza Atig, Security and IAM architect, 15 years in banking, asset management and insurance. Identity for humans, machines and AI agents: IAM, PAM, PKI, Zero Trust, agent governance. Creator of Aegis Defend and AgentForge."
keywords: "Hamza Atig, security architect, IAM architect, Keycloak, PAM, PKI, Zero Trust, AI agent governance, 15 years, banking, insurance, Paris, Aegis Defend, AgentForge"
alternate: /about
hero_title: "Security & IAM architect"
hero_subtitle: "<span class=\"exp-years\" data-exp-start-year=\"2011\" data-exp-start-month=\"7\">15</span> years in banking, asset management and insurance: security and IAM"
---

<div style="display: flex; align-items: center; gap: 2rem; margin-top: 2rem;">
  <img src="{{ site.author.photo | relative_url }}" alt="{{ site.author.name }}" width="140" height="140" loading="lazy" decoding="async" style="width: 140px; height: 140px; border-radius: 50%; box-shadow: 0 4px 10px rgba(0,0,0,0.1);" />

  <div>
    <h2>About me</h2>
    <p>Security & IAM Architect, <span class="exp-years" data-exp-start-year="{{ site.author.experience_start_year }}" data-exp-start-month="{{ site.author.experience_start_month }}">15</span> years in banking, asset management and insurance. I design identity for humans, machines and AI agents where an error becomes an incident: federation, PAM, PKI, Zero Trust, and agent governance in production.</p>
    <p>My role: stabilize operations, secure data flows, and design realistic modernization paths without service disruption.</p>
    <p>With two agentic AI products designed end to end (Aegis Defend, AgentForge), I also bring an architecture-first view of LLM systems: orchestration, human control, observability, security.</p>
  </div>
</div>

---

## What I deliver

- **Pragmatic modernization**: legacy to cloud-ready architectures, decoupling, industrialization.
- **IAM and federation**: Keycloak at scale, OAuth 2.0, OpenID Connect, SAML 2.0, LDAP/Active Directory identity brokering, MFA and WebAuthn, migration of more than twenty applications. PAM and secrets: least privilege, Just-in-Time, Zero Standing Privileges, break-glass, vaults and rotation. End-to-end PKI and mTLS, Zero Trust API architecture.
- **Integration & interoperability**: API design, event-driven, B2B mediation.
- **Observability & reliability**: metrics, logs, alerting, SLOs, stabilization plans.
- **AI agent governance**: agent registry and named owners, dedicated identity per agent, intersected permissions, policy gates before tool execution, Human-in-the-Loop graduated by criticality and reversibility, mutation- and metric-based evaluation, observability and cost per run. Two platforms built outside client engagements are the proof: AgentForge and Aegis Defend.

---

## Agentic AI & quality

I designed and built two agentic AI products (Aegis Defend, AgentForge) with an architecture-first approach: LangGraph, pgvector RAG, HITL, guardrails. This expertise transfers to your own use cases: SOC assistant, dev copilot, domain RAG.

Day to day, I also use AI to accelerate analysis, improve diagnostic reliability, and enhance delivery quality. AI is an accelerator, not a substitute: every recommendation is technically validated.

[See the AI expertise and solutions]({{ "/en/ai-architecture" | relative_url }})

---

## My approach

- Rapid, fact-based diagnosis, no tunneling
- Architecture blueprint and quick-win prioritization
- Architecture-first on AI topics: orchestration, HITL, guardrails, observability, no prompt magic
- Phased delivery with operational handover
- Impact measurement: SLOs, remediation metrics, audit trail

---

## Sectors served

Finance & asset management · Insurance · Online banking · B2B SaaS · SMB cybersecurity

Recent background: transversal IT architect in investment banking since May 2026, trade finance, real-time payments, AI governance; three years at Amundi, 2023-2026, Keycloak IAM, mTLS, PKI; Crédit Agricole Assurances, Orange Bank, Allianz Trade, INNSO.

---

## Additional info

- **Location**: {{ site.author.location }}
- **Status**: {{ site.author.status }}
- **Formats**: architecture engagements, fixed-price diagnostics and framings, supervised pilots, delivery through MSSP/ESN partners
- **Languages**: French / English

---

## Education

{% for edu in site.education %}
- **{{ edu.year }}** : {{ edu.degree_en }}{% if edu.school_en %}, {{ edu.school_en }}{% endif %}
{% endfor %}

---

## Certifications

{% for cert in site.certifications %}
- **{{ cert.name }}** : {{ cert.description_en }}
{% endfor %}

---

## Download my CV or book a slot

<div style="display: flex; gap: 1rem; flex-wrap: wrap; margin-top: 1rem;">
  <a href="{{ '/assets/cv/cv-hamza-atig-en.pdf' | relative_url }}" target="_blank" style="display: inline-block; padding: 0.6rem 1.2rem; background: #2c3e50; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 500;">CV English (PDF)</a>
  <a href="{{ '/assets/cv/cv-hamza-atig-fr.pdf' | relative_url }}" target="_blank" style="display: inline-block; padding: 0.6rem 1.2rem; background: #2c3e50; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 500;">CV Francais (PDF)</a>
  {% if site.social.calendly %}<a href="{{ site.social.calendly }}" target="_blank" rel="noopener" style="display: inline-block; padding: 0.6rem 1.2rem; background: #3498db; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 600;">📅 Book a slot (Calendly)</a>{% endif %}
</div>

---

Thanks for visiting my portfolio. Feel free to reach out to discuss your technical challenges.
