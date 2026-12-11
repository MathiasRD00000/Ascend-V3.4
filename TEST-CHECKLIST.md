# ASCEND 3.4 test checklist

## Compatibility and existing data
- [ ] Open an existing V3.3 browser profile and confirm routines, goals, products, outfits, notes, selected interests and guide progress remain available.
- [ ] Confirm V3.3 JSON backups can still be imported.
- [ ] Export a backup and confirm it includes V3.4 palette preferences and existing guide progress.
- [ ] Reset data only after confirmation; confirm the palette returns to Ember and onboarding behaves as intended.

## Appearance themes
- [ ] Settings shows Ember, Lavender, Forest, Sandstone, Midnight and Rose.
- [ ] Selecting a theme immediately updates the interface.
- [ ] Theme selection persists after refresh.
- [ ] Light/dark mode still works with every palette.
- [ ] Text contrast and focus states remain readable in all combinations.

## Navigation and responsive layout
- [ ] Desktop sidebar retains access to all original sections, My Focus and Guide Library.
- [ ] Mobile bottom navigation shows Home, Guides, Routines, Care and More.
- [ ] More menu lists the remaining sections and closes after navigation.
- [ ] Test 1440px, 1024px, 768px, 390px and 360px widths.
- [ ] No horizontal page overflow appears at mobile widths.
- [ ] Cards, filters, settings and guide content remain readable.

## Guide library
- [ ] All 13 guides appear.
- [ ] Search filters titles, categories, summaries and guide terms.
- [ ] Category filters work.
- [ ] Status filters work for not started, in progress, completed and saved.
- [ ] A-to-Z, progress and not-started sorting work.
- [ ] Saved state is reflected in the guide card and saved library.

## Chapter-based guide reader
- [ ] All 13 guides open their matching content.
- [ ] The guide reader shows overview, understanding, preparation, approaches, step-by-step guidance, routines, mistakes, expectations, troubleshooting, support, FAQs and related guides.
- [ ] Chapter navigation scrolls to the matching section.
- [ ] The last selected chapter is retained when reopening a guide.
- [ ] Step checkboxes update progress and preserve the current reading position.
- [ ] Saving, unsaving, resetting progress and marking complete work.
- [ ] Related guide cards open the expected guide.
- [ ] Guidance remains general, age-appropriate and non-diagnostic.

## Existing features and quality
- [ ] Onboarding still appears only when not completed and can be replayed in Settings.
- [ ] Dashboard personalization and Main Focus remain functional.
- [ ] Routine checklists, goals, collection, wardrobe and notes still work.
- [ ] Reduced-motion settings suppress decorative transitions.
- [ ] No uncaught JavaScript errors appear in the browser console.
- [ ] No image upload, scanner, AI endpoint or photo storage is enabled.
