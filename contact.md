---
layout: default
title: "Contact : premier échange de 30 minutes, diagnostic ReCyF, gouvernance des agents"
permalink: /contact
description: "Réservez un créneau gratuit (30 min) avec Hamza Atig, architecte Sécurité et IAM freelance à Paris. Calendly, email ou LinkedIn. Réponse 24-48h."
keywords: "contact architecte Sécurité et IAM Paris, réserver diagnostic, Calendly Hamza Atig, mission forfaitaire, IAM, gouvernance des agents IA"
alternate: /en/contact
hero_title: "Contact architecte Sécurité et IAM"
hero_subtitle: "Paris : diagnostic ReCyF, pilote SOC en observation, cadrage gouvernance des agents"
---

## Contactez-moi

Un sujet d'identité et d'accès, des agents IA à gouverner, une préparation NIS2/ReCyF ou DORA, un pilote SOC en mode observation ? Parlons-en, 30 minutes, sans engagement.

### Réserver un créneau

{% if site.social.calendly %}
<div style="margin: 1rem 0 1.5rem 0;">
  <a href="{{ site.social.calendly }}" target="_blank" rel="noopener" style="display: inline-block; padding: 0.7rem 1.4rem; background: #3498db; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 600;">📅 Premier échange de 30 minutes</a>
</div>
{% endif %}

### Prendre contact

- **Email** : [{{ site.author.email }}](mailto:{{ site.author.email }})
{% if site.social.linkedin %}- **LinkedIn** : [Mon profil]({{ site.social.linkedin }}){% endif %}
{% if site.social.github %}- **GitHub** : [{{ site.social.github }}]({{ site.social.github }}){% endif %}

### Disponibilité

Français natif, anglais professionnel. Interventions en direct et via partenaires MSSP/ESN.

---

### Ce que je propose

| Type de mission | Durée indicative |
|-----------------|------------------|
{% for offer in site.offers %}| {{ offer.name }} | {{ offer.duration }} |
{% endfor %}| Accompagnement au sprint | Sur mesure |

---

### Disponibilité

Basé à **{{ site.author.location }}**, j'interviens en présentiel ou en remote selon vos besoins.

Réponse sous **24-48h** pour toute demande de contact.

---

### Télécharger mon CV

<div style="display: flex; gap: 1rem; flex-wrap: wrap; margin-top: 1rem;">
  <a href="{{ '/assets/cv/cv-hamza-atig-fr.pdf' | relative_url }}" target="_blank" style="display: inline-block; padding: 0.6rem 1.2rem; background: #2c3e50; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 500;">CV Français (PDF)</a>
  <a href="{{ '/assets/cv/cv-hamza-atig-en.pdf' | relative_url }}" target="_blank" style="display: inline-block; padding: 0.6rem 1.2rem; background: #2c3e50; color: #fff; text-decoration: none; border-radius: 6px; font-weight: 500;">CV English (PDF)</a>
</div>
