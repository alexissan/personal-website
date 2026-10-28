# Brand source of truth

The reusable brand kit now lives in `brand/`. Start with `brand/README.md`, `brand/index.html`, and `brand/brand-guide.pdf`. Logos, fonts, colours and printable templates are maintained there. The website uses its exported assets.

## Website implementation notes

Build: `python3 scripts/build-studio.py` regenerates the public pages. `scripts/personal.py` builds the personal homepages and contracting pages. English is the default at `/`; Spanish is at `/es/`. `/en/` remains an English alias with a canonical link to `/`. The homepage features Alexis, selected writing and the Grow book. Contracting and fictional AI demos sit under `/work/` and `/es/work/`. Personal styles live in `assets/studio/personal.css`, with shared styles and menu behaviour in `assets/studio/`. Articles and the book retain their existing language and URLs. Contact opens an email app through a mailto link. No availability or client results are claimed. The older downloadable commercial brand materials are separate from the personal site design.

Verification covers Spanish and English navigation and metadata, desktop and mobile layouts, product dialogs, mobile menu behaviour, contact validation, local routes and assets, JavaScript syntax, and whitespace checks.

## Showcase system

`scripts/build-studio.py` contains the bilingual showcase content models and generates the showcase alongside the homepages. The public routes are `/showcase/`, `/en/showcase/`, plus the bilingual Nexo Mantenimiento, Mesa Clara, Ladera Norte, and Cerrajería Faro case routes. Showcase-specific layout, interaction, product mockups, and images live in `assets/showcase/`.

Every concept without a real client engagement must be visibly labelled `Caso ficticio` or `Fictional case`. Do not add invented results, testimonials, deployment claims, or performance figures. Show human review whenever the proposed workflow affects scheduling, reporting, or invoicing.
