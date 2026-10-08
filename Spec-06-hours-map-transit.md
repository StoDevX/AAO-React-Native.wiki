# 06. Building hours, campus map and transit

[← 05. Directory, Campus Dictionary and Student Organizations](Spec-05-directory-dictionary-orgs) · [Spec index](Spec-00-Index) · [07. Olaf Messenger (the Mess) →](Spec-07-messenger)

This area covers three related features.

- **Hours** (`/hours`) lists campus buildings, offices and spaces. Each row shows a live open or closed status, worked out from published schedules in campus time (America/Chicago). The status accounts for St. Olaf's daily chapel break. Readers can favorite places, search, open a detail sheet with weekly hours, a map cutout and a photo, and email a structured correction ("Report a Problem").
- **Map** (`/map`) is a MapLibre campus map for St. Olaf or Carleton. It has a persistent Apple-Maps-style bottom sheet with search, category groups and Recents. Tapping a place opens a stack of place cards (building, floor, venue) with hours, photos, departments, directory entries and an address.
- **Transit** (`/transit`) lists bus lines, each with a live status subtitle and a horizontal stop strip, plus external "other modes" links. A line detail sheet shows the timetable for today or a chosen weekday, and a per-stop schedule.

All three read JSON from the ccc-server (the St. Olaf or Carleton instance). The responses go into React Query's persisted cache. Under UI testing the app uses bundled fixtures and a frozen clock instead.

## Source map

