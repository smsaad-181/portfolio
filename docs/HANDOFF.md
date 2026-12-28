# Handoff — start here

Read this first instead of re-exploring the code. Update it (and push) after
every finished task. Public repo: no secrets, private emails or private links.

**Last updated:** 2026-12-18 · **Last commit:** `git log -1`

## 1. State

| | |
|---|---|
| Live | https://smsaad-181.github.io/portfolio/ — deploys on every push to `main` (~3 min) |
| Local | `npm run build:site` → `npm run preview` → http://localhost:4321/portfolio/ (or `npm run dev`) |
| Gates (all must pass) | `npm run check` 0/0/0 · `build:site` · `check:links` 0 broken · `check:drafts` · `audit:pages` 0 (needs preview running) |
| Design | `docs/DESIGN-SYSTEM.md` — "Midnight Lab": Saad's violet identity made premium (one accent, gradient in few places, Rubik + mono labels, shared classes in `global.css`) |
| Rules | `CLAUDE.md`. Colours only in `src/styles/tokens.css`. Content = files in `src/content/` (no CMS). Never invent facts. `.kiro/` was removed 28 Dec 2026 (restore: `git checkout 8a6d2ba -- .kiro`). |

## 2. Saad's decisions (don't undo without asking)

- Name "Sultan Mahmud Saad"; title "Embedded Engineer & PCB Designer"; company "SIoT — Southern Innovation of Technology".
- Hero: name on one line, graduation photo (`src/assets/profile/hero-photo.jpg`) in a gradient ring + current-role card (no availability card on Home, Saad 28 Dec; the badge stays on About and Contact, from `availability` in `saad.json`); buttons "View projects" + "Download CV" (28 Dec, was "About me"); short intro from `heroIntro` in `saad.json`. About uses the same photo.
- No "Prototype"/status labels anywhere; no "See it in" links in "What I do".
- **Projects page + project cards = the pre-redesign version** (grid of all 16 cards; he preferred it to the featured+table design, 28 Nov). Project detail pages keep the redesign.
- Resume page = exact copy of his LaTeX PDF; phone + referees published (only in `src/content/resume/cv.json`).
- Pink/violet look, circuit background small and dim, page transition ~1 s (he asked for it).

## 3. Open

