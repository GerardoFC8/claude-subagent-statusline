# Changelog

All notable changes to `claude-subagent-statusline` are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## `subagent-statusline-desktop` [0.1.2] — 2026-12-17

### Changed

- **Quieter bar rail.** The empty part of each bar was the theme's `subtle` color, which glared on Desktop's dark theme. It is now grey at 30% opacity (`#8080804d`), dark grey on a dark theme and light grey on a light one, so the colored fill stands out.
- **Version** of `subagent-statusline-desktop` bumped to `0.1.2` in its `plugin.json` and in `marketplace.json`.

---

## `subagent-statusline-desktop` [0.1.1] — 2026-12-17

### Fixed

- **Uneven context bars in Claude Desktop.** The band drew its bars with the `█` and `░` glyphs, which Desktop's font draws at different heights and widths, so the bar looked lopsided. The bar on the main row and on each sub-agent row is now drawn with Boxes instead: a grey rail with a colored fill (green, yellow or red by percentage), the same height across, centered on the line. Same cell count as before: 10 on the main row, 16 on each sub-agent row. The terminal's Node statusline is unchanged.
- **Mod tests** pass `isCollapsed` in the `AbovePrompt` props, which the current mod API requires.

### Changed

- **Version** of `subagent-statusline-desktop` bumped to `0.1.1` in its `plugin.json` and in `marketplace.json`. The Node statusline stays at `0.16.0`.

---

## [0.16.0] — 2026-10-14

Claude Desktop's Code tab does not draw the `statusLine` command, so this release adds a second plugin to the marketplace that draws the same information there. The Node statusline itself is unchanged.

### Added

- **`subagent-statusline-desktop`** — a second plugin in this marketplace, in `desktop/`: a Claude Code mod (function hooks) that draws the statusline as a band above the prompt in Claude Desktop's Code tab, where the `statusLine` command is not drawn. It shows the project (repository folder, else the folder, else `sin carpeta`), model and effort, session cost, context bar, elapsed time, `⚡ ✓ ✗` sub-agent counters, 5h and weekly usage (without reset times), and one row per running sub-agent with its model, effort, name, description, context bar, tokens and elapsed time. It draws only on the desktop surface, so the Node statusline keeps the terminal. Install with `claude plugin install subagent-statusline-desktop@claude-subagent-statusline`.

### Fixed

- **Session effort tests on Ubuntu and macOS** in `tests/history.test.js` and `tests/statusline.test.js` set a whole-second mtime. A millisecond timestamp set with `utimesSync` could read back as `...115.999` instead of `...116`, so the strict `mtimeMs` comparison failed and CI had been red on those runners since `0.14.0`.

### Changed

- **`README.md` / `README.en.md`** — the intro points to the desktop plugin and the update section covers it. The Spanish README now uses neutral Spanish (`tú`) instead of Rioplatense `vos` forms.
- **Version** bumped to `0.16.0` across `plugin.json`, `package.json`, and `marketplace.json`. `subagent-statusline-desktop` starts at `0.1.0`.

### Updating

```
claude plugin marketplace update claude-subagent-statusline
claude plugin install subagent-statusline-desktop@claude-subagent-statusline
```

Restart Claude Code to apply.

---

## [0.15.0] — 2026-09-29

Per-subagent rows now show the sub-agent's name (`Explore`, `sdd-apply`, …). Claude Code's `subagentStatusLine` payload sends `type: "local_agent"` for every task, so the name the delegation asked for never reached the row; it is now recovered from the per-session counter file the plugin's own delegation hooks already write.

### Added

- **Sub-agent name on per-subagent rows** — when a task's payload type is empty or internal, `scripts/subagent-statusline.js` resolves the name from `~/.claude/state/delegations-<session_id>.jsonl`, read at most once per invocation and only when some task needs it:
  - **Exact (background agents)** — the payload task `id` is the agent id, which the PostToolUse hook records against the tool_use_id in its `bg_launched` line; the name is that delegation's PreToolUse `type`.
  - **Description fallback (foreground agents)** — these have no `agent_id` line while running, so the row takes the running delegations (not `done`/`failed`) whose `desc` equals the task `description` exactly. The name is shown only when every match shares one type; differing types or no match render no name rather than a guess. Delegations already resolved by `agent_id` are left out of this match.
  - An omitted `subagent_type` (empty `type` in the counter file) is shown as `general-purpose`, the agent Claude Code runs in that case.
  - A non-internal payload type still wins, exactly as before.
- **`readDelegationTypes`** in `scripts/lib/history.js` — reads the counter file once and returns `byAgentId` (agent id → type) and `byDesc` (description → set of types still running), as `Map`s so an arbitrary description cannot collide with prototype keys. Entries are aggregated per tool_use_id before closed delegations are excluded, since the closing line carries no description. Missing file, corrupt lines, or an unsafe session id yield empty maps; it never throws.

### Changed

- **Shedding order on narrow panes** — the name now carries information, so the context bar is shed first, then the name, then the elapsed time, then the context figure (previously the type went first). The context figure beside the bar already conveys usage.
- **`README.md` / `README.en.md`** — the per-subagent rows section explains where the name comes from, the exact and fallback matches, and the new shedding order. Test count bumped to 299.
- **Version** bumped to `0.15.0` across `plugin.json`, `package.json`, and `marketplace.json`.

### Known limitations

