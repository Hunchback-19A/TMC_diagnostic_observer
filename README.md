# TMC Diagnostic Observer

A lightweight VS Code extension that **silently monitors** the [Test My Code (TMC)](https://www.mooc.fi/en/test-my-code) extension and surfaces diagnostics only when anomalies are detected.

## Features

- **Background monitoring** — watches TMC logs and lifecycle events without notifications in normal operation
- **Automatic diagnostics** — detects init failures, CLI spawn/access errors (`EACCES` / `EPERM` / `ENOENT`), datapath failures, checksum mismatches, connection errors, and related patterns
- **Progress feedback** — announces steps while investigating (`Checking TMC logs…`, `Checking network connection…`)
- **Region-safe network probes** — checks Google plus fallbacks (Microsoft NCSI, Cloudflare, Firefox portal); network is “poor” only when a **majority** fail
- **Issue classification** — groups problems into ElectricEel / FakeEel / Glacial / CacheFallback / **CrypticError**
- **Concurrent issues** — when two problems overlap (e.g. FakeEel while the network is also poor), the panel keeps a primary class and adds an **Also detected** section
- **Plain-language panel** — leads with **Likely cause** and **What you can do**; step-by-step and technical details stay collapsed
- **CrypticError capture & reporting** — unrecognized TMC `[ERROR]` lines are queued for human review, logged to an output channel, and exportable as a `.docx` (or `.txt`) report for TMC developers
- **Compatible version pairs** — matches the installed TMC version to a verified **TMC ↔ VS Code** pair (latest pair + per-TMC ceiling) for FakeEel guidance
- **VS Code compatibility guidance** — compares your VS Code version against the ceiling from the matched pair (`knownGoodTmcVersion` + `maxKnownGoodVscodeVersion` define the latest pair)
- **Incident history** — stores the last 50 diagnostic reports for trend review
- **Diagnostic cooldown** — prevents repeated panels from the same TMC failure spiraling
- **Cleanup commands** — clear old TMC disk logs, incident history, CrypticError queue, or in-memory session state via the Command Palette
- **First-startup Updates page** — `UPDATES.md` opens once on first start; reopen with **Show Updates**
- **Older-install cleanup** — on real Marketplace/VSIX installs (not F5), detects that a newer build replaced an older one and can offer to uninstall leftover/legacy copies

## Quick start

### Install

**From source (development):**

```bash
cd tmc-diagnostic-observer
npm install
npm run compile
```

Press **F5** in VS Code/Cursor to launch an **Extension Development Host** with the observer loaded.

**As a VSIX package:**

```bash
npm install -g @vscode/vsce
vsce package
code --install-extension tmc-diagnostic-observer-0.2.0.vsix
```

### Requirements

Install these **before** using the observer:

- VS Code or Cursor `^1.85.0`
- [Git](https://git-scm.com/downloads) — VS Code’s built-in source control expects Git on your system. Without it you may see *“Git installation not found”* in the debug log (this comes from VS Code, not the observer, but installing Git avoids the warning and enables normal editor features).
- [Test My Code](https://marketplace.visualstudio.com/items?itemName=moocfi.test-my-code) (`moocfi.test-my-code`) installed in the **same** editor window as the observer

> **Tip:** When developing with **F5**, run TMC in the **same Extension Development Host window** where the observer is active. Each VS Code window has its own extension host and log files.

---

## How it works

### Normal mode (default)

- Runs in the background with **no notifications**
- Tracks TMC activation time, VS Code/TMC versions, and lifecycle events
- Maintains a rolling buffer of the last 100–200 TMC-related log lines
- Reads TMC output from VS Code log files (`TestMyCode.log` under `%APPDATA%\Code\logs\…`)

**Verify it is running:** open the Command Palette (`Ctrl+Shift+P`) and run **TMC Observer: Show Stability Summary**. A healthy system shows *“No incidents recorded — observer running silently.”*

On **first startup**, the **Updates** page (`UPDATES.md`) opens **once** automatically so you can see what is new. Reopen it anytime via **TMC Observer: Show Updates**.

The welcome walkthrough may also open once (with the Updates step and this README). Reopen the full guide via **TMC Observer: Welcome / Readme** or by right-clicking the extension → **Welcome / Readme**. The Extensions detail view also shows this README when the extension is installed from the Marketplace.

### Diagnostic mode (triggered)

Activates when logs or behavior indicate problems such as:

**Known / classified patterns**

- `Failed to initiate extension` / `Initializing the extension failed`
- `Something went wrong while initializing the extension`
- `Failed to initialize tmc-langs`
- `Fatal error during initialization` / `Initialization error during…`
- `Failed to define datapath`
- CLI spawn/access failures (`EACCES`, `EPERM`, `ENOENT`, `Runtime Error: spawn`)
- `Mismatch between CLI and checksum`
- `ENOTEMPTY` during CLI cleanup
- `ECONNRESET`, `SocketError`, `ETIMEDOUT`, `ENOTFOUND`, or `other side closed`
- `Failed to get exercises` / download / submit / refresh failures
- Repeated activation retries / crashes
- Language server startup failures
- Repeated timeout or handshake failures

**Unrecognized errors → CrypticError**

- Any other TMC `[ERROR]` line that does **not** match the patterns above
- Anomalies that fire diagnostics but do not fit ElectricEel / FakeEel / Glacial / CacheFallback

When triggered, the observer:

1. Shows **TMC Diagnostic Observer** progress (notification + status bar)
2. Checks TMC logs and identifies the error
3. Samples network connectivity across several probe URLs (see below)
4. Correlates versions, lifecycle events, and log context
5. Classifies the issue (and any concurrent second issue) and opens a diagnostic panel
6. If the class is **CrypticError**, also stores the event for human review (see below)
7. Enters a **cooldown period** (default 15 minutes) so the same failure does not re-trigger repeatedly

### Network checks (Google + fallbacks)

The observer does **not** treat a single blocked host as offline. Default `networkTestUrls`:

| Probe | Role |
|---|---|
| `https://www.google.com/generate_204` | Fast check where Google is available |
| `http://www.msftconnecttest.com/connecttest.txt` | Microsoft NCSI-style fallback |
| `https://cloudflare.com/cdn-cgi/trace` | Cloudflare fallback |
| `https://detectportal.firefox.com/success.txt` | Firefox captive-portal fallback |

- **Poor / offline** only when a **majority** of those endpoints fail
- A region that blocks Google but reaches the fallbacks is still treated as online
- Legacy installs that still have Google as the *only* URL are auto-expanded to this full list
- Customize the list in Settings → `tmcDiagnosticObserver.networkTestUrls`

### What the diagnostic panel shows

| Section | Purpose |
|---|---|
| **Likely cause** | Plain-language explanation of the primary issue |
| **What you can do** | Short next step for the primary issue |
| **Also detected** *(when present)* | Second concurrent issue (cause + what to try) |
| **Step-by-step instructions** *(collapsed)* | Detailed walkthrough if you need it |
| **Technical details** *(collapsed)* | Versions, network summary, evidence |

---

## CrypticError — collect & report to TMC developers

Use this when the observer cannot map a TMC failure to a known class. The goal is to make upstream reporting easy (similar to attaching a log dump like `TMC latest errors.docx`).

### What happens automatically

1. Side panel opens titled **CrypticError**
2. Event is saved in the **CrypticError queue** (versions, trigger line, log excerpt)
3. Details are appended to the **TMC Observer Cryptic Errors** output channel
4. Notification offers **Export Report** and **Open TMC Issues**

### How to export a report

1. Command Palette → **TMC Observer: Export Cryptic Errors Report**
2. Choose **Word document (.docx)** (recommended) or **Plain text (.txt)**
3. Save the file (default name looks like `TMC cryptic errors - <timestamp>.docx`)
4. Attach it when filing an issue at [rage/tmc-vscode](https://github.com/rage/tmc-vscode/issues)

### Related commands

| Command | Purpose |
|---|---|
| **Show Cryptic Error Queue** | Review collected unrecognized errors |
| **Export Cryptic Errors Report** | Create a shareable `.docx` / `.txt` for developers |
| **Clear Cryptic Error Queue** | Remove stored CrypticError records after you have exported/reported them |

---

## Commands

Open the Command Palette (`Ctrl+Shift+P`) and search for **TMC Observer**.

### View and diagnose

| Command | What it does |
|---|---|
| **Show Updates** | Opens `UPDATES.md` (also shown automatically once on first startup) |
| **Check for Older Installs** | Finds leftover/legacy copies of this observer and offers uninstall (**real installs only**, not F5) |
| **Welcome / Readme** | Opens this README in the editor preview |
| **Show Stability Summary** | Recent incident trends, CrypticError counts, and the latest verified version pair |
| **Show Compatible Version Pair** | Latest verified TMC ↔ VS Code pair vs your installed versions |
| **Show Incident History** | Stored diagnostic reports (last 50) |
| **Show Cryptic Error Queue** | Unrecognized TMC errors collected for human review |
| **Export Cryptic Errors Report** | Writes a `.docx` (or `.txt`) report to attach to a TMC GitHub issue |
| **Clear Cryptic Error Queue** | Clears collected CrypticError records |
| **Run Diagnostics Now (Debug)** | If nothing is currently caught, injects a test failure to exercise the flow. If an issue was already caught (cooldown), shows that clearly and skips re-running unless you choose **Reset Session & Debug** |

#### Debug command behavior

| Situation | What happens |
|---|---|
| **All clear** (normal monitoring, no cooldown) | Toast: *No issue currently caught — running debug diagnostics…* then the usual diagnostic panel |
| **Already caught** (cooldown / trigger latch after a real or previous catch) | Toast: *Issue already caught — debug run skipped*, with a plain-language last report (e.g. **Local / compatibility issue**, not `FakeEelError — FakeEelError`) |
| Options when already caught | **View Last Report**, **Show Stability Summary**, **Reset Session & Debug** (clears latch/cooldown then runs), or **Dismiss** |

Use **Reset Observer Session** (or **Reset Session & Debug**) when you intentionally want another debug run during cooldown.

### Cleanup and maintenance

| Command | What it clears |
|---|---|
| **Clear Old TMC Log Sessions** | Old **TMC** `TestMyCode.log` session folders on disk (`%APPDATA%\Code\logs\…`); keeps the current session |
| **Clear Incident History** | Observer's **stored incident history** (extension global state) |
| **Clear Cryptic Error Queue** | Collected **CrypticError** records (global state); does not clear the output channel history already printed |
| **Reset Observer Session** | In-memory log buffer, lifecycle tracking, diagnostic cooldown, trigger latch, and log deduplication |

All cleanup commands ask for confirmation before deleting anything.

### What each cleanup command does *not* touch

| Command | Not cleared |
|---|---|
| **Clear Old TMC Log Sessions** | Current log session; incident history; CrypticError queue; TMC `globalStorage\cli` folder |
| **Clear Incident History** | CrypticError queue; in-memory session state; disk logs |
| **Clear Cryptic Error Queue** | Incident history; disk logs; in-memory session state |
| **Reset Observer Session** | Stored incident history; CrypticError queue; disk logs |

Use **Clear Incident History** + **Clear Cryptic Error Queue** + **Reset Observer Session** together for a full observer data reset (except disk logs). Use **Clear Old TMC Log Sessions** separately to prune piled-up TMC output on disk.

---

## Error taxonomy

| Classification | Meaning |
|---|---|
| ⚡ **ElectricEelError** | Genuine network instability — connection resets, probe failures, interruptions during operation |
| 🧬 **FakeEelError** | Looks like a network problem but is often a **VS Code / TMC compatibility** or local init issue (checksum, `tmc-langs`, CLI folder, spawn `EACCES`). May suggest the **latest verified compatible pair** (TMC + VS Code ceiling). |
| 🧊 **GlacialWarning** | Gradual degradation — slower startups, increasing retries over time |
| 📦 **CacheFallbackActive** | TMC appears to be running in safe mode using cached state; sync may be degraded |
| 🧩 **CrypticError** | Unrecognized TMC error — does not match known patterns/classifications. Collected for review; export a report for [TMC GitHub issues](https://github.com/rage/tmc-vscode/issues) |

### Concurrent issues (two problems at once)

When two problems overlap, the panel keeps a **primary** classification and adds an **Also detected** block for the second one. Common combinations:

| Primary | Also detected | Typical situation |
|---|---|---|
| 🧬 FakeEelError | ⚡ ElectricEelError | Helper-tools / compatibility failure **and** poor or offline network |
| ⚡ ElectricEelError | 🧬 FakeEelError | Network failure **and** local/compatibility signals in the logs |
| 🧊 GlacialWarning | 🧬 FakeEelError | Slowdown with helper-tools / local setup problems |
| 🧩 CrypticError | ⚡ ElectricEelError | Unrecognized TMC error while the network probe is also failing |

The toast notification names both labels (e.g. “Local / compatibility issue + Network issue”).

---

## Compatible TMC ↔ VS Code pairs

The observer matches your **installed TMC version** to a verified matrix so FakeEel advice can recommend a concrete **latest compatible pair** (TMC + VS Code ceiling), not only a floating VS Code number.

### For users — check your pair

1. Command Palette (`Ctrl+Shift+P`) → **TMC Observer: Show Compatible Version Pair**
2. Read:
   - **Latest verified pair** — from `knownGoodTmcVersion` + `maxKnownGoodVscodeVersion` (default **TMC 3.5.3 + VS Code ≤ 1.111.0**)
   - **Your installation** — installed TMC + VS Code
   - **Matched pair for your TMC** — which matrix row applies to you
   - **On latest verified pair** — yes/no
3. **Show Stability Summary** also shows the latest verified pair at a glance

To change the latest pair yourself: Settings → **Known Good Tmc Version** and **Max Known Good Vscode Version**, then reload and run the command again.

If diagnostics suggest a compatibility problem, prefer the **latest verified pair** (same TMC line + VS Code at or below that ceiling) before assuming a network outage.

### How matching works

| Step | What happens |
|---|---|
| 1 | Read installed TMC version |
| 2 | Find that row (from `knownGoodTmcVersion` / `compatibilityPairs`), or the nearest **older** TMC row |
| 3 | Use that row’s VS Code ceiling for FakeEel guidance |
| 4 | Latest pair = `knownGoodTmcVersion` + `maxKnownGoodVscodeVersion` |

Default latest pair:

| TMC version (`knownGoodTmcVersion`) | Max verified VS Code (`maxKnownGoodVscodeVersion`) | Role |
|---|---|---|
| `3.5.3` | `1.111.0` | Latest verified compatible pair (default) |

### Configuration

Open **Settings** (`Ctrl+,`) and search for **TMC Diagnostic Observer**, or edit `settings.json`:

| Setting | Default | Description |
|---|---|---|
| `tmcDiagnosticObserver.tmcExtensionId` | `moocfi.test-my-code` | TMC extension to observe |
| `tmcDiagnosticObserver.logBufferSize` | `150` | Rolling log buffer size (100–200) |
| `tmcDiagnosticObserver.networkTestUrls` | Google + Microsoft NCSI / Cloudflare / Firefox portal | Probe endpoints (majority must fail; Google-only legacy values are expanded) |
| `tmcDiagnosticObserver.networkTestUrl` | *(empty)* | Optional single URL if `networkTestUrls` is empty |
| `tmcDiagnosticObserver.networkSampleCount` | `1` | Samples per probe URL per diagnostic run |
| `tmcDiagnosticObserver.knownGoodTmcVersion` | `3.5.3` | Known-good **TMC** version for the latest verified pair |
| `tmcDiagnosticObserver.maxKnownGoodVscodeVersion` | `1.111.0` | Known-good **VS Code** ceiling for that TMC (also fallback if unmatched) |
| `tmcDiagnosticObserver.compatibilityPairs` | *(advanced)* | Optional historical rows — collapsed under **Optional advanced mode** in **Show Compatible Version Pair** |
| `tmcDiagnosticObserver.diagnosticCooldownMinutes` | `15` | Minutes before another diagnostic can run after one completes |
| `tmcDiagnosticObserver.checkForOlderInstalls` | `true` | On real installs, detect upgrades and offer to remove older/legacy copies |
| `tmcDiagnosticObserver.legacyExtensionIds` | `[]` | Optional old extension IDs (`publisher.name`) to treat as leftovers |

### For maintainers — update the matrix

When a TMC release is verified on a newer VS Code, update the **two simple settings** (recommended):

1. Set `knownGoodTmcVersion` to the new TMC version
2. Set `maxKnownGoodVscodeVersion` to the new VS Code ceiling
3. Update defaults in `package.json` and `src/compatibilityMatrix.ts` before publishing
4. Reload VS Code / Extension Development Host, then run **Show Compatible Version Pair** to confirm

Example:

```json
{
  "tmcDiagnosticObserver.knownGoodTmcVersion": "3.6.0",
  "tmcDiagnosticObserver.maxKnownGoodVscodeVersion": "1.124.2"
}
```

**Advanced (optional):** keep older TMC rows via `compatibilityPairs`. In **Show Compatible Version Pair**, expand **Optional advanced mode — historical TMC rows** for the example. The simple settings always override the known-good TMC row.

Full maintainer workflow: [MAX-KNOWN-GOOD-VSCODE-VERSION.md](./MAX-KNOWN-GOOD-VSCODE-VERSION.md)

---

## Data storage reference

| Data | Location | Cleared by |
|---|---|---|
| TMC output logs | `%APPDATA%\Code\logs\<session>\window*\exthost\output_logging_*\1-TestMyCode.log` | **Clear Old TMC Log Sessions** |
| Observer incident history | Extension `globalState` | **Clear Incident History** |
| CrypticError queue + excerpts | Extension `globalState` + **TMC Observer Cryptic Errors** output channel | **Clear Cryptic Error Queue** |
| In-memory log buffer & cooldown | Observer runtime (RAM) | **Reset Observer Session** |
| TMC helper-tools cache (`cli` folder) | `%APPDATA%\Code\User\globalStorage\moocfi.test-my-code\cli` (use `Cursor` instead of `Code` in Cursor) | Manual delete — safe; not your exercises |

To open the VS Code logs folder manually: `Win+R` → `%APPDATA%\Code\logs`

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| Observer never fires | TMC and observer must be in the **same VS Code window**; confirm TMC is installed; run **Show Stability Summary** |
| Progress shows but panel is slow | Network sampling runs before the final panel; progress notifications should appear immediately |
| Panel keeps repeating | Increase `diagnosticCooldownMinutes`; run **Reset Observer Session**; same log lines may have re-triggered before cooldown existed |
| Debug says **already caught** | Expected while cooldown is active — use **View Last Report**, or **Reset Session & Debug** only for a fresh test run |
| Wrong diagnosis (network vs compatibility) | Run **Show Compatible Version Pair**; update `knownGoodTmcVersion` + `maxKnownGoodVscodeVersion` (or `compatibilityPairs`); see [MAX-KNOWN-GOOD-VSCODE-VERSION.md](./MAX-KNOWN-GOOD-VSCODE-VERSION.md) |
| Network flagged though you are online | Defaults include Google plus fallbacks. Customize `networkTestUrls` if needed; network is “poor” only when a **majority** of probes fail (a blocked Google alone is not enough) |
| Panel shows **Also detected** | Two issues were found at once — fix the primary first, then the concurrent one (e.g. restore network, then reset helper tools) |
| Not sure which TMC/VS Code combo to use | **Show Compatible Version Pair** — use the **Latest verified pair** line |
| Suspect an old observer copy is still installed | **Check for Older Installs** (skipped during F5 test runs) |
| TMC checksum / helper-tools blocked | Quit VS Code → Win+R → `%APPDATA%\Code\User\globalStorage\moocfi.test-my-code` → delete the `cli` folder → reopen (safe cache reset) |
| Panel says **CrypticError** | Expected for unrecognized TMC errors — use **Export Cryptic Errors Report**, then file at [TMC GitHub issues](https://github.com/rage/tmc-vscode/issues) |
| Want a clean slate | **Clear Incident History** + **Clear Cryptic Error Queue** + **Reset Observer Session**; optionally **Clear Old TMC Log Sessions** for disk logs |

---

## Development

```bash
npm run compile   # build once
npm run watch     # rebuild on save
```

Press **F5** to launch the Extension Development Host.

## Architecture

```
src/
  extension.ts            — activation, orchestration, commands
  stateTracker.ts         — silent state + rolling log buffer
  logWatcher.ts           — TMC logs + lifecycle hooks
  logCleanup.ts           — old TMC session log cleanup on disk
  tmcErrorPatterns.ts     — shared TMC log / CLI failure patterns
  compatibilityMatrix.ts  — TMC ↔ VS Code pair matching (latest compatible pair)
  selfInstall.ts          — upgrade / older-install cleanup (Production only)
  diagnosticTrigger.ts    — anomaly detection rules
  diagnosticChecks.ts     — network, version, correlation
  classificationEngine.ts — ElectricEel / FakeEel / CrypticError / concurrent issues
  crypticErrorStore.ts    — CrypticError queue + review log channel
  reportExport.ts         — .docx / .txt export for TMC developers
  userGuidance.ts         — plain-language reset / path helpers for the panel
  versionUtils.ts         — semver helpers for compatibility checks
  incidentStore.ts        — persistent incident history
  types.ts                — shared types (including ConcurrentIssue)
  ui/
    diagnosticPanel.ts    — webview + notifications (cause / actions / Also detected)
    diagnosticProgress.ts — step announcements during diagnostics
    welcome.ts            — Updates page, walkthrough, README preview
```

Ensure `README.md` is packaged in the VSIX (it is not listed in `.vscodeignore`).

## Related docs

- [UPDATES.md](./UPDATES.md) — what's new (auto-shown once on first startup; **Show Updates** to reopen)
- [MAX-KNOWN-GOOD-VSCODE-VERSION.md](./MAX-KNOWN-GOOD-VSCODE-VERSION.md) — maintainer guide for `knownGoodTmcVersion` / `maxKnownGoodVscodeVersion` / optional `compatibilityPairs`
- [GitHub release list.docx](./GitHub%20release%20list.docx) — files to include when publishing a source/release archive
- [Packing instructions.docx](./Packing%20instructions.docx) — Marketplace packaging and publish checklist (includes pair smoke test)
- [TMC GitHub issues](https://github.com/rage/tmc-vscode) — upstream bug reports and version compatibility discussions

To regenerate the two `.docx` manuals after editing `scripts/update-manuals.js`:

```bash
npm run compile
node scripts/update-manuals.js
```
