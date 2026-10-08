# 03. Dining menus

[← 02. More, About, Support, FAQs/Notices, Contributing, Telemetry and Developer Tools](Spec-02-info-support-developer) · [Spec index](Spec-00-Index) · [04. Calendar, events, news and athletics →](Spec-04-calendar-news-athletics)

The Menus area shows daily dining menus. St. Olaf has three cafés, and each one is a native tab of a single `Menus` screen: Stav Hall and The Cage come from Bon Appétit (BonApp), and The Pause comes from a hand-maintained YAML file in this repository that is published to GitHub Pages. A fourth tab, `Carleton`, lists five Carleton cafés (Burton, LDC, Weitz Center, Sayles Hill, Schulze). Each Carleton café opens as its own pushed BonApp menu screen. Every menu screen has a two-line navigation title: the café name over a subtitle that gives the day, the meal and its serving window, or the opening and closing hours. On screens with more than one meal, that title also opens a pull-down meal picker. A `Filters` bar button shows or hides a filter row with three controls: `Specials Only` (a toggle), `Stations` (a multi-select menu) and `Dietary Restrictions` (a multi-select sheet with BonApp-style dietary badges). The menu body is an inset-grouped list with a section for each station or sub-station. Each row shows the dish name, an optional description, a specials star and dietary badges. Tapping a row opens a `Nutrition` form sheet with a description, dietary tags and a Nutrition Facts-style panel. Filters and the chosen meal are in-memory state for each café and are never written to disk. Menu data is persisted through the React Query disk cache. The filter UI lives in the shared `@frogpond/filter` module, which this document describes in full.

## Source map