- **Foreground agents with identical descriptions but different types show no name** while both run — by design, the row never guesses.
- **Requires the plugin's delegation hooks** — without the counter file (hooks disabled, or a payload without `session_id`) rows render without a name, as in `0.14.0`.
- **Unclosed delegations** — a delegation left `running` by a crash or interrupt is never closed, so for the rest of that session a foreground delegation with the same description may render without a name. It never renders a wrong one.
- **Name may lag briefly after launch** — hooks run async, so the first refresh or two after a launch can miss the name until the hook's line lands.

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply.

---

## [0.14.0] — 2026-09-29

Per-subagent rows now show the effort a sub-agent actually runs at in the common case: when it inherits the session effort. Claude Code omits the per-task `effort` field for those sub-agents, and the `subagentStatusLine` payload carries no session effort of its own, so the main statusline now hands it over through a per-session state file.

### Added

- **Inherited effort on per-subagent rows (`(~medium)`)** — when a task has no `effort` field, the row falls back to the session effort, marked with `~` to show it was inherited rather than set on the sub-agent. `scripts/statusline.js` persists the session's `effort.level` and the Claude Code `version` to `~/.claude/state/session-effort-<session_id>.json` (atomic tmp + rename, rewritten only when the content changes, `effort: null` when the level is absent so a stale value is cleared). `scripts/subagent-statusline.js` reads it at most once per invocation, keyed by the payload's `session_id`. A missing, unreadable, or corrupt file omits the suffix silently.
- **Version gate (`>= 2.1.214`)** — the inherited value is shown only when the recorded Claude Code version is `2.1.214` or newer, compared numerically (`scripts/lib/version.js`). Earlier releases never send a per-task `effort`, so an absent field there does not mean "inherited" and the fallback would mislabel a sub-agent that really runs at, e.g., `xhigh`. A missing or unparseable version hides the fallback.
- **`sessionEffortPath`, `readSessionEffort`, `writeSessionEffort`** in `scripts/lib/history.js`.

### Changed

- **Numeric effort (token budget) renders** — a per-task `effort` given as a number was silently dropped; it now renders with the context figure's formatter, e.g. `(32k)`. Zero, negative, and non-finite values are still omitted.
- **Explicit string effort is unchanged** — `(high)` still wins over the session file. Only a genuinely absent field falls back; an explicit but unusable value (`""`, `{}`) renders nothing.
- **The effort suffix, including `~`, counts against the `columns` budget** exactly as before.
- **Correction to the `0.12.0` notes** — they described `effort` as "absent from the real per-task payload for ordinary delegations" as though the field were simply unpopulated. It is absent because those sub-agents inherit the session effort; Claude Code sends the field only for an effort set in agent frontmatter or on invocation.
- **`README.md` / `README.en.md`** — the per-subagent rows section documents the three effort forms, the `~` marker, the version gate, and the one-tick lag. Test count bumped to 280.
- **Version** bumped to `0.14.0` across `plugin.json`, `package.json`, and `marketplace.json`.

### Security

- **`session_id` can no longer escape the state directory** — per-session file names (`delegations-<id>.jsonl`, `session-start-<id>`, `session-effort-<id>.json`) were built from the raw `session_id` of the stdin payload, so an id such as `../../evil` wrote `~/.claude/state/evil.json` and `a/b` created a subdirectory. A new `safeSessionId` helper in `scripts/lib/history.js` accepts only a non-empty `[A-Za-z0-9._-]+` string that is not `.` or `..`; `counterPath`, `sessionStartPath`, and `sessionEffortPath` return `null` for anything else, and every reader and writer treats `null` as "skip this file". `statusline.js` still renders the main line with no state I/O; `subagent-statusline.js` omits the inherited effort; the four tracking hooks exit 0 without touching any file, including the global history. Claude Code session ids are UUIDs and are unaffected.

### Known limitations

- **One-tick lag after `/effort`** — the session effort reaches sub-agent rows through the main statusline, so after an `/effort` change the rows update on the next main statusline refresh rather than immediately.

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply.

---

## [0.13.0] — 2026-07-25

Follow-up to `0.12.0`, driven by an adversarial probe of the renderer and an audit of the shipped docs against the shipped code. Both found real defects; the row now guarantees the width contract it always claimed.

### Added

- **Rendered-width measurement (`scripts/lib/width.js`)** — `visibleWidth` and `truncateToWidth` measure and cut strings in terminal columns rather than UTF-16 code units. `String.length` was the wrong ruler in both directions: a CJK description reported half its true width and overflowed the row, while truncating an emoji description sliced through a surrogate pair and emitted a broken `�` glyph.
- **Hard row-width guarantee** — a row now never exceeds the reported `columns`. Truncating the description alone could not honour that: once the fixed segments exceeded the width on their own, the description was dropped and the row still printed at full length. Segments are now shed in order of least informative value (type, bar, elapsed, context figure) until the row fits, and the model is truncated only as a last resort. All width decisions are made on plain text before colour is applied, so the cap can never cut through an ANSI escape and leave the colour open.

### Changed

