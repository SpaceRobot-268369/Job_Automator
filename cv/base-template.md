# {{ user.name }}

{{ user.location }} • {{ user.email }} • {{ user.phone }}
{{ user.linkedin_url }} • {{ user.github_url }} • {{ user.portfolio_url }}

## Summary

{{ tailored_summary }}

## Skills

{{ tailored_skills }}

## Experience

{{#each experience}}
### {{ role }} — {{ company }}
*{{ start_date }} – {{ end_date }} • {{ location }}*

{{#each tailored_bullets}}
- {{ this }}
{{/each}}

{{/each}}

## Education

{{#each education}}
**{{ degree }}, {{ field }}** — {{ institution }} ({{ start_date }} – {{ end_date }})
{{/each}}

## Projects

{{#each projects}}
**{{ name }}** — {{ description }}
*Tech:* {{ technologies }}
{{/each}}

{{#if certifications}}
## Certifications

{{#each certifications}}
- {{ name }} ({{ issuer }}, {{ date }})
{{/each}}
{{/if}}
