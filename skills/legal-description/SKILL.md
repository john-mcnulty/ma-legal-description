---
description: Find the vesting deed for a Massachusetts property at the county Registry of Deeds and extract a paste-ready legal description. Use when asked for a legal description, a vesting deed, or a Registry of Deeds search for a MA property.
---

# Legal Description Search Workflow

Run the Massachusetts Registry of Deeds legal description search workflow for a residential real estate closing file.

**Arguments:** $ARGUMENTS

Parse the arguments above for:
- **Seller name** — the seller / purported current owner
- **Property address** — full address including city/town and state

If either is missing, ask the user before proceeding.

---

## CONFIGURATION

Configuration is handled by the plugin, not by editing this file. Claude Code
prompts for these values when the plugin is enabled; change them any time with
`/plugin`.

| Setting | Used for |
|---|---|
| `output_dir` | Where the report, legal-description text, and deed PDFs/images are written. Referenced below as `${user_config.output_dir}`. |
| `extraction_mode` | `auto` (default) uses the Anthropic API when `ANTHROPIC_API_KEY` is present and otherwise falls back to reading the deed PDF in this session — so a keyless install works with no setup. `claude-code` never calls the API; `api` forces it and errors if the key is missing. The registry search, the wrong-parcel guard and the grantor check need no API key in ANY mode. |
| `copy_to_clipboard` | Put the paste-ready legal description on the clipboard at the end of a successful run. |
| `write_docx` | Also write the legal description as a `.docx` for Word users. |
| `show_timings` | Record per-stage elapsed times and print a timing summary. Timings stay on this machine. |

The bundled script and data files are addressed with `${CLAUDE_PLUGIN_ROOT}`,
which resolves to wherever the plugin is installed. Never hardcode a path.

**One-time Chrome setup (recommended):** Go to Chrome Settings → Privacy and security → Site Settings → Additional content settings → PDF documents → select **"Download PDFs"**. This prevents the Acrobat extension from intercepting PDF navigations, allowing the preferred fetch-download + Read tool approach to work cleanly across all Browntech ALIS registries (Norfolk, Barnstable).

**This workflow is not a title certification.** It answers three narrow
questions (see *Scope discipline* below). Verify anything it produces before
relying on it in a recorded instrument.

---

## PURPOSE

Automate the Registry of Deeds search for a legal description as part of handling a residential real estate closing. Everything the workflow produces is written to `${user_config.output_dir}`: a markdown report, the legal description as paste-ready text, and the deed page images.

---

## OUTPUTS

### 1. Markdown Report (`.md`)
Named: `Legal Description - [Address] - [Seller Last Name].md`

Structure:
```
# Legal Description Report
Property: [Address]
Seller: [Name]
Generated: [Date/Time]
---
## LEGAL DESCRIPTION
[Legal description text — primary copy-paste target]
---
## Deed Metadata
- Registry: ...
- Section: Recorded / Registered (Land Court)
- Book: ...     ← Recorded only
- Page: ...     ← Recorded only
- Document #: ...
- Recorded Date: ...
- Signing Date: ... (if extractable)
- Grantees (current owners as shown on deed):
  - [Name(s)]
- Certificate of Title: ...  ← Registered only
- Deed Property Address: ...  ← address as shown on deed (left margin notation, granting clause, or cover sheet — use most complete source)
## Title Flags / Notes
[Flags, warnings, or notes]
## Source Pages Saved
- [filename_p1.jpg] — Page 1
- [filename_p2.jpg] — Page 2 (if applicable)
```

### 2. Deed Page Images (`.jpg` — or whatever the registry serves)
Named: `[Address] - [Seller Last Name] - deed_p1.jpg`, `_p2.jpg`, etc.
Purpose: auditability — a human must be able to open each saved page and
visually confirm that the captured legal description matches the recorded
instrument. **That is the requirement; the format is not.** Any capture
(registry PDF, hi-res render, viewer screenshot) is acceptable provided
every page the description was taken from is saved, legible, and cited.
A page saved at the viewer's thumbnail resolution fails this test even
when it happens to be readable — v3.47 fetches Plymouth pages at the
2000 px render and emits a `WARNING` when any page came back smaller.

### 3. Legal Description Text (`.txt`)
Named: `Legal Description - [Address] - [Seller Last Name].txt`

The paste target for Word, a document-assembly system, or a SaaS closing
platform. Contains three forms, clearly labelled:

1. **Verbatim** — exactly as recorded, line breaks preserved.
2. **Paste-ready** — the same text reflowed to a single clean paragraph.
   Whitespace, line-break hyphenation, and quote/dash characters are
   normalized. **Nothing else is changed** — no OCR correction, no spelling
   fixes, no re-punctuation. Archaic spelling and unusual punctuation in an
   old deed are the record; silently "improving" a metes-and-bounds call is
   invisible in review and wrong in a recorded instrument.
3. **Paste-ready + derivation clause** — the above followed by the "For
   title, see deed recorded at Book ___, Page ___" reference.

If `copy_to_clipboard` is on, form 2 is also placed on the clipboard. If
`write_docx` is on, the same three forms are written to a `.docx` alongside.

---

## WORKFLOW STEPS

### Step 1 — Record Start Time & Determine Registry

Record the start timestamp and persist it to disk so it survives context
compaction. Use Python rather than `date` — Python is already a hard
dependency of this workflow, while `date -u` and `/tmp` do not exist on a
Windows shell:

```bash
python "${CLAUDE_PLUGIN_ROOT}/scripts/run_clock.py" start
```

This writes the start time to the plugin's own data directory and echoes it.
Do this as your very first action; that file is the authoritative start time —
do not re-run a clock command as a substitute for it later.

Determine the correct Massachusetts Registry of Deeds from the property address.

**Registry Readiness Key:**
- ✅ **Ready** — fully documented, multiple runs completed, all known edge cases captured
- 🔶 **Ready (new)** — documented on first live run, technically complete but less battle-tested
- 🔷 **Next priority** — high-activity county, not yet documented; run supervised and document as you go
- 🟡 **Platform known** — search engine identified and entry point verified, but no fast path yet; adding it is a routing-table entry against an existing engine, not a new engine
- ⬜ **Low priority** — not yet validated; do not run unsupervised on a real closing file

**Registry Routing Table:**

| Registry | Covers | Search URL | System | Status |
|---|---|---|---|---|
| Plymouth County | All Plymouth County municipalities | https://titleview.org/plymouthdeeds/ | Avenu/20-20 (ASP.NET) | ✅ Ready |
| Norfolk County | See municipality list below | https://www.norfolkresearch.org/ALIS/WW400R.HTM?WSIQTP=LR01D&WSKYCD=N | Browntech ALIS | ✅ Ready |
| Barnstable County | See municipality list below | https://search.barnstabledeeds.org/ALIS/WW400R.HTM?WSIQTP=LR01D&WSKYCD=N | Browntech ALIS | ✅ Ready |
| Suffolk County | Boston, Chelsea, Revere, Winthrop | https://www.masslandrecords.com/suffolk/D/Default.aspx | Avenu/20-20 (ASP.NET) | ✅ Ready (v3.41 fast path — **both** Recorded Land and Registered Land/Land Court; consumes the registry's 1,000-record cap and 0-hit messages) |
| Middlesex South | Cambridge, Newton, Framingham, and most southern Middlesex municipalities (Lowell area = Middlesex North, separate registry) | https://www.masslandrecords.com/MiddlesexSouth/D/Default.aspx | Avenu/20-20 (masslandrecords, Incapsula WAF) | 🔶 Ready (new) |
| Essex North; Worcester North; Hampden | Essex North = Andover/Lawrence/Methuen/North Andover; Worcester North = Ashburnham/Fitchburg/Leominster/Lunenburg/Westminster; Hampden = whole county | `search.lawrencedeeds.com` / `fitchburgdeeds.com` / `search.hampdendeeds.com`, all `/ALIS/WW400R.HTM?WSIQTP=LR01D&WSKYCD=N` | Browntech ALIS — **same engine as Norfolk/Barnstable**, no WAF | 🟡 Platform known |
| Berkshire Middle/North/South; Dukes; Franklin; Hampshire; Middlesex North; Worcester | See the multi-district municipality list below | masslandrecords.com/`{BerkMiddle,BerkNorth,Berksouth,Dukes,Franklin,Hampshire,MiddlesexNorth,Worcester}`/D/Default.aspx | Avenu/20-20 — **same engine as Suffolk/Middlesex South**, Incapsula (headful Chrome) | 🟡 Platform known |
| Bristol Fall River | Fall River, Freetown, Somerset, Swansea | https://i2o.uslandrecords.com/MA/BristolFallRiver/D/Default.aspx | Avenu/20-20 on a different host — **no WAF**; may be pure-HTTP scriptable | 🟡 Platform known |
| Essex South; Bristol North; Bristol South | Essex South = 30 municipalities incl. Salem/Lynn/Peabody; Bristol North = Taunton area; Bristol South = New Bedford area | `salemdeeds.com` / `search.tauntondeeds.com` / `masearchsb.com` | Three **bespoke** platforms — a new engine each | ⬜ Low priority |
| Nantucket | Nantucket | *unresolved — no reachable registry domain found* | Unknown | ⬜ Low priority |

