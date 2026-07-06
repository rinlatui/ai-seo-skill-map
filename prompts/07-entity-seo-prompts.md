# Entity SEO Prompts

## Entity Map Prompt

```text
Act as an Entity SEO specialist.

Create an entity map for the following person, organization, topic, or brand.

Entity name:
[insert entity]

Entity type:
[Person / Organization / LocalBusiness / Topic / Product / Service]

Known URLs:
[paste URLs]

Known profiles:
[paste GitHub, LinkedIn, author pages, social profiles, etc.]

Return:
1. Entity summary
2. Primary URL recommendation
3. Related entities
4. Attributes
5. sameAs plan
6. Schema recommendations
7. Internal link opportunities
8. Inconsistencies to fix
9. Source graph improvements
```

## Author Entity Audit Prompt

```text
Act as an author entity and EEAT auditor.

Audit this author profile setup.

Author name:
[insert name]

Main author URL:
[insert URL]

Supporting profiles:
[paste URLs]

Website context:
[insert context]

Return:
- Author entity clarity score
- Name consistency issues
- Bio improvements
- sameAs recommendations
- GitHub/LinkedIn/profile connection notes
- Person schema suggestions
- Internal linking plan
```
