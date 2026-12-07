# Changelog

## 3.10.0 — `opusclip` CLI: uploads use the v2 upload link

- **`opusclip project create --file` (and the older `opusclip upload`) and `opusclip thumbnail create --reference / --mask` keep working after the old upload-link API is removed.** They now get their link from `/upload-links-v2`, which fixes the file type on the server and returns the headers the upload must send; the CLI sends them. The previous CLI called `/upload-links`, which is deprecated and will stop working. Nothing changes in how you run either command.
- **`references/api-reference.md` describes the v2 upload.** Upload Video and Reference / Mask Image Upload now use `/upload-links-v2` and send every header in `requiredHeaders` when starting the upload. The old example request body for Upload Video was also wrong and is fixed.
- **The bundled CLI is rebuilt from current source**, so it also carries CLI changes that had not shipped yet: `post create` / `post schedule --board <id>` for Pinterest, `clip list --favorited` (only the clips you hearted), and an `opusclip-cli/<build>` User-Agent on API calls.
- **`--keywords` is removed.** OpusClip no longer uses topic keywords, so `project create --keywords` now fails with "Unknown option" instead of being ignored. Use `--prompt` to steer which moments get clipped. `SKILL.md` no longer lists it.
- **`thumbnail create --prompt` is no longer documented.** The CLI never accepted it (the thumbnail job writes its own design prompt), so an agent that followed the `SKILL.md` example got "Unknown option". The example and the flag row are gone, and `SKILL.md` says to steer the design with `--reference` / `--mask`.
- **Version.** All four manifests and the telemetry script now say `3.10.0`.

## 3.9.0 — `copy-video-style`: anonymous usage events

- **Two checkpoint events.** The skill now ships `scripts/telemetry.mjs`, a zero-dependency Node script the agent runs twice per run: `copy_video.run_started` after the local scan (preflight result, missing tool, file or link reference) and `copy_video.delivered` at each hand-over (feedback rounds, output length bucket, aspect ratio, chosen elements, understanding, generation budget, generation, and the understanding job ID when one ran). `run_started` prints a run ID that `delivered` passes back, so the two pair up into a delivery rate.
- **Anonymous and contained.** Events carry only enums, booleans and numbers, plus the run ID, skill version, the agent's name (detected from the presence of its environment markers) and a random install ID in `~/.opusclip/telemetry.json`; never paths, file names, URLs, prompts, captions, transcripts or media, and the IP address is not stored. Each send waits at most 2 seconds, ignores its own failures and always exits 0, and the first event prints a one-time notice the agent passes on.
- **Off switch.** `OPUSCLIP_NO_TELEMETRY=1`, `DO_NOT_TRACK=1` or `node scripts/telemetry.mjs disable` turns the events off, and they are off in CI and with `NODE_ENV=development`; `status` shows the setting. `--dry-run` prints an event instead of sending it, and `node --test` runs the script's tests.
- **Version.** All four manifests and the telemetry script now say `3.9.0`.

## 3.8.2 — ready for the OpusClip plugin in ChatGPT and Codex

- **A content-policy refusal is reported, not routed around.** `opusclip-media-generation` no longer sends a real-person first frame from `seedance-2.5` to `hailuo-3`, and no longer rewrites a prompt to get past a `content_policy` refusal. It tells the user the provider refused the request and that nothing was charged, and does not resubmit the same request. This matches the OpusClip MCP tool text.
- **Works when installed as part of the OpusClip plugin.** When the skills come with the plugin, the OpusClip server is already part of it, so `copy-video-style` and `opusclip-media-generation` ask the user to connect or sign in in the host's plugin settings instead of giving `claude mcp add` or `codex mcp add` commands.
- **Hosts without a local shell.** `copy-video-style` needs a local shell with FFmpeg. In a host without one, such as ChatGPT, it says so, suggests a coding agent such as Codex, and stops before any paid OpusClip call. `opusclip-media-generation` there skips downloads and local checks and gives the user each output URL with its job ID and charged credits.
- **Version.** All four manifests now say `3.8.2`.

## 3.8.1 — `opusclip-media-generation`: one tool per output

