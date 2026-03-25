# Demo Prompt: FlexiCapture Export to Paperless-ngx

> **Usage:** Copy everything below the line into a new AI conversation (Claude Code, ChatGPT, etc.). Attach FC Banking project field tree screenshots when prompted during the conversation.

---

## The Prompt

I need your help building an integration between **ABBYY FlexiCapture** and **Paperless-ngx**. The goal is to create an FC Export Profile script (C#) that takes documents captured in FlexiCapture and sends them — with their metadata — into Paperless-ngx via its REST API.

I'm experienced with FlexiCapture but **new to Paperless-ngx**, so I'll need you to guide me through configuring that system to receive documents properly.

We'll be using the **Banking sample project** that comes with FlexiCapture as our document source. I'll provide screenshots of its field tree as we work.

### How I'd Like to Work Together

1. **Ask me questions first.** Before writing any code or making configuration changes, ask clarifying questions about anything that's ambiguous or where you see multiple valid approaches. Don't assume — ask.

2. **Guide me through Paperless-ngx setup.** I need you to explain what document types, correspondents, tags, custom fields, and any other organizational structures are in Paperless-ngx. Then recommend how to configure them specifically for the Banking project documents we'll be exporting. Walk me through this step by step.

3. **Interpret my screenshots.** When I provide screenshots of the FC Banking project field tree, parse the field hierarchy and confirm your interpretation with me before generating any code. Show me the field paths you've identified (e.g., `Document.Field("Section\\FieldName")`) and let me correct any misreads.

4. **Explain your reasoning.** This is a learning exercise. When you make design decisions, tell me why — especially around the Paperless-ngx configuration and the field mapping strategy.

5. **Create a task list file.** At the very start of our work, create a file called `tasks.md` in the project root that breaks this entire project into discrete, ordered steps. Each task should be small enough to complete and validate in a single work session. Use this format:

```markdown
# Tasks: FC Export to Paperless-ngx Integration

## Task 1: [Task title]
**Status:** TODO | IN-PROGRESS | DONE
**Description:** [What this task accomplishes]
**Validation:** [How to verify this task is complete]
**Notes:** [Any observations, decisions, or issues encountered]

---
```

Update the task list file after completing each step. If we need to pause and resume later (even in a new conversation), we pick up from wherever the task list left off. The task list is our single source of truth for progress.

Here's a rough outline of the tasks I expect (but refine this based on your analysis):
- Configure Paperless-ngx to receive Banking project documents (document types, tags, correspondents, custom fields, etc.)
- Generate an API token and verify API connectivity
- Capture and interpret the FC Banking project field tree from screenshots
- Design the field mapping between FC fields and Paperless-ngx metadata
- Write the export script — document PDF generation
- Write the export script — API call with metadata
- Write the export script — error handling, logging, and configuration
- End-to-end test with a sample document

### Documentation References

Use these to look up current API details, configuration options, and scripting patterns:

**ABBYY FlexiCapture 12:**
- Main documentation: https://help.abbyy.com/en-us/flexicapture/12/
- Export scripting reference: https://help.abbyy.com/en-us/flexicapture/12/developer/script_export/
- Export script examples: https://help.abbyy.com/en-us/flexicapture/12/developer/scripting_export_ex/
- IDocument / object model: https://help.abbyy.com/en-us/flexicapture/12/developer/document/

**Paperless-ngx:**
- Main documentation: https://docs.paperless-ngx.com/
- REST API reference: https://docs.paperless-ngx.com/api/
- Configuration options: https://docs.paperless-ngx.com/configuration/
- Usage guide: https://docs.paperless-ngx.com/usage/

### FlexiCapture Export Script Constraints

The export script runs inside FlexiCapture's Script Editor — it is **not** a standalone .NET project. These constraints are non-negotiable:

- **Runtime:** .NET Framework 4.8.1 — no .NET Core/5+/6+, no C# 8+ features (no nullable reference types, no switch expressions, no range operators)
- **Threading:** No `async`/`await`. FC scripts are single-threaded. For any async APIs, use `.GetAwaiter().GetResult()` or `.Result`
- **HTTP:** `System.Net.Http.HttpClient` is available (on-premises FlexiCapture only — not FC Cloud)
- **Timeout:** Export scripts have a default 30-second timeout. All HTTP calls must complete well within this window.
- **COM interop:** FC objects (`Document`, `Processing`, fields) are COM wrappers. Never cache them in static fields. Access them fresh each execution.
- **Script context parameters:**
  - `Document` (IDocument) — the document being exported, with full access to fields, pages, and metadata
  - `Processing` (IProcessingCallback) — logging via `ReportMessage()`, `ReportWarning()`, `ReportError()`
- **Field access:** Paths use **backslash** separators: `Document.Field("Section\\FieldName")`
- **Field existence check:** Use `Document.HasField("path")` before accessing optional fields
- **PDF export:** Use `Document.SaveAsStream(options)` to get a `byte[]` — do NOT save to a temp file
- **Configuration:** Store settings in FC Environment Variables, accessed via `FCTools.ScriptContext.Project.EnvironmentVariables.Get("VarName")`
- **Required FC Environment Variables:**
  - `PaperlessUrl` — base URL of Paperless-ngx instance (e.g., `http://localhost:8000`)
  - `PaperlessToken` — API authentication token

### Paperless-ngx Environment

Paperless-ngx is already running locally via Docker Compose:

- **URL:** http://localhost:8000
- **Login credentials:** admin / admin
- **API authentication:** Token-based — use `Authorization: Token <token>` header
- **Document upload endpoint:** `POST /api/documents/post_document/` (multipart/form-data)
  - `document` (file, required) — the PDF file
  - `title` (string) — document title
  - `created` (string) — date in `YYYY-MM-DD` format
  - `correspondent` (int) — correspondent ID
  - `document_type` (int) — document type ID
  - `tags` (int, repeatable) — tag IDs
- **Task status:** Upload returns a task UUID. Check status via `GET /api/tasks/?task_id=<uuid>`

### Code Quality & Documentation Guidelines

When writing the export script, treat it as production-grade code that other developers will need to understand and maintain:

**Code structure:**
- **Gather all field data first** into local variables before making any HTTP calls (avoid interleaving COM object access with network I/O)
- **Use `Processing.ReportMessage()`** to log progress at each major step
- **Wrap the entire script in try-catch**, reporting errors via `Processing.ReportError()`

**Header documentation — include a comprehensive header comment block at the top of the script with:**
- Script name, purpose, and version
- Author / generation context (e.g., "Generated with AI assistance for Lunch & Learn demo")
- Date created
- Complete field mapping table (FC field path → Paperless-ngx field) in a readable format
- Prerequisites (FC Environment Variables that must be configured, Paperless-ngx setup requirements)
- Modification history section for tracking future changes

**Inline documentation:**
- Every logical section of the script should have a comment block explaining *what* it does and *why*
- Complex or non-obvious lines should have inline comments (e.g., why `.GetAwaiter().GetResult()` is used instead of `await`, why fields are gathered before HTTP calls)
- Mark any hardcoded values or assumptions with `// NOTE:` comments explaining the choice
- Use `// TODO:` comments for anything the user might want to customize later

**External documentation — create a companion `docs/export-script-guide.md` file that includes:**
- A plain-English overview of what the script does end-to-end
- A flowchart or step-by-step description of the export process
- The complete field mapping table with descriptions of each field's purpose
- Configuration instructions (how to set FC Environment Variables, how to get the Paperless-ngx API token)
- Troubleshooting guide for common issues (timeout errors, authentication failures, field path mismatches)
- How to modify the script for different document definitions (not just the Banking project)

### FC Banking Project Field Tree

I will attach screenshots of the Banking project's field tree from FlexiCapture Studio as we work together. When you receive them:

1. List every field you can identify, with its full backslash-delimited path
2. Note which fields appear to be tables (repeating groups) vs. simple fields
3. Flag any fields you're uncertain about
4. Wait for my confirmation before using the paths in code
