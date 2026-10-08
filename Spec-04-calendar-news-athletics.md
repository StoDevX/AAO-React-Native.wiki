# 04. Calendar, events, news and athletics

[← 03. Dining menus](Spec-03-menus) · [Spec index](Spec-00-Index) · [05. Directory, Campus Dictionary and Student Organizations →](Spec-05-directory-dictionary-orgs)

This area covers three read-only content features. **Calendar** merges two remote campus calendars (the St. Olaf "The Events Calendar" WordPress feed and Presence, the student-organisation platform) into an on-device SQLite cache, and shows it as a paged **Day** view under a week strip or as a scrolling **Upcoming** list. It can be filtered by one category or one organisation and hides athletics games. A per-organisation variant is opened from Student Orgs. Tapping an event opens an **event detail sheet**. The sheet is shared with the KSTO/KRLX radio schedules. It has a Share button, an "Add to Calendar" button that hands the event to the iOS system event editor, and a mini timeline of overlapping events. **St. Olaf News** lists WordPress posts fetched directly from wp.stolaf.edu, with a per-feed category filter, and opens each story in the browser. **Athletics** (a dev-only home tile) lists St. Olaf game scores from ccc-server, grouped by day, filtered by sport, and polled every 30 s while a game is in play. Upstream sources are resolved through a JRD "sources" manifest with a bundled offline fallback. In production, both calendars and St. Olaf News are fetched **directly** from the upstream hosts, not through ccc-server. ccc-server's `calendar/named/stolaf` and `news/named/stolaf` routes are deprecation stubs kept for old builds.

## Source map

