{# How to edit: Resume bahasa Indonesia. Strukturnya sama dengan resume_master.md dan Google Doc (header, ringkasan, Pengalaman Kerja, Keahlian Teknis, Pendidikan & Kursus), dengan dua perubahan yang sama: Pengalaman Kerja kronologis, dan bullet Campus Connect / KPI yang diawali angka "3 bulan". Semua fakta tetap dari candidate_profile.md. #}
# {{ candidate.name }} — {{ candidate.location }}

FRONTEND ENGINEER / DESIGN ENGINEER

---

{{ candidate.email }} | linkedin/adityahimaone | adityahimaone.space | github/adityahimaone | {{ candidate.phone }}

<!-- Dibuat untuk {{ job.title }} di {{ job.company }} -->

{{ candidate.summary_id }}

## Pengalaman Kerja

{% for role in candidate.roles_id %}
{{ role.company }} - {{ role.location }}   {{ role.dates }}
{{ role.title }}
{% for b in role.bullets %}
- {{ b }}
{% endfor %}
{% endfor %}

## Keahlian Teknis

{% for cat, items in candidate.skills.items() %}
- **{{ cat }}:** {{ items|join(', ') }}
{% endfor %}

## Pendidikan & Kursus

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
