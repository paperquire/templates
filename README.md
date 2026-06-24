# PaperQuire Community Templates

A collection of document templates for [PaperQuire](https://paperquire.com) — the Markdown-to-PDF desktop app.

Browse, download, and share templates. Submit your own via pull request.

## Built-in Templates

These ship with PaperQuire out of the box:

| Template | ID | Best For |
|---|---|---|
| **Executive Report** | `executive-report` | Board decks, executive summaries, quarterly reports |
| **Corporate Branded** | `corporate-branded` | Customer-facing deliverables, branded proposals |
| **Business Requirements** | `brd` | Requirements docs, functional specs, scope documents |
| **Architecture Document** | `architecture` | System design, architecture docs, diagram-heavy specs |
| **Project Plan** | `project-plan` | Roadmaps, status reports, project plans |
| **Functional Spec** | `functional-spec` | Integration specs, technical design docs, SOWs |
| **Technical Design Document** | `technical-design` | Technical design docs, RFCs, API specs |
| **Minimal Clean** | `minimal-clean` | Memos, one-pagers, notes — no cover, no TOC |

## Community Templates

Community-contributed templates live in the [`templates/`](templates/) directory. To install one:

```bash
# Download and import a .pqt file
paperquire templates import path/to/template.pqt
```

Or manually copy the template folder to your PaperQuire templates directory:
- **macOS:** `~/Library/Application Support/PaperQuire/templates/`
- **Windows:** `%APPDATA%/PaperQuire/templates/`
- **Linux:** `~/.config/PaperQuire/templates/`

## Submit a Template

We welcome contributions! To submit your own template:

1. **Fork** this repo
2. Create a folder under `templates/` with your template ID (e.g. `templates/my-template/`)
3. Include:
   - `template.json` — Manifest with metadata, colors, fonts, and layout options
   - `theme.css` — Template-specific styles
   - `preview.png` — A screenshot of the template output (recommended)
   - `README.md` — Brief description and use cases
4. Open a **pull request** with a description of your template

### Template Structure

```
templates/my-template/
  template.json      # Manifest: name, description, design tokens, layout options
  theme.css          # Structural CSS for the template
  preview.png        # Screenshot of rendered output
  README.md          # Description and use cases
```

### template.json Example

```json
{
  "id": "my-template",
  "name": "My Template",
  "description": "A brief description of what this template is best for.",
  "author": "Your Name",
  "version": "1.0.0",
  "design": {
    "colors": {
      "primary": "#2563eb",
      "accent": "#1e3a8a"
    },
    "fonts": {
      "heading": "Georgia, serif",
      "body": "Arial, Helvetica, sans-serif"
    }
  },
  "options": {
    "pageSize": "letter",
    "margins": [1, 1, 1, 1],
    "cover": true,
    "toc": true,
    "h1PageBreak": true
  }
}
```

### Guidelines

- Templates must render correctly with PaperQuire's PDF engine
- Include a preview image so users can see what the template looks like
- Use descriptive names and clear descriptions
- Keep CSS scoped to avoid conflicts with other templates
- Test with a variety of Markdown content (headings, tables, code blocks, images)

## Creating Templates from the CLI

You can scaffold a new template with:

```bash
paperquire templates init my-template
```

This creates a starter template with a manifest, CSS file, and sample layout. Edit the files, test with `paperquire render`, then submit here.

## Links

- [PaperQuire Website](https://paperquire.com)
- [CLI Reference](https://paperquire.com/docs/cli.html)
- [Templates Documentation](https://paperquire.com/docs/templates.html)
- [Download PaperQuire](https://paperquire.com/downloads.html)