- Routes
  - [`app/menus/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/_layout.tsx) sets up the native tab bar (Stav Hall, The Cage, The Pause, Carleton) and the shared header host.
  - [`app/menus/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/index.tsx) is the Stav Hall tab (`cafe="stav-hall"`).
  - [`app/menus/the-cage.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/the-cage.tsx) is The Cage tab (`cafe="the-cage"`, `ignoreProvidedMenus`).
  - [`app/menus/the-pause.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/the-pause.tsx) is The Pause tab (GitHub-hosted menu, venue `The Pause Kitchen`).
  - [`app/menus/carleton.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/carleton.tsx) is the Carleton café chooser.
  - [`app/carleton-burton-menu.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/carleton-burton-menu.tsx), [`app/carleton-ldc-menu.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/carleton-ldc-menu.tsx), [`app/carleton-weitz-menu.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/carleton-weitz-menu.tsx), [`app/carleton-sayles-menu.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/carleton-sayles-menu.tsx) and [`app/carleton-schulze-menu.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/carleton-schulze-menu.tsx) are the Carleton café menus, one root-stack route each.
  - [`app/menu-item-detail/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menu-item-detail/_layout.tsx) and [`app/menu-item-detail/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menu-item-detail/index.tsx) are the item Nutrition sheet.
  - [`app/_layout.tsx:62-68,126-127`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L62-L68) registers the `menus` stack screen (title `Menus`) and `menu-item-detail` as `DETAIL_SHEET`.
  - [`app/developer/bon-app-picker.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/bon-app-picker.tsx) is the developer BonApp-by-ID picker (covered only as far as menu IDs go).
- Feature code (`source/features/menus/`)
  - `menu-bonapp.tsx` (`BonAppHostedMenu`), `menu-github.tsx` (`GitHubHostedMenu`), `menu-header.tsx` (header publish/host, meal picker, Filters button), `query.ts` (endpoints, keys, transforms, UI-test fixtures), `types.ts`
  - `lib/cafe-hours.ts`, `lib/cafe-message.ts`, `lib/daypart-hours.ts`, `lib/header-title.ts`, `lib/menu-view.ts`, `lib/process-menu-shorthands.ts`, `lib/trim-names.ts`
  - `fixtures/uitest-stav-menu.json` and `fixtures/uitest-stav-cafe.json` (UI-test fixtures dated `2026-09-05`)
- `modules/food-menu` (`@frogpond/food-menu`)
  - `index.ts`, `fancy-menu.tsx`, `food-item-row.tsx`, `food-item-detail.tsx`, `dietary-badge-view.tsx`, `dietary-tags-detail.tsx` (unused legacy RN view), `filter-menu-toolbar.tsx`, `types.ts`
  - `lib/apply-menu-filters.ts`, `build-filters.tsx`, `calculate-amount.ts`, `choose-meal.ts`, `closed.ts`, `dietary-badge.ts`, `dietary-icon-keys.ts`, `empty-message.ts`, `find-menu.ts`, `food-row-label.ts`, `is-featured.ts`, `meal-header.ts`, `meal-times.ts`, `nutrition-panel.ts`, `offer-specials.ts`, `scope-filter-options.ts`, `station-sections.ts`
- `modules/filter` (`@frogpond/filter`, which Menus, Course Search, Streaming Media and News share)
  - `index.ts`, `types.ts`, `tools.ts`, `apply-filters.ts`, `stringify-filters.ts`, `selected-options.ts`, `filter-toolbar.tsx`, `filter-toolbar-button.tsx`, `filter-toggle.tsx`, `filter-menu.tsx`, `filter-sheet.tsx`
  - `lib/filter-shape.ts`, `lib/option-label.ts`, `lib/select-options.ts`, `lib/trigger-label.tsx`, `lib/trigger-modifiers.ts`
- Supporting code read
  - [`source/lib/use-has-ever-been-focused.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-has-ever-been-focused.ts), [`source/components/navigation-title.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/navigation-title.tsx), [`source/components/sheet-close-button.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/sheet-close-button.tsx), [`source/components/rows.tsx:106-125`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/rows.tsx#L106-L125)
  - [`source/features/building-hours/query.ts:64-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/building-hours/query.ts#L64-L71) (`buildingByNameOptions`), [`source/features/building-hours/lib/format-times.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/building-hours/lib/format-times.ts)
  - [`modules/time-format/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/time-format/index.ts), [`modules/timer/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts), [`modules/notice/notice.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx), [`modules/notice/loading.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/loading.tsx), [`modules/toolbar/toolbar.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/toolbar/toolbar.tsx), [`modules/sheet-section/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/sheet-section/index.tsx)
  - [`source/init/tanstack-query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts), [`source/init/api.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/api.ts), [`source/init/constants.ts:18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/constants.ts#L18), [`source/lib/constants.ts:3-6,20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/constants.ts#L3-L6)
  - [`source/features/views.ts:70-76`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L70-L76), [`source/features/quick-actions/destinations.ts:16-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/quick-actions/destinations.ts#L16-L30), [`source/lib/sheet-dismissal.ts:9-19`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/sheet-dismissal.ts#L9-L19)
  - [`data/pause-menu.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/pause-menu.yaml)
- Server
  - [`ccc-server:source/ccci-stolaf-college/index.ts:40-72`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L40-L72) and `ccc-server:source/ccci-carleton-college/index.ts:31-…` register the food routes (the two institutions use identical route tables).
  - [`ccc-server:source/ccci-stolaf-college/v1/menu.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/menu.ts) and [`ccc-server:source/ccci-carleton-college/v1/menu.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-carleton-college/v1/menu.ts) are the handlers. They are identical apart from a cosmetic alias.
  - [`ccc-server:source/menus-bonapp/index.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/index.ts), `helpers.ts`, `clean.ts`, `extract-bamco.ts` and `types.ts` handle BonApp scraping, cleaning and schemas.
  - [`ccc-server:source/ccci-stolaf-college/v1/gh-pages.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/gh-pages.ts) builds the GitHub Pages URL for the Pause menu.
- Tests
  - [`uitests/ModuleMenusTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleMenusTests.swift), [`uitests/ModuleFilterTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleFilterTests.swift), [`uitests/Screens/MenusScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/MenusScreen.swift), [`uitests/Screens/FilterScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/FilterScreen.swift), [`uitests/TestIdentifiers.swift:316-396`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/TestIdentifiers.swift#L316-L396)
  - [`uitests/Chaos/ChaosRoutes.swift:47-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosRoutes.swift#L47-L50) (chaos teleport routes only)
  - `source/features/menus/__tests__/*` and `source/features/menus/lib/__tests__/*`
  - `modules/food-menu/__tests__/*` and `modules/food-menu/lib/__tests__/*`
  - `modules/filter/__tests__/*` and `modules/filter/lib/__tests__/*`

## Screens

### Menus (tab container), route `/menus`

- **Entry points:**
  - The Home tile `Menus` (icon `fork.knife`, green gradient) opens `/menus` ([`source/features/views.ts:70-76`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L70-L76)).
  - The Home Screen quick action `Stav Menu` (icon `fork.knife`) opens `/menus`. The quick action `Cage Menu` (icon `cup.and.saucer.fill`) opens `/menus/the-cage`. Both are among the default quick actions ([`source/features/quick-actions/destinations.ts:16-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/quick-actions/destinations.ts#L16-L28)).
  - Deep links to `menus`, `menus/the-cage`, `menus/the-pause` and `menus/carleton` also work, because the chaos route list teleports to them ([`uitests/Chaos/ChaosRoutes.swift:47-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosRoutes.swift#L47-L50)).
- **Stack title:** `Menus` is the fallback ([`app/_layout.tsx:126`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L126)). It is immediately replaced by the focused café's published header (see Menu header). The back button shows its minimal form (`headerBackButtonDisplayMode: 'minimal'`).
- **Tabs:** These are native iOS tabs (`NativeTabs`), in this order ([`app/menus/_layout.tsx:13-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/_layout.tsx#L13-L30)).

  | Tab route | Label | SF Symbol |
  |---|---|---|
  | `index` | `Stav Hall` | `fork.knife` |
  | `the-cage` | `The Cage` | `cup.and.saucer.fill` |
  | `the-pause` | `The Pause` | `pawprint.fill` |
  | `carleton` | `Carleton` | `list.bullet` |

- **Lazy mount:** Every café tab shows a plain spinner (`LoadingView`, default text `Loading…`) until the tab has been focused once. After that the tab stays mounted for as long as the Menus screen exists, and its menu state survives switches between tabs ([`app/menus/index.tsx:10-18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/index.tsx#L10-L18), [`source/lib/use-has-ever-been-focused.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-has-ever-been-focused.ts)).
- **Single header:** All four tabs share one navigation bar. Only the focused tab may publish its header. A tab that was visited earlier but is no longer focused cannot change the title ([`source/features/menus/menu-header.tsx:84-157`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L84-L157)).

### St. Olaf BonApp café menu (Stav Hall `/menus` and The Cage `/menus/the-cage`)

- **Component:** `BonAppHostedMenu`. Stav Hall uses `cafe="stav-hall"` and `name="Stav Hall"`. The Cage uses `cafe="the-cage"`, `name="The Cage"` and `ignoreProvidedMenus` ([`app/menus/index.tsx:21-32`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/index.tsx#L21-L32), [`app/menus/the-cage.tsx:21-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/the-cage.tsx#L21-L31)).
- **Loading messages:** While loading, the screen shows a spinner with one message picked at random from the café's list. The ellipsis is U+2026.
  - Stav Hall: `Hunting Ferndale Turkey…`, `Tracking wild vegan burgers…`, `"Cooking" some lutefisk…`, `Finding more mugs…`, `Waiting for omelets…`, `Putting out more cookies…`
  - The Cage: `Checking for vegan cookies…`, `Serving up some shakes…`, `Waiting for menu screens to change…`, `Frying chicken…`, `Brewing coffee…`
- **States**, checked in this order ([`source/features/menus/menu-bonapp.tsx:290-355`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L290-L355)):
  1. **Loading:** no menu data yet and a fetch is running, or a cached-data restore is pending. The screen shows `LoadingView` with the sampled message.
  2. **Offline:** no menu data and the fetch is paused for lack of network. The screen shows a notice with SF Symbol `wifi.slash`, title `Offline`, and the description `You're offline, and this menu hasn't been saved on this phone yet. It will load once you're back online.` (`lib/menu-view.ts:48-49`).
  3. **Error:** no menu data and the fetch failed. The screen shows a notice with SF Symbol `exclamationmark.triangle`, title `Couldn’t Load the Menu` (curly apostrophe), and a `Try Again` button that refetches the menu only. The description is the error message. There is one exception: if the message is exactly `JSON Parse error: Unrecognized token '<'`, the description is `Something between you and BonApp is having problems. Try again in a minute or two?`. A non-Error value gives the description `Unknown Error: Not an Error` (`menu-bonapp.tsx:133-143,298-312`).
  4. **Café details still loading** for the first time while the menu has already arrived: the loading view stays up (`menu-bonapp.tsx:314-316`).
  5. **Unknown café:** the café-details response has an array in `cafe`. The screen shows a notice with SF Symbol `fork.knife`, title `Café Not Found`, and the description `There is no café with ID #<cafe>.` (`menu-bonapp.tsx:318-326`).
  6. **No days:** the menu response has `days: []`. The screen shows a notice with SF Symbol `fork.knife`, title `No Menu Today`, and the description `<name> has not posted a menu for today.` (`menu-bonapp.tsx:328-336`).
  7. **Content:** the menu body (see Menu body). Cached data always wins: a refetch that fails, or a refetch that is waiting for the network, leaves the cached menu on screen (`lib/menu-view.ts:35-45`).
  - If the café details fail to load, the menu still appears, without hours or a closure message (`menu-bonapp.tsx:188-201`).
  - Whenever a notice replaces the menu, the header drops the meal picker and the meal window (`menu-bonapp.tsx:231-233`).
- **Pull to refresh:** refetches both the café details and the menu. The spinner stays up until both settle (`menu-bonapp.tsx:285-288`, `fancy-menu.tsx:312-318`).
- **Day rollover:** The body's clock advances only when the calendar day changes in `America/Chicago`. When it does, new query keys for the new day are fetched, and the meal and filters are rebuilt if the meal labels differ. The header's clock ticks every minute on the minute boundary (`menu-bonapp.tsx:146-161`, [`modules/timer/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts)).
- **Header day:** The header names the day of the menu actually received (`days[0].date`). If the server answers today's request with an earlier day's menu, the header shows that day, and today's café hours are not used (`menu-bonapp.tsx:203-229`).
- **Item tap:** Tapping an item opens `/menu-item-detail` with `{source: 'bonapp', cafe: '<cafe>', day: 'YYYY-MM-DD', itemId}`. A café identified by ID passes `cafeId` instead of `cafe` (`menu-bonapp.tsx:272-283`).

### The Pause, route `/menus/the-pause`

- **Component:** `GitHubHostedMenu`. Both `name` and `venue` are `The Pause Kitchen`, so the navigation title reads `The Pause Kitchen` even though the tab says `The Pause` ([`app/menus/the-pause.tsx:22-33`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/the-pause.tsx#L22-L33), `lib/cafe-hours.ts:42`).
- **Loading messages:** `Mixing up a shake…`, `Spinning up pizzas…`, `Turning up the music…`, `Putting ice cream on the cookies…`, `Fixing the oven…`
- **States** (`menu-github.tsx:124-148`):
  - Loading shows the sampled message.
  - Offline shows the same `Offline` notice as above.
  - Error shows the generic `LoadErrorView`: title `Couldn’t Load`, the error message as the description (or `Something went wrong.`), SF Symbol `exclamationmark.triangle`, and a `Try Again` button ([`modules/notice/notice.tsx:70-100`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx#L70-L100)).
  - Content shows the menu body.
- **Meals:** There is always exactly one meal, labelled `Menu`, running `0:00`–`23:59`. Because there is only one meal, there is no meal picker and no meal window (`query.ts:190-197`).
- **Hours:** The header hours come from the St. Olaf building-hours venue `The Pause Kitchen`, not from the menu (see Behaviors: venue hours). The header weekday comes from the live clock, and no full date is shown (`menu-github.tsx:70-111`).
- **Item tap:** Tapping an item opens `/menu-item-detail` with `{source: 'pause', itemId}` (`menu-github.tsx:115-122`).
- **Pull to refresh:** refetches the menu only. Venue hours are not refetched (`menu-github.tsx:146`).

### Carleton chooser, route `/menus/carleton`

- **Layout:** an inset-grouped list on `systemGroupedBackground`, with one section of navigation rows. Each row shows its title, a push chevron accessory, and the accessibility label = title ([`app/menus/carleton.tsx:33-55`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/carleton.tsx#L33-L55), [`source/components/rows.tsx:106-125`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/rows.tsx#L106-L125)).
- **Rows, in order:**

  | Title | Route |
  |---|---|
  | `Burton` | `/carleton-burton-menu` |
  | `LDC` | `/carleton-ldc-menu` |
  | `Weitz Center` | `/carleton-weitz-menu` |
  | `Sayles Hill` | `/carleton-sayles-menu` |
  | `Schulze` | `/carleton-schulze-menu` |

- **Header:** While this tab is focused, the header shows the title `Carleton` with no subtitle (empty), no meal picker and no `Filters` button. This is published so the previous café's title and picker do not linger ([`app/menus/carleton.tsx:14-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/carleton.tsx#L14-L31)).

### Carleton café menus, routes `/carleton-{burton,ldc,weitz,sayles,schulze}-menu`

- **How they are reached:** They are pushed onto the root stack from the Carleton chooser. Each wraps its own header provider and host, so it owns its own navigation bar ([`app/carleton-burton-menu.tsx:8-11`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/carleton-burton-menu.tsx#L8-L11)).
- **Parameters per café:**

  | Route | `cafe` | Title | Loading messages |
  |---|---|---|---|
  | burton | `burton` | `Burton` | `Searching for Schiller…` |
  | ldc | `ldc` | `LDC` | `Tracking down empty seats…` |
  | weitz | `weitz` | `Weitz Center` | `Observing the artwork…`, `Previewing performances…` |
  | sayles | `sayles` | `Sayles Hill` | `Engaging in people-watching…`, `Checking the mail…` |
  | schulze | `schulze` | `Schulze` | `Pulling an espresso…`, `Scooping the ice cream…` |

- **Behavior:** identical to the St. Olaf BonApp café menu. Carleton menus use the provided stations, not `ignoreProvidedMenus`.
- **Server:** These are fetched from the configured St. Olaf API host (`client`), not the Carleton host (see Data).
- **Back:** returns to the Menus screen with the Carleton tab still selected (inferred from stack navigation).

### Menu header (navigation bar of every menu screen)

The header is published by the focused screen and drawn by `MenuHeaderHost` ([`source/features/menus/menu-header.tsx:167-243`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L167-L243)).

- **Title (line 1):** the café name. Style is `headline`, label color, one line, minimum scale 0.85. The plain string title is also set, and VoiceOver uses it as a fallback (`navigation-title.tsx:35-40`). The title host is a fixed 260×44 pt (`navigation-title.tsx:140-149`).
- **Subtitle (line 2):** style `caption`, `secondaryLabel`, one line, minimum scale 0.7. Its text comes from `menuSubtitle` (`lib/header-title.ts:49-60`):
  - Parts are joined with ` • `.
  - **Open:** `[weekday, meal, time]`. A meal whose name only repeats the café name is dropped. The weekday is the short form (e.g. `Sat`) when a meal remains on the line, and the long form (e.g. `Saturday`) otherwise. Example: `Sat • Lunch • 10:30AM – 2PM`.
  - **Closed with a reopening phrase:** `<weekdayLong> • <reopening>`, e.g. `Sunday • Opens at 4 PM`.
  - **Closed with no reopening phrase:** empty, so the name stands alone.
- **Loading:** While loading (and not closed), the subtitle reads `<weekdayLong> • ` followed by a redacted placeholder the width of `00:00AM – 00:00PM` (`menu-header.tsx:265-274,368-370`).
- **Meal picker:** If the screen has more than one meal, the whole title (name, subtitle and a `chevron.down` in an 18 pt `tertiarySystemFill` circle, caption2 bold, `secondaryLabel`) is the label of a native pull-down `Menu` (`menu-header.tsx:286-317,374-379`).
  - The menu has one section. Its title is the full medium date (e.g. `Sat, Sep 5`). If no date is published, the title falls back to `Today's Menus`.
  - Each meal is a toggle row with a checkmark on the meal currently shown. The row label is the meal name, plus a second line with its window when one exists (`menu-header.tsx:329-352`).
  - Selecting a meal switches the body to that meal. Selecting the already-selected meal does nothing.
  - With one meal, or none, there is no picker and the title is not a button.
- **`Filters` button:** a right-side toolbar button with SF Symbol `line.3.horizontal.decrease` and accessibility label `Filters`. It is drawn in its selected state while the filter row is visible. Tapping it toggles the filter row. It appears on every BonApp and Pause menu screen, but not on the Carleton chooser (`menu-header.tsx:231-240`).

### Menu body (`FoodMenu` / `FancyMenu`)

All menu screens share this body ([`modules/food-menu/fancy-menu.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx)).

- **Background:** `systemGroupedBackground`.
- **Filter row (optional):** shown only while the `Filters` toggle is on. It starts collapsed on every screen mount (`menu-bonapp.tsx:170-175`). It is a horizontally scrolling toolbar that contains every non-picker filter: `Specials Only`, `Stations` and `Dietary Restrictions`, each shown only when it has something to offer. If the day's menu has no food items at all, the row is drawn empty (`filter-menu-toolbar.tsx:17-25`, `fancy-menu.tsx:283-303`).
- **List:** inset-grouped. Each section is one station, or one sub-station of a station (see Behaviors: station grouping).
  - A section header is the station title in the system section-header style. The first section of a station that has a `note` adds the note under the title in footnote, `secondaryLabel` (`fancy-menu.tsx:146-164,231-240`).
  - A section whose only item is labelled `Closed` (case-insensitive) is drawn as a `ContentUnavailableView`. Its SF Symbol is `clock` and its title is the station name. The description is `Closed`, unless the station name is itself `Closed`. The section has no header title (`fancy-menu.tsx:326-335`).
- **Empty list:** If no sections remain, the list shows one line of secondary text with padding (see Behaviors: empty messages) (`fancy-menu.tsx:321-324`).
- **Food row:** a plain-style button, with the whole row tappable (`food-item-row.tsx:72-122`). From leading to trailing:
  - a `star.fill` (footnote, secondary) when the item is `special` and `Specials Only` is not active
  - the dish label, with the description under it in footnote, secondary, when present
  - trailing dietary badges 6 pt apart, in the café's cor-icon order

  The accessibility identifier is `food-row-<label>`. Tapping the row opens the item detail.

### Item detail (Nutrition sheet), route `/menu-item-detail`

- **Parameters:** `source` (`bonapp` or `pause`), `cafe?`, `cafeId?`, `day?` (YYYY-MM-DD), and `itemId` ([`app/menu-item-detail/index.tsx:12-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menu-item-detail/index.tsx#L12-L21)).
- **Presentation:** a form sheet with detents 0.68 and 0.999, a visible grabber, and the content behind dimmed at every detent. The root header is hidden. The sheet has its own stack whose back button uses the minimal form ([`app/_layout.tsx:62-68`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L62-L68), [`app/menu-item-detail/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menu-item-detail/_layout.tsx), [`source/lib/constants.ts:20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/constants.ts#L20)). It is counted as a sheet route for dismissal ([`source/lib/sheet-dismissal.ts:10`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/sheet-dismissal.ts#L10)).
- **Toolbar:** a `Close` button at top left (SF Symbol `xmark`, accessibility label `Close`, separate background). It dismisses the sheet once, even if pressed twice ([`source/components/sheet-close-button.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/sheet-close-button.tsx)).
- **Title:** `Nutrition` while loading, in an error or offline state, or when the item is not found. Once the item has loaded, the title is the dish label (`index.tsx:37-41,94-99`).
- **States:**
  - unknown `source`: a notice with SF Symbol `fork.knife` and title `Menu Item Not Found`
  - loading: a spinner, `Loading…`
  - offline with nothing cached: the `Offline` notice
  - error: `LoadErrorView`, titled `Couldn’t Load`, with `Try Again`
  - item ID not in the menu: `Menu Item Not Found`
  - content: the detail view
- **Detail view** ([`modules/food-menu/food-item-detail.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-detail.tsx)): an inset-grouped list on `systemGroupedBackground`.
  - Section `Description` (only if the item has a description): the description text.
  - Section `Dietary` (only if the item carries known cor-icons): one row per icon with its badge and the café's label for that icon.
  - Section `Nutrition`, always present:
    - the serving size row, if reported
    - the calories block: a caption `Amount per serving`, then the calories label and amount in title3 bold
    - nutrient rows in panel order. A row is the name followed by the amount, with monospaced digits. Top-level nutrient names are semibold; nested nutrients are indented 16 pt and are not bold.
    - the footer `As reported by the cafe.` if anything was shown, or otherwise the secondary text `No nutritional information`

### Developer BonApp Picker, route `/developer/bon-app-picker` (DEV)

- **Entry:** Reached from Developer → `Bon Appetit Picker`. The title is `Dev BonApp Picker` ([`app/developer/bon-app-picker.tsx:22`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/bon-app-picker.tsx#L22), [`source/features/developer/developer.tsx:29,60`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/developer.tsx#L29)).
- **Layout:** A toolbar holds a numeric text field with placeholder `id`. On end-editing, input that is not all digits is ignored.
- **Empty state:** The notice `No Café ID` with the description `Enter a café’s ID to see its menu.` (SF Symbol `fork.knife`).
- **With an ID:** a `BonAppHostedMenu` with `cafe={id}` and name `BonApp`, keyed by ID so a new ID gives a fresh menu.
- **No header controls:** No header provider wraps the picker, so the menu's header, meal picker and `Filters` button are never drawn. The filter row therefore stays hidden (inferred from `menu-header.tsx:113-126`, since `publish` is null outside a provider).
- **Valid IDs:** The server accepts only `261, 262, 263, 35, 36, 34, 458` (see Data).

## Data

### Base URL and client

- **Primary host:** All menu requests use `client`. Its base is the stored server address, or `https://stolaf.frogpond.tech/v1/` by default ([`source/init/api.ts:11-19`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/api.ts#L11-L19), [`source/lib/constants.ts:3`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/constants.ts#L3)).
- **Carleton:** The Carleton cafés are also requested from this St. Olaf host. The Carleton host `https://carleton.frogpond.tech/v1/` is never used for menus, though the Carleton server has identical routes.
- **Venue hours** for The Pause use `client` as well (`spaces/hours`, campus `stolaf`).

### Endpoints

| App request (relative to base) | Server route | Handler and upstream |
|---|---|---|
| `GET food/named/menu/<cafe>` for `stav-hall`, `the-cage`, `burton`, `ldc`, `sayles`, `weitz`, `schulze` | `/v1/food/named/menu/<cafe>` | `<cafe>Menu` → `bonapp.menu(CAFE_URLS.x)` ([`ccc-server:source/ccci-stolaf-college/v1/menu.ts:90-207`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/menu.ts#L90-L207)) |
| `GET food/named/cafe/<cafe>` (same cafés) | `/v1/food/named/cafe/<cafe>` | `<cafe>Cafe` → `bonapp.cafe(CAFE_URLS.x)` |
| `GET food/menu/<id>?cafeId=<id>` (cafe given by ID) | `/v1/food/menu/:cafeId` | `bonAppMenu`. It reads `cafeId` from the path; the query string is ignored. If the ID is not in `CAFE_ID_TO_URL`, it returns 400 `cafeId must be one of 261, 262, 263, 35, 36, 34, 458` (`menu.ts:48-59`). |
| `GET food/cafe/<id>?cafeId=<id>` | `/v1/food/cafe/:cafeId` | `bonAppCafe`, with the same validation (`menu.ts:61-72`) |
| `GET food/named/menu/the-pause` | `/v1/food/named/menu/the-pause` | `pauseMenu` → `getJson('https://stolaf.dev/AAO-React-Native/pause-menu.json')` (`menu.ts:7-9,41-46`, `gh-pages.ts:1-7`) |
| `GET spaces/hours` | (see Hours spec) | `buildingByNameOptions('stolaf', 'The Pause Kitchen')` selects one venue ([`source/features/building-hours/query.ts:64-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/building-hours/query.ts#L64-L71)) |

- Server routes that exist but the app never calls (grep):
  - `/v1/food/item/:itemId` proxies `https://legacy.cafebonappetit.com/api/2/items?item=<id>`.
  - `food/named/{menu,cafe}/kings-room` and `food/named/{menu,cafe}/the-cave` serve two more St. Olaf cafés.
- Upstream BonApp page URLs (`menu.ts:15-25`):

  | Café | Page |
  |---|---|
  | stav | `https://stolaf.cafebonappetit.com/cafe/stav-hall/` |
  | cage | `…/the-cage/` |
  | kingsRoom | `…/the-kings-room/` |
  | cave | `…/the-cave/` |
  | burton | `https://carleton.cafebonappetit.com/cafe/burton/` |
  | ldc | `…/east-hall/` |
  | sayles | `…/sayles-cafe/` |
  | weitz | `…/weitz-cafe/` |
  | schulze | `…/schulze-cafe/` |

  ID map: `261 stav`, `262 cage`, `263 kingsRoom`, `35 burton`, `36 ldc`, `34 sayles`, `458 weitz`. Schulze and Cave have no ID.
- **Server caching:** Every food route sets `Cache-Control: public, max-age=3600` and keeps a 1-hour server-side response cache (`ctx.cacheControl(ONE_HOUR)`, `ctx.cached(ONE_HOUR)`).

### Server processing (BonApp)

- **Scraping:** The server downloads the café HTML page and reads the inline `Bamco.*` assignments: `menu_items`, `cor_icons`, `dayparts['<id>']` and `current_cafe` ([`ccc-server:source/menus-bonapp/extract-bamco.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/extract-bamco.ts)).
  - A page with no `Bamco` assignment counts as a closed café.
  - An unreadable format throws `BamcoFormatError`.
- **Menu response** ([`ccc-server:source/menus-bonapp/index.ts:67-97`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/index.ts#L67-L97)):
  - `{cor_icons, items, days: [{date: campusToday(), cafe: {name, menu_id: '1', dayparts: [[...dayparts]]}}]}`
  - `cor_icons` is coerced from `[]` to `{}`.
  - Items are cleaned (`clean.ts`):
    - Station: HTML text, a leading `@` stripped, title-cased.
    - Sub-station: HTML text, title-cased.
    - Label: HTML text, trailing parenthetical tags removed repeatedly, title-cased.
    - Description: HTML text with whitespace collapsed.
    - Daypart station labels are cleaned the same way as station names.
  - `campusToday()` is the `America/Chicago` date (`helpers.ts:133-135`).
  - Validated fields the app uses ([`ccc-server:source/menus-bonapp/types.ts:93-165`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/types.ts#L93-L165)):
    - item: `cor_icon` (`{id: label}` or `[]`), `description`, `id`, `label`, `nutrition_details` (objects of `{label, value(string), unit}`), `special` (0/1), `station`, `sub_station`, `sub_station_order`, `tier` (1, 2 or 3, coerced from a string)
    - station: `order_id`, `id`, `label`, `note`, `items[]`
    - daypart: `label`, `starttime` and `endtime` (`HH:MM`)
    - cor icon: `label`, `description`, `image`, `sort`, …
- **Closed café** (no Bamco data). The response is `CafeMenuIsClosed()`, which is still HTTP 200 ([`ccc-server:source/menus-bonapp/helpers.ts:42-133`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/helpers.ts#L42-L133)):
  - one daypart: label `Closed`, `00:00`–`24:00`, abbreviation `CLSD`
  - one station `Closed` holding item `1`, which has label, station and sub_station all `Closed` and `special: 1`
- **Scrape or parse error.** The response is `CafeMenuWithError()`, also HTTP 200 ([`ccc-server:source/menus-bonapp/helpers.ts:135-166`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/helpers.ts#L135-L166)):
  - a daypart `Errored` whose station note is the error text
  - one item, label `Could not load the BonApp menu data`, station `error!?‽`, sub_station `error…`, description `Please email allaboutolaf@frogpond.tech: <error>`
- **Café response** (`index.ts:26-61`):
  - `{cafe: {name, address…: '' defaults, message: '', days: [{date: campusToday(), dayparts: [{id, label, message, starttime, endtime}], status: '', message: false}]}}`
  - Closed page: `CustomCafe('Café is closed')`. Fetch error: `CustomCafe('Could not load café from BonApp')`.
  - Both produce `name: 'Café'`, `days: [{date, dayparts: [], message}]` (`helpers.ts:137-151`).
  - `status` is never set to `closed` by the server.

### Pause menu data

- **Source:** [`data/pause-menu.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/pause-menu.yaml), bundled by [`scripts/bundle-data.mjs`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/bundle-data.mjs) into `docs/pause-menu.json` and published to GitHub Pages. The shape is `{data: {foodItems, stationMenus, corIcons}}`. `corIcons` is `{}`.
- **Stations** (YAML order): `Pizza` (note `To order 4+ pizzas, please visit Oleville 24 hours in advance.`), `Specialty Pizza`, `Toppings`, `Quesadilla` (note `Salsa & Sour Cream are extra`), `Pita`, `Savory`, `Shakes` (note `Mixins: M&Ms, Oreos, Reese’s Peanut Butter Cups`), `Soft-Serve` (note `Hand-swirled in a cup or a cone`), `Late-Night Feast`, `Fountain & Bottled Drinks` ([`data/pause-menu.yaml:1-11`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/pause-menu.yaml#L1-L11)).
- **App transform** ([`source/features/menus/query.ts:176-204`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L176-L204)):
  - Every food item is given default fields. Its `id` is its index in the list as a string (`"0"`, `"1"`, …).
  - Every station is given `id` and `order_id` equal to its index. A station's `items` are the IDs of food items whose `station` equals the station `label` exactly.
  - One meal is produced: `{label: 'Menu', starttime: '0:00', endtime: '23:59', stations}`.
  - Pause labels are **not** trimmed or title-cased. For example, `Small Pizza (12 in)` keeps its parenthetical.

### App transforms of BonApp data

- **`prepareFood`** is applied to every item in the menu (`query.ts:70-85`):
  - `station`: the `<strong>@X</strong>` wrapper is reduced to `X`, then entities are decoded, then the result is lax-title-cased.
  - `sub_station`: decoded, then title-cased (an empty string stays empty).
  - `label`: decoded, whitespace collapsed, trailing ` (…)` groups stripped repeatedly, then title-cased (`lib/trim-names.ts`).
  - `description`: HTML parsed, then inner text joined with spaces.
- **Meals** (`getMeals`, `menu-bonapp.tsx:108-131`):
  - The app uses `days[0]` only. With no day there are no meals and the `No Menu Today` notice appears.
  - If `dayparts[0]` is non-empty, each daypart becomes a meal (label, starttime, endtime and stations), in server order.
  - If `dayparts[0]` is empty, there is one meal `Menu`, `0:00`–`23:59`, with stations built from the items.
  - Station labels are decoded and title-cased.
- **`ignoreProvidedMenus`** (The Cage, and any café with no dayparts): stations are rebuilt by grouping every item in the day by its `station`, using `Object.values` order. That is ascending numeric item-ID order, because the IDs are integer-like strings (inferred from JS semantics). The resulting stations have `id` and `order_id` equal to their index, and empty `note` and `price` (`menu-bonapp.tsx:52-80`). Every meal then shows the **same** all-items stations.
- **Station items:** the IDs listed in the station's `items`, dereferenced. IDs missing from `items` are skipped. The station order is the server order; the app does no sorting.

### React Query caching

- **BonApp menu:** key `['cafe-menu', 'bonApp', <path>, <YYYY-MM-DD>]`, `staleTime` 1 h. The path is `food/named/menu/<cafe>` or `food/menu/<id>?cafeId=<id>` (`query.ts:28-31,137-142`).
- **BonApp café details:** key `['cafe-info', 'bonApp', <path>, <day>]`, `staleTime` 1 h (`query.ts:33-36,119-134`).
- **BonApp item detail:** the **same** key and fetch as the menu, with a `select` of `{item: prepareFood(data)[itemId], icons: data.cor_icons}`. The detail is therefore served from the menu cache without a new request when that is warm (`query.ts:144-158`).
- **Pause menu:** key `['cafe-menu', 'hosted', 'food/named/menu/the-pause']`. There is no `staleTime`, so the data is stale immediately: it refetches on every mount, on app foreground and on reconnect. The `select` transforms it. The item detail uses the same key with a `select` of `{item, icons}` (`query.ts:206-221`).
- **Pause venue hours:** key `['stolaf', 'buildings']`, shared with the Hours screen. The `select` picks the building named `The Pause Kitchen` (`building-hours/query.ts:64-71`).
- **Global defaults** ([`source/init/tanstack-query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts)):
  - `gcTime` is 24 h.
  - Successful queries are persisted to AsyncStorage through the persister, with a buster of `<nativeApplicationVersion>+<nativeBuildVersion>`. A cache saved by another build is dropped.
  - App foreground sets focus, which refetches stale queries. Network reconnect sets online, which also refetches.
- **Persisted cache on cold launch:** Yesterday's menu can be restored, but the day in the key means today's key misses it. A new fetch therefore runs, and yesterday's data is not shown under today's key (`query.ts:23-27`).

### UI-test data

When launched with the UI-testing launch argument (`isUITesting`):

- `food/named/menu/stav-hall` and `food/named/cafe/stav-hall` are answered from `fixtures/uitest-stav-*.json`, dated `2026-09-05`. The café fixture has Breakfast 07:15–09:45, Lunch 10:30–14:00 and Dinner 16:30–20:00 (`query.ts:95-101,109-112,125-128`).
- The Pause menu comes from the bundled `docs/pause-menu.json` (`query.ts:168-170`).
- St. Olaf building hours come from the bundled `docs/building-hours.json` (`building-hours/query.ts:46-48`).
- The Cage and the Carleton cafés still go to the network.
- The clock is frozen at `2026-09-05T12:00:00-05:00`, a Saturday at noon in Chicago, so screens open on Lunch ([`modules/timer/index.ts:12,116-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L12)).

## Persisted state

| State | Where | Type / default | Lifetime | Effect |
|---|---|---|---|---|
| Menu, café, Pause and venue query data | React Query cache persisted to AsyncStorage ([`source/init/tanstack-query.ts:90-148`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts#L90-L148)) | JSON of successful queries | `gcTime` 24 h; dropped when the build changes | Lets a menu show offline or after a failed refetch |
| Selected meal | `FancyMenu` component state (picker filter) | Chosen by clock at first build | While that café's menu body is mounted. Lost when the Menus screen is popped, and rebuilt when the day's meal labels change | Which meal is shown |
| Filters (Specials Only, Stations, Dietary) | `FancyMenu` component state | Specials on; Stations and Dietary off with nothing selected | Same as the selected meal. **Not persisted to disk**; not shared between cafés | Which items are shown |
| Filter row visibility | `BonAppHostedMenu`/`GitHubHostedMenu` state | `false` (collapsed) | Per café screen mount | Filter row shown or hidden |
| Developer BonApp ID | Picker component state | `''` | Screen lifetime | Which café ID is shown |

No Redux, AsyncStorage key or SQLite table is specific to Menus. Building hours share the Hours area's cache key, which that area owns.

## Behaviors and edge cases

### Time zone

- All menu date math uses `America/Chicago`, set by `setTimezone('America/Chicago')` ([`source/init/constants.ts:18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/constants.ts#L18)).
- Meal windows are campus clock readings shown in the device's zone and locale. For example, Stav's 10:30 lunch reads `8:30AM` on a Pacific device ([`modules/food-menu/lib/meal-times.ts:77-79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/meal-times.ts#L77-L79), [`uitests/TestIdentifiers.swift:345-360`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/TestIdentifiers.swift#L345-L360)).
- Time format ([`modules/time-format/index.ts:161-221`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/time-format/index.ts#L161-L221)):
  - On a 12-hour locale, `:00` is dropped on the hour (`9AM`, `5:30PM`).
  - The space before AM/PM is removed in compact form.
  - Range separator is ` – ` (en dash with spaces).
  - A 24-hour locale shows `08:30 – 11:30`.

### Choosing the meal on open

`findMeal` ([`modules/food-menu/lib/find-menu.ts:42-96`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/find-menu.ts#L42-L96)):

- A single meal is chosen without reading its hours.
- Hours are parsed strictly as `H:mm` or `HH:mm`, then set to today's day-of-year.
- **A meal is being served** (start ≤ now < end): that meal is chosen. If several are being served, the one ending first wins. If they end together, the one that started later wins. The minute one meal ends and the next starts belongs to the incoming meal.
- **Otherwise, the next meal to open** (the earliest start after now).
- **Otherwise, after all meals** have closed: the meal that ended last. Ties, and hours that do not parse, go to the meal listed later.
- With no meals, or if the user picked a label that does not exist, the body falls back to an empty meal (`''`, no stations), which shows the plain empty message (`choose-meal.ts:6-35`).
- The user's pick from the picker overrides the clock. The clock picks the meal only when the filters are first built (`fancy-menu.tsx:170-190`, `build-filters.tsx:38-39`).
- When a refetch returns the same meal labels, the user's meal and filters are kept. When the labels differ (for example, on a new day), the filters are rebuilt and the clock re-chooses the meal (`fancy-menu.tsx:178-188`).

### Meal window text

`formatMealTimes` and `mealWindow` (`meal-times.ts`) return `null`, meaning no window is shown, in these cases:

- either time is invalid or unparseable
- start equals end
- the window covers the whole day: from `0:00` to `23:59` or later, including BonApp's `00:00`–`24:00`

Otherwise:

- `24:00` parses as the next midnight.
- A window whose end falls before its start on the clock crosses midnight and ends the next day (for example, Sayles Late Night).
- Measurement uses clock minutes, so DST days are handled correctly.

### Header time and closed state (BonApp)

`time`:

- `daypartHours` result's `time` when that is non-null.
- Otherwise the meal window.

`closed` is true if either of these holds:

- the meal label is `Closed`
- `daypartHours` reports closed

`daypartHours(cafe.days, now)` (`lib/daypart-hours.ts:27-63`) returns `null` (keep the meal window) when:

- there is no day dated today
- after removing dayparts labelled `Closed`, the count of dayparts is not exactly 1
- the window is unparseable or whole-day
- it is the small hours before a past-midnight daypart closes

Otherwise it returns:

- `{closed: true, reopening: 'Closed'}` when today's `status === 'closed'`
- for a single daypart, depending on the time:
  - before it opens: `{closed: true, reopening: 'Opens at <t>'}`
  - while it is open: `{time: 'Closes at <t>'}`
  - after it closes: `{closed: true, reopening: 'Closed'}`

Here `<t>` is `formatStatusTime`: `midnight` or `noon` in lowercase, otherwise `formatTime` (for example, `7:30 AM`, `8 PM`).

If the header is showing a different day's menu, `daypartHours` is not used.

### Header for The Pause (venue hours)

`cafeHours(building, now)` (`lib/cafe-hours.ts:62-163`):

- **No building yet:** nothing is shown (not closed).
- **Exactly one window today, and not during chapel:**
  - before it opens: `Opens at <t>`
  - while it is open: `Closes at <t>`
  - after it closes: `Closed`
- **Status `Closed` or `Chapel`:**
  - if it reopens later today: `Closed until <t>`
  - otherwise: `Closed`
  - in the minutes before chapel, nothing is promised and the name stands alone
- **Open with several windows:** the time is the compact window currently in effect, for example `4PM – Midnight`. `Noon` and `Midnight` are capitalized in a range.
- Schedule sets marked `isPhysicallyOpen === false` are skipped.
- **Venue renamed in the hours data:** If no building matches `The Pause Kitchen`, the hours are lost silently and the subtitle shows only the weekday. A Jest test asserts that the bundled data still carries the name.

### Café closure message (BonApp)

`findCafeMessage(cafeInfo, menuNow)` (`lib/cafe-message.ts:28-49`):

- No day in the café response dated today: `Closed today`.
- Today's day is serving (dayparts non-empty and `status !== 'closed'`): `null`.
  - A standing message is **not** shown on a day that is being served.
- Otherwise: today's `message`, or `Closed today` if the message is `false` or empty.

This message is shown only through the empty-list text (see below).

### Empty messages

`emptyMessage` ([`modules/food-menu/lib/empty-message.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/empty-message.ts)) picks the first rule that applies:

1. Filters are on, nothing survived, and the meal has stations:
   - with Specials Only on: `No items to show. There may be no specials today. Try changing the filters.`
   - otherwise: `No items to show. Try changing the filters.`
2. The café message, if there is one.
3. Specials Only is on and the meal has no stations: the specials message.
4. Filters are on and nothing survived: `No items to show. Try changing the filters.`
5. `No items to show.`

### Closed cafés and stations

- A BonApp-shut café (one `Closed` meal, station and item) shows one `ContentUnavailableView`: `clock` icon, title `Closed`, no description. It does **not** show `Closed • Closed`.
- For the shut café, the header shows the café name only. The meal `Closed` makes the café closed, and there is no reopening phrase.
- A single `CLOSED` item in one station among open stations (for example, Stav's Near & Far) shows that station's name with the description `Closed` (`fancy-menu.tsx:326-335`).

### Station grouping and sub-stations

`stationSections` (`lib/station-sections.ts`):

- Items without a `sub_station` come first, under the station's name.
- Sub-stations follow, ordered numerically by the first item's `sub_station_order`. Each is titled `<Station> • <SubStation>`.
- Items keep their listed order within a section.
- A station with no surviving items produces no section.
- A station note is shown once, on the first section of that station.

### Featured items and specials

- `isFeatured(item)` (`lib/is-featured.ts`):
  - if the item has a `tier`: tier ≤ 2 (Specials, Additional Favorites)
  - otherwise: `Boolean(item.special)`
- `Specials Only` is on by default and keeps only featured items (`apply-menu-filters.ts:59-75`).
- If the meal on screen has no featured items, the toggle is shown **disabled and forced off**. This is applied over the user's own setting, so moving to a meal with specials restores the previous choice (`lib/offer-specials.ts`).
- The star on a row follows the raw `special` mark, not `isFeatured`, and is hidden while Specials Only is active.

### Dietary filter semantics

- Options are every café cor-icon, in the café's cor-icon object key order. Each option has (`build-filters.tsx:23-27`):
  - `title`: the entity-decoded label
  - `detail`: the trimmed text of the description
  - `id`: the cor-icon key
- Mode is AND: an item must carry every selected mark (compared against the values of `item.cor_icon`).
- A `Vegan` item also satisfies `Vegetarian`. The reverse does not hold (`apply-menu-filters.ts:25-48`).
- While a dietary filter is enabled, an item whose `cor_icon` is an array (BonApp's `[]` for "no marks") is excluded (`fancy-menu.tsx:121-126`).

### Stations filter semantics

- Options are every unique station label across **all** of the day's meals (`build-filters.tsx:17-19`).
- Mode is OR, matched on `item.station`.
- Presentation is always a pull-down menu (`presentation: 'menu'`).

### Scoping filters to the meal

`scopeFilterOptions` (`lib/scope-filter-options.ts`):

- Each list filter offers only the options that at least one item in the current meal would satisfy alone.
- Selections not served by the current meal are hidden. If none remain, the list filter is treated as off.
- None of this is written back, so returning to the original meal restores those selections.
- A list filter left with zero options is not drawn at all (`filter-shape.ts:30-32`).

### Text handling

- HTML entities are decoded in labels, stations, sub-stations, filter titles and VoiceOver labels.
- Descriptions are converted from HTML to plain text.
- The Pause's YAML labels are shown verbatim.
- Long dish names and descriptions wrap in the row (inferred; there is no line limit).
- The subtitle scales down to 0.7 instead of truncating.

### Nutrition amounts

`calculateAmount` (`lib/calculate-amount.ts`):

- Normally `<value><unit>`, for example `1g`.
- A unit containing `lessthan` reads `less than <value><rest of unit>`. For example, value `1` with unit `lessthang` reads `less than 1g`.

`nutritionPanel` (`lib/nutrition-panel.ts:14-66`):

- Order: Total Fat, then Saturated Fat and Trans Fat nested under it, then Cholesterol, Sodium, Carbohydrate, then Fiber and Sugar nested under it, then Protein.
- Nutrients the panel does not know come after these, not nested.
- Missing nutrients are omitted.
- Serving size and calories are set apart above the list.
- Labels come from the data, for example `Total Fat`.

### Dietary badges

Badges are drawn, not downloaded (`lib/dietary-badge.ts`, `dietary-badge-view.tsx`):

- a 15 pt circle with 13 pt bold rounded white text
- one line, minimum scale 0.5
- kerning −0.5 by default

| Cor-icon id | Token | Fill |
|---|---|---|
| 1 | `V` | `#7D7F34` |
| 3 | `S` | `#0084AD` |
| 4 | `Vɢ` (small-capital G, U+0262) | `#14844C` |
| 6 | `FF` | `#723E31` |
| 9 | `↓G` (kerning 0) | `#B57434` |
| 10 | `HL` | `#003369` |
| 18 | `H` | `#F07621` |
| 252 | `SD` | `#61223F` |

For an unknown ID:

- The fill is `#6B6B70`.
- The token is derived from the label:
  - ignore the words `a`, `and`, `to`, `the`, `with` and `without`
  - one word: its first letter, uppercased
  - two or more words: the first letters of the first two
  - no words: `?`

An item tag that the café's cor-icon map does not define is ignored (`dietary-icon-keys.ts`).

### Meal name repeated in the subtitle

- A meal name is dropped from the subtitle when every distinctive word in it appears in the café name.
- The comparison is NFD-normalized and case-insensitive, with accents and punctuation stripped.
- Place words are ignored: `a`, `an`, `cafe`, `center`, `centre`, `commons`, `hall`, `kitchen` and `the`.
- If the meal name consists only of place words, it is compared using all words. So `Café` is dropped under `Weitz Café` but kept under `Stav Hall` (`lib/header-title.ts:69-134`).

### Server-error menus

`CafeMenuWithError` returns HTTP 200, so the app renders it as an ordinary menu: meal `Errored`, a station titled from `error!?‽`, and a title-cased error item. No error notice is shown (inferred).

## Accessibility

- **Navigation title** (`menu-header.tsx:197-229`, `navigation-title.tsx:76-82`):
  - It is one combined element whose label is `<name>, <weekday>, <meal>, <window spoken>`.
    - ` • ` separators become `, `.
    - ` – ` in the window becomes ` to `. Example: `Stav Hall, Sat, Lunch, 10:30AM to 2PM`.
  - While loading, the label is `<name>, <weekdayLong>, Loading`.
  - Without a picker, the element has the `isHeader` trait. With a picker, the title is a button and has no header trait.
- **Filters button:** accessibility label `Filters`. Its selected state reflects whether the row is visible.
- **Food row:**
  - The label is `<dish>[, Special][, <decoded cor-icon label>…]`. The badges and star are otherwise visual only (`lib/food-row-label.ts`).
  - The identifier is `food-row-<label>`.
- **Filter triggers** (`trigger-modifiers.ts:44-83`):
  - The identifier is `filter-trigger-<key>`, where key is `specials`, `stations` or `dietary-restrictions`.
  - An active filter gets the `isSelected` trait.
  - A disabled trigger is greyed out with SwiftUI's disabled treatment.
- **Filter sheet** (`filter-sheet.tsx:51-54,75-94`):
  - Option rows have the identifier `filter-option-<title>`.
  - `Clear` has the identifier `filter-clear` and `Done` has `filter-close`.
  - Both header buttons have a minimum hit area of 44×44 pt.
- **Detail sheet:** the `Close` button has accessibility label `Close`.
- **Carleton rows:** accessibility label = title.
- **Dynamic Type:**
  - The title and subtitle have no size ceiling. They shrink (to 0.85 and 0.7) instead of wrapping (`navigation-title.tsx:20-49`).
  - Badges scale their glyphs inside a fixed 15 pt disc.
  - Rows use system text styles.
- **Colors:** Trigger and list colors are platform colors (`systemBlue`, `systemFill`, `label`, `secondaryLabel`), so they follow dark mode and Increase Contrast.

## Platform and environment differences

- **iOS only** in practice. The app uses native SwiftUI through `@expo/ui` and `NativeTabs`. The toolbar has an Android elevation branch, which is irrelevant here ([`modules/toolbar/toolbar.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/toolbar/toolbar.tsx)).
- **Dark mode:** Every surface uses semantic system colors. Badge fills are fixed hex values with white text.
- **Landscape:** the filter toolbar's contents stay clear of the notch, while its background runs edge to edge (`toolbar.tsx:28-36`).
- **UI testing** (`isUITesting` launch argument):
  - The clock is frozen at Sat 2026-09-05 12:00 CDT, and the timer never ticks.
  - Stav Hall, The Pause and St. Olaf building hours come from fixtures or bundled data.
  - The Cage and the Carleton cafés use the network.
- **Developer:**
  - The `Bon Appetit Picker` screen exists.
  - A developer clock override (`useNowOverride`, set from the Hours dev sheet) freezes the menu clock too ([`modules/timer/index.ts:117-133`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L117-L133)).
- **The server address is user-configurable** (Settings, covered in another area). Menus follow it, including the Carleton cafés.

## Requirements

### Navigation and tabs

- **MENU-001** [MUST] The Home `Menus` tile opens the Menus screen with the Stav Hall tab selected. _Verify:_ `ModuleMenusTests.testMealPickerSwitchesTheMenu` (navigates `/menus` and lands on Stav). _Source:_ [`source/features/views.ts:70-76`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L70-L76), [`app/menus/_layout.tsx:14-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/_layout.tsx#L14-L17)
- **MENU-002** [MUST] Menus shows four native tabs in this order: `Stav Hall` (`fork.knife`), `The Cage` (`cup.and.saucer.fill`), `The Pause` (`pawprint.fill`), `Carleton` (`list.bullet`). _Verify:_ manual; `MenusScreen.openCafe` taps tabs by label. _Source:_ [`app/menus/_layout.tsx:13-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/_layout.tsx#L13-L30)
- **MENU-003** [MUST] The `Stav Menu` quick action opens `/menus`, and the `Cage Menu` quick action opens `/menus/the-cage`. _Verify:_ manual (Home Screen quick action). _Source:_ [`source/features/quick-actions/destinations.ts:25-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/quick-actions/destinations.ts#L25-L28)
- **MENU-004** [SHOULD] A café tab does no menu work until it is first focused, and shows a spinner in the meantime. _Verify:_ manual (network inspector: The Cage is not requested on opening Menus). _Source:_ [`app/menus/the-cage.tsx:10-18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/the-cage.tsx#L10-L18)
- **MENU-005** [MUST] A café tab keeps its state (selected meal, filters, filter-row visibility) when the user switches to another tab and back. _Verify:_ manual. _Source:_ [`source/lib/use-has-ever-been-focused.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-has-ever-been-focused.ts)
- **MENU-006** [MUST] Only the focused tab's café titles the shared navigation bar. Switching tabs replaces the title, subtitle, picker and Filters button. _Verify:_ `ModuleFilterTests` (switches to The Pause, then finds its triggers); manual. _Source:_ [`source/features/menus/menu-header.tsx:113-157`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L113-L157)
- **MENU-007** [MUST] The Carleton tab lists `Burton`, `LDC`, `Weitz Center`, `Sayles Hill`, `Schulze` in that order, each with a push chevron. _Verify:_ manual. _Source:_ [`app/menus/carleton.tsx:33-39`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/carleton.tsx#L33-L39)
- **MENU-008** [MUST] Tapping a Carleton row pushes that café's menu screen (`/carleton-burton-menu` and so on) with the café's own title. _Verify:_ manual. _Source:_ [`app/menus/carleton.tsx:45-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/carleton.tsx#L45-L50), `app/carleton-*-menu.tsx`
- **MENU-009** [MUST] While the Carleton tab is focused, the bar title is `Carleton`, with no subtitle, no meal picker and no Filters button. _Verify:_ manual. _Source:_ [`app/menus/carleton.tsx:17-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/carleton.tsx#L17-L31)
- **MENU-010** [MUST] The Carleton cafés request `food/named/{menu,cafe}/{burton|ldc|weitz|sayles|schulze}` from the St. Olaf API host. _Verify:_ manual (proxy). _Source:_ `app/carleton-*-menu.tsx`, [`source/features/menus/query.ts:46-64`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L46-L64)

### Data and caching

- **MENU-011** [MUST] Stav Hall loads `GET food/named/menu/stav-hall` and `GET food/named/cafe/stav-hall`. The Cage loads the same two paths with `the-cage`. _Verify:_ `uitest-stav-fixture.test.ts` "Stav Hall is answered from the fixture"; manual. _Source:_ [`source/features/menus/query.ts:46-64`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L46-L64)
- **MENU-012** [MUST] A café given by numeric ID requests `food/menu/<id>?cafeId=<id>` and `food/cafe/<id>?cafeId=<id>`. _Verify:_ `bonapp-query.test.ts`. _Source:_ [`source/features/menus/query.ts:46-64`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L46-L64)
- **MENU-013** [MUST] The Pause loads `GET food/named/menu/the-pause` and reads its `data` field. _Verify:_ `menu-github.test.tsx`. _Source:_ [`source/features/menus/query.ts:164-174`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L164-L174)
- **MENU-014** [MUST] BonApp menu and café queries are keyed by café path and campus-local day (`YYYY-MM-DD`). Each is fresh for 1 hour. _Verify:_ `menu-bonapp.test.tsx` "fetches today's menu rather than showing an earlier day's". _Source:_ [`source/features/menus/query.ts:28-36,119-142`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L28-L36)
- **MENU-015** [MUST] When the campus day changes while a menu is open, the next day's menu and café details are fetched, and the body is rebuilt for the new day. _Verify:_ `menu-bonapp.test.tsx` "fetches a new day's menu into a fresh menu body when the day turns". _Source:_ [`source/features/menus/menu-bonapp.tsx:158-184`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L158-L184)
- **MENU-016** [MUST] Successfully loaded menus are persisted to disk and shown after relaunch or offline, until 24 h after last use or until the app build changes. _Verify:_ [`source/init/__tests__/tanstack-query.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/__tests__/tanstack-query.test.ts); manual airplane-mode relaunch. _Source:_ [`source/init/tanstack-query.ts:20-28,115-148`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts#L20-L28)
- **MENU-017** [MUST] If a refetch fails, the cached menu stays on screen without an error. _Verify:_ `menu-bonapp.test.tsx`, `menu-github.test.tsx` and `menu-item-detail.test.tsx` "keeps a cached … on screen when its refetch fails"; `menu-view.test.ts`. _Source:_ [`source/features/menus/lib/menu-view.ts:35-45`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/menu-view.ts#L35-L45)
- **MENU-018** [MUST] Pull-to-refresh on a BonApp menu refetches both the café details and the menu, and the spinner stays until both finish. _Verify:_ manual. _Source:_ [`source/features/menus/menu-bonapp.tsx:285-288`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L285-L288), [`modules/food-menu/fancy-menu.tsx:312-318`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L312-L318)
- **MENU-019** [MUST] Pull-to-refresh on The Pause refetches the Pause menu. _Verify:_ manual. _Source:_ [`source/features/menus/menu-github.tsx:146`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-github.tsx#L146)
- **MENU-020** [SHOULD] The Pause menu has no freshness window: it refetches whenever its screen mounts, the app returns to the foreground, or the network reconnects. _Verify:_ manual. _Source:_ [`source/features/menus/query.ts:206-210`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L206-L210)
- **MENU-021** [MUST] The item detail for a BonApp item reads from the same cached menu (same café and day) and does not need a separate endpoint. _Verify:_ `menu-item-detail.test.tsx` "reads a BonApp item from the menu of the day it was listed on". _Source:_ [`source/features/menus/query.ts:144-158`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L144-L158)
- **MENU-022** [DEV] Under UI testing, Stav Hall's menu and café, The Pause's menu and St. Olaf building hours come from bundled fixtures. The Cage and the Carleton cafés use the network. _Verify:_ `uitest-stav-fixture.test.ts` "a cafe with no fixture is left to the network". _Source:_ [`source/features/menus/query.ts:95-112,168-170`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L95-L112)

### Item cleanup

- **MENU-023** [MUST] Before display, BonApp item labels are entity-decoded, whitespace-collapsed, stripped of trailing parenthetical tags and title-cased. _Verify:_ `prepare-food.test.ts`, `trim-names.test.ts`. _Source:_ [`source/features/menus/query.ts:70-85`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L70-L85), `lib/trim-names.ts`
- **MENU-024** [MUST] Station names have the `<strong>@…</strong>` wrapper removed, then are entity-decoded and title-cased. Sub-station names are decoded and title-cased. _Verify:_ `prepare-food.test.ts`; `menu-bonapp.test.tsx` "decodes entities in the station names a meal lists". _Source:_ [`source/features/menus/query.ts:78-79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L78-L79), `menu-bonapp.tsx:93-98`
- **MENU-025** [MUST] Item descriptions are shown as plain text with HTML removed. _Verify:_ manual. _Source:_ [`source/features/menus/query.ts:81`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L81)
- **MENU-026** [MUST] Pause items are shown with their YAML labels unchanged. Each item's ID is its position in the YAML list. _Verify:_ manual (`Small Pizza (12 in)` keeps its parentheses). _Source:_ [`source/features/menus/query.ts:176-204`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L176-L204), `lib/process-menu-shorthands.ts:14-36`

### Meals

- **MENU-027** [MUST] A BonApp menu offers one meal per daypart of the first day, in server order, with each daypart's label and times. _Verify:_ `meal-header.test.ts` "offers every meal the cafe serves, in the order it serves them". _Source:_ [`source/features/menus/menu-bonapp.tsx:108-131`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L108-L131)
- **MENU-028** [MUST] A BonApp day with no dayparts shows a single meal `Menu` covering the whole day, with stations grouped from the items' station names. _Verify:_ manual. _Source:_ [`source/features/menus/menu-bonapp.tsx:30-39,126-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L30-L39)
- **MENU-029** [MUST] The Cage groups all of the day's items into stations by item station name and ignores BonApp's station lists. _Verify:_ manual. _Source:_ [`app/menus/the-cage.tsx:23`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/the-cage.tsx#L23), `menu-bonapp.tsx:64-91`
- **MENU-030** [MUST] When a menu opens, the meal shown is the one being served now. If several are being served, the one ending first, and of those ending together the one that started latest. _Verify:_ `choose-meal.test.ts`, `find-menu.test.ts` (both copies). _Source:_ [`modules/food-menu/lib/find-menu.ts:67-82`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/find-menu.ts#L67-L82)
- **MENU-031** [MUST] Between meals, the next meal to open is shown. Before the first meal, the earliest one is shown. _Verify:_ `choose-meal.test.ts` "picks the next meal …", "picks the first meal of the day …". _Source:_ [`modules/food-menu/lib/find-menu.ts:84-88`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/find-menu.ts#L84-L88)
- **MENU-032** [MUST] After every meal has ended, the meal that ended last is shown. A shared boundary minute belongs to the meal starting at that minute. _Verify:_ `choose-meal.test.ts` "picks the last meal …", "gives a shared boundary minute to the meal coming in". _Source:_ [`modules/food-menu/lib/find-menu.ts:60-95`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/find-menu.ts#L60-L95)
- **MENU-033** [MUST] Meal times parse whether the hour is zero-padded (`07:15`) or not (`0:00`). _Verify:_ `choose-meal.test.ts` "picks a meal whose hours are zero-padded"; `find-menu.test.ts`. _Source:_ [`modules/food-menu/lib/find-menu.ts:6,55-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/find-menu.ts#L6)
- **MENU-034** [DEV] With the UI-test clock (Sat 2026-09-05 12:00 CDT), Stav Hall opens on `Lunch`. _Verify:_ `uitest-stav-fixture.test.ts` "the frozen clock lands in Lunch"; `ModuleMenusTests`. _Source:_ [`modules/timer/index.ts:12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L12)
- **MENU-035** [MUST] The user's chosen meal stays selected while the clock moves on, when the parent re-renders, and when the same meals are refetched. _Verify:_ `fancy-menu.test.tsx` "keeps the meal the user picked when the parent re-renders" and "… same meals are fetched again". _Source:_ [`modules/food-menu/fancy-menu.tsx:170-190`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L170-L190)
- **MENU-036** [MUST] When a different set of meals arrives (for example, today's replacing yesterday's from cache), the meal choice and all filters reset to defaults for the new menu. _Verify:_ `fancy-menu.test.tsx` "moves to today's meals when they replace yesterday's". _Source:_ [`modules/food-menu/fancy-menu.tsx:178-188`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L178-L188)

### Meal picker and header

- **MENU-037** [MUST] On a café serving two or more meals, tapping the navigation title opens a pull-down list of every meal, with a checkmark on the meal shown. _Verify:_ `ModuleMenusTests.testMealPickerSwitchesTheMenu`. _Source:_ [`source/features/menus/menu-header.tsx:286-317`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L286-L317)
- **MENU-038** [MUST] Choosing a meal in the picker shows that meal's stations, and the title then names that meal. _Verify:_ `ModuleMenusTests.testMealPickerSwitchesTheMenu`; `fancy-menu.test.tsx` "switches meals through the picker it reported". _Source:_ [`modules/food-menu/fancy-menu.tsx:245-254`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L245-L254)
- **MENU-039** [MUST] Each picker row shows the meal name and, on a second line, its serving window (for example, `Dinner` / `4:30PM – 8PM`). A meal with no window shows the name alone. _Verify:_ `MenusScreen.chooseMeal` (label prefix); `meal-header.test.ts` "leaves a meal without a window …". _Source:_ [`source/features/menus/menu-header.tsx:329-352`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L329-L352), [`modules/food-menu/lib/meal-header.ts:48-57`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/meal-header.ts#L48-L57)
- **MENU-040** [MUST] The picker's section title is the menu's full medium date (for example, `Sat, Sep 5`), or `Today's Menus` when no date is published. _Verify:_ manual. _Source:_ [`source/features/menus/menu-header.tsx:306`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L306), [`modules/food-menu/lib/build-filters.tsx:62`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/build-filters.tsx#L62)
- **MENU-041** [MUST] A café serving only one meal has no picker, and its title is not a button. _Verify:_ `meal-header.test.ts` "offers nothing when the cafe serves one meal"; `fancy-menu.test.tsx` "reports a window but no picker for a cafe serving one meal". _Source:_ [`modules/food-menu/lib/meal-header.ts:42-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/meal-header.ts#L42-L44)
- **MENU-042** [MUST] The title's first line is the café name: `Stav Hall`, `The Cage`, `The Pause Kitchen` for the Pause tab, `Burton`, `LDC`, `Weitz Center`, `Sayles Hill` or `Schulze`. _Verify:_ `MenusScreen.mealPicker` (label begins `Stav Hall, …`); manual. _Source:_ `app/menus/*.tsx`, `app/carleton-*-menu.tsx`
- **MENU-043** [MUST] The subtitle for an open café reads `<Weekday short> • <Meal> • <window>` joined by ` • `, for example `Sat • Lunch • 10:30AM – 2PM`. Missing parts are omitted. _Verify:_ `header-title.test.ts` "joins the day, the meal and the window", "leaves out the parts …". _Source:_ [`source/features/menus/lib/header-title.ts:49-60`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/header-title.ts#L49-L60)
- **MENU-044** [MUST] When no meal name appears in the subtitle, the weekday is spelled out in full (for example, `Saturday`). _Verify:_ `header-title.test.ts` "spells the day out when no meal is named". _Source:_ [`source/features/menus/lib/header-title.ts:56-57`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/header-title.ts#L56-L57)
- **MENU-045** [MUST] A meal name whose distinctive words are all in the café name is left out of the subtitle. The comparison ignores case, accents, punctuation and place words, so The Cage's `The Cage` meal is dropped and `Weitz Lunch` is kept. _Verify:_ `header-title.test.ts` (drops/keeps/accent cases). _Source:_ [`source/features/menus/lib/header-title.ts:69-134`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/header-title.ts#L69-L134)
- **MENU-046** [MUST] A closed café's subtitle reads `<Weekday long> • <reopening>` (for example, `Sunday • Opens at 4 PM`). With no reopening phrase, the subtitle is empty. _Verify:_ `header-title.test.ts` "says when a shut cafe opens again", "says nothing at all about a shut cafe …". _Source:_ [`source/features/menus/lib/header-title.ts:52-54`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/header-title.ts#L52-L54)
- **MENU-047** [MUST] While a menu loads, the subtitle shows the full weekday followed by a redacted placeholder. VoiceOver reads `<name>, <weekday>, Loading`. A closed café never shows the loading placeholder. _Verify:_ manual. _Source:_ [`source/features/menus/menu-header.tsx:177-205,265-274`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L177-L205)
- **MENU-048** [MUST] The subtitle's meal window is the meal's start and end, formatted compactly in the device locale and zone with ` – ` between them. `:00` is dropped on the hour in 12-hour locales, and a 24-hour locale shows `HH:mm`. _Verify:_ `meal-times.test.ts`. _Source:_ [`modules/food-menu/lib/meal-times.ts:84-87`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/meal-times.ts#L84-L87), [`modules/time-format/index.ts:192-221`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/time-format/index.ts#L192-L221)
- **MENU-049** [MUST] No window is shown for a meal covering the whole day (`0:00`–`23:59` or `00:00`–`24:00`), one with zero length, or one with invalid times. _Verify:_ `meal-times.test.ts` "says nothing about …". _Source:_ [`modules/food-menu/lib/meal-times.ts:42-54`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/meal-times.ts#L42-L54)
- **MENU-050** [MUST] A meal window that ends earlier on the clock than it starts is treated as crossing midnight. _Verify:_ `meal-times.test.ts` "prints a window that crosses midnight", `mealWindow` tests. _Source:_ [`modules/food-menu/lib/meal-times.ts:56-62`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/meal-times.ts#L56-L62)
- **MENU-051** [MUST] A BonApp café serving exactly one daypart today (ignoring dayparts labelled `Closed`) uses the hour phrases in its subtitle instead of the meal window:
  - before opening: `Opens at <time>`
  - while open: `Closes at <time>`
  - after closing: `Closed`

  _Verify:_ `daypart-hours.test.ts`; `menu-bonapp.test.tsx` "moves the line under the name on as the clock turns over". _Source:_ [`source/features/menus/lib/daypart-hours.ts:27-63`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/daypart-hours.ts#L27-L63), `lib/cafe-hours.ts:153-163`
- **MENU-052** [MUST] A café whose today's details carry `status: 'closed'` is shown as closed, with the reopening phrase `Closed`. _Verify:_ `daypart-hours.test.ts` "says a day Bon Appétit marks closed is closed". _Source:_ [`source/features/menus/lib/daypart-hours.ts:38-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/daypart-hours.ts#L38-L40)
- **MENU-053** [MUST] The subtitle's hour phrases update every minute while the screen is open. Updating them does not rebuild the menu body. _Verify:_ `menu-bonapp.test.tsx` and `menu-github.test.tsx` "moves the line …" and "keeps the menu body off the per-minute tick". _Source:_ [`source/features/menus/menu-bonapp.tsx:152-161`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L152-L161), `menu-github.tsx:52`
- **MENU-054** [MUST] If the server returns a menu dated earlier than today, the header names that menu's day, and today's daypart hours are not applied. _Verify:_ `menu-bonapp.test.tsx` "labels a menu the server answers for an earlier day with that day". _Source:_ [`source/features/menus/menu-bonapp.tsx:203-229`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L203-L229)
- **MENU-055** [MUST] The Pause's subtitle shows today's weekday and The Pause Kitchen's building hours:
  - one window: `Opens at`, `Closes at` or `Closed`
  - several windows: the current window, for example `4PM – Midnight`
  - closed between windows: `Closed until <time>`

  _Verify:_ `cafe-hours.test.ts`; `menu-github.test.tsx`. _Source:_ [`source/features/menus/lib/cafe-hours.ts:62-133`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/cafe-hours.ts#L62-L133), `menu-github.tsx:77-111`
- **MENU-056** [MUST] In the minutes before chapel, The Pause's subtitle makes no reopening promise. During chapel it shows closed until chapel ends. _Verify:_ `cafe-hours.test.ts` "promises nothing in the minutes before chapel", "reports a venue shut for chapel …". _Source:_ [`source/features/menus/lib/cafe-hours.ts:127-134`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/cafe-hours.ts#L127-L134)
- **MENU-057** [MUST] Until the Pause venue hours arrive, the Pause subtitle shows no hours and does not show the café as closed. _Verify:_ `cafe-hours.test.ts` "says nothing about a venue it has not been given". _Source:_ [`source/features/menus/lib/cafe-hours.ts:62-65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/cafe-hours.ts#L62-L65)
- **MENU-058** [SHOULD] The bundled building-hours data contains a venue named exactly `The Pause Kitchen`. _Verify:_ `cafe-hours.test.ts` "PAUSE_VENUE names a venue the bundled building hours actually carry". _Source:_ [`source/features/menus/lib/cafe-hours.ts:42`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/cafe-hours.ts#L42)
- **MENU-059** [MUST] The Pause shows no meal picker and no meal window, because its menu is a single all-day meal `Menu`. _Verify:_ manual. _Source:_ [`source/features/menus/query.ts:190-197`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/query.ts#L190-L197)

### Loading, error and empty states

- **MENU-060** [MUST] While a menu loads with nothing cached, a spinner shows one randomly chosen loading message from that café's list (the exact strings are listed under Screens). _Verify:_ manual. _Source:_ [`app/menus/index.tsx:23-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menus/index.tsx#L23-L30), `menu-bonapp.tsx:290-292`
- **MENU-061** [MUST] Offline with nothing cached, every menu screen and the detail sheet show the title `Offline`, SF Symbol `wifi.slash`, and the text `You're offline, and this menu hasn't been saved on this phone yet. It will load once you're back online.` _Verify:_ `menu-bonapp.test.tsx`, `menu-github.test.tsx` and `menu-item-detail.test.tsx` "says it is offline …"; `menu-view.test.ts`. _Source:_ [`source/features/menus/lib/menu-view.ts:48-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/menu-view.ts#L48-L49)
- **MENU-062** [MUST] A BonApp menu that fails with nothing cached shows `Couldn’t Load the Menu`, the error message, and a `Try Again` button that retries the menu. _Verify:_ `menu-bonapp.test.tsx` "shows an error with a retry when the first load fails". _Source:_ [`source/features/menus/menu-bonapp.tsx:298-312`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L298-L312)
- **MENU-063** [MUST] An HTML response where JSON was expected (error `JSON Parse error: Unrecognized token '<'`) shows `Something between you and BonApp is having problems. Try again in a minute or two?`. _Verify:_ manual (captive portal). _Source:_ [`source/features/menus/menu-bonapp.tsx:133-143,300-303`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L133-L143)
- **MENU-064** [MUST] A Pause menu that fails with nothing cached shows `Couldn’t Load`, the error message, and `Try Again`. _Verify:_ manual. _Source:_ [`source/features/menus/menu-github.tsx:132-134`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-github.tsx#L132-L134), [`modules/notice/notice.tsx:77-100`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx#L77-L100)
- **MENU-065** [MUST] A BonApp menu response with no days shows `No Menu Today` with `<Café name> has not posted a menu for today.`. _Verify:_ `menu-bonapp.test.tsx` "says there is no menu when the response has no days". _Source:_ [`source/features/menus/menu-bonapp.tsx:328-336`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L328-L336)
- **MENU-066** [MUST] Café details naming no café (`cafe` is an array) show `Café Not Found` with `There is no café with ID #<id>.`. _Verify:_ `menu-bonapp.test.tsx` "drops the meal picker … for cafe details that name no cafe". _Source:_ [`source/features/menus/menu-bonapp.tsx:195-197,318-326`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L195-L197)
- **MENU-067** [MUST] Whenever a notice replaces the menu, the header has no meal picker and no meal window. _Verify:_ `menu-bonapp.test.tsx` "drops the meal picker when a notice replaces the menu". _Source:_ [`source/features/menus/menu-bonapp.tsx:231-233`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L231-L233)
- **MENU-068** [MUST] If only the café details fail to load, the menu is still shown, without hours or a closure message. _Verify:_ `menu-bonapp.test.tsx` "shows the menu when only the cafe details fail to load". _Source:_ [`source/features/menus/menu-bonapp.tsx:188-201`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L188-L201)
- **MENU-069** [MUST] While café details are on their first load, the menu waits behind the loading spinner. _Verify:_ manual. _Source:_ [`source/features/menus/menu-bonapp.tsx:314-316`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L314-L316)
- **MENU-070** [MUST] With nothing to list:
  - If filters emptied a meal that has stations, the list shows `No items to show. Try changing the filters.`, or `No items to show. There may be no specials today. Try changing the filters.` when Specials Only is on.
  - Otherwise, it shows the café's closure message, if there is one.
  - Otherwise, it shows `No items to show.`

  _Verify:_ `empty-message.test.ts`; `fancy-menu.test.tsx` "shows the empty message instead of stations …". _Source:_ [`modules/food-menu/lib/empty-message.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/empty-message.ts)
- **MENU-071** [MUST] The café closure message is `null` on a day being served, even if BonApp has a standing message. On a day with no dayparts or with `status: 'closed'`, it is the café's message, falling back to `Closed today`. With no entry for today, it is `Closed today`. _Verify:_ `cafe-message.test.ts`. _Source:_ [`source/features/menus/lib/cafe-message.ts:28-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/cafe-message.ts#L28-L49)
- **MENU-072** [MUST] A café BonApp shut (meal, station and item all `Closed`) shows a single card: `clock` icon, title `Closed`, no subtitle, and not `Closed • Closed`. The header shows only the café name. _Verify:_ `fancy-menu.test.tsx` "names a shut cafe once …", "reports a cafe BonApp has shut". _Source:_ [`modules/food-menu/fancy-menu.tsx:262,326-335`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L262)
- **MENU-073** [MUST] A station whose only item is labelled `Closed` (any case), among open stations, shows a card titled with the station name and the description `Closed`. _Verify:_ `fancy-menu.test.tsx` "says a closed station among open ones is closed"; `closed.test.ts`. _Source:_ [`modules/food-menu/fancy-menu.tsx:326-335`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L326-L335), `lib/closed.ts`

### Menu list

- **MENU-074** [MUST] Each station of the selected meal is a section titled with the station name, in the order the meal lists them. A station with no items left after filtering is omitted. _Verify:_ `station-sections.test.ts` "gives a station with nothing on it no sections". _Source:_ [`modules/food-menu/fancy-menu.tsx:105-134`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L105-L134)
- **MENU-075** [MUST] Within a station, items with no sub-station come first under the station name. Each sub-station follows as its own section titled `<Station> • <Sub-station>`, ordered numerically by `sub_station_order`. _Verify:_ `station-sections.test.ts`; `fancy-menu.test.tsx` "sections a station by its sub-stations". _Source:_ [`modules/food-menu/lib/station-sections.ts:25-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/station-sections.ts#L25-L56)
- **MENU-076** [MUST] A station's note appears once, under the title of that station's first section, in footnote secondary text. _Verify:_ manual (Pause `Pizza` note). _Source:_ [`modules/food-menu/fancy-menu.tsx:146-164,231-240`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L146-L164)
- **MENU-077** [MUST] Each item row shows the dish label, then its description underneath in secondary footnote text when it has one. _Verify:_ manual. _Source:_ [`modules/food-menu/food-item-row.tsx:101-110`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-row.tsx#L101-L110)
- **MENU-078** [MUST] An item marked special shows a leading `star.fill` icon, except while Specials Only is active. _Verify:_ manual. _Source:_ [`modules/food-menu/food-item-row.tsx:94-96`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-row.tsx#L94-L96), `fancy-menu.tsx:341`
- **MENU-079** [MUST] Each row shows a trailing badge for every café dietary category the item carries, in the café's category order, 6 pt apart. Tags the café does not define are ignored. _Verify:_ `fancy-menu.test.tsx` "badges every dietary category …"; `dietary-icon-keys.test.ts`. _Source:_ [`modules/food-menu/food-item-row.tsx:112-118`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-row.tsx#L112-L118), `lib/dietary-icon-keys.ts`
- **MENU-080** [MUST] Badges are 15 pt filled circles with white bold rounded text, using the token and color table (`V`, `S`, `Vɢ`, `FF`, `↓G`, `HL`, `H`, `SD`). An unknown category gets grey `#6B6B70` and the initials of its label. _Verify:_ `dietary-badge.test.ts`. _Source:_ [`modules/food-menu/lib/dietary-badge.ts:13-107`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/dietary-badge.ts#L13-L107), `dietary-badge-view.tsx`
- **MENU-081** [MUST] The gluten category (id 9) is shown as `↓G`, never `GF`. _Verify:_ `dietary-badge.test.ts` "marks the gluten category with the cafe’s arrow …". _Source:_ [`modules/food-menu/lib/dietary-badge.ts:20-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/dietary-badge.ts#L20-L26)
- **MENU-082** [MUST] Tapping anywhere on an item row, including the empty space after a short name, opens that item's Nutrition sheet. _Verify:_ manual. _Source:_ [`modules/food-menu/food-item-row.tsx:40-45,81-91`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-row.tsx#L40-L45)
- **MENU-083** [MUST] The menu list uses the inset-grouped style on the grouped background, and supports pull-to-refresh. _Verify:_ manual. _Source:_ [`modules/food-menu/fancy-menu.tsx:305-320`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L305-L320)

### Filters (menu usage)

- **MENU-084** [MUST] Each menu screen opens with its filter row hidden. Tapping the `Filters` bar button (`line.3.horizontal.decrease`) shows the row, and tapping it again hides it. The button looks selected while the row is shown. _Verify:_ `MenusScreen.revealFilters` in `ModuleFilterTests`; `fancy-menu.test.tsx` "draws the filter row only when the screen above asks for it". _Source:_ [`source/features/menus/menu-bonapp.tsx:170-175`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L170-L175), `menu-header.tsx:231-240`
- **MENU-085** [MUST] The filter row contains, in order: `Specials Only`, `Stations` and `Dietary Restrictions`, each only when it has options. The meal picker is not in the row. _Verify:_ `ModuleFilterTests` (specials then stations triggers); `filter-toolbar.test.tsx`. _Source:_ [`modules/food-menu/lib/build-filters.tsx:41-104`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/build-filters.tsx#L41-L104), `filter-menu-toolbar.tsx:17-25`
- **MENU-086** [MUST] If the day's menu has no items at all, the filter row is empty even when shown. _Verify:_ manual. _Source:_ [`modules/food-menu/fancy-menu.tsx:283-284`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L283-L284), `filter-menu-toolbar.tsx:23-25`
- **MENU-087** [MUST] `Specials Only` is on by default. When on, only featured items are listed: tier 1 or 2 when a tier is present, otherwise items marked special. _Verify:_ `ModuleFilterTests.testTheToggleFlipsInPlaceAndTheMenuTakesTwoStations` (initially selected); `is-featured.test.ts`; `apply-menu-filters.test.ts` "with the specials toggle". _Source:_ [`modules/food-menu/lib/build-filters.tsx:42-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/build-filters.tsx#L42-L56), `lib/is-featured.ts`
- **MENU-088** [MUST] Tapping `Specials Only` flips it in place, presenting nothing, and tapping again flips it back. _Verify:_ `ModuleFilterTests.testTheToggleFlipsInPlaceAndTheMenuTakesTwoStations`. _Source:_ [`modules/filter/filter-toggle.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-toggle.tsx)
- **MENU-089** [MUST] On a meal with no featured items, `Specials Only` is shown greyed out and off, and the meal's full list is shown. Moving to a meal with specials restores the user's prior setting. _Verify:_ `offer-specials.test.ts`; `fancy-menu.test.tsx` "does not apply the specials filter to a meal that has none", "applies the specials filter to a meal with only additional favorites". _Source:_ [`modules/food-menu/lib/offer-specials.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/offer-specials.ts)
- **MENU-090** [MUST] `Stations` is a pull-down menu of every station label in the day's meals that the current meal actually serves. Selecting stations shows items from any selected station (OR). _Verify:_ `ModuleFilterTests` (ticks `Pizza` and `Specialty Pizza`); `scope-filter-options.test.ts` "drops a station …". _Source:_ [`modules/food-menu/lib/build-filters.tsx:16-19,70-87`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/build-filters.tsx#L16-L19)
- **MENU-091** [MUST] `Dietary Restrictions` opens a sheet listing the café's dietary categories that the current meal's items carry. Each row shows the category's badge, decoded label and description. Items must carry every selected category (AND). _Verify:_ `filter-sheet.test.tsx`; `scope-filter-options.test.ts` "drops a dietary mark …". _Source:_ [`modules/food-menu/lib/build-filters.tsx:21-35,88-103`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/build-filters.tsx#L21-L35)
- **MENU-092** [MUST] Selecting `Vegetarian` also lets through items marked only `Vegan`. Selecting `Vegan` does not let through items marked only `Vegetarian`. _Verify:_ `apply-menu-filters.test.ts` "a vegan dish satisfies a vegetarian filter", "a vegetarian dish does not …"; `scope-filter-options.test.ts` "keeps Vegetarian when the meal has only vegan food". _Source:_ [`modules/food-menu/lib/apply-menu-filters.ts:25-48`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/apply-menu-filters.ts#L25-L48)
- **MENU-093** [MUST] With a dietary filter on, items carrying no dietary marks are hidden. _Verify:_ `apply-menu-filters.test.ts` "a dish with no marks at all meets nothing". _Source:_ [`modules/food-menu/fancy-menu.tsx:121-126`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L121-L126), `apply-menu-filters.ts:37-48`
- **MENU-094** [MUST] A station or dietary selection that the newly selected meal does not serve is ignored for that meal: the filter shows as off if nothing else remains. The selection reappears when the user returns to a meal that serves it. _Verify:_ `scope-filter-options.test.ts` "turns a list filter off …", "keeps the selections that are in this meal". _Source:_ [`modules/food-menu/lib/scope-filter-options.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/scope-filter-options.ts)
- **MENU-095** [MUST] Filters are kept separately for each café and live only in memory. They are not restored after leaving Menus or relaunching the app. _Verify:_ manual. _Source:_ [`modules/food-menu/fancy-menu.tsx:174-176`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/fancy-menu.tsx#L174-L176)

### Item detail sheet

- **MENU-096** [MUST] The item sheet opens as a form sheet resting at 68% height, expandable to nearly full, with a grabber, and with the menu behind it dimmed and not touchable. _Verify:_ manual. _Source:_ [`app/_layout.tsx:62-68`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L62-L68), [`source/lib/constants.ts:20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/constants.ts#L20)
- **MENU-097** [MUST] The sheet has a `Close` (`xmark`) button at top left that dismisses it once. _Verify:_ manual. _Source:_ [`source/components/sheet-close-button.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/sheet-close-button.tsx)
- **MENU-098** [MUST] The sheet title is the dish label once loaded, and `Nutrition` before that or on failure. _Verify:_ manual. _Source:_ [`app/menu-item-detail/index.tsx:37-41,94-99`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menu-item-detail/index.tsx#L37-L41)
- **MENU-099** [MUST] An unknown `source` parameter, or an item ID absent from the menu, shows `Menu Item Not Found` (`fork.knife`). _Verify:_ `menu-item-detail.test.tsx` "says it cannot find an item from a source it does not know". _Source:_ [`app/menu-item-detail/index.tsx:46-53,83-90`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menu-item-detail/index.tsx#L46-L53)
- **MENU-100** [MUST] A BonApp item is looked up in the menu of the café and day it was listed on, by café name or by café ID. _Verify:_ `menu-item-detail.test.tsx` "reads a BonApp item from the menu of the day …", "reads an item from the menu of a cafe named by id"; `menu-bonapp.test.tsx` "links an item to the day …", "links an item of a cafe named by id …". _Source:_ [`source/features/menus/menu-bonapp.tsx:272-283`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-bonapp.tsx#L272-L283), [`app/menu-item-detail/index.tsx:23-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/menu-item-detail/index.tsx#L23-L26)
- **MENU-101** [MUST] The detail sheet shows a `Description` section only when the item has a description. _Verify:_ `food-item-detail.test.tsx` "gives a dish with a description its own section", "omits the description section …". _Source:_ [`modules/food-menu/food-item-detail.tsx:139-143`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-detail.tsx#L139-L143)
- **MENU-102** [MUST] The detail sheet shows a `Dietary` section listing each carried category's badge and label, only when the item carries at least one. _Verify:_ `food-item-detail.test.tsx` "lists every dietary tag …", "omits the dietary section …". _Source:_ [`modules/food-menu/food-item-detail.tsx:145-154`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-detail.tsx#L145-L154)
- **MENU-103** [MUST] The `Nutrition` section shows the serving size, then the calories under the caption `Amount per serving` in large bold, then nutrients in Nutrition Facts order with sub-nutrients indented. When any figure is shown, the footer reads `As reported by the cafe.`. _Verify:_ `nutrition-panel.test.ts`; `food-item-detail.test.tsx` "attributes the figures to the cafe …". _Source:_ [`modules/food-menu/food-item-detail.tsx:156-166`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-detail.tsx#L156-L166), `lib/nutrition-panel.ts`
- **MENU-104** [MUST] An item with no nutrition details shows `No nutritional information`, and no footer. _Verify:_ `food-item-detail.test.tsx` "says so when the dish has no nutrition details". _Source:_ [`modules/food-menu/food-item-detail.tsx:165`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-detail.tsx#L165)
- **MENU-105** [MUST] Amounts are shown as `<value><unit>`. A BonApp `lessthan` unit is shown as `less than <value><unit>`. _Verify:_ `calculate-amount.test.ts`. _Source:_ [`modules/food-menu/lib/calculate-amount.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/calculate-amount.ts)
- **MENU-106** [MUST] Nutrients the panel order does not know still appear, after the known ones. Nutrients that were not reported are omitted. _Verify:_ `nutrition-panel.test.ts` "keeps a nutrient it has no place for …", "leaves out a nutrient …". _Source:_ [`modules/food-menu/lib/nutrition-panel.ts:53-60`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/nutrition-panel.ts#L53-L60)

### Shared filter module (`@frogpond/filter`)

- **MENU-107** [MUST] The filter row is a horizontally scrolling bar (12 pt side padding, 8 pt vertical, 8 pt gaps, no scroll indicator) on the system background with a bottom hairline. _Verify:_ manual. _Source:_ [`modules/filter/filter-toolbar.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-toolbar.tsx), [`modules/toolbar/toolbar.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/toolbar/toolbar.tsx)
- **MENU-108** [MUST] Every filter trigger is a filled capsule: blue with a white label when the filter is narrowing results, and system fill with the label color otherwise. It reports `isSelected` to VoiceOver when narrowing. _Verify:_ `ModuleFilterTests` (`verifyTrigger isSelected`). _Source:_ [`modules/filter/lib/trigger-modifiers.ts:44-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/lib/trigger-modifiers.ts#L44-L51)
- **MENU-109** [MUST] Triggers that present a menu or sheet show the title followed by a `chevron.down`. A toggle trigger shows the title with no chevron. _Verify:_ manual. _Source:_ [`modules/filter/lib/trigger-label.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/lib/trigger-label.tsx), `filter-toggle.tsx:13-20`
- **MENU-110** [MUST] A filter's presentation depends on its type:
  - A toggle is an inline control.
  - A picker with fewer than 2 options is not shown; with 2 or more it is a menu.
  - A list with 0 options is not shown. A list that draws marks is a sheet. A list with an explicit presentation uses it. Otherwise a list with 8 or more options is a sheet and a shorter one is a menu.

  _Verify:_ `filter-shape.test.ts`. _Source:_ [`modules/filter/lib/filter-shape.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/lib/filter-shape.ts)
- **MENU-111** [MUST] A list filter's pull-down menu stays open while options are ticked, so several can be chosen in one opening. The first tick does not close it. _Verify:_ `ModuleFilterTests.testTheToggleFlipsInPlaceAndTheMenuTakesTwoStations`. _Source:_ [`modules/filter/filter-menu.tsx:19,101-113`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-menu.tsx#L19), `lib/trigger-modifiers.ts:28-34`
- **MENU-112** [MUST] A menu-shaped filter's items sit in a section titled with the filter's title, and selected options show the system checkmark. _Verify:_ `filter-menu.test.tsx`. _Source:_ [`modules/filter/filter-menu.tsx:91-114`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-menu.tsx#L91-L114)
- **MENU-113** [MUST] Ticking a list option adds it to or removes it from the selection. The filter is active exactly when something is selected. Selecting every option keeps it active. _Verify:_ `select-options.test.ts`. _Source:_ [`modules/filter/lib/select-options.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/lib/select-options.ts)
- **MENU-114** [MUST] A sheet-shaped filter opens a large sheet with a header: `Clear` at leading (shown only when something is selected), the filter title centered in title3 semibold, and `Done` at trailing. The rows are system selection checkboxes. _Verify:_ `filter-sheet.test.tsx` "offers "Clear" in the header, not as a row", "every option becomes a row once opened". _Source:_ [`modules/filter/filter-sheet.tsx:260-283`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-sheet.tsx#L260-L283)
- **MENU-115** [MUST] Selections made in a sheet apply only when it is dismissed, by `Done` or by swipe, and both commit identically. Exactly one change is emitted per presentation. _Verify:_ `filter-sheet.test.tsx` "dismissing emits the accumulated filter once …", "the close button commits … exactly like a swipe does". _Source:_ [`modules/filter/filter-sheet.tsx:157-170,195-212`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-sheet.tsx#L157-L170)
- **MENU-116** [MUST] `Clear` in the sheet empties the selection. On dismiss, the filter becomes inactive. _Verify:_ `filter-sheet.test.tsx` "tapping "Clear" then dismissing emits the emptied, disabled filter". _Source:_ [`modules/filter/filter-sheet.tsx:210`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-sheet.tsx#L210), `lib/select-options.ts:64-70`
- **MENU-117** [MUST] Reopening a sheet starts from the filter's current state, discarding any unapplied local state. _Verify:_ `filter-sheet.test.tsx` "reopening re-seeds from the incoming filter …". _Source:_ [`modules/filter/filter-sheet.tsx:157-161`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-sheet.tsx#L157-L161)
- **MENU-118** [MUST] Sheet rows show the option's mark (the dietary badge), its label (the title, or `label` when `displayTitle` is off), and its `detail` on a second line when present. _Verify:_ `filter-sheet.test.tsx` "draws the filter's own mark …", "renders an option detail beneath its label"; `option-label.test.ts`. _Source:_ [`modules/filter/filter-sheet.tsx:285-327`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-sheet.tsx#L285-L327), `lib/option-label.ts`
- **MENU-119** [MUST] A list filter matches an item value given as a string, an array of strings, or a plain object's values:
  - OR mode matches any selected title, and AND mode requires all of them.
  - A missing, null, empty-array or empty-object value never matches.
  - A non-string value such as a number always passes.
  - A disabled filter passes everything.

  _Verify:_ `apply-filter.test.ts`. _Source:_ [`modules/filter/apply-filters.ts:16-95`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/apply-filters.ts#L16-L95)
- **MENU-120** [MUST] A toggle filter keeps an item whose keyed value is truthy, or exactly equal to `trueEquivalent` when one is set. _Verify:_ `apply-filter.test.ts` "a toggle filter". _Source:_ [`modules/filter/apply-filters.ts:34-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/apply-filters.ts#L34-L40)
- **MENU-121** [DEV] Filter triggers, options and sheet buttons carry these identifiers for UI tests: `filter-trigger-<key>`, `filter-option-<title>`, `filter-clear` and `filter-close`. _Verify:_ `FilterScreen.swift`. _Source:_ [`modules/filter/lib/trigger-modifiers.ts:61`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/lib/trigger-modifiers.ts#L61), `filter-sheet.tsx:51-54`

### Accessibility

- **MENU-122** [MUST] VoiceOver reads the navigation title as a single element: `<Café>, <weekday>, <meal>, <start> to <end>`. Bullets become commas, and the dash in the window is read as "to". _Verify:_ `ModuleMenusTests` (label prefix `Stav Hall, Sat, Lunch`); `header-title.test.ts` `spokenTime`. _Source:_ [`source/features/menus/menu-header.tsx:197-205,358-361`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L197-L205)
- **MENU-123** [MUST] Without a meal picker, the title has the header trait. With a picker, it is a button. _Verify:_ manual (Accessibility Inspector). _Source:_ [`source/components/navigation-title.tsx:76-82`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/navigation-title.tsx#L76-L82)
- **MENU-124** [MUST] VoiceOver reads each food row as `<dish>`, then `, Special` when the item is special, then `, <category>` for each dietary category. _Verify:_ `food-row-label.test.ts`. _Source:_ [`modules/food-menu/lib/food-row-label.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/food-row-label.ts)
- **MENU-125** [DEV] Every food row has the accessibility identifier `food-row-<label>`. _Verify:_ `MenusScreen.verifyFoodRowsAppear`, `TestIdentifiers.Menus.pizzaItem`. _Source:_ [`modules/food-menu/food-item-row.tsx:28,86`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/food-item-row.tsx#L28)
- **MENU-126** [MUST] The `Filters` bar button has the accessibility label `Filters`. _Verify:_ `MenusScreen.mounted` (`TestIdentifiers.Menus.filtersButton`). _Source:_ [`source/features/menus/menu-header.tsx:234`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/menu-header.tsx#L234)
- **MENU-127** [SHOULD] At the largest accessibility text sizes, the title and subtitle shrink (to 0.85 and 0.7) instead of wrapping or truncating. _Verify:_ manual. _Source:_ [`source/components/navigation-title.tsx:20-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/navigation-title.tsx#L20-L49)
- **MENU-128** [SHOULD] The sheet's `Clear` and `Done` buttons each have at least a 44×44 pt hit area. _Verify:_ manual. _Source:_ [`modules/filter/filter-sheet.tsx:75-94`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/filter-sheet.tsx#L75-L94)

### Server

- **MENU-129** [MUST] The server returns BonApp menus with item names already cleaned: title-cased, entities decoded, `@` stripped and trailing tags removed. The app's own cleanup is a no-op on cleaned text. _Verify:_ [`ccc-server:source/menus-bonapp/clean.test.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/clean.test.ts). _Source:_ [`ccc-server:source/menus-bonapp/clean.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/clean.ts)
- **MENU-130** [MUST] For a closed BonApp page, the server returns a menu with a `Closed` daypart (`00:00`–`24:00`), a `Closed` station and a `Closed` item, and café details with no dayparts and the message `Café is closed`. _Verify:_ [`ccc-server:source/menus-bonapp/index.test.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/index.test.ts). _Source:_ [`ccc-server:source/menus-bonapp/helpers.ts:26-40,67-133`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/helpers.ts#L26-L40), [`ccc-server:source/menus-bonapp/index.ts:26-30`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/index.ts#L26-L30)
- **MENU-131** [MUST] Every food route is served with `Cache-Control: public, max-age=3600` and cached on the server for 1 hour. _Verify:_ manual (`curl -I`). _Source:_ [`ccc-server:source/ccci-stolaf-college/v1/menu.ts:41-207`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/menu.ts#L41-L207)
- **MENU-132** [MUST] The server dates every BonApp response with today's date in `America/Chicago`. _Verify:_ [`ccc-server:source/menus-bonapp/helpers.test.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/helpers.test.ts). _Source:_ [`ccc-server:source/menus-bonapp/helpers.ts:13,22-24`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/menus-bonapp/helpers.ts#L13)
- **MENU-133** [DEV] The developer `Bon Appetit Picker` accepts a numeric café ID. Before any ID is entered it shows `No Café ID` / `Enter a café’s ID to see its menu.`. With an ID, it shows that café's BonApp menu titled `BonApp`, without a header or filter controls. _Verify:_ manual. _Source:_ [`app/developer/bon-app-picker.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/bon-app-picker.tsx)

### Coverage summary

Requirements with **no automated test coverage**:

- MENU-002 to MENU-010 (MENU-006 is partly covered)
- MENU-016 (covered only generically)
- MENU-018 to MENU-020, MENU-025, MENU-026, MENU-028, MENU-029
- MENU-040, MENU-042 (partly covered), MENU-047, MENU-059, MENU-060, MENU-063, MENU-064, MENU-069
- MENU-076 to MENU-078, MENU-082 to MENU-083, MENU-086, MENU-095 to MENU-098
- MENU-107, MENU-109, MENU-123, MENU-127, MENU-128, MENU-131, MENU-133

## Existing test evidence

| Test | What it proves | Requirements |
|---|---|---|
| `uitests/ModuleMenusTests.testMealPickerSwitchesTheMenu` | Opening `/menus` lands on Stav with food rows. The title label starts `Stav Hall, Sat, Lunch`. Opening the title menu and choosing `Dinner` re-renders rows, and the title then names Dinner. | MENU-001, 034, 037, 038, 039, 042, 122, 125, 126 |
| `uitests/ModuleFilterTests.testTheToggleFlipsInPlaceAndTheMenuTakesTwoStations` | On The Pause: `Specials Only` starts selected, flips off in place with nothing presented (`Single Slice` stays hittable), and flips back. `Stations` starts unselected, its menu stays open across two ticks (`Pizza`, `Specialty Pizza`), and it reports selected afterwards. | MENU-006, 084, 085, 087, 088, 090, 108, 111 |
| [`uitests/Screens/MenusScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/MenusScreen.swift), `FilterScreen.swift`, `TestIdentifiers.swift` | Identifiers: `Filters`, `food-row-`, `filter-trigger-<key>`, `filter-option-`, `filter-clear`; the header label format. | MENU-121, 125, 126 |
| `uitests/Chaos/*` | Teleports to `menus`, `menus/carleton`, `menus/the-cage`, `menus/the-pause` and `menu-item-detail` without crashing. | (smoke only) |
| [`source/features/menus/__tests__/bonapp-query.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/__tests__/bonapp-query.test.ts) | Paths for a café given by ID or by name. | MENU-011, 012 |
| [`source/features/menus/__tests__/menu-bonapp.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/__tests__/menu-bonapp.test.tsx) | The header line turns over with the clock. The body is off the minute tick. A cached menu survives a failed refetch. Café-detail failure still shows the menu. Offline, error and `Try Again`, and no-days notices. The picker is dropped behind a notice. Today's key, and the day turnover refetch. Item links carry the day or café ID. The earlier-day label. Station entity decoding. | MENU-014, 015, 017, 024, 051, 053, 054, 061, 062, 065, 066, 067, 068, 100 |
| [`source/features/menus/__tests__/menu-github.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/__tests__/menu-github.test.tsx) | Pause header turnover. The body is off the tick. Cached data on failure. Offline. | MENU-013, 017, 053, 055, 061 |
| [`source/features/menus/__tests__/menu-item-detail.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/__tests__/menu-item-detail.test.tsx) | Cached item on refetch failure. Offline. Unknown source. Day and café-ID lookup. | MENU-017, 021, 061, 099, 100 |
| [`source/features/menus/__tests__/prepare-food.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/__tests__/prepare-food.test.ts), `lib/__tests__/trim-names.test.ts` | Decoding before title-casing; trimming. | MENU-023, 024 |
| [`source/features/menus/__tests__/uitest-stav-fixture.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/__tests__/uitest-stav-fixture.test.ts) | The fixture lands in Lunch and has Vegan items and specials. Stav is served from the fixture, and other cafés use the network. | MENU-022, 034 |
| [`source/features/menus/lib/__tests__/cafe-hours.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/__tests__/cafe-hours.test.ts) | Venue one-window and multi-window phrases, chapel, `PAUSE_VENUE` existence. | MENU-055, 056, 057, 058 |
| `lib/__tests__/cafe-message.test.ts` | Closure message rules. | MENU-071 |
| `lib/__tests__/daypart-hours.test.ts` | Single-daypart phrases and the null cases. | MENU-051, 052 |
| `lib/__tests__/header-title.test.ts` | Subtitle composition, meal de-duplication, closed lines, `spokenTime`. | MENU-043, 044, 045, 046, 122 |
| `lib/__tests__/menu-view.test.ts` | Content, loading, offline and error decision. | MENU-017, 061 |
| [`source/features/menus/lib/__tests__/find-menu.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/menus/lib/__tests__/find-menu.test.ts), [`modules/food-menu/lib/__tests__/find-menu.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/__tests__/find-menu.test.ts), `choose-meal.test.ts` | Meal selection by time, padding, and the user's pick. | MENU-030, 031, 032, 033 |
| [`modules/food-menu/__tests__/fancy-menu.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/__tests__/fancy-menu.test.tsx) | Specials offered or forced per meal. Sub-station sections. Pick retention and reset. Header reporting (picker, window, closed). Shut-café card. Closed-station card. Picker switching. Badges. Filter row gating. Filtered-empty message. | MENU-035, 036, 038, 041, 072, 073, 075, 079, 084, 089 |
| [`modules/food-menu/__tests__/food-item-detail.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/__tests__/food-item-detail.test.tsx) | Description, Dietary and Nutrition sections, footer, empty nutrition. | MENU-101, 102, 103, 104 |
| [`modules/food-menu/lib/__tests__/apply-menu-filters.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/lib/__tests__/apply-menu-filters.test.ts) | Vegetarian/Vegan, AND, specials tiers. | MENU-087, 092, 093 |
| `calculate-amount.test.ts` | Amount strings. | MENU-105 |
| `closed.test.ts` | `Closed` label detection. | MENU-073 |
| `dietary-badge.test.ts`, `dietary-icon-keys.test.ts` | Tokens, colors, derived initials, key order. | MENU-079, 080, 081 |
| `empty-message.test.ts` | Empty-text precedence. | MENU-070 |
| `food-row-label.test.ts` | VoiceOver row label. | MENU-124 |
| `is-featured.test.ts`, `offer-specials.test.ts` | Featured tiers; specials toggle disabled and forced off. | MENU-087, 089 |
| `meal-header.test.ts`, `meal-times.test.ts` | Picker options and windows; window formatting and null cases. | MENU-027, 039, 041, 048, 049, 050 |
| `nutrition-panel.test.ts` | Panel order, nesting, unknown nutrients. | MENU-103, 106 |
| `scope-filter-options.test.ts`, `station-sections.test.ts` | Meal scoping of options; sectioning. | MENU-074, 075, 090, 091, 094 |
| [`modules/filter/__tests__/apply-filter.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/filter/__tests__/apply-filter.test.ts) | List and toggle matching semantics. | MENU-119, 120 |
| `filter-menu.test.tsx` | Toggle, picker and list menu emissions. | MENU-112, 113 |
| `filter-sheet.test.tsx` | Trigger, rows, commit on dismiss, Clear, reseed, marks, detail. | MENU-091, 114, 115, 116, 117, 118 |
| `filter-toolbar.test.tsx`, `filter-toolbar-button.test.tsx` | Renders filters that have options; inline and sheet shapes. | MENU-085, 110 |
| `selected-options.test.ts`, `lib/__tests__/select-options.test.ts`, `filter-shape.test.ts`, `option-label.test.ts` | Selection helpers, shape thresholds, labels. | MENU-110, 113, 118 |
| `ccc-server:source/menus-bonapp/*.test.ts` | Cleaning, Bamco extraction, closed and error responses, campus date. | MENU-129, 130, 132 |

## Open questions

1. **ID-based café query string.** The comment in `query.ts:42-44` says ccc-server reads `cafeId` **only from the query** and returns 400 `?cafeId is required` without it. The current server reads it from the **path** (`ctx.params`) and returns 400 `cafeId must be one of …`, so the query string is redundant. Schulze and Cave have no numeric ID.
2. **Carleton cafés use the St. Olaf host.** They are fetched through `client` (the St. Olaf host, user-configurable). The Carleton server has identical routes but is unused for menus. Is this intended?
3. **`Café Not Found` looks unreachable.** The server always validates `cafe` as an object, and an unknown ID returns HTTP 400, which surfaces as the generic error. `No Menu Today` is likewise unreachable from the real server, which always returns one day.
4. **Server error menus look like ordinary menus.** `CafeMenuWithError` returns HTTP 200 with a fake `Errored` meal and an item titled `Could Not Load the BonApp Menu Data`. The app renders this as an ordinary menu, not an error notice. A rewrite should decide whether to detect it.
5. **Diet-filter guard can crash on dangling item IDs.** `fancy-menu.tsx:121-126` tests `!item?.cor_icon?.entries`. For a station ID with no matching item, `item` is `undefined`, the guard passes, and `applyMenuFilters` then reads `undefined.tier` or `undefined.cor_icon`, which would throw (inferred, untested). The guard also excludes items whose `cor_icon` is an array via the `Array.prototype.entries` function, which is intentional but obscure.
6. **Station order comment with no sort.** `menu-bonapp.tsx:93` says title-casing is done "so the sort works", but no station sort exists anywhere. Stations keep the server's order.
7. **Dietary label decoding is inconsistent.** Matching compares `Object.values(item.cor_icon)` (raw labels) against decoded option titles. A cor-icon label containing an HTML entity would never match. The detail sheet's `Dietary` rows also show the raw, undecoded `icons[key].label`.
8. **The Cage repeats all items in every meal.** With `ignoreProvidedMenus`, every meal lists **all** of the day's items. The meal picker changes only the header and window, not the list.
9. **The Pause has no refresh interval.** Its query has no `staleTime`, so it refetches on every focus or foreground. Possibly unintended compared with BonApp's 1 h.
10. **Pause item IDs are list indexes.** A detail sheet open across a data update could show a different item.
11. **The developer picker has no header or filter controls** because no `MenuHeaderProvider` wraps it, so its menu cannot reveal the filter row or the meal picker.
12. **Stale fixture-test comment.** `uitest-stav-fixture.test.ts` asserts Vegan items "the filter tests choose", but no current XCUITest selects a dietary filter. Dietary-sheet behavior on device is untested.
13. **Unused code.** [`modules/food-menu/dietary-tags-detail.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/food-menu/dietary-tags-detail.tsx) (legacy RN), `findMenu` (used only by tests), `stringifyFilters` and `selectedOptions` (not used by Menus), and the server's `/food/item/:itemId` nutrition proxy and the `kings-room` and `the-cave` routes.
14. **A shut café still has a working Filters row.** For a shut BonApp café, `isOpen` is true because the menu has one `Closed` item, so the filter row shows its controls. `Specials Only` stays enabled and on, because the `Closed` item has `special: 1` and no tier, which makes it featured. Turning on a Stations or Dietary filter could hide the `Closed` card and show a filter-empty message instead (inferred).

---

[← 02. More, About, Support, FAQs/Notices, Contributing, Telemetry and Developer Tools](Spec-02-info-support-developer) · [Spec index](Spec-00-Index) · [04. Calendar, events, news and athletics →](Spec-04-calendar-news-athletics)
