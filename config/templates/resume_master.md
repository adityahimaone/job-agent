{# How to edit: This is the master resume in clean Markdown, used as the PDF / Markdown source. It mirrors Aditya's Google Doc resume — header, summary, Work Experience, Technical Skills, Education & Courses — with two approved changes: Experience in chronological order (Doc lists 80&Company first), and the Campus Connect / KPI bullets leading with their verified "3 months" figure. No Projects section: the Google Doc has none. Everything is grounded in candidate_profile.md. #}
# {{ candidate.name }} — {{ candidate.location }}

FRONTEND ENGINEER / DESIGN ENGINEER

---

{{ candidate.email }} | linkedin/adityahimaone | adityahimaone.space | github/adityahimaone | {{ candidate.phone }}

<!-- Tailored context for {{ job.title }} at {{ job.company }} -->

{{ candidate.summary }}

## Work Experience

{% for role in candidate.roles %}
{{ role.company }} - {{ role.location }}   {{ role.dates }}
{{ role.title }}
{% for b in role.bullets %}
- {{ b }}
{% endfor %}
{% endfor %}
## Technical Skills

{% for cat, items in candidate.skills.items() %}
- **{{ cat }}:** {{ items|join(', ') }}
{% endfor %}
## Education & Courses

{% for e in candidate.education %}
{% if e is mapping %}
{{ e.institution }}   {{ e.dates }}
{% if e.detail %}
{{ e.detail }}
{% endif %}
{% if e.note %}
- {{ e.note }}
{% endif %}
{% else %}
- {{ e }}
{% endif %}
{% endfor %}
