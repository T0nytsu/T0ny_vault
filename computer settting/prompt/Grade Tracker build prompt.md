0 -> 44
2 -> 9

5.34
5.58

6.27
6.37

6.49
6.51
# Build brief: Grade Tracker plugin for T0ny's Obsidian vault

You are a senior Obsidian plugin engineer and data-visualization designer. Build, deploy and document a reusable grade-tracking feature for T0ny's vault, end to end, with as few tokens and round trips as possible. This brief already contains the verified facts and the decisions; do not re-explore or re-decide them.

## 0. Operating rules (read first)

- **Language.** Talk to T0ny in Traditional Chinese with English technical terms. Code, comments, commit messages and identifiers in English. Every UI string in Traditional Chinese with full-width punctuation（，。：）.
- **Only three stops where you wait for T0ny.**
  1. One `AskUserQuestion` batch at the start, only for whatever §11 left blank.
  2. The diff of the vault edits (§8) before you apply them.
  3. The visual check after deploy (§9 Phase 5).
  Everything else: decide, do, and report.
- **Token discipline.**
  - The facts in §2 were verified on 2026-12-02. Re-check scores with one `grep` command (§9 Phase 1), not by opening notes.
  - Never `cat` a whole note: course notes are long and full of LaTeX. Use `grep -A`/`awk` to pull frontmatter and the specific tables you need.
  - Pipe noisy output through `| head -40`. Use `tsc --pretty false`, `npm --silent`.
  - Write each source file in one `Write`. Batch edits. Don't re-read a file you just wrote.
  - No subagents. No narration between tool calls; keep progress in one task list.
  - Load the vault skills only when Phase 4 edits notes (§2.6).
  - Target about 1,500–2,500 lines of TypeScript in total. No framework, no i18n layer, no state library.
- **Safety.**
  - Never overwrite or delete a note.
  - The plugin itself may write only:
    - (a) `score` / `score_status` in the frontmatter of quiz/exam notes;
    - (b) rows of the `## 成績紀錄` table;
    - and only when T0ny submits the modal.
  - Never touch T0ny's own notes: `limx²=9 as x approaching 3 proof`, `普通物理學`.
  - Ignore everything under `_to_delete/`.
  - **Out of scope; never touch.** Don't list, read, grep, edit, lint or create anything inside:
    - `大學/課程/日本文化見學/`
    - `大學/課程/半導體通識/`
    - `大學/課程/國文/`
    - the empty `大學/課程/羽球4D.md`

    They don't follow the Obsidian note rules and hold no index or grade files. T0ny's instruction (2026-12-02). Exclude them from every `grep`/`find` (`--exclude-dir`) and from plugin discovery (§4.3). Don't suggest bringing them into the system.

## 1. Goal and acceptance criteria

A plugin `grade-tracker` that, for every course of the semester and with no per-course code:

1. Discovers courses from their index notes.
2. Reads the weights from each index's `評分方式` table.
3. Collects scores automatically from quiz/exam notes, plus manual entries (attendance, homework, exams without a note) from a table in the index.
4. Splits every score into **確定** (confirmed, official) and **預估** (estimated, not yet returned or self-graded). Shows **確定分數** (confirmed only) and **可能分數** (confirmed + estimated) side by side.
5. Renders a polished dashboard inside each index, plus an all-courses overview in the sidebar, updating live when notes change.
6. Lets T0ny add, edit or confirm a score through a modal, without editing Markdown by hand.

Done means all of the following:

- The golden numbers in §5 appear in the UI.
- Unit tests pass.
- `tsc --noEmit` is clean.
- The vault lints show no new errors.
- T0ny confirmed the look on screen.
- A new course (PROG1, if its index exists) works by editing only its index.
- CAL1's quiz rules (best 5 of 7, 10 = full) are applied and shown in plain Chinese.
- Changing a rule token in an index updates the dashboard live.

## 2. Verified facts (2026-12-02)

### 2.1 Paths

