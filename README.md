# Mermaid

Validate and preview Mermaid diagrams directly from Claude Code using the official Mermaid CLI.

## What it does

- **Design guidance** — Built-in design principles, quality checklist, and a decision table for choosing the right diagram type
- **Syntax validation** — Parses and renders Mermaid source files via `@mermaid-js/mermaid-cli`, catching syntax errors before they hit your docs
- **ASCII preview** — Prints a terminal-friendly ASCII rendering of your diagram using `beautiful-mermaid`
- **SVG output** — Optionally renders to a persistent SVG file for embedding or inspection

## Usage

Trigger the skill with prompts like:

```
Create a flowchart showing the CI/CD pipeline
Validate my mermaid diagram in docs/architecture.mmd
Fix the syntax error in this mermaid chart
Add a sequence diagram for the auth flow
```

The skill guides Claude Code to:
1. Draft the diagram in a standalone `.mmd` file
2. Validate it with `./tools/validate.sh`
3. Fix any errors reported by the CLI
4. Copy the validated Mermaid block into your Markdown file

## Prerequisites

- Node.js + npm (for `npx`)
- First run downloads a headless Chromium via Puppeteer. If Chromium is missing, set `PUPPETEER_EXECUTABLE_PATH`

## Installation

### Quick install

```bash
npx skills add https://github.com/alexanderop/mermaid --skill mermaid
```

### Manual install

Copy the `skills/mermaid/` directory into your project's `.claude/skills/` folder:

```
your-project/
  .claude/
    skills/
      mermaid/
        skill.md
        tools/
          validate.sh
```

## Structure

```
skills/mermaid/
  skill.md                      # Main skill definition
  tools/
    validate.sh                 # Mermaid validation + ASCII preview script
```

- **skill.md** — Defines the skill, prerequisites, and workflow for Claude Code
- **validate.sh** — Shell script that runs `mmdc` for validation and `beautiful-mermaid` for ASCII preview
