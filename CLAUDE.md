# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working in this repository.

## What this repo is

3D-printable enclosures, cases and accessories for SidecarTridge hardware (Atari ST
peripherals). It is a **CAD repository, not a software project**: there is nothing to build,
lint or test. The sources are FreeCAD documents (`.FCStd`); the outputs are STL meshes for
printing.

Designs are licensed CC BY-NC-SA 4.0, copyright GOODDATA LABS SL (see `README.md`).

## Layout

One folder per product. Each usually holds:

- `<NAME>.FCStd` — the parametric FreeCAD model, the source of truth. Most are named
  `*-PARAMETRIC.FCStd`.
- `<NAME>-<BodyLabel>.stl` — meshes exported from the model's PartDesign bodies
  (e.g. `-case-base`, `-case-lid`, `-BASE_BODY`, `-LID_BODY`, button and window inserts).
  The prefix is the `.FCStd` basename, the suffix the body's label in the model.
- `revision.txt` — a single semver line (`v1.0.0`) for the design set.
- `README.md` — product link, product image, file list, and a link to the published STLs
  (Printables, or the SidecarTridge docs site for the Multi-device).

| Folder | Product |
| --- | --- |
| `acsi2stm-compact/` | ACSI2STM Compact (also a 3 mm lid variant, `ACSI2STM-LID-3mm.FCStd`) |
| `acsi2stm-mini/` | ACSI2STM Mini (lid variant with a 3.7 mm hole) |
| `acsi2stm-megast-backplate/` | Mega ST backplate, an add-on for the ACSI2STM Compact (not a product) |
| `DB192IDC20/` | DB19-to-IDC20 adapter |
| `external-usb-c-pd-psu/` | External USB-C PD PSU |
| `internal-usb-c-psu/` | Covers for the AC/rocket-switch openings when the internal USB-C PSU is fitted |
| `multidevice/` | Multi-device v3.3.0 case, plus SELECT and RESET button caps |
| `souffle-keyboard-emulator/` | Souffle IKBD keyboard emulator |
| `st2vga/`, `st2vga-enhanced/` | ST2VGA and ST2VGA Enhanced (`revision.txt` v2.0.0) |
| `logos/` | SidecarTridge logo inlays (20 mm and 40 mm, 2 mm thick). Gitignored: local only, never commit it |

The top-level `README.md` lists every project folder (except `logos/`); keep it in sync.

## Working with FreeCAD files

- `.FCStd` files are ZIP archives (`Document.xml` plus BREP shapes). Edit them in FreeCAD, never
  by rewriting the XML. To *inspect* one without FreeCAD:
  `unzip -p <file>.FCStd Document.xml | grep ...`.
- Most models are saved with FreeCAD 1.1; `external-usb-c-pd-psu`, `internal-usb-c-psu`,
  `logos` and `st2vga` were last saved with 1.0 (`ProgramVersion` in `Document.xml`). Re-saving
  a 1.0 file in 1.1 upgrades it for good; don't open a 1.1 file in an older FreeCAD.
- FreeCAD is installed at `/Applications/FreeCAD.app`; headless Python is
  `/Applications/FreeCAD.app/Contents/Resources/bin/freecadcmd` (not on `PATH`). Use it to read
  parameters or export STLs from a script.
- The `*-PARAMETRIC` models and `MegaST-acsi2stm-backplate` keep their key
  dimensions in a `Spreadsheet` object that sketches reference by alias. Where a spreadsheet
  exists, change the dimension there, not in a sketch constraint bound to it, and recompute.
  The other models (ACSI2STM Compact, DB192IDC20, ST2VGA, ST2VGA Enhanced, USB-C socket, logos)
  have no spreadsheet: their dimensions are sketch constraints.
- After a geometry change, re-export the affected STLs with the existing filenames, so README
  links and Printables uploads stay consistent.
- `*.FCBak` are FreeCAD's automatic backups. They are gitignored; never commit them, and don't
  delete them unless asked (they're the user's undo history).
- Binary diffs are meaningless: describe what changed (which dimension, which body, why) in the
  commit message, since nobody can read it from the diff.

## Editing guardrails

- **STLs are generated, not edited.** Never modify an STL directly; change the `.FCStd` and
  re-export.
- **Commit every `.FCStd` and every exported STL** (except under the gitignored `logos/`). A
  README may link to the STLs in its folder, and those links only work on GitHub if the STLs
  are committed. Printables and the docs site host copies too; they don't replace the ones here.
- Fit and tolerances (lid clearances, connector openings, button holes) are tuned by printing
  and test-fitting on real hardware. Don't "correct" a value that looks odd; ask first.
- Bump `revision.txt` only when asked, or when a change alters what the user prints.
- A new product follows the existing pattern: its own folder, `<NAME>.FCStd`, `revision.txt`,
  `README.md`, and a line in the top-level `README.md`.

---

## Working style

These behavioral guidelines bias toward caution over speed. For trivial tasks, use judgment.

### 1. Think before changing

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity first

Minimum change that solves the problem. Nothing speculative.
- No features beyond what was asked.
- No extra parameters, variants or "configurability" that wasn't requested.
- No new scripts or tooling for a one-off task.
- If the change is bigger than the problem, rewrite it smaller.

Ask: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical changes

Touch only what you must. Clean up only your own mess.
- Don't "improve" adjacent dimensions, files, READMEs or formatting.
- Don't refactor models that aren't broken.
- Match existing naming and structure, even if you'd do it differently.
- If you notice something unrelated that looks wrong, mention it — don't change it.

The test: every changed line (or parameter) should trace directly to the user's request.

### 4. Goal-driven execution

Define success criteria. Loop until verified.
- "Widen the opening" → the spreadsheet value changes, the model recomputes without errors,
  and the exported STL reflects the new size.
- "Add a README" → every file it lists exists and every link resolves.

For multi-step tasks, state a brief plan with a verification check per step. Physical fit can
only be verified by printing: say so rather than claiming it fits.

### 5. No AI attribution

Never add AI-tool attribution to commits, PR descriptions, READMEs, model comments, or any
other artifact. This means **no**:
- "Generated with Claude Code", "Co-authored by Claude", "Made with ChatGPT", or any similar
  phrasing.
- `Co-Authored-By: Claude …`, `Co-Authored-By: ChatGPT …`, or any other AI co-author trailer.
- "AI-assisted", "written with the help of an LLM", etc., in comments or notes.

Write the message as the human author. Do not mention AI tools used to produce the work.

---

Keep this file updated when new repo-specific conventions or FreeCAD gotchas are discovered.