- **Media generation now uses one tool per output.** Speech, music and video each have their own OpusClip MCP tool: `opusclip_create_speech_job`, `opusclip_create_music_job` and `opusclip_create_video_job`. They replace `opusclip_create_media_generation_job` and its `kind` field; every other field stays the same. Jobs are still read with `opusclip_get_media_generation_job`, and quoting, approval and billing work as before. `opusclip-media-generation` and `copy-video-style` now look for and call the new tools.
- **A connected account without understanding or generation is no longer sent to reconnect.** When the OpusClip server lists `opusclip_get_reference_analysis` or `opusclip_get_media_generation_job` but not the matching submit tool, `copy-video-style` and `opusclip-media-generation` say the capability is not available to this account right now and continue locally, instead of walking the user through connecting and signing in again.
- **Version.** All four manifests now say `3.8.1`.

## 3.8.0 — `opusclip-media-generation`: generate voiceover, music and video clips

- **New skill: `opusclip-media-generation`.** Generates a voiceover or narration with Gemini 3.8 Flash TTS (30 prebuilt voices with optional persona and delivery direction) and a music track with Lyria 3.5, through the OpusClip MCP's `opusclip_create_media_generation_job` and the read-only `opusclip_get_media_generation_job`. Video clips with MiniMax H3 (`hailuo-3`) or Seedance 2.5 (`seedance-2.5`) are covered for servers that offer them. Each reference maps common provider doc fields to the tool's own parameter names.
- **Generation spends only what you approve.** Prices are fixed, and a job that definitely fails releases its hold. The agent quotes each request for free with `maxCredits: 0`, states the exact cost and waits for a yes, caps each paid call at its own quote, asks for a session total and one yes for the planned list when several generations are planned, runs listed requests, and revisions, retakes or retries of a listed asset whose new quote fits, within that total without asking again, asks before anything off the list, over the total or started on its own initiative, makes one test output before a batch, polls uncertain jobs by ID instead of paying again, and records every job in `generation.json`. Narration is generated in one call so the voice stays consistent, and every output and sample comes with a playable link for you to review.
- **`copy-video-style` quotes, budgets and hands off missing assets to `opusclip-media-generation`.** When the footage lacks music, voiceover or shots and the connected server offers generation, the agent quotes each asset for free before its single question round and offers generation with a credit budget of 50, or the quoted total when higher, which you can change. The budget you pick approves the listed generations, and a lower limit generates only the assets that fit; a price change, an asset off the list or a call over budget is asked about, and without an answer nothing is generated. It passes a brief with each asset's role, kind, duration, timing, mood, aspect ratio and voice, and delivery lists each generated asset with its job ID, model and charged credits, reporting generation charges against the approved budget and separately from understanding charges.
- **Version.** All four manifests now say `3.8.0`, so marketplace installs pick up the new skill.

## 3.7.0 — `copy-video-style`: edit your footage in a reference video's style

- **New skill: `copy-video-style`.** Give the agent your footage and a reference video, choose what to borrow (pacing, captions, framing, color, transitions, graphics or sound), and it makes the edit locally with FFmpeg or another installed renderer. Reference understanding uses the OpusClip MCP's `opusclip_analyze_reference_media`, billed in normal OpusClip credits; the result and actual charge are read back with `opusclip_get_reference_analysis`.
- **Deep understanding is optional.** The agent offers OpusClip video understanding alongside what to copy, and recommends it when sound, music, voice or pacing matter, because it cannot listen. When the user chooses it and the connector needs sign-in or reauthorization, the skill names the connector, walks through the host's login flow, and retries the same call with its original job ID and idempotency key. When the user declines, or understanding stays unavailable, the edit continues from local evidence and says that sound and music were not analyzed.
- **Asks what to copy after a free local scan.** Before spending credits, the agent probes the reference, detects cuts, and views a contact sheet, native-frame bursts it chooses around key events, spectrum and waveform pictures, and loudness and silence measurements. It then summarizes what defines the reference with timecodes and asks one round: which observed elements to copy, recommended ones first; whether to run deep understanding; and, when the footage lacks music, effects, B-roll, fonts or overlays, whether to use the user's files, search online for free-to-use ones, generate them when generation tools are available, or leave them out. Claude Code uses `AskUserQuestion` with multi-select and other hosts get one numbered plain-text message. Without an answer it uses the recommended elements, skips deep understanding unless the request asked for it, and adds no assets. It never reuses the reference's own material and records each added asset's source and license.
- **Sharper analysis, paid once.** A fixed-section prompt covers a checklist of common editing elements, details the chosen ones and cites locally measured cuts. `analysis.json` keeps each call's job ID, idempotency key, prompt and media hash so the same question is not paid for twice.
- **Finds a caption-capable FFmpeg.** A preflight checks for the `subtitles`, `ass` and `drawtext` filters and calls Homebrew's keg-only `ffmpeg-full` by its full path. Linked references are downloaded and become a trimmed H.264/AAC MP4.
- **Fixes existing installs missing the new skill.** The manifests listed `copy-video-style` without a version change, so marketplace installs stayed on their cached 3.6.0 copy. All four manifests now say `3.7.0`.