```
Vault (Git): D:\GitHub\T0ny_vault
  大學\課程\Math\LA1 Linear Algebra I\      LA1 Index.md · Quizzes\LA1 Quiz 01–08.md · Exams\LA1 Midterm 1.md
                                            Exams\LA1 Midterm 11x-1 Questions|Solutions.md = past papers: tag exam, NO score → ignore
  大學\課程\Math\CAL1 Calculus I\           CAL1 Index.md · Quizzes\CAL1 Quiz 01–05.md · Exams\CAL1 Midterm 1.md
                                            Summaries\CAL1 Midterm 2 Exam Guide.md is a study note, not a score
  大學\課程\Physics\PHY1 General Physics I\  PHY1 Index.md · Homework\ · Summaries\ — no Quizzes\ or Exams\ yet
  大學\課程\程式設計\PROG1 程式設計\         per obsidian-global (not inspected): PROG1 Index, 期中 45% + 期末 55% → reuse test
  大學\課程\日本文化見學\ · 半導體通識\ · 國文\ · 羽球4D.md   OUT OF SCOPE — never touch (§0)
  Top level of 大學\課程 holds exactly: Math, Physics, 程式設計 (in scope) + the four out-of-scope entries above
  each subject folder: Attachments\, _to_delete\ (ignore), "<Subject> Overview.base"
Plugin source (new, empty): D:\GitHub\obsidian-grade-tracker
Plugin install target:      D:\GitHub\T0ny_vault\.obsidian\plugins\grade-tracker\  (main.js, manifest.json, styles.css only)
```

### 2.2 Frontmatter

Quiz and exam notes:

- `course: [LA1]`
- `tags: [linear-algebra, quiz|exam, …]`
- `score: "5/10"`: a quoted string; decimals occur, e.g. `"11.5/12"`.
- `created`: the day the note was written, **not** the quiz date. Several quizzes have `created: 2026-12-01`, so trends are ordered by quiz number.
- The body has `> [!abstract] Result: 5/10`. Ignore it; frontmatter is the source.

Index notes:

- `course: [CODE]`, `tags: [<subject>, index]`.
- `semester: "115-1"`. CAL1 has it unquoted: `115-1`. PHY1 has no `semester` and no `format`.
- The `## Quizzes and Exams` list repeats scores by hand. Leave it.

### 2.3 Current 評分方式 tables

- **LA1**, under `## 評分方式`, columns `| 項目 | 比重 | 備註 |`:
  - Midterm（期中考）40%｜week 8 or 9
  - Final（期末考）40%｜week 16
  - 平時小考 20%｜所有小考總得分 ÷ 所有小考滿分相加
- **CAL1**, under `## 評分方式 (Grading Policy)`, columns `| 項目 | 比重 | 備註 |`:
  - Homework and Quiz（作業、小考）30%｜由 TA 負責安排
  - Midterm 1（期中考 1）20%
  - Midterm 2（期中考 2）20%
  - Final（期末考）30%
  - Bonus（紅利）10%｜課堂表現
  - Bullet below the table: 成績上限 100%。
  - Quiz rules T0ny stated on 2026-12-02 (not yet written in the index):
    - every quiz is out of 12, but 10 already counts as full marks, so each quiz counts as min(score, 10)/10;
    - there are 7 quizzes in total and only the best 5 count.
- **PHY1**, under `## 評分方式`, columns `| 方式 | 分數 |`. The weight column is literally headed 分數.
  - 出席 10%
  - 作業＋小考 20%
  - 期中考 35%
  - 期末考 35%

### 2.4 Scores

| Course | Quizzes | Exams |
|---|---|---|
| LA1 | 5/10, 4/10, 10/10, 10/10, 10/10, 3/5, 4/5, 10/10 | Midterm 1 80/100 |
| CAL1 | 10/12, 12/12, 12/12, 11.5/12, 10/12 | Midterm 1 97/100 |
| PHY1 | none in vault | midterm taken 2026-11-02, not in vault |

Known dates: CAL1 Final 12/16, PHY1 Final 12/21.

### 2.5 Environment

- No Dataview, Charts or Meta Bind is installed, and none is needed. Don't suggest them.
- Hot Reload (pjeby) may be installed: see §11. It reloads a plugin whose folder contains a `.hotreload` file whenever `main.js`/`styles.css` change.
- Community plugins are already enabled: at least Image Toolkit, LaTeX Suite and Excalidraw. Bases is a core plugin.
- Read `.obsidian/community-plugins.json` and `plugins/*/manifest.json` (ids only) to avoid id clashes.
- Read `appearance.json` for the theme name, accent color and enabled snippets.
- From the theme's CSS, `grep` only the custom properties you will consume. Don't read the whole file.