- **The consumption sparkline is replaced by a fixed-width context fill bar.** The sparkline normalised against its own min/max, which made it scale-free: a 12-token climb across four samples rendered as a full-height rise, and a flat line required byte-identical samples. It detected *movement*, not *rate*, so a nearly-stalled sub-agent was visually indistinguishable from a heavily-consuming one — the stall detection the `0.12.0` notes claimed was largely illusory. The bar is an absolute scale on the window, is 16 cells wide at all times so the row never changes shape, advances at most one cell per tick, and fills at least one cell for any non-zero consumption so an active sub-agent on a 1M window is never indistinguishable from an idle one. Usage above the window saturates the bar while the figure still shows the excess.
- **Token counts scale through millions** — a 1M context window now reads `20k/1M` instead of `20k/1000k`, with one decimal below 10M (`1.5M`).
- **`formatTokens` tests the raw value against the 1000 threshold**, not the rounded one, so `999.6` renders `999` rather than `1k`.
- **The context figure requires a positive window** independently of the token count. `formatTokens(0)` legitimately returns `"0"`, so a `contextWindowSize` of zero rendered as `5/0`.
- **`README.md` / `README.en.md`** — the rows section documents the bar, the width guarantee and the shedding order, and states plainly that the bar does not detect stalls. Four inaccuracies carried by the `0.12.0` docs are corrected: the trend's omission conditions, the unconditional width promise, the "exact below 1000" claim, and the overstated stall-detection reading. Test count bumped to 231.
- **Version** bumped to `0.13.0` across `plugin.json`, `package.json`, and `marketplace.json`.

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply.

---

## [0.12.0] — 2026-07-25

Driven by inspecting a real captured `subagentStatusLine` payload rather than synthetic fixtures. The v0.11.0 rows were built against assumed field values; the capture showed which fields actually arrive, and this release fixes what that revealed.

### Added

- **Consumption-trend sparkline on per-subagent rows** — each row now draws the recent token-consumption trend (`▁▂▄▅█`) from the payload's `tokenSamples`, normalised against the window's own min/max. A rising line is a working sub-agent, a flat line is one that stopped consuming. Paired with the new elapsed segment, this is what distinguishes a slow sub-agent from a stalled one, which neither the elapsed time nor the context figure can do alone. Capped to the last 8 samples so the unbounded series cannot widen the row, and omitted when fewer than two samples are present.
- **Elapsed time on per-subagent rows** — each row shows how long that sub-agent has been running, measured from the task's `startTime`.
- **Shared duration formatter (`scripts/lib/duration.js`)** — `formatDuration` now backs both the session clock and the per-subagent clock, so the two format identically by construction. Previously the logic lived inline in `scripts/statusline.js` with no named function, which would have become a second divergent implementation the moment the sub-agent rows needed a clock.

### Changed

- **Context usage renders as absolute tokens, not a percentage** — rows now show `24k/200k` instead of `12%`, so the remaining headroom is readable without arithmetic. Counts below 1000 render exactly (`842/200k`).
- **The internal `local_agent` task type is suppressed** — Claude Code sends `type: "local_agent"` for every foreground sub-agent, so the column was identical on every row and conveyed nothing while consuming width and description budget. Verified against a captured payload: the agent type requested at delegation time (`Explore`, `general-purpose`, …) is not exposed in any payload field, and neither `name` nor `label` carries it (`name` is absent entirely; `label` duplicates `description`). Types that are not known internal placeholders still render.
- **`scripts/statusline.js`** — the elapsed segment now uses the shared formatter. Output is byte-identical.
- **`README.md` / `README.en.md`** — the per-subagent rows section documents the sparkline, the absolute context figure, and the elapsed segment, and explains why the type column is normally absent. Test count bumped to 216.
- **Version** bumped to `0.12.0` across `plugin.json`, `package.json`, and `marketplace.json`.

### Known limitations

- **`effort` is absent from the real per-task payload** for ordinary delegations, so the effort suffix added in `0.11.0` renders for almost nobody. The omission logic is correct (no empty parentheses) and the suffix appears if the field ever arrives.

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply.

---

## [0.11.0] — 2026-07-09

### Added

- **Per-subagent statusline rows (`subagentStatusLine`)** — new renderer `scripts/subagent-statusline.js` implements Claude Code's second statusline contract: it reads a single JSON object on stdin (`{ ...baseFields, columns, tasks[] }`) and writes one `{"id","content"}` line per row, rendering **one row per running sub-agent**. Each row leads with the **resolved model** the sub-agent runs on (`claude-opus-4-8[1m]` → `Opus 4.8`, `claude-haiku-4-5-20251001` → `Haiku 4.5`, `claude-sonnet-5` → `Sonnet 5`, `claude-fable-5` → `Fable 5`), followed by the sub-agent type/name, a `columns`-budgeted description (truncated with `…`), and the sub-agent's context-window percentage when the payload provides `tokenCount`/`contextWindowSize`. Unresolved models fall back to a dim `⋯`. Like every script in this plugin it is pure Node (no dependencies), cross-platform, and exits `0` on all paths — malformed or empty stdin produces no output and leaves Claude Code's default rendering in place. **Requires Claude Code v2.1.205+** for the per-task `model` field; older versions simply ignore the setting.
- **Effort level on per-subagent rows** — each row now renders that sub-agent's effort in parentheses after the model (`Opus 4.8 (xhigh)`), matching the main statusline bracket, which has shown the active effort since `0.9.0`. The suffix counts against the `columns` budget so rows still never overflow, accepts both the bare-string and `{ level }` payload shapes, and is omitted when the payload does not carry it.
- **Shared model-id parser (`scripts/lib/model.js`)** — a single `parseModelFromId` now backs both renderers, replacing the two divergent implementations. It resolves the id shapes Claude Code emits (`claude-opus-4-8[1m]`, `claude-haiku-4-5-20251001`, `claude-opus-4-1@20250805`) plus cloud-provider ids, including Bedrock revision suffixes (`us.anthropic.claude-sonnet-5-v1:0` → `Sonnet 5`) and legacy Bedrock ids where the family follows the version (`us.anthropic.claude-3-5-sonnet-20240620-v1:0` → `Sonnet 3.5`). It returns `null` — never a guess — for ids that are not recognisably Claude models, so each caller keeps control of its own fallback.
- **Additive `subagentStatusLine` auto-registration** — `scripts/lib/configure.js` now plans and writes the `subagentStatusLine` key alongside `statusLine`, using the same absolute-path (`node "<root>/scripts/subagent-statusline.js"`), backup-before-write, and user-value-preserving strategy. It is strictly additive: the existing `statusLine` decision is unchanged, a user's custom `subagentStatusLine` is never overwritten, and installs whose `statusLine` is already correct get the new key registered on the next `SessionStart` (a subagent-only write).

