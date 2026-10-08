# All About Olaf: behavioral specification (as of 2026-10-08)

This is a specification of what the All About Olaf iOS app does **today**, written so that a native rewrite (SwiftUI + TCA + SQLiteData/GRDB; see the project's stack notes) can be checked against it, screen by screen and requirement by requirement.

It was written from source, not from memory. The snapshot is:

- App: `StoDevX/AAO-React-Native` at `1e5933f` (version `2.9.0-rc.4`, React Native + Expo Router).
- Server: `frog-pond/ccc-server` at `1e791af`.

## How to read it

- **One file per area.** Every file has the same headings: Source map, Screens, Data, Persisted state, Behaviors and edge cases, Accessibility, Platform and environment differences, Requirements, Existing test evidence, Open questions.
- **Requirements are numbered and testable.** Each is one line: `ID [LEVEL] statement. Verify: … Source: path:line`.
  - `MUST` is behavior a user would notice if it changed.
  - `SHOULD` is behavior that is intentional but could reasonably change.
  - `DEV` is developer-only or test-only behavior (dev mode, launch arguments, the Developer screen).
- **Exact strings matter.** Text in backticks is copy the user sees or VoiceOver reads. A rewrite should match it unless a change is deliberate.
- **The spec describes the app as it is, bugs included.** Behaviors that look like bugs are listed under each file's Open questions and summarised below. For each one, the rewrite has to decide whether to keep it or fix it. A fix is a deliberate deviation and should be recorded against the requirement ID.
- **Source citations** are repo-relative `path:line`, linked to the pinned commits on GitHub. Server paths are prefixed `ccc-server:`. Line numbers are for the commits above.

## Areas

| Page | Area | Requirement IDs | Count |
|---|---|---|---|
| [01. App shell, home screen, navigation and deep links](Spec-01-app-shell-and-navigation) | Launch, Home, full route table, deep links, quick actions, Customize, theming, launch arguments, [`app.config.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app.config.ts) | `SHELL-` | 108 |
| [02. More, About, Support, FAQs/Notices, Contributing, Telemetry and Developer Tools](Spec-02-info-support-developer) | More (A–Z), About, Support, Notices, FAQs and banners, Report a Problem, Contributing, Contacts, telemetry and Sentry, Developer tools, chaos harness | `INFO-` | 137 |
| [03. Dining menus](Spec-03-menus) | Dining menus: Stav Hall, The Cage, The Pause, Carleton cafés, item detail, filters | `MENU-` | 133 |
| [04. Calendar, events, news and athletics](Spec-04-calendar-news-athletics) | Calendar (day and upcoming, filters, org calendars, event sheet, add to device calendar, SQLite cache), St. Olaf News, Athletics | `CAL-`, `NEWS-`, `ATH-` | 130 |
| [05. Directory, Campus Dictionary and Student Organizations](Spec-05-directory-dictionary-orgs) | Directory, Campus Dictionary (incl. Suggest an Edit), Student Orgs | `DIR-`, `DICT-`, `ORG-` | 163 |
| [06. Building hours, campus map and transit](Spec-06-hours-map-transit) | Building hours (St. Olaf and Carleton), report/edit flow, campus map, transit | `HRS-`, `MAP-`, `TRN-` | 146 |
| [07. Olaf Messenger (the Mess)](Spec-07-messenger) | Olaf Messenger: front page, issues, sections, stories and every story type, staff, customize | `MESS-` | 161 |
| [08. Student services: Balances, Course Catalog, Student Work, stoPrint, St. Olaf login](Spec-08-student-services) | Balances, Course Catalog (on-device course database), Student Work, stoPrint, St. Olaf login | `SIS-BAL-`, `SIS-CRS-`, `SIS-JOB-`, `SIS-PRT-` | 146 |
| [09. Streaming media: radio, webcams, schedules, movie](Spec-09-streaming-media) | Streams, webcams, KSTO/KRLX radio and its player, radio schedules | `STRM-` | 128 |
| [10. Data layer, networking, caching, offline, persistence, and the ccc-server API contract](Spec-10-data-and-api) | Networking, sources manifest, React Query cache and disk persistence, SQLite, **inventory of all on-device state**, **ccc-server endpoint catalog** | `DATA-`, `API-` | 135 |

Some ID sequences have gaps (for example `CAL-` and `STRM-`); IDs are stable labels, not a count.

## Where to start for a rewrite

1. **Route table:** [01. App shell, home screen, navigation and deep links](Spec-01-app-shell-and-navigation), Screens section. Every file in `app/` with its path, params and presentation (push, sheet, form sheet). This is the navigation contract.
2. **Persisted state inventory:** [10. Data layer, networking, caching, offline, persistence, and the ccc-server API contract](Spec-10-data-and-api), Persisted state. Every storage key, store, keychain item and SQLite table, with shape and default. A rewrite that wants to keep users' settings across the upgrade needs a migration for each one. Keys are stored with a double colon (`aao::settings:…`).
3. **Endpoint catalog:** [10. Data layer, networking, caching, offline, persistence, and the ccc-server API contract](Spec-10-data-and-api), the API section. Every ccc-server endpoint for both institutions, which ones the app calls, and which data the app fetches from third parties directly.
4. **Test evidence:** each file's last-but-one section maps XCUITests and Jest tests to requirement IDs and lists requirements with no test.

## Cross-cutting findings

These came up in several areas. Each is cited in detail in the area file named.

### Behavior that is inconsistent across screens

- **A failed refresh hides cached data on many screens.** Streaming, Webcams, FAQs, More, News, Athletics, the dictionary list, directory search and person detail, and the Student Orgs screens show a full `Couldn’t Load` screen when a background refetch fails, even if saved data is on hand. Calendar, Notices, FAQ banners, the radio schedules and the Directory landing keep showing saved data. The rewrite should pick one rule. ([02](Spec-02-info-support-developer), [04](Spec-04-calendar-news-athletics), [05](Spec-05-directory-dictionary-orgs), [06](Spec-06-hours-map-transit), [09](Spec-09-streaming-media))
- **Many reads bypass ccc-server.** The calendar (TEC and Presence), St. Olaf News, the Mess, the A–Z index, directory search, the job board, OleCard and PaperCut are fetched straight from their own hosts, driven by the sources manifest. For Carleton the app calls only `spaces/hours` and `map/geojson`, and Carleton menus are fetched from the St. Olaf host. ([03](Spec-03-menus), [04](Spec-04-calendar-news-athletics), [05](Spec-05-directory-dictionary-orgs), [07](Spec-07-messenger), [08](Spec-08-student-services), [10](Spec-10-data-and-api))
- **Campus defaults differ.** `/map` with no `campus` opens Carleton, while `/hours` with none opens St. Olaf. ([06](Spec-06-hours-map-transit))

### Behavior that looks like a bug (decide: keep or fix)

- _One item is withheld from this public copy under the project's [security policy](https://github.com/StoDevX/AAO-React-Native/blob/master/SECURITY.md)._
- Directory: no minimum length on searches, so one-letter queries still hit the network; a person's detail screen is found by result index in a re-run search and can show the wrong person. ([05](Spec-05-directory-dictionary-orgs))
- Dictionary and Student Orgs search never match a query containing a space; org search ignores accents in the data but not in the query. ([05](Spec-05-directory-dictionary-orgs))
- Menus: with a dietary filter on, a station that lists an item missing from the menu would throw (inferred). A server-side scrape failure is drawn as an ordinary menu instead of an error. ([03](Spec-03-menus))
- Course detail shows only the first paragraph of the description. ([08](Spec-08-student-services))
- stoPrint: the job list is not refreshed after release or cancel; the `Nothing to Print!` state cannot be pulled to refresh; there is no re-login when the PaperCut session expires. ([08](Spec-08-student-services))
- Calendar fetches TEC events one month ahead but reads 180 days ahead. ([04](Spec-04-calendar-news-athletics))
- Hours data includes `breakSchedule` and `exceptions`, which nothing applies. ([06](Spec-06-hours-map-transit))
- An FAQ missing `bannerTitle` or `bannerText`, or with an unknown `severity`, silently loses all of its metadata, including `conditions` and `dismissable: false`. ([02](Spec-02-info-support-developer))
- A deep link arriving while the app is open closes sheets first, but not the Messenger image viewer. ([01](Spec-01-app-shell-and-navigation))
- Quick actions are stored by tile title, so renaming a tile drops it from users' saved picks. ([01](Spec-01-app-shell-and-navigation))
- The telemetry consent store survives `Reset Everything`. ([10](Spec-10-data-and-api))
- Retries are stacked (networking library inside React Query), so one failing request can be tried about 12 times. ([10](Spec-10-data-and-api))
- Bus position animation ignores Reduce Motion. ([06](Spec-06-hours-map-transit))
- Byline dates in the Mess use the device time zone, issue dates use UTC on the paper's day, so they can disagree. ([07](Spec-07-messenger))

### Unreachable or dead features

- Routes with no in-app link (deep link only): `/ksto-schedule`, `/krlx-schedule`, `/support/notices`, `/contacts`, `/messenger/crosswords`. ([01](Spec-01-app-shell-and-navigation), [02](Spec-02-info-support-developer), [07](Spec-07-messenger), [09](Spec-09-streaming-media))
- The native `/balances` screen is disabled; the Balances tile opens `https://sis.stolaf.edu/sis/index.cfm` in the browser. ([08](Spec-08-student-services))
- Home has no edit mode; the old order and hidden-tile keys are defined but unused. The `browser-url` tile type would throw if used. ([01](Spec-01-app-shell-and-navigation))
- Walking directions on map cards are switched off. ([06](Spec-06-hours-map-transit))
- `WeeklyMovieView` renders only the text `Movie`. Webcam `streamUrl` is unused; tapping a webcam opens its web page. ([09](Spec-09-streaming-media))
- Banner Builder's target-screen list is commented out and its alert describes persistence that does not exist. ([02](Spec-02-info-support-developer))
- Unused modules: `modules/schedules`, `campus-search-bar`, `lists`, `badge`, `hyphenated-text`, and `touch-claim`/`touchable` in the Mess. ([05](Spec-05-directory-dictionary-orgs), [06](Spec-06-hours-map-transit), [07](Spec-07-messenger))

### Builds and environments

- **Dev mode is on in prerelease builds.** Any `-rc` or `-beta` version enables it, so TestFlight builds of `2.9.0-rc.4` show the Athletics, Carleton Campus and Developer tiles. Dev-only routes also open by deep link in every build. ([01](Spec-01-app-shell-and-navigation))
- Deep links use only the `AllAboutOlaf://` scheme (`AllAboutOlafDev` for the dev variant). There are no universal links. ([01](Spec-01-app-shell-and-navigation))
- iOS App Transport Security allows plain HTTP only for `localhost`, so servers found by the Developer screen's network discovery (plain HTTP) are probably blocked. ([10](Spec-10-data-and-api))

### Test coverage

- Between a quarter and a half of each area's requirements have no automated test. Whole screens with none: More, Support, Contributing, Notices, FAQs, Report a Problem, St. Olaf News, Athletics, the calendar event sheet, Upcoming mode, organisation calendars, directory people search and person detail, most of Webcams and stoPrint. Page objects exist for several of these but no test uses them. Each area file lists its uncovered IDs.
- Some UI-test identifiers look stale: transit expects `None` for a skipped stop where the app shows `—`; `TestIdentifiers.Directory.importantContacts` holds `Departments`. ([05](Spec-05-directory-dictionary-orgs), [06](Spec-06-hours-map-transit))

## Server quirks the app depends on

- BonApp failures and closed cafés come back as HTTP 200 menus (a `Closed` meal, or an `Errored` meal with a placeholder item). ([03](Spec-03-menus))
- `/streams/upcoming` rejects the whole response if any upstream entry lacks `subtitle`, `performer` or `location`, though the app treats those fields as optional. ([09](Spec-09-streaming-media))
- The calendar and news St. Olaf routes are deprecation stubs; the Mess proxy (`/v1/news/mess/wp/v2/:resource`) exists but is unused. ([04](Spec-04-calendar-news-athletics), [07](Spec-07-messenger))
- Carleton `dictionary`, `faqs` and `webcams` responses are not cached by the server. ([10](Spec-10-data-and-api))

## Keeping this current

The spec is pinned to the commits above. When the app changes before the rewrite ships, update the affected requirement in place and keep its ID; add new IDs at the end of the area's sequence.
