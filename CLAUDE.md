# Wraith

All-in-one mount controller on a Raspberry Pi Compute Module 5 — in design phase: no code, no
hardware files, no test suite yet. What the product is meant to do is described only in `README.md`
and `9_Assets/zurp.yml`.

## Stack

Planned hardware, as written in `README.md` and `9_Assets/zurp.yml`: a Raspberry Pi Compute Module 5
running mount control, the imaging pipeline, the astrometry solver and a web UI on one board. No
software language or framework is chosen in the repository yet — do not pick one unless a brief
says so.

## Conventions

- `README.md`, `9_Assets/`, `LICENSE`, `LICENSE-HARDWARE` and `.github/workflows/zurp-site.yml` are the
  showcase, kept consistent by the zUrp-Astronomics organisation across all its products: a project
  ticket does not touch them, save for the two exceptions below.
- Exception — a ticket whose object is to align this repository on the organisation's README kit
  (folder `readme-kit/` of `zUrp-Astronomics/.github`:
  https://github.com/zUrp-Astronomics/.github/tree/main/readme-kit) may write the copies that kit
  provides, and only them — today the header and footer blocks of `README.md`,
  `.github/workflows/zurp-site.yml` and the check line of `.gitea/workflows/ci.yml`. It pastes each
  template as is, without any retouch: the site of the organisation compares them byte for byte with
  the kit and reports every difference. The rest of the showcase stays untouched, even in that
  ticket; a ticket with any other object does not use this exception.
- `.gitea/workflows/ci.yml` is not part of the showcase, but its `node --input-type=module -e '…'`
  line (today in the step "Check of zUrp-Astronomics") is a copy of the kit: it is not edited
  outside such an alignment ticket. The step that carries it — its name, its place, its job — is the
  project's: a ticket may move or rename them, as long as the line stays as is, in a job that has
  checked the repository out.
- Exception — the product sheet `9_Assets/zurp.yml`, read by the organisation's website, and the
  poster, the image file that its `poster:` field names, are Wraith's own content: they change when
  the human decides so. A ticket whose brief carries a decision of the human on the sheet, on the
  poster or on both may modify what that decision covers, and only that; a decision on the poster
  also covers the lines of the sheet that describe the image. The other files of `9_Assets/` and the
  rest of the showcase stay untouched, even in that ticket. The sheet and the poster follow the
  organisation's norm for a product sheet, section 9 of the README kit's guide:
  https://github.com/zUrp-Astronomics/.github/blob/main/readme-kit/README.md — follow it, do not
  restate it here. A ticket whose brief carries no such decision touches neither of them.
- The `0_` to `9_` folder tree and the naming of board files are defined by the organisation in the
  section "Arborescence et nommage des dépôts produit" of its README kit:
  https://github.com/zUrp-Astronomics/.github/blob/main/readme-kit/README.md — follow it, do not
  restate it here.

## Gotchas

- CI (`.gitea/workflows/ci.yml`) runs only the green placeholder job `no-harness-yet`: a green CI
  proves nothing about the code. The ticket that brings the first test suite replaces that step with
  the real command and adds `## Test` (the identical command) and `## Harness` (the suite's paths)
  to this file.
