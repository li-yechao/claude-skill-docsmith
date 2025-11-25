---
name: doc-smith
description: Comprehensive repository documentation generator that creates README, API documentation, architecture guides, and user guides for any type of repository. Use when users request documentation generation, ask about missing documentation, or when you detect a repository lacks proper documentation. Supports code repositories, documentation-only repositories (markdown/wiki), data repositories, configuration repositories, and mixed-content repositories. Automatically analyzes repository content and generates appropriate, well-structured documentation.
---

# Doc Smith

A comprehensive documentation generator that analyzes any type of repository and creates high-quality documentation including README files, API documentation, architecture guides, and user guides. Supports code repositories, documentation-only repositories, data repositories, and more.

## Overview

Doc-smith systematically explores a repository, understands its structure and purpose, generates detailed outlines for all necessary documentation, and then creates each document following best practices and professional standards.

**Key principle**: Focus on the PRIMARY content and purpose of the repository. Distinguish between main content (documentation, code, data, configurations) and auxiliary tooling (build scripts, deployment tools, CI/CD). Documentation should describe the primary content, not the supporting infrastructure.

## Workflow

Follow this three-phase workflow to generate complete repository documentation:

### Phase 1: Repository Exploration

Thoroughly explore the repository to understand what needs to be documented:

1. **Analyze repository structure**
   - Explore directory layout using Glob and file listings
   - Identify main directories: source code, documentation, data, configuration, tests, etc.
   - Understand the organization and purpose of different directories
   - Note any special files or naming conventions

2. **Identify repository type and content**

   **IMPORTANT**: Determine the PRIMARY purpose of the repository by analyzing the ratio and prominence of different content types. Ignore auxiliary files like build scripts, deployment tools, or CI/CD configurations when determining repository type.

   **Decision criteria (in priority order)**:

   a. **Is this primarily a documentation repository?**
      - Look for: Large amount of markdown/text content in main directories
      - Typical structure: `docs/`, `guides/`, `tutorials/`, `content/`, `articles/`, etc.
      - Common indicators: MkDocs, Docusaurus, VuePress, Hugo, Jekyll, Sphinx configs
      - **Ignore**: Build scripts (package.json, Gemfile, requirements.txt for static site generators), deployment scripts, theme files
      - **Key test**: If removing all code files still leaves substantial content (markdown, images, etc.), it's a documentation repository

   b. **Is this primarily a data repository?**
      - Look for: Large datasets, data files in main directories
      - Typical structure: `data/`, `datasets/`, `examples/`, `samples/`
      - Common formats: CSV, JSON, Parquet, HDF5, database dumps
      - **Ignore**: Processing scripts used to generate or validate data
      - **Key test**: The data files are the primary value, not the scripts

   c. **Is this primarily a configuration repository?**
      - Look for: Config templates, infrastructure definitions
      - Typical structure: `configs/`, `templates/`, `playbooks/`, `terraform/`
      - Common indicators: Ansible, Terraform, Kubernetes manifests, dotfiles
      - **Key test**: The configurations are meant to be used elsewhere

   d. **Is this a code repository?**
      - Look for: Source code in main directories (src/, lib/, app/)
      - Typical structure: Substantial application/library code with tests
      - Entry points: main.py, index.js, main.go, etc.
      - **Only classify as code repository if code is the PRIMARY content**

   e. **Mixed repositories**
      - Only classify as mixed if multiple content types have equal prominence
      - Example: A data repository with substantial analysis code

   **Common pitfalls to avoid**:
   - Don't classify docs repos as code just because they have package.json or Gemfile (likely for static site generators)
   - Don't treat build/deployment scripts as documentation source material
   - Focus on what's in the main content directories, not auxiliary tooling

   **Example**: A repository with structure like:
   ```
   docs/
     guides/
       getting-started.md
       advanced-usage.md
     api/
       reference.md
   package.json (for MkDocs or Docusaurus)
   deploy.sh
   .github/workflows/
   ```
   This is a **documentation repository**, NOT a code repository. The package.json and deploy.sh are auxiliary tooling. Document the content in `docs/`, not the build/deployment scripts.

3. **Assess existing documentation**
   - Check for existing README, docs directory, or wiki
   - Identify what documentation exists and what's missing
   - Note any outdated or incomplete documentation
   - Understand the current documentation structure and style

4. **Determine project type and scope**
   - Classify repository type based on step 2: code project (library, application, API, CLI), documentation site, dataset collection, configuration management, etc.
   - Identify target audience: developers, end users, data scientists, system administrators, or general public
   - Understand core purpose, functionality, and key features or content
   - **For documentation repositories**: Identify the actual documentation content (markdown files, images, examples) and distinguish from build/deployment infrastructure
   - Note which files/directories should be documented vs. which are auxiliary tooling

