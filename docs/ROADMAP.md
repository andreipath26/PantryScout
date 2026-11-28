# PantryScout roadmap

## Milestone 1 — Connected client foundation

- [x] Expo / React Native app shell for Android and iOS
- [x] Today, cookbook, pantry, planner, shopping list, and cook-mode views
- [x] Local persistence for personal recipes, pantry, plan, and shopping list
- [x] Manual recipe creation and pasted-text/link inbox
- [x] Pantry matching and first local recipe-creation flow
- [ ] Replace sample content with a first-run onboarding flow
- [ ] Improve generated recipe structure and let the user constrain pantry-only versus allowed missing items

## Milestone 2 — Recipe capture that works in real life

- [ ] Native share sheet / Android intent capture
- [ ] Web recipe-page parser with source and attribution metadata
- [ ] Import review screen with ingredient and instruction confidence
- [ ] Photo and handwritten recipe OCR
- [ ] Social-video import through supported share/content access, with transcript/caption fallbacks
- [ ] Duplicate detection and import error recovery

## Milestone 3 — Household kitchen data

- [ ] Pantry categories, quantity units, freezer/fridge/cupboard locations, and expiry reminders
- [x] Barcode lookup, fridge-photo food labels, and receipt OCR with an editable confirmation step (on-device image processing; barcode product lookup uses Open Food Facts)
- [x] Bundle a multilingual local language model in Android; use it to normalize receipt OCR and suggest pantry-only recipes, with deterministic validation and review
- [ ] Improve receipt-line parsing and validate Lidl, Aldi, Auchan, Carrefour, and other French receipt layouts against a real receipt corpus
- [ ] PDF / retailer-account order import, image-label coverage improvements, expiry suggestions, and pantry location selection
- [ ] Update pantry from cooking and completed shopping lists
- [ ] Preferences, servings, equipment, time budget, hard allergy exclusions, and disliked ingredients
- [ ] Export and restore user data

## Milestone 4 — Planning and collaboration

- [ ] Household accounts and encrypted-in-transit cloud sync
- [ ] Shared cookbooks, pantry, meal plan, and shopping list
- [ ] Meal-plan reuse, leftovers, and ingredient overlap optimization
- [ ] Store/aisle organization and regional units/localization

## Milestone 5 — Release readiness

- [ ] Accessibility pass and localization
- [ ] Privacy disclosures, data deletion/export, and platform permission review
- [ ] Android/iOS release builds and store assets
- [ ] Crash reporting and consent-aware product analytics
- [ ] Device testing, import corpus evaluation, and release checklist


## P0 URGENT — 100x Engineer verification and completion discipline

**Priority: P0 / URGENT. Status: planned; not implemented or verified.** Begin evaluation and integration immediately alongside existing critical work; do not bypass current release gates or change established scope.

Reference: https://github.com/deadinternetstudios/100x-engineer-skill — audit source, license and dependencies before adapting; benchmark claims independently. Prefer native, minimal implementations over mandatory external agent/runtime dependencies.

- [ ] Audit upstream architecture, threat model, license and reproducibility; record adoption/rejection decisions.
- [ ] Translate requirements into executable contracts, invariants and acceptance criteria; use bounded model checking where appropriate and report its limits.
- [ ] Implement mutation and adversarial tests, cross-component integration verification and independent review with explicit findings and remediation.
- [ ] Maintain an authenticated evidence ledger bound to source/dependency/configuration hashes and CI run artifacts; invalidate stale results and distinguish unchecked, failed, stale and verified evidence.
- [ ] Enforce non-bypassable CI completion gates for required evidence; sandbox verification commands, protect against fabricated results, and record exceptions explicitly without silently marking work complete.
- [ ] Use isolated parallel workstreams, incremental verification/caching, resource-aware local reviewers where suitable, and reproducible release reports. Evaluate SMT/TLA+ only where justified.
- [ ] Project-specific scope: Verify on-device OCR, barcode and pantry reconciliation, recipe correctness, privacy, gesture/navigation and UI fidelity; require GitHub APK and device regression evidence. No external inference dependency.
- [ ] Acceptance: demonstrate that intentional defects and stale/missing evidence block completion, independent findings are resolved, and all existing project acceptance gates pass. Record exact commit, environment, test results and limitations; no unsupported readiness claims.