**Norfolk County municipalities:** Avon, Bellingham, Braintree, Brookline, Canton, Cohasset, Dedham, Dorchester, Dover, Foxborough, Franklin, Holbrook, Hyde Park, Medfield, Medway, Millis, Milton, Needham, Norfolk, Norwood, Plainville, Quincy, Randolph, Roxbury, Sharon, Stoughton, Walpole, Wellesley, West Roxbury, Westwood, Weymouth, Wrentham

**Barnstable County municipalities:** Barnstable (incl. Centerville, Cotuit, Hyannis, Marstons Mills, Osterville, West Barnstable, etc. — all use code `BARN`), Bourne, Brewster, Chatham, Dennis, Eastham, Falmouth, Harwich, Mashpee, Orleans, Provincetown, Sandwich, Truro, Wellfleet, Yarmouth

**Multi-district counties** (municipality-by-municipality breakdown ships with the plugin at `${CLAUDE_PLUGIN_ROOT}/data/ma-multi-registry-counties.md`): Berkshire (3), Bristol (3), Essex (2), Middlesex (2), Worcester (2). Any county NOT in that file has one registry for the whole county.

**Platform, entry-point URL and WAF status for all 21 districts** — including the three bespoke platforms, the Hampden session quirk, and the tested-and-negative `i2o` Incapsula bypass — are in `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/registry-platform-triage.md`. Read it before adding a registry.

**First run in an undocumented registry (🔷, 🟡 or ⬜):** Do not run unsupervised on a real closing file. **A 🟡 Platform known district is not a supported district** — sharing an engine means the transport is written, not that the district behaves like its siblings. Every wrong-parcel and false-clean trap this workflow guards against was per-instance, not per-platform (a row cap applied before the date sort, a prefix-matching name box, filters that silently suppress rows, an office dropdown read before its postback lands), and each district needs its own town-code table harvested from its own search form. Treat the first run as a documentation run and verify those behaviours before trusting any result. The first run in any new registry is a documentation run — expect to encounter unfamiliar UI, blocked automation, or unexpected behavior. Take notes on search URL, field names, image viewer behavior, and any download quirks, and add them to the Technical Notes section at the bottom of this file before relying on the workflow for that registry.

**Non-Western name order:** For sellers with Chinese, Korean, Vietnamese, or similar names where cultural convention places the surname first, confirm the correct surname. Most MA registries index by legal surname as recorded on the deed. When in doubt, try both orderings.

**Section routing (Recorded vs. Registered/Land Court):** If the user already
knows which section the property is in — from a prior search, the title
commitment, an existing certificate of title, or the seller's own paperwork —
use it, and say so in the report:

- **Registered Land known** — **run the Step 1C Land Court search FIRST**, using the known Certificate of Title # to confirm the right parcel. Do not run the Recorded-first fast path as the primary search — a seller with parcels in both sections can return a wrong-parcel Recorded deed with exit 0 and no warning (Kilbride / 29 Fox Meadow Rd: exit 0 for Lot 26 / 7 Thornbury Lane while the subject was Ctf 174905).
- **Recorded Land known, with Bk/Pg** — pass `--book`/`--page` to the fast path to pin deed selection.
- **Unknown** — default behavior below.

Otherwise, start with the **Recorded** section (~75% of properties). Ask the user if there is any ambiguity about which registry applies.

---

### Step 1B — Script Fast Path (Plymouth, Norfolk, Barnstable, Middlesex South, Suffolk)

**What it is:** A single Python script that handles the entire registry interaction — grantee search, image download, and grantor check — and returns structured JSON. Always try this first. If it succeeds, skip Steps 2–5 and proceed directly to Step 6 with the returned metadata.

**This section states what to do with a run's output.** The story behind each rule (the run that produced it, what used to go wrong, measurements) is in `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/behaviour-history.md`. You do not need that file to run the workflow; open it only when debugging the script or changing a rule.

**The run writes its own JSON to disk.** Every run saves the complete result to **`<output>\<base-name> - result.json`** and reports the path as `result_file`. If the JSON you see in the terminal is truncated — a long grantor check easily overflows the tool output limit, and the tail is where `book`, `page` and `needs_review` live — **Read that file instead of re-running the search.** A re-run refreshes the file; an unsuccessful re-run will not overwrite a successful record, diverting to a timestamped sibling and saying so in the notes.

**Engines:** Norfolk and Barnstable run on a **pure-HTTP engine by default** (no browser). `--engine {auto,http,playwright}` controls this: `auto` (default) uses HTTP and falls back to the old Playwright engine automatically on hard HTTP failure. Plymouth, Middlesex South and Suffolk are browser-driven for the registry work. All five registries run the same inline extraction, report draft and delivery, so a keyed run on ANY supported registry finishes on its own. **No registry still needs the `--deliver-text-file` round trip in a keyed run.** The result JSON's `engine` field reports which engine ran.

**Script:** `${CLAUDE_PLUGIN_ROOT}/scripts/legal_desc_fetch.py`

**Extraction mode.** This user's setting — extraction_mode: `${user_config.extraction_mode}`. Append `--extraction ${user_config.extraction_mode}` to **every invocation below, on every registry** — the flag is honoured everywhere.

