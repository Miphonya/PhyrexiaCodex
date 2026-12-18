# šotm

**šotm** is a personal Magic: The Gathering collection and deck manager. It is a static, local-first web application with no account required.

The French-language interface features light and dark porcelain themes inspired by biomechanical architecture. The application uses its original emblem alongside a Phyrexian wordmark (`public/app/sotm/wordmark.svg`). The wordmark is the previously used vector adaptation, rather than the original supplied image. The accessible name and image fallback remain **šotm**.

## Features

- **Collection management:** Track individual printings, quantities, languages, finishes, conditions, signatures, alterations, and notes.
- **Set tracking:** Browse sets, follow completion progress, and identify missing printings.
- **Card search and bulk import:** Search Scryfall or add multiple cards from a formatted list.
- **Deck management:** Build decks independently of your collection, check supported format rules, and optionally include deck cards in collection totals.
- **Trading:** Automatically identify duplicate copies available for trade or manage trade quantities manually.
- **Pricing:** View indicative card values in CHF, EUR, or USD.
- **Local storage:** Keep your collection and preferences in your browser, with JSON backup and restore support.
- **Responsive interface:** Use the application on desktop or mobile, with keyboard navigation and reduced-motion support.

> Photo capture, image import, OCR, and the optional enhanced recognition mode are currently disabled. Their source modules are retained for potential future development.

## Getting started

### Requirements

- Node.js 22.12+ or 24
- npm

### Local development

From the repository root:

```sh
cd app/sotm
npm ci
npm run dev
npm test
npm run build
```

Cloud development tasks use the existing checkout; no additional Git worktree is required.

### GitHub Pages deployment

The application source and tooling are located in `app/sotm/`. Only `index.html` and Git/GitHub metadata remain at the repository root.

The workflow at `.github/workflows/deploy.yml` runs the tests, builds the application from `app/sotm`, and publishes `app/sotm/dist` to GitHub Pages on every push to `main`. It also provides a downloadable `sotm-site` build artifact.

1. In the GitHub repository, open **Settings → Pages → Build and deployment**.
2. Select **GitHub Actions** as the deployment source.
3. Open **Actions → Validate and deploy Pages** to monitor the workflow, or select **Run workflow** on the `main` branch.

Once deployment succeeds, the application is available at:

https://miphonya.github.io/PhyrexiaCodex/

No source directory or `gh-pages` branch needs to be selected. GitHub Actions publishes the compiled files.

### Alternative static hosting

Run `npm run build` from `app/sotm`, then publish the **contents** of `app/sotm/dist/` to your preferred static host.

```text
index.html
sw.js                 # Root service worker loader for offline navigation
app/sotm/
  assets/             # Compiled JavaScript and CSS
  logo.svg
  wordmark.svg
  favicon.svg
  fonts/
  ocr/
  sw.js               # Main service worker
```

The root-level `sw.js` is required so the service worker can control the root index for offline access. Without a custom `Service-Worker-Allowed` response header, a service worker located only in `app/sotm/` cannot control the root index.

Relative asset paths and hash-based routing support deployment at either a domain root or a subdirectory. Do not publish the raw source files: the source index references a TypeScript entry point that must be compiled by Vite. During development, `npm run dev` serves the source index directly from the repository root.

Existing collection data remains available as long as the origin (protocol, hostname, and port) remains unchanged. Export and reimport a JSON backup before moving to another origin.

## Application guide

### Initial setup and preferences

On the first launch in a browser, a five-step onboarding flow explains local storage and catalogue requests, and lets the user choose the theme, currency, and default language for new copies. Preferences are saved together in the final step.

Completed onboarding does not reappear on reload. Users upgrading from earlier versions complete the new onboarding once while retaining their existing collection and settings. Importing an older backup does not restart completed onboarding.

French is the default language for newly added copies. This preference is preselected in the card editor and applied to bulk imports. It does not change existing copies or the names and images supplied by Scryfall. Physical card language and catalogue language are independent; each owned lot can be edited individually.