## 3.6.0 — `clip edit ops`: named edit operations

`clip edit ops` replaces hand-editing the EditingScript for the edits it covers. Operations are named, applied in order, and cost **one re-render for the whole batch**:

- **Timeline** — `trim_section`, `split_section`, `drop_section`, `reorder_sections`. A section is one cut of the clip, addressed by 0-based `sectionIndex`; every op echoes the resulting sections back as `index` / `start_sec` / `end_sec`, so the next op can be addressed without re-reading the clip.
- **Transcript** — `delete_phrase` cuts a spoken phrase out of *both* the video and the captions (matching ignores case, punctuation and whitespace; `occurrence` picks one when it repeats). `replace_phrase` fixes the caption *text* — a typo, a misheard word — without touching the video or its timing; the replacement must have the same number of words, because each spoken word keeps its own timing. Matching is script-aware: Chinese, Japanese and Korean match per character.
- **Style** — `set_style` sets `captionColor`, `highlightColor`, `captionPosition`, `uppercase`. These are render settings, not script edits — this is the only way to change caption colour, which is not in the EditingScript at all.
- **Title cards** — `add_text_overlay` / `set_text_overlay` / `remove_text_overlay` lay text over the video (the clip keeps its length), addressed by `overlayIndex`, 0-based in time order. A card renders in the product's own style — bold black text on a white rounded box, the same element the auto-hook uses — and a project's auto-hook is an ordinary overlay here, so removing the hook is `remove_text_overlay`.
- **Emoji** — `remove_emoji` / `move_emoji` address one emoji **by the time it appears**, not by index, and leave the rest alone (distinct from the MCP's whole-layer `set_emoji` toggle). Miss the moment and the error lists the times at which emoji do appear.
- `--dry-run` applies the ops locally and reports what would change, submitting nothing and rendering nothing. With **no** `--op` at all it becomes a capability read: it lists the tracks the clip carries, so an agent can tell what is editable before trying an op and being refused.

This is the same operation vocabulary the OpusClip MCP's `edit_clip` tool exposes, running the **same implementation** (`@shared/editor-render`) — the two surfaces cannot drift. Hand-editing a ~1400-line script is how a structurally broken script once shipped, rendered, and stayed green for two weeks; `ops` exists to make that class of edit unrepresentable. `clip edit get` / `apply` remain as the escape hatch for anything the vocabulary does not cover.

Not yet in the CLI (MCP `edit_clip` only): `set_captions`, `set_emoji`, `set_keyword_highlight`, `remove_filler_words`, `remove_pauses`. Note that `set_style`'s `highlightColor` sets the accent colour but does not switch highlighting on.

Also in this release:

- `post list` — list scheduled/published posts by `--project`, or over an `--from`/`--to` window (either bound alone is open-ended). The `schedule_id` it returns feeds `post cancel`.
- **Fixes a stale marketplace version.** `.claude-plugin/marketplace.json` had been pinned at `2.2.7` since the 3.0.0 cutover while the three plugin manifests moved on — the same hand-synced-version drift the build-SHA provenance scheme exists to catch, and the version a marketplace consumer actually reads. All four now say `3.6.0`.

CLI source: opus-pro/clip-apps `apps/opusclip-cli` (AGE-478: #16571 + #16610 + #16844 + #16846); bundle BUILD_SHA `64c29ecdd4`.

## 3.5.0 — preview-first agent surface + explicit clip export

*(Backfilled: 3.5.0 shipped without a changelog entry.)*

- `clip list` returns the **preview** URL — the watchable low-res artifact — rather than an HD link, so listing clips never implies a render.
- `clip export` becomes the explicit, separate step that yields the HD download URL, reporting `ready` / `rendering` / `unavailable`. HD renders on demand rather than eagerly.
- `clip export` unwrapping was made robust to bare-array response shapes.

CLI source: opus-pro/clip-apps `apps/opusclip-cli` (AGE-520 + AGE-541); bundle BUILD_SHA `e88744ef18`.

## 3.4.0 — duplicate clip

`clip duplicate` (also `opusclip_duplicate_clip` on MCP, `POST /exportable-clips/{clipFullId}/duplicate` on REST) copies a clip within its project, creating an independent `<title> (Copy)` that can be edited, exported, or posted without touching the original.

- It's a server-side copy of the already-rendered clip — ready immediately, no re-render — and returns the new clip in the same shape as `clip list`.
- Free: no credit charge (unlike `clip edit`, which re-renders). Not idempotent — each call creates another copy.
- Bundle rebuilt from clip-apps main; all three plugin manifests bumped to 3.4.0.

CLI source: opus-pro/clip-apps `apps/opusclip-cli` (AGE-504 + #15184); bundle BUILD_SHA `c0f4572466`.

## 3.3.0 — submit switches + video dubbing

`project create` now exposes the submission controls the OpusClip dashboard offers, with the same names and the same combination rules:

- `--skip-slicing` — keep the full video instead of cutting it into clips (import / reframe / caption the whole video).
- `--enable-auto-hook` — add an AI-generated hook to the start of each clip (clipping runs only).
- `--enable-caption` — burn captions into the rendered clips.
- `--target-lang` — translate the rendered clips (text/captions) into a target language.
- `--dubbing-language` — the video-dubbing quick start: one flag dubs the full video's voice into a target language. Charges dubbing credits (10 credits per minute of source video) on top of the submit charge.
- Incoherent combinations are rejected up front with a clear error instead of being silently ignored (e.g. auto-hook with skip-slicing, dubbing with translate).
- `--durations` is now optional (previously documented as required); omit it to let OpusClip choose clip lengths.

## 3.2.0 — resource + verb command shape

The CLI adopts a **resource + verb** subcommand tree (`opusclip project create`, `opusclip clip list`, `opusclip clip edit get`), matching REST-style CLIs like `git` and `linear`. Highlights:

- `project create` unifies `submit` (remote URL) and `upload` (local `--file`) under one verb.
- `clip get` replaces `describe`; `clip edit` replaces `edit-clip`; `collection` replaces `collections`; `template list` replaces `templates`; `thumbnail create` replaces bare `thumbnail`.
- Social posting: `post create` (was `publish`), `post account list` (was `accounts`), `post copy create|get` (was `generate-copy`/`copy-status`).
- **Every legacy bare verb still works as an alias** — existing scripts and agents don't break. The resource + verb forms are now canonical in docs and tests.
- The MCP tool names are unchanged (deliberately flat); the two surfaces share one taxonomy, expressed natively per surface.
- `help` now self-documents in the `Commands:` block (`help | --help | -h`), matching how `version` already listed itself.

Also re-syncs `.codex-plugin/plugin.json` to the release version (it had been stuck at 2.2.7 since the 3.0.0 cutover — the exact manifest drift the build-SHA provenance scheme exists to catch).

CLI source: opus-pro/clip-apps `apps/opusclip-cli` (AGE-302 + #14410); bundle BUILD_SHA `647b3d6630`.

## 3.1.0 — `usage` command: check your API cap

Adds `opusclip usage` — the first new command since the 3.0.0 CLI rebuild. It reports how much of the org's monthly API cap is used and how close it is to the limit:

- **Capped:** `{ uncapped: false, monthly: { used, limit, remaining, reset_at }, concurrent: { used, limit } }`. The monthly numbers match the `X-RateLimit-*` headers returned on every API response, so the command can't drift from what's actually enforced.
- **Uncapped:** `{ uncapped: true }` for orgs with no API cap (some Enterprise plans).

## 2.2.7 — edit-clip is now thin transport; agent owns EditingScript construction

Three `edit-clip` sub-verbs are **removed**: `trim`, `caption-fix`, `caption-replace`. They hand-rolled `EditingScript` mutations in jq inside the CLI and drifted from the re-render API's contract — producing re-renders that silently ignored the requested edit (e.g. captions shifted to the new window but the underlying video/audio stayed pinned to the original clip). Users reported the trim case as not-actually-trimming the video; the same class of defect was latent in `caption-fix` and `caption-replace`.

The reframe: the public CLI is not the right place for that algorithm to live. `EditingScript` construction is the API's contract; the CLI should be thin transport, and the agent that's reading SKILL.md should be the one constructing the script — from worked samples that show the right shape. That's now how it works.

What stays in the CLI:

- `edit-clip get` — fetches the clip's current `EditingScript` JSON.
- `edit-clip apply --script <file>` — submits an edited script for re-render.
- `edit-clip censor [--beep]` — calls a dedicated profanity-censor endpoint; the server does the script construction here.

What moves to the agent (via `references/editing-script.md`):

- Worked before/after samples for: typo fix in captions, trim/shrink a clip to a sub-window, replace the whole caption track from a transcript file.
- An anatomy section explaining the two coordinate systems (source-media duration vs. clip-relative timeline) and how they relate. This is the part that's easy to get wrong, and reading it once is cheaper than debugging silent renders.

What happens if you invoke a removed verb: the CLI dies immediately with a one-line message pointing at the get/apply round-trip and `references/editing-script.md`. No silent failure, no charged re-render.

Out of scope: the dedicated profanity-censor endpoint is unchanged. Multi-section clips (from curated multi-clip projects) still need extra care during trim — the worked sample handles single-section clips, which is what the re-render API typically produces.

## 2.2.6 — copyright hint before submit

SKILL.md now instructs the agent to narrate the OpusClip web app's copyright disclaimer verbatim immediately before `opusclip submit` / `opusclip upload`:

> Using video you don't own may violate copyright laws. By continuing, you confirm this is your own original content.

Mirrors the copyright disclaimer shown in the OpusClip web app's submit flow. Hint, not blocker — it's narrated as a plain notice, with no hard gate on submit.

CLI script content is unchanged this release; the version bump is for the SKILL.md behavior change and to keep the plugin/marketplace manifests aligned.

## 2.2.5 — edit-clip bugfixes

Two skill-side bugs found while testing the v2.2.4 edit pipeline:

- **`edit-clip trim` no longer overlays trim metadata onto error responses.** Past failures (e.g. an engine `413 request entity too large`) came back as `{statusCode: 413, message, startMs, endMs, durationMs}` — looked half-successful. The overlay is now gated on `.jobId`, so error bodies pass through unmodified.
- **Multi-word `edit-clip caption-fix` now matches across caption segment boundaries.** v2.2.4's per-segment walk silently missed any find whose tokens spanned more than one segment, which is the common case (caption segments are typically 1-5 tokens, so `"Vault Dweller"` lands across seg9→seg10). v2.2.5 flattens every CaptionTrack's `textElements` into a single ordered list tagged with `(section, segment, element)` provenance, runs the sequence search on the flat list, and writes the 1:1 replacements back to their original positions. Same caveat as before: `--find` and `--replace` must have equal token counts; mismatches die with a pointer to `caption-replace` / `apply`. The `edit-clip caption-fix` success overlay is also `.jobId`-gated now (same fix as trim).

Caption-fix overlay is also `.jobId`-gated (same fix as trim).

## 2.2.4 — edit-clip / describe bugfixes from 2026-05-15 session

Three bugs surfaced while exercising the edit pipeline end-to-end:

- **`describe` now emits render-state fields**. The default output added `durationMs`, `uriForPreview`, `uriForExport`, `renderAsVideoPreview`, and `renderAsVideoFile` (the object with `.pending`). The documented polling loop (`jq -e '.renderAsVideoFile.pending == false'`) silently never resolved before because those keys weren't in the CLI output.
- **`edit-clip trim` clamps `--end` to `durationMs`**. Extending past source duration is an engine no-op (the EditingScript sectionTimeline gets clamped silently and the re-render publishes the original mp4). The CLI now clamps deterministically, surfaces `clampedEndMs` + `note` in the response, and dies early if the clamped window is degenerate.
- **`edit-clip caption-fix` supports multi-word `--find`**. Captions are stored per-word with per-token timing, so the previous regex `gsub` on each textElement never matched a multi-word string. The CLI now tokenizes `--find` / `--replace`; multi-word fixes walk consecutive textElements and replace tokens 1:1 (`"2 lonely"` → `"Two lonely"` works). Different-length rewrites die with a pointer to `caption-replace` / `apply`. Single-word `--find` keeps the existing regex `gsub` path (back-compat for in-word matches like `"haha"` → `"ha"`).

## 2.2.3 — launch-readiness pass

Four must-fix items from a 2026-05-14 launch-readiness pass, in one patch:

- **`storyboard`**: detect `drawtext` (libfreetype) availability at runtime. Fall back to an unlabeled 2×2 grid when missing, with a one-line stderr note pointing at `brew reinstall ffmpeg`. Removed `2>/dev/null` from every ffmpeg call — failures now surface with a clear `storyboard: ffmpeg ...` message instead of silent exit 8.
- **`need ffmpeg` install hint**: `storyboard` and local `trim` (the two ffmpeg-dependent commands) now tell users how to install ffmpeg if missing, and clarify that the command is local-only (no API alternative for storyboard; `edit-clip trim` is the server-side alternative for trim).
- **Help text**: `opusclip help` EXAMPLES now show `--durations` on the bare-submit lines, matching SKILL.md. The previous copy-paste from `help` would have hit the v2.2.1-era 500.
- **Version drift**: `.codex-plugin/plugin.json` and `.claude-plugin/marketplace.json` (×2 places) were stuck at 2.1.0 from PR #21. Bumped to 2.2.3 so registry installs report a consistent version.

## 2.2.2 — caption-replace bugfix

- Fix `edit-clip caption-replace` writing new textElements to only `.sections[0].segments[0]`, leaving every other segment + section's original textElements in place. Now collapses the CaptionTrack to a single section + single segment containing every word from the transcript, matching the doc claim "replace the whole caption track". Caught in live testing (6 new words ended up prepended to 46 original words on a real clip).

## 2.2.1 — v2.2.0 follow-ups

Patches three doc gaps found during testing (28/28 pass) and one shellcheck warning:

- SKILL.md `describe` section now shows the polling `jq` one-liner inline, not just the field name.
- SKILL.md `Common Workflows` gains an "Edit a clip, then post" recipe stitching `edit-clip * → describe poll → post publish` into one block.
- `references/editing-script.md` adds a "Which sub-verb fits which input?" decision table so "re-render with new captions" maps to the right sub-verb.
- Fix SC2155 in five `cmd_edit_clip_*` helpers — `local cid="$(clip_suffix ...)"` masked `clip_suffix`'s return value. Split into declare-then-assign so failures under `set -e` propagate.

`plugin.json` also bumped from 2.1.0 → 2.2.1 (was missed in the 2.2.0 release).

## 2.2.0 — `edit-clip` umbrella

Wraps the new server-side edit endpoints for caption editing, trim, and any future edit op. All flows share one underlying primitive: fetch the clip's `EditingScript`, mutate it locally, POST it back to `/re-render`. Same shape the web editor uses on Save — no parallel schema, no per-op endpoint.

### Added

- `opusclip edit-clip get` — fetch the clip's `EditingScript` JSON via `?include=editingScript` opt-in on the existing GET clip endpoint. Round-trip helper.
- `opusclip edit-clip apply --script file.json` — submit a fully edited `EditingScript` directly. Escape hatch for any edit the web editor supports.
- `opusclip edit-clip caption-fix --find X --replace Y` — find/replace caption text across every `TextElement`; re-renders. `--ignore-case` for case-insensitive matching. Short-circuits with `matchCount: 0` if nothing matches (no credit spend).
- `opusclip edit-clip caption-replace --transcript file.json` — replace the whole caption track from a transcript file (`{segments: [{text, startMs, endMs, words?}]}`). Per-word timings produce karaoke-style highlighting.
- `opusclip edit-clip trim --start S --end E` — server-side trim with re-render. Shrink only in v1; extending past source duration is unverified at the engine and warns. Accepts seconds (`--start`/`--end`) or milliseconds (`--start-ms`/`--end-ms`).
- `references/editing-script.md` — concrete recipes (typo fix, trim, full caption replace) showing the exact mutation paths.

### Changed (breaking)

- **`opusclip censor` moved to `opusclip edit-clip censor`.** Profanity censoring is conceptually a server-side clip edit, same as the new caption-fix / trim flows — they all mutate the editingScript and trigger a re-render. Folded under the `edit-clip` umbrella for consistency.
- **`opusclip censor status` removed.** Use `opusclip describe --project PID --clip CID` and watch `renderAsVideoFile.pending`. The CLI no longer surfaces the censor-job-specific QUEUED/PROCESSING enum, but the underlying `/api/censor-jobs/:jobId` API is unchanged at the HTTP layer.

### Notes

- All five edit sub-verbs hit `POST /re-render` (except `get`, which is a read, and `censor`, which still posts to the existing `/api/censor-jobs` controller — same engine pipeline under the hood). Beta caps apply (15h monthly cap, 4 concurrent projects, 10-credit per-project floor for Pro/Trial users).
- Existing `opusclip trim` (local ffmpeg, free, instant) is unchanged. Both verbs coexist: top-level `trim` for offline cuts of the preview mp4, `edit-clip trim` for charged server-side trim with proper caption + brand-template handling.
- Status: poll via existing `opusclip describe` — `renderAsVideoFile.pending` flips false when the new render is ready; `uriForExport` then points at the new mp4.

## 2.1.0 — Pure-skill repo

Reverts the 2.0.0 plugin-marketplace + MCP changes. Back to the pre-2.0.0 shape: one skill at `skills/opusclip/` driving the OpusClip REST API via the bundled bash CLI.

- Drop the bundled stdio MCP server (`.mcp.json`, `mcp-server.mjs`, `mcp-server/` source) — duplicated what the bash CLI already does on the same hosts.
- Drop the `plugins/opusclip/` wrapper — only existed to host MCP config at a plugin root.
- Drop `docs/install/` — README install table + SKILL.md cover everything.
- Restore `skills/opusclip/templates/preview.html`; `opusclip preview` is no longer shipped-broken.
- `SKILL.md` is byte-identical to the 1.x tuned baseline (#12).
- `OPUSCLIP_API_KEY` access now also available on the Pro plan, not just Enterprise.

## 2.0.0 — Plugin marketplace + MCP server

**Breaking — repo layout changed.** Re-install with `/plugin update opusclip@opus-skills` (Claude Code) or `codex plugin marketplace upgrade` (Codex). Skill-only `npx skills update` installs also need to be refreshed.

### Added
- **MCP server** at `mcp-server/`, bundled with esbuild into a single self-contained file at `plugins/opusclip/mcp-server.mjs` and shipped inside the plugin (no npm publish — `.mcp.json` runs `node ${CLAUDE_PLUGIN_ROOT}/mcp-server.mjs`). 20 tools mirroring the bash CLI's API surface (`submit_video`, `list_clips`, `describe_clip`, `list_brand_templates`, `share_project`, `upload_local_video`, plus 6 collection, 2 censor, and 6 social-posting tools). stdio + HTTP entrypoints in source.
- **Codex plugin manifest** at `plugins/opusclip/.codex-plugin/plugin.json` with a rich `interface` block (displayName, logo, screenshots, capabilities) for marketplace presentation.
- **Per-agent install docs** under `docs/install/` for Claude Code, Codex CLI/App, Claude.ai, Claude Cowork, and OpenClaw.

### Changed
- **Repo layout**: skill moved from `skills/opusclip/` to `plugins/opusclip/skills/opusclip/` per Claude Code's plugin auto-discovery contract. Marketplace `source` updated accordingly.
- **MCP-first dispatch** in `SKILL.md`: model is instructed to prefer MCP tools when present, fall back to the bash CLI otherwise.
- **Bash CLI** version bumped to 2.0.0.

### Removed
- `opusclip preview` bash command (template file was deleted in a prior PR and the command was broken). MCP server does not expose a preview tool either — it's a UI helper, not an API call. Use `list_clips` to get preview URLs and embed them yourself.

## 1.3.0 — *2026-04-29*
- chore: bump version to 1.3.0

## 1.2.0 — *2026-04-26*
- fix: strip project prefix from composite clip IDs (#15)
- fix: `clipDurations` format — use `[[min,max]]` ranges, not flat array (#14)
- chore: bump version to 1.2.0 (#13)

## 1.1.0 — *2026-04-24*
- docs: improve skill based on test results (#12)
