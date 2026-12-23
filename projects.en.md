---
layout: default
title: "Projects and track record: IAM, banking, insurance, agentic platforms"
permalink: /en/projects
lang: en
description: "Recent projects and client missions focused on modernization, security and integration."
alternate: /projects
hero_title: "Cloud modernization and security projects"
hero_subtitle: "Finance, insurance, SaaS and B2B platforms"
---

## Latest experience (excerpts)

{% for exp in site.experiences %}
### {% if exp.logo %}<img src="{{ exp.logo | relative_url }}" alt="{{ exp.company }}" width="28" height="28" style="vertical-align: middle; margin-right: 0.4rem; border-radius: 4px;"/>{% endif %}{{ exp.company_en | default: exp.company }} · {{ exp.role_en }}{% if exp.period_en != blank %} ({{ exp.period_en }}){% endif %}
- {{ exp.description_en }}
{% for h in exp.highlights_en %}- {{ h }}
{% endfor %}
{% endfor %}

---

## Clients & missions

| Client | Sector | Mission type |
|---|---|---|
{% for project in site.projects %}| {{ project.client_en | default: project.client }} | {{ project.sector_en }} | {{ project.mission_en }} |
{% endfor %}

---

## Own products

Personal platforms built outside client engagements, started during the Amundi period and developed over several years.

{% for solution in site.ai_solutions %}{% if solution.product_url %}
### {{ solution.name }}
- {{ solution.tagline_en }}
- [{{ solution.product_label_en }}]({{ solution.product_url }})
{% endif %}{% endfor %}

---

## Work samples

A benchmark study (Java, Go, Rust and Spring Boot, measurements and charts) and other concrete cases are detailed in the [use cases]({{ "/en/use-cases#benchmark" | relative_url }}).
