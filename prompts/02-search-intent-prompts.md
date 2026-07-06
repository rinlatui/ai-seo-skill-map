# Search Intent Prompts

## Search Intent Classifier

```text
Act as a search intent analyst.

Keyword:
[insert keyword]

SERP notes if available:
[paste top ranking page types, titles, or snippets; if not available, write "not provided"]

Business context:
[insert context]

Analyze the keyword and return:
1. Primary intent
2. Secondary intent
3. User awareness stage
4. User problem in plain language
5. Best page type
6. Content angle
7. Required H2 sections
8. FAQ questions
9. Conversion opportunity
10. Risk of wrong intent

Quality gate:
- Does the recommended page type match the user's likely goal?
- Is the intent too broad for one page?
- Should this keyword be part of a hub instead of a standalone page?
```

## Intent Mismatch Diagnosis Prompt

```text
Act as an SEO diagnostician.

I have a page that is not performing well. Check whether the problem may be search intent mismatch.

Target keyword:
[insert keyword]

Current page title/H1:
[paste title and H1]

Current page summary:
[paste summary]

Known performance issue:
[traffic drop / low ranking / no conversions / not indexed / other]

Return:
- Likely search intent
- Current page intent
- Mismatch analysis
- Missing sections
- Rewrite direction
- Whether to merge, split, or retarget the page
```