### Changed

- **`scripts/lib/configure.js`** exports `desiredSubagentCommand`, `classifySubagent`, and `planSubagentAction`, plus a `SUBAGENT_STATUSLINE_REL_PATH` constant. `planAction` now returns subagent-planning fields (`desiredSubagent`, `subagentClassification`, `subagentAction`) and `applyAction` writes both keys independently.
- **`scripts/auto-configure.js`** — the write path now triggers when *either* `statusLine` or the additive `subagentStatusLine` needs it; a subagent-only write emits a `Registered subagentStatusLine` notice.
- **`scripts/statusline.js`** — main-model resolution now uses the shared parser instead of a strict `^claude-(opus|sonnet|haiku)-(\d+)-(\d+)$` regex, so ids carrying a `[1m]` bracket, a date snapshot, or a provider prefix resolve from the id itself rather than falling through to `display_name`. The `display_name` fallback is unchanged and still handles every id the parser declines.
- **`README.md` / `README.en.md`** — new "Per-subagent rows" section, a manual-configuration snippet for `subagentStatusLine`, and the test count bumped to 197.
- **Version** bumped to `0.11.0` (minor: additive feature) across `plugin.json`, `package.json`, and `marketplace.json` (the marketplace entry was stale at `0.5.0`).

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply. On the next `SessionStart` the plugin registers `subagentStatusLine` in your `settings.json` (a one-time `settings.json.<timestamp>.bak` is written for safety). The per-subagent rows only render on Claude Code v2.1.205+; on older versions the setting is ignored and the aggregate statusline is unaffected.

---

## [0.10.2] — 2026-05-07

### Added

- **Idle refresh for the statusline**: auto-configure now writes `"refreshInterval": 30` into the `statusLine` block of `~/.claude/settings.json`. Claude Code re-runs the statusline command on this interval in addition to its normal triggers (new assistant messages, `/compact`, permission/vim-mode changes), so time-based segments — the `5h` rate-limit countdown and the elapsed-time clock — stay live while the user is idle. Previously the statusline only refreshed when the user sent a message, which meant idle sessions saw a frozen countdown. Existing v0.10.1 installs are upgraded on the next `SessionStart` (the auto-configure flow now treats "command correct but no `refreshInterval`" as an `update` action). User-set values are preserved — if you already have your own `refreshInterval`, the plugin will not overwrite it.

### Changed

- **`scripts/lib/configure.js`** exports a new `DESIRED_REFRESH_INTERVAL = 30` constant and an enriched plan object (`desiredRefreshInterval`). `planAction` now considers `refreshInterval` presence when deciding `noop` vs `update`; `applyAction` writes the field while preserving any user-set value.
- **`scripts/auto-configure.js`** — the manual-configuration snippet shown to users with a custom statusline now includes `"refreshInterval": 30` so a copy-paste switch matches the auto-configured shape.
- **`README.md` / `README.en.md`** — the manual-configuration block now shows `refreshInterval: 30` and a short note explains why it is there.

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply. On the next `SessionStart` the plugin will add `"refreshInterval": 30` to your `statusLine` block automatically (a one-time `settings.json.<timestamp>.bak` is written for safety). To opt out of the refresh interval, edit `~/.claude/settings.json` and set your own value — the plugin will preserve it on subsequent runs.

---

## [0.10.1] — 2026-05-07

Post-release polish driven by a two-round adversarial review (`judgment-day` skill — two parallel blind judges on Sonnet, fix agent on Haiku, then re-judge). All findings here are post-v0.10.0 corrections. No runtime behavior change to the v0.10.0 contract.

### Fixed

- **Background agents no longer orphan their `running` entry when the `async_launched` payload omits `agentId`** (`scripts/track-delegation-post.js`). Previously the code exited without writing `bg_launched` AND without closing the entry — `findToolUseIdByAgentId` could never correlate it, so `⚡` was permanently over-counted by one. Now the missing-`agentId` branch falls through to the foreground `done` path: the entry closes early (slightly inaccurately) instead of being stuck running forever. Added `tests/track-post.test.js` coverage for both the counter and the history file.

- **Elapsed-time `<60s` branch and `secs % 60` modulo are now safe under floating-point inputs** (`scripts/statusline.js`). `Math.floor(secs)` is applied at the start of the elapsed segment so all downstream branches operate on integer seconds. Aligns with the same fix applied to `formatResetDelta` for the rate-limit reset countdown.

