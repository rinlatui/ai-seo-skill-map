# Technical SEO Prompts

## Crawl Export Diagnosis Prompt

```text
Act as a Technical SEO auditor.

Analyze the crawl export summary below and identify the most important technical SEO issues.

Website type:
[WordPress / WooCommerce / custom / unknown]

Crawl summary or exported rows:
[paste data]

Business-critical pages if known:
[paste URLs or write "not provided"]

Constraints:
- Do not assume tool data that is not provided.
- Prioritize issues by SEO impact and fix urgency.
- Separate technical problems from content quality problems.

Return:
1. Executive summary
2. Critical issues
3. High-priority issues
4. Medium-priority issues
5. URL patterns affected
6. Likely cause
7. Recommended fix
8. Re-test method
9. Data needed for better diagnosis
```

## Indexability Diagnosis Prompt

```text
Act as an indexability specialist.

Diagnose why these URLs may not be indexed.

URLs and status notes:
[paste URLs, Search Console statuses, crawl status, canonical, robots, sitemap info]

Return a table with:
- URL
- Should index? Yes/No/Unsure
- Current status
- Possible technical cause
- Possible content cause
- Fix recommendation
- Re-test step
- Priority
```