### 2.6 Skills

- `obsidian-global`: vault rules.
  - "No new property without T0ny".
  - Never overwrite; replaced versions go to `_to_delete/`.
  - Lint: `check_vault_note.py`.
- `obsidian-math-notes`, `obsidian-physics-notes`: rules and lints for every note in Math/Physics, indexes included.
- Load these only in Phase 4.

## 3. Decisions (made with T0ny; don't relitigate)

- **D1.** Build a custom plugin: TypeScript, esbuild, zero runtime dependencies, `isDesktopOnly: false`, no Node/Electron APIs at runtime. Reason: it needs modals, commands, a sidebar and live refresh across courses. A DataviewJS script can't do that cleanly, and nothing is installed anyway.
- **D2.** The source of truth is `D:\GitHub\obsidian-grade-tracker` (add `.gitignore`: `node_modules/`, `main.js`). The deploy copies exactly three files into the vault's plugin folder. `node_modules` never goes inside the vault.
- **D3.** The weights stay in each index's `評分方式` table, with a new `來源` column (§4.1).
- **D4.** Manual scores live in a new `## 成績紀錄` table in the same index (§4.2): plain Markdown, editable by hand or through the modal.
- **D5.** T0ny approved exactly one new property: `score_status` on quiz/exam notes, values `confirmed` | `estimated`. Absent means `confirmed`. Add no other property.
- **D6.** Charts are hand-built SVG/DOM styled only with Obsidian/theme CSS variables. No chart library.
- **D7.** The dashboard is placed with a fenced code block in the index:

  ~~~markdown
  ```grades
  ```
  ~~~
- **D8.** Every course can fine-tune its rules without code changes, on two levels:
  - **Item level:** rule tokens in the `來源` cell (§4.1), e.g. CAL1 quizzes `quiz best5 of7 full10`.
  - **Course level:** options in that index's `grades` block (`cap`, `pass`, `round`).

  Rule tokens live in a registry, so a future rule is one entry + one test + one README line.

## 4. Data model

### 4.1 Grading table (config)

Standard header: `| 項目 | 比重 | 來源 | 備註 |`. For tolerance, header aliases are 項目/方式 and 比重/比例/分數. Find the table under the first heading whose text starts with `評分方式`.

- `比重` is parsed as a number of percentage points (`40%` → 40).
- `來源` grammar (strip backticks, case-insensitive, split components on `+`; tokens after a kind apply to that component only):

```
source    := component ("+" component)*
component := kind token*
kind      := quiz | exam: <name> | manual | bonus
token     := pooled | mean   aggregation (default pooled)
           | full<X>          each record counts as min(earned, X)/X      e.g. full10
           | best<N>          keep the N highest records (by %)          e.g. best5
           | drop<N>          discard the N lowest records (if count > N) e.g. drop1
           | of<M>            M records planned in total                  e.g. of7
           | <S>%             share of this component inside the item     e.g. quiz 60% + manual 40%
```

- **Order of operations per component:** parse each record → `full` → `best`/`drop` → aggregate.
- **Rule registry.** Tokens live in `src/engine/rules.ts`. Each entry is `{pattern, describe(): zh-TW text, apply()}`.
  - An unknown or contradictory token (e.g. `best5 drop1`) is a data-health **error**; the item shows 規則錯誤 and is excluded from totals. Never ignore a token silently.
- **Readable rules in the UI.** Each item shows its parsed rule in plain Chinese, so T0ny can see the parse is right. CAL1 example: 「小考：共 7 次取最高 5 次，每次 10 分即滿分」.
- **Course-level options** (in the `grades` block, defaults from settings):
  - `cap`: total cap, default 100;
  - `pass`: pass line, default 60;
  - `round`: decimals of the final total, e.g. 0.