- **Test isolation**: `tests/statusline.test.js` "counter separators inside the counter group" no longer leaks a temp directory on every run (the test was creating two `mkTmpHome()` directories due to a shadowing bug; only the inner one was cleaned up).

- **`tests/manifest.test.js` now asserts the SubagentStop hook is registered** and validates its command path. Previously the test was named "four expected hook events" and never checked the v0.10.0 SubagentStop registration — accidental removal would have gone uncaught.

### Changed

- **`README.md` and `README.en.md`** — three sections updated to reflect the v0.10.0 model:
  - *Troubleshooting*: documents the 3-line JSONL pattern for background agents (`running` → `bg_launched` → `done`) alongside the 2-line foreground pattern.
  - *Coexistence with another statusLine*: documents `bg_launched` as a fourth status value with its mapping role, instructs external readers to exclude it from running/done/failed counts.
  - *How it works*: now lists 6 numbered steps including the SubagentStop hook explanation between PostToolUseFailure and `statusline.js`.
  - Test count bumped from 146 → 148 in the Contributing section.

- **`tests/history.test.js`** exports-completeness test now includes `findToolUseIdByAgentId` so future accidental removal of that export would be caught.

- **`CHANGELOG.md`** — v0.9.0 entry annotated with notes pointing readers to the v0.9.1 revisions of the effort format and the rate-limit separator. Helps anyone consulting historic entries from a rollback or audit.

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply.

---

## [0.10.0] — 2026-05-07

### Added

- **Accurate counter for background sub-agents**: when an `Agent` tool is invoked with `tool_input.run_in_background: true`, the sub-agent runs asynchronously — `PostToolUse` fires almost immediately with `tool_response.status: "async_launched"` while the actual work is still in progress (often 10s+ later). Until v0.10.0 the plugin treated that immediate `PostToolUse` as task completion, so background agents counted as `✓ done` the moment they were launched and never appeared as `⚡ running`. Now the plugin distinguishes the two flows:

  - **PreToolUse** captures `tool_input.run_in_background` into a `background: true` flag on the counter and history entries.
  - **PostToolUse** branches on `tool_response.status`. `async_launched` writes a lightweight `bg_launched` mapping line `{id, agent_id, status: "bg_launched"}` and **does not** close the entry. Foreground completions still write `done` exactly like before.
  - **`SubagentStop` (NEW hook)** is the actual completion signal for background agents. It receives the `agent_id` of the sub-agent that just finished, looks it up in the counter file via the `bg_launched` mapping, and writes a proper `done` entry against the original `tool_use_id`. For foreground sub-agents, `SubagentStop` fires too (just before `PostToolUse`) — but with no matching `bg_launched` entry it's a silent no-op, so foreground accounting stays unchanged.

  Net effect: `⚡ N` reflects the real number of sub-agents working at any moment, foreground and background alike. `✓ done` only ticks up when a sub-agent has actually finished.

- **`findToolUseIdByAgentId(sessionId, agentId)`** helper in `scripts/lib/history.js` — scans the per-session counter JSONL for the most recent entry whose `agent_id` matches and returns the corresponding `tool_use_id`, or `null` when no match (foreground case) or the file is missing.

- **`scripts/track-subagent-stop.js`** — new SubagentStop hook handler. Read-then-correlate-then-append, exit 0 in all paths, behaves silently for foreground.

### Changed

- **`scripts/track-delegation-pre.js`** captures `tool_input.run_in_background`. When true, sets `background: true` on the counter entry. Foreground entries stay byte-identical to the v0.9.x format (the `background` key is omitted on foreground to preserve compatibility with any external tooling that reads the counter file).
- **`scripts/track-delegation-post.js`** detects `tool_response.status === "async_launched"` and writes a `bg_launched` mapping instead of closing the entry. Existing foreground branch is unchanged.
- **`hooks/hooks.json`** registers the new `SubagentStop` event handler.

### Backward compatibility

The counter JSONL schema is additive only:
- Existing entries (without `background` or `agent_id` fields) keep their meaning.
- `bg_launched` is a new status string. `readCounters` ignores any status string outside `running` / `done` / `failed`, so the entry is invisible to the counter view but discoverable by `findToolUseIdByAgentId`.
- A user upgrading mid-session will see correct counts for any new sub-agent launched after the upgrade. In-flight background agents from before the upgrade may remain marked `done` (the way v0.9.x left them) — restarting Claude Code clears the per-session counter file.

---

## [0.9.1] — 2026-05-07

Visual polish patch — no contract changes, just statusline format refinements driven by user feedback.

### Changed

- **Effort level uses parentheses inside the bracket**: `[Opus 4.7 (high) · $20.48]` instead of `[Opus 4.7 · high · $20.48]`. Matches how Claude Code itself displays effort and reads more naturally.

- **Counter separators switched to `·`**: `⚡ 2 · ✓ 7 · ✗ 0` instead of `⚡ 2 │ ✓ 7 │ ✗ 0`. Counters are now visually grouped as a single section.

- **Section break before rate limits is `│`**: `✗ 0 │ 5h: …` instead of `✗ 0 · Ventana 5h: …`. Establishes a clean separator hierarchy — `│` between sections, `·` between items inside a section.

- **Rate-limit labels shortened and translated to English**: `Ventana 5h:` → `5h:`, `Semana:` → `Week:`. Saves ~10 characters and makes the line 100% English-or-symbol (matches `⏱`, `⚡`, `✓`, `✗`).

- **Reset countdown phrasing in English**: `(reset in Xh Ym)` instead of `(reset en Xh Ym)`. Same change driver.

