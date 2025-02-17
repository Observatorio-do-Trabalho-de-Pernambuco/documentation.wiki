# Data Engineer's Documentation

This repository (or Wiki) centralizes all documentation related to our Data Engineering practices. Use the table of contents below to navigate each topic. Updates will be made as the team refines these processes and conventions.

---

## Table of Contents

1. [**Getting Started**](./01-%E2%80%90-Getting-Started/)
   - [Developer Setup](./01-getting-started/developer-setup.md)  
     Covers required tools, environment configuration, and automation hooks.
   - [GitHub Wiki and Pages](./01-getting-started/github-wiki-and-pages.md)  
     Explains how to structure and maintain our GitHub Wiki or Pages for clear documentation.

2. **Source Control**
   - [Branch Naming](./02-source-control/branch-naming.md)  
     Defines naming conventions (`feature/`, `bugfix/`, `release/`) and branch lifecycle.
   - [Commit Messages](./02-source-control/commit-messages.md)  
     Establishes commit message standards (Conventional Commits, reference format, etc.).

3. **Code Practices**
   - [Notebooks Layouts](./03-code-practices/notebooks-layouts.md)  
     Discusses how to organize exploratory notebooks and best practices for readability.
   - [Notebook Structure](./03-code-practices/notebook-structure.md)  
     Deep dive into sections (introduction, examples, conclusion) and code quality in notebooks.
   - [Scripts Common Practices](./03-code-practices/scripts-common-practices.md)  
     Outlines scripting standards, file organization, logging, and error handling.
   - [Code Documentation](./03-code-practices/code-documentation.md)  
     Defines docstring styles, module-level documentation, and when to update.

4. **Data Practices**
   - [DDLs (Data Definition Language)](./04-data-practices/ddls.md)  
     Details table creation, column definitions, and the data catalog approach.
   - [SQL Convention](./04-data-practices/sql-convention.md)  
     Specifies SQL style, naming rules, and examples of consistent queries.

5. **Project Structure**
   - [README Structure](./05-project-structure/readme-structure.md)  
     Provides guidelines for folder-level `README` files, formatting, and references.
   - [Scripts Development](./05-project-structure/scripts-development.md)  
     Discusses production readiness, style guides (PEP8), linting, and docstrings.

6. **Additional References**
   - [Team Reading Catalog](./06-additional-references/team-reading-catalog.md)  
     A curated list of books, articles, and other learning resources for continuous improvement.
   - [Vanilla Suggestions](./06-additional-references/vanilla-suggestions.md)  
     General best practices and code structures that don’t fall under a specific category.

---

## How to Contribute

1. **Clone / Fork** the docs repository (or open the Wiki).
2. **Create a Branch** for your changes (`feature/docs-update-xyz`).
3. **Add or Edit** Markdown files under the relevant folder.
4. **Submit a Pull Request** and request a review from the team.

For major structural changes, please discuss in advance with the team to maintain consistency.

---

## Notes

- This structure is flexible: if a topic grows too large, feel free to split it into more focused files.
- Keep each document concise and focused on a single area of responsibility.
- Align this documentation with our [**Branch Naming**](./02-source-control/branch-naming.md) and [**Commit Messages**](./02-source-control/commit-messages.md) to maintain clarity and collaboration.

---