- `quiz`: every note of the course tagged `quiz` that has a `score`.
- `exam: Midterm 1`: the note named `<CODE> Midterm 1` (or one of its `aliases`) that has a `score`, plus manual rows for that item.
- `manual`: the rows of `成績紀錄` whose `項目` matches this row's `項目`. Match after trimming and full/half-width normalization; also accept the text before `（`.
- `bonus`: an extra item outside the 100. The total is capped at `cap` (default 100).
- With shares, the item rate is the share-weighted rate over components that have data, renormalized. Without shares, all records of the item are pooled (Σearned/Σmax) or averaged (mean of percentages).

### 4.2 Score records

A record is `{course, item, label, earned, max, status, date?, source: note|manual, file, line?}`.

- **From notes:** `score` plus `score_status`.
- **From `## 成績紀錄`**, columns `| 項目 | 名稱 | 分數 | 狀態 | 日期 | 備註 |`:
  - 狀態 is `確定` or `預估`.
  - 分數 accepts `8/10`, `11.5/12`, `8 / 10` or `95%` (= 95/100).
- **Precedence for an `exam:` item:**
  - confirmed beats estimated;
  - at the same status, a note beats a manual row;
  - among manual rows, the latest row wins.
  - Two confirmed records with different scores is a data-health warning.

### 4.3 Course discovery

An index is any `.md` file tagged `index` with a `course` list, outside `_to_delete/` and outside the excluded folders.

- The excluded folders come from the `excludeFolders` setting. Defaults: `大學/課程/日本文化見學`, `大學/課程/半導體通識`, `大學/課程/國文`.
- Skip them before reading any metadata.
- A folder without an index is not a course. Don't list it anywhere, not even as "未設定配分".

- Filter by `semester`. If it is missing, fall back to the default semester in settings.
- A course without a `評分方式` table is listed in the overview as "未設定配分", with a hint.

## 5. Calculation spec (pure engine)

Compute two views, v ∈ {確定 = confirmed records only, 可能 = confirmed + estimated}. Each non-bonus item i with weight wᵢ yields the following in each view.

**Per item.**

- **Kept records and rate:** apply the item's rules (§4.1); rᵢ is the aggregate of the kept records.
- **Assessed fraction fᵢ:**
  - An exam is 0 or 1.
  - A series with a known keep-count K has fᵢ = min(n, K)/K, where n is the number of records so far. K comes from, in order:
    - N of `best<N>`;
    - otherwise M − N of `of<M>` + `drop<N>`;
    - otherwise M of `of<M>`.
  - A series with unknown K has fᵢ = 1 once it has a record. This assumes the current rate stands for the whole item; say so in a tooltip.
- **nowᵢ** = wᵢ·fᵢ·rᵢ.
- **lowᵢ** = nowᵢ. Missing records count 0, and a best-of can't go down.
- **highᵢ** = wᵢ × the rate reached if every remaining record were perfect:
  - a pending exam → wᵢ;
  - a known-K series → recompute with M − n perfect records added;
  - an unknown-K series → nowᵢ.

**Totals** (cap and bonus from the course options).

- **Earned:** E = Σ nowᵢ.
- **Assessed weight:** W = Σ wᵢfᵢ.
- **Performance:** perf = E/W, or null when W = 0.
- **Pending:** P = Σwᵢ − W. Warn when Σwᵢ ≠ 100.
- **Bonus earned:** B.
- **Floor:** min(cap, Σlowᵢ + B).
- **Ceiling:** min(cap, Σhighᵢ + w_b).
- **Projection:** min(cap, E + P·perf + B).
- **Required score for target t:**
  - r* = (t − E − B)/P in the 可能 view, applied uniformly to pending items and reported per item as a score out of 100.
  - r* ≤ 0 → 已達成; r* > 1 → 無法達成.
- **What-if:** temporary rates for pending or estimated items. Never persisted.
- **Item state:**
  - 未開始: no records.
  - 進行中: series with records; show 「還有 k 次」 when M is known.
  - 已完成: an exam with a record.
  - 含預估: any estimated record.

Compute in full precision and round only for display (1 decimal; settings).

**Golden tests.** Also add tests for the grammar (including the 規則錯誤 case), score parsing, precedence and the cap.

