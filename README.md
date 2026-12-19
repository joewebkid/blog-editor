**English** | [Русский](README.ru.md)

# Blog Editor

Choose what to write next and which existing pages to update. Blog Editor compares topic ideas with your Markdown archive, checks the evidence behind each idea and explains its ranking. You can also use it to brief a writer, draft an article or audit a single post.

## Shared installer

[Choose one installation method](https://github.com/joewebkid/codex-skills). Git, Codex CLI, Node.js 22.16+.

```sh
npx github:joewebkid/codex-skills install blog-editor --en
```

Start with a local draft. Connect your own CMS only when needed. [Project profile](references/profile.md)

## Installation

With Git and Node.js installed, choose one scope. Run this from the project root for a project-only installation.

```sh
npx skills add joewebkid/blog-editor -a codex
```

To use the skill across projects under your account, run this instead.

```sh
npx skills add joewebkid/blog-editor -a codex -g
```

Start a new Codex session and invoke `$blog-editor`. If you installed it manually before, check for duplicates first.

## Try it on your blog

> `$blog-editor` Compare the posts in `posts/` with my search export. Recommend three topics. For each, explain whether to update an existing URL or create a new page. Return the ranking in chat without changing files.

Supply the article directory and the target audience. If available, include a local export with page URLs, dates, impressions and clicks. Include queries, visits and conversions when relevant. Keep raw exports private. Without analytics, the skill labels ideas as hypotheses and explains what data would help verify them.

## Choose a mode

| Mode | Example request | Default output |
| --- | --- | --- |
| `research` | Rank topics for next month | `content-ops/inbox/YYYY-MM-DD.md` |
| `brief` | Outline the selected topic and list claims to verify | `content-ops/briefs/<slug>.md` |
| `draft` | Turn an approved brief into a Markdown draft | `posts/<slug>.md` |
| `refresh` | Update a guide while preserving its URL and publication date | Existing article |
| `audit` | Check facts, metadata and broken links, leaving the article intact | `content-ops/reports/<slug>-YYYY-MM-DD.md` |

These paths are relative to your blog project. Tell Codex if your site uses a different layout. Ask for a chat-only result to avoid file writes. Drafting does not publish the article.

## How a topic earns its score

Suppose a CMS release changes image settings. Your blog already has a popular image optimization guide. A reader now wants to know how to migrate existing settings. Here is an illustrative assessment.

| Factor | Points | Evidence in this example |
| --- | ---: | --- |
| Existing topic coverage | 18/25 | A related guide already attracts readers |
| Timeliness | 15/20 | The official release appeared this week |
| Demand | 15/20 | The parent topic has impressions, with a distinct migration question |
| Business relevance | 10/15 | The team works on CMS migrations |
| Practical value | 10/10 | A reproducible migration test is available |
| Source quality | 10/10 | Official release notes document the change |

**78/100 before penalties.** Check the existing guide before preparing a brief. If it already answers the same migration question, the 30-point overlap penalty brings the new topic to 48. Skip the duplicate and check whether the guide needs an update.

The score prioritizes editorial work. It does not predict traffic. Missing primary evidence can block a news draft at any score.

## Project setup

The [skill instructions](SKILL.md) are in English. The bundled reference materials use Russian examples. Adapt the [article template](references/ARTICLE_TEMPLATE.md) and [style guide](references/STYLE_GUIDE.md) to your site. Verify the author profile, category list and URL structure before drafting.

See the [scoring rubric](references/TOPIC_SCORING.md), [analytics baseline](references/PERFORMANCE_BASELINE.md) and [source checks](references/RESEARCH_RULES.md) for the full criteria.
