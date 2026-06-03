# Industrial Product Brochure Skill

An agent skill for creating, revising, reviewing, and preparing print-ready industrial product brochures and machinery catalogs.

This skill was distilled from a real multi-page machinery brochure project where the hard parts were not "making pretty images"; they were asset truth, model-photo mapping, machine scale at A4, buyer communication, bilingual typography, approval discipline, and print-shop delivery.

## What It Helps With

- A4 machinery brochure pages
- Product hero pages
- Multi-model catalog pages
- Application/sample pages
- Covers and back covers
- Image-generation workflows with locked product assets
- Print-ready delivery packages

## Install

Copy this folder into your agent skills directory, for example:

```text
~/.codex/skills/industrial-product-brochure
```

or:

```text
~/.agents/skills/industrial-product-brochure
```

Then start a new agent session so the skill metadata is loaded.

## Trigger Examples

```text
I have photos for the next catalog page. Make a preview first.
```

```text
This page has four machines. Keep the model-photo mapping correct and make it A4 print-ready.
```

```text
The page looks good but the machines are too small for print.
```

```text
Prepare the approved brochure pages for a print shop.
```

## Core Ideas

1. Lock the user's assets before designing.
2. Write a manifest before visual production.
3. Design from the buyer's recognition path.
4. Choose a page role and layout archetype.
5. Keep real product images large enough for A4 inspection.
6. Use image generation only where it does not damage product truth.
7. Show previews before masters.
8. Package final delivery as PDF + original images + print instructions.

## Included Files

```text
industrial-product-brochure/
  SKILL.md
  README.md
  LICENSE
  evals/evals.json
  references/
    image-generation.md
    print-prepress.md
    project-lessons.md
  scripts/
    audit_pages.py
```

## Script

Audit image pages before print delivery:

```bash
python scripts/audit_pages.py /path/to/progress-folder --expected-pages 24
```

The script reports page order, pixel size, A4 ratio, approximate print DPI, and missing pages.

## License

MIT.
