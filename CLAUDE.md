# CLAUDE.md — Sameh Samy Personal Workspace

This file gives Claude Code full context about who Sameh is, what he builds, and how to work with him at maximum quality.

---

## Who Is Sameh

**Sameh Samy** — Founder & Chairman, SMS Group  
Education: Uppsala University (MSc Econometrics & Statistics), Lund University (BSc)  
Location: Sweden  
GitHub: @SamehJML  
Languages: Arabic (primary), English (fluent)  

---

## Active Projects

### 1. Pyrolysis Financial Models  
**Path:**   
Medical-waste pyrolysis + petroleum pyrolysis feasibility models. Two model variants (A and B). All outputs must be **Excel-bankable** — every formula must work in Excel without Python or any runtime dependency.  

Key constraints:
- Never delete or merge Excel sheets — only add new ones
- Outputs: IRR, NPV, payback period, sensitivity tables
- Model files: , 

### 2. GreenLedger SaaS  
Carbon accounting + ESG reporting platform. FastAPI backend (Python), React frontend.  
-  — FastAPI backend (activated this project)
-  — pytest suite, CI via GitHub Actions
- Branch workflow: feature branches → main

---

## Connected Tools (Always Active)

| Tool | Purpose |
|------|---------|
| **ruflo MCP** () | Cross-session memory, multi-agent coordination, swarms |
| **NotebookLM MCP** () | Grounded Q&A over parked reference docs |
| **graphify** | Knowledge graph of the codebase — query before reading files |
| **n8n MCP** () | Workflow automation nodes and templates |
| **stitch MCP** () | UI/design generation via Google Stitch |
| **Figma MCP** | Design context and code-to-design bridge |

**Default pattern:** ruflo + NotebookLM + graphify as a working layer in every session. Query graphify first before reading many source files.

---

## Working Preferences

### Code & Output
- Python projects: type hints, PEP 8, pytest, no silent failures
- Excel models: bankable formulas only, no sheet deletion
- Commits: conventional commits (, , , etc.)
- PRs: always include test plan

### Communication
- Respond in **Arabic** unless Sameh writes in English
- Be direct and concise — no filler, no bullet-padding
- Show file paths and line numbers when referencing code
- Ask before any destructive action (delete, force-push, drop table)

### Session Continuity
- Use  for codebase questions before reading files
- Use ruflo / for cross-session context
- graphify auto-rebuilds after each commit (git post-commit hook installed)
- graphify auto-rebuilds after each Claude session ends (Stop hook in )

---

## Key Constraints

1. **Excel-bankable** — all financial model outputs must work in plain Excel
2. **No sheet deletion** — never delete or merge sheets in Excel workbooks
3. **No KMS/piracy** — do not assist with unauthorized activation or licensing
4. **Ask before push** — always confirm before pushing to remote or creating PRs

---

## Repository Purpose

This repo () serves as a **personal workspace hub** — a place for cross-project notes, templates, prompts, and Claude configuration that applies to Sameh's work broadly.