### Updating

```
claude plugin update claude-subagent-statusline@claude-subagent-statusline
```

Restart Claude Code to apply.

---

## [0.9.0] — 2026-05-07

### Added

- **Project folder at the start of the line**: the statusline now begins with the basename of `workspace.current_dir` (with `cwd` as fallback), rendered in **bold ANSI** for visual hierarchy without emoji clutter. When the working directory equals `$HOME`/`$USERPROFILE`, the folder renders as `~`. If neither field is present in the payload, the folder prefix is omitted entirely. Useful for distinguishing sessions when several Claude Code instances are open in different repos.

- **Effort level inside the model bracket**: the current `effort.level` (`low` / `medium` / `high` / `xhigh` / `max`) appended to the model bracket as `[Opus 4.7 · high · $1.42]` (format later revised to `(high)` parens in v0.9.1 — see entry below). Reflects mid-session `/effort` changes. Omitted when the running model does not support the effort parameter.

- **Rate limit segments**: the statusline renders a `Ventana 5h: X% (reset en Yh Zm) · Semana: X% (reset en Yd Zh)` segment after the failed counter, showing the live percentage of the 5-hour and 7-day rate limits and the time remaining until each window resets. Read from `rate_limits.five_hour.{used_percentage, resets_at}` and `rate_limits.seven_day.{used_percentage, resets_at}` in the Claude Code statusline payload. The percentage is color-coded by threshold (green <50%, yellow 50–79%, red 80%+) — same scale as the context-window bar — so you can spot rate-limit pressure at a glance. Each window renders independently; if your account does not expose rate limits, the segment is omitted entirely.

- **Time delta formatter** for rate-limit reset countdowns: `Xm` under 1 hour, `Xh Ym` under 1 day, `Xd Yh` for longer windows. Past `resets_at` values render the percentage but suppress the "(reset en …)" suffix to avoid showing stale negative counts.

### Changed

- **Model name parsed from `model.id`**: when the payload exposes `model.id` like `claude-opus-4-7`, the bracket renders the parsed canonical form (`Opus 4.7`). When `model.id` is absent or non-canonical, the previous fallback runs: take `model.display_name` and strip any trailing `(... context)` annotation. The two-stage approach handles both extended-context variants (`Opus 4.7 (1M context)` → `[Opus 4.7]`) and any future model whose `id` may not match the regex.

- **Elapsed-time segment moved**: the `⏱` session-elapsed segment now renders right after the context-window bar and before the `⚡ running` counter, instead of after the `✗ failed` counter. Brings the session timer to the most prominent position next to the context bar.

- **Single `·` separator before the rate-limit segment** (instead of the compound `· │ ·` shipped briefly during iteration). Visually links rate limits as a continuous group with the failed counter while staying compact. *(Separator later promoted back to `│` in v0.9.1 to mark a clean section break — see entry below.)*

- **Sub-agent counter words dropped**: `⚡ 2 running | ✓ 7 done │ ✗ 0 failed` is now `⚡ 2 │ ✓ 7 │ ✗ 0`. Saves ~17 characters and uses a single `│` separator throughout the counter group for visual consistency. The README documents what each icon means in a dedicated table.

- **Folder prefix uses a plain space, not a separator**: the bold folder name at the start sits next to the model bracket separated only by a space (e.g. `my-app [Opus 4.7]`), instead of `my-app │ [Opus 4.7]`. The bold weight already provides enough visual hierarchy.

- **Internal**: extracted `colorForPct(pct)`, `clampPct(value)`, `parseModelFromId(id)`, and `basenameForFolder(cwd)` helpers so the bar, both rate-limit segments, model parsing, and folder normalization share single implementations.

---

## [0.7.0] — 2026-05-07

### Added

- **Session cost in statusline**: the model bracket now includes a `· $X.XX` suffix showing the estimated total session cost in USD, read from `cost.total_cost_usd` in the Claude Code statusline payload. The cost is computed client-side and accumulates every API call in the session — both the main agent AND every sub-agent launched with the Task tool. When the field is absent (older Claude Code versions), the suffix is omitted and the bracket stays as `[Model]`. Example: `[Sonnet 4.6 · $1.42] ████░░░░░░ 42% │ ⚡ 2 running | ✓ 7 done │ ✗ 0 failed │ ⏱ 14m 32s`.

### Changed

- **README simplified**: removed the redundant "Installing on Windows" / "Instalación en Windows" sections in both `README.md` and `README.en.md`. The main install block works identically on every supported platform — the OS-specific section was duplicated noise. Description and preview blocks updated to document the new cost suffix.

---

## [0.6.2] — 2026-05-06

### Fixed

- **Auto-configured `statusLine.command` was unusable** because `${CLAUDE_PLUGIN_ROOT}` is only expanded by Claude Code inside plugin-shipped `hooks.json`, not in user `~/.claude/settings.json`. Users who let v0.6.1's `SessionStart` hook run ended up with a literal placeholder in their settings, causing the statusline to silently disappear (Node could not resolve the script path).
- `auto-configure.js` now resolves the plugin's absolute install path at hook time (via `__dirname`) and writes that absolute path into `settings.json`. The path is rewritten on every plugin upgrade — no manual editing needed.
- `lib/configure.js` `desiredCommand(pluginRoot)` now requires an explicit absolute path; both legacy forms (bash wrapper, `${CLAUDE_PLUGIN_ROOT}` placeholder) are still classified as "ours" and auto-upgraded to the canonical absolute form.