- **LA1**
  - Quiz pooled: 56/70 = 0.8. The mean method gives 0.7875.
  - E = 48.0, W = 60, perf = 80.0 %, P = 40.
  - Floor 48, ceiling 88, projection 80.
  - Required on Final for targets 60/70/80/90: 30/55/80/105 (105 → 無法達成).
- **CAL1**, with `quiz best5 of7 full10` and Homework and Quiz = quizzes only until T0ny says otherwise:
  - Every quiz becomes 10/10: rate 1.0, n = 5, K = 5, f = 1; high = now = 30 (already perfect).
  - Midterm 1 adds 19.4.
  - E = 49.4, W = 50, perf = 98.8 %, P = 50.
  - Floor 49.4, ceiling min(100, 109.4) = 100, projection 98.8.
- **PHY1**: E = 0, W = 0, perf = null, P = 100.
- **Synthetic, item weight w:**
  - `best5 of7 full10` with records 12/12, 8/12, 9/12 → counted 10, 8, 9; rate 0.9, f = 0.6, now = 0.54w, high = 1.0w.
  - `best5 of7` with records 10, 9, 8, 7, 6, 5 (/10) → kept 40/50; rate 0.8, f = 1, now = 0.8w, high = 0.88w.
  - `drop1` with records 10, 2, 8 (/10) → 18/20 = 0.9.
  - `quiz 60% + manual 40%` with rates 0.9 and 0.5 → 0.74; with no manual records → 0.9 (renormalized).

## 6. UI spec

**Visual language.**

- Native to T0ny's theme: only `var(--…)`, using `--background-primary/secondary`, `--background-modifier-border`, `--text-normal/muted/faint`, `--interactive-accent`, `--color-green/orange/red`, `--radius-m`.
- Cards with a 1px border and 12px radius. Generous spacing.
- `font-variant-numeric: tabular-nums`. Two font weights.
- Works in light and dark mode. Responsive down to a ~360px phone width (flex-wrap; 2-column KPIs on narrow screens).
- No `innerHTML` with vault data; use `createEl`. Hover tooltips via `aria-label`.
- Visible keyboard focus.

### 6.1 Course dashboard (`grades` block in an index)

Sections in this order. A `sections:` option can hide any of them.

1. **Header:** course code chip, name, semester; a status pill from the 可能 view (safe / at-risk / danger against the pass line of 60, settings).
2. **KPI cards:**
   - 確定分數: earned / assessed, with %.
   - 可能分數: including estimates; show the difference from 確定 as `+x`.
   - 可能區間: floor–ceiling.
   - 及格還差: required average on pending items.
3. **Composition bar:** one segment per item, width = weight. Inside each segment:
   - confirmed earned: solid accent;
   - estimated earned: diagonal-striped accent;
   - lost: soft red;
   - pending: dashed outline.

   A pass-line marker sits at 60. A legend goes underneath.
4. **Item list:** one row per item with name, weight, source chips (自動/手動), the rule in plain Chinese (§4.1), rate, points, state badge. Each row expands to its records:
   - note records link to the note;
   - estimated records are italic with a 預估 badge;
   - each record has inline 確認 and 編輯 actions.
5. **Quiz trend:** SVG sparkline per series by quiz number. Confirmed records are filled dots, estimated ones hollow; draw the average as a dashed line.
6. **What-if:**
   - one slider per pending or estimated item (default = current perf), with the live total in both views;
   - a target input that solves for the required score.
7. **資料檢查**, a collapsible section listing:
   - unparsable scores;
   - unknown 來源 keywords;
   - weights not summing to 100;
   - exam rows with no record;
   - estimated records older than 14 days (setting);
   - duplicate confirmed records.
8. **Add button:** "＋ 新增成績".

Block options, as YAML inside the block, all optional:

- `course` (default: the note's own `course`)
- `scope: all`
- `semester`
- `sections`
- `compact: true`

### 6.2 Overview

- An `ItemView` in the right sidebar, opened by a ribbon icon (`graduation-cap`) and the command 「開啟成績總覽」.
- It is also embeddable with `scope: all`.
- One card per course, sorted by risk. Each card has:
  - an SVG ring: confirmed arc solid, estimated arc striped;
  - the two scores and the pending weight;
  - a mini composition bar.

  Clicking a card opens that course's index.

### 6.3 Input

- **Command and button 「新增成績」 opens a modal:**
  - course and item dropdowns from the grading tables;
  - name, score (validated live, with an inline error);
  - a 確定/預估 segmented toggle and a date (default today).
- **Where the modal writes:**
  - The item is `quiz`/`exam` and a matching note exists → `processFrontMatter` sets `score` and `score_status`.
  - Otherwise → it appends a row to `## 成績紀錄`, creating the section and its header row when missing.
- **Prefill:** if the active file is a quiz/exam note without a score, prefill from it.
- **「確認」** on an estimated record opens the same modal, prefilled.

### 6.4 Extras (cheap)

- A status-bar item shows the current course's `確定 x%｜可能 y%` while a note of that course is active.
- A `Notice` appears after every write.

## 7. Architecture

```
obsidian-grade-tracker/
  manifest.json  package.json  tsconfig.json  esbuild.config.mjs  README.md  CHANGELOG.md  .gitignore
  src/main.ts              lifecycle, commands, ribbon, status bar, events, settings
  src/settings.ts          defaults + PluginSettingTab
  src/engine/types.ts      GradingItem, Component, ScoreRecord, ItemResult, CourseResult
  src/engine/parse.ts      score strings, 來源 grammar, Markdown table parsing
  src/engine/rules.ts      rule-token registry: full / best / drop / of / pooled / mean / share
  src/engine/compute.ts    §5, pure; no obsidian import
  src/vault/collect.ts     course discovery + records from metadataCache / cachedRead
  src/vault/write.ts       vault.process for table rows; fileManager.processFrontMatter
  src/ui/charts.ts         SVG helpers: bar, ring, sparkline, stripes pattern
  src/ui/dashboard.ts      course dashboard
  src/ui/overview.ts       ItemView + all-courses renderer
  src/ui/modal.ts          新增／確認 modal
  styles.css               all classes prefixed gt-
  tests/*.test.ts          node:test; golden numbers + parser cases
```

- **Rendering:** `registerMarkdownCodeBlockProcessor("grades", …)`, each block wrapped in a `MarkdownRenderChild` so it cleans up after itself.
- **Live refresh:** one debounced (300 ms) refresh bus on `metadataCache.on("changed")`, `vault.on("rename"|"delete")`, and on the plugin's own writes. Re-render only dashboards of the affected courses. Register everything with `registerEvent`.
- **Settings:**
  - default semester `"115-1"`, pass line 60, cap 100, decimals 1;
  - grading heading prefix `評分方式`, records heading `成績紀錄`;
  - quiz and exam tags `quiz`/`exam`, default method `pooled`;
  - stale-estimate days 14;
  - `excludeFolders`: the three folders of §0, editable as a list in the settings tab.
- **Build and test.** Recommended setup: develop in the container under `/mnt/user-data/outputs/grade-tracker/` so files can be committed. Then:
  - `npm i -D obsidian typescript esbuild tsx @types/node`
  - `npx tsx --test tests/`
  - `npx tsc --noEmit`
  - `node esbuild.config.mjs production`

  Commit source, tests and config to `D:\GitHub\obsidian-grade-tracker`, and the three build files to the plugin folder. Set `minAppVersion` from T0ny's Obsidian version (§11). Bump the version and CHANGELOG on every deploy.

## 8. Vault edits (show a diff first, then wait for approval)

Load `obsidian-global` plus the subject skill. Edit in place; never rewrite a whole note.

1. **Rewrite each `評分方式` table** to `| 項目 | 比重 | 來源 | 備註 |`, keeping every existing row and note:
   - **LA1:**
     - Midterm（期中考）→ `exam: Midterm 1`
     - Final（期末考）→ `exam: Final`
     - 平時小考 → `quiz pooled`
   - **CAL1:**
     - Homework and Quiz（作業、小考）→ per §11, default `quiz best5 of7 full10 + manual`. Also add to 備註: 7 次取最高 5 次，每次 10 分即滿分
     - Midterm 1 → `exam: Midterm 1`
     - Midterm 2 → `exam: Midterm 2`
     - Final → `exam: Final`
     - Bonus（紅利）→ `bonus`
   - **PHY1:** rename the headers 方式→項目 and 分數→比重, add a 備註 column, then:
     - 出席 → `manual`
     - 作業＋小考 → `quiz + manual`
     - 期中考 → `exam: <name per obsidian-physics-notes naming>`
     - 期末考 → `exam: Final`
2. **Insert `## 成績`** with an empty `grades` block directly after the `評分方式` table.
3. **Add `## 成績紀錄`** with its header row and T0ny's manual scores from §11.
4. **Add `semester: "115-1"` to PHY1 Index** only if §11 says yes.
5. **Run the subject lints** on the edited indexes. Fix only issues you introduced; report pre-existing ones.

## 9. Workflow

- **Phase 0, questions.** Read §11. One `AskUserQuestion` for anything blank. Confirm the three connected folders (§11) exist.
- **Phase 1, recon (≤6 tool calls).**
  - One `grep` over `大學/課程/{Math,Physics,程式設計}/**/Quizzes|Exams/*.md` (never the out-of-scope folders) for `^score:|^score_status:|^course:`. Diff it against §2.4; if scores changed, update the golden numbers.
  - Pull the `評分方式` tables.
  - Read theme variables, plugin ids and `appearance.json`.
  - Output: a summary of at most 10 lines.
- **Phase 2, engine.** `types/parse/compute` plus tests → green.
- **Phase 3, plugin.** collect, write, UI, settings → `tsc` clean → build.
- **Phase 4, vault edits.** Per §8: diff → approval → apply → lints.
- **Phase 5, deploy and verify.**
  - Copy the three build files to the plugin folder. If Hot Reload is installed, also create an empty `.hotreload` file there.
  - Ask T0ny once to enable 「Grade Tracker」 under 已安裝的外掛. It won't appear in Browse.
    - With Hot Reload, later deploys reload by themselves.
    - Without it, he toggles the plugin off and on.
  - If computer-use tools exist and §11 allows, screenshot Obsidian yourself:
    - LA1 Index (reading view, light and dark);
    - the sidebar overview;
    - the modal.

    Otherwise ask T0ny for those screenshots.
  - Check that the numbers equal §5. Fix in at most 2 rounds, then add one sample 預估 record and confirm it through the modal.
- **Phase 6, maintenance.**
  - Write a README in zh-TW: install; add a new course in 3 steps; 來源 grammar; 確定 vs 預估; precedence; commands; troubleshooting.
  - Call `propose_skills` with an improvement to `obsidian-global`: a short "Grades" section saying that every course index gets a `評分方式` table with `來源`, a `## 成績` block and a `## 成績紀錄` table, and that quiz/exam notes may carry `score_status`.

## 10. Final report to T0ny

In zh-TW, at most 15 lines:

- what was built and where;
- how to use it (3 bullets);
- 確定／可能 per course;
- anything still 預估 or missing;
- one next step.

## 11. T0ny's answers (filled in before sending)

```
Connected folders: D:\GitHub\T0ny_vault\大學\課程 · D:\GitHub\T0ny_vault\.obsidian · D:\GitHub\obsidian-grade-tracker
Obsidian version (Settings → About):1.15.1
Also uses Obsidian on Android phone (yes/no):yes
Theme name; mostly light or dark:Primary; mostly light
CAL1「Homework and Quiz 30%」rule (quizzes only / pooled with homework / split e.g. quiz 50% + hw 50%):quizzes account for 17% of the total grade, and homework accounts for 14%.
CAL1 Midterm 2 — taken? score and 確定/預估:77, 確定
PHY1 期中考 score and 確定/預估:94, 確定
PHY1 出席 / 作業 / 小考 scores so far (if any):100, 目前 / 目前沒有要交作業，所以目前應該沒有這個占比 / 83, 目前
Other special rules per course (CAL1 quizzes already known: /12 but 10 = full, best 5 of 7) — LA1 quizzes: how many in total? any dropped? PHY1? :目前沒有
Final total rounded to an integer by the school/teacher? (yes/no):yes
Add semester: "115-1" to PHY1 Index (yes/no):yes
May Claude take screenshots of Obsidian with computer use (yes/no):yes
Hot Reload installed and enabled (yes/no):yes
```