CHF is the default currency, with EUR and USD also available. Currency is selected during onboarding or in Settings, not in the top navigation bar.

### Collection and set tracking

The set list is provided by Scryfall. Set progress compares the number of distinct owned printings with the set's Scryfall `card_count`, rather than counting unique Oracle cards. The denominator may include variants or products excluded by the paper-card filter, so this metric represents catalogue coverage rather than a universal definition of set completion.

The **Tracked sets only** preference is persisted in IndexedDB across navigation and reloads. Within a set, missing printings are dimmed and marked as missing. The ownership filter supports all, owned, and missing cards.

Set catalogues use natural collector-number ordering (`1`, `2`, `10`, `10a`). The primary controls are search, ownership, rarity, and sorting; colour and type are available under additional filters.

The global collection view displays the set filter with each set's name and code. In search results, the set filter is available under advanced options when multiple sets are present. It is hidden when browsing a single set. Finish is an attribute selected during card entry, not a standalone filter.

### Card search and editing

Search supports Scryfall query syntax, autocomplete, printing selection, and pagination. Filters apply to the currently loaded results. To select a specific localized printing, use a query such as `lang:fr`.

In the card search, selecting a card image opens the add form. In a set or the global collection, selecting an owned printing opens its lots for editing or confirmed deletion; selecting a missing printing opens the add form. The dedicated add (+) button remains available, and card images are keyboard-accessible.

Double-faced cards may have type information only on their individual faces. The type filter accounts for this without requiring a top-level type field.

The Add / Scan screen currently supports two methods: **By name** and **By list**. Only the active form is displayed, and the last-used method is persisted in local preferences and backups. A previously saved photo-mode preference now falls back to By name without changing any existing lots.

Deleting a lot from a card's details closes both the confirmation and its parent management dialog, preventing stacked overlays or blocked navigation. When lot management is displayed directly on the page, only the confirmation closes.

### Bulk card import

In Add / Scan, paste one card per line using the following format:

```text
1 Elesh Norn, Mother of Machines (ONE) 10 *F*
2 Elesh Norn, Mother of Machines (ONE) 10
```

- `*F*`: foil
- `*E*`: etched foil
- No marker: non-foil

Escaped markers such as `\*F\*` are also accepted.

Printings are resolved by set code and collector number in batches of up to 75, reusing cached English printings where available. The preview validates the card name, printing, and requested finish. Any error prevents the entire import.

The importer accepts canonical English names, official French names, and translations in the application's configured default language. When a name differs from the canonical name, Scryfall translations are fetched in batches of ten printings and checked against the supplied name, set, collector number, and Oracle identity. Verified aliases are cached for 30 days for offline reuse. Approximate matches are never accepted automatically.

Select a shared card condition and confirm the import. Each line creates an owned lot using the configured default language, with no signature or alteration and an initial manual trade quantity of zero. Automatic duplicate detection is applied when enabled.

Each analysis supports up to 1,000 lines. An individual confirmation cannot be submitted twice; analyzing the same list again intentionally creates new copies. To restore a backup without duplicating quantities, use JSON import in Settings instead.

### Trading

The Trades page displays copies available for trade. Automatic duplicate detection is enabled by default and retains one copy per unique combination of set and collector number, regardless of language or condition.

The retained copy is chosen as follows:

1. Prefer foil or etched copies.
2. For equivalent finishes, retain the oldest lot.
3. Offer the remaining copies for trade.

Cards with the same name but different collector numbers or sets remain distinct, including regular and full-art basic lands. Alphanumeric collector numbers are preserved without numeric conversion. The calculation prioritizes the set and collector number from the printing's Scryfall metadata over potentially outdated values stored in a lot. Double-named cards count as a single copy.

Deck entries are excluded from trading, even when included in collection totals. Automatic trade suggestions show the total quantity of the printing and a breakdown of the affected lots. Manual trade markings are explicitly identified.

The `autoTradeDuplicates` preference defaults to `true`, including for older settings. When enabled, add and edit forms show an automatic preview and disable the manual trade field. Duplicate suggestions are recalculated immediately after additions, bulk imports, quantity changes, and deletions, without modifying owned quantities or deck assignments.