### Recovery

If you upgraded to v0.6.1 and lost your statusline, simply update to v0.6.2 and start a new session — the SessionStart hook detects the broken placeholder form and rewrites `settings.json` automatically (with a backup, as always).

---

## [0.6.1] — 2026-05-06

### Added

- **Auto-configuration of `statusLine` on session start**: New `SessionStart` hook (`scripts/auto-configure.js`) idempotently configures `~/.claude/settings.json` so users no longer need to edit it manually after install or upgrade. Detects four states: missing → register, points to this plugin (any version or via wrapper) → upgrade in place, already correct → no-op, custom statusLine → leave intact and print a one-line notice.
- **Cross-platform CI matrix**: GitHub Actions now runs on Ubuntu, macOS, and Windows (Node 22) on every push.
- **Spanish-default README**: `README.md` is now Castilian Spanish; English moved to `README.en.md` with a language switcher in both files.

### Changed

- README "Configuration" section restructured to lead with auto-configuration; manual setup remains documented as an alternative.

### Safety

- `auto-configure.js` always backs up `settings.json` before any modification (`settings.json.<ISO>.bak`), uses atomic write (`tmp + rename`), refuses to write when the file is malformed JSON, and never throws to the user's session. Opt-out with `CSL_NO_AUTO_CONFIGURE=1`.

---

## [0.6.0] — 2026-05-06

### Added

- **Native Windows support**: The plugin now runs on Windows natively without WSL, MSYS2, or any shell emulation. Node.js 18+ is the only runtime requirement.

### Changed

- **Plugin runtime ported from bash to Node.js**: All three hook scripts (`track-delegation-pre`, `track-delegation-post`, `track-delegation-fail`), the statusline renderer (`statusline.js`), and the shared history library (`scripts/lib/history.js`) are now plain CommonJS modules. Minimum runtime: Node.js 18+.
- **Zero bash/shell dependencies**: `jq`, `bc`, GNU `date`, and `bash` are no longer required on any platform.
- **75-test Node.js test suite** replaces the bats/shellcheck suite. Run with `npm test`.

### Removed

- **`/subagents` slash command**: `commands/subagents.md` and `scripts/render-subagents.sh` have been deleted. There is no replacement slash command in v0.6.0.
- **`commands/` directory**: Removed entirely (was only used by `/subagents`).
- **`scripts/history-lib.sh`**: Replaced by `scripts/lib/history.js`.
- **`scripts/track-delegation-{pre,post,fail}.sh`**: Replaced by `.js` equivalents.
- **All bats test files and `tests/helpers.bash`**: Replaced by the Node.js test suite.

### Breaking

- **`statusLine.command` must be updated**: Users upgrading from v0.5.x must change `~/.claude/settings.json` from:
  ```
  "command": "bash \"${CLAUDE_PLUGIN_ROOT}/scripts/statusline.sh\""
  ```
  to:
  ```
  "command": "node \"${CLAUDE_PLUGIN_ROOT}/scripts/statusline.js\""
  ```
  The plugin does not auto-migrate this field. Without this change, the statusline will stop rendering after upgrade.

### Known Limitations

- **Concurrent JSONL append race on Windows (rare)**: `fs.appendFileSync` is not atomic across concurrent processes on Windows. Identical severity to the v0.5.0 bash `>>` append race — not a regression. In practice this is extremely rare because Task delegations are dispatched sequentially.

---

## [0.3.1] — 2026-04-28

### Fixed

- **`render-subagents.sh` and `history-lib.sh` — wrong history file path when invoked outside hook subprocesses**:
  Claude Code only sets `CLAUDE_PLUGIN_DATA` in hook subprocesses. When `/subagents` was invoked
  via the Bash tool from a slash command, `CLAUDE_PLUGIN_DATA` was unset and both scripts fell
  back to `~/.claude/state/delegation-history.jsonl` — an essentially unused legacy path. The real
  history written by hooks lives at the per-plugin data convention path
  (`~/.claude/plugins/data/claude-subagent-statusline-claude-subagent-statusline/history.jsonl`).
  Fixed by introducing three-tier path resolution: (1) `$CLAUDE_PLUGIN_DATA/history.jsonl` when
  env is set, (2) the convention path when its directory exists, (3) the legacy state path as final
  fallback. For reads (`render-subagents.sh`), the first path with non-empty content wins.

---

## [0.3.0] — 2026-04-28

### Removed

- **In-flight winner segment (`▶ ...`)**: The `▶ <type>: "<desc>" (<elapsed>)` segment and the
  `⚠` stale prefix (>30 min running) have been removed from the statusline. Long-running agents
  are normal and the misleading stale marker was causing confusion.

### Added

- **Session elapsed segment (`⏱`)**: The statusline now shows how long the current Claude Code
  session has been alive, computed from the oldest `started` timestamp in the per-session counter
  file. Format: `Xs` < 1 min, `Xm Ys` < 1 h, `Xh Ym` otherwise. Segment omitted if no counter
  file exists (no delegations yet).

- **`scripts/render-subagents.sh`**: Token-free bash renderer for the `/subagents` slash command.
  Implements all three modes (table, stats, detail) by reading the history JSONL directly and
  printing ANSI-colored output. Replaces the heavy LLM-driven jq pipeline in `commands/subagents.md`.

