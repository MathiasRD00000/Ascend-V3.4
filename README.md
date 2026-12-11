# ASCEND 3.4 — Personal workspace

ASCEND 3.4 builds directly on the existing ASCEND 3.3 local-first application. It keeps the original routines, wellness notes, wardrobe, collection, goals, skincare notes, local backup flow, multi-interest personalization and saved guide progress while introducing a warmer multi-palette visual system and a redesigned chapter-based learning experience.

## Run it

This is a static browser app with no build step and no backend.

1. Extract the ZIP file.
2. Open `index.html` in a modern browser, or publish the folder to a static host such as GitHub Pages.
3. Existing ASCEND data is retained in the same browser through the `ascend-progress-v1` local-storage key.
4. Open **Settings → Choose an appearance** to select one of the six color palettes.

## What is new in 3.4

- **Six coordinated color palettes:** Ember, Lavender, Forest, Sandstone, Midnight and Rose. Palette choices persist locally and work with the existing light/dark preference.
- **Clearer visual hierarchy:** warmer neutral surfaces, more readable body text, better heading sizes, clearer section labels and more balanced page spacing.
- **Improved screen layouts:** wider desktop content, more proportionate cards, responsive grids, and dedicated reading layouts for long guides rather than squeezing everything into one narrow panel.
- **Guide library redesign:** category filters, status filters (not started, in progress, completed, saved), search across guide text, sorting, and responsive guide cards.
- **Chapter-based learning pages:** each of the 13 guides now has a structured learning path with overview, understanding, preparation, approaches, step-by-step instructions, routines, mistakes, expectations, troubleshooting, support guidance, FAQs and related guides.
- **More useful step explanations:** the existing checklists now include why each step matters and a practical tip. Existing step progress remains tied to the original guide IDs.
- **Reading navigation:** a chapter index, progress panel, persistent last-opened chapter, clear return navigation and saved-guide actions.
- **Mobile navigation:** compact primary navigation with a grouped More menu containing the rest of the app's sections.
- **Preserved V3.3 features:** multiple selected interests, one Main Focus, personalized overview, onboarding and replay, routines, wellness, grooming notes, style, goals, product collection, guide completion, bookmarks, reduced motion, and JSON backup import/export.
- **Future photo feature:** the existing architecture documentation remains in place. There is still no active image uploader, scanner, AI endpoint or photo storage.

## Files

- `index.html` — application shell and stylesheet/script loading.
- `styles.css` — original ASCEND visual foundation.
- `app.js` — original local-first application behavior and data migration.
- `guide-catalog.js` — the 13 subject-specific guide records.
- `v3.js` and `v3.css` — V3.3 personalization, onboarding, guide progress and interface foundation.
- `v34.js` — V3.4 palettes, redesigned guide library, chapter-based guide reader and mobile More menu.
- `v34.css` — V3.4 design tokens, color themes, responsive layouts and reading experience.
- `docs/PHOTO-ANALYSIS-ARCHITECTURE.md` — future photo feature design and privacy requirements.
- `docs/TEST-CHECKLIST.md` — manual acceptance checklist for V3.4.
- `docs/V3.4-CHANGELOG.md` — summary of this release.

## Data and privacy

- Existing app data remains in `localStorage` under `ascend-progress-v1`; V3.4 extends that data structure rather than replacing it.
- Selected interests, Main Focus, onboarding completion, guide step progress, saved guides, recent guides, last-opened guide chapter, settings and appearance palette are stored locally in the same browser.
- Existing V3.3 backup data remains importable. Export a new JSON backup before clearing browser data or changing browsers.
- No account, analytics, server, AI model, photo upload or image storage is included.
- Editorial photographs still load from Unsplash and therefore need an internet connection. Core navigation, guides and stored information do not depend on those photographs.

## Health and wellbeing content

Guides are general educational information, not diagnoses or personalized medical advice. They avoid appearance scoring, body comparisons, extreme exercise targets, restrictive eating advice and guaranteed outcomes. For persistent, painful or concerning symptoms, ask a trusted adult and a qualified healthcare professional.

## Compatibility

The project remains a static vanilla-JavaScript app so it can run without a package manager, build pipeline or backend. No GitHub repository or main branch is modified by this ZIP workflow.
