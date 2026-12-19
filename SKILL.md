---
name: blog-editor
description: Plan a company blog, rank topics using search and traffic data, prepare editorial briefs, draft or refresh Markdown articles, and audit content for accuracy and SEO. Use when deciding what to publish next or whether an existing URL should be updated.
user-invocable: true
---

# Blog Editor

Follow the user's requested language and the publication's style. Preserve the source language when editing unless translation is requested. The bundled references use Russian examples. Adapt their wording, language tags, paths and metadata to the actual site.

## Detect the publishing environment

Read a project-local blog-profile.md when available. Otherwise identify the content source from real routes, repo configuration and sample posts. Confirm only ambiguous choices. Use the site's language, taxonomy, owner, dates and output policy. Paths below are fallback examples for Markdown projects. Never create an unrelated directory tree.

- Markdown, MDX or static sites: infer the glob, metadata schema, slug and validation command from existing posts. Preserve custom fields.
- WordPress, Tilda or another CMS: use authorized reads, public pages or supplied exports. Map actual fields and categories. Return a portable draft in chat or an agreed file unless explicitly authorized to write in the CMS.
- No repository: work from the supplied URL or text. Mark unavailable analytics and missing evidence. Without a verified author provide an unsigned draft if requested and block publication only.
- Save a profile only when requested. See [profile fields](references/profile.md). Never persist credentials.

## Choose a mode

- `research` — Find and score topics for a shortlist or content calendar. Do not write an article.
- `brief` — Prepare an editorial brief for a selected topic.
- `draft` — Write a new Markdown draft only on explicit request.
- `refresh` — Update an existing article while preserving its URL and original publication date.
- `audit` — Review content and SEO. Leave the source unchanged unless the user requests fixes.

When intent is ambiguous, choose the mode that changes the least. A request to find timely topics means research. Use the default output paths below relative to the project root unless the project or user specifies others. For read-only requests, return the result in chat without writing files. Never infer permission to publish from a request to draft.

## Read the relevant references

Read the full [style guide](references/STYLE_GUIDE.md) and [article template](references/ARTICLE_TEMPLATE.md) first. For research, briefs or topic selection, also read the [scoring rubric](references/TOPIC_SCORING.md), [performance baseline](references/PERFORMANCE_BASELINE.md) and [research rules](references/RESEARCH_RULES.md). Apply the research rules to drafts, updates and audits involving news, prices, versions, regulations, dates, statistics or other changing facts.

## Inspect the blog

1. Establish today's date and locate the article directory. Inspect `posts/*.md` or the project equivalent for title, date, modification date, category, keywords and primary search intent.
2. Select at least five recent relevant articles by front matter and read them for voice. Read at least three strong articles identified by the baseline to understand what worked. If fewer are available, use what exists and disclose the gap.
3. Prefer current analytics exports to older snapshots. Record the source, period, filters and coverage. Compare equal time windows and consider page age, indexing date, impressions, clicks, position, CTR and business relevance. Lifetime views alone cannot establish performance.
4. Identify relevant services, case studies and existing URLs that answer the same reader question. Distinguish shared keywords from identical intent.

Without local metrics, label recommendations as hypotheses. Use independent evidence where available, reduce confidence and never invent demand, conversion data or traffic. Keep private exports out of public deliverables.

## Research and rank topics

Start with official announcements and changelogs from the last seven days. Extend to 30 days for durable guides that build on a proven topic cluster. Use secondary coverage to discover reader questions and market reactions. Locate the primary source, event date and practical effect. Compare each idea against the archive and available search queries.

Apply all six factors and relevant penalties from the scoring rubric. Show the breakdown, total and confidence separately. A score of 80 or more merits a priority brief. Verify scores of 70–79 before briefing. Monitor scores of 55–69 or consider an update. Drop topics below 55. Reject a new article that lacks primary evidence, distinct intent or business relevance. If a page already answers the question, assess it for a refresh instead.

Save the shortlist in `content-ops/inbox/YYYY-MM-DD.md`. Start with the date, data snapshots and limitations. For each candidate include:

- Working title, main query, reader and search intent.
- Why it matters now, supporting topic cluster and evidence of demand.
- What the company can contribute and which service or case helps the reader.
- Proposed new URL or existing page to update, with supporting sources.
- Score breakdown, penalties, confidence and risks such as overlap, short shelf life, weak demand or legal review.

## Prepare a brief

Create a brief for a topic scoring at least 70 or one explicitly chosen by the user. A user selection can override ranking preferences. Keep unresolved evidence gaps visible. Save to `content-ops/briefs/<slug>.md`.

Include primary and secondary intent, target reader, task and next step. State the thesis in one paragraph. Identify related coverage and the distinct contribution. Outline H2/H3 headings, useful tables, checklists, code and examples. List claims needing proof, primary sources, verified internal links, a relevant service or case and acceptance criteria. Select an appropriate author only from verified project profiles. Flag missing attribution and leave the byline blank for drafts.

## Draft a new article

1. Build a claim table with source, date and verification status. Recheck changing facts immediately before writing.
2. Use the article template and actual project categories. Save to `posts/<ascii-kebab-case-slug>.md`. For a new post, set `date` and `modified` to the actual creation date unless project rules specify otherwise.
3. Answer the main question in the first two to four paragraphs. Include only sections that help the reader act.
4. Add two to five relevant, verified internal links to parent or child articles, services or case studies where available. Never invent routes or company experience to meet a target.
5. Include an FAQ only for real related questions. End with a sources section in the article language.

## Refresh an existing article

Preserve the slug, URL and original `date`. Set `modified` to the actual edit date. If the proposed intent differs, suggest a separate article. Correct outdated claims and disclose significant corrections. Update sources, FAQ, internal links, titles and descriptions only where supported by the new material. Require explicit permission before deleting files or creating redirects.

## Audit and final checks

Run two separate passes. In audit mode, identify each problem, point to the affected passage or file and recommend a specific correction.

**Evidence and editing.** Verify dates, versions, amounts, percentages, rules and quotations. For news, establish what happened, when and who confirmed it. Describe future events as future. Check every attribution. Remove repetitive introductions, self-praise, artificial contrasts and keyword-only sections. Keep useful comparisons and limitations.

**Repository and SEO.** Validate YAML delimiters and syntax. Align the title, SEO fields and H1 intent. Verify categories against the actual category list. Check slug uniqueness, internal routes, intent overlap, source coverage and supported Markdown. Flag checks that could not be completed.

Save the report in `content-ops/reports/<slug>-YYYY-MM-DD.md` when writing is in scope. List questions requiring human confirmation separately.

## When to stop

For news or legal topics, return a research note with gaps and a verification plan instead of drafting if current sources are inaccessible, the primary source fails to support the thesis, the event's status is unknown, the topic duplicates existing coverage, its sole appeal is a famous name or it requires fabricated company data. These conditions override the score.