Automatic trading is a derived view, not a separate collection. Stored manual quantities are preserved and become editable again when automatic detection is disabled. Changing a trade quantity alone never changes the quantity owned.

### Bulk editing

In the global collection and individual set catalogues, **Select cards** enables selection checkboxes for owned printings. Selecting a card image also toggles its selection. **Select all (displayed cards)** respects active filters. Selected cards that become hidden remain selected, and their count is displayed. Missing cards cannot be selected.

The bulk-edit dialog previews the selected printings, affected collection lots, and affected deck entries when deck counting is enabled. Only explicitly selected fields are updated:

- Language, finish, and condition
- Quantity per lot or deck entry
- Signature, alteration, and notes
- Manual trade quantity, when automatic trading is disabled (collection lots only)

All other attributes remain unchanged. Reducing an owned quantity also caps the existing manual trade quantity.

All affected records are validated before writing in a single IndexedDB transaction. An unavailable finish, a commander quantity other than one, or an excessive trade quantity cancels the entire operation. Editing deck entries never creates additional collection lots, and records deleted after the dialog was opened are not recreated.

### Mobile interface

The mobile layout uses touch-friendly controls, readable input fields without forced zoom, a compact header, floating bottom navigation with safe-area spacing, horizontal set cards, and bottom-sheet dialogs.

In the global collection, detailed lot management is available through the **Manage my copies** action, keeping the card grid prominent.

The primary navigation order is Collection → Decks → Trades → Scan. Settings is separated at the bottom on desktop and remains accessible through mobile navigation. The Phyrexian wordmark is displayed independently of the original emblem, replacing the earlier experimental font.

## Deck management

### Supported formats and deck organisation

Decks are stored independently of the collection. Supported formats include:

- Commander
- Standard
- Pioneer
- Modern
- Legacy
- Vintage
- Pauper
- Duel Commander
- Standard Brawl (60 cards)

IndexedDB schema version 2 introduces a `decks` table without modifying existing collection lots. Every deck entry retains its own Scryfall metadata snapshot. Adding cards to a deck does not create collection lots or populate the collection catalogue. Clearing the catalogue cache preserves decks; a complete local reset removes them.

The commander is selected separately and supplies the deck cover image. A second commander may be added for compatible abilities, including Partner, Partner with, Friends forever, Choose a Background, and Doctor's companion. The first commander provides the cover.

Card quantities can be edited directly in the deck list. Removing an entry or deleting a deck requires confirmation. Constructed formats support a sideboard. Changing the format preserves the list and moves commanders to the main deck if the new format does not use them. Local notes and plain-text deck exports are also supported.

The search field on the Decks home screen filters decks containing the entered card name, ignoring case and accents. It searches the main deck, commanders, and sideboard. The card picker's Scryfall search also supports standard query syntax, such as `!"Plains"`.

A deck can be deleted from its card on the Decks home screen or from the top of its detail page. Deletion removes only the deck and any copies included through optional collection counting; directly owned collection lots remain unchanged.

### Card attributes and deck import

Selecting a card in the deck picker opens a configuration form before addition. The form supports quantity, language (using the application default initially), available finish, condition, signature, alteration, and notes. Commanders use the same form with their quantity fixed at one. Entry attributes and commander attributes can be edited later.

Entries representing the same printing remain separate when their attributes differ. Legality checks and duplicate limits continue to count by Oracle identity, regardless of language or finish.

Deck list import uses the same parser as collection import:

```text
1 Elesh Norn, Mother of Machines (ONE) 10 *F*
```

Use `*E*` for etched foil or omit the marker for non-foil. The preview validates the printing, card name, and finish. The destination can be the main deck or, when supported by the format, the sideboard. Commanders must be selected separately.

Shared language, condition, signature, alteration, and notes are applied during import and can later be edited per entry. Writes are atomic, and the preview identifier prevents duplicate confirmation. Imports do not create collection lots or add records to the collection catalogue.

