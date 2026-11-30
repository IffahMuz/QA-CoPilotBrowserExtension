# Claude Memory Export
**Exported:** 2026-11-03
**User:** Iffah Muzaffar (iffah.muzaffar@constellationdealer.com)
**Project scope:** `C:\Users\muzafiff\Downloads\Project\Hackathon`

---

## Instructions

```
[2026-08-10] - ASP.NET Core never expands `${VAR}` syntax in appsettings.json — that is a Docker/CI convention only. Always put real local credentials (PAT, webhook URLs, connection strings) directly in `appsettings.Development.json`, which overrides `appsettings.json` in Development environment and is gitignored. Never rely on `${VAR}` substitution in .NET config files outside of Docker/CI pipelines.

[2026-08-11] - In the Chrome extension background script, the CDP debugger must be attached as soon as the target tab navigates to the domain, not when the user clicks "Capture Bug". Listen to `chrome.tabs.onUpdated` for `status === "loading"` on the target domain and attach immediately. Also attach to already-open matching tabs on service worker startup. `NavigationLog.init()` must be called at the top of `background/index.ts` — previously never called, leaving navigation history always empty.

[2026-08-11] - ADO REST client patterns to always follow in AdoRestClient.cs:
  1. Attachment upload may return 203 (not 201) when ADO deduplicates identical content — this is a success.
  2. Always parse ADO JSON with `PropertyNameCaseInsensitive = true` — ADO returns lowercase keys like `"url"`, not `"Url"`.
  3. Always pass `?fileName=screenshot.png` (with extension) in the ADO attachment upload URL — ADO only renders inline if the extension is present. Use `Uri.EscapeDataString(Path.GetFileName(path))` to get the filename from the stored path.
  4. Always read `await res.Content.ReadAsStringAsync()` before checking success — a bad/expired PAT returns a 500 HTML page. Include the raw body in any thrown exception.
  5. PAT must have Work Items: Read, Write & Manage scope on the `constellationdealer` org.
  6. The "looping logins" HTML 500 always means the PAT is wrong — check `appsettings.Development.json`.
```

---

## Identity

```
[unknown] - Name: Iffah Muzaffar. Email: iffah.muzaffar@constellationdealer.com.
```

---

## Career

```
[unknown] - Works in QA at Constellation Dealer on the TargetDMS project. ADO org: constellationdealer.visualstudio.com, project: TargetDMS.
```

---

## Projects

```
[2026-08-11] - QA Copilot: Chrome MV3 extension + .NET 8 ASP.NET Core backend that captures bugs in one click and files them to Azure DevOps with a Teams notification. Built to replace manual bug reporting for Iffah's QA team at Constellation Dealer (TargetDMS project).

  Repo: C:\Users\muzafiff\Downloads\Project\Hackathon\qa-copilot\
  - Extension: qa-copilot/extension/ (Vite + @crxjs/vite-plugin + React + MUI)
  - Backend: qa-copilot/backend/ (.NET 8, EF Core, Npgsql/Postgres)
  - Docs: Docs/prd.md, Docs/progress.md, Docs/blueprint.md, Docs/solution.md

  Status (2026-08-11): ALL 25 tasks complete. Full flow working end-to-end:
  capture → upload → Claude generates → review tab opens → edit → File Bug → ADO ticket → Teams Adaptive Card

  How to run:
  1. Start backend via .claude/launch.json entry "backend" (dotnet run --urls http://localhost:8080 --environment Development)
  2. Extension: npm run build in qa-copilot/extension/, load dist/ as unpacked extension in Chrome
  3. Postgres: docker compose up -d (only the postgres service; backend runs locally)

  Target site: https://test-dms.targetdealer.com — Test environment, dealer ID 99301001
  ADO: https://constellationdealer.visualstudio.com, project TargetDMS
  Credentials: qa-copilot/backend/appsettings.Development.json (gitignored) — NOT in appsettings.json ${VAR} placeholders
```

---

## Preferences

```
[unknown] - No preference memories stored yet.
```
