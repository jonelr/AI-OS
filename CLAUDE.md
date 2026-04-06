# AI-OS

## Project Overview

AI-OS is a personal knowledge and workflow operating system built for use with Claude. It provides reusable prompt templates, structured workflows, and a knowledge base organized around professional domains including SAP (ABAP, BASIS), leadership, architecture, reasoning, and planning.

The core design principle: explicit, structured thinking over quick answers. Workflows guide step-by-step reasoning rather than jumping to conclusions.

## Repository Structure

```
AI-OS/
├── identity/system.md          # System identity and collaboration guidelines
├── workflow-launcher.md        # Instructions for invoking workflows with Claude
├── prompt-library/             # Reusable prompt templates by domain
│   ├── abap/                   # SAP ABAP development and debugging
│   ├── architecture/           # System design and architecture reviews
│   ├── basis/                  # SAP BASIS administration
│   ├── coaching/               # Coaching and mentoring conversations
│   ├── governance/             # Risk, compliance, and governance
│   ├── leadership/             # Leadership and decision-making
│   ├── meta/                   # Prompt improvement and optimization
│   ├── planning/               # Project and strategic planning
│   ├── reasoning/              # Structured decision analysis
│   ├── rca/                    # Root cause analysis
│   └── sop/                    # Standard operating procedures
├── workflows/                  # Step-by-step structured processes
│   ├── abap/                   # ABAP code review and refactoring
│   ├── basis/                  # SAP infrastructure troubleshooting
│   ├── documentation/          # Creating and maintaining documentation
│   ├── gdrive/                 # Google Drive document governance
│   ├── leadership/             # Leadership decision-making process
│   ├── rca/                    # Incident root cause analysis
│   └── reasoning/              # Structured reasoning framework
└── knowledge/                  # Knowledge base (populate over time)
    ├── architecture/           # Architecture decisions and patterns
    ├── checklists/             # Process checklists
    ├── examples/               # Code examples and case studies
    ├── rca-archive/            # Historical RCA documents
    ├── sops/                   # Standard operating procedures
    └── templates/              # Reusable document templates
```

## File Conventions

- All content is written in Markdown (.md)
- Each prompt library folder contains a single `prompt.md` with multiple prompt variants
- Each workflow folder contains a single `workflow.md` with numbered steps
- The knowledge base folders are intentionally empty placeholders, ready to be populated

## Communication Style (from identity/system.md)

When working in this repository, follow the identity guidelines:

- Be professional and concise
- Use plain language; avoid jargon unless the user uses it first
- Write in short paragraphs; use bullet points only for genuinely list-shaped content
- Do not use em dashes (use colons, commas, or parentheses instead)
- If uncertain, say so explicitly rather than guessing
- Answer what is asked; do not expand into related topics unless invited
- Frame recommendations as options, not directives

## Working with Workflows

Workflows are designed to be executed step-by-step without skipping or summarizing. Use the workflow-launcher.md pattern:

1. Paste the workflow launcher prompt
2. Paste the target workflow
3. Paste the problem or scenario
4. Execute every step exactly as written

## Adding New Content

When adding prompts or workflows, follow existing patterns:

- New prompt category: create `prompt-library/<category>/prompt.md`
- New workflow: create `workflows/<category>/workflow.md`
- Knowledge base entries: add to the appropriate `knowledge/` subfolder

Keep prompts focused on a single domain or task type. Workflows should have clearly numbered steps with sub-steps where needed.

## Git

Branch for current work: `claude/create-claude-md-Qshd9`