- **Cache token fields** (bonus): `track-delegation-post.sh` now captures
  `cache_read_input_tokens` and `cache_creation_input_tokens` from `tool_response.usage.*`,
  and `total_tool_use_count` from `tool_response.totalToolUseCount`. All three are recorded in
  the history entry's `usage` object and `total_tool_use_count` top-level field respectively.

### Changed

- **`/subagents` slash command** (`commands/subagents.md`): Reduced from ~200 lines of LLM
  instructions to a 10-line thin passthrough that runs `render-subagents.sh "$ARGUMENTS"` and
  prints stdout verbatim. Near-zero token cost per invocation (was ~5K tokens).

- **EMPIRICAL comments removed**: Resolved historical investigation notes cleaned up from
  `scripts/track-delegation-pre.sh` (G1 confirmed) and `scripts/track-delegation-fail.sh`
  (G3 documented as known limitation with a concise one-liner).

---

## [0.2.1] — 2026-04-28

### Fixed

- **`/subagents` jq fold pipeline — null-binding collapse bug**: The Step 2 pipeline used
  `(.[] | select(.status == "X")) as $name` for each of `running`, `failed`, and `done`.
  When a `tool_use_id` group had no entry for a given status (e.g. a successful delegation
  has running + done but no failed), jq returned empty from `select`, which silently collapsed
  the entire surrounding `map` path and produced `[]` for that group. The rendered table showed
  `?` for Type and Description for those entries (the success-path majority). Fixed by replacing
  every bare select binding with `(first(.[] | select(.status == "X")) // null) as $name` and
  guarding all downstream field accesses with `($var // {}).field` to tolerate null bindings
  without further errors.

---

## [0.2.0] — 2026-04-28

### Added

- **Persistent delegation history** (`scripts/history-lib.sh`, sourced by pre/post/fail hooks):
  - Global append-only JSONL ring buffer capped at 500 entries (trim threshold: 600, atomic via temp+mv).
  - Path resolution: `${CLAUDE_PLUGIN_DATA}/history.jsonl` when env is set, else `${HOME}/.claude/state/delegation-history.jsonl`.
  - Full seed entry written on PreToolUse (includes full prompt, subagent_type, description, cwd, session_id, tool_use_id).
  - Finalization entry appended on PostToolUse/PostToolUseFailure (adds ended, duration_ms, total_cost_usd, usage tokens).

- **`/subagents` slash command** (`commands/subagents.md`):
  - Default: markdown table of last 20 delegations, newest first. Columns: #, When, Type, Description (≤40), Status, Duration, Cost.
  - `stats` sub-flag: per-type aggregates + session totals scoped to current session_id.
  - Detail follow-up: show full untruncated prompt + all metrics for entry #N.
  - Hard cap: 100 rows max regardless of N argument.

- **PostToolUseFailure hook** (`scripts/track-delegation-fail.sh`, `hooks/hooks.json`):
  - New hook script mirrors post.sh but sets `status:"failed"` and nulls all metrics.
  - `hooks/hooks.json` declares `PostToolUseFailure` matcher for `Task` with `async:true`.

- **In-flight statusline segment** (statusline.sh):
  - `▶ <type>: "<desc>" (<elapsed>)` shows the oldest-started running delegation.
  - Elapsed format: `Xs` / `Xm Ys` / `Xh Ym`.
  - Description truncated to 30 chars with `…` suffix.
  - `⚠ ▶ ...` prefix when in-flight entry has been running > 30 minutes.

- **Failed counter segment** (statusline.sh):
  - `✗ N failed` appended to statusline output when N > 0 (counted from per-session counter file).
  - Absent when N = 0.

### Changed

- **Statusline output format** (BREAKING):
  - In-flight `▶` segment inserted before the `⚡ N running` counter.
  - Trailing `|` removed from done segment; `│` (U+2502) used consistently.
  - `✗ N failed` appended when failures exist.
  - Zero-state output (no running, no failed) is byte-identical to v0.1.0.

- **`track-delegation-pre.sh`**: in addition to existing counter write, now also writes a history seed entry via `history-lib.sh`.
- **`track-delegation-post.sh`**: in addition to existing counter write, now also appends a history finalization entry via `history-lib.sh`.
- **`plugin.json` version**: `0.1.0` → `0.2.0`. Description updated to mention persistent history and slash command.

### Fixed

- Statusline double-count bug: a `failed` id with no `done` line was previously counted as both "running" and (after this fix) "failed". Fixed by extending the running set arithmetic to subtract both done and failed ids: `running = R - D - F`.

---

## [0.1.0] — 2026-04-27

### Added

- **PreToolUse hook** (`scripts/track-delegation-pre.sh`): appends a lean `"running"` entry to `~/.claude/state/delegations-<session_id>.jsonl` on Task dispatch.
- **PostToolUse hook** (`scripts/track-delegation-post.sh`): appends a lean `"done"` entry for the same `tool_use_id` on Task completion.
- **Statusline renderer** (`scripts/statusline.sh`): reads session JSONL, counts running/done, builds a color-coded context window progress bar, and prints a formatted statusline line.
- **`hooks/hooks.json`**: declares `PreToolUse` and `PostToolUse` matchers for `Task` with `async:true`.
- **`plugin.json`**: plugin manifest with name, version, author, repository fields.
- **Full bats test suite** covering all hook scripts, statusline renderer, and manifest.
- **GitHub Actions CI** (`ci.yml`): runs shellcheck, bats, and jq manifest validation on every push and pull request.