Attributes are preserved in JSON backups and in the optional collection projection. Plain-text exports preserve finish markers.

### Format legality checks

The legality checker uses the Scryfall `legalities` data stored with each card, together with:

- Deck size and card-count limits across printings and zones, using Oracle identity
- Vintage restrictions
- Explicit card-count exceptions and basic land rules
- Sideboard rules
- General commander eligibility and colour identity

Missing rule data is flagged. **Refresh rules** reloads card metadata in batches of 75 without overwriting concurrent deck edits. The age of the stored metadata snapshots is displayed.

The checker is informational and does not constitute official deck validation. Companion rules, commander-specific bans in certain formats, individual interactions, and special exceptions may still require manual review.

### Commander brackets

Commander brackets are **self-declared by the user** and are never automatically certified.

The `is:gamechanger` list is fetched from Scryfall on demand, timestamped, and stored locally. The application uses the following reference thresholds: zero Game Changers for brackets 1 and 2, and no more than three for bracket 3.

The application prompts users to review early-game combos, chained extra turns, and mass land denial. These checks do not cover every bracket criterion, and their warnings do not determine a deck's actual bracket.

Reference: [Official Commander Brackets announcement](https://magic.wizards.com/en/news/announcements/introducing-commander-brackets-beta).

The Wizards documentation was inaccessible from the development network during testing. The live Scryfall list and legality statuses were verified, but the application was not certified against the current official Wizards criteria.

### Including deck cards in collection totals

The **Count deck cards in collection** toggle is available exclusively in Settings. It controls the `includeDeckCards` preference, which defaults to `false` (including in older backups) and persists across reloads and JSON exports.

When enabled, quantities from main decks, commanders, and sideboards contribute to collection views, total counts, indicative values, and set progress. Copies already recorded in owned lots are added to the deck quantities. The same card appearing in multiple decks is counted once per listed copy.

Printings remain distinct, while Oracle identity is used to count unique cards. Collection lots remain physically separate in IndexedDB; no synthetic lots are written. Deck values use each entry's stored finish. For legacy entries without attributes, available printing defaults are used: non-foil where possible, the printing's language, and Near Mint (NM) condition.

A card displayed through a deck links to its source deck for quantity changes or removal. Editing or removing a deck entry updates collection views whenever deck counting is enabled. Disabling the option hides the projected quantities without deleting any cards or decks.

Refreshing prices from the global collection also refreshes deck metadata snapshots when deck counting is enabled.

## Pricing and exchange rates

Scryfall supplies indicative card prices. EUR and USD prices use the corresponding field for the requested finish. CHF prices are derived from EUR using the daily exchange rate provided by Fawaz Ahmed's Currency API, distributed through jsDelivr.

The source, rate, and rate date are displayed in Settings. Exchange-rate data is persisted in local preferences and backups and is refreshed at most once every 24 hours unless the user explicitly requests an update.

Offline or when a request fails, the most recent available rate is retained and its age is disclosed. If a reliable rate or price is unavailable, the displayed value is **N/A**. Missing prices are never fabricated. The selected currency is used for totals and value-based sorting.

Prices are timestamped in the local catalogue and do not account for condition, signatures, or alterations. Etched foil prices remain unavailable when Scryfall does not provide an appropriate EUR field.

## Data and architecture

| Area | Implementation |
| --- | --- |
| `src/schemas/models.ts` | Strict TypeScript models and Zod validation. Lots have stable UUIDs and independent printing, language, finish, condition, signature, alteration, and note attributes. |
| `src/db` | Dexie and IndexedDB for collection lots, decks, catalogue data, preferences, and caching. Trade quantity is an attribute of a lot, not a separate collection. |
| `src/services` | React-independent Scryfall client, 120 ms request spacing, pagination, limited retries for HTTP 429/5xx responses, expiring caches, and price and currency conversion services. |
| `src/pages` | Set browser, set details, global collection, decks, assisted card entry, and settings. |
| `src/components` | Collection and lot components, retained camera modules, and adapted shadcn/ui primitives built with Radix Dialog and CVA. |
| `src/stores` | Zustand for UI state, TanStack Query for API request orchestration, and Dexie for persistence. |
| `src/styles.css` | Shared CSS tokens for colour, typography, rarity, surfaces, focus states, and transitions. |

Lots can be explicitly merged only when every attribute matches, including notes. Owned and trade quantities are then added together within a transaction.

The application deliberately retains the historical IndexedDB database identifier `phyrexian-vault` and version 1 backup schema to preserve existing collections at the same origin. The repository name and GitHub Pages path remain unchanged.

## Backups, data retention, and privacy

### JSON backup and restore

Export a JSON backup regularly from Settings. Clearing browser data, changing origins, or switching devices does not transfer the existing collection automatically.

A version 1 backup contains owned lots, decks, preferences, and tracked sets. Decks include their Scryfall metadata snapshots and image URLs, but not image files or the entire collection catalogue.

The entire import document is validated before any transaction begins. Two restore modes are available:

- **Merge:** Upsert records by UUID, preserving the record with the latest `updatedAt` timestamp. Reimporting the same backup does not increment quantities. Lots with different UUIDs remain distinct. Older backups that do not contain decks leave existing decks intact.
- **Replace:** Remove the existing collection lots and decks before restoring the backup. This requires explicit confirmation.

Older version 1 backups and preferences automatically receive defaults for new settings without erasing existing collection data. Missing metadata can be recovered from the global collection view after restoration; owned lots remain visible even without that metadata.

### Offline access and cache limits

Previously loaded IndexedDB data remains accessible without a network connection. In HTTPS production deployments, a service worker caches the application shell and compiled JavaScript and CSS, allowing the application to reopen offline after a successful initial visit. Development processes and camera permissions are not persisted.

| Cached data | Retention and behaviour |
| --- | --- |
| API responses | Approximately 25 MB, evicted by age, with a maximum retention period of 90 days |
| Catalogue printings | Up to 15,000 unprotected printings; owned printings are retained and may cause this limit to be exceeded |
| Search results | 24 hours |
| Set metadata | Refreshed according to the configured expiry |
| Set catalogues | Refreshed according to the shorter of the configured catalogue and pricing expiry periods |
| Application shell | Up to 50 resources |
| Verified translated aliases | 30 days |
| OCR resources (historical feature) | Separate Cache Storage, limited to 12 static files |

Card images use the browser's HTTP cache. They are not systematically stored in IndexedDB, and offline image availability is not guaranteed. The **Refresh prices** action reloads owned printings in batches of 75.

Clearing the catalogue cache never removes collection lots, preferences, or decks. Actual storage quotas depend on the browser. A request for persistent storage is available in Settings.

### Local reset

Settings includes an option to reset local data. The confirmation dialog offers a JSON export first and requires explicit confirmation before deletion.

A transaction clears owned lots (including trade quantities), decks, the catalogue, API responses, and preferences. Stored tab state and in-memory query data are reset as well. The OCR cache is cleared when supported by the browser, but the static application shell is retained so onboarding can be displayed offline.

Onboarding restarts after the reset. Other devices and any external provider account remain unaffected. Removing a provider API key locally does not revoke it at the provider.

### Privacy and external services

The application does not require an account, a client-side Cardmarket key, or any secret. Collection data and preferences remain in local IndexedDB. Publishing the repository does not expose visitors' browser databases.

Never commit personal backups, tokens, or `.env` files containing secrets to the public repository.

The application is local-first, not entirely network-free. Catalogue and pricing requests, Scryfall images and symbols, and exchange-rate lookups require external network access.

Required domains:

- `api.scryfall.com`
- `cards.scryfall.io`
- `svgs.scryfall.io`
- `cdn.jsdelivr.net` (EUR-to-CHF exchange rates)

There is no scraping, remote collection synchronisation, or official Cardmarket integration.

## Photo capture and OCR (currently disabled)

Camera capture, image import, optical character recognition (OCR), and the enhanced recognition mode are no longer accessible through the interface. No provider or API-key settings are displayed. The recognition modules remain in the source tree for possible future reactivation but are no longer imported by the active pages.

The following describes the historical implementation, not functionality currently available to users.

### Local recognition

The base recognition mode accepted a camera capture or a JPEG, PNG, or WebP file, supplying the temporary image to Tesseract.js in a local Web Worker. No external recognition service or API key was required.

Running `npm ci` executes `scripts/prepare-ocr.mjs`, which copies the worker, four WebAssembly core variants, and French and English language models from locked npm packages into the generated, Git-ignored directory `public/app/sotm/ocr/`. The production build includes them under `dist/app/sotm/ocr/`.

These resources amount to approximately 21 MB in the compiled site. On first use, the browser loads only the core appropriate for the device and the two language models.

The previous Add / Scan interface provided Name, Photo, and List modes, with Photo positioned before List. The recognition process displayed progress and could be cancelled. Its Web Worker terminated after completion or cancellation, and the camera stopped when leaving the photo mode.

Images were not stored by šotm in IndexedDB, backups, or on a server. The optional enhanced mode transmitted only the selected photograph to its provider after explicit user confirmation.

### Recognition workflow and limitations

OCR proposed a card name and, when legible, a collector number and set code. Users could correct all extracted fields before submitting an explicit Scryfall search, selecting a printing, and confirming the addition manually.

Recognition was fallible, especially with reflections, angled photographs, foil finishes, and alternate frames. The supplied models covered French and English, not Phyrexian script or every card language. Confidence scores represented the OCR engine's confidence in extracted text, not certainty about card identification. Enhanced-mode visual recognition also required manual review.

Scryfall does not perform image recognition in this workflow: only validated text search fields were transmitted to it. Manual image cropping was not implemented.

Previously loaded OCR resources were cached separately in production, allowing recognition to operate offline after an initial complete download. Personal photographs were never placed in that cache. Uncached Scryfall search results and catalogue images still required an internet connection. Clearing site data removed these resources along with the local collection.

## Testing and validation

### Automated checks

`npm test` covers:

- Lot constraints, trade quantities, and merge compatibility
- Printing-level progress
- Import validation and idempotent reimport
- Data retention during cache cleanup
- Missing prices and double-faced card images
- API failures, pagination, and offline caching

`npm run build` validates TypeScript types and generates the static deployment assets.

### Recorded implementation validation

The original implementation passed all 44 Vitest tests and the production build.

A browser test using genuine Scryfall responses successfully loaded all 479 paper printings of *Phyrexia: All Will Be One* (ONE), including pagination and images; searched for `Elesh Norn set:one`; and refreshed prices via `/cards/collection`.

The test also verified adding three copies, editing trade quantities, switching themes, exporting and reimporting without duplicates, mobile rendering without horizontal overflow, and offline reloads of the production build. No JavaScript exceptions were observed.

The automated browser in the cloud development environment did not trust the proxy certificate. Live API tests therefore used a test-only adapter that relayed requests through `curl`, preserving TLS verification and system certificates. Responses came from Scryfall rather than fixtures. This adapter is not part of the application; production visitors use native browser `fetch` requests directly.

Historical OCR testing successfully ran the actual engine on an unmodified image of Elesh Norn, identified the name, and verified manual correction and a live Scryfall search before explicit addition. Recognition was repeated successfully offline after reload. The tests also covered all three previous add modes, preference persistence, stopping a simulated camera, and deployment under `/PhyrexiaCodex/`.

Physical camera capture on a phone or Mac was not tested and required a device and user permission.

Following the disabling of photo capture, testing covered sets, live Scryfall search for Elesh Norn, both remaining add methods, and responsive layouts from 320 to 1,440 pixels wide. A reported Scryfall connection issue could not be reproduced in the development environment.

## Credits and disclaimer

Magic: The Gathering and its card artwork belong to Wizards of the Coast. Card data and images are provided by Scryfall.

šotm is an independent application and is not affiliated with or endorsed by Wizards of the Coast or Scryfall.