### Phase 2: Outline Generation

Based on the repository exploration, create detailed outlines for each documentation type:

1. **Determine which documents are needed based on repository type**
   - README (always needed)
   - **For code repositories**: API documentation, architecture documentation, user guide
   - **For documentation repositories**: Content index, navigation guide, contribution guidelines
   - **For data repositories**: Data dictionary, schema documentation, usage examples
   - **For configuration repositories**: Setup guide, configuration reference, best practices
   - **For mixed repositories**: Combination of relevant documentation types

2. **Create README outline (adapt based on repository type)**
   - Project/repository name and description
   - Purpose and key features/content to highlight
   - Requirements (if applicable: installation, dependencies, prerequisites)
   - Quick start or getting started section
   - Usage examples or how to navigate/use the content
   - Links to additional documentation
   - Contribution info (if applicable)

3. **Create API documentation outline** (if applicable)
   - Authentication mechanism
   - Base URL and versioning
   - Endpoint groups or module organization
   - Key endpoints/functions per group
   - Request/response formats
   - Error handling patterns

4. **Create architecture documentation outline** (if applicable)
   - System context and purpose
   - Major components
   - Component interactions and data flow
   - Key design decisions
   - Scalability and security considerations
   - Deployment architecture

5. **Create user guide outline** (if applicable)
   - Getting started section
   - Core features to cover
   - Common user tasks
   - Advanced features
   - Troubleshooting topics

6. **Present outlines to user**
   - Show all generated outlines
   - Explain the documentation plan
   - Get user approval or feedback before proceeding

### Phase 3: Document Generation

Generate each document following the outlines and templates:

1. **Load documentation standards**
   - Read [documentation-guides.md](references/documentation-guides.md) for templates and best practices
   - Apply appropriate template for each document type

2. **Generate documents in order**
   - Start with README (most important)
   - Then API documentation (if applicable)
   - Then architecture documentation (if applicable)
   - Finally user guide (if applicable)

3. **For each document:**
   - Follow the template structure from documentation-guides.md
   - Customize with repository-specific information
   - Include concrete examples from the actual repository content (PRIMARY content, not auxiliary tooling)
   - Use real file paths, resource names, and relevant snippets from the main content
   - **For documentation repositories**: Reference the actual documentation files (markdown, images, etc.), NOT build scripts or deployment tools
   - **For data repositories**: Reference the actual data files and schemas, NOT processing scripts
   - Verify accuracy of technical details and references
   - Ensure examples are valid and representative of the repository's PRIMARY purpose

4. **Write documents to appropriate locations**
   - README.md in repository root
   - Additional documentation in `docs/` directory
   - Follow project's existing documentation structure if present

5. **Cross-reference documents**
   - Link between documents where relevant
   - Ensure consistent terminology across all docs
   - Create a documentation index if multiple docs exist

### Phase 4: Review and Finalization

1. **Quality check**
   - Verify all examples and references are accurate
   - Check that file paths and links are correct
   - Ensure links between documents function properly
   - Confirm no placeholder text remains

2. **Consistency check**
   - Terminology is consistent across documents
   - Formatting follows consistent patterns
   - Style matches repository conventions

3. **Completeness check**
   - All outlined sections are complete
   - Key features or content are documented
   - Common use cases are covered
   - Getting started steps are clear and accurate

## Best Practices

- **Be specific, not generic** - Use actual repository names, real examples, concrete features or content
- **Show, don't tell** - Include relevant examples throughout (code, data samples, config snippets, etc.)
- **Target the audience** - Adjust technical depth based on intended readers
- **Keep it current** - Documentation should match the current state of the repository
- **Test examples** - Verify all examples, snippets, and commands actually work
- **Structure for scanning** - Use headers, lists, and formatting to enable quick scanning
- **Link liberally** - Cross-reference related sections and external resources

## When to Use This Skill

Use doc-smith when:
- User explicitly requests documentation generation for any type of repository
- User asks "how should I document this?" or similar questions
- You detect a repository lacks README or basic documentation
- User mentions their documentation is outdated or incomplete
- User needs help structuring or organizing documentation
- Repository would benefit from comprehensive documentation (code projects, documentation sites, datasets, configurations, etc.)

## Resources

### references/documentation-guides.md

Comprehensive guide containing:
- Templates for README, API docs, architecture docs, and user guides
- Best practices for each documentation type
- Writing standards and style guidelines
- Quality checklist for documentation review

Load this file during Phase 3 (Document Generation) to access templates and ensure documentation quality.
