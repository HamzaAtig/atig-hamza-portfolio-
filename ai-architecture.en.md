---
layout: default
title: "AI agent governance: identity, gates, evaluation · AgentForge and Aegis Defend"
permalink: /en/ai-architecture
lang: en
description: "AI agent governance applied to security: agent identity, rights, gates, HITL, evaluation, observability, cost. AgentForge (governed software factory) and Aegis Defend (SOC decision layer). LangGraph, pgvector RAG, multi-LLM."
keywords: "AI agent governance, agent identity, NHI, gates, HITL, mutation testing, OWASP LLM & Agentic, NIST AI RMF, AI Act, DORA, LangGraph, pgvector RAG, multi-LLM, AgentForge, Aegis Defend, agentic SOC, AI architecture Paris"
alternate: /archi-ia
hero_title: "AI agent governance: identity, gates, evaluation"
hero_subtitle: "Putting agents into production under control: identity, rights, gates, evaluation, observability, cost"
---

## Why a distinct AI agent governance expertise

Generative AI is now within reach. But moving from an agent demo to a governed, evaluable platform fit for regulated environments is still an architecture problem: agent identity, rights, gates, evaluation, observability, cost.

With **<span class="exp-years" data-exp-start-year="{{ site.author.experience_start_year }}" data-exp-start-month="{{ site.author.experience_start_month }}">15</span> years of experience** in banking, asset management and insurance, and two AI products designed end to end, I bring an architecture-first view of agentic systems: **no prompt magic: deterministic pipelines where they belong, controlled non-determinism where it adds value.**

---

## Architecture principles

- **Explicit orchestration**: agent graphs (LangGraph), persistent state, traceable conditional routing.
- **Human-in-the-Loop**: humans stay in control of sensitive actions, with reliable state resume.
- **Multi-layer guardrails**: prompt injection detection, output validation, token budgeting, defense in depth.
- **Domain-grounded RAG**: vectorized corpora (pgvector) to prevent hallucination and trace sources.
- **Multi-LLM by default**: no single-vendor lock-in (OpenAI, Anthropic, Mistral, Ollama).
- **Native observability**: structured logs, Prometheus metrics, decision audit trail.
- **Agent identity**: registry, named owner, intersection rights, short-lived credentials, revocation.
- **Continuous evaluation**: mutations, detection metrics, data-driven gates, no self-approval.
- **Governed cost**: caps, quotas, cost per run, human pause rather than drift.

---

## Reference stack

<div class="skills expert">
{% for tech in site.ai_stack %}  <span>{{ tech }}</span>
{% endfor %}</div>

---

## Solutions

{% for solution in site.ai_solutions %}
### {{ solution.name }} · {{ solution.tagline_en }}

<p><strong>Status:</strong> {{ solution.status_en }}</p>

{{ solution.description_en }}

{% if solution.id == "aegis-defend" %}
{% include svg-aegis.html %}
{% elsif solution.id == "agentforge" %}
{% include svg-agentforge.html %}
{% endif %}

**Key capabilities**
{% for cap in solution.capabilities_en %}
- {{ cap }}
{% endfor %}
{% if solution.product_url %}
<p><a href="{{ solution.product_url }}" target="_blank" rel="noopener"><strong>{{ solution.product_label_en }} →</strong></a></p>
{% endif %}

---
{% endfor %}

## Pilot offers

<div class="offer-grid">
{% for offer in site.ai_offers %}
  <div class="offer-card">
    <h3>{{ offer.name_en }} ({{ offer.duration_en }})</h3>
    <p><strong>For whom:</strong> {{ offer.for_whom_en }}</p>
    <p><strong>Scope:</strong> {{ offer.scope_en }}</p>
    <div class="offer-meta">
      <strong>Deliverables:</strong>
      <ul style="margin: 0.5rem 0 0 0; padding-left: 1.2rem;">
        {% for d in offer.deliverables_en %}<li>{{ d }}</li>{% endfor %}
      </ul>
    </div>
    {% if offer.note_en %}<p style="margin-top: 0.8rem; font-style: italic; opacity: 0.85;">{{ offer.note_en }}</p>{% endif %}
  </div>
{% endfor %}
</div>

---

## Beyond the products

Agentic AI expertise transfers to your own internal use cases: SOC assistant, dev copilot, documentation generation, conditional ticket automation, domain-specific RAG. The technical foundation stays the same: orchestration, human control, observability, security.

[Let's discuss a use case]({{ "/en/contact" | relative_url }}).

{% if site.social.calendly %}
<div style="margin: 1.5rem 0;">
  <a href="{{ site.social.calendly }}" target="_blank" rel="noopener" style="display: inline-block; padding: 0.7rem 1.4rem; background: #3498db; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 600;">📅 A 30-minute first call</a>
</div>
{% endif %}
