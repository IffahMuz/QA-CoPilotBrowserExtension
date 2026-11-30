# Memory Export — Iffah Muzaffar

Exported: 2026-11-03

---

## Instructions

**[2026-08-10]** — ASP.NET Core environment variable substitution
- ASP.NET Core never expands `${VAR}` syntax in appsettings.json
- Always put real local credentials directly in `appsettings.Development.json` (which is gitignored)
- `appsettings.Development.json` overrides `appsettings.json` in Development environment
- Never rely on `${VAR}` substitution in .NET config files outside Docker/CI pipelines
- `.env` files are irrelevant to ASP.NET Core

**[2026-08-11]** — Chrome debugger attachment timing
- Chrome CDP debugger must be auto-attached on tab navigation, not at capture time
- Listen to `chrome.tabs.onUpdated` for `status === "loading"` on the target domain and attach immediately
- Also attach to already-open matching tabs on service worker startup
- If attached only at capture time, all console errors and network failures that happened before the click are already gone
- Call `NavigationLog.init()` at the top of `background/index.ts` — it was previously never called, leaving navigation history always empty

**[2026-08-11]** — ADO REST client gotchas
- Attachment upload returns 203 (not 201) when the same file content was previously uploaded (ADO deduplicates)
- Always parse ADO JSON responses with `PropertyNameCaseInsensitive = true` — ADO returns `"url"` (lowercase), not `"Url"`
- Filename extension required for inline rendering — use `Uri.EscapeDataString(Path.GetFileName(path))` to get actual filename from stored path
- HTML error pages on 500 errors — when PAT is invalid or permissions wrong, read `await res.Content.ReadAsStringAsync()` first and include raw body in exception message
- PAT must have **Work Items: Read, Write & Manage** scope on `constellationdealer` org
- "Unable to complete authentication for user due to looping logins" HTML error always means the PAT is wrong — check `appsettings.Development.json`

---

## Identity

- **Name:** Iffah Muzaffar
- **Email:** iffah.muzaffar@constellationdealer.com
- **Company:** Constellation Dealer

---

## Career

- **Current Role:** QA at Constellation Dealer
- **Project:** TargetDMS in Azure DevOps

---

## Projects

### QA Copilot Browser Extension

- **Status:** Complete (all 25 tasks done as of 2026-08-11)
- **What it does:** Chrome MV3 extension + ASP.NET Core 8 backend that captures bugs in one click and files them to Azure DevOps with Teams notification
- **Full end-to-end flow:** capture → upload → Claude generates → review tab opens → edit → File Bug → ADO ticket → Teams Adaptive Card
- **Tech stack:**
  - Extension: Vite + @crxjs/vite-plugin + React + MUI (TypeScript)
  - Backend: ASP.NET Core 8, EF Core, Npgsql/PostgreSQL
  - Database: PostgreSQL
  - Integrations: Azure DevOps REST API, Teams Webhook, Claude AI (via CLI)
- **Credentials:** Live in `qa-copilot/backend/appsettings.Development.json` (gitignored)
- **Target site:** `https://test-dms.targetdealer.com` — Test environment, dealer ID 99301001
- **ADO project:** `https://constellationdealer.visualstudio.com`, project `TargetDMS`
- **Repository:** `C:\Users\muzafiff\Downloads\Project\Hackathon\qa-copilot\`
  - Extension: `qa-copilot/extension/`
  - Backend: `qa-copilot/backend/`
  - Docs: `Docs/prd.md`, `Docs/progress.md`, `Docs/blueprint.md`, `Docs/solution.md`
- **GitHub:** https://github.com/IffahMuz/QA-CoPilotBrowserExtension (pushed 2026-11-03)
- **How to run:**
  1. Start backend: `dotnet run --urls http://localhost:5000 --environment Development` (now port 5000)
  2. Extension: `npm run build` in `qa-copilot/extension/`, then load `dist/` as unpacked extension in Chrome
  3. PostgreSQL: `docker compose up -d` (container `qa-copilot-postgres-1` already running)
- **Key decisions:**
  - Deduplication at capture level — each evidence package has unique `CaptureId`; second submission silently returns DUPLICATE status without re-filing
  - Evidence stored on volume mount `C:\qa-copilot-evidence`
  - Hardcoded ADO PAT and Teams webhook in `appsettings.Development.json` — future task: per-user auth via AAD/Entra SSO

---

## Preferences

*No explicit preferences stored in memories.*

---

**Export complete.** All 4 memory files and session context included.