**Questions waiting for Saad** (asked 28 Nov):
1. ~~Primary hero button "View projects"~~ done 28 Dec.
2. Faster page transition (start loading during the cover)?
3. ~~Shorter hero text~~ done 28 Dec (`heroIntro`).
4. ~~Compact Home timeline~~ done 28 Dec (no bullets or certifications on Home).
5. Dashboard screenshots with empty data ("Connecting…", "–") — real screenshots or hide?
6. OK that the "Current role" box was removed from Home's About section?
7. A second (workbench/professional) photo for one of Home/About?
8. Previous version of the project detail pages too?
9. (28 Dec) Who issued EOSH, Fire Safety Training and IPS Training? Needed before adding their logos (check each issuer's logo policy; IOSH forbids individual use).

**Waiting on Saad (manual):** purge old commits (he deletes the repo, says "deleted" → recreate, push, make public, `gh api -X POST repos/smsaad-181/portfolio/pages -f build_type=workflow`) · Web3Forms key → secret `WEB3FORMS_KEY` · publish/review 3 blog drafts · `docs/FACT-CHECK.md` answers · LinkedIn preview check.

**Acqua Node V1.3 (added 18 Dec):** add a GitHub link only if Saad makes `acqua_node_V1.3` public · after he re-exports the V1.3 BOM with SRD-05VDC-SL-C, regenerate `scripts/pcb3d/pcbfacts/acqua-node-v1-3-bom.md` (drop its Note line) and rerun `node scripts/pcb3d/convert-boards.mjs <portfolio-dir> acqua-node/v1-3` · when a V1.4 board exists, add it the same way (manifest board entry with a new `key`, `versions`, `models`, `gallery` in `acqua-node.mdx`).

**Optional for Claude:** Phase 7 qa-reviewer on the live site (`docs/PLAN-v2.md`); Home Lighthouse ≥ 95; BoardViewer keyboard pan.

## 4. Know before you start

- **Map:** pages `src/pages/` (index = Home, `projects/[slug].astro` = case study) · shared UI `src/components/` (Nav, Footer, ProjectCard, SectionHeading, SkillLogo, BoardViewer, CircuitField, PageTransition) · layout + head scripts `src/layouts/BaseLayout.astro` · tokens `src/styles/tokens.css` · shared classes `src/styles/global.css` · schema `src/content.config.ts` · URL helpers `src/lib/urls.ts` · tag casing `src/lib/tags.ts`.
- **CV update:** latest CV = private repo `smsaad-181/Saad-CV` (also `D:\CV\CV`). Clone to scratch → diff `main.tex` vs `src/content/resume/cv.json` → update JSON word for word (`--`→"–", `\textbf{x}`→`**x**`) → `npm run cv:import -- "<pdf>"` → build → compare line breaks with the PDF.
- **Big UI work that went well:** research → design-system doc → parallel agents that each own separate files, all previewing one `npm run dev` (hot reload) → 4 read-only reviewers (visual, UX, layout metrics, qa-reviewer) → apply safe fixes → owner decides the rest. Reviewers measure the built site on 4321; run fix agents on another dev port (4322) so they don't disturb them.
- **Tool quirks (Windows):** write multi-line scripts with the Write tool, not bash heredocs/`node -e` (backslashes and quotes get mangled; a `\S` became `S` once). After `git stash`/checkout files may be CRLF → strip `\r` before scripted string edits. `set -o pipefail` before outward commands. Stage files by name. Stuck port: `netstat -ano | grep 4321` → `taskkill //PID <pid> //T //F`. Playwright: `innerWidth` only inside `page.evaluate`; full-page screenshots go blank below the fold (shoot per viewport).
- **3D pipeline:** `scripts/pcb3d/` (tools in git-ignored `pcbtools/`), one board at a time, `node --max-old-space-size=3000`. `D:\SAAD\PCB` no longer exists (Dec 2026): boards are now under `D:\SAAD\Easy Eda\PCB\` and `D:\SAAD\Borgo_LAB\`; manifest image `from` paths may be absolute. Never put a private repo URL in the manifest (this repo is public).
- **Local-only skills** (in `.git/info/exclude`): `.claude/skills/web-design-guidelines/`, `.claude/skills/emil-*/`.

## 5. Log (newest first)

- **2026-12-28** — Home polish (Saad approved): short hero intro, "View projects" main button, compact experience/education timeline, neutral "n versions" badge on project cards, shorter Projects intro, even hero buttons on phones.
- **2026-12-28** — UI polish with the `frontend-design` + `frontend-ui-engineering` skills (local-only in `.claude/skills/`, git-excluded): removed every "// label" eyebrow and all-caps mono labels site-wide (Rubik sentence case; mono only for tags), neutral version chips. About: no availability badge, bio as titled rows (`bioTitles` in `saad.json`; Saad rejected a facts/icons version), one aligned grid, SSC school logo (from bpghs.edu.bd), even certification grid, phone location-line clip fixed. See `docs/DESIGN-SYSTEM.md` rule 3. Certification logos: IOSH policy forbids individuals using its logo; issuers of EOSH, Fire Safety and IPS unknown — ask Saad.
- **2026-12-28** — Home hero: removed the "Open to hardware / embedded roles · Dhaka or remote" card under the photo (Saad, `6a197d7`), briefly removed from About and Contact too (`cbe3d59`), then restored there at Saad's request. Project folder is now `D:\Portfolio\portfolio` (was `D:\Portfolio\portfolio-kiro-scaffold\portfolio`). Drive D (Toshiba HDD, disk 1) logged disk errors (Event 51) and failed reads until a restart — keep work pushed.
- **2026-12-28** — Removed the old Kiro folder `.kiro/` (its rules were already in `CLAUDE.md`, `.claude/` and `docs/spec/`); references updated. Restore with `git checkout 8a6d2ba -- .kiro`.
- **2026-12-18** — Acqua Node: added V1.3 (ESP32-C3, 2 relays, JSN-SR04T) as a second version beside V1.2, like Home Automation (versions, gallery, 3D model `models/acqua-node/v1-3.glb`). Facts from the V1.3 README. Relays shown as SRD-05VDC-SL-C (schematic); the V1.3 BOM export still says 24 V. The V1.3 repo is private, so the site has no link to it.
- **2026-11-28** — Premium redesign "Midnight Lab" of the whole site (`1381bb4`), then Projects page + cards restored to the previous version at Saad's request (`234593c`). Pushed with this handoff.
- **2026-11-27** — Removed "See it in" + all status badges (`6f14d39`); hero redesign with photo circle (`de5c185`); resume synced to latest CV, SIoT name (`57d750d`); 4-agent UI fixes + Journey logos (`8576669`).
- **2026-11-26** — Name/title/company site-wide, skills with official logos (`740ef38`); TinaCMS removed (`1ed1e37`); resume = exact PDF copy with Bitstream Charter (`8858f2d`, `62c5ac5`).
- **2026-11-21…25** — Feedback round, 3D boards, circuit background, page transition, motion polish, resume rebuilt (see `git log`).