- **`claude-code`** (default; no API key needed) — the script does everything except read the deed pages, then names them in a `READ THE DEED PDFs ...` note (Plymouth, Suffolk, Middlesex South: `READ THE DEED PAGE IMAGES ...` — those registries serve page images, not PDFs; the Read tool handles both natively). **Read those pages yourself** with the Read tool to get the legal description, signing date, parties, tenancy and prior-deed reference, then continue at Step 6. `extraction_error` stays null: this is a mode, not a failure. Two things also fall to you: any candidate or grantor hit whose registry abstract carried no address (Read its `sample_file` page-1 PDF to answer which-parcel), and Step 7 delivery — write your transcribed legal description to a UTF-8 `.txt` and re-run the same command with `--deliver-text-file <that path>` (adding nothing else) so the script produces the standard three-form paste-out instead of you assembling it by hand. **When you transcribe by hand, copy the instrument EXACTLY — never correct a typo, an odd mark of punctuation, or archaic spelling.** **And stop where the script stops (the user's rule):** the legal description INCLUDES the premises, rights and encumbrances ("together with", "subject to"), condominium terms, and exceptions ("excepting the land conveyed to ..."); it EXCLUDES the source-of-title reference ("For title, see", "Being the same premises", "Meaning and intending" + the recording reference — record it separately as the source of title) and grantor statements not about the land (homestead, corporate excise tax, c.156D assets, marital status — list each one separately in the report, verbatim). A rights clause after a recital stays; a sentence mixing description and source of title stays whole; a condo unit deed starts at its unit-identifying lines. The record is the record.
- **`api`** — the script calls the Anthropic API and returns the extracted fields; skip the Read step. Requires `ANTHROPIC_API_KEY`; without it the run stops immediately with an actionable error and performs no search.
- **`auto`** — API when the key is present, otherwise `claude-code`.

**What never depends on the mode:** the grantee search and deed selection, the registry-abstract address check (the wrong-parcel guard and auto-retarget), the grantor check with its `needs_review` classification, and the cross-references. A keyless run keeps every one of those safety checks.

**Delivery flags.** This user's settings — copy_to_clipboard: `${user_config.copy_to_clipboard}`, write_docx: `${user_config.write_docx}`. Append `--copy` to every invocation below when copy_to_clipboard is true, and `--docx` when write_docx is true. On success the script then performs Step 7 itself: it writes the three-form legal-description `.txt` (JSON `txt_file`), reflows the paste-ready text (`legal_description_paste_ready`), copies it to the clipboard (`clipboard_copied`), and optionally writes the `.docx` (`docx_file`). All delivery failures are notes, never run errors.

**Client folder and run log (v3.63).** When the user names a client folder for this matter, append `--client-folder "<that folder>"`: the script copies the `.txt`, the `.docx`, the report and the deed pages there (`client_folder` in the JSON). The folder must already exist — the script never creates it and never overwrites a file in it; a `WARNING: the client folder already holds DIFFERENT file(s)` note means compare them by hand. The script also appends the run-log entry itself (`run_log` in the JSON; `--no-run-log` turns it off) — see Step 8.

**If a `${user_config.…}` value below still reads as a literal placeholder** (you see the braces rather than a real path or `true`/`false`), the plugin was loaded without its configuration — normal when it is run from a directory with `claude --plugin-dir`. Do **not** pass the placeholder through to the script: it will refuse the run rather than create a folder with that literal name. Ask the user for the output folder, and treat the unset options as their defaults (`extraction_mode` = `auto`, `copy_to_clipboard` = true, `write_docx` = false, `show_timings` = true).

**Run timings.** This user's setting — show_timings: `${user_config.show_timings}`. Append `--no-timings` to the invocations below when show_timings is false. Timings are recorded in the result JSON either way (`timings.total_seconds`, `timings.stages`, `timings.slowest`); the flag controls only the **Run Timings** table in the report draft. They are measured locally and never transmitted. Use `timings.slowest` when a run feels slow — on a common surname the grantor check legitimately dominates, and the fix is never to lower the pagination caps. A stage labelled `(overlapped with grantor check)` keeps its full `seconds` and carries a `wall_seconds` — the time the run actually waited for it — which is all that is added to `total_seconds`.

#### Invocations

`--base-name` uses the standard file-naming format: `[Address] - [Seller Last Name]`. The script parses the street number, street and town from it. Entity sellers on every registry: full entity name in `--last`, `--first ""`.

**Plymouth County:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/scripts/legal_desc_fetch.py" \
  --registry plymouth \
  --last "DONNELLY" \
  --first "JEANMARIE" \
  --base-name "62 Halyard Way Plymouth - Donnelly" \
  --output "${user_config.output_dir}" \
  --extraction ${user_config.extraction_mode}
```
`--first` should be uppercase with no spaces between compound name parts (e.g., `JEANMARIE`). `--town` is optional: the script auto-detects the town from the last word of the address portion of `--base-name`. Pass `--town` explicitly only if the auto-detected value would be wrong (e.g., the last address word is a unit or building suffix rather than a town name). Apostrophes in a street name and rear-lot numbers like `155R` are handled.

**Barnstable County** and **Norfolk County** (same engine; `--registry barnstable` or `--registry norfolk`):
```bash
python "${CLAUDE_PLUGIN_ROOT}/scripts/legal_desc_fetch.py" \
  --registry norfolk \
  --last "SARNO" \
  --first "ROSA" \
  --base-name "11 Halverson Drive Braintree - Sarno" \
  --output "${user_config.output_dir}"
```
`--town` is optional: auto-detected from `--base-name` and resolved to the registry's town code. Pass `--town` explicitly only if the auto-detected value would be wrong; you may pass a town name or a registry code. An unrecognised town falls back to all towns (Norfolk) or `BARN` (Barnstable) with a NOTE in the output. `--first` is passed as-is.

**Middlesex South:**
```bash
python "${CLAUDE_PLUGIN_ROOT}/scripts/legal_desc_fetch.py" \
  --registry middlesex-south \
  --last "TREVISAN" \
  --first "CLAUDIA" \
  --base-name "55 Verona Street Medford - Trevisan" \
  --output "${user_config.output_dir}"
```
- `--first` is passed as-is (separate first-name field — no Plymouth-style concatenation).
- No `--town` needed or used: the Middlesex South grid has **no Town column**. The street number/name auto-parsed from `--base-name` stands in for town when disambiguating multi-property sellers.
- **A visible Chrome window opens during the run** (the site blocks headless browsers). Don't interact with the window while the run is in progress.
- Registered Land (Land Court) is NOT searched — on `deed_not_found`, check Middlesex South Registered Land manually before concluding no deed exists. This registry is Recorded Land only, so the Land Court stamp/certificate rules below never apply here.

**Suffolk County:** `--registry suffolk`, same arguments as Middlesex South (a visible Chrome window opens here too). It searches **Registered Land (Land Court) as well as Recorded Land** and selects across the combined candidates. It applies **no town filter and no date window**. It cites Land Court instruments by Document No. + Certificate of Title, never Book/Page. It falls back automatically to an **address (Property) search in both offices** when the name search finds no conveyance on the subject street; `--force-address-search` skips the name pass entirely. An address hit carries no party name, so it is reported as NOT name-verified and the grantee must be confirmed on the deed image.

#### Optional flags

- **`--book N --page P` — pin a known deed.** When the vesting deed's Book/Page is already known (a title commitment, a prior run, or a Bk/Pg recited on a municipal lien certificate), pass both. Norfolk/Barnstable Land Court: `--book <document number>`. On Plymouth the pin opens the instrument by Book Search and skips the name search entirely (`pinned_by_book_page: true`); both flags are required together, and Registered Land is not pinnable this way on Plymouth. **A pin names the instrument; it does not prove it is the right one**, so three checks still run and each can warn: **`WARNING (pinned): the seller ... is NOT named as a grantee`** (the pin is the wrong instrument, or title is held under a trust/entity/former name — resolve it before relying on the deed); **`WARNING (pinned): the index address ... does not name`** the subject street (or a town mismatch); and the usual conveyance-type guard (`selected_row_is_not_a_deed`) plus the recording-stamp and address checks. A Bk/Pg with no instrument returns **`deed_not_found`, exit 2** — check the citation and whether the parcel is Registered Land, which has no Book/Page.
- **`--verify-grantor-hit BOOK/PAGE`** (Land Court on Norfolk/Barnstable: the document number) — fully downloads and extracts ONE grantor hit into **`grantor_hit_verification`** (`status`: `downloaded` / `download_incomplete` / `download_failed` / `not_found` / `not_performed`, all pages, the full extraction, `stamp_check`). Use it to confirm a suspected deed-out in one invocation; combine with `--book/--page` to keep the main deed selection pinned. The hit must appear in the grantor check's own results; if it doesn't, a note lists the hits that were found. Norfolk, Barnstable and Plymouth only (Plymouth needs BOOK/PAGE). The notes classify the verified hit against the subject: **`CRITICAL: verified grantor hit ... is at the SUBJECT property`** for a conveyance, a `NOTE` for a non-conveyance at the subject (a mortgage is not a deed-out), a possible-subject WARNING when only the street name matches, and **`WARNING ... no property address could be extracted — the parcel is UNVERIFIED, not a different parcel`**. A stamp that does not name the hit voids the verification with a WARNING.
- **`--office {auto,recorded,registered}`** (Norfolk, Barnstable, Suffolk) — pins the index when you already know the section.
- **`--force-address-search --street-number N --street NAME`** (Plymouth, Suffolk) — skip the name search and go straight to the address index. Required for municipality sellers (see the Plymouth notes below).
- **`--lien-sweep`** — also run the all-years, lien-type search for each owner (tax liens, executions, attachments, bankruptcies against the person). Off by default; when it does not run, the notes say so. Sweep hits are labelled `| via: … (lien sweep, all years)`. A capped sweep is reported as `grantor_check.lien_sweep_truncated`, tracked **separately from `incomplete_searches`** on purpose, because it asks a narrower question than the deed-out check and must not flip a clean report to CRITICAL.
- **`--model-main` / `--model-parties`** (or `MA_REGISTRY_MODEL_MAIN`) — override the extraction models; `--model-parties none` disables the parties cross-check call. Leave them alone unless asked.
- **`--deliver-text-file <path>`** — delivery only, for a `claude-code` run. It reads the run's own `result.json`, applies your transcribed text, and writes the three paste forms; it does not re-run the search (`delivery_only_reentry: true`). If you actually need fresh registry data, re-run without the flag.

#### Exit codes and fallback behavior

| Exit code | Meaning | Action |
|---|---|---|
| `0` | Success — deed found and files downloaded | Use JSON output; run the address match check below before proceeding to Step 6 |
| `2` | Deed not found in Recorded Land | Run Step 1C (Land Court check) before falling back to manual Steps 2–5 |
| `1` + status `registry_unavailable` | Registry offline (nightly backup / maintenance page), hard-down (connection refused), or answering with its BUSY page on every retry — Norfolk & Barnstable | **STOP — do not fall back to anything.** See "Registry maintenance window" below |
| `1` + status `blocked_by_captcha` | **The registry is showing a CAPTCHA ("Confirm You Are Not A Robot").** `captcha_stage` says when: `before_deed_found` (nothing searched) or `after_deed_found` (deed read, ownership / deed-out check NOT finished) — Norfolk & Barnstable | **STOP — do not fall back to anything, and do not offer to retry on a timer.** See "CAPTCHA (`blocked_by_captcha`)" below |
| `1` + status `error` with `registry_refused: true` | **The registry refused the search and said why** (`REGISTRY REFUSED THE SEARCH` note quotes it), or the script refused to send a start date in the future or before 1793 — almost always a misread date — Norfolk & Barnstable | **Do not re-run as is and do not fall back.** Tell the user the registry's reason; check the acquisition date the run used. Not deed-not-found, not a busy registry |
| `1` (any other status) | Error (script failure, selector mismatch, etc.) | Check the JSON `status` field first, then fall back to manual Steps 2–5; if those also find no deed, run Step 1C |

**CAPTCHA (`blocked_by_captcha`) — stop, and tell the user plainly.** The registry is showing a "Confirm You Are Not A Robot" CAPTCHA, and the plugin is designed to stop at a CAPTCHA and not proceed; never try to get past it. **This is not a maintenance window, not a busy registry and not a search result** — do not describe it as any of those. When you see this status:

1. **Lead with the script's `SEARCH BLOCKED` note, verbatim** (it is `notes[0]`). Its point is that the search was blocked — not that it ran and found nothing, and not that it returned an inconclusive result.
2. **`captcha_stage: before_deed_found`** — no search was performed and nothing is returned. Do not report a deed, a legal description, or "no deed found".
3. **`captcha_stage: after_deed_found`** — the deed was read before the CAPTCHA appeared, but the ownership / deed-out check did not finish. The report draft carries a **SEARCH BLOCKED BY A CAPTCHA — TITLE NOT VERIFIED** banner and no paste-ready `.txt` or clipboard copy is produced. Say that title is NOT verified; never present the legal description as a finished result.
4. **Do not offer to poll or retry on a timer**, and do not run Step 1C, manual Steps 2–5, or the Barnstable fallback URL — every path hits the same CAPTCHA.
5. **The run is logged by the script (Step 8)** with the issue `"blocked by CAPTCHA — run stopped"`.

**Registry maintenance window (`registry_unavailable`) — stop, don't fall back:** The ALIS registries go offline during a nightly backup window and serve a tiny HTTP 200 maintenance page in place of every page — search results, Land Court, image lists, PDFs. The same status covers a **hard-down registry** (connection refused) and the registry's **BUSY page** (`REGISTRY BUSY` note — **wait a few minutes and re-run; conclude nothing**), because the handling is identical: retry later, conclude nothing. When you see this status:

1. **Stop the search entirely.** Do NOT run the Step 1C Land Court check, manual Steps 2–5, or the Barnstable fallback URL — every path hits the same maintenance page, and the dangerous outcome is a plausible-looking "no deed found for the named seller" conclusion on a real closing file. Never report "no deed found" from a run that saw this status.
2. **Tell the user and let them choose:** defer (rerun the skill when the registry is back — morning ET is the reliable answer), or poll — re-run the script every ~10–15 minutes, capped at ~3 attempts, then give up and defer. Never poll silently past the cap.
3. **The run is still logged (Step 8)** with `deed_found: null`. Over time these entries map each registry's actual backup window.
4. **Timing:** MA registry nightly backups fall somewhere in the ~11 PM–6 AM ET band. Runs started late evening should expect this status.

**Fallback for Barnstable (Steps 2–5):** Navigate directly to the grantee search results URL rather than filling the form:
```
https://search.barnstabledeeds.org/ALIS/WW400R.HTM?W9SNM=[LAST]&W9GNM=[FIRST]&W9IXTP=E&W9ABR=*ALL&W9TOWN=[TOWN]&W9INQ=AY&W9FDTA=&W9TDTA=&AYVAL=%2B1742&CYVAL=2015&WSHTNM=WW401R00&WSIQTP=LR01LP&WSKYCD=N&WSWVER=2
```

#### Reading a run — the rules that apply on every registry

**Three rules sit under everything below.** (1) **Missing information is never a negative answer:** a hit or candidate with no address is parcel-unknown or UNVERIFIED, never "a different parcel"; a search that errored, capped or was blocked did not run, and is never "nothing indexed"; a set that answers a different question is not an empty set. (2) **Never report clean title from an incomplete check.** (3) **The record is the record:** the page image and its recording stamp are authoritative over any index cell. Every `CRITICAL` and `WARNING` note in `notes` says what it found and what to do; read all of them before writing anything.

**Stop conditions.** When any of these is set, stop and resolve it before extracting or reporting a legal description:

- **`selected_row_is_not_a_deed: true`** — the finally-selected instrument is NOT a conveyance deed (e.g. an ASSIGNMENT or MORTGAGE), or its type is UNRECOGNISED. **STOP: do not extract a legal description and do not report the instrument as the vesting deed.** Check Registered Land (Land Court) and check for a misindexed grantee name. The two cases are worded differently — `"is a 'MORTGAGE', NOT a conveyance deed"` vs `"has an UNRECOGNISED type '...' — the script cannot confirm it is a conveyance deed"` — because they call for different follow-up: the first means look elsewhere, the second means read the instrument. **Honor it — do not extract a legal description from a flagged instrument.**
- **`results_truncated_at_cap: true`** (Plymouth, Suffolk) — the registry truncated the search at its **1000-row server-side cap**, and **the cap is applied BEFORE the Rec Date sort**, so the rows the script read are *not* the most recent ones and any newer instrument — including the vesting deed — never reached the browser. **Treat the run as UNVERIFIED regardless of the exit code: do not report a deed selected from that result set.** The script still returns exit 0 and still populates `book`/`page`, so this flag is the only thing standing between you and a plausible wrong-parcel deed. The flag is sticky — it stays `true` even if a later address-search retry ran clean. **`results_truncated_at_cap: true` means the rows you were given are a partial set.**
- **`selected_row_town_mismatch: true`** (Plymouth) — the finally-selected instrument is indexed to a **different known Plymouth County town** than the subject. **STOP: it is probably another parcel — a same-numbered address in another town.** Do not extract a legal description from it until the deed itself shows the subject town. A town code the script does not recognise does NOT set the flag — it gets a `NOTE` that the town could not be checked, because an unknown code is a dictionary gap, not evidence of another town.
- **`CRITICAL: this seller has conveyance rows in BOTH Recorded Land and Registered Land`** (Norfolk, Barnstable) — selection is automatic across both sections, but that is the classic wrong-parcel trap, so confirm the selected deed's address or certificate against the subject property. `result["land_court"]` is set from the SELECTED ROW.
- **`CRITICAL (v3.46 Land Court tripwire)`** naming a `Doc`/`Ctf` at the subject address (Norfolk; `land_court_tripwire` in the JSON) — stop and confirm the section before reporting anything; re-run with `--office registered` if the parcel is Land Court. **A clean tripwire SUPPORTS a Recorded Land selection; it never proves one, and `checked: false` means the question was not asked at all** (skipped for an entity seller with no street, for a `--book`/`--page` pin, and when the selected deed is already Land Court). Address coverage is reliable only from 2003, the query is restricted to the deed group, and a truncated result is reported as truncated.
- **`WARNING: the recording stamp ... does NOT name the selected ...`** — the viewer served a different instrument — stop. `"Recording stamp verified: ..."` means the images name the selected instrument. **`NOTE: a recording stamp was read ... but it could NOT be checked`** means the check did not run (an older paper filing with no cover sheet, or no identifier on both sides). **That is an unchecked box, not a clean check** — confirm the images against the index row yourself. On Registered Land the stamp is checked against the Document No., not Book/Page. **Always sanity-check the reported Book/Page against the deed image stamp** — the image margin/stamp is authoritative.
- **`"ADDRESS MISMATCH: ..."`** or **`"WARNING: ... names the subject STREET but the number could not be confirmed"`** — the extracted deed address does not confirm the subject. On Norfolk/Barnstable the script auto-retargets where it can (below); on Plymouth, Middlesex South and Suffolk there is no auto-retarget, so a mismatch means confirm the parcel by hand.

**Wrong-parcel guard (Norfolk, Barnstable).** When the grantee search yields more than one distinct conveyance instrument, the JSON includes `multiple_deed_candidates` — every candidate's index metadata plus, where the registry abstract gave no address, a page-1 sample (`sample_file`, `sample_extraction`). The script selects the most recently recorded deed, verifies that pick's address against the street parsed from `--base-name`, and fixes a mismatch itself: `auto_retargeted: true` and an `"AUTO-RETARGETED ..."` note. An `"Address verified: ..."` note means the pick already matched. When several candidates match the subject address they are the same parcel's chain and the most recently recorded match is selected (`"ADDRESS MATCH xN"`); a candidate whose grantor and grantee are the same party gets a re-vesting-deed note. **A manual `--book NNNNN --page NNN` (Recorded Land) or `--book <doc number>` (Land Court) re-run is only needed when the notes say zero candidates matched, multiple matched with missing/tied dates, the retarget download failed, no street parsed from the base name, or a candidate remains UNVERIFIED** — in those cases pick via the `sample_extraction` addresses.

- **A null sample address is missing information, not a non-match.** A candidate with no sampled address is deep-sampled (first 4 pages); if it *still* has no address it is flagged `WARNING`/`CRITICAL` (`"could NOT be address-verified ... NOT ruled out"` — CRITICAL when it is recorded later than the selected deed and could supersede it) — **on that CRITICAL, verify the named candidate with `--book/--page` before reporting anything.**
- **The registry abstract** supplies the address without the API, so the wrong-parcel guard runs in every extraction mode. **Read `deed_property_address_abstract` and `abstract.addresses`** alongside `deed_property_address_pdf`; when both exist they should agree, and a disagreement emits a `WARNING` that must not pass silently because one of the two matched. An absent `Addr:` means UNVERIFIED, never "a different parcel"; a placeholder (`N/A`, `NONE`, `SEE RECORD`) is NOT an address; multi-parcel deeds list several addresses and any may be the subject; a street name with no number is the "possible subject" tier. `deed_property_address` (the index Description cell, often `"SEE RECORD"` or `"LOT N"`) is low-signal — use it as a secondary address check, not primary.
- **On Registered Land the Certificate of Title number is an EXACT parcel key, and it outranks every address.** A grantor hit whose `Ctf#` equals the selected deed's `Ctf#` is tagged **SUBJECT PROPERTY**; a *different* certificate is positive evidence of a different parcel; a **missing** certificate on either side asserts nothing and falls through to the address/town logic. Trust the `Ctf#` on each hit line over the `Addr:` field, and treat a subject-certificate hit as at the subject parcel even when its address is absent or reads `N/A`.

**Address match check (required before proceeding to Step 6):** confirm that the address in the granting clause or left-margin notation matches the expected property address — on a keyed run, from the `"Address verified"` / `"AUTO-RETARGETED"` / `"ADDRESS MISMATCH"` note and `deed_property_address_pdf`; otherwise by reading the deed. If they do not match — or if the deed is clearly for a different parcel (different lot number, different street, etc.) — **run Step 1C before producing any output.** Do not proceed to Step 6 with a mismatched deed.

**Extraction results.** On a keyed run the JSON carries `legal_description` (verbatim), `signing_date`, `grantors_full`/`grantees_full` (full names + capacity), `tenancy`, `prior_deed_reference` (the recited source of title, verbatim — reported as "Source of Title", NOT part of the legal description), `grantor_statements` (each homestead / corporate-excise-tax / c.156D / marital-status / other statement, verbatim — note them for the client file), `title_flags`, `deed_property_address_pdf`, `recording_stamp`, and `consideration`/`document_number`/`certificate_of_title` fills. **On success, skip the Read step entirely** — verify `recording_stamp` matches the selected Bk/Pg and `deed_property_address_pdf` matches the subject property, then go to Step 6.

- If `extraction_error` is set (missing key, API failure), fall back to Reading the PDFs or page images. **`extraction_unavailable`** means the API failed in a way that will recur (no credit, bad key, revoked model access — a present key is not a usable key), so the run stopped calling it: **read the named PDFs — the notes name every one that went unextracted, including candidate and grantor-hit samples; the run's safety output (wrong-parcel guard, auto-retarget, grantor check, classification) is unaffected, exactly as in `claude-code` mode.**
- **`WARNING (v3.56 parties cross-check)`** means two readings of the grantee names differ: **confirm them on the deed image before relying on who must sign.**
- **Page-image resolution** (Plymouth, Suffolk, Middlesex South): each `"Page N saved (...)"` note carries the capture method; `hires_src_download` is the 2000 px render. **A `WARNING: ... page image(s) were saved at the viewer's DEFAULT (thumbnail ...) resolution` note means the saved pages may not be legible enough to audit the transcription** — open the instrument in the registry viewer to verify before relying on the text.
- **The Certificate of Title is authoritative only from the cover sheet or the detail panel — never from a certificate recited in the deed.** A certificate recited in the body or the property description is the certificate the land is **DESCRIBED on**; the one to cite is the certificate this deed is **noted on**. The run says which source it used; act on **`WARNING: certificate disagreement`** (panel and cover sheet name different certificates) and **`WARNING: Certificate of Title NNNNN came from the deed text alone`** (**do NOT cite it until confirmed on the images**).

#### Reading the grantor check

**Read `grantor_check.needs_review` first**, then `grantor_check.searches`, then the tagged full list if anything looks off.

- **`grantor_check.needs_review`** — the short set of grantor hits that actually need judgment. A hit is here when it is at (or cannot be excluded from) the subject parcel, **or** when it is a conveyance-type instrument recorded on/after the acquisition date **that could not be positively located at another parcel**. `grantor_check.deeds` still contains every hit — nothing is dropped — ordered most-relevant first with a parcel tag on each line: `SUBJECT PROPERTY`, `possible subject — ...`, `parcel unknown (no address indexed) — subject town`, `other street, subject town`, `other parcel`, `other town, no address indexed`, plus `| pre-acquisition`. A hit is held back from review **only on a TOWN mismatch, and only when a town was actually indexed.** **Same-town rows are never demoted**, and a row with **no address and no town is never demoted** — that is missing information, not evidence of a different parcel. **A row with no indexed address is never treated as a different parcel on that basis alone.** The index `Desc` cell can only *escalate* a hit to possible-subject, never dismiss one. Plymouth's placeholder town codes (`SEEBK`, `NONE`) read as *no town*.
- **Nothing is hidden.** Demoted rows stay in `grantor_check.deeds` with their parcel tag and are counted in **`summary.demoted_located_elsewhere`**. Treat a small `needs_review` as trustworthy only alongside `grantor_check.searches` (which names the searches behind it).
- **`grantor_check.summary`** — counts by parcel tier. `null` when classification was skipped (no street parsed from `--base-name`, e.g. an entity seller) — in that case `needs_review` contains every hit and a note says so. **Middlesex South and Suffolk have no classification:** every hit arrives unclassified and unordered — the parcel and stranger questions are yours, and the seller/co-owner searches prefix-match, so same-name strangers appear even in named-seller hits. Middlesex South has no Reverse Party column, so the counterparty is blank in every hit; assess by type/date/street, and open the deed image or detail panel for the grantee of any DEED-type hit.
- **`grantor_check.searches`** — one entry per search actually run: `{name, rows_returned, rows_new, status}`. **This is the evidence behind a "clean" verdict, and you need it before writing one.** Hits are de-duplicated across search names and tagged with the *first* search that found them, so a co-owner's pass can leave no trace in the hit list at all. Read the three outcomes literally:
  - `rows_returned > 0, rows_new: 0` — the name **was** searched; every row was already found under an earlier name. Clean for that name.
  - `rows_returned: 0` — searched, nothing indexed under that name.
  - `status` starting `ERROR` — the search **did not run**. That name is an OPEN question; never report it as clean. It also appears in `incomplete_searches`.

  If a co-owner you expect to see is absent from this list entirely, the name was never derived — say so in the report rather than implying it was checked. On Suffolk, the seller's own entry reads `"ok (from combined name search)"` per office: **that is a search that ran, not one that was skipped.**
- **`grantor_check.incomplete_searches`** — a search that capped, errored, or was answered by a busy, blank-named or stale result. The notes say **`"grantor check is INCOMPLETE"`** and a zero-hit check renders as **CRITICAL — Grantor check INCOMPLETE** in the report instead of "Clean" — **never report clean title from an incomplete check; finish the capped search manually first** (a town-scoped search, or narrower name variants) or re-run. A capped county-wide search is retried by the script scoped to the subject town and then to the deed group (`grantor_check.deed_group_retries`); a complete deed-group pass resolves the cap for a broad surname-only search, but for a **full-name** search it closes only the DEED-OUT question: the pair stays in `incomplete_searches` because that party's mortgages/homesteads/liens may still be truncated, and the note says exactly that. On Plymouth, Middlesex South and Suffolk a `status` of **`ERROR — RuntimeError: the registry returned neither a new results grid nor its '0 hits' message`**, or **`... the grid shows N GRANTEE-side row(s) ... for a grantor search`**, or the Suffolk office status **`no_response`** / **`capped`** (`"limited to the first 1,000 records"`), all mean that name was NOT searched: the run is INCOMPLETE, re-run it. **Never report clean title from a capped search.** `"Search criteria resulted in 0 hits"` is the one case where zero rows really does mean zero.
- **`name_clipped`** (Norfolk, Barnstable) — a name longer than the registry's field was clipped; a clipped search is *wider*, not narrower — **no hit is lost, but same-prefix strangers may appear, so verify the party name on any hit**.
- **`grantor_check.search_window`** — grantor searches are windowed server-side from the acquisition date less a 7-day lookback. An unknown acquisition date disables the window (all years). Liens against the person from before the window are out of scope unless `--lien-sweep` was passed.

**Instrument classification is THREE-WAY** — every classified hit carries `classification.instrument_class`: `conveyance` | `non_conveyance` | `unknown`:

- `conveyance` at the subject parcel, post-acquisition → the **CRITICAL deed-out** note (`"CRITICAL: grantor hit ... conveys the SUBJECT property"` / `"... is a conveyance-type instrument at the SUBJECT property"`). This is the finding the whole check exists for: stop and verify it (`--verify-grantor-hit`), and report it.
- `non_conveyance` at the subject parcel → the **encumbrance** note (a Homestead is not a deed-out). If the type is a **TAKING**, the note adds that a taking *can divest title* (tax taking / eminent domain) — do not treat it as a mere encumbrance like a mortgage or homestead.
- `unknown` → **`WARNING: … has UNRECOGNISED type '<TYPE>' at the SUBJECT property — not classified`** (or `... NOT reported as a deed-out`). The script does not know this type and says so instead of guessing. **Read the named instrument and decide yourself.** Unknown hits stay in `needs_review` and are never dropped. `unknown` means *unclassified*, not *harmless* and not *dangerous*. An `ORDER` can be a wetlands Order of Conditions that runs with the land, or a court order that changes title.
- A sampled hit whose address could not be extracted emits `"WARNING: grantor hit ... UNVERIFIED"` — never treat that as a different parcel; re-run with the suggested `--verify-grantor-hit` to read the full instrument. `"POSSIBLE SUBJECT PROPERTY"` is never dismissed as a different parcel (treat it as a likely deed-out until verified). On Norfolk/Barnstable at most 5 conveyance-type hits with no abstract address get a page-1 sample (`grantor_check.samples`); a `sampling capped` or `not sampled` note names the rest, and an unsampled hit is unverified, not cleared. Pre-acquisition conveyance hits are not sampled (they can't convey the subject away; still listed in `grantor_check.deeds`).

**Ownership can change with NO deed.** A **death certificate** vests a survivor by operation of law; a **trustee certificate**, appointment or resignation changes who signs; a **taking** or **decree** can divest or vest; a **Certificate of Entry** starts a foreclosure by entry. These get an **`OWNERSHIP-RELEVANT`** note (`... could NOT be located` when the hit cannot be placed at any parcel). Read that instrument before deciding who must sign. On ALIS Land Court the real nature of a generically typed document (`CERTIFICATE`, `AFFIDAVIT`, `DOCUMENT`) is in the `Desc` cell. The report's **Record Owner / Required Signers** block (v3.63) collects these leads, but it is a summary of what the run found, not a clearance.

**How to read the kinds of hit — this is where a false flag gets made:**
- `via: <LAST>, <FIRST>` — **the seller.** These are her instruments; her own mortgages, homesteads, and liens come through here (they are *not* type-filtered). For an **entity** seller the name-only pass IS the seller and its hits are kept regardless of type. **Standing limitation:** neither pass reaches a **misspelled entity name** in the index — that is the address search's job.
- `via: <LAST>, <FIRST> (co-owner from deed)` / `(co-owner from abstract)` / `(co-owner from detail panel)` — **a co-owner named on the vesting deed itself** (the three labels differ only in where the name was read). Their subsequent instruments affect this parcel's title exactly like the named seller's (a co-owner can convey or encumber their interest alone); assess them the same way, not as strangers.
- `via: <LAST>, <FIRST> (prior co-owner from abstract)` — **a co-owner the vesting deed REMOVED** (named on its grantor side, often under a variant or maiden surname). Only emitted when the deed is a partial self-conveyance, so this is not the arm's-length seller. Their post-acquisition instruments still matter: an encumbrance they signed while on title runs with the parcel, and a conveyance by them before the removal deed is a genuine title question.
- `via: <LAST>, <I>* (deed-out net, deed group)` — **the deed-out net.** Surname + first INITIAL, restricted to the deed group, run for EVERY known owner, to catch a conveyance indexed under an initial or a misspelled first name. Its hits **may be same-surname strangers** — verify the grantor's first name before flagging one. **What it does NOT rescue: a misspelled SURNAME** (use the address search) or an unknown same-surname co-owner with a different initial.
- `via: <LAST> (surname only — FALLBACK: ...)` — the **full** surname-only pass, fired **only** when no owner first name was available. Read it like the net above, but expect more strangers.
- `via: ... (surname only)` — **a deed-out safety net, nothing else.** These are conveyance types only, but they **may still be same-surname strangers** — verify the grantor's first name and the property description before flagging one. **Never report a surname-only row as the seller's own encumbrance.**

The parcel tag on every hit line answers the which-parcel question and `needs_review` collects the rows that need judgment. The stranger-vs-seller checks above remain yours for `parcel unknown` rows and wherever a name, not a parcel, is the question: Claude must still assess each hit by grantor name, date, and property description.

**Cross-references.** The top-level **`cross_references`** list (and Plymouth / Middlesex South / Suffolk `detail_references`) is the registry's own index of instruments that reference the deed. Each entry is `{kind, instrument, book, page, doc_number, certificate, date, direction, source, raw}`. **`direction` is the part to act on:** `later` = a subsequent instrument references this deed, `earlier` = this deed's prior deed or Land Court parent certificate, `related` = lateral. **`discharge` means a MORTGAGE discharge only**; a release of a UCC, tax lien, lis pendens, attachment or execution is `release`, and a Partial Release is `partial_release` — a lead on the mortgage, never a full discharge. A line that will not parse is still returned with `raw` set. Surface the list in the report and hand it to the discharge workflow. **When `detail_references_complete` is `false`, a `WARNING ... the cross-reference list is INCOMPLETE` note says how many were read — never treat a reference missing from a short list as proof the instrument does not exist.**

**Scope discipline.** This workflow answers exactly three questions: (1) the legal description from the latest deed *to the named seller*, (2) that the seller is the latest grantee / current owner of record, (3) that the seller has not deeded the property out as grantor. Discharges are **not** verified here — do not present the seller's pre-acquisition mortgages/liens as cleared or as flags; report them as out of scope for this workflow, to be resolved by a full title rundown. This applies equally to `cross_references`: a discharge-type entry is a registry index cross-ref, i.e. a LEAD — NOT proof a mortgage was discharged — and reporting it as a discharged mortgage would be exactly the overreach this rule exists to prevent.

#### Registry-specific notes that change what you report

**Plymouth.**

- `deed_property_address` is the street + town as indexed in the results grid; use it to confirm the correct property was selected. `found_via_address_search: true` means the deed was located via the property address search (primary, or an automatic town- or street-mismatch retry). `found_via_compound_surname: true` means it was found by a surname-only retry for a hyphenated name: confirm the selected grantee's surname is the full hyphenated name and that the first name matches. Supplying only the **trailing** part of a hyphenated surname cannot be found via the name index — and may silently match an *unrelated* person with that exact name — so if unsure which part is the leading surname, confirm the full surname or run an address search.
- Selection notes to read: `"WARNING: no name-search result matched town '...'"` and `"WARNING: name-search selected row street '...' does not match expected street '...'"` (the seller owns several properties; an address-search retry was triggered — the `"Address search (... retry): selected ..."` note says which deed it chose); `"WARNING: town filter matched 0 of N name-search row(s), and town code(s) [...] are unknown to the script — probably a DICTIONARY GAP"` (add the code to `_PLYMOUTH_TOWN_ABBREVS` if it is the subject town); `"NOTE: town abbreviation '...' not yet in _PLYMOUTH_TOWN_ABBREVS"` (single result, unknown abbreviation, accepted without retry; add the entry to the dict); and the scoping notes `"WARNING: <label>: no row is indexed to town '...', but N row(s) at this address are ALSO in the seller's own grantee search"` / `"... using the N row(s) with NO town indexed ... UNVERIFIED"` / `"CRITICAL: <label>: EVERY row is indexed to a town other than '...'"`.
- **The street guard needs a street number in `--base-name`.** It is only active when a street name parses from `--base-name` — entity/trust sellers and unnumbered parcels get no street check, so confirm the parcel on the deed.
- **When the seller is a municipality, city, town, housing authority, or any other high-volume party, do not trust the name-search path at all.** Note also that a town is typically indexed under **both** orderings (`TOWN OF HINGHAM` *and* `HINGHAM TOWN OF`); neither form alone is sufficient. Go straight to `--force-address-search --street-number N --street NAME`. If the address index yields no DEED row (Plymouth's address index only covers recently e-indexed instruments, so a pre-2000s chain often has none), **trace from the prior record owner instead**: an MLC, tax lien, or 6(d) certificate recorded at the address names the then-owner and usually cites the prior deed Bk/Pg on its face — run *that* party as the search name and read its grantor check. Then check Plymouth Registered Land (Land Court), which the fast path does not search.
- A vesting deed absent from *both* the name and the address index usually means Registered Land or a misindexed grantee name.
- **Image identity.** A good run carries the note **`Detail panel confirmed as the selected instrument (... match: Doc # N, Book/Page B/P)`**; if that note is absent, the instrument was not confirmed. **`The detail panel opened for a DIFFERENT instrument than the one selected ... No images were downloaded`** is an error (re-run, and pin with `--book/--page` if it repeats); **`... the image is not available online. Nothing was saved.`** or **`the viewer served a page that is BYTE-IDENTICAL to a page of the vesting deed`** on a verify means the hit was NOT verified: say so, and read the instrument in the registry viewer by hand; **`WARNING: the detail panel's Doc #/Book/Page header could not be read`** means the instrument was not confirmed before download, so the recording-stamp check is the only identity check left: do not skip it; **`WARNING: page N is BYTE-IDENTICAL to page M`** means the registry served one page twice and a page may be missing. None of these is a clean result. Middlesex South and Suffolk have the same panel check.
- When extending the lien-sweep document types, pair every concept across both of Plymouth's document-type code ranges (`100xxx` terse codes and `301xxx` spelled-out names) and check a live name known to have the instrument type: a sweep that quietly misses the thing it exists to find is worse than no sweep.

**Norfolk and Barnstable.**

- `grantors`, `grantees` come from the results table; a grantee name may carry `(&H)`, `(&W)`, `(&O)`, `(TR &AL)` suffixes indicating joint ownership or a trustee with additional parties — flag for closing and read the deed for full party detail.
- `land_court` is true if the deed was found in Land Court rather than Recorded Land. The Land Court abstract carries `Ctf#` (non-numeric values such as "See parent list" are left null) and `Parent doc:` / `Related doc:` cross-refs.
- On the Playwright fallback engine `document_number` and `consideration` are `null` (extract from the PDFs via the Read tool), `--book`, `--page` and `--verify-grantor-hit` are refused, and **Land Court is not reached when Recorded Land returns rows** — run Step 1C.
- If the script cannot download any PDFs, the JSON adds `image_list_url` and `all_pdf_hrefs_on_image_list` so you can fetch the PDFs directly without re-navigating from the search results.

**Middlesex South.** `document_number`, `consideration` and page count come from the detail panel. **Caveats for pre-computerization records (~pre-1986):** consideration is often blank (read the excise stamp on the deed image instead) and Doc # may be a synthetic index number — cite Bk/Pg, not Doc #, for old records. `deed_property_address` is the grid's Street # cell (street only; no town).

---

### Step 1C — Land Court Check (Norfolk & Barnstable)

**When to run:**
0. **Registry Profile says `"section": "registered"`** (see Step 1 profile check) → run FIRST as the primary search, before any Recorded Land fast path; verify the result against the stored Certificate of Title #
1. **Fast path exit 2** — no deed found in Recorded Land → run immediately before trying manual Steps 2–5
2. **Fast path exit 0, address mismatch** — deed PDFs read in Step 6 preparation show a different street address than the expected property address → run before producing any output
3. **Fast path exit 1 + manual Steps 2–5 also find no deed** → run as a last check

**Why this is needed:** The Playwright fast path searches Recorded Land only. Roughly 10–20% of Massachusetts properties are Registered Land (Land Court). When a seller owns both a recorded and a registered parcel in the same town, a grantee name search will return the recorded parcel — successfully, with exit 0 — while the registered parcel goes undetected. The address mismatch in the deed PDF is the only signal. (Reference: Kilbride / 29 Fox Meadow Road, Norfolk County, 2026-06-02 — script returned exit 0 for Lot 26 / 7 Thornbury Lane; the correct property was Land Court Ctf 174905.)

**Norfolk County — Land Court grantee search (navigate directly to this URL):**
```
https://www.norfolkresearch.org/ALIS/WW400R.HTM?W9SN8=[LAST]&W9GN8=[FIRST]&W9IXTP=E&W9ABR=*ALL&W9TOWN=[TOWN_CODE]&W9FDTA=&W9TDTA=&WSHTNM=WW401L00&WSIQTP=LC01LP&WSKYCD=N&WSWVER=2
```
Use the same town code as the Recorded Land search (e.g., `COHS`). If no results, retry with `W9TOWN=*ALL`.

**Barnstable County — Land Court grantee search:**
```
https://search.barnstabledeeds.org/ALIS/WW400R.HTM?W9SN8=[LAST]&W9GN8=[FIRST]&W9IXTP=E&W9ABR=*ALL&W9TOWN=[TOWN_CODE]&W9FDTA=&W9TDTA=&WSHTNM=WW401L00&WSIQTP=LC01LP&WSKYCD=N&WSWVER=2
```

**Reading Land Court results:**
- Results grid shows: Certificate #, Town, Date Recvd, Document Type, Document Desc, Doc #
- Click the **ABS** icon on the most recent DEED row — the abstract shows the full street address, grantor/grantee names, and consideration
- Confirm the abstract address matches the expected property address before proceeding
- If it matches, click **View/Prt** to open the Document Image List

**Downloading PDFs:**
- Get PDF hrefs from the Document Image List via JavaScript (same fetch-download approach as Recorded Land — see Norfolk technical notes)
- Land Court PDF prefix varies by recording batch (`DM5N`, `D05D`, etc.) — always read actual href values from the page; do not hardcode
- Use the Read tool on downloaded PDFs to extract the legal description, which appears in full on page 1

**If no deed found in Land Court either:** Confirm the property is truly Recorded Land and proceed with manual Steps 2–5 for the Recorded Land index.

**After a confirmed Land Court deed:** Proceed to Step 6 with these metadata values:
- Section = `Registered Land`
- Book/Page = N/A
- Certificate of Title = certificate number from abstract
- Document # = document number from abstract
- All other fields as extracted from the deed PDF

---

### Step 2 — Search for Seller as Grantee

Search the Registry for the Seller as **Grantee** (the person who received ownership). Goal: find the deed by which the Seller acquired the property.

Match results against the property address. If multiple results, select the most recent deed where the Seller is Grantee and the address matches.

---

### Step 3 — Grantor Check (Title Flag)

After finding the Seller-as-Grantee deed, check whether the Seller subsequently conveyed the property as Grantor.

**Shortcut on ALIS systems (Norfolk, Barnstable) — name search path only:** If the deed was found via a Grantee name search, the results page shows a "Reverse Party" column (the Grantor for each result row). Scan the full results list — if the Seller appears as Grantor in any later deed for the same property, that is visible right on the Grantee results page. In that case, the Grantor check is already complete and no separate Grantor search is needed. Only run a separate Grantor search if the Grantee results do not clearly show a subsequent conveyance.

**If the deed was found via address search:** The Grantee name search results page was never shown, so the Reverse Party shortcut is not available. A separate Grantor name search is always required in this case.

- **If Seller appears as Grantor in a later deed for the same property:**
  - Third-party grantee → **Critical flag** — potential serious title issue, report prominently
  - Trust or LLC the Seller controls → less critical, but note it
  - Co-owner added (self-transfer for nominal consideration, typically one dollar) → flag: additional party must sign at closing
- No subsequent deed → clean, note it

---

### Step 4 — Extract Legal Description

From the identified deed, extract the full legal description text (typically follows the granting clause, precedes the signature block). When in doubt, capture more text rather than less.

**Registered Land (Land Court) — required index fields:** For any deed found in the Registered Land / Land Court section, you must capture both of the following from the deed or the search results index:
- **Certificate of Title** — the primary index identifier under the land registration system; this is the more important of the two fields. It typically appears as "Certificate of Title No. XXXXX" on the deed face or in the registry index.
- **Document Number** — the document number assigned by the Land Court to this deed (distinct from Book/Page, which does not apply to registered land).

Both fields appear in the Deed Metadata section of the markdown report. Do not leave either blank for a registered land deed.

**Property address from deed:** In addition to the legal description, capture the property address as it appears on the deed. Check these locations in order, and use the clearest and most complete version found:
1. **Left margin notation** — the address is frequently written vertically (bottom-to-top) in the left margin of the first deed page. Read this from the deed image (screenshot or PDF) since it is a handwritten or stamped notation outside the main body text.
2. **Granting clause** — language such as "situated at [address]," "known and numbered as [address]," or "known as [address]" in the body of the deed.
3. **Cover sheet or header** — electronically recorded Suffolk deeds (both offices) open with a recording cover sheet (page 1) that carries Document Number, Book/Page or "Noted on Certificate", and consideration; older paper filings have none. Never assume page 1 is or is not a cover sheet — read it. Some registries stamp the address at the top or bottom of the first page.

If multiple sources agree, record the address once. If they conflict, record the most specific version and note the discrepancy.

---

### Step 5 — Capture the Source Pages

Save every page the legal description was taken from, to the output folder. See registry-specific technical notes below for capture methods.

**The test is auditability, not file format.** Any capture — the registry's PDF, a hi-res render, a viewer screenshot — is acceptable provided a human can open it and visually confirm that the captured legal description matches the recorded instrument. That means: one file per page, openable without special tooling, **legible at the size saved**, and carrying its recording citation. A page saved at a viewer's thumbnail resolution fails this test even when it happens to be readable; the fast paths fetch a 2000 px render and say so per page (`hires_src_download`), warning when any page came back smaller.

---

### Step 6 — Save Markdown Report

Write the `.md` file to the output folder using the structure above.

**Fast-path shortcut (v3.16, Norfolk/Barnstable HTTP engine; Plymouth since v3.47):** if the script JSON contains `report_file`, the report draft already exists — Read it, review/adjust the Title Flags section (items tagged "review" are judgment calls; verify grantor-hit assessments against the `via:` guidance above), remove the DRAFT banner, and save. Do not write a new file from scratch.

**The draft opens with a script-written `Record Owner / Required Signers` block (v3.63):** the grantees as the vesting deed shows them, how they differ from the named seller, a signing-capacity note for a trustee or entity, and the recorded instruments that can change who must sign. Check it against the deed's grantee clause and the Title Flags, and correct it if the deed says otherwise. It reports what the run found; it is not a title certification and it clears nothing. The same data is in the JSON as `record_owner`.

---

### Step 7 — Deliver the Legal Description

**Fast-path shortcut (v3.19):** on a successful script run this step is
already done. The JSON's `txt_file` points to the three-form `.txt`
(verbatim / paste-ready / paste-ready + derivation clause),
`legal_description_paste_ready` holds the reflowed text, and — per the
delivery flags — `clipboard_copied` / `docx_file` report the clipboard and
Word copies. Your job shrinks to: report the paste-ready text in the
conversation so it can be copied without opening a file, and mention the
file paths (and that it is on the clipboard, if it is). An existing `.txt`
is never overwritten; if a note says so, update the existing file manually
only if the selected deed actually changed.

**Write the `.txt` yourself only when the script didn't** — the manual
Steps 2–5 path, or a "delivery failed (non-fatal)" note in the JSON. It
contains the three forms described under **Outputs**, and is what the user
actually pastes into a deed, an affidavit, or their closing platform, so it
is the deliverable that matters most.

Reflow rules for the paste-ready form (**conservative — whitespace only**):

- Join hard-wrapped lines into one paragraph; collapse runs of spaces.
- Rejoin words split by a line-break hyphen (`prop-\nerty` → `property`).
  Keep genuine hyphens inside words.
- Normalize curly quotes/dashes to plain ASCII equivalents.
- Preserve every word, number, bearing, distance, and abbreviation exactly as
  recorded. Do **not** correct spelling, expand abbreviations, fix apparent OCR
  errors, or re-punctuate. If something looks wrong, flag it in the report and
  leave the text alone.

Then report the paste-ready text in the conversation so it can be copied
without opening a file. If `copy_to_clipboard` is on, it is already on the
clipboard; if `write_docx` is on, mention the `.docx` path.

**Email (optional, v3.63).** When the user asks for the legal description by email, the JSON's `email_draft` holds a ready `subject` and `body` (property, citation, record owners, the paste-ready text, a count of the run's title notes) and the `attachments` file paths. If a mail connector (e.g. Gmail) is available, create a **draft** addressed as the user directs, with that subject and body unchanged — never send it. If the connector cannot attach files, name the file paths in your reply. If no connector is available, say so and give the text. The script itself never contacts a mail service.

**Client folder (optional, v3.63).** If the user names a client folder after the run, re-running is not needed: copy the files listed in `txt_file`, `docx_file`, `report_file` and `files` there yourself, never overwriting an existing file. On the next run pass `--client-folder`.

---

### Step 8 — Close the Run Log

**The script writes the run-log entry itself (v3.63).** Every fast-path run — successful, deed not found, `registry_unavailable`, `blocked_by_captcha` — appends an entry to `legal_description_run_log.json` in the output folder and reports it as `run_log` (`file`, `run_id`). Do not write or edit the log by hand, and never look for it by a filename pattern (a pattern once matched a backup copy and the entry went there).

Your part is one command, run last:

```bash
python "${CLAUDE_PLUGIN_ROOT}/scripts/run_clock.py" end
```

It prints the elapsed time against the Step 1 start file and stamps the true end time on the entry the script wrote. Report the elapsed time and `timings.total_seconds` to the user.

**Log aborted runs too.** The script does this: a run stopped by a CAPTCHA (`blocked_by_captcha`) is logged with the issue `"blocked by CAPTCHA — run stopped"`, never as a backup window. A run that ends early because the registry was offline (`registry_unavailable`) still gets an entry: `deed_found: null`, no output files, and an issue naming the time observed. These entries accumulate into a map of each registry's real backup window, which informs when unattended runs are safe to schedule.

The log never leaves this machine. It contains property addresses and seller
names, so it is written only to `output_dir` and is never transmitted anywhere.
Logging is optional — pass `--no-run-log` if it isn't wanted.

**Write an entry yourself only when the script didn't:** the manual Steps 2–5 path, or a `"Run log NOT written"` note in the JSON. Then append to `${user_config.output_dir}/legal_description_run_log.json` (exact name; if the file does not exist, create it as `{"log_description": "Legal Description Search Workflow run log", "runs": []}`), with the next run number for today (`YYYY-MM-DD-NNN`) and this structure:

```json
{
  "run_id": "YYYY-MM-DD-NNN",
  "data_source": "live",
  "date": "YYYY-MM-DD",
  "timestamp_start": "ISO-8601 UTC",
  "timestamp_end": "ISO-8601 UTC",
  "elapsed_minutes": 0.0,
  "property_address": "...",
  "seller_name": "...",
  "entity_type": "individual | LLC | trust | other",
  "registry": "...",
  "registry_system": "...",
  "registry_url": "...",
  "deed_found": true,
  "book": "...",
  "page": "...",
  "document_number": "...",
  "certificate_of_title": "...",
  "deed_property_address": "...",
  "deed_type": "...",
  "consideration": "...",
  "title_flag": false,
  "title_flag_description": null,
  "outputs": {
    "markdown_report": true,
    "page1_image": true,
    "page2_image": true,
    "legal_description_txt": true,
    "pages_total_in_deed": 0,
    "pages_auto_saved": 0,
    "pages_not_saved_note": null
  },
  "browser_tool_calls": 0,
  "issues": [],
  "notes": "..."
}
```

---

## TECHNICAL NOTES BY REGISTRY

Per-registry mechanics — form field names and POST shapes, town codes, PDF
href patterns, pager behaviour, WAF and viewer quirks — live in one reference
file per registry, listed below.

**Read the file for the registry you are working before any manual or
fallback step in that registry.** The script fast path (Step 1B) does not
need them; they matter when you are driving a registry by hand, debugging a
failure, or working a registry the fast path does not cover.

They are split out because they are *lookup* detail: needed only once you are
already in that registry, and their absence is self-announcing — without the
field name or town code you visibly cannot proceed, so you come and get it.

**What is deliberately NOT in them:** anything that changes what you
*report* or *conclude*. Those rules stay in this file. If you ever find
yourself reaching for a reference file to decide whether a title is clean,
whether a parcel matches, or whether a search was complete, stop — that
answer belongs here, and its absence here is a bug.

| Registry | Reference file |
|---|---|
| Plymouth County — titleview.org/plymouthdeeds/ | `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/plymouth.md` |
| Suffolk County — masslandrecords.com/suffolk/D/Default.aspx | `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/suffolk.md` |
| Middlesex South District — masslandrecords.com/MiddlesexSouth/D/Default.aspx | `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/middlesex-south.md` |
| Norfolk County — norfolkresearch.org | `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/norfolk.md` |
| Barnstable County — search.barnstabledeeds.org | `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/barnstable.md` |
| *All 21 districts* — platform / entry point / WAF triage (not a per-registry mechanics file) | `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/registry-platform-triage.md` |

### Registry facts that change what you REPORT — these stay here

Three rules were pulled back out of the reference files above, because each
one ends in a conclusion about title or parcel rather than in a mechanical
step. They are registry-specific but they are not lookup detail: you would
need them at exactly the moment nothing prompts you to open a reference file.

**Plymouth — multi-property sellers (v2.7):** When a seller owns multiple
Plymouth County properties, the grantee name search returns results for all
of them. The v2.7 script handles this automatically via Python date sort +
town-aware selection + address-search retry. If the script's JSON shows
`"deed_property_address"` for the wrong town and `"found_via_address_search":
false`, the town filter found no match and fell through to the most recent
deed regardless of town — **read the deed image to confirm before
proceeding.** The `notes` array will contain a `"WARNING: no name-search
result matched town"` entry in this case.

**Norfolk — "EST." suffix in the Name column, meaning unconfirmed:** Search
results sometimes display a name as `SARNO, THOMAS (EST.&AL)` or `TURNER,
JEAN (EST.&AL)` in the **Name** column. The meaning of this `EST.` suffix as
displayed in the Norfolk ALIS name index is **not yet confirmed** — do not
assume it indicates the named person is deceased or that it refers to their
estate. Research is ongoing. Until the meaning is established, treat `EST.`
in the Name column as an unknown qualifier and do not draw title conclusions
from it alone. (Note: `EST.` appearing in the **Document Type** column —
e.g., "ESTATE DEED" — is a separate matter and refers to the instrument
type.)

## PERFORMANCE NOTES

- **Script time on a keyed run:** roughly 17–60 seconds on every supported registry (registry work plus one extraction call). On a common surname the grantor check legitimately dominates. Manual fallback paths run 15–30 minutes on well-behaved registries.
- **Browser tool calls:** the fast path uses ~0–5 per run; target under 50 on a manual path. First runs on new registries will exceed this.
- Benchmark history by registry and version is in `${CLAUDE_PLUGIN_ROOT}/skills/legal-description/references/behaviour-history.md`.
