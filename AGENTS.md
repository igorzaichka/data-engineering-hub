# Repository Guidelines

## Project Structure

This repository is a Markdown knowledge base for data engineering practices, tools, and known issues. Start with [README.md](README.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

- `data-integration/`: integration concepts and source systems such as Salesforce and SAP.
- `data-processing/processing-tools/`: Spark, Azure Data Factory, Databricks, Snowflake, and Informatica articles.
- `data-processing/orchestration-tools/`: Airflow and Stonebranch articles.
- `DEEP.md`: data engineering principles.
- `resources-to-follow.md`: references for further learning.

Place contributions beside related articles. Update the relevant directory's `README.md` table of contents when adding or moving pages. Store illustrations in an `images/` directory beside the articles that use them, following the Spark section's example.

## Build and Review Commands

No application build, dependency manifest, automated test suite, or CI workflow is checked in. Review changes from the repository root:

```sh
git diff --check
git diff --stat
git diff
```

These commands check whitespace and show the scope and content of tracked changes. For a new file, inspect it directly until it is staged. If the Markdownlint CLI is installed, lint each changed article:

```sh
markdownlint path/to/changed-article.md
```

## Writing Style and Naming

Follow the Markdownlint guidance in `CONTRIBUTING.md`. Use one descriptive H1, logically ordered headings, blank lines around lists and code blocks, and fenced examples with a language identifier. Keep explanations concise and cite sources for technical claims. Keep each prose paragraph and list item on one source line; do not wrap text at a fixed width. Preserve code blocks and nested list structure.

Use lowercase, hyphen-separated filenames. Follow existing patterns such as `<tool>.md`, `<tool>-best-practices.md`, `<tool>-known-issues-and-behaviors.md`, and `<tool>-naming-conventions.md`. Use relative links for repository pages and images.

## Validation Before Submission

Preview changed Markdown and check headings, tables, code blocks, and images. Verify that every added or changed relative link resolves, including table of contents entries. Check technical claims against authoritative documentation; note relevant product versions and validate runnable examples in the applicable environment. Report any validation you could not perform.

## Commits and Issues

Use short, descriptive commit subjects; existing history includes `Added orchestration and sap`. Keep each commit focused on a related topic and include references supporting factual corrections. Pull requests are disabled; outside reports arrive as issues, as described in `CONTRIBUTING.md`. When a commit resolves an issue, reference it in the commit message. Commit with the GitHub noreply address, not a personal email.