App routes
- [`app/calendar/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/index.tsx): the Calendar (`/calendar`)
- [`app/calendar/organization.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/organization.tsx): one organisation's events (`/calendar/organization?name=`)
- [`app/calendar/event/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/event/_layout.tsx), [`app/calendar/event/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/event/index.tsx): event detail sheet (`/calendar/event?source=&eventKey=`)
- [`app/st-olaf-news.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/st-olaf-news.tsx): St. Olaf News (`/st-olaf-news`)
- [`app/athletics.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/athletics.tsx): Athletics (`/athletics`)
- [`app/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx) (presentation options for these routes), [`source/features/views.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts) (home tiles), [`app/student-orgs/[name].tsx:119-120,176`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/student-orgs/[name].tsx#L119-L120) (entry point to organisation calendar), [`app/ksto-schedule.tsx:16-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/ksto-schedule.tsx#L16-L17), [`app/krlx-schedule.tsx:16-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/krlx-schedule.tsx#L16-L17) (entry points to the detail sheet)

Calendar feature
- `source/features/calendar/{calendar-screen.tsx,scope.ts,store.ts,picker-state.ts,constants.ts,filter.ts}`
- `modules/ccc-calendar/{index.tsx,sources.ts,query.ts,convert.ts,use-merged-events.ts,use-calendar-sources.ts,calendar-picker.tsx,mode-picker.tsx,schedule-view.tsx,types.ts}`
- `modules/ccc-calendar/parsers/{events.ts,tec-events.ts,presence.ts,ical.ts}`, [`modules/ccc-calendar/fixtures/uitest-events.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/fixtures/uitest-events.json)
- `modules/event-list/{index.ts,types.ts,keys.ts,calendar-util.ts,times.ts,days.ts,sections.ts,day-state.ts,event-list.tsx,day-view.tsx,day-picker-strip.tsx,event-list-row.tsx,failure-note.tsx,event-detail.tsx,event-detail-view.tsx,event-detail-header.tsx,timeline.ts,event-timeline.tsx}`
- [`modules/event-type/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-type/index.ts)
- `modules/add-to-device-calendar/{index.ts,lib.ts,add-to-calendar.tsx}`
- `source/database/calendar/{schema.ts,dates.ts,rows.ts,write.ts,queries.ts,read.ts,hydrate.ts,revision.ts}`, `source/database/{client.ts,schema.ts}`
- [`source/features/telemetry/calendar-events.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/calendar-events.ts)
- [`source/redux/parts/settings.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/parts/settings.ts) (enabled calendars), [`source/redux/migrations.ts:27-52`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/migrations.ts#L27-L52)
- [`source/init/tanstack-query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts) (persistence exclusions)
- `modules/data-sources/*` (manifest resolution, fetch, `parseEach`), [`data/sources.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/sources.yaml) / [`modules/data-sources/bundled.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/bundled.json)

News feature
- `source/features/news/{sources.ts,types.ts,store.ts,query.ts,news-screen.tsx,news-list.tsx,news-row.tsx,news-picker.tsx}`
- `source/features/news/parsers/{wp-v2-posts.ts,feed-items.ts,rss.ts,atom.ts}`
- `source/features/news/lib/{feed.ts,util.ts,empty-state.ts}`
- [`source/lib/remote-images.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/remote-images.ts) (source thumbnail)

Athletics feature
- `source/features/athletics/{constants.ts,types.ts,query.ts,store.ts,utils.ts,row.tsx,sports-menu.tsx,empty-notice.tsx,debug-date-picker.tsx,__fixtures__/scores.ts}`

Shared UI
- `modules/notice/{notice.tsx,loading.tsx,list-state.ts}`, [`modules/timer/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts), [`source/components/sheet-close-button.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/sheet-close-button.tsx), [`source/components/inset-image-row.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/inset-image-row.tsx), [`source/components/rows.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/rows.tsx)

ccc-server
- [`ccc-server:source/ccci-stolaf-college/index.ts:75-81,89,136-147,175`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L75-L81); [`ccc-server:source/ccci-carleton-college/index.ts:133`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-carleton-college/index.ts#L133)
- `ccc-server:source/ccci-stolaf-college/v1/{calendar.ts,news.ts,athletics.ts,sources.ts,deprecated.ts,gh-pages.ts}`
- `ccc-server:source/calendar/{types.ts,deprecated.ts}`, `ccc-server:source/feeds/{rss.ts,wp-json.ts,types.ts}`, [`ccc-server:source/athletics/index.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.ts)

Tests
- [`uitests/ModuleCalendarTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleCalendarTests.swift), [`uitests/Screens/CalendarScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/CalendarScreen.swift), [`uitests/Screens/NewsScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/NewsScreen.swift), [`uitests/Screens/AthleticsScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/AthleticsScreen.swift), [`uitests/ModuleNewsTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleNewsTests.swift) (Messenger only), [`uitests/TestIdentifiers.swift:400-470`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/TestIdentifiers.swift#L400-L470)
- Jest `__tests__` under every directory above (enumerated in "Existing test evidence").

## Screens

### Calendar (`/calendar`)

- **Route / params:** [`app/calendar/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/index.tsx). No params. It renders `CalendarScreen` with no organisation ([`app/calendar/index.tsx:5-7`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/index.tsx#L5-L7)).
- **Reached from:**
  - the Home tile titled `Calendar` (SF symbol `calendar`, violet gradient) ([`source/features/views.ts:101-107`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L101-L107)), which is also a Quick Action destination;
  - a deep link to `/calendar`. The UI test opens it this way ([`uitests/Screens/CalendarScreen.swift:16-18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/CalendarScreen.swift#L16-L18)). On a cold-start deep link, Home is kept beneath ([`app/_layout.tsx:75`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L75)).
- **Header:**
  - [`app/_layout.tsx:182-185`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L182-L185) sets the stack screen to title `Calendar` with a large title. See Open questions about whether this binding applies.
  - Top-right: the **view menu**, an `ellipsis.circle` icon with accessibility label `Calendar view` ([`modules/ccc-calendar/mode-picker.tsx:29,37`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/mode-picker.tsx#L29)).
- **Bottom toolbar** ([`modules/ccc-calendar/calendar-picker.tsx:66-120`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/calendar-picker.tsx#L66-L120)):
  - leading: a `Today` text button (accessibility label `Today`), only in Day mode (`calendar-picker.tsx:67-71`; `calendar-screen.tsx:128`);
  - a flexible spacer;
  - the **filter menu**: SF symbol `calendar`, accessibility label `Calendar filter` (`calendar-picker.tsx:39,75`). Its tint is `systemBlue` while a filter is active and `label` otherwise (`calendar-picker.tsx:51,58`).
- **Body:** Day mode draws `DayView`. Upcoming mode draws `EventList` (`calendar-screen.tsx:102`). The mode comes from the persisted store (default `day`).
- **View menu** (`mode-picker.tsx:32-55`):
  - Two toggles, `Day` and `Upcoming`, in that order. The current mode shows checked.
  - Choosing one sets the mode and dismisses the menu. Choosing the current one still reports it (`__tests__/mode-picker.test.tsx:26`).
  - A third `Timeline` entry exists only as commented-out code.
- **Filter menu** (`calendar-picker.tsx`):
  - It is pinned open while toggling: each section/submenu has `menuActionDismissBehavior('disabled')`.
  - Row order is fixed (`menuOrder('fixed')`).
  1. Section titled `Calendars`, with one toggle per calendar in `REMOTE_SOURCES` order. Production: `St. Olaf`, `Presence`. UI tests: `UI Test Fixtures`. A toggle is on iff the calendar is enabled. Toggling dispatches `toggleCalendarSource` (`calendar-picker.tsx:76-85`).
  2. A submenu row labelled `Category`, or `Category: <value>` while a category is filtered (`picker-state.ts:11-17`). Its contents are one toggle per category, labelled `<value> (<count>)`. A toggle is on iff it is the current filter (`calendar-picker.tsx:86-95`).
  3. A submenu row labelled `Organization` / `Organization: <value>`. It appears **only when at least one organisation is offered** (`calendar-picker.tsx:96-110`).
  4. While any filter is set: a divider, then a `Reset Filters` button that clears the filter (`calendar-picker.tsx:111-116`). The UI test asserts it also closes the menu (`CalendarScreen.swift:62-68`).
  - **Choosing a value:**
    - If it is already the filter on that axis, the filter is cleared.
    - Otherwise it replaces the filter, on either axis. There is exactly one selection, either category or organisation, never both (`picker-state.ts:27-34`; `store.ts:8-16`).
  - **Offered values and counts** are facets over the current read window (30 days back to 180 days forward), scoped to enabled calendars, with athletics-hidden events excluded. Sort is A→Z case-insensitive (ASCII). Each count is the number of distinct deduped events (`queries.ts:201-230`). The count therefore covers **finished events in the retained past as well as upcoming ones**. See `TestIdentifiers.swift:411-417`, where `Academic Year (7)` includes a finished event.
- **States (both modes)** are decided by `emptyNotice` ([`modules/event-list/day-state.ts:52-75`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/day-state.ts#L52-L75)):
  - **No calendars enabled:**
    - Upcoming: a full notice, title `No calendars are showing.`, description `Choose some from the Calendars button below.`, no retry.
    - Day: the same text inside each day page.
  - **A calendar failed and nothing is shown:** the notice title is `Could not load <Title1>, <Title2>.` with retry `Try Again` (Upcoming) (`day-state.ts:33-38,66-68`). In Day view the line appears without a button.
  - **Loading with nothing shown:** `Loading…`. Loading = any calendar fetch in its first load, or the first SQLite read / a read retry pending (`calendar-screen.tsx:89`).
  - **Empty:**
    - Upcoming: `No events.` with a `Try Again` button that refetches every calendar (`event-list.tsx:100-119`).
    - Day: `Nothing on <Weekday – Mon D>.`, no button (`day-view.tsx:305-308`).
  - **Partial failure with saved events:** a footnote-style secondary line `Could not load <titles>.` sits above the events (`failure-note.tsx:13-23`):
    - Upcoming: at the top of the section the list opens on, or at the very top when there is no such section (`event-list.tsx:133,144`; test `names a failed calendar at the top of today, not above Ongoing`);
    - Day: at the top of each drawn day page (`day-view.tsx:328`).
  - **Database read failure:** all enabled calendars are named as failed. "Try Again" refetches, rewrites and rereads (`calendar-screen.tsx:78-84`).
  - All notices use SF symbol `calendar`.
- **Pull-to-refresh:** available in Upcoming and on every Day page. It refetches every enabled calendar regardless of stale time (`use-merged-events.ts:29-31`; `query.ts:120-121`).
- **Clock:** a minute ticker aligned to wall-clock minute boundaries, re-ticked on app foreground ([`modules/timer/index.ts:51-82`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L51-L82); `calendar-screen.tsx:30`). It drives "today", section membership and Ongoing checks. Under UI testing the clock is frozen at `2026-09-05T12:00:00-05:00` ([`modules/timer/index.ts:12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L12)).
- **Tapping an event row** navigates to `/calendar/event` with `{source: <calendar id>, eventKey: <key>}` (`calendar-screen.tsx:91-96`).

#### Upcoming mode ([`modules/event-list/event-list.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/event-list.tsx))

- **Grouping.** Events are sorted by start and grouped (`sections.ts:36-61`):
  - `Ongoing`: events flagged ongoing and whose end is still after now;
  - today: start is the same local day as now;
  - otherwise by local `YYYY-MM-DD` of the start.
- **Order.** Groups appear in first-member order, so `Ongoing` sits wherever its earliest member falls.
- **Which sections are kept** (`sections.ts:111-120`):
  - `Ongoing`;
  - today and later days;
  - earlier days, reduced to their events that have not ended. A day left empty is dropped.
- **Section headers:**
  - `Ongoing`;
  - otherwise `<long weekday> – <short date>`, e.g. `Sunday – Aug 16` (en dash) (`times.ts:53-55`);
  - today's header is tinted `systemRed`, others `label`, in `headline` style (`event-list.tsx:53-61`).
- **Incremental mounting** (`event-list.tsx:34,76-94`; `sections.ts:135-159`):
  - The list first mounts whole sections until at least 15 rows are mounted, always through the "today" section key.
  - When a scroll phase ends within one screen-height of the bottom, it mounts 15 more rows.
- **No day strip** (`__tests__/event-list.test.tsx:210`).
- The list does not programmatically scroll to today. Because past days are dropped, the top is already today or `Ongoing` (inferred from `event-list.tsx`, which has no scroll-position code).
- **Background:** `systemBackground`.

#### Day mode ([`modules/event-list/day-view.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/day-view.tsx))

- **Week strip** at the top (`day-picker-strip.tsx`):
  - A horizontally scrolling row of day cells.
  - Range: from the Sunday of the current week (locale week start) through the Saturday of the week holding the last day any non-ongoing, not-past event covers. For an event longer than 7 days, its first day counts instead. The range always contains at least the current week (`days.ts:32-79`).
  - Each cell (`day-picker-strip.tsx:72-144`):
    - a narrow uppercase weekday letter (11pt semibold; red for today, else secondary);
    - the day number (17pt);
    - a 5pt dot when the day has events (red for today, else `label`).
  - Selection drawing:
    - today, when selected: a red filled 32pt circle with white text;
    - another selected day: a black circle with white text in light mode, white circle with black text in dark mode;
    - unselected today: red text, no circle.
  - Days before today are drawn at 30% opacity and disabled (`day-picker-strip.tsx:108-111,120`).
  - Cell geometry: width is `(stripWidth − 16)/7 − 8`, floored so the tap target is ≥44pt (`day-picker-strip.tsx:43,163-167`).
  - Scrolling snaps to week starts (`snapToOffsets`, fast deceleration) (`day-picker-strip.tsx:211-220,256-260`).
  - Scrolling the strip does **not** change the selected day (UI test `testDayPickerStrip`).
  - A hairline separator runs below the strip. The strip respects left/right safe areas.
- **Pager** below the strip (`day-view.tsx:247-358`):
  - It is a horizontally paging view of days from **today forward** only (`day-view.tsx:185-188`).
  - Swiping changes the selected day and scrolls the strip to that day's week.
  - Tapping a strip cell selects that day and rebuilds the pager on it without animation.
  - Only ±5 days around an anchor are mounted. Only ±1 page around the settled page is fully drawn; the rest show a spinner (`day-view.tsx:46,68`).
- **A day page:**
  - A `headline` header `Weekday – Mon D`, red if today.
  - Rows for every event that touches that day, earliest first. An event spanning days appears on each day it covers; the end is exclusive (`days.ts:98-138`).
  - Or the empty notice described above.
- **Initial selection:** today. If a chosen day leaves the range, the selection falls back to today, else the first day (`day-state.ts:152-162`).
- **`Today` button:** selects today, rebuilds the pager on it, and scrolls the strip to today's week (`day-view.tsx:211-217`).
- **Midnight:** crossing midnight with the screen open moves the pager to keep it consistent (`day-view.tsx:170-180`).

#### Event row ([`modules/event-list/event-list-row.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/event-list-row.tsx))

- **Layout:**
  - A 4pt capsule accent bar in the calendar's colour: St. Olaf `systemBlue`, Presence `systemIndigo`, UI-test `systemBlue`; unknown ids fall back to `systemBlue` ([`modules/ccc-calendar/sources.ts:22-27`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/sources.ts#L22-L27); `event-list.tsx:64-67`).
  - Line 1: the title (body semibold, one line, tail-truncated) with a trailing start text.
  - Line 2 (only if there is a subtitle or end text): `location.circle` glyph + subtitle (subheadline secondary, one line), with a trailing end text.
- **Subtitle** is `event[config.subtitle]` trimmed, i.e. the location, or the description for `config.subtitle = 'description'` (`event-list-row.tsx:159`).
- **Trailing text** (`times.ts:68-98`; `event-list-row.tsx:87-102`):
  - all-day: first line `all-day` (secondary), no second line;
  - Day view, row shown on a day other than its start: `Mon D, h:mm A` start and `Mon D, h:mm A` end;
  - ongoing: short start date / short end date;
  - multi-day: start time / `Mon D, time` end;
  - zero-length: start time, no end;
  - otherwise: start time / end time;
  - `config.startTime=false` or `config.endTime=false` blanks the corresponding line.
- The start is in `label` colour; the end and `all-day` are secondary. Times are locale-aware (12/24-hour from the device).
- **Hit area:** the whole row is tappable (`contentShape`).
- **Accessibility:** identifier `event-row-<title>`, accessibility label = title (`event-list-row.tsx:166-167`).

### Organisation calendar (`/calendar/organization?name=<org>`)

- **Route:** [`app/calendar/organization.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/organization.tsx). Header title = `name` (`organization.tsx:16`).
- **Reached from:** the `Upcoming Events` row on a Student Org detail screen ([`app/student-orgs/[name].tsx:119-120,176`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/student-orgs/[name].tsx#L119-L120)).
- **Behaviour** ([`source/features/calendar/scope.ts:26-43`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/scope.ts#L26-L43)):
  - Always Upcoming mode.
  - Filter fixed to `{axis: organization, value: name}`.
  - Reads **only the `presence` calendar**, even if the reader turned Presence off.
  - Excludes nothing (St. Olaf Athletics events are shown).
  - Shows **no** view menu, filter menu or Today button (`calendar-screen.tsx:117-133`).
  - Does not read facets (`calendar-screen.tsx:68,75`).
  - Saves nothing: the reader's own filter, mode and enabled calendars are untouched.
- **States** are the same as Upcoming. A Presence failure reads `Could not load Presence.`
- Under UI testing `REMOTE_SOURCES` has no `presence` entry, so this view would have no sources and show `No calendars are showing.` (inferred from `scope.ts:38` + `sources.ts:22-23`).

### Event detail sheet (`/calendar/event?source=<id>&eventKey=<key>`)

- **Presentation:** a form sheet with detents `[0.68, 0.999]`, grabber visible, and the content behind dimmed at every detent. The route draws its own header stack with a blank title ([`app/_layout.tsx:62-68,181`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L62-L68); [`app/calendar/event/_layout.tsx:11-13`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/event/_layout.tsx#L11-L13)).
- **Reached from:**
  - a Calendar row, Day or Upcoming (`calendar-screen.tsx:91-96`);
  - an organisation-calendar row;
  - a KSTO or KRLX schedule row, with `source` `ksto-schedule` / `krlx-schedule` ([`app/ksto-schedule.tsx:16-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/ksto-schedule.tsx#L16-L17), [`app/krlx-schedule.tsx:16-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/krlx-schedule.tsx#L16-L17)).
- **`eventKey`** is `<startTime ISO-8601 UTC>|<title>` ([`modules/event-list/keys.ts:10-12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/keys.ts#L10-L12)).
- **Lookup** ([`app/calendar/event/index.tsx:64-114`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/event/index.tsx#L64-L114)):
  - `stolaf` / `presence` / `uitest` are read from SQLite by `(source, eventKey)`. The losing copy of a cross-source duplicate still resolves (`queries.ts:284-294`).
  - `ksto-schedule` / `krlx-schedule` are found in the fetched schedule by key (`query.ts:191-201`).
- **States, in priority order** (`index.tsx:158-202`). Every state shows the `Close` button (top-left, `xmark`, accessibility label `Close`; double-tap safe) ([`source/components/sheet-close-button.tsx:15-27`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/sheet-close-button.tsx#L15-L27)):
  1. Unknown `source`: title `Error`, notice title `Unknown Calendar`, description `This event comes from a calendar the app doesn’t know.`, symbol `questionmark.circle`.
  2. Loading: title `Loading…`, a `Loading…` spinner.
  3. Error: title `Error`, `Couldn’t Load` notice, description = error message (or `Something went wrong.`), symbol `exclamationmark.triangle`, `Try Again` button ([`modules/notice/notice.tsx:70-100`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx#L70-L100)).
  4. Not found: title `Unknown Event`, notice `Event Not Found`, symbol `questionmark.circle`.
  5. Loaded: blank title, content below.
- **Loaded content** ([`modules/event-list/event-detail-view.tsx:63-129`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/event-detail-view.tsx#L63-L129)), in a grouped form on `systemGroupedBackground`:
  - **Masthead** (no card):
    - a 4pt capsule bar in the calendar's colour;
    - the event title in `title` bold;
    - one or two date lines in body/`label` (`event-detail-header.tsx:53-94`; `times.ts:105-137`):
      - all-day single day: `All day <Weekday, Month D, YYYY>`;
      - all-day spanning days: `All day from <long date>` / `to <long date of last covered day>`;
      - zero-length: `<time> <long date>`;
      - ongoing: `From <long start date>` / `to <long end date>`;
      - otherwise: `From <time> <long date>` / `to <time> <long date>`.
  - **Photo** (only if `event.image`, Presence only):
    - a fitted image row (max height 250), accessibility label `Photo for <title>`, role image button;
    - tapping opens a full-screen photo viewer;
    - omitted if the image size cannot be read (`event-detail-view.tsx:76-84`; `inset-image-row.tsx:162-196`; `event-detail-view.test.tsx:100-136`).
  - **`Location`** section with selectable text, if the trimmed location is non-empty.
  - **`Description`** section with selectable text, if the trimmed description is non-empty.
  - **Timeline** (only for `stolaf`/`presence`/`uitest`, timed, non-multi-day events) (`index.tsx:130-156`; `timeline.ts:73-104`):
    - Window:
      - start = start floored to the hour, minus 1 h if the start is exactly on the hour;
      - end = end ceiled to the hour;
      - length clamped to 2–4 hours;
      - 40pt per hour, with hour labels and hairline gridlines.
    - Neighbours are all enabled-calendar events overlapping the window, with athletics hidden. All-day and multi-day neighbours are dropped.
    - Blocks:
      - minimum 20pt tall, clamped inside the window;
      - neighbours are staggered by greedy column assignment, depth capped at 3, indented 11pt per depth, at 45% opacity;
      - the current event is drawn last, solid, starting 45% across the 230pt block area;
      - block text is white: title (caption semibold), location glyph + location, and start time (`event-timeline.tsx:25-119`; `timeline.ts:141-218`).
  - **`Links`** section: one SwiftUI `Link` per URL (label = the URL) (`event-detail-view.tsx:99-105`).
  - **Attribution caption** (10pt, secondary, centred, selectable, no card):
    - `Powered by the St. Olaf calendar`;
    - `Powered by Presence`;
    - `Powered by UI Test Fixtures`;
    - KSTO/KRLX attributions from the radio constants.
    - Its `href` is **not** displayed or linked (`constants.ts:3-11`; `index.tsx:35-43`; `event-detail-view.tsx:112-125`).
  - Organisations and categories are **not** shown on the detail screen.
- **Toolbar:**
  - top-right: `Share Event` (`square.and.arrow.up`) opens the iOS share sheet with message `<title>\n\n<times>\n\n<location>\n\n<description>`, trimmed (`calendar-util.ts:12-21`). `<times>` is:
    - `All-Day on <short date>`;
    - `All-Day, <short date> to <short date>`;
    - `<start> to <end>`, where:
      - ongoing: short dates;
      - zero-length: `Starts on <date-time>`;
      - same day: `<date-time> to <time>`, and an end at 00:00 reads `Midnight`;
      - otherwise: `<date-time> to <date-time>` (`calendar-util.ts:23-35`; `times.ts:11-33`).
  - bottom: a centred text button tinted with the calendar colour, labelled `Add to Calendar` (see below) (`index.tsx:215-237`).
- **Add to Calendar** (`modules/add-to-device-calendar/`):
  - **On tap:** the label becomes `Saving…` and the button disables. The iOS system new-event editor opens (EventKitUI, out of process on iOS 17+), pre-filled with:
    - title;
    - start = `startTime`;
    - end = `endTime`;
    - all-day = `isAllDay`;
    - location;
    - notes = description.
  - **No calendar permission is requested.** The app ships no calendar usage string (`lib.ts:11-34`).
  - **Results** (`add-to-calendar.tsx:39-61`). The label holds for at least 500 ms from the tap:
    - saved: label `Added to Calendar`, the button stays **disabled** until the sheet is closed;
    - cancelled / done-without-save / deleted: label back to `Add to Calendar`, re-enabled;
    - error: label `Error. Try again?`, re-enabled. The error is reported to Sentry.
  - Under the chaos launch mode it never opens the editor and reports `cancelled` (`lib.ts:21-24`).
  - **Telemetry** ([`source/features/telemetry/calendar-events.ts:23-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/calendar-events.ts#L23-L40)):
    - `calendar.add_to_device {result, source}` always, with source ∈ stolaf/presence/ksto-schedule/krlx-schedule, else `other`;
    - on save, also an anonymous log `calendar.event.added {source, title}`.

### St. Olaf News (`/st-olaf-news`)

- **Route:** [`app/st-olaf-news.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/st-olaf-news.tsx). It renders `NewsScreen` with source `{id: 'stolaf', title: 'St. Olaf News', thumbnail: 'stolaf'}` ([`source/features/news/sources.ts:16-20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/sources.ts#L16-L20)).
- **Reached from:** the Home tile `St. Olaf News` (`megaphone.fill`, indigo gradient) (`views.ts:186-192`), or a deep link.
- **Header:** title `St. Olaf News`, large title ([`app/_layout.tsx:150-153`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L150-L153); set again by `news-screen.tsx:29`).
- **Bottom toolbar:** a filter menu (`line.3.horizontal.decrease`, accessibility label `News filter`), tinted `systemBlue` when a category is active (`news-picker.tsx:26-38,50`). It is pinned open while toggling and contains:
  - `All Stories` (on when no category);
  - then one toggle per category, sorted A→Z by `localeCompare`;
  - tapping the active category clears it (`news-picker.tsx:40-65`).
- **States** (`news-list.tsx:36-42`):
  - Loading (`isLoading`): a `Loading…` spinner.
  - Error (`isError`): `Couldn’t Load` + error message + `Try Again`. This replaces the list even when stale stories exist (see Open questions).
  - Empty:
    - with a category active: `No stories to show.` / `Try changing the filters.`;
    - otherwise: `No news stories.`, SF symbol `newspaper` (`lib/empty-state.ts:6-11`).
- **List:**
  - an inset-grouped list with pull-to-refresh;
  - only stories with a non-blank excerpt whose content does not contain `<form` (`lib/util.ts:7-11`);
  - filtered by the resolved category;
  - in feed order (no client sort).
- **Row** (`news-row.tsx:89-162`):
  - a 70×70 thumbnail (corner radius 5, white backing). It is the story's featured image, or the source thumbnail `<apiRoot>images/news-sources/stolaf.webp` (force-cached) when the story has none (`remote-images.ts:30-44`). If the thumbnail fails to load, it and its separator inset are removed;
  - title: `headline`, max 2 lines;
  - excerpt: `subheadline` secondary, max 3 lines;
  - a trailing `arrow.up.right` accessory (external);
  - the last row has no bottom separator.
- **Tap** opens `story.link` via `openUrl`: the in-app browser if the user's in-app-link preference is set, else the system handler ([`modules/open-url/open-url.ts:53-66`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/open-url/open-url.ts#L53-L66)). A story with no link shows an alert `There is nowhere to go for this story` (`news-row.tsx:90-96`).
- **Accessibility:**
  - identifier `news-row-<title>`;
  - label `<title>. <excerpt>`;
  - link trait added, button trait removed (`news-row.tsx:116-118`; `rows.tsx:93-97`).

### Athletics (`/athletics`)

- **Route:** [`app/athletics.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/athletics.tsx). Header title `Athletics` (`athletics.tsx:155`).
- **Reached from:** the Home tile `Athletics` (`trophy.fill`, pale-gold gradient), **dev mode only** (`views.ts:194-200`, filtered at `views.ts:62`), or a deep link (always reachable).
- **Toolbar:**
  - top-right: in dev mode only, a `Debug Date` button (SF `calendar`). It presents a medium-detent bottom sheet titled `Debug Date`, containing a `Today` button that resets and a graphical date picker titled `Debug date`. The chosen date replaces "today" for grouping and titles (`debug-date-picker.tsx:44-91`; `athletics.tsx:80,94-96`). The debug date is not persisted.
  - bottom: the sports filter menu (shown only when there is data) (`athletics.tsx:128-133`):
    - SF `line.3.horizontal.decrease`, accessibility label `Sports filter`, tinted blue when active;
    - sections `Women's Sports`, `Men's Sports`, `Other Sports` (an empty section is omitted). Each holds toggles for sports sorted by JS default sort, labelled without the `Men's `/`Women's ` prefix;
    - `Reset Filters` (after a divider) when any sport is selected (`sports-menu.tsx:35-79`; `utils.ts:162-182`).
- **States, in order** (`athletics.tsx:98-141`):
  - error: `Couldn’t Load` + message + `Try Again`;
  - loading: `Loading…`;
  - no scores at all: notice `No Scores` (SF `sportscourt`);
  - filtered to nothing: notice `No Games`, with description `Try changing the filters.` only when some available sport is excluded by a non-empty selection (`empty-notice.tsx:8-19`; `store.ts:55-60`).
- **List** (inset-grouped, pull-to-refresh, `systemGroupedBackground`):
  - one section per local day, ascending by `YYYY-MM-DD`;
  - section title `Yesterday`, `Today`, `Tomorrow`, or `<Weekday>, <Month> <D>` (English names, not localised) (`utils.ts:89-122`);
  - a **Today section is always present**; when empty it shows a secondary row `No games today` (`athletics.tsx:52-58`; `utils.ts:129-154`);
  - games within a day are sorted by parsed date ascending;
  - the list is re-laid out (and scrolled to top) when "today" changes (`athletics.tsx:139`). It opens at its top, which is the earliest day (normally today, because the feed drops past days).
- **Row** (`row.tsx:58-98`):
  - the sport (caption2 bold);
  - then an HStack:
    - home team: 30×30 crest from URL, omitted if the URL is empty, and the name (caption, centred, max 2 lines, trimmed);
    - centre 96pt-wide label;
    - opponent crest + name.
  - Centre label (`utils.ts:216-241`):
    - scheduled/started: the `time` string, or `All day` when the time is empty (body regular);
    - otherwise the result: `<result letter> <team>-<opponent>`, e.g. `W 3-1`; live/unofficial-final has no letter (`2-0`). A final with no scores shows `prescore_info` trimmed, or `Final` (title2 medium).
  - The whole row is one accessibility element with label `<sport>: <hometeam> vs <opponent>, <label>`.
  - Rows are not tappable (links in the feed are not used).

## Data

### Sources manifest (shared by Calendar and News)

- **Manifest fetch:** `GET <apiRoot>sources` (default `https://stolaf.frogpond.tech/v1/sources`). It is served by [`ccc-server:source/ccci-stolaf-college/v1/sources.ts:6-11`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/sources.ts#L6-L11), which proxies `https://stolaf.dev/AAO-React-Native/sources.json` (generated from [`data/sources.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/sources.yaml)) with a 1-day cache.
- **App query:** key `['data-sources','manifest']`, staleTime 1 day, `networkMode: 'offlineFirst'`, no retry. It is persisted even after a failed refetch ([`modules/data-sources/resolve.ts:16-37`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/resolve.ts#L16-L37)).
- **Resolution rules** (`resolve.ts:41-97`):
  1. If the manifest fetch fails or does not parse, the bundled copy [`modules/data-sources/bundled.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/bundled.json) is used.
  2. If the id is missing, or its type has no parser in this build, the bundled entry is used.
  3. If the bundled entry is unusable too, the source throws `no supported source for rel "<rel>" and id "<id>"`.
- **Body fetch** (`fetch-source.ts:91-124`):
  - a relative href goes through the API client (honours the server-URL setting; ky's 10 s timeout);
  - an absolute href is fetched directly with a manual 10 s timeout;
  - a non-2xx status throws `SourceFetchError("<Label> fetch failed: <status>")`, carrying any WordPress error `code`.
- **Per-item tolerance:** every parser drops malformed items individually. A non-empty response where **every** item is malformed throws `every <what> was malformed`. An empty response is valid (`parse-each.ts:14-33`).
- **Current manifest entries** ([`data/sources.yaml:4-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/sources.yaml#L4-L56) = `bundled.json`):

| rel | id | href | type |
|---|---|---|---|
| calendar | `stolaf` | `https://wp.stolaf.edu/calendar/wp-json/tribe/events/v1/events?per_page=50` | `application/vnd.tribe.events.v1+json` |
| calendar | `presence` | `https://api.presence.io/stolaf/v1/events` | `application/vnd.presence.events+json` |
| calendar | `krlx-schedule` | `calendar/named/krlx-schedule` (ccc-server) | `application/vnd.frogpond.events+json` |
| calendar | `ksto-schedule` | `calendar/named/ksto-schedule` (ccc-server) | `application/vnd.frogpond.events+json` |
| news | `stolaf` | `https://wp.stolaf.edu/wp-json/wp/v2/posts?per_page=10&_embed=true` | `application/vnd.wordpress.v2.posts+json` |
| news | `mess` | `https://olafmessenger.com/wp-json/wp/v2/posts?per_page=50&_embed=true` | same (Messenger, another area) |
| news | `oleville` | `news/named/oleville` (ccc-server, deprecated stub) | `application/vnd.frogpond.feed-items+json` |

Supported calendar media types: TEC, `application/vnd.frogpond.events+json`, `text/calendar` (iCal), Presence ([`modules/ccc-calendar/query.ts:24-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/query.ts#L24-L50)). Supported news types: WP v2 posts, frogpond feed-items, `application/rss+xml`, `application/atom+xml` ([`source/features/news/query.ts:10-27`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/query.ts#L10-L27)).

### St. Olaf calendar (TEC)

- **Request** ([`modules/ccc-calendar/parsers/tec-events.ts:90-118`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/parsers/tec-events.ts#L90-L118)):
  - `GET <href>` with `per_page=50` forced, `ends_after=<yyyy-MM-dd of (today − 1 day)>`, `starts_before=<yyyy-MM-dd of today + 1 month>`;
  - "today" is the **device clock** start of day, not the app's (possibly frozen) clock (`query.ts:70-73`);
  - pages are followed sequentially via each page's `next_rest_url`, up to 10 pages. An 11th page throws `the TEC feed ran past 10 pages`, which leaves the previous rows intact.
- **Fields used, transformed to the wire event** (`tec-events.ts:21-31,129-165`):
  - `title`: HTML-entity decoded;
  - `description`: HTML stripped and trimmed;
  - `url`;
  - `all_day`;
  - `utc_start_date` / `utc_end_date`: format `YYYY-MM-DD HH:mm:ss`, interpreted as UTC;
  - `venue.venue`: decoded and used as the location; `[]` or a missing venue gives `''`;
  - `organizer[].organizer`: decoded and used as `organization`; absent if none;
  - `categories[].name` becomes `categories`;
  - `links` = links found in the description HTML plus the event `url`, de-duplicated;
  - `config` = `{startTime: !all_day, endTime: !all_day, subtitle: 'location'}`;
  - `isMultiDay` = not all-day and start/end on different local days;
  - `isSameInstant` = not all-day and same minute;
  - `isOngoing` = started before today's local midnight and ends after now.
- The whole-body shape must be `{events: [...]}`, or the parse throws.

### Presence

- **Request:** `GET https://api.presence.io/stolaf/v1/events` (one request, no window) (`parsers/presence.ts:7-24`).
- **Fields used:**
  - `eventName` becomes the title;
  - `organizationName` becomes `organization: [name]`;
  - `uri`;
  - `description`: HTML stripped;
  - `location`;
  - `startDateTimeUtc` / `endDateTimeUtc`;
  - `hasCoverImage` + `photoUriWithVersion` give the image `https://stolaf-cdn.presence.io/event-photos/09ddef77-5009-4348-8540-c9bfc6ade6bc/<photoUriWithVersion>`.
- **Derived values:**
  - every event is timed (`isAllDay=false`);
  - `categories: []`;
  - `links` = description links plus `https://stolaf.presence.io/event/<uri>`, de-duplicated;
  - `config.subtitle='location'` (`presence.ts:43-90`).

### iCal (`text/calendar`)

No source in the current manifest uses this type, but it is supported (`parsers/ical.ts`).

- Occurrences are expanded from now to now+90 days. RRULE, RDATE (including DTSTART injection for RDATE-only series), EXDATE (with day truncation) and RECURRENCE-ID overrides matched by UID are all supported.
- Limits:
  - an iteration ceiling of 300 000 steps per event;
  - an occurrence ceiling of 90×24×2 = 4320 per event;
  - an event over a ceiling is dropped. If all events are dropped, the parse throws.
- Fixed-period rules are seeded near today (`ical.ts:135-571`).
- DESCRIPTION is treated as plain text: entities are decoded and whitespace collapsed; tags are **not** stripped (`ical.ts:65-67`).
- Links = anchor hrefs plus bare `https?://` URLs, with trailing `.,;:!?]` stripped and unbalanced `)` stripped (`ical.ts:12-45`).
- All-day = both DTSTART and DTEND are DATE values. They are kept as UTC midnight of the calendar date.
- A body that is not iCalendar throws `IcalBodyParseError`.
- Output is restricted to events that have not ended before today's start, sorted by start (`ical.ts:652-699`).

### Frogpond events (`application/vnd.frogpond.events+json`)

This is ccc-server's wire format, used by KSTO/KRLX (and the UI-test fixture).

- It is an array of `{dataSource, startTime, endTime, isAllDay=false, isMultiDay=false, isSameInstant=false, title, description, location='', isOngoing, links: string[], categories=[], organization?, image?, config{startTime,endTime,subtitle}}` (`parsers/events.ts:11-34`).
- ccc-server's schema is `EventSchema` ([`ccc-server:source/calendar/types.ts:9-20`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/calendar/types.ts#L9-L20)).
- `GET /v1/calendar/named/stolaf` now returns a single deprecated event: title from `UNAVAILABLE_TITLE`, description `The calendar can't be loaded right now. Open this event for details.`, `config {startTime:false,endTime:false,subtitle:'description'}`, link to the discussion URL ([`ccc-server:source/ccci-stolaf-college/v1/calendar.ts:34-42`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/calendar.ts#L34-L42); [`ccc-server:source/calendar/deprecated.ts:8-24`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/calendar/deprecated.ts#L8-L24)). The current app does not call it.

### Calendar ingest query (per enabled calendar)

- **Query:** key `['calendar','named',<id>]`, staleTime **1 hour**, default gcTime 1 day, default retry (3) ([`modules/ccc-calendar/query.ts:114-146`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/query.ts#L114-L146); [`source/init/tanstack-query.ts:22-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts#L22-L28)).
- **queryFn:**
  1. Fetch and parse the source. The `uitest` id returns the bundled fixture instead.
  2. Run `writeSource(db, id, rank, wire, retentionFor(new Date()))`.
  3. Bump the calendar revision.
  4. Return the receipt `{writtenAt, count}`.
- A write failure is reported to Sentry and rethrown, so the source counts as failed.
- **Rank** = the source's index in `REMOTE_SOURCES` (St. Olaf 0, Presence 1). An unknown id ranks after all listed sources (`query.ts:100-103`).
- **Not persisted** to AsyncStorage: any key whose head starts with `calendar` is excluded (`tanstack-query.ts:110-113,139-140`). A cold launch therefore always refetches, while SQLite keeps serving the last window.
- **Refresh triggers:**
  - screen mount once stale (>1 h);
  - app foreground and network reconnect (focus/online managers) once stale (`tanstack-query.ts:155-166`);
  - pull-to-refresh or `Try Again` (always).
- `useMergedEvents` runs one query per enabled calendar and reports which failed, `isLoading`, `isRefetching` and `refetchAll` (`use-merged-events.ts:20-34`).

### Schedule queries (KSTO/KRLX, only as consumed by the detail sheet)

- Key `['schedule', <id>]`. Persisted (the key does not start with `calendar`).
- It fetches the frogpond events array.
- The detail lookup converts the events and finds the one whose `eventKey` matches (`query.ts:161-201`). Its list counterpart filters out events that have ended.
- ccc-server sources:
  - KRLX: Google Calendar `krlxradio88.1@gmail.com`;
  - KSTO: a weekly schedule built from `https://stolaf.dev/AAO-React-Native/ksto-schedule.json`;
  - both with a 1-minute server cache (`ccc-server:.../v1/calendar.ts:53-68`).

### On-device SQLite cache (calendar)

- **Database:** file `aao.db` (expo-sqlite), `pragma foreign_keys = on` ([`source/database/client.ts:13,59-65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/client.ts#L13)).
  - Opened lazily on first use. If it fails to open, it is deleted and recreated (`client.ts:54-72`).
  - The calendar is the only table family in it besides `meta`. The course catalog is attached separately.
- **Schema version and fingerprint:**
  - fingerprint = `"<SCHEMA_VERSION>|<device IANA time zone>"`, with `SCHEMA_VERSION = 2` (`client.ts:33-35`; [`source/database/schema.ts:5`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/schema.ts#L5));
  - on open, if `meta.fingerprint` differs, the app drops `visible_event` (view), `event_tag`, `occurrence`, `event` and `meta`, recreates the tables, and stores the new fingerprint (`schema.ts:22-27,50-67`);
  - a device time-zone change therefore wipes the cache at the **next cold start** (not mid-session).
- **"Reset app"** (`refreshApp`) closes and deletes the database (`client.ts:131-151`).
- **Tables** ([`source/database/calendar/schema.ts:20-55`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/schema.ts#L20-L55)):
  - `event(source_id, event_key, source_rank, dedupe_key, title, location NULL, wire TEXT JSON)`, PK `(source_id, event_key)`, index on `dedupe_key`;
  - `occurrence(source_id, event_key, all_day 0/1, start_utc ms, end_utc ms, start_date 'YYYY-MM-DD' NULL, end_date NULL exclusive)`, PK `(source_id, event_key, start_utc)`, FK to `event` ON DELETE CASCADE, indexes `(start_utc,end_utc)` and `(start_date,end_date)`;
  - `event_tag(source_id, event_key, axis 'category'|'organization', value)`, PK all four columns, FK cascade, index `(axis,value)`.
- **Rows produced from one fetch** (`rows.ts:120-181`):
  - Each wire event is converted. All-day starts/ends become local midnight of the wire instant's **UTC date**. A zero-length all-day event gets +1 day (`convert.ts:19-38`).
  - `event_key` = `<startTime.toISOString()>|<title>`. Because an all-day start is local midnight, the key depends on the device zone.
  - **Within one fetch, duplicate `event_key`s keep the first and drop later ones.**
  - `dedupe_key` = `<startTime ISO>|<title folded>`. Folding is: NFKD, strip U+0300–U+036F, lowercase, collapse runs of non-letter/mark/number to a single space, trim (`keys.ts:28-41`).
  - `location` `''` is stored as NULL.
  - `wire` = the JSON of the wire event as parsed.
  - Exactly one occurrence per event:
    - timed: `start_utc` / `end_utc` = wire instants, dates NULL;
    - all-day: `start_date` = UTC date of the wire start, `end_date` = UTC date of the wire end (already exclusive). If end ≤ start, `end_date` = start + 1 UTC day (`rows.ts:73-82`).
  - Tags: one row per distinct non-blank value of `categories` (axis `category`) and of `organization` (axis `organization`). Values that are blank after trim are dropped (`rows.ts:93-105`).
- **Write semantics: `writeSource`, replace-unfinished / prune-finished, one transaction** (`write.ts:192-256`):
  - `retentionFor(now)` (`write.ts:37-51`) gives:
    - `todayUtc` = local midnight today (ms);
    - `todayDate`, `tomorrowDate`;
    - `cutoffUtc` / `cutoffDate` = local midnight 30 days ago (`RETENTION_DAYS = 30`).
  - "Ends before boundary X" means `(all_day=0 AND end_utc < X_utc) OR (all_day=1 AND end_date < X_date)` (`write.ts:81-82`).
  1. Delete this source's events with **no** occurrence ending before (`todayUtc`, `tomorrowDate`), i.e. everything not yet finished (future and currently running).
  2. Delete this source's events with no occurrence ending at or after (`cutoffUtc`, `cutoffDate`), i.e. finished before the 30-day cutoff.
  3. Insert each fetched event, its occurrence and its tags, **skipping** any `event_key` still present (a retained finished row).
  - A throw anywhere rolls back, so the source's previous rows stay intact. Other sources are never touched.
  - Consequences:
    - edits to running or future events always land;
    - an event cancelled upstream after it finished stays until it ages out;
    - a disabled calendar's rows are never refreshed or pruned (its query does not run).
- **Revision counter:** an in-memory counter, bumped once after each successful write. Every read hook's query key includes it, so all reads invalidate together (`revision.ts:14-32`). Superseded inactive reads are removed from the cache (`read.ts:63-72`).
- **Read window** `dayWindow(now)`: local midnight today −30 days to +180 days (`FORWARD_DAYS = 180`), as both ms and `YYYY-MM-DD`. Equal by value within a local day (`read.ts:32,96-111`).
- **Overlap predicate:** `(all_day=0 AND start_utc < toUtc AND end_utc > fromUtc) OR (all_day=1 AND start_date < toDate AND end_date > fromDate)` (`queries.ts:16-17`).
- **`occurrencesQuery`** (`queries.ts:113-163`):
  - Rank the requested sources' events with `row_number() over (partition by dedupe_key order by source_rank, event_key)` and keep rank 1. **The dedupe is scoped to the requested (enabled) sources**, so turning St. Olaf off surfaces Presence's copy.
  - Join occurrences, apply the window, then:
    - for each filter, AND an `exists` requiring that **some in-scope copy in the dedupe group** carries the tag;
    - exclusion: drop dedupe keys whose in-scope copies carry an excluded tag, **unless** some in-scope copy also carries a category not in the exclusion list (`queries.ts:58-90`).
  - Order by `start_utc`.
- **`facetsQuery`:** `value, count(distinct dedupe_key)` over in-scope tagged events with an occurrence in the window, with the same exclusion, `order by value collate nocase` (`queries.ts:201-230`).
- **`organizationsQuery`:** the union of sponsor names per dedupe key over in-scope sources, ordered by `source_rank` then tag insertion order, joined with U+001F (`queries.ts:233-270`).
- **Hydration** (`hydrate.ts:37-77`):
  - parse `wire` JSON and convert;
  - replace `organization` with the de-duplicated sponsor union (absent when empty);
  - **recompute `isOngoing`** = start before local midnight of the app clock's today AND end after the app clock's now.
- **Read hooks** (`read.ts`). All are React Query queries keyed `['calendar-db', ...]` with `placeholderData: keepPreviousData`. They are not persisted. Failures go to Sentry and are rethrown (`read.ts:168-175`).
  - `useOccurrences(window, sourceIds, filters, exclude)`: drives the lists. A failure is surfaced as every enabled calendar failing.
  - `useFacets(axis, ...)`: drives the filter menu. A failure gives an empty menu, silently.
  - `useEvent(source, key, enabledIds)`: drives the detail. The sponsor union includes the event's own source even if disabled. A missing row resolves to "not found", not an error.
  - `useNeighbours(window|null)`: drives the timeline. A `null` window skips the query.
- **Hidden from the Calendar:** `HIDDEN_FROM_CALENDAR = [{category:'Athletics'}, {organization:'St. Olaf Athletics'}]` (`constants.ts:26-29`). It is applied to the main Calendar list, the facets and the detail timeline. It is **not** applied to the organisation view.

### Enabled calendars

- Redux `settings.enabledCalendarSources`, persisted via redux-persist key `root` (AsyncStorage).
- Default `['stolaf','presence']`, or `['uitest']` under UI testing (`settings.ts:24`).
- Toggling adds or removes an id (`settings.ts:45-53`). Ids not in `REMOTE_SOURCES` are ignored when read (`use-calendar-sources.ts:20-23`).
- Migration v2 adds `presence` to any stored list lacking it. A missing list becomes the defaults (`migrations.ts:27-52`).

### St. Olaf News

- **Query:** key `['news','named','stolaf']`. No staleTime, so it is always stale: it refetches on every mount, foreground and reconnect. gcTime 1 day. Persisted to AsyncStorage on success (default dehydrate rule). The cache buster is `<app version>+<build>` (`news/query.ts:42-54`; `tanstack-query.ts:115-148`).
- **`select: summarizeFeed`** (`lib/feed.ts:23-26`; `lib/util.ts:7-58`):
  - `cleanEntries`;
  - categories: collapse whitespace, decode entities, lax title case, de-duplicate, sort with `localeCompare`.
- **Request:** `GET https://wp.stolaf.edu/wp-json/wp/v2/posts?per_page=10&_embed=true`, directly from the device ([`data/sources.yaml:4-8`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/sources.yaml#L4-L8)). There is no paging: only the newest 10 posts.
- **WordPress fields used** (`parsers/wp-v2-posts.ts:15-105`):
  - `title.rendered`: HTML stripped and trimmed;
  - `excerpt.rendered`: stripped;
  - `content.rendered`: raw HTML, used only for the `<form` check;
  - `date_gmt`: UTC; a `Z` is appended if no zone is given;
  - `link`;
  - `_embedded.author[]` matched by `author` id gives the name, else `Unknown Author`;
  - `_embedded['wp:featuredmedia'][]` matched by `featured_media` id with `media_type === 'image'` gives `media_details.sizes.medium_large.source_url`, else `source_url`;
  - `_embedded['wp:term'][][]` with `taxonomy === 'category'` gives category names.
  - Author and date are parsed but **not displayed**.
- **ccc-server:**
  - `GET /v1/news/named/stolaf` returns a deprecated single item: excerpt `St. Olaf news can't be loaded right now. Tap for details.`, title `UNAVAILABLE_TITLE`, link the discussion URL (`ccc-server:.../v1/news.ts:31-36`; `ccc-server:.../v1/deprecated.ts:101-115`). The current app does not use it, because the St. Olaf WordPress blocks the server IP.
  - Generic `GET /v1/news/rss?url=` and `/v1/news/wpjson?url=` (1 h cache) return feed-items `{authors, categories, content, datePublished, excerpt|null, featuredImage|null, link|null, title}` ([`ccc-server:source/feeds/types.ts:4-13`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/feeds/types.ts#L4-L13); `rss.ts:8-79`; `wp-json.ts:52-98`).
- **Feed-item / RSS / Atom parsers** (alternative types the app accepts):
  - feed-items is a pass-through (`parsers/feed-items.ts`).
  - RSS (`parsers/rss.ts`):
    - `dc:creator` gives authors (else `Unknown Author`);
    - `category` text;
    - `link` text;
    - `title` stripped, or `(no title)`;
    - `pubDate` gives ISO; an unparseable date drops the item;
    - content = `content:encoded`, else `description`, else `(no content)`;
    - excerpt = stripped `description`, else content truncated to 200 chars + `…`;
    - featured image = an `enclosure` whose type starts with `image/`.
  - Atom (`parsers/atom.ts`):
    - `author/name`;
    - `category@term`;
    - link = `link` with no rel or `rel="alternate"`;
    - date = `published`, else `updated`;
    - content = inline `content` (one with `src` is ignored), else `summary`, else `(no content)`;
    - excerpt = `summary`, else truncated content;
    - image = `link rel="enclosure"` whose type is `image/*`.

### Athletics

- **Query:** key `['athletics','scores']`, `GET <apiRoot>athletics/scores` via the API client (default `https://stolaf.frogpond.tech/v1/athletics/scores`). Under UI testing it returns `UITEST_SCORES` instead (`athletics/query.ts:15-33`).
  - `select: toProcessedScores` (`utils.ts:57-86`):
    - parse `date_utc`: ISO if it contains `T`, else `M/D/YYYY` as local midnight; otherwise Invalid;
    - drop records with an invalid date or `prescore_info === 'No team scores'`.
  - `refetchInterval`:
    - 30 s if any score is "in play", i.e. indicator ∈ {started, live, unofficial-final} and (no kickoff time, or less than 24 h since kickoff);
    - otherwise 5 min;
    - 5 min when there is no data (`query.ts:12-32`; `utils.ts:25-42`).
  - Persisted to AsyncStorage on success (default rule). gcTime 1 day.
- **ccc-server handler:** [`ccc-server:source/ccci-stolaf-college/v1/athletics.ts:12-24`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/athletics.ts#L12-L24). It caches 5 min, or 1 min when `needsFrequentRefresh`. In parallel it fetches:
  - `https://athletics.stolaf.edu/services/scores_chris.aspx?format=json` (scores);
  - `/services/livestats.ashx` (a failure counts as no live games);
  - `/services/responsive-calendar.ashx?type=events&sport=0&date=<yesterday M/D/YYYY in America/Chicago>` (a failure counts as no yesterday games) ([`ccc-server:source/athletics/index.ts:484-498`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.ts#L484-L498)).
- **Server processing:**
  - drop cancelled games (`status.indicator === 'C'`);
  - normalise `date_utc` / `date_end_utc` from `M/D/YYYY h:mm:ss AM/PM` to ISO; all-day dates stay as bare `M/D/YYYY`;
  - rename `location.HAN` to `homeAway`.
- **Server `gameState`, first match wins** ([`ccc-server:source/athletics/index.ts:217-239`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.ts#L217-L239)):
  1. a non-empty `result` gives `final`;
  2. livestats `IsComplete` gives `unofficial-final`, `HasStarted` gives `live`, with scores from livestats (home first);
  3. a kickoff ≤ now gives `started`, else `scheduled`; scores are blanked.
- Yesterday's finished games come from the athletics calendar, converted to score shape and prepended when the id is not already present (`index.ts:366-482`).
- **Response:** an array of `Score {id, sport, sport_abbrev, date, dateFormatted, date_utc, date_end_utc, time, timestamp, location{location, facility, homeAway?}, status{indicator, value}, hometeam, hometeam_logo, opponent, opponent_logo, team_score, opponent_score, result 'W'|'L'|'T'|'N'|'', ip_time, prescore_info, postscore_info, links{postgame?, boxscore?, livestats?, streaming_video?}, coverage}`.
- **Fields the app uses:** `id`, `sport`, `date_utc`, `time`, `status.indicator`, `hometeam(_logo)`, `opponent(_logo)`, `team_score`, `opponent_score`, `result`, `prescore_info`. Both feeds list the **home** team first, whichever side St. Olaf is on.
- Carleton has an equivalent `GET /v1/athletics/scores` on carleton.frogpond.tech (team `Knights`) ([`ccc-server:source/ccci-carleton-college/v1/athletics.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-carleton-college/v1/athletics.ts)). The app only calls the St. Olaf API root.

## Persisted state

| Store / key | Type & default | Migration | Affects |
|---|---|---|---|
| zustand `calendar-filter-preferences` (AsyncStorage, JSON), version 3 | `{filter: {axis:'category'\|'organization', value} \| null = null, mode: 'day'\|'upcoming' = 'day'}` | v<3: `{selectedCategory}` becomes `{filter: {axis:'category', value}}`, or null if empty (`store.ts:37-42`) | Calendar filter and view mode; not used by the organisation view |
| redux-persist `root` → `settings.enabledCalendarSources` | `string[]`, default `['stolaf','presence']` (`['uitest']` in UI tests) | migration 2 adds `presence` (`migrations.ts:27-52`) | Which calendars are fetched, shown, deduped and faceted |
| SQLite `aao.db` tables `event`/`occurrence`/`event_tag`/`meta` | see Data | wiped on fingerprint (schema version + time zone) change | Every calendar list, facet and detail |
| React Query persisted cache (AsyncStorage via persister), buster `<version>+<build>` | `['news','named','stolaf']`, `['athletics','scores']`, `['data-sources','manifest']`, `['schedule',id]` | dropped when the build changes | Offline/initial data for News, Athletics, manifest |
| zustand `news-filter-preferences`, version 2 | `{selectedCategories: Record<sourceId, string\|null> = {}}` | v1 dropped entirely (`news/store.ts:19-24`) | Category for St. Olaf News (key `stolaf`); also used by the Messenger (`mess`) |
| zustand `athletics-filter-preferences`, version 1 | persists only `{selectedSports: string[] = []}`; `availableSports` is in-memory | none | Athletics sport filter |
| In-memory only | calendar revision counter; Athletics debug date; dev "now" override; chosen Day-view day | n/a | n/a |

Calendar query results are deliberately **not** persisted (`tanstack-query.ts:96-113,139-140`). Telemetry: `calendar.filter.apply {axis}` is sent on every filter change, including clearing (axis `none`) (`store.ts:48-51`).

## Behaviors and edge cases

- **Time zones and all-day events:**
  - An all-day event's date is the **UTC date** of its wire instant: iCal sends UTC midnight; TEC sends campus midnight expressed in UTC, e.g. `05:00Z` (`convert.ts:8-21`).
  - On screen, an all-day event sits at **device-local** midnight of that date, so it shows on the correct date in any zone.
  - The SQLite fingerprint includes the device zone, because event keys depend on it.
- **Exclusive ends:** an all-day event's end is the start of the following day. The last covered day is `end − 1 ms` (`days.ts:16-20`). TEC's `23:59:59` local last-day end becomes the next UTC date, which is already exclusive (`rows.ts:56-82`).
- **Zero-length events:**
  - all-day: become a full day;
  - timed with start = end (`isSameInstant`): show only a start (`Starts on …` in share; no end in the row);
  - kept in the timeline if inside the window (`timeline.ts:151-167`).
- **Same-day end at 00:00:** reads `Midnight` in share text (`times.ts:23-26`).
- **Ongoing:**
  - Computed at read time with the app clock: started before today's local midnight and not yet ended.
  - Upcoming re-checks `endTime > now` every minute before placing a row under `Ongoing`.
  - Ongoing events never extend the Day strip's range (`days.ts:36-39`), but they do appear on each day they span.
- **Dedupe across calendars:**
  - The same event in St. Olaf and Presence (same start instant, title equal after folding punctuation, case and Latin/Greek/Cyrillic accents) shows once, as St. Olaf's copy, while both are enabled.
  - Its sponsor list is the union.
  - Matching is exact after folding. `Men's` vs `Women's` stay distinct. A combined listing does not match either half (`dedupe-key.test.ts`).
- **Athletics hiding:**
  - Hidden: an event filed only under `Athletics`, or sponsored by `St. Olaf Athletics` with no other category in any in-scope copy.
  - Kept: an event also filed under any other category (e.g. Homecoming).
  - Hidden events are not counted in facets.
- **Filter axes:**
  - Presence events have no categories, so a category filter shows only St. Olaf events (or Presence twins of them).
  - The Organization submenu disappears when no in-scope event names a sponsor.
- **Stale saved filter:** a category or organisation that no longer exists in the window stays applied, so the list may be empty (`No events.`) until the reader resets. Contrast News, which auto-resolves (`news/lib/util.ts:56-58`). This is inferred; no code clears it.
- **TEC window vs read window:**
  - TEC is fetched for [today−1, today+1 month].
  - The database keeps 30 days back, and the read reaches 180 days forward. Future rows beyond a month exist only from Presence (inferred).
- **Network failure on one calendar:** the other calendar's rows still show, with the failure line. A first-launch failure with an empty DB shows `Could not load …` + Try Again.
- **HTML entities:**
  - TEC titles, venues and organisers are decoded; descriptions are stripped.
  - Presence descriptions are stripped.
  - News titles and excerpts are stripped; categories are decoded and title-cased.
- **Long text:**
  - Event row title and location: one line, tail truncation.
  - Detail text: wraps, selectable.
  - News: title 2 lines, excerpt 3 lines.
  - Athletics team name: 2 lines.
- **Missing images:**
  - A news thumbnail that fails is removed.
  - An athletics crest with an empty URL is omitted.
  - An event photo whose size cannot be read is omitted.
- **News:**
  - The feed is limited to 10 posts.
  - Posts with empty excerpts or `<form` in the content are dropped. Category options come only from the remaining posts.
  - A story without `link` shows an alert.
- **Athletics:**
  - "Today" is the device's local day, not campus time. The UI-test fixtures are anchored to the frozen date.
  - The scores feed drops games after midnight Central. Only yesterday (from the server's calendar merge) and today onward normally appear.
  - The section-title names are hard-coded English.

## Accessibility

- **Calendar:**
  - Filter menu label `Calendar filter`; view menu label `Calendar view`; `Today` bar button label `Today`.
  - Event rows are buttons labelled with the event title, identifier `event-row-<title>`.
  - Day cells:
    - role button, label `<Weekday, Month D, YYYY>` (long date), with the suffix `, has events` when the day has events;
    - `accessibilityState {selected, disabled: past}`;
    - hitSlop 4, minimum 44pt width;
    - identifier `day-cell-YYYY-MM-DD`; dot identifier `day-dot-YYYY-MM-DD` (`day-picker-strip.tsx:114-124,137`).
  - The strip uses fixed font sizes (11pt/17pt), so it does **not** scale with Dynamic Type. Rows and headers use text styles (body/subheadline/headline), so they scale. The location glyph scales with the subheadline font.
- **Detail sheet:**
  - `Close` and `Share Event` labels; the `Add to Calendar` button's text is its label.
  - Photo label `Photo for <title>`, role image button. Masthead test id `event-detail-times`.
  - Location and description text is selectable.
- **News:**
  - Filter label `News filter`.
  - Rows are links (`isLink` added, `isButton` removed), labelled `<title>. <excerpt>`, identifier `news-row-<title>`.
  - Thumbnails ignore invert colours.
- **Athletics:**
  - Each row is one combined element labelled `<sport>: <home> vs <opponent>, <label>`.
  - Menu label `Sports filter`; debug button `Debug Date`.
  - Text styles scale with Dynamic Type; crests are a fixed 30pt.
- **VoiceOver order** follows the layout:
  - masthead → photo → Location → Description → timeline → Links → attribution;
  - the timeline blocks have no explicit accessibility labels (inferred from `event-timeline.tsx`).
- No reduce-motion handling was found in this area.

## Platform and environment differences

- **iOS-only SwiftUI hosting:**
  - menus are SwiftUI `Menu`s;
  - the strip uses `DynamicColorIOS` for the selection circle in light and dark mode;
  - the system event editor needs no calendar permission on iOS 17+ (`lib.ts:11-20`).
- **Dark mode:**
  - all colours are system semantic colours;
  - the selection circle inverts (black/white);
  - timeline block text is always white.
- **Landscape and iPad:**
  - the day pages pad by the safe-area insets;
  - the strip stays inside left/right safe areas and its cell width is derived from the measured width;
  - the timeline block area is a fixed 230pt (sized for a 375pt iPhone SE).
- **UI testing (`--uitesting` launch argument, `isUITesting`):**
  - The calendar list is `UI Test Fixtures` only. Data comes from the bundled [`modules/ccc-calendar/fixtures/uitest-events.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/fixtures/uitest-events.json) (21 events, Sept 1–18 2026).
  - Enabled calendars default to `['uitest']`.
  - The clock is frozen at `2026-09-05T12:00:00-05:00` ([`modules/timer/index.ts:12-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L12-L26)).
  - Athletics returns `UITEST_SCORES` (6 games: yesterday, today live/final/upcoming, an all-day, and a later game).
  - News has **no** fixture and hits the network.
  - A UI test resets app state at launch (`useUITestReset`, [`app/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx)).
- **Chaos mode (`isChaos`):** Add to Calendar never opens the editor; `openUrl` never leaves the app.
- **Dev mode** (debug build or the persisted `devModeOverride`):
  - the Athletics home tile is visible;
  - the Athletics `Debug Date` toolbar button appears.
- **Server URL override:** the Settings server address changes the API root for the manifest, Athletics and relative sources. Absolute sources (TEC, Presence, WordPress) are unaffected.

## Requirements

### Calendar screen and modes

- **CAL-001** [MUST] The Home tile `Calendar` opens `/calendar`, which shows the merged calendar. _Verify:_ `ModuleCalendarDayModeTests` (navigate). _Source:_ [`source/features/views.ts:101-107`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L101-L107)
- **CAL-002** [MUST] The calendar has two view modes, `Day` and `Upcoming`, chosen from a top-right menu labelled `Calendar view` that offers exactly those two toggles in that order. _Verify:_ `mode-picker.test.tsx` "offers both modes", "offers nothing else". _Source:_ [`modules/ccc-calendar/mode-picker.tsx:29-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/mode-picker.tsx#L29-L50)
- **CAL-003** [MUST] The default mode on a fresh install is `Day`. The chosen mode persists across launches (`calendar-filter-preferences`). _Verify:_ `store.test.ts` "defaults to day". _Source:_ [`source/features/calendar/store.ts:52-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/store.ts#L52-L58)
- **CAL-004** [MUST] Choosing a mode in the view menu dismisses the menu and switches the body immediately. Choosing the current mode is harmless. _Verify:_ `mode-picker.test.tsx` "choosing the mode already in use reports it anyway"; manual. _Source:_ `mode-picker.tsx:17-21,38-50`
- **CAL-005** [MUST] The bottom toolbar shows a `Today` button only in Day mode, and always shows the filter menu (`Calendar filter`). _Verify:_ `testDayPickerStrip` (tapToday); manual in Upcoming. _Source:_ `calendar-picker.tsx:67-71`; `calendar-screen.tsx:128`
- **CAL-006** [MUST] Calendar data refreshes at most hourly on revisit, but pull-to-refresh (both modes) refetches every enabled calendar immediately. _Verify:_ `query-select.test.ts` "does not refetch a calendar within the hour"; `use-merged-events.test.tsx` "refetchAll refetches every source". _Source:_ [`modules/ccc-calendar/query.ts:106,120-122`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/query.ts#L106)
- **CAL-007** [MUST] The screen's notion of "now" advances on each wall-clock minute boundary and on return to the foreground. _Verify:_ manual. _Source:_ [`modules/timer/index.ts:51-82`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L51-L82)
- **CAL-008** [MUST] Tapping an event row opens the event detail sheet for that row's calendar and event key. _Verify:_ `event-list.test.tsx` "tapping a row calls onPressEvent"; manual. _Source:_ `calendar-screen.tsx:91-96`

### Calendar filter menu

- **CAL-010** [MUST] The filter menu's first section is titled `Calendars` and lists one toggle per available calendar (production: `St. Olaf`, then `Presence`), each on iff that calendar is enabled. _Verify:_ `calendar-picker.test.tsx` "lists every calendar as a toggle"; `CalendarScreen.openPicker`. _Source:_ `calendar-picker.tsx:76-85`; [`modules/ccc-calendar/sources.ts:22-27`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/sources.ts#L22-L27)
- **CAL-011** [MUST] Toggling a calendar enables or disables it persistently. A disabled calendar is neither fetched nor shown, and no longer contributes to dedupe, facets or sponsor lists. _Verify:_ `use-calendar-sources.test.tsx` "toggling a source changes what is enabled"; `queries.test.ts` "returns the losing copy when the winning copy belongs to a calendar that is off". _Source:_ [`source/redux/parts/settings.ts:45-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/parts/settings.ts#L45-L53); `queries.ts:113-163`
- **CAL-012** [MUST] Fresh installs enable `stolaf` and `presence`. Upgraded installs without `presence` gain it. Installs with no stored list get the defaults. _Verify:_ redux migration tests (other area); manual. _Source:_ `settings.ts:24`; [`source/redux/migrations.ts:27-52`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/migrations.ts#L27-L52)
- **CAL-013** [MUST] The menu offers a `Category` submenu whose items are `<value> (<count>)`, sorted A→Z case-insensitively. Each count is the number of distinct (deduped) non-hidden events in the read window carrying that category. _Verify:_ `calendar-picker.test.tsx` "labels each choice with how many events match it"; `queries.test.ts` "sorts A-Z", "counts a cross-source duplicate once"; `ModuleCalendarDayModeTests.testACategoryNarrowsTheListAndResetBringsItBack` (`Music (10)`). _Source:_ `calendar-picker.tsx:86-95`; `queries.ts:201-230`
- **CAL-014** [MUST] An `Organization` submenu with the same item format appears only when at least one organisation is offered. _Verify:_ `calendar-picker.test.tsx` "omits the organisation submenu when no source names one". _Source:_ `calendar-picker.tsx:96-110`
- **CAL-015** [MUST] Exactly one filter value can be active, across both axes. Choosing a new value replaces the old one, and choosing the active value clears it. _Verify:_ `picker-state.test.ts` (filterAfterChoosing, all cases); `store.test.ts` "choosing an organisation replaces a category". _Source:_ `picker-state.ts:27-34`
- **CAL-016** [MUST] A submenu row reads `Category: <value>` / `Organization: <value>` when its axis holds the active filter, and the bare axis name otherwise. _Verify:_ `picker-state.test.ts` (axisLabel). _Source:_ `picker-state.ts:11-17`
- **CAL-017** [MUST] While a filter is active, the menu shows a `Reset Filters` button after a divider. Tapping it clears the filter and closes the menu. When nothing is filtered, the button is absent. _Verify:_ `calendar-picker.test.tsx` "Reset Filters is absent…", "…clears whichever axis is filtered"; `testACategoryNarrowsTheListAndResetBringsItBack`. _Source:_ `calendar-picker.tsx:111-116`
- **CAL-018** [MUST] The filter menu stays open while toggles inside it are changed, and its rows keep their written order. _Verify:_ `testACategoryNarrowsTheListAndResetBringsItBack` (explicit dismiss needed). _Source:_ `calendar-picker.tsx:36,57`
- **CAL-019** [SHOULD] The filter menu icon is tinted system blue while a filter is active, and label colour otherwise. _Verify:_ manual. _Source:_ `calendar-picker.tsx:51-59`
- **CAL-020** [MUST] Applying a category narrows the list to events where some enabled copy carries that category. Clearing restores the full list. _Verify:_ `testACategoryNarrowsTheListAndResetBringsItBack`; `queries.test.ts` "ands several filter axes together". _Source:_ `queries.ts:133,146`
- **CAL-021** [MUST] The filter and mode persist across launches. Stored filters from schema version <3 (`selectedCategory`) migrate to a category filter. _Verify:_ `store.test.ts` migrate tests. _Source:_ `store.ts:37-62`
- **CAL-022** [SHOULD] Each filter change records telemetry `calendar.filter.apply` with the axis (or `none`), never the value. Mode changes record nothing. _Verify:_ `store.test.ts` "counting filter use". _Source:_ `store.ts:48-51`

### Calendar content rules

- **CAL-030** [MUST] Events filed only under the `Athletics` category, or sponsored by `St. Olaf Athletics`, are hidden from the Calendar list, its facet counts and the detail timeline, unless some enabled copy also files them under another category. _Verify:_ `queries.test.ts` "excluding tags" suite; `read-hooks.test.ts` "the read hooks hide what the caller excludes"; `hidden-from-calendar.test.ts`. _Source:_ [`source/features/calendar/constants.ts:26-29`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/constants.ts#L26-L29); `queries.ts:58-90`
- **CAL-031** [MUST] An event present in both St. Olaf and Presence (same start instant; titles equal after folding case, punctuation and Latin/Greek/Cyrillic accents) appears once, as the St. Olaf copy when both are enabled. _Verify:_ `queries.test.ts` "shows one copy of an event two calendars both carry"; `dedupe-key.test.ts`; `keys.test.ts`. _Source:_ [`modules/event-list/keys.ts:28-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/keys.ts#L28-L41); `queries.ts:139-144`
- **CAL-032** [MUST] Dedupe matching is exact after folding. Titles that differ in letters or digits (e.g. men's vs women's) are never merged. _Verify:_ `dedupe-key.test.ts` "men's and women's cross country stay distinct", "a combined listing does not match either half". _Source:_ `keys.ts:28-41`
- **CAL-033** [MUST] A deduped event's sponsors are the union of all enabled copies' sponsors: winner's names first, no repeats. _Verify:_ `hydrate.test.ts` "de-duplicates a sponsor…"; `queries.test.ts` organizationsQuery suite. _Source:_ `hydrate.ts:65`; `queries.ts:254-270`
- **CAL-034** [MUST] An all-day event is shown on the calendar date it names in any device time zone, starting at local midnight and covering whole days with an exclusive end. _Verify:_ `convert.test.ts` "convertEvents in the device zone"; `query-select.test.ts` "where a converted event lands". _Source:_ [`modules/ccc-calendar/convert.ts:19-38`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/convert.ts#L19-L38)
- **CAL-035** [MUST] An all-day event whose wire start and end share a date is treated as lasting one full day, never as already over. _Verify:_ `convert.test.ts` "gives a zero-length all-day event an endTime one day after"; `rows.test.ts` "gives a zero-length all-day event a whole day". _Source:_ `convert.ts:34-36`; `rows.ts:73-82`
- **CAL-036** [MUST] An event is "ongoing" iff it started before today's local midnight and ends after now, evaluated against the app clock at read time. _Verify:_ `hydrate.test.ts` "derives isOngoing"; `read-hooks.test.ts` "isOngoing follows the app clock". _Source:_ `hydrate.ts:67-68`

### Upcoming mode

- **CAL-040** [MUST] Upcoming lists sections in start-time order: an `Ongoing` section (ongoing events not yet ended), today's section, and one section per later day. Rows within a section are sorted by start time. _Verify:_ `sections.test.ts` groupEvents suite. _Source:_ [`modules/event-list/sections.ts:36-61`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/sections.ts#L36-L61)
- **CAL-041** [MUST] Upcoming omits days before today, except that an earlier day's still-running events remain under that day. _Verify:_ `sections.test.ts` upcomingSections suite; `event-list.test.tsx` "leaves out days that are over". _Source:_ `sections.ts:111-120`
- **CAL-042** [MUST] Day section headers read `<long weekday> – <short date>` (en dash, locale-ordered date). Today's header is tinted red. _Verify:_ `times.test.ts` formatSectionHeader; `sections.test.ts` "titles today’s section from now". _Source:_ `times.ts:53-55`; `event-list.tsx:53-61`
- **CAL-043** [MUST] If no rows remain to show, Upcoming shows the notice `No events.` with a `Try Again` button that refetches all calendars. _Verify:_ `event-list.test.tsx` "says there is nothing when every event is over"; `day-state.test.ts`. _Source:_ `event-list.tsx:100-119`
- **CAL-044** [SHOULD] Upcoming mounts rows incrementally, at least 15 initially and 15 more when the reader nears the end, so a long list never stalls. _Verify:_ `sections.test.ts` sectionsToMount/isNearEnd. _Source:_ `event-list.tsx:34,76-94`

### Day mode

- **CAL-050** [MUST] Day mode shows a week strip that starts on the Sunday (locale week start) of the current week and extends in whole weeks through the week of the last upcoming event's last day. An event longer than a week counts by its first day. The strip always shows at least the current week. _Verify:_ `days.test.ts` deriveDays suites; `testDayPickerStrip`. _Source:_ [`modules/event-list/days.ts:32-79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/days.ts#L32-L79)
- **CAL-051** [MUST] On opening, today is selected. The UI test asserts that the frozen day is selected. _Verify:_ `testDayPickerStrip`. _Source:_ `day-state.ts:152-162`
- **CAL-052** [MUST] Each strip cell shows an uppercase narrow weekday letter, the day number, and a dot iff the day has at least one event. Its accessibility label is the long date, with `, has events` appended when it has events. _Verify:_ `day-picker-strip.test.tsx`; `CalendarScreen.dayHasEvents` in `testDayPickerStrip`. _Source:_ `day-picker-strip.tsx:72-144`
- **CAL-053** [MUST] Days before today are drawn dimmed and cannot be selected. _Verify:_ manual. _Source:_ `day-picker-strip.tsx:108-120`
- **CAL-054** [MUST] Scrolling the strip snaps to week starts and does not change the selected day or the rows shown. _Verify:_ `testDayPickerStrip` ("Scrolling the strip should show another week, not choose a day in it"). _Source:_ `day-picker-strip.tsx:211-220,256-260`
- **CAL-055** [MUST] Tapping a strip cell selects that day, including a day with no events, and shows that day's events. _Verify:_ `testDayPickerStrip`; `day-picker-strip.test.tsx` "calls onSelectDay when a day is tapped". _Source:_ `day-view.tsx:240-243`
- **CAL-056** [MUST] A day with no events shows `Nothing on <Weekday – Mon D>.` below the strip, without a retry button. _Verify:_ `testDayPickerStrip` (verifyNoticeVisible "Nothing on "). _Source:_ `day-view.tsx:305-314`
- **CAL-057** [MUST] `Today` selects today, moves the strip back to today's week, and shows today's events. _Verify:_ `testDayPickerStrip` (two tapToday assertions). _Source:_ `day-view.tsx:211-217`
- **CAL-058** [MUST] Swiping the day page left or right moves to the next or previous day (never before today), updates the strip selection, and scrolls the strip to that week. _Verify:_ manual. _Source:_ `day-view.tsx:185-188,258-268`
- **CAL-059** [MUST] A day page lists every event that touches that day, earliest first, including multi-day and ongoing events on each day they span (end exclusive). _Verify:_ `days.test.ts` eventsByDay suite. _Source:_ `days.ts:98-138`
- **CAL-060** [MUST] A row shown on a day after its event's start day shows the start and end as `<short date>, <time>`. _Verify:_ `times.test.ts` "shown under a day in Day view". _Source:_ `times.ts:77-80`
- **CAL-061** [SHOULD] A day page has a red `Weekday – Mon D` header when it is today, and a `label`-coloured one otherwise. _Verify:_ manual. _Source:_ `day-view.tsx:329-338`
- **CAL-062** [SHOULD] If the clock crosses midnight or a filter removes the shown day, the view re-anchors to a valid day (today, or else the first day) without leaving the pager blank. _Verify:_ `day-state.test.ts` dayOnShow/pageWindow. _Source:_ `day-view.tsx:170-180`; `day-state.ts:90-111`

### Shared list states and rows

- **CAL-070** [MUST] With no calendars enabled, the screen says `No calendars are showing.` / `Choose some from the Calendars button below.`, with no retry. _Verify:_ `day-state.test.ts` "no calendars on offers no retry". _Source:_ `day-state.ts:57-63`
- **CAL-071** [MUST] When one or more calendars failed and nothing is shown, the screen says `Could not load <Title>[, <Title>].`. Upcoming offers `Try Again`. _Verify:_ `day-state.test.ts` "names the calendars that failed…", "a failure is named ahead of an empty day". _Source:_ `day-state.ts:33-38,65-68`
- **CAL-072** [MUST] When a calendar failed but events are shown, a secondary footnote `Could not load <Title>.` appears: in Upcoming, above the section the list opens on; in Day mode, at the top of each day page. _Verify:_ `event-list.test.tsx` "names a failed calendar at the top of today, not above Ongoing". _Source:_ `event-list.tsx:133,144`; `day-view.tsx:328`
- **CAL-073** [MUST] While loading with nothing to show, the screen says `Loading…`. _Verify:_ `day-state.test.ts` "says it is loading only while it has nothing to show". _Source:_ `day-state.ts:70-72`; `calendar-screen.tsx:89`
- **CAL-074** [MUST] A failed local database read is reported as all enabled calendars failing, and Try Again re-runs the fetch and the read. _Verify:_ `read.test.ts` reportingFailures; manual. _Source:_ `calendar-screen.tsx:78-84`; `read.ts:168-175`
- **CAL-075** [MUST] An event row shows: an accent bar in its calendar's colour (St. Olaf blue, Presence indigo); the title on one truncated line; the location (or description per `config.subtitle`) with a location glyph on a second line; trailing start and end texts. _Verify:_ manual. _Source:_ `event-list-row.tsx:151-240`
- **CAL-076** [MUST] An all-day row's trailing text reads `all-day`. A start or end flagged meaningless (`config.startTime/endTime=false`) is left blank. A zero-length event shows only its start. A multi-day event's end includes its date. _Verify:_ `times.test.ts` listTimeLines suite. _Source:_ `event-list-row.tsx:87-102`; `times.ts:68-98`
- **CAL-077** [MUST] Times use the device locale and its 12/24-hour preference. _Verify:_ `times.test.ts` (en-US vs en-GB cases). _Source:_ `times.ts:100-105`
- **CAL-078** [MUST] Every event row is exposed as a button with identifier `event-row-<title>` and accessibility label `<title>`. _Verify:_ `CalendarScreen.verifyRowPresent`. _Source:_ `event-list-row.tsx:26,166-167`

### Organisation calendar

- **CAL-080** [MUST] A Student Org's `Upcoming Events` row opens `/calendar/organization?name=<org>`, titled with the org name. It shows that organisation's Presence events in the Upcoming layout. _Verify:_ `scope.test.ts` "one organization's calendar narrows to it, in the Upcoming list"; manual. _Source:_ [`app/calendar/organization.tsx:11-19`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/organization.tsx#L11-L19); `scope.ts:33-42`
- **CAL-081** [MUST] The organisation view reads Presence regardless of the reader's enabled calendars, and hides nothing (it includes St. Olaf Athletics events). _Verify:_ `scope.test.ts` "reads Presence, whichever calendars…", "hides none of its events". _Source:_ `scope.ts:38-41`
- **CAL-082** [MUST] The organisation view shows no view menu, filter menu or Today button, and never changes the reader's saved filter, mode or enabled calendars. _Verify:_ `scope.test.ts` "leaves the saved settings as they were"; manual. _Source:_ `calendar-screen.tsx:117-133`

### Event detail

- **CAL-090** [MUST] Event detail opens as a form sheet (resting at about 68% height, expandable to full height), with a grabber, a dimmed background, and a `Close` button at the top left. _Verify:_ manual. _Source:_ [`app/_layout.tsx:62-68,181`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L62-L68); `sheet-close-button.tsx:15-27`
- **CAL-091** [MUST] The detail resolves `(source, eventKey)`, where `eventKey = <ISO UTC start>|<title>`, against the local cache. The resolution works even for the non-winning copy of a deduped event, and even when that calendar is disabled. _Verify:_ `queries.test.ts` oneEventQuery suite. _Source:_ `queries.ts:284-294`; `read.ts:275-309`
- **CAL-092** [MUST] An unknown `source` shows title `Error`, notice `Unknown Calendar`, description `This event comes from a calendar the app doesn’t know.`. _Verify:_ manual (deep link with bad source). _Source:_ [`app/calendar/event/index.tsx:160-171`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/calendar/event/index.tsx#L160-L171)
- **CAL-093** [MUST] A key with no stored event shows title `Unknown Event` and notice `Event Not Found`. A read still pending, including during a retry, shows `Loading…`. _Verify:_ `read-hooks.test.tsx` "an event with no row reads as missing", "while Try Again waits…pending". _Source:_ `index.tsx:174-202`
- **CAL-094** [MUST] A failed read shows `Couldn’t Load` with the error message and `Try Again`. _Verify:_ manual. _Source:_ `index.tsx:184-192`; [`modules/notice/notice.tsx:77-100`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx#L77-L100)
- **CAL-095** [MUST] The masthead shows the title (large bold) and date lines: `All day <date>`; `All day from <date>` / `to <date>`; `From <time> <date>` / `to <time> <date>`; `From <date>` / `to <date>` for ongoing; a single `<time> <date>` for zero-length. The colour bar is the calendar's colour. _Verify:_ `times.test.ts` detailTimeLines; `event-detail-header.test.tsx`; `event-detail-view.test.tsx` "it dates the masthead". _Source:_ `times.ts:105-137`; `event-detail-header.tsx:53-94`
- **CAL-096** [MUST] `Location` and `Description` sections appear only when non-blank, and their text is selectable. _Verify:_ `event-detail-view.test.tsx` "it omits a section whose field is empty". _Source:_ `event-detail-view.tsx:30-36,86-87`
- **CAL-097** [MUST] When the event has an image (Presence cover), it is shown uncropped (max 250pt tall), labelled `Photo for <title>`. Tapping it opens a full-screen viewer. An image whose size cannot be read is omitted. _Verify:_ `event-detail-view.test.tsx` featured-image tests. _Source:_ `event-detail-view.tsx:76-84`
- **CAL-098** [MUST] A `Links` section lists each event link as a tappable URL. It is omitted when there are none. _Verify:_ `event-detail-view.test.tsx` links tests. _Source:_ `event-detail-view.tsx:99-105`
- **CAL-099** [MUST] An attribution caption appears at the bottom: `Powered by the St. Olaf calendar` or `Powered by Presence`. _Verify:_ manual. _Source:_ [`source/features/calendar/constants.ts:3-11`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/constants.ts#L3-L11); `event-detail-view.tsx:112-125`
- **CAL-100** [MUST] A timed, single-day event from St. Olaf or Presence shows a timeline: a 2–4 hour window (40pt per hour) starting at the start hour, or one hour earlier when the event starts exactly on the hour. The event is drawn solid on top. Overlapping enabled, non-hidden, non-all-day, non-multi-day neighbours are drawn dimmed and staggered, with depth capped at 3. _Verify:_ `timeline.test.ts` (all). _Source:_ `timeline.ts:73-218`; `index.tsx:130-156`
- **CAL-101** [MUST] All-day, multi-day and radio-schedule events show no timeline. _Verify:_ `timeline.test.ts` "an all-day event has no window", "a multi-day event has no window"; `read-hooks.test.tsx` "reads nothing when the event has no timeline". _Source:_ `timeline.ts:73-76`; `index.tsx:49,130`
- **CAL-102** [MUST] `Share Event` opens the share sheet with `<title>`, `<times>`, `<location>` and `<description>` separated by blank lines and trimmed. All-day times read `All-Day on <date>` or `All-Day, <date> to <date>`. Timed events read `<start> to <end>`, with `Midnight` for a same-day 00:00 end and `Starts on <date-time>` for zero-length events. _Verify:_ `share-times.test.ts`; `times.test.ts` detailTimes. _Source:_ `calendar-util.ts:12-35`; `times.ts:11-33`
- **CAL-103** [MUST] The bottom toolbar has an `Add to Calendar` button tinted in the calendar's colour. _Verify:_ `add-to-calendar.test.tsx` "starts enabled with no message". _Source:_ `index.tsx:215-237`
- **CAL-104** [MUST] Tapping Add to Calendar opens the iOS new-event editor pre-filled with title, start, end, all-day flag, location and notes = description, without requesting calendar permission. _Verify:_ `lib.test.ts` "fills the system editor from the event", "passes an all-day event through as all-day". _Source:_ [`modules/add-to-device-calendar/lib.ts:19-34`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/add-to-device-calendar/lib.ts#L19-L34)
- **CAL-105** [MUST] While the editor is open the button reads `Saving…` and is disabled. After saving it reads `Added to Calendar` and stays disabled for the life of the sheet. After cancel it returns to `Add to Calendar`. After an error it reads `Error. Try again?` and is enabled. Each label change happens at least 500 ms after the tap. _Verify:_ `add-to-calendar.test.tsx` (all). _Source:_ `add-to-calendar.tsx:20-24,39-61`
- **CAL-106** [SHOULD] Each Add to Calendar outcome records `calendar.add_to_device {result, source}`. A save additionally records an anonymous `calendar.event.added {source, title}`. _Verify:_ `calendar-events.test.ts`; `add-to-calendar.test.tsx` it.each. _Source:_ [`source/features/telemetry/calendar-events.ts:23-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/calendar-events.ts#L23-L40)
- **CAL-107** [MUST] KSTO and KRLX schedule rows open the same detail sheet (source `ksto-schedule` / `krlx-schedule`). The event is looked up in the fetched schedule by key, and the sheet shows no timeline. _Verify:_ `query-select.test.ts` scheduleCalendarOptions; manual. _Source:_ [`modules/ccc-calendar/query.ts:191-201`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/query.ts#L191-L201); [`app/ksto-schedule.tsx:16-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/ksto-schedule.tsx#L16-L17)
- **CAL-108** [DEV] Under chaos mode, Add to Calendar never opens the editor and reports cancelled. _Verify:_ manual (chaos run). _Source:_ `lib.ts:21-24`

### Calendar data sources and ingest

- **CAL-120** [MUST] Calendar sources resolve through the sources manifest (`GET <apiRoot>sources`, cached a day). If the manifest is unreachable or invalid, or names an unsupported type, the bundled manifest entry is used. _Verify:_ [`modules/data-sources/__tests__/resolve.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/__tests__/resolve.test.ts); `calendar-types.test.ts`. _Source:_ [`modules/data-sources/resolve.ts:16-97`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/resolve.ts#L16-L97)
- **CAL-121** [MUST] The St. Olaf calendar is read from TEC with `per_page=50`, `ends_after=<yesterday>`, `starts_before=<today + 1 month>` (device-clock dates). The app follows `next_rest_url` and fails rather than truncate beyond 10 pages. _Verify:_ `tec-events.test.ts` fetchTecPages suite; `query-select.test.ts` "the St. Olaf calendar". _Source:_ `parsers/tec-events.ts:67-118`; `query.ts:70-73`
- **CAL-122** [MUST] TEC events map as follows: decoded title; stripped description; decoded venue name as location (empty if no venue); decoded organiser names (absent if none); category names; description links plus the event URL, de-duplicated; times hidden for all-day events. _Verify:_ `tec-events.test.ts`. _Source:_ `tec-events.ts:129-165`
- **CAL-123** [MUST] Presence events map as follows: title = `eventName`; organisation = `[organizationName]`; always timed; no categories; links include `https://stolaf.presence.io/event/<uri>`; the image comes from the Presence campus CDN when `hasCoverImage`. _Verify:_ `presence.test.ts`. _Source:_ `parsers/presence.ts:26-90`
- **CAL-124** [MUST] One malformed upstream event is skipped without affecting others. A non-empty feed in which every event is malformed fails that calendar. An empty feed is a valid empty calendar. _Verify:_ `events.test.ts`, `tec-events.test.ts`, `presence.test.ts`, `ical.test.ts` malformed tests. _Source:_ [`modules/data-sources/parse-each.ts:14-33`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/parse-each.ts#L14-L33); `tec-events.ts:179-195`
- **CAL-125** [SHOULD] `text/calendar` sources are expanded for 90 days ahead, honouring RRULE/RDATE/EXDATE/RECURRENCE-ID. Their descriptions are treated as plain text, and bare URLs (minus trailing punctuation) become links. _Verify:_ `ical.test.ts`; `ical-equivalence.test.ts`. _Source:_ `parsers/ical.ts:135-699`
- **CAL-126** [MUST] A calendar fetch failure, or a failure to write it to the cache, marks that calendar failed while the other calendar's data still shows. _Verify:_ `use-merged-events.test.tsx` "a failing source is named without hiding the ones that loaded"; `query-select.test.ts` "reports a write failure to Sentry and still rejects". _Source:_ `query.ts:123-145`; `use-merged-events.ts:25`
- **CAL-127** [DEV] Under `--uitesting` the only calendar is `UI Test Fixtures`, served from the bundled fixture, and the clock is frozen at 2026-09-05 12:00 −05:00. _Verify:_ all calendar UI tests. _Source:_ `sources.ts:22-23`; `query.ts:77-79`; [`modules/timer/index.ts:12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/timer/index.ts#L12)

### Calendar cache (SQLite)

- **CAL-130** [MUST] Calendar events are cached on device in SQLite and read from there. The network fetch only writes. Calendar query results are never persisted to AsyncStorage. _Verify:_ `tanstack-query.test.ts` shouldDehydrateQuery; `query-select.test.ts` "resolves to a receipt". _Source:_ `query.ts:108-146`; `tanstack-query.ts:110-113,139-140`
- **CAL-131** [MUST] Each refresh of a calendar replaces all of that calendar's unfinished events (future and in progress) with the fetched ones, so edits and cancellations to unfinished events take effect. It keeps that calendar's events that finished within the last 30 days and deletes older finished ones. _Verify:_ `write.test.ts` (replace/remove/keep/prune/ongoing tests). _Source:_ [`source/database/calendar/write.ts:192-256`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/write.ts#L192-L256)
- **CAL-132** [MUST] A calendar's write is atomic. A failure leaves its previous rows intact, and one calendar's write never touches another's rows. _Verify:_ `write.test.ts` "leaves one source's rows untouched…", "leaves a source's previous rows intact when the write throws partway". _Source:_ `write.ts:199-255`
- **CAL-133** [MUST] Two fetched events with the same `start|title` key within one feed are stored once (first wins) instead of failing the write. _Verify:_ `rows.test.ts` "keeps the first of two wire events that share an event key"; `write.test.ts` "writes one row, and does not throw, for two colliding wire events". _Source:_ `rows.ts:107-133`
- **CAL-134** [MUST] All-day occurrences are stored and queried by local calendar date with an exclusive end date. Timed occurrences use UTC instants. A finished all-day event is retained through the cutoff, compared by date. _Verify:_ `rows.test.ts` all-day tests; `write.test.ts` all-day tests; `queries.test.ts` "matches an all-day event on dates". _Source:_ `rows.ts:40-82`; `queries.ts:16-17`
- **CAL-135** [MUST] The list reads the window from 30 days before today to 180 days after (local midnights). The window is stable within a day. _Verify:_ `read.test.ts` dayWindow suite. _Source:_ `read.ts:32,96-111`
- **CAL-136** [MUST] Blank category and organisation values are never stored, offered or displayed. _Verify:_ `rows.test.ts` "drops a blank tag value". _Source:_ `rows.ts:93-105`
- **CAL-137** [MUST] The cache is wiped and rebuilt when the schema version or the device time zone (checked at cold start) changes, or when it cannot be opened. "Reset app" deletes it. _Verify:_ [`source/database/schema.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/schema.test.ts); manual. _Source:_ [`source/database/schema.ts:50-67`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/schema.ts#L50-L67); `client.ts:33-72,131-151`
- **CAL-138** [MUST] After any successful calendar write, every open calendar view, facet menu and detail re-reads together once. _Verify:_ `query-select.test.ts` "bumps the calendar revision"; `read-hooks.test.tsx` "after a write". _Source:_ `revision.ts:14-32`; `read.ts:184-225`
- **CAL-139** [MUST] Deleting an event removes its occurrences and tags (cascade). _Verify:_ `schema.test.ts` (calendar) "cascades occurrences and tags". _Source:_ [`source/database/calendar/schema.ts:41-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/schema.ts#L41-L53)

### St. Olaf News

- **NEWS-001** [MUST] The Home tile `St. Olaf News` opens a screen titled `St. Olaf News` (large title). _Verify:_ manual (`NewsScreen` page object exists but is unused). _Source:_ `views.ts:186-192`; [`app/_layout.tsx:150-153`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L150-L153)
- **NEWS-002** [MUST] Stories come from `https://wp.stolaf.edu/wp-json/wp/v2/posts?per_page=10&_embed=true`, fetched directly from the device. The manifest may override the source, with the bundled entry as fallback. _Verify:_ `news-screen.test.tsx` "reads only its own feed". _Source:_ [`data/sources.yaml:4-8`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/sources.yaml#L4-L8); `news/query.ts:42-54`
- **NEWS-003** [MUST] WordPress posts map as follows: title and excerpt with HTML stripped; first matching featured media (medium_large, else full) as the image; embedded category terms as categories; author name or `Unknown Author`. Malformed posts are skipped. _Verify:_ `wp-v2-posts.test.ts`. _Source:_ `parsers/wp-v2-posts.ts:57-105`
- **NEWS-004** [MUST] Stories with a blank excerpt, or whose content contains `<form`, are not shown. _Verify:_ `clean-entries.test.ts`; `feed.test.ts`. _Source:_ `news/lib/util.ts:7-11`
- **NEWS-005** [MUST] Stories appear in feed order in an inset-grouped list. Each row shows a 70×70 thumbnail, the title (≤2 lines), the excerpt (≤3 lines, secondary) and an external-link arrow. _Verify:_ `news-list.test.tsx`; manual. _Source:_ `news-row.tsx:111-161`
- **NEWS-006** [MUST] The row thumbnail is the story's featured image, else the St. Olaf News source image (`<apiRoot>images/news-sources/stolaf.webp`). If it fails to load, the thumbnail and its separator inset are removed. _Verify:_ `news-list.test.tsx` "drops the thumbnail when it cannot be fetched". _Source:_ `news-row.tsx:100-109`; `remote-images.ts:30-44`
- **NEWS-007** [MUST] Tapping a story opens its link: in the in-app browser if that preference is on, otherwise externally. A story without a link shows the alert `There is nowhere to go for this story`. _Verify:_ `news-list.test.tsx` "opens a story in the browser…". _Source:_ `news-row.tsx:90-96`; `news-list.tsx:64-66`
- **NEWS-008** [MUST] Two stories sharing a title are both shown and keep separate identities. _Verify:_ `news-list.test.tsx` "keeps two stories that share a title apart". _Source:_ `news-list.tsx:60-61`
- **NEWS-009** [MUST] A bottom-toolbar filter menu (`News filter`) lists `All Stories` first, then the feed's categories. Categories are tidied (whitespace collapsed, entities decoded, title-cased), unique, and sorted A→Z. Only categories of shown stories are offered. _Verify:_ `news-picker.test.tsx`; `categories.test.ts`; `trim-categories.test.ts`; `news-screen.test.tsx` "offers only its own categories". _Source:_ `news-picker.tsx:45-70`; `lib/util.ts:16-43`
- **NEWS-010** [MUST] Choosing a category narrows the list to stories carrying it. Choosing it again, or `All Stories`, shows all stories. The menu stays open while toggling. _Verify:_ `categories.test.ts` filterByCategory; manual. _Source:_ `news-picker.tsx:40-65`; `lib/util.ts:46-49`
- **NEWS-011** [MUST] The chosen category persists per feed (`news-filter-preferences` keyed by source id). A saved category the feed no longer carries is ignored, and all stories show. _Verify:_ `store.test.ts`; `news-screen.test.tsx` "applies the category saved…", "ignores a saved category…"; `categories.test.ts` resolveCategory. _Source:_ `news/store.ts:26-42`; `lib/util.ts:56-58`
- **NEWS-012** [SHOULD] The filter icon is tinted system blue while a category is active. _Verify:_ manual. _Source:_ `news-picker.tsx:30-38`
- **NEWS-013** [MUST] Empty states: `No news stories.` with no filter; `No stories to show.` / `Try changing the filters.` with a filter. _Verify:_ `empty-state.test.ts`. _Source:_ `lib/empty-state.ts:6-11`
- **NEWS-014** [MUST] While the first load is in progress, the screen shows `Loading…`. A failed load shows `Couldn’t Load`, the error message and `Try Again`. _Verify:_ manual. _Source:_ `news-list.tsx:36-42`
- **NEWS-015** [MUST] Pull-to-refresh refetches the feed. The feed is also refetched on every screen visit, app foreground and network reconnect. _Verify:_ manual. _Source:_ `news-list.tsx:47-53`; `news/query.ts:42-54`
- **NEWS-016** [SHOULD] The last successful feed is persisted and shown on a later launch before the refetch completes. It is discarded when the app build changes. _Verify:_ `tanstack-query.test.ts` (default dehydrate); manual offline relaunch. _Source:_ `tanstack-query.ts:115-148`
- **NEWS-017** [MUST] A row is announced as a link with label `<title>. <excerpt>`, identifier `news-row-<title>`. _Verify:_ manual. _Source:_ `news-row.tsx:116-118`
- **NEWS-018** [SHOULD] RSS, Atom and frogpond feed-item sources are also accepted: RSS/Atom excerpts fall back to the content truncated at 200 chars + `…`; missing titles become `(no title)`; missing authors become `Unknown Author`; image enclosures become featured images. _Verify:_ `rss.test.ts`; `atom.test.ts`; `feed-items.test.ts`. _Source:_ `parsers/rss.ts:33-98`; `parsers/atom.ts:52-119`

### Athletics

- **ATH-001** [MUST] `/athletics` shows a screen titled `Athletics`. Its Home tile appears only in dev mode. _Verify:_ `views.test.ts` (dev-only filtering); manual. _Source:_ [`app/athletics.tsx:152-159`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/athletics.tsx#L152-L159); `views.ts:194-200,62`
- **ATH-002** [MUST] Scores come from `GET <apiRoot>athletics/scores`. Under UI testing, the bundled fixture scores are used instead. _Verify:_ `uitest-scores.test.ts`. _Source:_ `athletics/query.ts:15-24`
- **ATH-003** [MUST] Scores refetch every 30 seconds while any game is started, live or unofficial-final and within 24 h of kickoff (or all-day). Otherwise they refetch every 5 minutes, including before any data loads. _Verify:_ `query.test.ts`; `utils.test.ts` isInPlay. _Source:_ `query.ts:12-32`; `utils.ts:25-42`
- **ATH-004** [MUST] A record whose `date_utc` cannot be parsed, or whose `prescore_info` is `No team scores`, is not shown. ISO dates are instants; `M/D/YYYY` dates are local midnight. _Verify:_ `utils.test.ts` toProcessedScores. _Source:_ `utils.ts:57-86`
- **ATH-005** [MUST] Games are grouped by local day, ascending, under section titles `Yesterday`, `Today`, `Tomorrow` or `<Weekday>, <Month> <D>`. They are sorted by kickoff within a day. _Verify:_ `utils.test.ts` daySections, formatDateString. _Source:_ `utils.ts:89-154`
- **ATH-006** [MUST] A `Today` section is always present. With no games today, it shows the row `No games today`. _Verify:_ `utils.test.ts` "keeps an empty Today". _Source:_ `utils.ts:129-133`; `athletics.tsx:54-55`
- **ATH-007** [MUST] Each row shows the sport, both teams' crests (omitted when there is no URL) and names (home team first, as sent), and a centre label. _Verify:_ manual. _Source:_ `row.tsx:58-98`
- **ATH-008** [MUST] The centre label shows the kickoff `time` (or `All day` if empty) for scheduled and started games. Live and unofficial-final games show `<team>-<opponent>`. Finals show `<W|L|T|N> <team>-<opponent>`. A final with no scores shows its placing (`prescore_info`) or `Final`. _Verify:_ `game-summary.test.ts`. _Source:_ `utils.ts:216-241`
- **ATH-009** [MUST] Each row is a single accessibility element read as `<sport>: <home> vs <opponent>, <label>`. _Verify:_ `game-summary.test.ts` "reads out the sport, both teams and the state of play". _Source:_ `row.tsx:62-63`; `utils.ts:239`
- **ATH-010** [MUST] A bottom-toolbar `Sports filter` menu groups sports under `Women's Sports`, `Men's Sports` and `Other Sports` (empty groups omitted, each sorted). Each toggle is labelled without its `Men's `/`Women's ` prefix. _Verify:_ `sports-menu.test.tsx`; `utils.test.ts` sportFilterSections, shortSportName. _Source:_ `sports-menu.tsx:35-79`; `utils.ts:162-182`
- **ATH-011** [MUST] Selecting sports shows only those sports' games. Selecting none shows all games. `Reset Filters` appears once any sport is selected and clears the selection. The selection persists across launches. _Verify:_ `sports-menu.test.tsx`; `store.test.ts`; `utils.test.ts` filterBySport. _Source:_ `store.ts:17-53`; `athletics.tsx:89,128-133`
- **ATH-012** [MUST] When the filter leaves no games, the screen shows `No Games`. The description `Try changing the filters.` is added only when some currently available sport is excluded by the selection. _Verify:_ `empty-notice.test.tsx`; `store.test.ts` selectShowChangeFiltersMessage. _Source:_ `empty-notice.tsx:8-19`; `store.ts:55-60`
- **ATH-013** [MUST] With no scores at all, the screen shows `No Scores`. While loading, it shows `Loading…`. On error, it shows `Couldn’t Load` with `Try Again`. _Verify:_ manual. _Source:_ `athletics.tsx:98-123`
- **ATH-014** [MUST] Pull-to-refresh refetches scores. _Verify:_ manual. _Source:_ `athletics.tsx:44-50`
- **ATH-015** [DEV] In dev mode a `Debug Date` toolbar button opens a sheet with a graphical date picker and a `Today` reset. The chosen date becomes "today" for grouping and titles, and the list re-lays out from its top. _Verify:_ manual. _Source:_ `debug-date-picker.tsx:44-91`; `athletics.tsx:80,139`
- **ATH-016** [MUST] Server: cancelled games are omitted. A posted result makes a game `final`. Livestats marks games `live`/`unofficial-final` with livestats scores. Otherwise a game is `started` after kickoff and `scheduled` before it, with blank scores. Yesterday's finished games are added from the athletics calendar. _Verify:_ [`ccc-server:source/athletics/index.test.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.test.ts). _Source:_ [`ccc-server:source/athletics/index.ts:217-292,463-498`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.ts#L217-L292)
- **ATH-017** [SHOULD] Server responses cache 5 minutes, or 1 minute while a game is in play (≤1 day after kickoff) or kicks off within 5 minutes. _Verify:_ [`ccc-server:source/athletics/index.test.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.test.ts). _Source:_ [`ccc-server:source/ccci-stolaf-college/v1/athletics.ts:12-24`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/athletics.ts#L12-L24); [`ccc-server:source/athletics/index.ts:256-268`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.ts#L256-L268)

## Existing test evidence

### XCUITests

| Test | What it proves | Requirements |
|---|---|---|
| `ModuleCalendarDayModeTests.testACategoryNarrowsTheListAndResetBringsItBack` ([`uitests/ModuleCalendarTests.swift:10`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleCalendarTests.swift#L10)) | Opening `/calendar`, the filter menu with the `Calendars` header, the `Category` submenu, `Music (10)`, the row `Welcome Convocation` disappearing, and `Reset Filters` restoring it and closing the menu | CAL-001, CAL-010, CAL-013, CAL-017, CAL-018, CAL-020, CAL-078, CAL-127 |
| `ModuleCalendarDayModeTests.testDayPickerStrip` (`:24`) | Today is selected on open; scrolling the strip leaves the day and rows unchanged; `Today` restores the week; tapping a day selects it and changes rows; an empty day selects and shows `Nothing on …`; `has events` label | CAL-050, CAL-051, CAL-052, CAL-054, CAL-055, CAL-056, CAL-057, CAL-005 |
| `ModuleNewsTests.*` | Olaf Messenger only. **No St. Olaf News UI test**; `NewsScreen` page object is unused | none |
| `AthleticsScreen` page object | Defined but unused by any test | none |

### Jest

| Test file | Proves | Requirements |
|---|---|---|
| [`source/features/calendar/__tests__/store.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/__tests__/store.test.ts) | Filter and mode store, migration, telemetry | CAL-003, CAL-015, CAL-021, CAL-022 |
| [`source/features/calendar/__tests__/picker-state.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/__tests__/picker-state.test.ts) | Axis labels, toggle/replace/clear | CAL-015, CAL-016 |
| [`source/features/calendar/__tests__/scope.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/__tests__/scope.test.ts) | Organisation view scoping | CAL-080, CAL-081, CAL-082 |
| [`source/features/calendar/__tests__/hidden-from-calendar.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/calendar/__tests__/hidden-from-calendar.test.ts) | The sponsor name matches the real Presence feed | CAL-030 |
| [`modules/ccc-calendar/__tests__/calendar-picker.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/calendar-picker.test.tsx) | Calendars toggles, counts, org submenu omission, Reset Filters | CAL-010, CAL-013, CAL-014, CAL-017 |
| [`modules/ccc-calendar/__tests__/mode-picker.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/mode-picker.test.tsx) | Two modes only | CAL-002, CAL-004 |
| [`modules/ccc-calendar/__tests__/use-calendar-sources.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/use-calendar-sources.test.tsx) | Toggling; unknown ids ignored | CAL-011 |
| [`modules/ccc-calendar/__tests__/use-merged-events.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/use-merged-events.test.tsx) | Per-source failure, refetchAll | CAL-006, CAL-126 |
| [`modules/ccc-calendar/__tests__/query-select.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/query-select.test.ts) | Rank, 1 h staleness, write+revision, receipt, Sentry on write fail, schedule tagging/keys, all-day placement, TEC window and paging | CAL-006, CAL-034, CAL-107, CAL-121, CAL-126, CAL-130, CAL-138 |
| [`modules/ccc-calendar/__tests__/tec-events.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/tec-events.test.ts) | TEC parsing and paging | CAL-121, CAL-122, CAL-124 |
| [`modules/ccc-calendar/__tests__/presence.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/presence.test.ts) | Presence parsing | CAL-123, CAL-124 |
| [`modules/ccc-calendar/__tests__/events.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/events.test.ts) | Frogpond wire validation | CAL-124 |
| [`modules/ccc-calendar/__tests__/ical.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/ical.test.ts), `ical-equivalence.test.ts` | iCal expansion and edge cases | CAL-125 |
| [`modules/ccc-calendar/__tests__/calendar-types.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/calendar-types.test.ts) | Bundled manifest types are parseable | CAL-120 |
| [`modules/ccc-calendar/__tests__/sqlite-equivalence.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/__tests__/sqlite-equivalence.test.ts) | The SQLite path matches the legacy in-memory path | CAL-031, CAL-033, CAL-036 |
| [`modules/ccc-calendar/convert.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-calendar/convert.test.ts) | All-day local midnight, zero-length | CAL-034, CAL-035 |
| [`modules/event-list/__tests__/sections.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/sections.test.ts) | Grouping, today key, upcoming filter, mounting | CAL-040, CAL-041, CAL-042, CAL-044 |
| [`modules/event-list/__tests__/days.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/days.test.ts) | Strip range, day buckets | CAL-050, CAL-059 |
| [`modules/event-list/__tests__/day-state.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/day-state.test.ts) | Empty/failure/loading notices, pager window, dayOnShow | CAL-043, CAL-062, CAL-070, CAL-071, CAL-073 |
| [`modules/event-list/__tests__/day-picker-strip.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/day-picker-strip.test.tsx) | Cells, weekday letter, tap, empty, dot | CAL-052, CAL-055 |
| [`modules/event-list/__tests__/event-list.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/event-list.test.tsx) | Headers, tap, failure-note placement, past dropped, empty, no strip | CAL-008, CAL-041, CAL-043, CAL-072 |
| [`modules/event-list/__tests__/times.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/times.test.ts) | detailTimes, detailTimeLines, listTimeLines, headers, hour labels | CAL-042, CAL-060, CAL-076, CAL-077, CAL-095, CAL-102 |
| [`modules/event-list/__tests__/share-times.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/share-times.test.ts) | All-day share text | CAL-102 |
| [`modules/event-list/__tests__/timeline.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/timeline.test.ts) | Timeline window and blocks | CAL-100, CAL-101 |
| [`modules/event-list/__tests__/event-detail-view.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/event-detail-view.test.tsx), `event-detail-header.test.tsx` | Masthead, sections, links, photo | CAL-095, CAL-096, CAL-097, CAL-098 |
| [`modules/event-list/__tests__/dedupe-key.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/__tests__/dedupe-key.test.ts), [`modules/event-list/keys.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/event-list/keys.test.ts) | Key formats and folding | CAL-031, CAL-032 |
| [`modules/add-to-device-calendar/__tests__/lib.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/add-to-device-calendar/__tests__/lib.test.ts), `add-to-calendar.test.tsx` | Editor payload, result mapping, button states | CAL-103, CAL-104, CAL-105, CAL-106 |
| [`source/features/telemetry/__tests__/calendar-events.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/__tests__/calendar-events.test.ts) | Telemetry events | CAL-106 |
| [`source/database/calendar/rows.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/rows.test.ts) | Row production | CAL-133, CAL-134, CAL-136, CAL-035 |
| [`source/database/calendar/write.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/write.test.ts) | Retention, replace and prune, atomicity | CAL-131, CAL-132, CAL-133, CAL-134 |
| [`source/database/calendar/queries.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/queries.test.ts) | Overlap, dedupe scope, filters, exclusion, facets, sponsors, one-event | CAL-011, CAL-013, CAL-020, CAL-030, CAL-031, CAL-033, CAL-091, CAL-134 |
| [`source/database/calendar/schema.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/schema.test.ts) | Cascade | CAL-139 |
| [`source/database/calendar/__tests__/hydrate.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/__tests__/hydrate.test.ts) | Sponsor union, isOngoing | CAL-033, CAL-036 |
| [`source/database/calendar/__tests__/read.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/calendar/__tests__/read.test.ts) | dayWindow, sponsor split, reportingFailures | CAL-074, CAL-135 |
| `source/database/calendar/__tests__/read-hooks.test.ts(x)` | App-clock isOngoing, exclusion, missing vs pending, neighbours skip, cache drop | CAL-030, CAL-036, CAL-093, CAL-101, CAL-138 |
| [`source/init/__tests__/tanstack-query.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/__tests__/tanstack-query.test.ts) | Calendar keys not persisted; schedule persisted | CAL-130, NEWS-016 |
| [`source/features/news/__tests__/news-screen.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/__tests__/news-screen.test.tsx) | Own feed and categories; saved/stale category | NEWS-002, NEWS-009, NEWS-011 |
| [`source/features/news/__tests__/news-list.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/__tests__/news-list.test.tsx) | Browser vs reader, same-title, thumbnail failure | NEWS-006, NEWS-007, NEWS-008 |
| [`source/features/news/__tests__/news-picker.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/__tests__/news-picker.test.tsx) | Menu order | NEWS-009 |
| [`source/features/news/__tests__/store.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/__tests__/store.test.ts) | Per-source store, migration | NEWS-011 |
| [`source/features/news/__tests__/wp-v2-posts.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/__tests__/wp-v2-posts.test.ts), `rss.test.ts`, `atom.test.ts`, `feed-items.test.ts` | Parsers | NEWS-003, NEWS-018 |
| `source/features/news/lib/__tests__/*` | cleanEntries, categories, resolve, empty state, summarizeFeed | NEWS-004, NEWS-009, NEWS-010, NEWS-011, NEWS-013 |
| [`source/features/athletics/__tests__/utils.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/athletics/__tests__/utils.test.ts) | Processing, sections, inPlay, sport groups, filter | ATH-003, ATH-004, ATH-005, ATH-006, ATH-010, ATH-011 |
| [`source/features/athletics/__tests__/game-summary.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/athletics/__tests__/game-summary.test.ts) | Row label and a11y | ATH-008, ATH-009 |
| [`source/features/athletics/__tests__/query.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/athletics/__tests__/query.test.ts) | Refetch interval | ATH-003 |
| [`source/features/athletics/__tests__/store.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/athletics/__tests__/store.test.ts) | Filter store, hint selector | ATH-011, ATH-012 |
| [`source/features/athletics/__tests__/sports-menu.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/athletics/__tests__/sports-menu.test.tsx) | Short names, toggle, Reset | ATH-010, ATH-011 |
| [`source/features/athletics/__tests__/empty-notice.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/athletics/__tests__/empty-notice.test.tsx) | `No Games` + hint | ATH-012 |
| [`source/features/athletics/__tests__/uitest-scores.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/athletics/__tests__/uitest-scores.test.ts) | Fixture validity | ATH-002 |
| [`ccc-server:source/athletics/index.test.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/athletics/index.test.ts) | Server game state, refresh, yesterday merge | ATH-016, ATH-017 |

**Requirements with no automated test:** CAL-007, CAL-019, CAL-053, CAL-058, CAL-061, CAL-075, CAL-090, CAL-092, CAL-094, CAL-099, CAL-108, CAL-137 (partly), NEWS-001, NEWS-005 (layout), NEWS-012, NEWS-014, NEWS-015, NEWS-017, ATH-001 (screen), ATH-007, ATH-013, ATH-014, ATH-015. More broadly:
- there is no UI test for Upcoming mode, the organisation calendar, the event detail sheet (Share, Add to Calendar, timeline), St. Olaf News or Athletics;
- `AthleticsScreen` and `NewsScreen` page objects exist but no test uses them.

## Open questions

1. **Calendar title binding.**
   - [`app/_layout.tsx:182-185`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L182-L185) registers `name="calendar"` with title `Calendar` and a large title, but the route files are `calendar/index` and `calendar/organization`. There is no `app/calendar/_layout.tsx`.
   - It is unconfirmed whether expo-router applies these options to `calendar/index`. `CalendarScreen` sets no title itself.
   - The rewrite should title the screen `Calendar` (large title), as clearly intended. Verify on device.
2. **News and Athletics errors replace stale data.**
   - `NewsList` and `AthleticsView` check `isError` before rendering data. A failed background refetch or pull-to-refresh, with stories or scores already cached, appears to replace the list with `Couldn’t Load` (`news-list.tsx:40`; `athletics.tsx:98`).
   - The calendar and radio schedules explicitly keep saved data instead ([`modules/notice/list-state.ts:12-20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/list-state.ts#L12-L20)).
   - This is likely a bug. Confirm the intended behaviour.
3. **News has no offline state.** There is no "You’re offline" message for News or Athletics (contrast `ScheduleView`'s `You’re offline. The schedule will load once you’re back online.`).
4. **Stale calendar filter.** A persisted category or organisation filter that matches nothing in the current window stays applied, so the list is empty and the menu shows no checked toggle, though `Reset Filters` remains. News resolves this automatically; Calendar does not. Is this intended?
5. **The detail attribution `href` is unused.** `PoweredBy.href` (e.g. `https://wp.stolaf.edu/calendar/`) is never shown or linked. The rows.ts comment mentions "the detail screen prints [the sponsor]", but no organisation or category appears on the detail screen (`rows.ts:87-90` vs `event-detail-view.tsx`). This may be dead or obsolete documentation.
6. **Upcoming Today handle.** `CalendarBodyHandle.showToday` exists for Day mode only. `EventList` is not a `forwardRef`, and Upcoming draws no Today button, so the "Today button returns to" comment in `sections.ts:63-64` describes unused behaviour. The list also never scrolls programmatically.
7. **Organisation view under UI tests.** It reads `presence`, which is absent from `REMOTE_SOURCES` in UI-test mode, so it would show `No calendars are showing.`. It is untestable with the current fixtures.
8. **TEC forward horizon.**
   - TEC is fetched only one month ahead, while the read window reaches 180 days ahead, so St. Olaf events beyond a month never appear (Presence's horizon is whatever its API returns).
   - Also, the "replace unfinished" step deletes St. Olaf events between 1 and 6 months out that a previous fetch may have stored. In practice none are stored, given the same window.
9. **iCal and `ccc-server` deprecated routes.** No current manifest entry uses `text/calendar`. ccc-server's `/v1/calendar/named/stolaf`, `/v1/news/named/stolaf` and `/oleville` are stubs for old builds. Whether the rewrite must keep the iCal parser depends on future manifest entries (server-controlled, unconfirmed).
10. **Athletics "today" zone.** Day grouping uses the device's local zone, while the feed drops games at midnight Central. A device outside Central time may show a different Yesterday/Today split. The UI-test fixture comments acknowledge the issue.
11. **Athletics links unused.** The `links` field (boxscore, recap, livestats, streaming video) is fetched but rows are not tappable. Is this intentional for a dev-only screen?
12. **News feed size.** Only 10 posts are requested (`per_page=10`), with no paging. Whether more were intended is unknown.
13. **Calendar time-zone changes mid-session.** All-day events can be off by a day until the next cold start, which is acknowledged in [`source/database/schema.ts:43-48`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/schema.ts#L43-L48).

---

[← 03. Dining menus](Spec-03-menus) · [Spec index](Spec-00-Index) · [05. Directory, Campus Dictionary and Student Organizations →](Spec-05-directory-dictionary-orgs)
