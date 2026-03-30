I need your help writing a **FlexiCapture Document Processing Workflow script** (C#) that exports documents from the FC Banking sample project into **Paperless-ngx** via its REST API.

This is a **fire-and-forget** export: upload the PDF with all metadata in a single `POST` call. No polling, no retry logic — just send it.

I'll provide a screenshot of the FC Banking project field tree. Interpret the field hierarchy and generate the script with correct field paths.

### How I'd Like to Work Together

1. **Interpret my screenshot.** When I provide a screenshot of the FC Banking project field tree, parse the field hierarchy and confirm your interpretation with me before generating code. Show me the field paths you've identified (e.g., `Document.Field("Section\\FieldName")`) and let me correct any misreads.

2. **Ask questions** if anything is ambiguous — don't assume.

3. **Explain your reasoning.** This is a learning exercise. When you make design decisions, tell me why.

4. **Create a task list file** (`tasks.md`) to track our progress. Use this format:

```markdown
# Tasks: FC Export to Paperless-ngx Integration

## Task 1: [Task title]
**Status:** TODO | IN-PROGRESS | DONE
**Description:** [What this task accomplishes]
**Validation:** [How to verify this task is complete]
**Notes:** [Any observations, decisions, or issues encountered]

---
```

Update it after completing each step. If we pause and resume later, we pick up from the task list.

### Documentation References

**ABBYY FlexiCapture 12:**
- Main documentation: https://help.abbyy.com/en-us/flexicapture/12/
- Scripting overview: https://help.abbyy.com/en-us/flexicapture/12/distributed_administrator/scripts/
- Export scripting reference: https://help.abbyy.com/en-us/flexicapture/12/developer/script_export/
- IDocument / object model: https://help.abbyy.com/en-us/flexicapture/12/developer/document/

**Paperless-ngx:**
- REST API reference: https://docs.paperless-ngx.com/api/

> **Note:** The Paperless-ngx documentation site may block automated access with human-verification challenges. Prefer the use of **Context7** MCP (context7.com) as a source for Paperless-ngx documentation and API reference. Resolve the library ID for "paperless-ngx" in Context7 first, then query it for the specific topics you need. Fall back to the online documentation if necessary/possible.

### FlexiCapture Script Constraints

This script runs inside FlexiCapture's Script Editor as a Document Processing Workflow script — it is **not** a standalone .NET project. These constraints are non-negotiable:

- **Runtime:** .NET Framework 4.8.1 — no .NET Core/5+/6+, no C# 8+ features
- **Threading:** No `async`/`await`. FC scripts are single-threaded. For any async APIs, use `.GetAwaiter().GetResult()` or `.Result`
- **HTTP:** `System.Net.Http.HttpClient` is available (on-premises FlexiCapture only — not FC Cloud). `System.Net` and `System.Net.Http` must be added to the batch type's .NET assembly references.
- **Script context:**
  - `Document` (IDocument) — the document being processed, with full access to fields, pages, properties, and metadata
  - `Processing` (IProcessingCallback) — logging via `ReportMessage()`, `ReportWarning()`, `ReportError()`. Note: `ReportError()` automatically fails the task and routes to Exceptions.
- **Field access:** Paths use **backslash** separators: `Document.Field("Section\\FieldName")`
- **Field existence check:** Use `Document.HasField("path")` before accessing optional fields
- **Image saving options:** Use `FCTools.NewImageSavingOptions()` to create export options (not `Document.CreateExportImageSavingOptions()`)
- **PDF export:** Use `Document.SaveAsStream(options)` to get a `byte[]`
- **Configuration:** Store settings in FC Environment Variables, accessed via `FCTools.ScriptContext.Project.EnvironmentVariables.Get("VarName")`
- **Required FC Environment Variables:**
  - `PaperlessUrl` — base URL (default: `http://localhost:8000`)
  - `PaperlessToken` — API authentication token

### Pre-Configured Paperless-ngx

Paperless-ngx is already running and fully configured. **Do not create any entities — use the IDs below.**

- **URL:** http://localhost:8000
- **API Token:** `3d8db6eda52eb46837cf6d21ceee1a57e34788cc`
- **Upload endpoint:** `POST /api/documents/post_document/` (multipart/form-data)
  - `document` (file, required) — the PDF
  - `title` (string) — document title
  - `created` (string) — `YYYY-MM-DD` format
  - `document_type` (int) — document type ID
  - `custom_fields` (JSON object) — map of field IDs to values

**Document Type:**

| Name | ID |
|------|----|
| Bank Account Application | 1 |

**Custom Fields:**

| Name | ID | Data Type | FC Field Path |
|------|----|-----------|---------------|
| Addressing | 1 | string | `Page 1\Addressing` |
| First Name | 2 | string | `Page 1\Name\First Name` |
| Last Name | 3 | string | `Page 1\Name\Last Name` |
| Initial | 4 | string | `Page 1\Name\Initial` |
| Birth Date | 5 | date | `Page 1\Birth Date` |
| SSN | 6 | string | `Page 1\SSN` |
| Address Type | 7 | string | `Page 1\Address\Address type` |
| Country | 8 | string | `Page 1\Address\Country` |
| ZIP | 9 | string | `Page 1\Address\ZIP` |
| State | 10 | string | `Page 1\Address\State` |
| Street | 11 | string | `Page 1\Address\Street` |
| City | 12 | string | `Page 1\Address\City` |
| House | 13 | string | `Page 1\Address\House` |
| Apartment | 14 | string | `Page 1\Address\Apartment` |
| Building | 15 | string | `Page 1\Address\Building` |

### Code Quality & Documentation Guidelines

Treat this as production-grade code:

**Code structure:**
- **Gather all field data first** into local variables before making any HTTP calls
- **Use `Processing.ReportMessage()`** to log progress at each major step
- **Wrap the entire script in try-catch**, reporting errors via `Processing.ReportError()`

**Header documentation — include a comprehensive header comment block at the top of the script with:**
- Script name, purpose, and version
- Author / generation context (e.g., "Generated with AI assistance for Lunch & Learn demo")
- Date created
- Complete field mapping table (FC field path → Paperless-ngx custom field ID)
- Prerequisites (FC Environment Variables, Paperless-ngx setup)
- Modification history section

**Inline documentation:**
- Every logical section should have a comment block explaining *what* and *why*
- Non-obvious lines get inline comments (e.g., why `.GetAwaiter().GetResult()`, why fields gathered before HTTP)
- `// NOTE:` for hardcoded values, `// TODO:` for customization points

### FC Banking Project Field Tree

[I will attach a screenshot of the field tree here]

When you receive the screenshot:
1. List every highlighted field with its full backslash-delimited path
2. Note which fields are checkmark groups vs. text vs. date fields
3. Confirm your interpretation before writing code