| Concern | Files |
|---|---|
| Routes (stack registration, sheet presentation) | [`app/_layout.tsx:37-65,154-158`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L37-L65) (`DETAIL_SHEET`, detents `[SHEET_RESTING_FRACTION (0.68), 0.999]`) |
| Home tiles | [`source/features/views.ts:96`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L96) (`/hours`), `:132` (`/map?campus=stolaf`), `:139` (`/transit`), `:203` (`/hours?campus=carleton`, dev-only) |
| Hours list | [`app/hours/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/index.tsx), [`source/features/building-hours/list/building-list.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/building-hours/list/building-list.tsx), `list/building-list-row.tsx` |
| All spaces | [`app/hours/all-spaces.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/all-spaces.tsx) |
| Building detail sheet stack | [`app/hours/detail/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/detail/_layout.tsx), [`app/hours/detail/[name].tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/detail/[name].tsx), [`source/features/building-hours/detail/building-detail.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/building-hours/detail/building-detail.tsx), `detail/building-cutout.tsx`, `hours-section.tsx` |
| Report a Problem | [`app/hours/detail/report.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/detail/report.tsx), `link-editor.tsx`, `schedule-editor.tsx`, `source/features/building-hours/report/{context.tsx,building-reducer.ts,submit.ts}`, [`source/components/send-email.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts) |
| Hours logic | `source/features/building-hours/lib/*` (`chapel.ts`, `contextual-status.ts`, `find-open-window.ts`, `format-times.ts`, `get-short-status.ts`, `get-schedule-status.ts`, `status-glyph.ts`, `filter-buildings.ts`, `listed-sections.ts`, `summarize-days.ts`, `picker-time.ts`, `own-hours.ts`, `find-building-feature.ts`, `status-window.ts`, `group-hours-by-days.ts`, `schedules-in-effect.ts`, `link-host.ts`, `categories-from.ts`, `building-photo.ts`, `blank-schedule.ts`) |
| Hours data | [`source/features/building-hours/query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/building-hours/query.ts), `types.ts`, `docs/building-hours.json` |
| Hours dev tools | `source/features/building-hours/dev/{hours-dev-sheet.tsx,time-jumps.ts,data-source-store.ts}`, [`modules/timer/override.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/override.ts) |
| Favorites | [`source/redux/parts/buildings.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/parts/buildings.ts) |
| Clock and time formatting | [`modules/timer/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts), [`modules/time-format/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/time-format/index.ts), `modules/schedules/*` (not used by the app) |
| Map screen | [`app/map/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/map/index.tsx) |
| Map feature | `source/features/map/**` (`query.ts`, `style-query.ts`, `card-queries.ts`, `category-groups-query.ts`, `store.ts`, `urls.ts`, `building-picker.tsx`, `category-grid.tsx`, `place-stack-card.tsx`, `building-info.tsx`, `floor-card.tsx`, `venue-card.tsx`, `card/*`, `lib/*`, `map-pins-layer.tsx`, `map-selection-layer.tsx`, `__fixtures__/*`) |
| Card chrome | `modules/place-card-header`, `modules/sheet-section`, `modules/drag-to-dismiss` |
| Transit | [`app/transit/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/transit/index.tsx), [`app/transit/line/[line].tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/transit/line/[line].tsx), [`app/transit/line/stop.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/transit/line/stop.tsx), `source/features/transit/bus/**`, `source/features/transit/other-modes/**` |
| Server (St. Olaf) | [`ccc-server:source/ccci-stolaf-college/index.ts:117-155`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L117-L155), `ccc-server:source/ccci-stolaf-college/v1/{hours,map,transit,gh-pages,app-data}.ts`, [`ccc-server:source/ccc-lib/images.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccc-lib/images.ts) |
| Server (Carleton) | [`ccc-server:source/ccci-carleton-college/index.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-carleton-college/index.ts), `ccc-server:source/ccci-carleton-college/v1/*` |
| UI tests | [`uitests/ModuleHoursTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleHoursTests.swift), [`uitests/ModuleMapTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleMapTests.swift), [`uitests/ModuleTransitTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleTransitTests.swift), `uitests/Screens/{HoursScreen,MapScreen,TransitScreen}.swift`, [`uitests/TestIdentifiers.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/TestIdentifiers.swift) |
| Jest tests | `source/features/building-hours/**/__tests__`, `source/features/map/**/__tests__`, `source/features/transit/**/__tests__`, `modules/{timer,time-format,schedules}/**` tests |

## Screens

### Hours list — `/hours`

- **Route and params:** [`app/hours/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/index.tsx). Optional `campus` is `stolaf` or `carleton`. `parseCampus` falls back to `stolaf` when it is missing or unrecognized.
- **Entry points:**
  - the home tile `Hours` (clock.fill)
  - the dev-only home tile `Carleton Campus` (`/hours?campus=carleton`) ([`source/features/views.ts:96,203`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L96))
  - deep links (open sheets are closed first by [`app/+native-intent.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/+native-intent.ts))
- **Title:** `Hours`, or `Carleton Campus` when campus is carleton ([`app/hours/index.tsx:156`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/index.tsx#L156)).
- **Layout:**
  - An inset-grouped SwiftUI list with pull-to-refresh (`building-list.tsx`).
  - A search field sits in the bottom toolbar. Input is debounced by 200 ms.
  - Right toolbar:
    - Dev builds only: a `Dev overrides` button ([`app/hours/index.tsx:94`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/index.tsx#L94)). Its icon is `clock`, or `clock.badge.exclamationmark` while a time override or data override is active. It opens the hours dev sheet.
    - Carleton only: a `Map` button that pushes `/map?campus=carleton`.
- **Sections:** `filterBuildings(listedSections(data, q), q)`.
  - A `Favorites` section comes first when any are starred.
  - Then one section per category, in data order. A venue with no category goes under `Other` (`query.ts:87`).
  - Venues with `listed: false` are hidden unless they are favorited or a search is active (`lib/listed-sections.ts:7-15`).
  - Empty sections are dropped.
- **Row** (`building-list-row.tsx`):
  - The building name on one line, which may shrink to 80%.
  - Below it, the short status text, or the first schedule note when there is one (inferred precedence; see the row source).
  - Trailing: the status glyph and a chevron.
  - Identifier `building-row-<name>`. Accessibility label `<name>, <long status>` (`:83`).
- **Swipe:**
  - A trailing swipe action (full swipe allowed) toggles the favorite.
  - Icon `heart` / `heart.slash`. Label `Add to Favorites` / `Remove from Favorites` (`:122`).
- **All spaces row:**
  - A disclosure row `All spaces` (id `hours-all-spaces`) ends the list (`building-list.tsx:96`).
  - It shows only when some venue is unlisted and the query is blank.
- **States:**
  - Loading: `LoadingView`.
  - Error: `LoadErrorView` with title `Couldn’t Load`, the error message or `Something went wrong.`, and a `Try Again` button that refetches ([`app/hours/index.tsx:114`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/index.tsx#L114)).
  - Empty, with a query: `No results found for "<q>".`
  - Empty, no query: `No building hours available.` This text is suppressed while loading.
- **Interactions:**
  - Tapping a row pushes `/hours/detail/<name>?campus=<campus>`.
  - Swiping dispatches `toggleFavoriteBuilding({campus, name})`.
- **Live updates:** a `useMomentTimer` ticks every 60 s on the minute boundary, in campus time, and again when the app returns to the foreground. Statuses re-render on each tick.

### All spaces — `/hours/all-spaces`

- [`app/hours/all-spaces.tsx:50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/all-spaces.tsx#L50). Title `All spaces`.
- Lists every venue, unlisted ones included, grouped by category without the Favorites section (`withoutFavorites`).
- No search. Rows, swipe actions and navigation match the list.
- Loading and error states match the list.

### Building detail — `/hours/detail/[name]` (sheet)

- **Presentation:** a form sheet (`DETAIL_SHEET`).
  - It rests at 68% height and expands to 99.9%, with a grabber and no system header. Content behind it is dimmed at every detent.
  - The sheet holds its own stack ([`app/hours/detail/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/detail/_layout.tsx)) with a `BuildingReportProvider` and a minimal back button.
- **Params:** `name` (the building name) and `campus`.
- **Title:** the building's name, or the raw `name` param. The `Close` button (xmark) dismisses the sheet.
- **Toolbar:**
  - A favorite toggle (`heart` / `heart.fill`, labels `Add to Favorites` / `Remove from Favorites`).
  - `Report a Problem` (`exclamationmark.bubble`), which pushes `/hours/detail/report`.
- **States:**
  - Loading.
  - Error (`LoadErrorView`).
  - Not found: `NoticeView` titled `Building Not Found`, text `Nothing is called “<name>”.`, icon `building.2` ([`app/hours/detail/[name].tsx:90`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/detail/[name].tsx#L90)).
- **Body** (`building-detail.tsx`):
  1. Header: name, then the formal name (`subtitle`), or `(<abbreviation>)` when there is no subtitle.
  2. Hours section (`hours-section.tsx`):
     - **One block, or a first block titled `Hours`:** a section headed `Hours` with:
       - the status row (id `hours-status`): the long contextual status, colored, beside the current status window's times
       - a grey `Normal Hours` heading
       - week rows (day summary on the left, times on the right). Today's run of days is semibold.
       - the notes
     - **Otherwise:** a status-only `Hours` section, then one section per schedule block headed by the block's title.
     - With no hours, only the notes show. With no hours and no notes, the section is left out.
     - Status colors: Open is green. Almost Open, Almost Closed and Chapel are orange. Closed is red.
  3. Map cutout (`building-cutout.tsx`):
     - Shown only when the venue has a `building` key and that key resolves to a map footprint (following parent links, with cycle protection).
     - A 160 pt high, non-interactive map, labelled `Map showing <name>` (`:97`).
     - The building is drawn with a gold fill at 0.35 opacity and a 2 px gold outline (`:150-155`), plus a 13 pt label. The basemap's own label for that building is hidden on St. Olaf.
     - The label paint follows light or dark mode. Carleton is always light.
     - Edge padding is 32. Nothing is drawn while the width is 0 or the bounds are missing.
  4. Photo (St. Olaf only): `spaces/<image>.webp` from the server's images route (testID `building-photo`, `:124`). It is removed if loading fails.
  5. `Links` section: one row per link, which opens the URL.
  6. Footer: `Building hours subject to change without notice` and `Data collected by the humans of All About Olaf` (`:140`).

### Report a Problem — `/hours/detail/report`

- [`app/hours/detail/report.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/detail/report.tsx). Title `Report a Problem`.
- **Back navigation:**
  - The swipe-back gesture is disabled.
  - A custom left `Back` button (chevron.left) calls `goBack`, so the unsaved-changes guard runs.
- **Submit button:**
  - Right toolbar, accessibility label `Submit Report` (`:220`).
  - Disabled while picked images are still loading.
  - Taps are ignored while a send is already in flight.
- **Sections:**
  1. Intro: `Thanks for spotting a problem!` (`:232`) and `If you could change what is incorrect and share it with us we’d greatly appreciate it.`
  2. About:
     - a `Name` field
     - `Formal Name`
     - `Abbreviation` (auto-capitalizes characters)
     - a `Category` menu picker. Its options are every category in the campus data plus the draft's own, sorted with `localeCompare`.
  3. One `Information` section per schedule:
     - `Title` and `Notes` (multiline), and a `Closes for Chapel` toggle (`:412`).
     - One row per hours set. The label is the day summary, or `Days`. The value is the formatted times in Central time. Tapping a row pushes `schedule-editor`.
     - `Add More Hours` and a destructive `Delete Schedule`.
     - Footer `Hours are in Central Time.` when the schedule has hours (`:393`).
  4. `Add New Schedule` (`:303`) appends a schedule titled `Hours` with one blank set (9:00am–5:00pm, no days).
  5. `Resources`, always shown:
     - One row per link. The label is the link's title or `Untitled Link`; the value is the URL's host. Tapping a row pushes `link-editor`.
     - `Add Link` (`:319`) appends a link and opens its editor. A ref guard stops double taps, and the guard resets when the screen regains focus.
  6. `What's Wrong?`: a note field with placeholder `Describe the problem` (`:330`) and footer `Anything the fields above cannot say.`
  7. `Images`: an attachments picker.
- **Unsaved-changes guard** (`usePreventRemove`):
  - Active when the draft differs from the original (JSON comparison), the note is non-empty, or images are attached, and the report has not been handed off.
  - It first blurs the focused field. Then it alerts `Discard changes?` / `You have made unsaved changes. Are you sure you want to discard them?` (`:81`) with `Edit` (cancel) and `Discard` (destructive).
  - It covers the Back button, a downward sheet drag and a tap on the dimmed backdrop. UI tests cover all three.
- **Submit** (`report/submit.ts`, [`source/components/send-email.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts)):
  - The email goes to `allaboutolaf@frogpond.tech`, subject `[building] Suggestion for <name> (St. Olaf|Carleton)` (`submit.ts:31`).
  - The body has, in order:
    - `Hi! Thanks for letting us know about a change.`
    - the reader's note
    - `Please do not change anything below this line.`
    - `------------`
    - `Project maintainers: <GitHub new-issue URL>`. The URL carries `labels[]=data/hours`, the title `Building update for <name> (<Campus>)`, and a markdown before/after YAML body.
    - the before/after YAML (js-yaml, `flowLevel: 4`). Links that are entirely blank are dropped.
  - Without images, the app opens a `mailto:` URL.
  - With images:
    - If Mail is available, the in-app composer opens. The report counts as handed off when the reader sends or saves it.
    - If Mail is not available, an alert `Images cannot be attached` offers `Cancel` and `Send Without Images`.
  - If an exception is thrown, an alert says `Could not write the email` / `Please try sending the report again.` (`report.tsx:169`).
  - The guard lifts only after a successful hand-off.
- **States:** loading, error and not found are the same as on the detail screen (`:467`).

### Edit Link — `/hours/detail/link-editor`

- Param `linkIndex`. Title `Edit Link` (`link-editor.tsx:44`).
- Fields:
  - `Title`: capitalizes words.
  - `URL`: no auto-capitalization, URL keyboard. There is no validation.
- A destructive `Remove` deletes the link and dismisses. Edits go straight into the shared draft through context.

### Edit Schedule — `/hours/detail/schedule-editor`

- Params `scheduleIndex` and `setIndex`. Title `Edit Schedule` (`schedule-editor.tsx:56`).
- Seven toggle pills, `Mo`…`Su`. Selected pills use the `borderedProminent` style; unselected ones use `bordered`.
- `Hours (Central Time)` row (`:63`): compact time pickers `Opens at` — `Closes at`. `picker-time.ts` keeps the campus wall-clock time whatever the device's timezone.
- Footer:
  - With days selected: `Opens at <from> and closes at <to> <on Weekdays|on Weekends|every day|every <Day>>.` (`summarize-days.ts:99-107`).
  - Without days: `Select a day to get started.` (`:52`).
- A destructive `Remove` deletes the set and dismisses.

### Hours dev sheet (dev builds only)

- `dev/hours-dev-sheet.tsx`, with detents 0.5, 0.75 and 1.0.
- The first row reads `Back to now` while an override is active and clears it. Otherwise it reads `Using the real clock`.
- Five time jumps (`dev/time-jumps.ts`), in Chicago time:
  - Chapel in 5 min: 2026-09-07 10:05
  - During chapel: 10:15
  - Almost open: 15:45
  - Overnight: 2026-09-08 22:00
  - Weekend, closed: 2026-09-12 14:00
- A `Custom` date picker.
- A toggle `St. Olaf hours from this checkout`. It forces the bundled `docs/building-hours.json` and invalidates the `['stolaf','buildings']` query.

### Map — `/map`

- **Route:** [`app/map/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/map/index.tsx).
- **Params:**
  - `campus`: when missing, it defaults to **carleton** (`:122`). A value that is present but unrecognized goes through `parseCampus`, which gives stolaf.
  - `place`: a place id to open once, after the data loads.
- **Entry points:**
  - the home tile `Map` (`/map?campus=stolaf`)
  - the Carleton hours list's `Map` button
  - deep links
- **Title:**
  - `St. Olaf Map` / `Carleton Map` (`:81-82`).
  - The header is transparent and its title text is empty, so the map shows underneath (inferred: the title is used for the back button and accessibility).
- **Toolbar:** a menu `About this map` (info.circle, `:384`) with:
  - `© OpenStreetMap contributors` → https://www.openstreetmap.org/copyright (`urls.ts:35`)
  - `St. Olaf College` → https://wp.stolaf.edu/, or `Carleton College` → https://www.carleton.edu/
- **Map:**
  - MapLibre, using the campus style:
    - St. Olaf: from the server manifest, with light and dark variants.
    - Carleton: `https://carls-app.github.io/map-tiles/style.json`.
  - Initial view:
    - St. Olaf center [-93.1839, 44.4618]
    - Carleton center [-93.15488752015, 44.460800862266] (`:76`)
    - zoom 15 (`:85`)
  - Shows the user's location. iOS permission string: `Shows your location on the campus map.` ([`app.config.ts:240`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app.config.ts#L240)).
  - Building footprints are the tap targets. The selected footprint is filled gold at 0.3 opacity.
  - Selecting a place animates the camera over 500 ms to zoom 17 (`:86,315`). The fit keeps a 40 pt pin margin and 44 pt header clearance.
- **Taps:**
  - The app queries rendered features within 22, 8 and 1 pt radii, in that order (`:218-234`).
  - `placeForTap` picks the place.
- **Bottom sheet:**
  - Always present while the map screen is focused. It cannot be dismissed; if the system dismisses it, the app presents it again.
  - Background interaction is enabled.
  - Detents (`lib/sheet-detents.ts`):
    - collapsed: the measured header height, at least 76 pt
    - medium: 0.4613
    - large: 0.9873
- **Sheet movement** (`lib/sheet-moves.ts`):
  - Focusing search raises the sheet to large.
  - Cancelling or blurring search returns it to where it was.
  - Picking a row from the large sheet drops it to medium.
  - Tapping a footprint while the sheet is collapsed raises it to medium.
- **Picker** (`building-picker.tsx`):
  - Search field placeholder and testID `Search for a place` (`:70`). Input is debounced 200 ms and trimmed. Fuzzy matching runs over the name and nickname.
  - With no query:
    - a category grid (`map-category-grid`) of 56 pt circles. At fontScale ≥ 1.2 it becomes a list.
    - `Recents`, with a `Clear` button (label `Clear Recents`, `:91`) and a swipe `Remove` on each row.
  - Opening a category shows a group header with a `Back` button (id `map-group-back`) and the group's places. The map pins them in the group's color.
  - With no category groups, every place is listed.
  - Search results are pinned in red, rgb(255, 59, 48).
  - States:
    - `Loading…`
    - error: `A problem occurred while loading: <error>` / `Tap to try again.` (`:344`)
    - no matches: `No places match “<q>”.` (`:352`)
    - nothing to show: `No places to show.` (`:367`)
    - render error boundary: `A problem occurred while showing places.` / `Tap to try again.` (`:167`)
  - Telemetry events: `map.group.open`, `map.search.empty`.
  - While a card is open, the picker is hidden with opacity 0, so the list keeps its scroll position.
- **Place cards** (`place-stack-card.tsx`, `building-info.tsx`, `floor-card.tsx`, `venue-card.tsx`):
  - Cards stack: a tile, floor or room opens its card on top of the current one. Close (`Close`, id `card-close-button`) pops one card. The title has id `card-title`.
  - The header comes from `modules/place-card-header`. A long title scrolls as a marquee.
  - Not-found states: `Building not found.`, `Floor not found.`, `Place not found.`
  - A place with nothing else to show displays `No Details` / `There's no more information about this place yet.`
  - Building card section order:
    1. actions. Directions is hidden because `WALKING_DIRECTIONS = false` (`lib/card-actions.ts:14`).
    2. photo strip: 170 pt tiles, label `Photo of <name>`. A tile opens a zoom viewer with Share and Close.
    3. Hours, from the matching St. Olaf venue's schedule.
    4. `Also at This Location`
    5. `Accessible Parking` (`building-info.tsx:208`)
    6. `About`: clamped to 5 lines with `MORE` and a `Show more` action. Ends with `Source:` / `Sources:`.
    7. `Good to Know`. Possible rows:
       - `Abbreviated <X>`
       - `Wheelchair accessible` or `Not wheelchair accessible`
       - `<n> min walk` or `<lo>–<hi> min walk`
       - a distance in mi or km, depending on locale
    8. `Rules`
    9. `Departments`
    10. `Offices`
    11. `Directory`
    12. `Floors`: each row shows `<n> place(s)`
    13. `Links`
    14. `Details` / `Address`, with an action labelled `Open <name> in Maps`
  - Carousels show 6 tiles plus a `More` tile when there are 8 or more items. Related strings: `<n> more`, `Show all <n> <noun>`, `More <title>`.
  - Floor card rooms are labelled `<ABBR> room`.
  - The venue card subtitle is `<kind word> · <place name>`.
- **Recents** (`store.ts`):
  - When the bottom card in the stack is a map feature, it is pushed to the front of that campus's Recents list. Duplicates are removed and the list keeps 10 entries (`lib/recent-places.ts:4-9`).
  - The list is persisted in AsyncStorage under `map-recent-places`, version 1.
- **Error banner:** when the geojson fails to load, the screen shows `Couldn’t load building data. Pan around the map; some features won’t work.` ([`app/map/index.tsx:540`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/map/index.tsx#L540)).

### Transit — `/transit`

- [`app/transit/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/transit/index.tsx). Title `Transit` ([`app/_layout.tsx:154`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L154)). Entry: the home tile `Transit` (bus.fill).
- Shows a loading view until both queries settle.
- **Bus lines section:** one widget per line (`bus/widget.tsx`).
  - Header: the line name with a colored status subtitle. Accessibility label `<line>, <subtitle>`.
  - A horizontal stop strip (id `stop-strip`, `:75`). Each cell is 86 pt × max(1, fontScale) wide (`lib/stop-cell-width.ts:13`).
  - The strip ends with a cell reading `Next\ndeparture` or `Last bus`, labelled `Next departure, <time>` or `Last bus of the day` (`:294`).
  - A stop the current trip skips is spoken as `not served on this trip` (`components/times.tsx:9`).
  - Tapping a cell opens the line or stop timetable.
- **Bus line errors and empty states:**
  - Error: `Couldn't Load Bus Lines` / `A problem occurred while loading: <err>` (`:79`).
  - Empty: `No Bus Lines` / `Check back once the college publishes its routes.` (`:85-87`).
- **Other modes section:** disclosure rows grouped by category, in data order. A category with no name gets no section title. Each row opens its external URL.
  - Error: `Couldn't Load Other Modes` (`:112`).
  - Empty: `No Other Modes` / `Check back once the college publishes its transit options.` (`:118-120`).
- **Footer:** `Bus routes and times subject to change without notice` + `Data collected by the humans of All About Olaf` (`bus/constants.ts:1`).
- Pull-to-refresh refetches both queries. A timer ticks every 60 s.

### Bus line — `/transit/line/[line]` (sheet)

- Presented as a `DETAIL_SHEET` ([`app/_layout.tsx:155`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L155)). Title: the line name. A `Close` button.
- **Day picker:**
  - Toolbar menu `Pick a schedule` (calendar icon, `[line].tsx:39`). Its label is `Today`, or the chosen day.
  - Options: Sunday…Saturday.
  - Choosing a day redraws the timetable for that weekday.
- **Body** (`bus/line.tsx`):
  - Optional notice section.
  - A `Stops` section: one timetable row per stop.
    - Shows the next 3 departures joined by ` • `, or `—` where a stop is not served.
    - The row for the stop the bus is at, or heading to, carries a bus glyph (id `bus-on-rail`) with a ping animation.
  - Stops already passed collapse into `<n> previous stop(s)`, with a `Show …` action (`components/timetable-row.tsx:352`).
  - When the line does not run that day: `This line is not running today.`, or `This line is not running today — <holiday>.` on a closure day (`line.tsx:125-126`).
- **Not found:** `Line Not Found` / `No bus line is called “<line>”.` (`[line].tsx:81`).
- Tapping a stop pushes `/transit/line/stop` with `line`, `day` and `stopName` (`:95`).

### Bus stop — `/transit/line/stop`

- [`app/transit/line/stop.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/transit/line/stop.tsx). Title `<line> Schedule`.
- One section titled `<stop> — <subtitle>`, listing every departure time for the chosen day.
- With no times: `No departure times available` (`:72`).
- Not found:
  - `Stop Not Found` / `No stop is called “<stop>”.` (`:158`)
  - `Line Not Found` (`:221`)

## Data

| Query | Key | Endpoint | Handler → upstream | Stale time | Notes |
|---|---|---|---|---|---|
| Building hours | `[campus,'buildings']` (`query.ts:26`) | `GET spaces/hours` → `{data: Building[]}` (`:51`) | St. Olaf [`ccc-server:source/ccci-stolaf-college/v1/hours.ts:7`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/hours.ts#L7) → `https://stolaf.dev/AAO-React-Native/building-hours.json`. Carleton → `https://carls-app.github.io/carls/building-hours.json` (gh-pages) | 0 (default) | Under UI testing, or with the dev toggle, St. Olaf uses `docs/building-hours.json` (`query.ts:46-48`). `buildingByNameOptions` uses the same key and selects one building by name. `useGroupedBuildings` groups by category (default `Other`) and prepends `Favorites` |
| Building directory | `['building-directory',campus]` | `GET spaces/directory` | `ccc-server:.../v1/hours.ts:14` → `building-directory.json` | 5 min | St. Olaf only. UI testing uses `docs/building-directory.json` |
| Map geojson | `[campus,'map','geojson']` | `GET map/geojson` (FeatureCollection) | St. Olaf `ccc-server:.../v1/map.ts:13` → `https://stolaf.dev/campus-map-data/map.geojson`. Carleton → `https://carls-app.github.io/map-data/map.geojson` | 1 h (`map/query.ts:17`) | UI testing uses `__fixtures__/{stolaf,carleton}-map.json` (snapshot of 2026-09-30) |
| Map style | `['map-style','stolaf',scheme]` | manifest rel `map-style`, ids `stolaf-light` / `stolaf-dark` → `map/style`, `map/style-dark` | `ccc-server:.../v1/map.ts:20,32` → `style.json`, `style-dark.json` | 24 h (`style-query.ts:34`) | `initialData` is the shipped href. Carleton uses a fixed URL |
| Map categories | `['map-categories']` | manifest rel `map-categories` → `map/categories` | `ccc-server:.../v1/app-data.ts:12-19,28` → `map-categories.json` (ONE_DAY) | 5 min (`category-groups-query.ts:47`) | Validated with zod. Retries up to 3 times, but not when the file cannot be parsed. UI testing uses `docs/map-categories.json` |
| Card venues | shares the buildings query | — | — | 5 min (`card-queries.ts:17-39`) | St. Olaf only |
| Building photos | — | `images/spaces/<name>.webp` | [`ccc-server:source/ccc-lib/images.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccc-lib/images.ts) → `https://stolaf.dev/AAO-React-Native/img/...` (ONE_DAY). The name must match `^[a-z0-9]+(-[a-z0-9]+)*\.webp$` | — | Map card photos come from `https://carls-app.github.io/map-data/cache/img/<file>` (`urls.ts`) |
| Bus lines | `['transit','bus-routes']` | `GET transit/bus` | `ccc-server:.../v1/transit.ts:7` → `bus-times.json`. Carleton → `carls/bus-times.json` | 0 | UI testing uses `docs/bus-times.json` (`bus/query.ts:19`). `busLineOptions` selects one line by name |
| Other modes | `['transit','modes']` | `GET transit/modes` | `ccc-server:.../v1/transit.ts:14` → `transportation.json` | 0 | UI testing uses `docs/transportation.json`. Grouped by category |

- **Clients:**
  - The St. Olaf client defaults to `https://stolaf.frogpond.tech/v1/`; a stored server-address setting can override it.
  - Carleton requests always go to `https://carleton.frogpond.tech/v1/`.
- **Server caching:** every handler sets `Cache-Control` and an in-memory LRU cache. The time is ONE_HOUR for hours, map and transit, and ONE_DAY for categories and images.
- **Client caching:**
  - React Query gcTime is 24 h.
  - Successful queries are persisted to AsyncStorage. The cache is busted when the app version or build number changes.
  - Queries refetch when the network reconnects and when the app returns to the foreground.
  - Offline, the last good data is shown from the persisted cache (inferred from the persister setup).
- **Hours transforms** (`lib/`):
  - `find-open-window.ts`:
    - A set whose close time is at or before its open time runs past midnight; the close lands on the next day, which is DST-safe.
    - Both today's and yesterday's sets are checked.
    - An empty `days` list means every day.
    - Windows are half-open [open, close) at minute granularity.
  - `contextual-status.ts`, measured from the start of the minute with a 30-minute threshold:
    - `Chapel in <n> min` / `Closes for chapel in <n> minute(s)`
    - `Closes in <n> min`
    - `Open until <time>`
    - `Reopens in <n> min` (within 10 minutes of chapel ending) or `Reopens at <time>`
    - `Opens in <n> min` or `Opens at <time>`
    - `Closed`
  - Short status across several sets: the first status that is not Closed wins.
  - Chapel: when a set closes for chapel and chapel is in session, the status is `Chapel` if the set reopens after chapel, otherwise `Closed`.
  - Chapel schedule (hard-coded in `lib/chapel.ts:11`):
    - Mon/Wed/Fri 10:10–10:30am
    - Tue 11:10–11:30am
    - Thu 11:00am–12:35pm
    - The countdown starts 10 minutes ahead (`:22`).
  - Time labels (`format-times.ts`): `Noon` and `Midnight`, lowercased inside status text. Ranges use ` — `, or ` – ` in compact form.
  - Times use the device locale's hour cycle (`modules/time-format`). `:00` is dropped in 12-hour locales; 24-hour locales use a two-digit hour.
- **Bus transforms:**
  - Times are parsed strictly with `h:mma` (`bus/lib/parse-time.ts:1`).
  - Line state subtitles (`derive-line-state.ts`):
    - `Not running today`
    - `Starts in <x>`
    - `Over for today`
    - `Last Bus`
    - `Running`
    - `Error`, used when the next start cannot be computed (`:11`)

## Persisted state

| State | Store | Key / shape | Notes |
|---|---|---|---|
| Favorite buildings | Redux `buildings` slice ([`source/redux/parts/buildings.ts:34-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/parts/buildings.ts#L34-L44)) | `favoriteBuildings: {campus, name}[]`, sorted by name with `localeCompare` | Persisted with the redux store (inferred: redux-persist root config) |
| Map Recents | zustand + AsyncStorage ([`source/features/map/store.ts:31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/map/store.ts#L31)) | `map-recent-places`, version 1, `{recent: {stolaf: string[], carleton: string[]}}`, at most 10 per campus | `Clear` empties one campus's list |
| Server data | React Query persister | hours, map, style, categories, directory, bus and modes | Busted on version or build change |
| Time override | `useNowOverride` (zustand, in memory) | `frozen` moment | Dev sheet only. Not persisted |
| Force bundled hours | `useForceBundledData` (zustand, in memory) | `forced: boolean` | Dev only. Not persisted |
| Report draft | React context (`report/context.tsx`) | the draft building, the note and images | Lost when the sheet closes |

## Behaviors and edge cases

- Hours statuses and transit subtitles update on the minute and on return to the foreground. Under `--uitesting` the clock is frozen at `2026-09-05T12:00:00-05:00`, a Saturday ([`modules/timer/index.ts:86`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L86)).
- Overnight sets (for example 7pm–2am) count as open after midnight on the following day.
- Statuses are computed in campus time (America/Chicago), whatever the device's timezone. The time formatter cache is cleared when the zone changes, checked at foreground.
- `listed: false` venues appear in search, in Favorites, and on All spaces. Carleton data has no `listed` flag, so Carleton never shows the All spaces row.
- Search ignores diacritics and case. It matches substrings of the name, subtitle, abbreviation and category (`lib/filter-buildings.ts:9`).
- Report draft editing (`building-reducer.ts`):
  - Clearing the subtitle or abbreviation to an empty string removes the key.
  - Deleting the last link removes the `links` key.
  - So an untouched draft compares equal to the original.
- Two quick taps on `Submit Report` produce one email. Two quick taps on `Add Link` open one editor.
- `breakSchedule` and `exceptions` are part of the type but no code applies them. `isNotice` and `noticeMessage` are not displayed.
- The map's `place` param opens its place once, after data loads. Coming back does not open it again.
- Closing a card returns the picker with its scroll position intact, because the picker was only hidden with opacity, not unmounted.
- The bus stop screen with a non-today `day` still compares departures against the current time (inferred from the shared status helpers; see Open questions).

## Accessibility

- Hours row: the label combines the name and the long status (`building-list-row.tsx:83`). The favorite swipe action has a spoken label. Status is never shown by color alone: the text and the glyph shape differ (`circle.fill`, `record.circle`, `bell.circle`, `circle`).
- The status row on the detail sheet is identified as `hours-status`. Today's days are semibold, not only colored.
- Map cutout: labelled `Map showing <name>`. Not interactive.
- Report form: every field has a label. `Submit Report` is the label of the Submit button.
- Map:
  - The category grid becomes a list at fontScale ≥ 1.2.
  - The collapsed sheet measures its header so that the search field and the card header fit at AccessibilityXXXL. UI tests cover this.
  - The header marquee respects Reduce Motion. VoiceOver reads `title, subtitle`.
  - The About text has a `Show more` action. Photos are labelled `Photo of <name>`. The address action is labelled `Open <name> in Maps`. Recents `Clear` is labelled `Clear Recents`.
- Transit:
  - Strip cells widen with fontScale. The layout switches at accessibility text sizes (`widget.tsx:466`).
  - The end cell has a spoken label. Skipped stops are spoken as `not served on this trip`.
  - The bus glyph's ping animation does not check Reduce Motion (gap).

## Platform and environment differences

- The UI is iOS-first (SwiftUI through `@expo/ui`: List, BottomSheet, SwipeActions, presentationDetents). Android behavior is not specified by this code (inferred).
- St. Olaf only: building photos, the cutout basemap label suppression, the directory, card venues and hours, and the dark map style.
- Carleton: the hours list has a `Map` button. Carleton's map style is always light.
- Dev builds: the `Dev overrides` button and sheet, and the `Carleton Campus` home tile.
- `--uitesting`:
  - bundled data for hours, map, categories, directory, bus and modes
  - frozen clock
  - fixtures
- Chaos testing: report emails are recorded, not sent (`send-email.ts:43`).
- Large-text UI runs use `-UIPreferredContentSizeCategoryName UICTContentSizeCategoryAccessibilityXXXL`.
- iOS needs `NSLocationWhenInUseUsageDescription` for the user-location puck.

## Requirements

### Hours list

- **HRS-001** [MUST] `/hours` shows the title `Hours` for St. Olaf and `Carleton Campus` when `campus=carleton`. _Verify:_ open both routes. _Source:_ app/hours/index.tsx:156
- **HRS-002** [MUST] A missing or unrecognized `campus` param on `/hours` resolves to St. Olaf. _Verify:_ open `/hours?campus=foo`. _Source:_ source/features/building-hours/query.ts (parseCampus)
- **HRS-003** [MUST] Buildings are grouped into sections by `category`, in data order, and uncategorized venues go under `Other`. _Verify:_ fixture with a missing category. _Source:_ source/features/building-hours/query.ts:87
- **HRS-004** [MUST] When any favorites exist, a `Favorites` section is shown first. _Verify:_ favorite a building and check the first section. _Source:_ source/features/building-hours/query.ts:73-95, source/features/building-hours/lib/listed-sections.ts:4
- **HRS-005** [MUST] Venues with `listed: false` are hidden from the list unless favorited or matched by an active search. _Verify:_ listed-sections tests. _Source:_ source/features/building-hours/lib/listed-sections.ts:7-15
- **HRS-006** [MUST] Sections left empty after filtering are not rendered. _Verify:_ search for one building. _Source:_ source/features/building-hours/list/building-list.tsx
- **HRS-007** [MUST] Search is debounced by 200 ms. It ignores case and diacritics and matches substrings of the name, subtitle, abbreviation or category. _Verify:_ search `cafe` matches `Café`. _Source:_ source/features/building-hours/lib/filter-buildings.ts:9
- **HRS-008** [MUST] A search with no results shows `No results found for "<q>".` _Verify:_ UI test `zzznomatch`. _Source:_ source/features/building-hours/list/building-list.tsx
- **HRS-009** [MUST] An empty dataset with no query shows `No building hours available.`, and this text is not shown while loading. _Verify:_ empty response. _Source:_ source/features/building-hours/list/building-list.tsx
- **HRS-010** [MUST] A load failure shows `Couldn’t Load` with the error message (or `Something went wrong.`) and a `Try Again` button that refetches. _Verify:_ force a server error. _Source:_ app/hours/index.tsx:114
- **HRS-011** [MUST] Each row shows the name, the short status (or the first note), a status glyph and a chevron. The accessibility label is `<name>, <long status>`. _Verify:_ inspect a row. _Source:_ source/features/building-hours/list/building-list-row.tsx:83
- **HRS-012** [MUST] Each row's identifier is `building-row-<name>`. _Verify:_ UI test lookup. _Source:_ source/features/building-hours/list/building-list-row.tsx
- **HRS-013** [MUST] A trailing swipe on a row toggles the favorite. The action is labelled `Add to Favorites` or `Remove from Favorites` and allows a full swipe. _Verify:_ UI test testSwipingARowFavoritesTheBuilding. _Source:_ source/features/building-hours/list/building-list-row.tsx:122
- **HRS-014** [MUST] Favorites are stored per campus as `{campus, name}`, kept sorted by name with `localeCompare`, and survive relaunch. _Verify:_ favorite, then relaunch. _Source:_ source/redux/parts/buildings.ts:34-44
- **HRS-015** [MUST] The list supports pull-to-refresh, which refetches the hours query. _Verify:_ pull down. _Source:_ source/features/building-hours/list/building-list.tsx
- **HRS-016** [MUST] An `All spaces` row ends the list only when some venue is unlisted and the search is blank. _Verify:_ building-list test. _Source:_ source/features/building-hours/list/building-list.tsx:96
- **HRS-017** [MUST] `All spaces` lists every venue, unlisted ones included, by category, without a Favorites section and without search. _Verify:_ open All spaces. _Source:_ app/hours/all-spaces.tsx:34,50,80, source/features/building-hours/lib/listed-sections.ts:33-36
- **HRS-018** [MUST] Tapping a row opens the detail sheet for that building and campus. _Verify:_ UI test detail flow. _Source:_ app/hours/index.tsx
- **HRS-019** [MUST] Statuses refresh at every minute boundary and when the app returns to the foreground. _Verify:_ wait across a minute. _Source:_ modules/timer/index.ts:73
- **HRS-020** [MUST] On the Carleton list, a `Map` toolbar button opens `/map?campus=carleton`. _Verify:_ tap Map. _Source:_ app/hours/index.tsx
- **HRS-021** [DEV] Dev builds show a `Dev overrides` button. Its icon changes to `clock.badge.exclamationmark` while an override is active. _Verify:_ dev build. _Source:_ app/hours/index.tsx:94

### Hours status logic

- **HRS-030** [MUST] All hours are interpreted in America/Chicago, whatever the device's timezone. _Verify:_ set the device to UTC and compare. _Source:_ source/init/constants.ts
- **HRS-031** [MUST] A set whose close time is at or before its open time spans midnight and counts as open into the next day. Yesterday's overnight sets are honored. _Verify:_ find-open-window tests. _Source:_ source/features/building-hours/lib/find-open-window.ts
- **HRS-032** [MUST] Open windows are half-open: open at the open minute, closed at the close minute. _Verify:_ test at exactly the close time. _Source:_ source/features/building-hours/lib/find-open-window.ts
- **HRS-033** [MUST] A set with an empty `days` list applies every day. _Verify:_ unit test. _Source:_ source/features/building-hours/lib/find-open-window.ts
- **HRS-034** [MUST] Within 30 minutes of closing, the status reads `Closes in <n> min`. Otherwise an open building reads `Open until <time>`. _Verify:_ contextual-status tests. _Source:_ source/features/building-hours/lib/contextual-status.ts:133-136
- **HRS-035** [MUST] Within 30 minutes of opening, the status reads `Opens in <n> min`. Otherwise a building that opens later today reads `Opens at <time>`, and with no later opening it reads `Closed`. _Verify:_ contextual-status tests. _Source:_ source/features/building-hours/lib/contextual-status.ts:151-161
- **HRS-036** [MUST] Countdowns are measured from the start of the current minute, so they never show `0 min` early. _Verify:_ test at :30 seconds. _Source:_ source/features/building-hours/lib/contextual-status.ts:116
- **HRS-037** [MUST] For buildings that close for chapel, chapel runs Mon/Wed/Fri 10:10–10:30am, Tue 11:10–11:30am and Thu 11:00am–12:35pm (Central). _Verify:_ chapel tests. _Source:_ source/features/building-hours/lib/chapel.ts:11
- **HRS-038** [MUST] Within 10 minutes before chapel, a chapel-closing building shows `Chapel in <n> min` (short) and `Closes for chapel in <n> minute(s)` (long). _Verify:_ dev jump "Chapel in 5 min". _Source:_ source/features/building-hours/lib/contextual-status.ts:127-128
- **HRS-039** [MUST] During chapel, a building that reopens afterward shows status `Chapel` and `Reopens in <n> min` (within 10 minutes) or `Reopens at <time>`. A building that does not reopen shows `Closed`. _Verify:_ get-short-building-status tests. _Source:_ source/features/building-hours/lib/contextual-status.ts:143-145
- **HRS-040** [MUST] When a building has several schedule blocks, the first block whose status is not Closed decides the short status. _Verify:_ unit test. _Source:_ source/features/building-hours/lib/get-short-status.ts
- **HRS-041** [MUST] Status text colors: Open green; Almost Open, Almost Closed and Chapel orange; Closed red. Glyphs: `circle.fill`, `record.circle`, `bell.circle`, `circle`. _Verify:_ snapshot. _Source:_ source/features/building-hours/lib/status-glyph.ts
- **HRS-042** [MUST] Times show `noon` and `midnight` by name, drop `:00` in 12-hour locales, and follow the device's hour cycle. _Verify:_ time-format tests. _Source:_ modules/time-format/index.ts
- **HRS-043** [MUST] Hour ranges are joined with ` — ` (or ` – ` in compact form). _Verify:_ format-times tests. _Source:_ source/features/building-hours/lib/format-times.ts
- **HRS-044** [MUST] Day summaries read `Weekdays`, `Weekends` or `Every day` for those sets, the full day name for a single day, `Mon — Wed` for other contiguous runs, and `Fr, Sa` for non-contiguous days. _Verify:_ summarize-days tests. _Source:_ source/features/building-hours/lib/summarize-days.ts:53-57
- **HRS-045** [MUST] Status calculations stay correct across DST transitions. _Verify:_ parse-hours DST tests. _Source:_ source/features/building-hours/lib/find-open-window.ts
- **HRS-046** [SHOULD] Schedule `breakSchedule` and `exceptions` data should be applied to statuses; currently it is ignored. _Verify:_ fixture with an exception. _Source:_ source/features/building-hours/types.ts

### Building detail

- **HRS-050** [MUST] The detail opens as a sheet resting at 68% height, expandable to full, with a grabber. _Verify:_ UI test drag. _Source:_ app/_layout.tsx:65
- **HRS-051** [MUST] The sheet title is the building name, and the `Close` button dismisses the sheet. _Verify:_ UI test. _Source:_ app/hours/detail/[name].tsx
- **HRS-052** [MUST] An unknown name shows `Building Not Found` / `Nothing is called “<name>”.` _Verify:_ deep link to a bogus name. _Source:_ app/hours/detail/[name].tsx:90
- **HRS-053** [MUST] The header shows the formal name (subtitle) when present, otherwise `(<abbreviation>)`. _Verify:_ inspect. _Source:_ source/features/building-hours/detail/building-detail.tsx
- **HRS-054** [MUST] With one block (or a first block titled `Hours`), the `Hours` section shows the status row, a `Normal Hours` heading, week rows and notes. Otherwise there is a status-only section followed by one section per block. _Verify:_ hours-section tests. _Source:_ source/features/building-hours/hours-section.tsx
- **HRS-055** [MUST] The status row (id `hours-status`) shows the long status, in its status color, beside the current window's times. _Verify:_ UI test. _Source:_ source/features/building-hours/hours-section.tsx
- **HRS-056** [MUST] Today's run of days is emphasized (semibold) in the week rows. _Verify:_ visual check. _Source:_ source/features/building-hours/hours-section.tsx
- **HRS-057** [MUST] A building with no hours and no notes shows no Hours section. One with only notes shows only the notes. _Verify:_ fixture. _Source:_ source/features/building-hours/hours-section.tsx
- **HRS-058** [MUST] When the venue's `building` key resolves to a map footprint, a 160 pt non-interactive cutout labelled `Map showing <name>` highlights it with a gold fill and outline. _Verify:_ building-cutout tests. _Source:_ source/features/building-hours/detail/building-cutout.tsx:97,150-155
- **HRS-059** [MUST] The cutout follows `parent` links to find a footprint and does not loop on cycles. _Verify:_ find-building-feature tests. _Source:_ source/features/building-hours/lib/find-building-feature.ts
- **HRS-060** [MUST] St. Olaf buildings with an `image` show a photo from `spaces/<image>.webp`, and it is removed if it fails to load. _Verify:_ broken image name. _Source:_ source/features/building-hours/detail/building-detail.tsx:124
- **HRS-061** [MUST] A `Links` section lists the venue's links, and each opens its URL. _Verify:_ tap a link. _Source:_ source/features/building-hours/detail/building-detail.tsx
- **HRS-062** [MUST] The footer reads `Building hours subject to change without notice` and `Data collected by the humans of All About Olaf`. _Verify:_ scroll to the end. _Source:_ source/features/building-hours/detail/building-detail.tsx:140
- **HRS-063** [MUST] A toolbar heart toggles the favorite, with labels `Add to Favorites` / `Remove from Favorites`. _Verify:_ tap it. _Source:_ app/hours/detail/[name].tsx
- **HRS-064** [MUST] `Report a Problem` in the toolbar pushes the report screen inside the sheet, and the sheet still closes afterwards. _Verify:_ UI test testTheDetailSheetLeadsToReportAndStillCloses. _Source:_ app/hours/detail/[name].tsx

### Report a Problem

- **HRS-070** [MUST] The report screen is prefilled with the building's current name, formal name, abbreviation, category, schedules and links. _Verify:_ report-screen tests. _Source:_ app/hours/detail/report.tsx
- **HRS-071** [MUST] The `Category` picker offers every campus category plus the draft's own, sorted by locale. _Verify:_ open the picker. _Source:_ source/features/building-hours/lib/categories-from.ts
- **HRS-072** [MUST] Each schedule has Title, Notes, a `Closes for Chapel` toggle, per-set rows, `Add More Hours` and `Delete Schedule`. _Verify:_ inspect. _Source:_ app/hours/detail/report.tsx:412
- **HRS-073** [MUST] `Add New Schedule` adds a schedule titled `Hours` with one 9:00am–5:00pm set and no days. _Verify:_ tap it. _Source:_ app/hours/detail/report.tsx:303
- **HRS-074** [MUST] The `Resources` section is always shown. Links display their title or `Untitled Link` and the URL's host. _Verify:_ report-screen test. _Source:_ app/hours/detail/report.tsx:307-319
- **HRS-075** [MUST] Pressing `Add Link` twice quickly opens a single editor, and it works again after returning. _Verify:_ report-screen tests. _Source:_ app/hours/detail/report.tsx:319
- **HRS-076** [MUST] The Edit Schedule screen offers seven day toggles and `Opens at` / `Closes at` pickers in Central time. Its footer summarizes the set, or reads `Select a day to get started.` _Verify:_ open the editor. _Source:_ app/hours/detail/schedule-editor.tsx:52-63
- **HRS-077** [MUST] Time pickers keep the campus wall-clock time even when the device is in another timezone. _Verify:_ picker-time tests. _Source:_ source/features/building-hours/lib/picker-time.ts
- **HRS-078** [MUST] The Edit Link screen offers Title and URL fields and a destructive `Remove`. _Verify:_ open the editor. _Source:_ app/hours/detail/link-editor.tsx:44
- **HRS-079** [MUST] Leaving with unsaved edits, a note, or images prompts `Discard changes?` with `Edit` and `Discard`. This applies to the Back button, a downward sheet drag and a backdrop tap. _Verify:_ the three unsaved-changes UI tests. _Source:_ app/hours/detail/report.tsx:81
- **HRS-080** [MUST] The guard blurs the focused field before alerting. _Verify:_ report-screen test (textFieldBlur). _Source:_ app/hours/detail/report.tsx
- **HRS-081** [MUST] An unedited report can be left without a prompt. Clearing a field back to empty counts as unedited. _Verify:_ building-reducer tests. _Source:_ source/features/building-hours/report/building-reducer.ts
- **HRS-082** [MUST] The swipe-back gesture is disabled on the report screen. Only the custom `Back` button goes back. _Verify:_ attempt edge swipe. _Source:_ app/hours/detail/report.tsx
- **HRS-083** [MUST] Submit composes an email to `allaboutolaf@frogpond.tech` with subject `[building] Suggestion for <name> (<Campus>)`. _Verify:_ submit tests. _Source:_ source/features/building-hours/report/submit.ts:31
- **HRS-084** [MUST] The email body contains the note, a do-not-edit divider, a prefilled GitHub issue link labelled `data/hours`, and before/after YAML. _Verify:_ submit tests. _Source:_ source/features/building-hours/report/submit.ts:45-101
- **HRS-085** [MUST] Without images, the report is sent via a `mailto:` link. With images, it uses the system mail composer. _Verify:_ send-email tests. _Source:_ source/components/send-email.ts:56-114
- **HRS-086** [MUST] When images are attached and Mail is unavailable, the app asks `Images cannot be attached` with `Cancel` and `Send Without Images`. _Verify:_ simulator without Mail. _Source:_ source/components/send-email.ts:71-76
- **HRS-087** [MUST] `Submit Report` is disabled while picked images are loading, and two quick taps send one email. _Verify:_ report-screen tests. _Source:_ app/hours/detail/report.tsx:220
- **HRS-088** [MUST] If composing throws, the app alerts `Could not write the email` / `Please try sending the report again.` and keeps the draft. _Verify:_ report-screen test. _Source:_ app/hours/detail/report.tsx:169
- **HRS-089** [MUST] After a successful hand-off, leaving the report does not prompt. _Verify:_ report-screen guard test. _Source:_ app/hours/detail/report.tsx
- **HRS-090** [DEV] Chaos test runs never open a real compose sheet. _Verify:_ chaos run. _Source:_ source/components/send-email.ts:43-47

### Hours data and dev

- **HRS-095** [MUST] Hours load from `GET spaces/hours` on the campus's server and are cached under `[campus,'buildings']`. _Verify:_ network log. _Source:_ source/features/building-hours/query.ts:26,51
- **HRS-096** [MUST] The St. Olaf server proxies `building-hours.json` from stolaf.dev with a one-hour cache. _Verify:_ response headers. _Source:_ ccc-server:source/ccci-stolaf-college/v1/hours.ts:6-11
- **HRS-097** [MUST] Previously loaded hours are shown offline from the persisted cache. _Verify:_ airplane mode relaunch. _Source:_ source/init/tanstack-query.ts
- **HRS-098** [DEV] Under `--uitesting`, St. Olaf hours come from `docs/building-hours.json` and the clock is frozen at 2026-09-05 12:00 Central. _Verify:_ UI run. _Source:_ source/features/building-hours/query.ts:46-48; modules/timer/index.ts:86
- **HRS-099** [DEV] The dev sheet can jump the clock to preset or custom times, return to now, and force bundled St. Olaf hours. _Verify:_ dev build. _Source:_ source/features/building-hours/dev/hours-dev-sheet.tsx

### Map

- **MAP-001** [MUST] `/map` without a campus shows Carleton. `campus=stolaf` shows St. Olaf. _Verify:_ open both. _Source:_ app/map/index.tsx:122
- **MAP-002** [MUST] The title is `St. Olaf Map` / `Carleton Map`, and the header is transparent over the map. _Verify:_ inspect. _Source:_ app/map/index.tsx:81-82
- **MAP-003** [MUST] The map opens centered on the campus at zoom 15. _Verify:_ initial camera. _Source:_ app/map/index.tsx:75-78,85
- **MAP-004** [MUST] An `About this map` menu links to the OpenStreetMap copyright page and the college's site. _Verify:_ open the menu. _Source:_ app/map/index.tsx:384; source/features/map/urls.ts:35
- **MAP-005** [MUST] The map shows the user's location when permitted, with the purpose string `Shows your location on the campus map.` _Verify:_ grant location. _Source:_ app.config.ts:240
- **MAP-006** [MUST] St. Olaf uses its server-provided style in light and dark variants, matching the color scheme. Carleton uses the carls-app style. _Verify:_ toggle dark mode. _Source:_ source/features/map/style-query.ts:12-34
- **MAP-007** [MUST] Tapping near a footprint selects it, trying 22, 8 and 1 pt hit radii. _Verify:_ map tap tests. _Source:_ app/map/index.tsx:218-234
- **MAP-008** [MUST] A selected place is highlighted in gold, and the camera animates over 500 ms to zoom 17. The fit keeps clear of the sheet and header. _Verify:_ tap a building. _Source:_ app/map/index.tsx:315
- **MAP-009** [MUST] The bottom sheet is always present on the map. It has collapsed, medium (0.4613) and large (0.9873) detents, and it cannot be dismissed. _Verify:_ drag down hard. _Source:_ app/map/index.tsx:465,475; source/features/map/lib/sheet-detents.ts:35-49
- **MAP-010** [MUST] The collapsed detent is at least 76 pt and grows to fit the measured header at any text size. _Verify:_ UI tests at AccessibilityXXXL. _Source:_ source/features/map/lib/sheet-detents.ts
- **MAP-011** [MUST] Focusing search raises the sheet to large. Picking a row from the large sheet drops it to medium. Tapping a footprint while collapsed raises it to medium. _Verify:_ sheet-moves tests and UI tests. _Source:_ source/features/map/lib/sheet-moves.ts
- **MAP-012** [MUST] The map stays interactive behind the sheet. _Verify:_ pan with the sheet at medium. _Source:_ app/map/index.tsx
- **MAP-013** [MUST] The search field placeholder is `Search for a place`. Search is debounced 200 ms, trimmed, and fuzzy-matches names and nicknames. _Verify:_ building-picker tests. _Source:_ source/features/map/building-picker.tsx:70
- **MAP-014** [MUST] No matches shows `No places match “<q>”.` and logs `map.search.empty`. _Verify:_ search gibberish. _Source:_ source/features/map/building-picker.tsx:352
- **MAP-015** [MUST] A load error shows `A problem occurred while loading: <error>` with `Tap to try again.` _Verify:_ fail the geojson. _Source:_ source/features/map/building-picker.tsx:344
- **MAP-016** [MUST] A render failure in the picker shows `A problem occurred while showing places.` with retry, not a crash. _Verify:_ error boundary test. _Source:_ source/features/map/building-picker.tsx:167
- **MAP-017** [MUST] Without a query, the picker shows a category grid. Tapping a category lists its places under a header with `Back` and pins them in the group color. _Verify:_ UI test. _Source:_ source/features/map/category-grid.tsx:29
- **MAP-018** [MUST] The category grid becomes a list at fontScale ≥ 1.2. _Verify:_ large-text run. _Source:_ source/features/map/category-grid.tsx
- **MAP-019** [MUST] When no category groups load, every place is listed instead. _Verify:_ fail categories. _Source:_ source/features/map/building-picker.tsx
- **MAP-020** [MUST] Search results are pinned on the map in red. Tapping a searched pin opens that place's card. _Verify:_ UI test testASearchedPinOpensItsOwnCard. _Source:_ source/features/map/map-pins-layer.tsx
- **MAP-021** [MUST] Recents shows up to 10 places per campus, newest first and without duplicates, persisted across launches. _Verify:_ recent-places tests. _Source:_ source/features/map/lib/recent-places.ts:4-9; source/features/map/store.ts:31
- **MAP-022** [MUST] Recents offers `Clear` (label `Clear Recents`) for the campus and a swipe `Remove` per row. _Verify:_ tap Clear. _Source:_ source/features/map/building-picker.tsx:91,384
- **MAP-023** [MUST] Opening a place opens a card whose title has id `card-title` and whose close button (`Close`, id `card-close-button`) returns to the list at its previous scroll position. _Verify:_ UI test testClosingACardKeepsTheListsPlace. _Source:_ source/features/map/place-stack-card.tsx
- **MAP-024** [MUST] Tiles, floors and rooms open their card on top of the current card, and closing pops back. _Verify:_ UI tests testATileOpensItsCardOverTheCardBeneath and testAFloorOpensWhatIsOnIt. _Source:_ source/features/map/place-stack-card.tsx
- **MAP-025** [MUST] Unknown ids show `Building not found.`, `Floor not found.` or `Place not found.` _Verify:_ deep link with a bad place. _Source:_ source/features/map/building-info.tsx:130; floor-card.tsx:62; venue-card.tsx:57
- **MAP-026** [MUST] A place with nothing to show displays `No Details` / `There's no more information about this place yet.` _Verify:_ fixture. _Source:_ source/features/map/building-info.tsx:241
- **MAP-027** [MUST] Building card sections appear in this order: actions, photos, Hours, Also at This Location, Accessible Parking, About, Good to Know, Rules, Departments, Offices, Directory, Floors, Links, Details/Address. Empty sections are left out. _Verify:_ building-info tests. _Source:_ source/features/map/building-info.tsx
- **MAP-028** [MUST] About text is clamped to 5 lines with a `MORE` control and a `Show more` accessibility action. _Verify:_ long description. _Source:_ modules/place-card-header
- **MAP-029** [MUST] Good to Know lists the abbreviation, wheelchair access, walking minutes and distance in locale units. _Verify:_ good-to-know tests. _Source:_ source/features/map/lib/good-to-know.ts:66,110
- **MAP-030** [MUST] Carousels show 6 tiles, plus a More tile when there are 8 or more items. _Verify:_ places-section tests. _Source:_ source/features/map/card/places-section.tsx
- **MAP-031** [MUST] Photos are 170 pt tiles labelled `Photo of <name>`, and each opens a zoomable viewer with Share and Close. _Verify:_ tap a photo. _Source:_ source/features/map/card/photo-strip.tsx:34
- **MAP-032** [MUST] The Address row opens Apple Maps with the label `Open <name> in Maps`. _Verify:_ tap it. _Source:_ source/features/map/urls.ts
- **MAP-033** [MUST] The `place` query param opens its place once, after data loads. _Verify:_ `/map?campus=stolaf&place=toh`. _Source:_ app/map/index.tsx
- **MAP-034** [MUST] When building data fails, the map stays pannable and shows `Couldn’t load building data. Pan around the map; some features won’t work.` _Verify:_ fail geojson. _Source:_ app/map/index.tsx:540
- **MAP-035** [MUST] The card header title marquees when too long. The marquee waits 6 s, repeats every 60 s, and does not run when Reduce Motion is on. _Verify:_ long title with Reduce Motion. _Source:_ modules/place-card-header
- **MAP-036** [MUST] The collapsed card fits its whole header, including at AccessibilityXXXL. _Verify:_ UI tests testTheCollapsedCardHoldsItsWholeHeader and testTheCollapsedCardKeepsItsHeaderTopAtTheLargestTextSize. _Source:_ source/features/map/building-info.tsx:63-66; source/features/map/lib/sheet-detents.ts:27-29
- **MAP-037** [MUST] Map geojson is cached for 1 h and categories for 5 min. Categories retry at most 3 times and do not retry on malformed files. _Verify:_ category-groups-query tests. _Source:_ source/features/map/query.ts:17; source/features/map/category-groups-query.ts:47,97
- **MAP-038** [MUST] The St. Olaf server proxies map geojson (1 h), styles (1 h) and categories (1 day). _Verify:_ response headers. _Source:_ ccc-server:source/ccci-stolaf-college/v1/map.ts:13-33, ccc-server:source/ccci-stolaf-college/v1/app-data.ts:12-19,28
- **MAP-039** [SHOULD] Walking directions are currently disabled (`WALKING_DIRECTIONS = false`). Enabling them should add a Directions action using `dirflg=w`. _Verify:_ flag flip. _Source:_ source/features/map/lib/card-actions.ts:14
- **MAP-040** [DEV] Under `--uitesting`, map, categories and directory data come from bundled fixtures. _Verify:_ UI run offline. _Source:_ source/features/map/query.ts
- **MAP-041** [MUST] Drag-to-dismiss photo viewers close after a drag of 15% of the height or a flick of 800 pt/s, fading as the drag progresses. _Verify:_ drag the viewer. _Source:_ modules/drag-to-dismiss

### Transit

- **TRN-001** [MUST] `/transit` is titled `Transit` and shows bus lines followed by other modes. _Verify:_ open the screen. _Source:_ app/transit/index.tsx; app/_layout.tsx:154
- **TRN-002** [MUST] The screen shows a loading state until both bus and modes queries settle. _Verify:_ slow network. _Source:_ app/transit/index.tsx
- **TRN-003** [MUST] A bus failure shows `Couldn't Load Bus Lines` / `A problem occurred while loading: <err>`. _Verify:_ fail transit/bus. _Source:_ app/transit/index.tsx:79
- **TRN-004** [MUST] No bus lines shows `No Bus Lines` / `Check back once the college publishes its routes.` _Verify:_ empty data. _Source:_ app/transit/index.tsx:85-87
- **TRN-005** [MUST] A modes failure shows `Couldn't Load Other Modes`. An empty list shows `No Other Modes` / `Check back once the college publishes its transit options.` _Verify:_ fail or empty modes. _Source:_ app/transit/index.tsx:112-120
- **TRN-006** [MUST] Other modes are grouped by category in data order, and each opens its external link. _Verify:_ tap a mode. _Source:_ source/features/transit/other-modes/query.ts
- **TRN-007** [MUST] Each line shows a status subtitle: `Running`, `Last Bus`, `Starts in <x>`, `Over for today`, or `Not running today`. _Verify:_ derive-line-state tests. _Source:_ source/features/transit/bus/lib/derive-line-state.ts:45-65
- **TRN-008** [MUST] Each line has a horizontal stop strip (id `stop-strip`) whose cells widen with the text size. _Verify:_ UI test testTheStripScrollsAndItsCellsOpenTheTimetable. _Source:_ source/features/transit/bus/widget.tsx:75; lib/stop-cell-width.ts:13
- **TRN-009** [MUST] The strip ends with `Next departure` (spoken `Next departure, <time>`) or `Last bus` (spoken `Last bus of the day`). _Verify:_ widget tests. _Source:_ source/features/transit/bus/widget.tsx:294
- **TRN-010** [MUST] Stops not served on a trip show `—` and are spoken `not served on this trip`. _Verify:_ widget test. _Source:_ source/features/transit/bus/components/times.tsx:9
- **TRN-011** [MUST] Tapping a strip cell opens that line's timetable sheet. _Verify:_ UI test. _Source:_ source/features/transit/bus/widget.tsx
- **TRN-012** [MUST] The footer reads `Bus routes and times subject to change without notice` with the All About Olaf credit. _Verify:_ scroll. _Source:_ source/features/transit/bus/constants.ts:1
- **TRN-013** [MUST] Pull-to-refresh refetches both transit queries, and statuses tick every minute. _Verify:_ pull. _Source:_ app/transit/index.tsx
- **TRN-014** [MUST] The line sheet title is the line name, with a `Close` button. _Verify:_ open a line. _Source:_ app/transit/line/[line].tsx
- **TRN-015** [MUST] `Pick a schedule` offers Sunday through Saturday, labels itself `Today` or the chosen day, and redraws the timetable. _Verify:_ UI test testPickingADayRedrawsTheTimetable. _Source:_ app/transit/line/[line].tsx:32-39
- **TRN-016** [MUST] The `Stops` section shows up to 3 upcoming departures per stop, joined by ` • `. _Verify:_ line tests. _Source:_ source/features/transit/bus/line.tsx
- **TRN-017** [MUST] Stops already passed collapse into `<n> previous stop(s)`, which expands on tap. _Verify:_ line tests. _Source:_ source/features/transit/bus/components/timetable-row.tsx:352
- **TRN-018** [MUST] The bus's current position is marked with a bus glyph (id `bus-on-rail`). _Verify:_ timetable-row test. _Source:_ source/features/transit/bus/components/timetable-row.tsx:47
- **TRN-019** [MUST] On a non-running day the sheet says `This line is not running today.`, naming the holiday when a closure applies. _Verify:_ closure fixture. _Source:_ source/features/transit/bus/line.tsx:125-126
- **TRN-020** [MUST] An unknown line shows `Line Not Found` / `No bus line is called “<line>”.` _Verify:_ deep link. _Source:_ app/transit/line/[line].tsx:81
- **TRN-021** [MUST] Tapping a stop opens `<line> Schedule` listing every time for that stop on the chosen day. _Verify:_ tap a stop. _Source:_ app/transit/line/[line].tsx:95; app/transit/line/stop.tsx
- **TRN-022** [MUST] A stop with no times shows `No departure times available`. An unknown stop shows `Stop Not Found`. _Verify:_ fixture. _Source:_ app/transit/line/stop.tsx:72,158
- **TRN-023** [MUST] Bus times are parsed strictly in `h:mma`. Malformed times must not show as valid departures. _Verify:_ parse-time tests. _Source:_ source/features/transit/bus/lib/parse-time.ts:1
- **TRN-024** [MUST] Bus data comes from `GET transit/bus` and modes from `GET transit/modes`. The server proxies both with a one-hour cache. _Verify:_ network log. _Source:_ source/features/transit/bus/query.ts:22, source/features/transit/other-modes/query.ts:23; ccc-server:source/ccci-stolaf-college/v1/transit.ts:7-15
- **TRN-025** [SHOULD] The bus ping animation should respect Reduce Motion. _Verify:_ enable Reduce Motion. _Source:_ source/features/transit/bus/components/timetable-row.tsx
- **TRN-026** [DEV] Under `--uitesting`, bus and modes data come from `docs/bus-times.json` and `docs/transportation.json`. _Verify:_ UI run. _Source:_ source/features/transit/bus/query.ts:19; other-modes/query.ts:20

## Existing test evidence

| Test | Kind | Covers |
|---|---|---|
| `ModuleHoursTests.testSearchNarrowsTheListToNothing` ([`uitests/ModuleHoursTests.swift:6`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleHoursTests.swift#L6)) | UI | HRS-007, HRS-008 |
| `testSwipingARowFavoritesTheBuilding` (`:20`) | UI | HRS-004, HRS-013 |
| `testTheDetailSheetLeadsToReportAndStillCloses` (`:46`) | UI | HRS-050, HRS-051, HRS-064 |
| `testDraggingTheDetailSheetRevealsTheRestOfItsContent` (`:71`) | UI | HRS-050 |
| `testUnsavedChangesGuard*` ×3 (`:95,106,118`) | UI | HRS-079 |
| `ModuleMapTests.testTheCollapsedSheetRisesForSearchAndForAFootprint` ([`uitests/ModuleMapTests.swift:21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleMapTests.swift#L21)) | UI | MAP-011 |
| `testTheCollapsedSheetHoldsTheSearchFieldAtTheLargestTextSize` (`:53`) | UI | MAP-010 |
| `testTheFullSheetDropsToMediumForARow` (`:78`) | UI | MAP-011 |
| `testTheCollapsedCardHoldsItsWholeHeader`, `...KeepsItsHeaderTopAtTheLargestTextSize` (`:98,116`) | UI | MAP-036 |
| `testClosingACardKeepsTheListsPlace` (`:132`) | UI | MAP-023 |
| `testATileOpensItsCardOverTheCardBeneath` (`:154`) | UI | MAP-024 |
| `testAFloorOpensWhatIsOnIt` (`:171`) | UI | MAP-024, MAP-033 |
| `testASearchedPinOpensItsOwnCard` (`:195`) | UI | MAP-020 |
| `ModuleTransitTests.testTheStripScrollsAndItsCellsOpenTheTimetable` ([`uitests/ModuleTransitTests.swift:10`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleTransitTests.swift#L10)) | UI | TRN-008, TRN-011 |
| `testPickingADayRedrawsTheTimetable` (`:23`) | UI | TRN-015 |
| building-hours `lib/__tests__` (contextual-status, get-short-building-status, find-open-window/parse-hours incl. DST, chapel, summarize-days, filter-buildings, listed-sections, picker-time, find-building-feature, format-times) | Jest | HRS-030–HRS-045, HRS-059, HRS-077 |
| `list/__tests__/building-list.test.tsx` | Jest | HRS-006, HRS-008, HRS-009, HRS-016 |
| `report/__tests__/report-screen.test.tsx`, `submit.test.ts`, `building-reducer` tests | Jest | HRS-070–HRS-089 |
| `detail` tests (building-cutout, hours-section) | Jest | HRS-054–HRS-058 |
| map `building-picker`, `building-info`, `sheet-moves`, `place-stack`, `good-to-know`, `recent-places`, `category-groups-query`, `style-query`, `generated-data` tests | Jest | MAP-006, MAP-011, MAP-013–MAP-030, MAP-037 |
| transit `widget`, `line`, `derive-line-state`, `get-current-bus-iteration`, `find-bus-stop-status`, `parse-time` tests | Jest | TRN-007–TRN-010, TRN-016–TRN-019, TRN-023 |
| `modules/timer`, `modules/time-format`, `modules/schedules` tests | Jest | HRS-019, HRS-042 |

**No automated coverage found for:**

- HRS-001, HRS-002, HRS-010, HRS-014 (persistence across relaunch), HRS-015, HRS-017, HRS-020, HRS-021
- HRS-046, HRS-060, HRS-061, HRS-062, HRS-086
- HRS-095–HRS-099
- MAP-001–MAP-009, MAP-012, MAP-031, MAP-032, MAP-034, MAP-035, MAP-038, MAP-039, MAP-041
- TRN-001–TRN-006, TRN-012–TRN-014, TRN-020–TRN-022, TRN-024, TRN-025

## Open questions

1. `/map` defaults to Carleton when `campus` is missing ([`app/map/index.tsx:122`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/map/index.tsx#L122)), while `/hours` defaults to St. Olaf. Is this intentional?
2. `breakSchedule` and `exceptions` (holidays, breaks) exist in the hours type but are never applied. Should statuses honor them?
3. The chapel schedule is hard-coded (a TODO says to fetch it). How are schedule changes and non-chapel days (breaks, summer) handled?
4. The hours list checks `isError` before data ([`app/hours/index.tsx:114`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/hours/index.tsx#L114)). After a failed background refetch with cached data, the full error view may replace good data (inferred).
5. The bus stop screen for another weekday still compares departures against "now", and `getScheduleForNow` uses the app's timezone, not the line's.
6. The `Error` line subtitle appears when the next start cannot be computed. What should readers see instead?
7. [`uitests/TestIdentifiers.swift:874`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/TestIdentifiers.swift#L874) sets `skippedDeparture = "None"`, but the UI renders `—`. `TransitScreen.swift:135` relies on that prefix, so the check may be stale.
8. The bus ping animation ignores Reduce Motion, while the card marquee respects it.
9. `isNotice` and `noticeMessage` on venues are unused. The link editor accepts any string as a URL.
10. `modules/schedules` (`normalizeCalendarInterval`) is not used by the app. Remove it or adopt it?
11. Dev time jumps are fixed 2026 dates and assume the live data has hours on those dates.
12. `WALKING_DIRECTIONS` is false, so the Directions action never shows. Is it planned?

---

[← 05. Directory, Campus Dictionary and Student Organizations](Spec-05-directory-dictionary-orgs) · [Spec index](Spec-00-Index) · [07. Olaf Messenger (the Mess) →](Spec-07-messenger)
