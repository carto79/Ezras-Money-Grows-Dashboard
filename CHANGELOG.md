# Changelog

All notable changes to the Kids Money Dashboard are documented here.

## [4.0.0] — 2026-07-07

### Added
- **Trump Account type** — New account category with a custom gold "T" SVG icon (`assets/gold-t.svg`).
- **Schema versioning** — `appState.version` field (set to `4`) stamped on every save, with a `migrateState()` pipeline that safely upgrades data from any prior schema.
- **Inter font** — Replaced Comic Sans MS body font with Inter (Google Fonts) for a modern, premium look. Comic Sans retained inside form inputs and chart labels for kid-friendly feel.
- **CSS custom properties** — Design tokens (`--bg-primary`, `--bg-secondary`, `--accent-primary`, `--accent-secondary`) for consistent theming.
- **Glassmorphism card effects** — `backdrop-filter: blur(12px) saturate(150%)` on account card faces.
- **Focus-visible outlines** — All buttons and the back-button now show a 3px accent ring on keyboard focus.
- **ARIA enhancements** — `role="img"` + `aria-label` on all `<canvas>` charts; `role="region"` on header; `aria-label` on action buttons.
- **Mobile tap-target sizing** — `min-height: 48px; min-width: 48px` on buttons at ≤768px.
- **`getLocalDateStr()` helper** — Generates `YYYY-MM-DD` from the user's local timezone instead of UTC.
- **`getTextIcon(type)` helper** — Returns a Unicode emoji for any account type, including 🟡 for Trump Account. Used in text exports to avoid raw HTML in downloads.
- **`migrateState(saved)` function** — Strips legacy `.icon` property from saved accounts, ensures every account has `id`, `name`, and `type`, and validates history arrays.

### Changed
- **Account data schema** — The `.icon` property is no longer persisted in `appState.accounts`. Icons are resolved dynamically at render time via `getAccountIcon(type)`.
- **Date stamping** — `saveSetup()` and `updateBalance()` now use `getLocalDateStr()` instead of `new Date().toISOString().split('T')[0]`, fixing a timezone bug where late-night saves in North America logged under the next UTC day.
- **Text file export** — `downloadText()` now calls `getTextIcon(acc.type)` instead of reading `acc.icon`, preventing raw `<img>` HTML from appearing in exported `.txt` files.
- **Setup dropdown** — Account type `<select>` in settings now uses `getTextIcon()` for option labels, fixing the "Trump Account null" display bug.
- **Back button touch target** — Increased from 30×30px to 44×44px.
- **Accounts grid** — `minmax(350px)` → `minmax(280px)` to eliminate horizontal scroll on 375px viewports.

### Fixed
- **"Trump Account null" bug** — The setup dropdown and card icon rendered the literal string `null` because `ACCOUNT_TYPES` had `icon: null` for Trump Account and the template used `a.icon` directly. All icon rendering now routes through helper functions.
- **Duplicate CSS properties in `body`** — Removed duplicated `background`, `font-family`, `color`, `padding`, and `min-height` declarations introduced by prior edits.
- **Invalid `tabindex` in CSS** — Removed `tabindex="0"` that was erroneously placed inside the `#setupModal` CSS block instead of the HTML element.
- **Missing `.gold-t-icon` CSS** — Added sizing rules so the SVG `<img>` scales correctly within the 3em account-icon container.
- **Missing `assets/gold-t.svg`** — The SVG file was only created in the artifact directory, not the project directory. Now correctly placed at `assets/gold-t.svg`.

### Security
- **SEO & JSON-LD** — Canonical URL, Open Graph tags, and `WebApplication` structured data added (carried forward from RC).
- **Privacy footer** — COPPA-friendly "Privacy Promise" disclosure in footer (carried forward from RC).

---

## [3.x] — Prior Releases

Initial Kids Money Dashboard with allowance tracking, flip cards with growth charts, pie/bar charts, millionaire calculator, text/CSV export, and local-only data storage.
