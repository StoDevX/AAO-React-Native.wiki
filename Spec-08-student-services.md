# 08. Student services: Balances, Course Catalog, Student Work, stoPrint, St. Olaf login

[← 07. Olaf Messenger (the Mess)](Spec-07-messenger) · [Spec index](Spec-00-Index) · [09. Streaming media: radio, webcams, schedules, movie →](Spec-09-streaming-media)

This area covers four St. Olaf student tools and the one shared credential store behind two of them.

- **Balances** shows OleCard figures: Flex, Ole Dollars, Copy/Print, meals left and the meal plan. The user must accept an "unofficial app" acknowledgement before the screen appears. Today the Home tile opens the SIS web page instead of the native screen (see SIS-BAL-001).
- **Course Catalog** downloads a nightly SQLite catalog of courses, attaches it, and indexes it with FTS5 on the device. It then offers offline search, filters, recent searches, recent filter combinations and a detail screen for each course.
- **Student Work** reads St. Olaf's Oracle Recruiting (Candidate Experience) job board directly. It groups postings into 17 curated "areas" using a units map from ccc-server, and adds presets, recency sections, filters, wage lookup, "New since your last visit" dots, a posting detail screen and a description screen.
- **stoPrint** talks to the campus PaperCut server directly. It handles sign-in, the held print-job list, the printer picker, and releasing or cancelling a job.

Both Balances and stoPrint read one St. Olaf username and password from the iOS Keychain (server key `stolaf.edu`). Only the stoPrint sign-in form ever writes it.

## Source map

- Balances: [`app/balances/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/balances/index.tsx), [`source/features/sis/balances.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/balances.tsx), [`source/features/sis/lib.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/lib.ts), `source/lib/financials/{index,balances,types,urls}.ts`, [`source/lib/financials/__fixtures__/balances.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/financials/__fixtures__/balances.ts), [`source/redux/parts/settings.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/parts/settings.ts) (acknowledgement flag), [`source/features/views.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts) (Home tiles), [`app/index.tsx:166-181`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L166-L181) (tile opening), [`modules/open-url/open-url.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/open-url/open-url.ts), [`data/faqs.yaml:25-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/faqs.yaml#L25-L41) (Balances FAQ banner).
- Login and credentials: [`source/lib/login.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/login.ts), [`source/lib/refresh.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/refresh.ts) (developer reset clears the keychain).
- Course Catalog UI: [`app/course-search/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/course-search/index.tsx), [`app/course-search/results/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/course-search/results/index.tsx), [`app/course-search/results/course.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/course-search/results/course.tsx), [`source/features/sis/course-search/row.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/course-search/row.tsx), `source/features/sis/course-search/lib/{build-filters,course-schedule,format-course-notes,format-dept-num,format-filter-combo,format-terms,list-state}.ts`, [`source/features/sis/components/recents-list.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/components/recents-list.tsx), [`source/redux/parts/courses.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/parts/courses.ts), `source/lib/course-search/{index,parse-term,types}.ts`, [`source/lib/course-search/__fixtures__/courses.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/course-search/__fixtures__/courses.ts).
- On-device course database: [`source/database/client.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/client.ts), [`source/database/schema.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/schema.ts), [`source/database/sql.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/sql.ts), `source/database/courses/{catalog-file,check,filters,fixture,index-build,queries,read,refresh,revision,rows,schema,testing-courses}.ts`, [`source/database/search/index.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/search/index.ts), [`source/lib/text.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/text.ts) (deburr, words).
- Data-source manifest: `modules/data-sources/{resolve,fetch-source,index,bundled.json}`, [`source/lib/api-url.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/api-url.ts), [`source/lib/constants.ts:3`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/constants.ts#L3).
- Student Work UI: [`app/student-work/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/student-work/index.tsx), [`app/student-work/postings.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/student-work/postings.tsx), [`app/student-work/job/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/student-work/job/index.tsx), [`app/student-work/job/description.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/student-work/job/description.tsx), `source/features/sis/student-work/{area-section,areas,areas-query,filters,fixed-wages,lib,new-postings,posting,postings-list,prefill,presets,recency,store,units,use-board,wages,wages-query}.ts(x)`, [`source/lib/layout-store.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/layout-store.ts), [`source/components/layout-menu.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/layout-menu.tsx), [`data/student-work-areas.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/student-work-areas.yaml), [`data/student-wages.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/student-wages.yaml).
- Jobs module: `modules/ccc-jobs/{index.tsx,types.ts,query.ts,urls.ts,parsers/requisitions.ts,parsers/description.ts,fixtures/uitest-postings.ts}`.
- stoPrint: [`app/print-jobs/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/print-jobs/index.tsx), [`app/print-jobs/[jobId]/printers.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/print-jobs/[jobId]/printers.tsx), [`app/print-jobs/[jobId]/release.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/print-jobs/[jobId]/release.tsx), `source/features/stoprint/{lib,query}.ts`, `source/features/stoprint/components/{login-form,error,notice,index}.tsx`, `source/lib/stoprint/{index,api,urls,types,errors,debug}.ts`, `source/lib/stoprint/__mocks__/**`, [`data/color-printers.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/color-printers.yaml), [`source/chaos/blocked.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/blocked.ts).
- ccc-server: [`ccc-server:source/ccci-stolaf-college/index.ts:88-163`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L88-L163), [`ccc-server:source/ccci-stolaf-college/v1/courses.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/courses.ts), [`ccc-server:source/ccci-stolaf-college/v1/student-work.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/student-work.ts), [`ccc-server:source/ccci-stolaf-college/v1/app-data.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/app-data.ts), [`ccc-server:source/ccci-stolaf-college/v1/printing.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/printing.ts), [`ccc-server:source/ccci-stolaf-college/v1/sources.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/sources.ts), [`ccc-server:source/ccci-stolaf-college/v1/deprecated.ts:44-51`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/deprecated.ts#L44-L51), `ccc-server:source/student-work/{areas,oracle,units,unit-number}.ts`, [`ccc-server:source/ccci-stolaf-college/v1/gh-pages.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/gh-pages.ts).
- Shared components used here: [`source/components/rows.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/rows.tsx) (DisclosureRow, DetailRow, ActionRow, NavigationRow), [`source/components/gradient-tile.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/gradient-tile.tsx), [`source/components/search-bar.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/search-bar.tsx), `modules/notice/{notice,loading,list-state}.ts(x)`, [`source/init/tanstack-query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts) (persistence).
- Tests: [`uitests/ModuleCourseCatalogTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleCourseCatalogTests.swift), [`uitests/ModuleStudentWorkTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleStudentWorkTests.swift), [`uitests/ModuleStoPrintTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleStoPrintTests.swift), `uitests/Screens/{CourseCatalogScreen,StudentWorkScreen,StoPrintScreen}.swift`, [`uitests/TestIdentifiers.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/TestIdentifiers.swift) (CourseCatalog, StudentWork, StoPrint, Layout), and the Jest files listed under Existing test evidence.

## Screens

### Home tile "Balances" (how Balances is reached)

- `HomeViews()` has two Balances entries ([`source/features/views.ts:77-93`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L77-L93)):
  1. `{type: 'url', url: 'https://sis.stolaf.edu/sis/index.cfm', title: 'Balances', icon: 'arrow.up.right', gradient: goldGradient}`. This one is enabled.
  2. `{type: 'view', view: '/balances', title: 'Balances', icon: 'person.text.rectangle.fill', gradient: goldGradient, disabled: true}`.
- `visibleViews` drops disabled views (`views.ts:61-63`), so exactly one Balances tile shows today: the web link. Per the code comment (`views.ts:84-85`), to restore the native screen you move `disabled: true` from the native entry to the URL entry. The tile is a URL when the `url` entry is enabled, and a view when the `/balances` entry is enabled. This is a build-time choice; nothing changes it at runtime.
- Tapping a `url` tile calls `openUrl` ([`app/index.tsx:171-172`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L171-L172)). An `http(s)` URL opens in the in-app browser (an `expo-web-browser` page sheet) when the user's in-app-link preference is on. Otherwise it goes to iOS via `Linking.openURL` ([`modules/open-url/open-url.ts:53-65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/open-url/open-url.ts#L53-L65)). Under chaos testing it opens nothing.
- A browser tile gets the accessibility hint `Opens in a browser` ([`source/features/home/button.tsx:85`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/home/button.tsx#L85)). In the list layout it uses the `external` destination accessory ([`source/features/home/list-rows.tsx:31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/home/list-rows.tsx#L31)).
- The `/balances` route still exists and is registered with title `Balances` ([`app/_layout.tsx:180`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L180)). It can be reached by deep link or route (it appears in [`uitests/Chaos/ChaosRoutes.swift:11`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosRoutes.swift#L11)).

### Balances acknowledgement — `/balances` (shown while not yet agreed)

- Route `/balances`. Header title `Balances` ([`app/_layout.tsx:180`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L180)). The screen reads Redux `settings.unofficialityAcknowledged` ([`app/balances/index.tsx:34`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/balances/index.tsx#L34)).
- When the flag is false, the screen shows an inset-grouped list ([`app/balances/index.tsx:40-77`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/balances/index.tsx#L40-L77)):
  - A clear-background intro section. It holds an SF Symbol `checkmark.shield` (systemBlue, size 44), the title `Before You Continue` (title2 bold), and the centred secondary-colour text `We want to make sure you have the most up-to-date information in the app, but please keep in mind that there may be some inaccuracies.`
  - A section titled `By continuing, you agree that`, with three label rows:
    - `exclamationmark.triangle` `The information in the app may not be completely accurate.`
    - `checkmark.seal` `Bon Appétit is always the final authority on any discrepancies.`
    - `building.columns` `This app is not an official college app.`
  - That section's footer: `If you do not agree to these terms, you will not be able to see your balances in the app, but you can still use the rest of the features.`
  - A section with one action row, `I Agree`. Tapping it sets `unofficialityAcknowledged = true` (`acknowledgeAcknowledgement(true)`), and the same route immediately renders the Balances view.
- There is no "disagree" button. The user can only navigate back.

### Balances — `/balances` (after agreeing)

- Root: a SwiftUI inset-grouped list with testID `balances-view`, refreshable by pull-to-refresh, which refetches balances ([`source/features/sis/balances.tsx:44-52`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/balances.tsx#L44-L52)).
- Sections, in order:
  1. A clear-background section holding the FAQ banner slot for target `Balances` (`FAQ_TARGETS.BALANCES`), with a 16pt top margin. Tapping a FAQ navigates to `/faq?faqId=<id>`. The live FAQ data ([`data/faqs.yaml:25-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/faqs.yaml#L25-L41)) has a non-dismissable alert banner titled `Login and Balances Unavailable`. Its text is: `Balances login now appears to require Google sign-in on St. Olaf's end, which the All About Olaf app can't currently access or support.` That content comes from the server; the banner itself belongs to the FAQ area.
  2. A section titled `Balances` with three equal-width tiles in one row: `Flex`, `Ole`, `Copy/Print`. Footer: `This data may be outdated or otherwise inaccurate.`
  3. A section titled `Meal Plan` with two tiles, `Daily Meals Left` and `Weekly Meals Left`. When `plan` is truthy, a `Meal Plan` detail row follows with the plan name. Footer: `This data may be outdated or otherwise inaccurate.`
  4. An error section, shown only when the query errored with an `Error` that is not a `NoCredentialsError`. It shows `error.message` in St. Olaf red (`balances.tsx:78-82`).
- Each tile (`balances.tsx:95-125`) is a VStack: the value in title2 secondary colour, centred and text-selectable, above the label in subheadline primary colour, centred.
  - While loading, the value reads `…`.
  - When the value is absent (undefined), it reads `N/A`.
  - Otherwise it shows the server string verbatim, including `$0.00` ([`source/features/sis/lib.ts:7-12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/lib.ts#L7-L12)).
- With no stored credentials, the balances query is disabled (outside UI tests) and the username resolves to `''`. The query neither loads nor errors, so every tile shows `N/A` and no error text appears. The FAQ banner is the only explanation (`balances.tsx:77`, [`source/lib/financials/balances.ts:19`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/financials/balances.ts#L19)).

### Course Catalog landing — `/course-search`

- Reached from the Home tile `Course Catalog` (icon `graduationcap.fill`, tan gradient, `views.ts:172-178`) and by route. Title `Course Catalog` (`Stack.Title`, [`app/course-search/index.tsx:118`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/course-search/index.tsx#L118)).
- While the first catalog download is in flight and no terms are known yet (`catalog.isFetching && terms.length === 0`), the whole screen is `LoadingView` with the text `Loading Course Data…` (`index.tsx:55-57`, `build-filters.ts:13`).
- When there are no terms and the catalog query has an error, the screen shows `LoadErrorView`: title `Couldn’t Load`, the error message as the description, symbol `exclamationmark.triangle`, and a `Try Again` button that refetches the catalog (`index.tsx:59-61`).
- A download paused for lack of a connection is not "fetching", so the landing does not spin offline. It shows its normal content (`build-filters.test.ts:31`).
- Normal content:
  - A native search bar in the bottom toolbar search slot (`Stack.Toolbar placement="bottom"` + `SearchBarSlot`). No placeholder is given here.
  - Then a scroll view (keyboard dismisses interactively) with two `RecentItemsList` blocks:
    - Header `Recent`. Items are recent search strings. Empty state: header `No recent searches`, text `Your recent searches will appear here.` Tapping an item opens `/course-search/results?initialQuery=<item>`.
    - Header `Browse`. Items are the descriptions of recent filter combinations. Empty state: header `No recent filter combinations`, text `Your recent filter combinations will appear here.` Tapping an item opens `/course-search/results?filterDescription=<description>`.
  - List rows show one line of link-coloured, selectable text (long-press allows copying). Rows are separated by inset separators. There is no side action button in practice: `onAction` is never passed.
- Typing: once the field holds 2 or more characters and the user stops typing for 1500 ms, the app navigates to `/course-search/results` with `initialQuery` set to the typed text. Each keystroke restarts the timer. Leaving the screen cancels a pending navigation. Fewer than 2 characters never navigates (`index.tsx:14-48`).

### Course search results — `/course-search/results?initialQuery=&filterDescription=`

- Title `Course Catalog`. The search bar sits in the bottom toolbar with placeholder `Search for a course`, pre-filled with `initialQuery` (`results/index.tsx:37,62,169-173`).
- Initial filters:
  - When `filterDescription` matches a stored recent filter combo (exact description match), the screen starts with the base filter list, replacing each filter whose key the combo contains with the stored version (`results/index.tsx:168-182`).
  - Otherwise it starts with the base filters, all disabled.
- The search is debounced by 500 ms before it is applied (`useDebounce(searchQuery, 500)`).
- States, from `courseListState` (`list-state.ts:9-21`, [`modules/notice/list-state.ts:12-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/list-state.ts#L12-L26)):
  - `list` when the attached catalog has at least one section. A stored catalog always wins, even if the refresh failed.
  - Otherwise `error` when the catalog query errored or the read failed. Shows `LoadErrorView` with the catalog error, or `The course catalog could not be read.`, and `Try Again` (refetch the catalog and re-run the read).
  - Otherwise `offline` when the catalog query is paused and the device is offline. Shows a notice titled `Offline`, symbol `wifi.slash`, description `Course search needs a connection to download the course catalog the first time.`, and a `Try Again` action.
  - Otherwise `loading` while the catalog or the read is pending. Shows `LoadingView` with `Loading Course Data…`.
- List content: a `SectionList` with one section per term (title from `parseTerm`, e.g. `Fall 2026/27`) and separators between rows.
  - The list header is the filter toolbar (`FilterToolbar`). If loading the filter options errored, the header is instead the text `There was a problem loading the filters: <message>`. A spinner shows while filters load.
  - The list loads more pages when the user scrolls to the end (200 rows per page).
- Empty list message (a `NoticeView` with symbol `magnifyingglass`):
  - With any filter enabled: `No Matches` / `No courses match these filters. Try a different combination.`
  - Else with a non-empty (debounced) query: `No Results` / `No courses match your search. Check the spelling or try a new search.`
  - Else: `Search for a Course` / `Search by professor (e.g. 'Jill Dietz'), course name (e.g. 'Abstract Algebra'), department and number (e.g. MATH 252), or GE (e.g. WRI).`
- Row ([`source/features/sis/course-search/row.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/course-search/row.tsx)): a ListRow with a centred disclosure arrow.
  - Title: the course `name`, one line.
  - Then a row with the bold dept-number (`CSCI 251A`: department, space, number, then the section with no space) and, when GEs exist, ` (SED, WRI)`.
  - Then the instructors joined with `, `, when present.
  - Then the notes, italic and one line, when present. Notes are joined with spaces, whitespace runs collapse, and the result is trimmed.
- Tapping a row:
  - If the debounced query is non-empty, the query is recorded as a recent search. Otherwise, if any filter is enabled, the filter combo is recorded as a recent filter.
  - Then the app navigates to `/course-search/results/course?clbid=<clbid>&term=<term>` (`results/index.tsx:201-216`).
- Filter toolbar contents, in order (`build-filters.ts:24-125`):
  - Toggle `spaceAvailable` (title `Enrollment`, label `Space Available`).
  - List `term` (title `Terms`; options are each term's code, labelled by `parseTerm`; OR; title not displayed).
  - List `gereqs` (title `GEs`; AND; no icons).
  - List `department` (title `Department`; OR).
  - List `level` (title `Level`; options `100`, `200`, `300`; OR).
  - Toggle `status` (title `Status`, label `Open Courses`, true = `O`).
  - Toggle `type` (title `Lab`, label `Lab Only`, true = `Lab`).
  - The toolbar's look and feel belongs to the filter component area.

### Course detail — `/course-search/results/course?clbid=&term=`

- Only `clbid` is used; `term` is ignored. The header title is the course `name` once it is read, and stays empty until then (`course.tsx:165-167`).
- States, from `courseDetailState` (`list-state.ts:33-48`):
  - A stored course renders.
  - Read threw: `LoadErrorView` with `The course could not be read.` and `Try Again`.
  - Read pending: `LoadingView`, default text `Loading…`.
  - Catalog paused offline: the `Offline` notice, as on the results screen.
  - Catalog pending: loading.
  - Catalog errored: `LoadErrorView` with the catalog error.
  - Otherwise: a notice with symbol `questionmark.circle`, titled `Course Not Found`.
  - Retry refetches the catalog and the read.
- Content: an inset-grouped list.
  - Header section:
    - The title (`title` or else `name`; title2 semibold, centred).
    - The dept-number subtitle (title3, secondary colour, centred).
    - A badge: `Open` with green accent (moneyGreen) when `status === 'O'`, otherwise `Closed` with salmon accent.
  - `Information` section:
    - `Instructor` (exactly one) or `Instructors`, values joined with `, `. Only when instructors exist.
    - `Type`.
    - `GEs`, joined with `, `, when present.
    - `Pass/Fail` = `Yes`, only when pass/no-pass.
    - `Prerequisites`: the text, or `None`.
    - `Credits`: shown when non-zero, formatted with `String()` (for example `1` or `0.25`).
  - `Schedule` section, only when there are offerings:
    - One `LabeledContent` row per day, in the order days first appear.
    - The label is the full weekday name, from moment's `dd` parse (`Mo` becomes `Monday`). An unparseable day shows the raw value.
    - The value is a right-aligned stack of `<start> – <end> (<location>)`, one line per meeting.
    - Times are formatted in the campus zone (America/Chicago), not the device zone, in the device locale. A 12-hour locale omits `:00`, as in `9 AM – 10:30 AM`. A 24-hour locale gives `13:05 – 14:00`.
  - `Notes`: selectable text, the formatted notes, when present.
  - `Description`: selectable text of the **first paragraph only** (`description[0]`), when present.

### Student Work landing — `/student-work`

- Reached from the Home tile `Student Work` (icon `briefcase.fill`, orange gradient). Title `Student Work`.
- The chrome is present in every state:
  - The bottom-toolbar search bar.
  - While the search is empty, a right-toolbar `⋯` menu (icon `ellipsis`, accessibility label `Layout`) with checkable actions `Grid` (`square.grid.3x2`) and `List` (`list.bullet`).
- On mount, the board query refetches even when fresh (`refetchOnMount: 'always'`) (`use-board.ts:38-41`).
- Search: input is debounced by 200 ms. While non-empty, the landing is replaced by the postings list over the whole board with no filters chosen, and the Layout menu is hidden (`index.tsx:62-74`).
- States (when not searching), from `listState` on the board:
  - Board has postings: content.
  - Error: `LoadErrorView` with `Try Again`.
  - Paused offline with nothing saved: `Offline` / `Student Work needs a connection to load the job board the first time.` / `wifi.slash` / `Try Again`.
  - Pending: `LoadingView` (`Loading…`).
  - A successfully loaded empty board renders content with zero counts.
- Content: an inset-grouped SwiftUI list, refreshable. Pull-to-refresh refetches both the board and the units map.
  1. The area section, in the remembered layout:
     - **Grid** (default): one list row holding a tile grid with accessibility id `student-work-area-grid`.
       - Columns and aspect come from `wideGridShape(width − 2·margin, fontScale)`; a phone-width test expects three per row.
       - Each tile has the area gradient, icon and name, and reserves label lines.
       - A count badge shows only when the count is above 0.
       - An empty area's tile is dimmed (half opacity) but still tappable.
     - **List**: one section with a disclosure row per area. Each row has identifier `student-work-area:<slug>`, a gradient icon image, title (up to 5 lines) and a badge count when above 0.
     - Tapping an area navigates to `/student-work/postings?area=<slug>`.
  2. The presets section. Each preset is a disclosure row (title up to 4 lines) with a count badge (shown only when above 0):
     - `New since your last visit` → `?posted=new`
     - `Recent postings` → `?posted=recent`
     - `Entry-level jobs` → `?level=entry`
     - `Summer jobs` → `?term=summer`
     - `All job postings` → no params
- Preset counts come from the board alone (`presets.ts:42-56`):
  - new = postings in the new set;
  - recent = postings dated within the last 30 calendar days (today and the 29 days before);
  - entry = the pay code tier is 1;
  - summer = the title term is `Summer`;
  - all = board size.
- The 17 areas, in drawing order, as `slug` / name: `dining` Dining & BonApp, `research` Research (CURI), `residence-life` Residence Life, `athletics` Athletics & Recreation, `music` Music, `dance-theater` Dance & Theater, `art` Art, `sciences` Sciences & Nursing, `humanities` Humanities & Social Sciences, `library-technology` Library & Technology, `communications` Communications, `student-government` Student Government, `campus-services` Campus Services, `student-support` Student Support, `community` Community Engagement, `faith-vocation` Faith & Vocation, `other` Other ([`data/student-work-areas.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/student-work-areas.yaml)). Server-published data can change this list.
- Leaving: when the landing unmounts (the user leaves Student Work entirely), the IDs of the postings currently on the board are saved as "seen". An empty board is never saved (`index.tsx:41-46`, `store.ts:19-24`).

### Student Work postings — `/student-work/postings?area=&posted=&level=&term=`

- Title `Job Postings`, whatever the params. Bottom-toolbar search bar, debounced by 200 ms.
- Prefill (`prefill.ts`):
  - `area` = a slug that exists in the loaded areas.
  - `posted` = `recent` → `Last 30 days`, `new` → `New since last visit`.
  - `level` = `entry` → `Entry-level`, `experienced` → `Experienced`, `lead` → `Lead`.
  - `term` = `academic-year` → `Academic Year`, `fall`, `spring`, `summer`.
  - An unknown value leaves that filter unset.
  - The list is re-created (its chosen filters reset to the prefill) once the areas load.
- The postings list (shared with landing search, `postings-list.tsx`):
  - Same offline/error/loading states as the landing, with the same `Offline` copy.
  - A filter toolbar, hidden when the board is empty. Filters in order:
    - `Area`, presented as a sheet.
    - `Posted`, with options `Last 30 days` and `New since last visit`. Only one can be selected at a time; ticking another replaces it.
    - `Level`: `Entry-level`, `Experienced`, `Lead`, `Not stated`.
    - `Term`: `Academic Year`, `Fall`, `Spring`, `Summer`, `Not stated`.
    - Every list filter is OR-mode, shows its title, and offers only values some posting has, plus any value already chosen.
    - Area options are every area once the units map is loaded (empty areas included); before that, only the chosen areas.
  - A refreshable inset-grouped list with accessibility identifier `student-work-postings`. It scrolls back to the top whenever the set of shown posting IDs changes.
  - Body cases:
    - A chosen area while units are loading: a `ProgressView`.
    - A chosen area while units are unavailable: a ContentUnavailableView titled `Couldn’t load this area’s postings.`, description `Pull down to try again.`, symbol `wifi.exclamationmark`.
    - No sections: a ContentUnavailableView with symbol `briefcase`. Title `No matching jobs.` plus description `Try a different search or filter.` when there is a search or an enabled filter; otherwise title `There are no open job postings.` with no description.
    - Otherwise: sections `This Week`, `Last Week`, `Earlier`, in that order, empty ones dropped. Postings in each are newest first, by string compare on `postedDate`.
  - Row:
    - A leading 10pt dot: blue `circle.fill` with accessibility label `New` when the posting is new; otherwise a clear dot so titles align.
    - Title: `displayTitle(title)`, up to 2 lines.
    - Detail line: parts joined with ` · `:
      - the term, when it is not `Academic Year`;
      - the wage `$12.00/hr`, when the title has a pay code and wages have loaded;
      - `Posted <medium date>`.
    - Tap → `/student-work/job?jobId=<id>`.

### Job posting detail — `/student-work/job?jobId=`

- Loading: title `Loading…` and `LoadingView`.
- Error: title `Error` and `LoadErrorView` with `Try Again`.
- No job: title `Unknown Job` and a notice (`questionmark.circle`) `Job Posting Not Found`.
- Loaded:
  - Title is `displayTitle(job.title)`.
  - A right-toolbar button (icon `square.and.arrow.up`, accessibility label `Share Job`) opens the iOS share sheet with the job's public URL (`url`; on Android it would share the message text).
- Body: a SwiftUI `Form` (`job/index.tsx:36-83`):
  - Section 1: the title (title2 bold), then detail rows when present: `Category`, `Schedule`, `Location`, `Posted` (medium date in the device locale).
  - Section `Details` (shown when non-empty). The `Wage` row comes first: the listing's own `Wage` field, or else the wage implied by the pay code. Then `Level` and `Term` from the title. Then the remaining parsed fields: `Department`, `Length`, `Contact`, `Classification` in description order.
  - Section 3:
    - When the body is non-empty, a navigation row `Description` → `/student-work/job/description?jobId=`.
    - Always, an external disclosure row `View on the St. Olaf jobs site`, which opens `job.url` via `openUrl`.

### Job description — `/student-work/job/description?jobId=`

- Title `Description` in every state. It reads the same cached detail query.
- Loading: `LoadingView`.
- Error or no job: a notice with symbol `doc.text`, titled `No Description`.
- Otherwise: a scroll view (20pt horizontal and 16pt vertical padding) rendering `job.body` as Markdown.

### Print Jobs — `/print-jobs`

- Reached from the Home tile `stoPrint` (icon `printer.fill`, yellow gradient). Title `Print Jobs`.
- When credentials exist, a right-toolbar button (icon `rectangle.portrait.and.arrow.right`, accessibility label `Sign out of St. Olaf`) deletes the Keychain credentials and invalidates the credentials query. The screen then shows the sign-in form (`index.tsx:138-160`).
- Gate ([`source/features/stoprint/lib.ts:37-52`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/stoprint/lib.ts#L37-L52)):
  - Credentials still loading and not mocked: `LoadingView` with `Loading…`.
  - No credentials and not mocked: the sign-in form.
  - Otherwise: jobs.
- Sign-in form (`login-form.tsx`): a SwiftUI Form section titled `St. Olaf Login`.
  - Footer: `Sign in with your St. Olaf account to see and release your print jobs.`
  - Text field with placeholder `username`: no autocorrect, no autocapitalisation, submit label `next`. Submitting focuses the password field.
  - Secure field with placeholder `password`: submit label `done`. Submitting signs in when both fields are filled.
  - Action row `Sign in to St. Olaf`, which reads `Signing in to St. Olaf` while pending. It is disabled until both fields are non-empty, and disabled while pending.
  - Both fields are disabled while pending.
  - On failure, red text shows the error message. An error with an empty message shows `Sign in failed. Check your username and password.` A keychain failure after a successful PaperCut login shows `Signed in, but could not save your login to the keychain. Try again.`
  - On success, the credentials query is invalidated and the jobs appear.
- Jobs states:
  - Query error: `StoPrintErrorView`, a pull-to-refreshable notice titled `Connection Issue`, symbol `exclamationmark.triangle`. The description is `<error message> Make sure you are connected to the St. Olaf Network via eduroam or the VPN. If you are, please report this so we can make sure it doesn't happen again.` The `Report` action opens a support email (to `allaboutolaf@frogpond.tech`, subject `Support: All About Olaf`, body = device info).
  - Loading: `Loading…`.
  - Zero jobs: a notice titled `Nothing to Print!`, symbol `printer`. Description: `Need help getting started?\n\nYou can print from a computer, or by using the Print option in the Share Sheet.` The action `Learn how to use stoPrint` opens `https://wp.stolaf.edu/it/stoprint/`.
  - Jobs: an inset-grouped list, refreshable (refetches the jobs).
    - Sections are grouped by `statusFormatted` (an empty value becomes `Other`). `Pending Release` comes first; the others keep first-seen order.
    - Rows are disclosure rows. Title: `documentName`. Detail: `Expires <relative> • <usageCostFormatted> • <n> page|pages`.
    - The relative expiry is moment `fromNow()` of `usageTimeFormatted`, parsed strictly as `h:mm:ss A` in the campus zone on today's date and moved to tomorrow if already past (for example `in 5 hours`). It recomputes every 60 s.
    - Tapping a `Pending Release` job goes to `/print-jobs/<id>/printers`. Any other job goes to `/print-jobs/<id>/release`.

### Select Printer — `/print-jobs/[jobId]/printers`

- Title `Select Printer`.
- Loading (credentials, unless mocked, or job): `Loading…`. A job error shows `LoadErrorView`. A missing job shows a notice (`printer`) `Print Job Not Found`.
- It then loads all printers, recent/popular printers and colour printers.
  - The first error among them, in that order, shows `StoPrintErrorView` with `String(error)` as the status message, and pull-to-refresh retries that query.
  - While any is loading: `LoadingView` with `Querying Available Printers…`.
- Grouping (`printers.tsx:115-147`):
  - A colour job (`grayscaleFormatted === 'No'`) is limited to printers whose names are in the colour-printer list.
  - A missing or empty `location` becomes `Unknown Building`.
  - Group key: if the location matches `^[A-Z]+ \d+` (for example `RML 257`), the first word (`RML`); otherwise the whole location.
  - Building groups sort by `localeCompare`.
  - A grayscale job shows sections `Recent` and `Popular` (from the recent-popular API, possibly empty) and then the building groups. A colour job shows only the building groups.
- Rows: disclosure row with title = printer name, detail = location, leading `printer` symbol. Tap → `/print-jobs/<jobId>/release?printer=<printerName>`.
- Refreshable: pull refetches all three queries and waits for all of them.

### Release job — `/print-jobs/[jobId]/release?printer=`

- Title `Release job`.
- Loading (credentials, unless mocked; job; or printer when a printer param is given): `Loading…`.
- A job error shows `LoadErrorView`. A missing job shows `Print Job Not Found`. A printer param with a load error shows `LoadErrorView`. A printer param with no matching printer shows a notice (`printer`) `Printer Not Found`.
- Content: an inset-grouped list.
  - The document name (title semibold, centred, full width).
  - Section `Job Info` with rows `Status`, `Time` (usageTimeFormatted), `Pages`, `Cost`, `Grayscale`, `Paper Size`, and `Printer` (only when the status is `Sent to Printer`).
  - When the job is not complete (status pending, printing or cancelling) **and** a printer was chosen:
    - Section `Printer Info` with `Name` and `Location` (if any).
    - An action section with `Print` (or `Printing…` while releasing) and a destructive `Cancel` (or `Cancelling…`). Both are enabled only while the status is `pending`, meaning `statusFormatted === 'Pending Release'` and no mutation is running.
- Print:
  - Confirmation alert `Print Job Release Confirmation` / `Are you sure you want to print "<doc>" to <printer>?` with buttons `Nope!` (cancel) and `Print`.
  - On confirm, the app finds the held job at that printer whose id starts with the job id and releases it.
  - Success alert: `Job Successfully Released` / `Document "<doc>" is printing at <printer>.` / `OK`.
  - Failure alert: `Error Releasing Job` / `We encountered a problem while trying to release your job to the printer. Please try again or release your job at the printer itself.` / `OK`.
  - If no held job, printer or username is available: alert `An unexpected error occurred` / `We're sorry, but we have lost communication with Papercut. Please try again.` / `OK`.
  - Every `OK` navigates to `/print-jobs`.
- Cancel:
  - Confirmation alert `Print Job Cancellation Confirmation` / `Are you sure you want to cancel printing "<doc>"? This cannot be undone.` with buttons `Keep Job` (cancel style) and `Cancel Job` (destructive).
  - Success: `Job Successfully Cancelled` / `Document "<doc>" has been removed from your print queue.`
  - Failure: `Error Cancelling Job` / `We encountered a problem while trying to cancel your job. Please try again or cancel your job at the printer itself.`
  - Missing held job or username: the general error alert.
  - `OK` returns to `/print-jobs`.

## Data

### Balances (calls St. Olaf directly, not ccc-server)

- Query key `['balances', username]`. Enabled when UI testing or when the username is non-empty. Default staleTime 0 and gcTime 1 day. It is persisted to the React Query disk cache on success by the default rule ([`source/init/tanstack-query.ts:139-146`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts#L139-L146)).
- `getBalances()` ([`source/lib/financials/balances.ts:23-36`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/financials/balances.ts#L23-L36)):
  - Under UI testing it returns the fixture `{flex '$1,234.56', ole '$0.00', print '$12.34', daily '2', weekly '10.5', plan 'Ole Unlimited'}`.
  - Otherwise it first calls `performLogin()`. That loads the Keychain credentials (throwing `NoCredentialsError` if there are none) and sends `POST https://www.stolaf.edu/apps/olecard/checkbalance/authenticate.cfm` with multipart FormData `username`, `password` and `credentials: 'include'`. If the final response URL contains `error=`, it throws `LoginFailedError('Login failed: true')`.
  - It then sends `GET https://www.stolaf.edu/apps/olecard/checkbalance/api.cfm` with cookies.
- Response mapping (`balances.ts:38-61`):
  - `flex`, `ole` and `print` are the `formatted` value of the account named `STO Flex`, `STO Ole Dollars` and `STO Student Printing` (in `data.accounts[]`).
  - `daily`, `weekly` and `plan` come from `data.meals.leftDaily`, `.leftWeekly` and `.plan`; null becomes undefined.
- The credentials query ([`source/lib/login.ts:82-88`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/login.ts#L82-L88)) has key `['credentials','stolaf.edu']`. Its query function reads `getInternetCredentials('stolaf.edu')` and returns it or null. It uses `networkMode: 'always'`, `gcTime: 0` and `staleTime: 0`. Balances selects `.username` from it.
- `LANDING_URL` (`https://www.stolaf.edu/sis/landing-page.cfm`) and `FINANCIALS_URL` are defined but not used ([`source/lib/financials/urls.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/financials/urls.ts)).

### St. Olaf credentials (Keychain)

- `storeCredentials` calls `setInternetCredentials('stolaf.edu', username, password)`. A `false` result throws `NoCredentialsError`.
- `resetCredentials` calls `resetInternetCredentials({server: 'stolaf.edu'})`.
- `invalidateCredentials` invalidates the credentials query (`login.ts:21-51`).
- Writers: only the stoPrint sign-in form. Deleters: the stoPrint sign-out button, and Developer › reset (`refreshApp`, [`source/lib/refresh.ts:14`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/refresh.ts#L14)).

### Course catalog download (ccc-server redirect → stolaf.dev)

- Address: the data-source manifest link with rel `https://frogpond.tech/rel/course-catalog`, id `stolaf`, type `application/vnd.sqlite3`. The bundled href is `courses/catalog.db`, resolved against the API root with `apiUrl()`. The default is `https://stolaf.frogpond.tech/v1/courses/catalog.db` ([`source/database/courses/refresh.ts:22-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/courses/refresh.ts#L22-L26), [`modules/data-sources/bundled.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/bundled.json), [`source/lib/constants.ts:3`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/constants.ts#L3)).
- The manifest itself is `GET <api>/sources`, served by ccc-server as a proxy of `https://stolaf.dev/AAO-React-Native/sources.json` with a 1-day cache ([`ccc-server:source/ccci-stolaf-college/v1/sources.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/sources.ts)). Its query options: key `['data-sources','manifest']`, staleTime 1 day, `networkMode: 'offlineFirst'`, `retry: false`, persisted even after a failure. An unreachable or malformed manifest falls back to the bundled copy ([`modules/data-sources/resolve.ts:16-47`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/resolve.ts#L16-L47)).
- ccc-server `GET /v1/courses/catalog.db` sets Cache-Control to 1 hour and answers `307` to `https://stolaf.dev/course-data/catalog-recent.db`, the nightly course-data-tools file covering every term from five years back ([`ccc-server:source/ccci-stolaf-college/v1/courses.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/courses.ts)).
- Refresh algorithm (`refresh.ts:65-145`). There is only one refresh at a time; concurrent callers share the in-flight promise. The steps:
  1. `stored` = the ETag recorded inside the attached catalog's `aao_download` table (row id 1), when the file exists and is attached.
  2. One `fetch` with `If-None-Match: <stored>, <rejectedEtag>` (only the known ones; no header if neither is known).
  3. If the response ETag equals the last rejected ETag, throw `CatalogRejectedError` (not retried).
  4. A `304` with a stored ETag returns `{changed: false}`. Any other non-OK status throws `The course catalog could not be downloaded (HTTP <status>)`. A 200 whose ETag equals the stored one returns unchanged without writing.
  5. Otherwise the body is written to `<Caches>/course-catalog.next.db` (deleted first if present) and attached as `incoming`.
  6. `checkCatalog` verifies the required tables and columns (`section`, `section_full`, `offering_full`, `name_text`, `title_text`, `notes_text`, `gereq`, `section_gereq`, `instructor`, `section_instructor` with the columns listed in `check.ts:4-51`) and at least one section. A failure records `rejectedEtag` (in memory, per process) and throws `CatalogRejectedError` with the reason, for example `The course catalog has no section.notes_id` or `The course catalog has no sections`.
  7. The FTS index is built in batches of 1000 sections, yielding to the event loop between batches. Then the `section_listing` index is created.
  8. The ETag is stored inside the incoming file, and the file is detached.
  9. Synchronously: detach `catalog`, move the incoming file over `<Caches>/course-catalog.db` (overwrite), and attach it as `catalog`.
  10. Bump the course revision counter. This re-keys every course read.
  11. On any error, report to Sentry, delete the leftover incoming file, and re-attach the old catalog if it is detached and still exists. Then rethrow.
- Query `courseCatalogOptions`: key `['catalog','course-catalog']`, staleTime 1 hour, retried while `failureCount < 3` unless the error is `CatalogRejectedError`, not persisted. Under UI testing it resolves `{etag:'uitest', changed:false}` with no network. Every course screen mounts it, so it refreshes on screen mount when stale and on the standard React Query triggers (reconnect via onlineManager).
- Opening at app start ([`source/database/client.ts:54-99`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/database/client.ts#L54-L99)):
  - The app database `aao.db` is opened. If it will not open, it is deleted and reopened.
  - `pragma foreign_keys = on`.
  - `ensureSchema` with fingerprint `<SCHEMA_VERSION=2>|<device time zone>`.
  - Under UI testing, an in-memory `catalog` schema is filled from `UITEST_COURSES` and indexed.
  - Otherwise, if the catalog file exists, it is attached. A file that won't attach or lacks `course_fts` is detached and deleted, and Sentry is notified.
  - `dropDatabase()` (used by the app reset) also deletes the catalog file.

### Course search index and queries (on device)

- Index `course_fts`: a contentless FTS5 table in the catalog schema, `tokenize = 'unicode61 remove_diacritics 2'`, rowid = `clbid` (`schema.ts`, `search/index.ts:25-46`).
  - Columns and bm25 weights: `dept_num` 10 (`DEPT NUMBER[ SECTION]` with the section as a separate token), `name` 8, `title` 6, `gereqs` 4 (space-joined codes), `instructors` 3 (space-joined).
  - Name, title and instructors are deburred before insertion: NFD with combining marks removed, plus a table for letters such as `ø→o`, `ß→ss`, `Ł→L` ([`source/lib/text.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/text.ts)).
- Query terms (`searchTerms`): lowercase, deburr, split into words (letter runs with optional `'d/'ll/'m/'re/'s/'t/'ve` contraction, digit runs, and ordinals like `4th`), each wrapped as `"word"*`. Terms are joined with ` AND `. With no words there is no match clause.
- Course code shortcut (`queries.ts:28-67`):
  - Regex `^\s*([a-z]{2,5}(?:\/[a-z]{2,5})?)\s*(\d{1,3})\s*([a-z])?\s*$` (case-insensitive). Department and section are uppercased.
  - If at least one section in the catalog matches department and number (and section, if given), the results are exactly those sections, in listing order with no text match.
  - Otherwise the query is searched as text.
- Results statement (`queries.ts:77-156`):
  - `terms` = the chosen Terms, or every term on offer. An empty term list returns nothing.
  - Additional AND clauses for the filters: `spaceAvailable` → `enrolled < enrollment_max` (a NULL max is excluded); `openOnly` → `status = 'O'`; `labOnly` → `type = 'Lab'`; department in (…); level in (…); GEs AND-mode → a section has all chosen codes (count equals the distinct count); OR-mode → any.
  - Order with a text match: `term desc, bm25 asc, clbid`. Without one: `term desc, department, cast(number as integer), section, clbid`.
  - Paging: `limit 200 offset n`. A full page implies there may be another page.
- List row fields: `clbid`, `term`, `department`, `number` (integer), `section`, `status`, `name`, `title`, `notes` (newline-split), `gereqs` (sorted by code) and `instructors` (by position). The last two are joined with U+001F and split back into arrays. Empty lists become undefined (`rows.ts`).
- Detail: `select * from catalog.section_full where clbid=?`, plus GEs (ordered by code), instructors (by position) and offerings (`day,start,end,location` ordered by id).
  - `description` and `notes` are split on `\n`.
  - `credits` null becomes 0. `max` null becomes 0.
  - `pn` = `pass_nopass === 1`.
  - `prerequisites` null becomes false.
  - `spaceAvailable` = max not null and enrolled < max (`rows.ts:105-133`).
- Filter options (`read.ts:174-202`, `queries.ts:186-204`): distinct terms with `year >= now().year() − 4`, newest first; distinct GE codes and departments in those years, alphabetical.
- Read query keys, all `meta.persist: false`:
  - `['course-db','results',revision,query,filters]` (infinite, keeps previous data while re-keying);
  - `['course-db','course',revision,clbid]`;
  - `['course-db','filter-options',revision]` (keeps previous data).
  - Reads first check that a catalog with at least one section is attached. Otherwise they return "no catalog" (`hasCatalog:false`, `null` course, empty options) rather than failing.
  - Read exceptions are reported to Sentry and rethrown.

### Recent searches and filter combos

- Redux slice `courses` ([`source/redux/parts/courses.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/redux/parts/courses.ts)):
  - `updateRecentSearches(q)`: does nothing if `q` matches an existing entry case-insensitively. Otherwise prepends and keeps 3.
  - `updateRecentFilters(filters)`: builds the description from the enabled filters in toolbar order and does nothing if it is empty or already present. Otherwise prepends `{filters: enabledOnly, description}` and keeps 3.
- Description pieces (`format-filter-combo.ts`), joined with `, `:
  - Level → `100/200 Level`.
  - Space → `Space Available`.
  - Status → `Open Courses`.
  - Type → `Labs Only`.
  - Terms → `formatTerms`: sorted, grouped by academic year `YY/YY` with semesters `Abr`(0), `Fall`(1), `Int`(2), `Spr`(3), `Sum1`(4), `Sum2`(5), `Non-Sto`(9), else `Unk`, as in `26/27: Fall/Spr`.
  - GEs and departments → titles joined with `/`.
- `parseTerm` (section headers and term option labels): term code `YYYYS` → `Abroad|Fall|Interim|Spring|Summer Term 1|Summer Term 2|Non-St. Olaf YYYY/YY`, else `Unknown term`. For example, `20261` → `Fall 2026/27`.

### Student Work board (calls Oracle directly, not ccc-server)

- Site: the manifest rel `https://frogpond.tech/rel/jobs`, id `stolaf`, type `application/vnd.oracle.recruiting-ce+json`. The bundled href is `https://fa-ewur-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1`. The href is parsed into origin + siteNumber with `^(https?://[^/]+)/.*/sites/([^/?#]+)/?$`; anything else throws ([`modules/ccc-jobs/urls.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-jobs/urls.ts)).
- Board query `jobPostingsOptions`: key `['jobs','postings']`, staleTime 5 min, persisted by default. Under UI testing it returns the fixture categories.
  1. `GET <origin>/hcmRestApi/resources/latest/recruitingCEJobRequisitions?onlyData=true&expand=categoriesFacet&finder=<enc("findReqs;siteNumber=CX_1,facetsList=CATEGORIES,limit=1")>`. Parse `items[0].categoriesFacet[]` into `{id, name, count}`.
  2. For each category, in parallel, `GET …/recruitingCEJobRequisitions?onlyData=true&expand=requisitionList&finder=<enc("findReqs;siteNumber=CX_1,limit=200,sortBy=POSTING_DATES_DESC,selectedCategoriesFacet=<id>")>`. Map `requisitionList[]` to `{id: Id, title: Title, postedDate: PostedDate, location: PrimaryLocation ?? undefined}`.
  - Responses are validated with zod. `items` must have at least 1 entry. A requisition missing a required field throws.
  - Absolute hrefs use a manual 10 s timeout. A non-2xx response throws `SourceFetchError('Jobs fetch failed: <status>')` ([`modules/data-sources/fetch-source.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/fetch-source.ts)).
- Detail `jobDetailOptions(id)`: key `['jobs','detail',id]`, default staleTime, persisted by default. Under UI testing it returns the fixture detail, or throws `no UI-test fixture for job "<id>"`. Otherwise:
  - `GET …/recruitingCEJobRequisitionDetails?onlyData=true&expand=all&finder=<enc("ById;Id=<id>,siteNumber=CX_1")>`.
  - Map `Id`, `Title`, `Category`, `JobSchedule`, `PrimaryLocation` and `ExternalPostedStartDate` to the detail fields.
  - `url` = `<site href without trailing slash>/job/<id>`.
- Description parsing (`parsers/description.ts`):
  - The `ExternalDescriptionStr` HTML is split into "runs": top-level blocks (divs unwrapped), further split at `<br>` or break-only spans.
  - A run is labelled when its first content is bold (`b`, `strong`, or style `font-weight: 700|800|900|bold`) and the run's first `:` falls inside that bold text.
  - Normalised labels (lowercase, leading roman numeral `I.` stripped):
    - Promoted to fields when the value is non-empty: `department name`→`Department`, `wage range`→`Wage`, `length of position`→`Length`, `contact person/supervisor`→`Contact`, `classification`→`Classification`.
    - Dropped entirely: `job title`, `unit number`, `unit number (5 digits)`, `name and address of employer`.
    - Every other run is converted to Markdown and joined with blank lines into `body`.
- Units map `postingUnitsOptions`: key `['jobs','posting-units']`, staleTime 1 hour. `GET <api>/student-work/units` (manifest rel `student-work-units`). The response is a zod `record<string, string|null>`. Under UI testing it returns the fixture map.
  - The ccc-server handler ([`ccc-server:source/ccci-stolaf-college/v1/student-work.ts:28-37`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/student-work.ts#L28-L37), [`ccc-server:source/student-work/units.ts:18-52`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/student-work/units.ts#L18-L52), [`ccc-server:source/student-work/oracle.ts:24-39`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/student-work/oracle.ts#L24-L39)) caches for 1 hour. It reads the board IDs from Oracle (`findReqs;siteNumber=CX_1,limit=200`), then each posting's detail at concurrency 8, with a memo across requests that re-reads null units and drops postings that left the board.
  - It extracts the unit from the `Unit Number[ (5 digits)]:` label with regex `^(?:\d{2,3}-|\d{5}-)?(\d{5})(?!\d)`, after stripping zero-width characters.
  - Units not listed by any area in `student-work-areas.json`, and null units, become `"other"`. A posting whose detail failed is omitted.
- Areas `studentWorkAreasOptions`: key `['student-work-areas']`, staleTime 5 min. `GET <api>/student-work/areas`, which ccc-server proxies from `https://stolaf.dev/AAO-React-Native/student-work-areas.json` with a 1-day cache.
  - The response is validated: `data[]` with a non-empty `name`, `slug` and `icon`, any `gradient`, and at least 1 `units`. Gradient names are resolved to colours.
  - UI tests get the bundled copy as initial data.
- Wages `studentWagesOptions`: key `['student-wages']`, staleTime 5 min. `GET <api>/student-work/wages`, proxied from `student-wages.json` with a 1-day cache.
  - Validated as `data.{ST,NST,OSA}.{1,2,3}` positive numbers.
  - UI tests get `FIXED_WAGES` = ST 12.00/12.50/13.00, NST 13.50/14.50/15.50, OSA 12.50/13.25/14.00. Current published data has the same values ([`data/student-wages.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/student-wages.yaml)).
- The deprecated ccc-server `GET /v1/jobs` (it returns a "can't be loaded in this version" placeholder) is never called (`no-legacy-jobs-endpoint.test.ts`).
- Derivations:
  - Pay code regex: `\s*\(WS-(ST|NST|OSA)\s*([123])\)+`. Tier 1 is `Entry-level`, 2 is `Experienced`, 3 is `Lead`.
  - Term prefixes:
    - `^AY(?:\s+(?:\d{2}|\d{4})-\d{2})?\s+` and `^\d{4}-\d{2}\s+` → Academic Year;
    - `^(?:F\d{2}|Fall( YY| YYYY)?)\s+` → Fall;
    - `^(?:Sp?\d{2}|Spring…)\s+` → Spring;
    - `^Summer…\s+` → Summer;
    - otherwise `\bAcademic Year\b` anywhere → Academic Year.
  - `displayTitle` removes the matched prefix and the first readable pay code, then trims.
  - Recency is calendar days since `postedDate` (parsed with date-fns `parseISO`, as local time): fewer than 7 is `This Week` (future dates included), fewer than 14 is `Last Week`, otherwise (or unparseable) `Earlier`.
  - "Recent" means fewer than 30 calendar days.
  - "New" means on the board now, given that a previous visit has been saved, but not among the saved seen IDs.
  - Search: every query word (lowercase, apostrophes removed, deburred, split into words) must be a prefix of some word in `displayTitle`.
  - Area membership: a posting belongs to every area whose `units` contains its unit from the map. A posting missing from the map, or mapped to null, belongs to none. Membership exists only when the units are `ready`. Data wins over status: `ready` if there is any data, `unavailable` on an error or a paused fetch with no data, otherwise `loading`.

### stoPrint (calls PaperCut directly, except colour printers)

- Base `https://papercut.stolaf.edu/rpc/api/rest/internal/`. Every request sends headers `Content-Type: application/x-www-form-urlencoded` and `Origin: https://papercut.stolaf.edu` ([`source/lib/stoprint/urls.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/stoprint/urls.ts)).
- Login: `POST webclient/users/<username>/log-in?nocache=<epoch ms>` with form body `password=<base64(password)>`. A JSON `success` that is false throws `LoginFailedError` (empty message).
- Jobs: `GET webclient/users/<username>/jobs/status`, which returns `{jobs: PrintJob[]}`. Key `['printing','jobs','all',username]`, enabled only when the username is non-empty. `jobByIdOptions` shares that key and selects the job whose `String(id)` equals the route param.
- All printers: `GET mobilerelease/api/all-printers?username=`. Key `['printing','printers',username]`. `printerByNameOptions` shares it and selects by `printerName`; it is enabled only when a printer param exists.
- Recent and popular: `GET mobilerelease/api/recent-popular-printers?username=`, which returns `{recentPrinters, popularPrinters}`. Key `['printing','printers','recent',username]`.
- Colour printers: `GET <ccc-server>/printing/color-printers`, which returns `{data: {colorPrinters: string[]}}`. ccc-server proxies `https://stolaf.dev/AAO-React-Native/color-printers.json` with a 1-day cache ([`ccc-server:source/ccci-stolaf-college/v1/printing.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/printing.ts)); the current list is `mfc-rml-4-disco` and `mfc-toh101`. Key `['printing','printers','color']`.
- Held jobs: `GET mobilerelease/api/held-jobs?username=&printerName=printers\<printer>`. Key `['printing','jobs','held',username,printerName]`, enabled when there is a username and a printer.
- Release: `POST mobilerelease/api/held-jobs/release?username=` with form `printerName=printers\<printer>&jobIds[]=<heldJobId>`. `numJobsReleased === 0` throws.
- Cancel: `POST mobilerelease/api/held-jobs/cancel?username=` with form `jobIds[]=<heldJobId>`.
- Mutations use keys `['printing','release',heldId]` and `['printing','cancel',heldId]`. Neither invalidates the jobs query.
- When `isStoprintMocked` (equal to `isUITesting`), every call returns `__mocks__` data. The username becomes `olethelion` when no credentials exist.
  - There are four jobs: `IMG_2259-COLLAGE.jpg` and a zalgo-text name (Pending Release), `test.pdf` (Sent to Printer), and `🖨.pdf` (Canceled).
  - About 76 printers, all named `mfc-*`, mostly with blank locations.
  - Colour printers: `mfc-it`, `mfc-toh101`, `mfc-rns-2nd`.

## Persisted state

| Store / key | Type, default | Written when | Affects |
|---|---|---|---|
| iOS Keychain internet credentials, server `stolaf.edu` | `{username, password}`, absent | stoPrint sign-in succeeds; removed on sign-out and Developer reset | stoPrint gate, all PaperCut calls, Balances login |
| Redux persist `persist:root` (AsyncStorage), `settings.unofficialityAcknowledged` | boolean, `false` | `I Agree` pressed | Balances shows acknowledgement or balances |
| Redux persist `courses.recentSearches` | string[], `[]`, max 3, newest first | Tapping a result while a query is typed | `Recent` list on the landing |
| Redux persist `courses.recentFilters` | `{filters: Filter[], description}[]`, `[]`, max 3 | Tapping a result with filters enabled and no query | `Browse` list; restoring filters on results |
| Redux persist version | 3, with migrations not touching these slices | — | — |
| `<Caches>/course-catalog.db` | SQLite file, absent until the first download | Successful refresh | Everything in course search. Excluded from backups and purgeable by iOS |
| `<Caches>/course-catalog.next.db` | Temporary | During a refresh, deleted on failure or moved on success | — |
| `catalog.aao_download(id=1, etag)` inside the catalog file | text | After indexing a new download | `If-None-Match` on the next refresh |
| `catalog.course_fts`, `catalog.section_listing` inside the catalog file | FTS5 table, index | Built on device per download | Search and listing order |
| `aao.db` `meta.fingerprint` | `2|<tz>` | App start when it differs; a mismatch wipes calendar tables, not the catalog | — |
| In-memory `rejectedEtag` | string or null | A downloaded file fails `checkCatalog` | Skips re-downloading that file this process |
| zustand `student-work-seen-postings` (AsyncStorage, version 1) | `{seenIds: string[] \| null}`, `null` | Leaving Student Work with a non-empty board | New dots, `New since your last visit` count and Posted filter |
| zustand `student-work-area-layout` (version 1) | `{layout: 'grid'\|'list'}`, `'grid'` | Layout menu choice | Area tiles vs rows |
| React Query persisted cache (AsyncStorage, buster `<appVersion>+<build>`) | Successful queries | Throttled writes | Restores the jobs board, job details, units map, areas, wages, manifest, balances, print jobs and printers at the next launch, which supports the "offline with saved data" case. Course reads and the catalog query are excluded (`persist: false`) |
| Legacy `aao:sis:course-data:*` and `aao:courses:recent-*` helpers in [`source/lib/storage.ts:75-121`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/storage.ts#L75-L121) | — | Never called | Dead code |

## Behaviors and edge cases

- Balances tiles treat `$0.00` and `0` as values, not as missing. Only `undefined` shows `N/A`. A loading tile shows `…`.
- A `NoCredentialsError` is hidden. Any other error message, including `Login failed: true`, appears in red under the meal section.
- The Balances acknowledgement is global and permanent until the app data is reset.
- Course schedule times are always shown in the campus zone (`timezone()`, America/Chicago), whatever the device zone. Weekday headings use the device locale (`formatWeekday(...,'long')`). Two meetings on the same day go under one heading.
- Only the first description paragraph appears on the course detail screen.
- A course code typed as `math252a`, `MATH 252 A` or `AS/RE 101` finds only those sections, across every term. A code that matches nothing in the catalog falls back to text search.
- Search ignores accents and treats FTS operators and quotes as literal text. Every word must prefix-match some indexed column.
- Filter options cover only the last five calendar years of `year` (relative to `now()`, which is frozen in UI tests). Searching with no term chosen searches only those terms.
- A section with a null `enrollment_max` never matches `Space Available`, and its detail `spaceAvailable` is false.
- A UI-test catalog has one course: `CSCI 251A` `Hybrid Test Course`, term 20261, GEs `SED`, `WRI`, two instructors, pass/fail, a prerequisites string, notes and a description, meeting Mo/We/Fr 9–10 and Fr 13–15.
- Student Work dates: `PostedDate` is a date-only string parsed as local midnight. The detail's `ExternalPostedStartDate` is an ISO timestamp, formatted as a medium date in the device locale (e.g. `Sep 10, 2026`).
- On the first visit nothing is marked new (seen is `null`). Postings that closed since the last visit are ignored.
- A Posted, Level or Term choice that no posting has stays on offer and gives an empty list. A stale `area` slug is ignored.
- Before the units map loads, areas show no counts and are not dimmed. If the units map fails with nothing saved, a chosen-area list says it couldn't load. If the areas fetch fails with nothing saved, the landing shows no area tiles at all (presets only) and no error (inferred from `NO_AREAS` default, `use-board.ts:42`).
- Print job expiry is computed from a time-of-day string only. An unparseable value gives moment's `Invalid date` (inferred).
- Release only works if the held-jobs list at the chosen printer contains an id starting with the job id. Otherwise the user gets the general "lost communication with Papercut" alert.
- Long or odd document names (combining marks, emoji) appear unmodified. Fixtures include them on purpose.

## Accessibility

- Balances tiles have no combined label. VoiceOver reads the value and the label as separate texts. The values are text-selectable (`balances.tsx:107-110`).
- Disclosure rows are read as one element: title plus detail. A leading image `label` is prefixed (Student Work's `New` dot reads `New, <title>, <detail>`). A badge appends `, <n>` (`rows.tsx:314-335`). At accessibility text sizes the badge moves under the title.
- Area tiles: the accessibility label is `<area>`, or `<area>, no postings | 1 posting | N postings` once counts are known. A dimmed tile is still a button (`gradient-tile.tsx:136-146`).
- Area rows have identifier `student-work-area:<slug>`. The grid is `student-work-area-grid`. The postings list is `student-work-postings`.
- An external destination row (`View on the St. Olaf jobs site`) gets the `isLink` trait and loses `isButton`, and draws `arrow.up.right`.
- DetailRow is read as `<label>, <value>`.
- Toolbar icon buttons: `Share Job`, `Sign out of St. Olaf`, `Layout`.
- Dynamic Type: preset titles allow up to 4 lines, area names up to 5, posting titles up to 2. The area grid shape depends on `fontScale`. Course row title is 1 line and notes 1 line.
- Recent course search items are selectable text; long-press copies.

## Platform and environment differences

- iOS-first. Screens use `@expo/ui/swift-ui` (List, Form, ContentUnavailableView). Search bars live in the bottom toolbar slot (`Stack.Toolbar placement="bottom"`). `shareJob` uses `url` on iOS and `message` elsewhere.
- Dark mode uses system colours. Area tiles invert icon colour scheme and add a shadow in dark mode.
- UI-test launch (`isUITesting`):
  - Balances returns its fixture and the query is enabled without credentials.
  - The course catalog is an in-memory fixture with no download.
  - Jobs, details, units, areas and wages are fixtures or bundled.
  - stoPrint is mocked with username `olethelion`, so the sign-in form is unreachable in UI tests.
  - The clock is frozen at `2026-09-05T12:00:00-05:00`, so filler postings fall into each recency section.
- Chaos runs: `openUrl` opens nothing. `isBlockedUrl` blocks the OleCard authenticate page and every `papercut.stolaf.edu` request ([`source/chaos/blocked.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/blocked.ts)).
- Developer › reset (`refreshApp`) clears AsyncStorage (recents, acknowledgement, seen postings, layout, query cache), deletes the SQLite database and the catalog file, and removes the Keychain credentials.
- The time zone change check runs once per cold start (`aao.db` fingerprint). It does not affect the catalog.
- The native Balances screen is disabled in the Home tiles in every environment.

## Requirements

### Balances and login (SIS-BAL)

- **SIS-BAL-001** [MUST] The Home screen shows exactly one `Balances` tile. Today it opens `https://sis.stolaf.edu/sis/index.cfm` outside the app's own screens (icon `arrow.up.right`), and the native `/balances` tile is disabled. _Verify:_ jest `views.test.ts` "Balances" and "visibleViews". _Source:_ source/features/views.ts:77-93
- **SIS-BAL-002** [MUST] Tapping a `url`-type tile opens it with `openUrl`: in the in-app browser page sheet when the in-app link preference is on, otherwise through iOS. _Verify:_ manual. _Source:_ app/index.tsx:171-172; modules/open-url/open-url.ts:53-65
- **SIS-BAL-003** [MUST] The Balances web tile carries the accessibility hint `Opens in a browser`. _Verify:_ jest `home/__tests__/button.test.tsx`. _Source:_ source/features/home/button.tsx:85
- **SIS-BAL-004** [MUST] `/balances` is titled `Balances`. _Verify:_ manual. _Source:_ app/_layout.tsx:180
- **SIS-BAL-005** [MUST] Until acknowledged, `/balances` shows `Before You Continue`, the intro text, the three terms under `By continuing, you agree that`, the footer, and an `I Agree` button, and no balances. _Verify:_ jest `acknowledgement-screen.test.tsx` "asks for agreement…". _Source:_ app/balances/index.tsx:20-77
- **SIS-BAL-006** [MUST] Pressing `I Agree` permanently stores the acknowledgement (persisted Redux `settings.unofficialityAcknowledged = true`) and shows balances. _Verify:_ jest "records the agreement…". _Source:_ app/balances/index.tsx:73; source/redux/parts/settings.ts:39-41
- **SIS-BAL-007** [MUST] Once acknowledged, `/balances` shows balances with no acknowledgement. _Verify:_ jest "shows balances, and no acknowledgement, once agreed". _Source:_ app/balances/index.tsx:36-38
- **SIS-BAL-008** [MUST] The balances view shows sections `Balances` (tiles `Flex`, `Ole`, `Copy/Print`) and `Meal Plan` (tiles `Daily Meals Left`, `Weekly Meals Left`). Each section has the footer `This data may be outdated or otherwise inaccurate.` _Verify:_ manual / UI-test fixture screenshot. _Source:_ source/features/sis/balances.tsx:61-75
- **SIS-BAL-009** [MUST] A tile shows `…` while loading, `N/A` when the value is absent, and the server string otherwise, including zero amounts. _Verify:_ jest `balance-value.test.ts`. _Source:_ source/features/sis/lib.ts:7-12
- **SIS-BAL-010** [MUST] A `Meal Plan` detail row with the plan name appears only when the plan is non-empty. _Verify:_ jest `uitest-balances.test.ts` (fixture has a plan); manual. _Source:_ balances.tsx:74
- **SIS-BAL-011** [MUST] The balances view hosts the FAQ banner for target `Balances`. Tapping a FAQ opens `/faq?faqId=…`. _Verify:_ manual. _Source:_ balances.tsx:53-59
- **SIS-BAL-012** [MUST] Pull-to-refresh on the balances view refetches balances. _Verify:_ manual. _Source:_ balances.tsx:47-51
- **SIS-BAL-013** [MUST] A balances error other than "no credentials" shows its message in red below the meal section. A missing-credentials error shows nothing. _Verify:_ manual. _Source:_ balances.tsx:78-82
- **SIS-BAL-014** [MUST] With no stored credentials (outside UI tests) the balances request is not made, and every tile shows `N/A`. _Verify:_ manual. _Source:_ source/lib/financials/balances.ts:14-21
- **SIS-BAL-015** [MUST] Fetching balances first POSTs `username` and `password` (multipart, with cookies) to `https://www.stolaf.edu/apps/olecard/checkbalance/authenticate.cfm`. It treats a final URL containing `error=` as a login failure, then GETs `https://www.stolaf.edu/apps/olecard/checkbalance/api.cfm` with cookies. _Verify:_ manual / network trace. _Source:_ source/lib/login.ts:53-80; balances.ts:23-36
- **SIS-BAL-016** [MUST] Flex, Ole and Copy/Print are the `formatted` values of the accounts `STO Flex`, `STO Ole Dollars` and `STO Student Printing`. Daily, weekly and plan come from `meals.leftDaily`, `leftWeekly` and `plan`. _Verify:_ none (unit test missing). _Source:_ balances.ts:38-61
- **SIS-BAL-017** [DEV] Under UI testing, balances are the fixture `$1,234.56`, `$0.00`, `$12.34`, `2`, `10.5`, `Ole Unlimited`, with no network and no credentials. _Verify:_ jest `uitest-balances.test.ts`. _Source:_ source/lib/financials/__fixtures__/balances.ts
- **SIS-BAL-018** [MUST] St. Olaf credentials are stored as one Keychain internet-credential under server `stolaf.edu`, and read through a query that is never stale and is dropped as soon as no screen uses it. _Verify:_ manual. _Source:_ source/lib/login.ts:15-51, 82-88
- **SIS-BAL-019** [MUST] A Keychain save that returns `false` is reported as a failure. _Verify:_ none. _Source:_ login.ts:37-47
- **SIS-BAL-020** [MUST] Developer reset deletes the `stolaf.edu` Keychain credentials. _Verify:_ manual. _Source:_ source/lib/refresh.ts:14
- **SIS-BAL-021** [DEV] Chaos runs never load the OleCard authenticate page or any `papercut.stolaf.edu` URL. _Verify:_ jest `chaos/__tests__/blocked.test.ts`. _Source:_ source/chaos/blocked.ts:18-26

### Course Catalog (SIS-CRS)

- **SIS-CRS-001** [MUST] The `Course Catalog` Home tile (`graduationcap.fill`) opens `/course-search`, titled `Course Catalog`. _Verify:_ UI `ModuleCourseCatalogTests.testSearchingOpensACourseDetail` (navigate). _Source:_ source/features/views.ts:172-178; app/course-search/index.tsx:118
- **SIS-CRS-002** [MUST] While the first catalog download runs and no terms are known, the landing shows `Loading Course Data…`. _Verify:_ jest `build-filters.test.ts` "waits while the catalog is downloading". _Source:_ app/course-search/index.tsx:55-57; build-filters.ts:13-15
- **SIS-CRS-003** [MUST] A download paused for lack of a connection does not keep the landing on its spinner. _Verify:_ jest `build-filters.test.ts` "does not wait on a download that is paused…". _Source:_ build-filters.ts:13-14
- **SIS-CRS-004** [MUST] With no terms and a failed catalog download, the landing shows `Couldn’t Load` with the error and `Try Again`, which refetches the catalog. _Verify:_ manual. _Source:_ app/course-search/index.tsx:59-61
- **SIS-CRS-005** [MUST] The landing shows a `Recent` list of recent searches and a `Browse` list of recent filter combinations, with the empty-state copy quoted under Screens. _Verify:_ UI `checkRecentSectionExists`; manual for the empty copy. _Source:_ app/course-search/index.tsx:78-96
- **SIS-CRS-006** [MUST] Typing 2 or more characters and pausing 1500 ms opens results with that query. Fewer than 2 characters never navigates. Leaving the screen cancels a pending navigation. _Verify:_ UI test (search). _Source:_ app/course-search/index.tsx:14-48
- **SIS-CRS-007** [MUST] Tapping a recent search opens results pre-filled with it. Tapping a recent filter combo opens results with those filters enabled. _Verify:_ manual. _Source:_ index.tsx:27-35,82-94; results/index.tsx:37-56
- **SIS-CRS-008** [MUST] The results search bar has placeholder `Search for a course` and applies typing after a 500 ms debounce. _Verify:_ manual. _Source:_ results/index.tsx:63,171
- **SIS-CRS-009** [MUST] Results are grouped into sections by term, newest term first. Section headers use `parseTerm` (e.g. `Fall 2026/27`). _Verify:_ jest `queries.test.ts` "puts the newest term first"; `read-hooks.test.tsx` "groups the rows by term". _Source:_ results/index.tsx:186; rows.ts:92-102
- **SIS-CRS-010** [MUST] `parseTerm` maps the final digit 0,1,2,3,4,5,9 to `Abroad`, `Fall`, `Interim`, `Spring`, `Summer Term 1`, `Summer Term 2`, `Non-St. Olaf` plus `YYYY/YY`, and anything else to `Unknown term`. _Verify:_ none (no direct test). _Source:_ source/lib/course-search/parse-term.ts
- **SIS-CRS-011** [MUST] A result row shows the name (1 line), bold `DEPT NUM[SECTION]`, `(GE, GE)` when present, instructors, and italic one-line notes when present. _Verify:_ UI `openResult` (label contains name); manual. _Source:_ source/features/sis/course-search/row.tsx
- **SIS-CRS-012** [MUST] Notes are shown joined with single spaces, with whitespace runs collapsed and the ends trimmed. _Verify:_ jest `format-course-notes.test.ts`. _Source:_ format-course-notes.ts
- **SIS-CRS-013** [MUST] The empty results message is `No Matches` (any filter on), `No Results` (query typed), or `Search for a Course` with the example text (neither), with exact copy as under Screens. _Verify:_ manual. _Source:_ results/index.tsx:137-160
- **SIS-CRS-014** [MUST] Results states follow `courseListState`: a stored catalog always shows results, even if the refresh failed. Otherwise an error shows `Couldn’t Load`, paused-offline shows `Offline` with the exact offline text and `Try Again`, and pending shows `Loading Course Data…`. _Verify:_ jest `list-state.test.ts` courseListState. _Source:_ list-state.ts:9-21; results/index.tsx:104-126
- **SIS-CRS-015** [MUST] The filter toolbar offers, in order: `Space Available`, `Terms` (labelled terms), `GEs` (AND), `Department`, `Level` (100/200/300), `Open Courses`, `Lab Only`. All start off. _Verify:_ manual. _Source:_ build-filters.ts:24-125
- **SIS-CRS-016** [MUST] Filter options list terms from the last five years (`year >= now.year − 4`) newest first, and the GE codes and departments taught in them, alphabetically. _Verify:_ jest `queries.test.ts` "offers recent terms newest first…". _Source:_ read.ts:174-202; queries.ts:186-204
- **SIS-CRS-017** [MUST] With no term chosen, results include every offered term. With terms chosen, only those terms. An empty term set returns nothing. _Verify:_ jest `filters.test.ts`; `queries.test.ts` "limits to the chosen terms", "finds nothing in no terms". _Source:_ filters.ts:28-42; queries.ts:84-88
- **SIS-CRS-018** [MUST] The `Space Available` filter keeps only sections with `enrolled < enrollment_max`, and excludes a null max. _Verify:_ jest `queries.test.ts` "keeps only courses with a known seat free". _Source:_ queries.ts:106
- **SIS-CRS-019** [MUST] `Open Courses` keeps `status = 'O'`, `Lab Only` keeps `type = 'Lab'`, and Department and Level keep any chosen value. _Verify:_ jest `queries.test.ts` filters block. _Source:_ queries.ts:107-116
- **SIS-CRS-020** [MUST] The GE filter in AND mode requires every chosen GE. In OR mode it requires any of them. _Verify:_ jest `queries.test.ts` "keeps courses with every/any chosen GE". _Source:_ queries.ts:117-127
- **SIS-CRS-021** [MUST] A text search requires every query word to prefix-match a word in dept-number, name, title, GEs or instructors. It ignores case and diacritics and treats FTS operators and quotes as literal text. _Verify:_ jest `queries.test.ts` "matches every word as a prefix…", "finds accented…"; `search/index.test.ts`. _Source:_ search/index.ts:43-55; index-build.ts:57-68
- **SIS-CRS-022** [MUST] Text results are ranked within each term by bm25 with weights dept_num 10, name 8, title 6, gereqs 4, instructors 3, with ties broken by clbid. _Verify:_ jest `queries.test.ts` "ranks a course-code match above an instructor match"; `search/index.test.ts` "ranks a match in a heavier column first". _Source:_ schema.ts:11-20; queries.ts:134-138
- **SIS-CRS-023** [MUST] With no query words, results list by term desc, department, numeric number, section, clbid. _Verify:_ jest `queries.test.ts` "lists every course by department and number…". _Source:_ queries.ts:134-138
- **SIS-CRS-024** [MUST] A query that reads as a course code (`^[a-z]{2,5}(/[a-z]{2,5})?\s*\d{1,3}\s*[a-z]?$`, spaces optional) and names a course in the catalog returns only that course's sections (or the named section) across all terms, with toolbar filters still applied. Otherwise it is searched as text. _Verify:_ jest `queries.test.ts` parseCourseCode and resultsStatement blocks. _Source:_ queries.ts:28-67
- **SIS-CRS-025** [MUST] Results load in pages of 200 rows. Reaching the end of the list loads the next page. Pages never overlap. _Verify:_ jest `queries.test.ts` pages; `read-hooks.test.tsx` "reads a page at a time…". _Source:_ read.ts:74-137
- **SIS-CRS-026** [MUST] Tapping a result with a typed query records the query in recent searches. With no query and at least one enabled filter, it records the filter combination. Then it opens the course detail. _Verify:_ manual. _Source:_ results/index.tsx:79-94
- **SIS-CRS-027** [MUST] Recent searches hold at most 3 entries, newest first, ignoring a case-insensitive duplicate. _Verify:_ none. _Source:_ source/redux/parts/courses.ts:44-52
- **SIS-CRS-028** [MUST] Recent filter combos hold at most 3, newest first, ignoring a combo with an empty or duplicate description. _Verify:_ none. _Source:_ courses.ts:27-43
- **SIS-CRS-029** [MUST] A filter combo description joins the enabled filters in toolbar order with `, `, as `Space Available`, `YY/YY: Fall/Spr` (by `formatTerms`), GEs `A/B`, depts `A/B`, `100/200 Level`, `Open Courses`, `Labs Only`. _Verify:_ none. _Source:_ format-filter-combo.ts; format-terms.ts
- **SIS-CRS-030** [MUST] Recent searches and filter combos persist across launches (Redux persist). _Verify:_ manual. _Source:_ source/redux/store.ts:22-36
- **SIS-CRS-031** [MUST] The course detail title is the course name, and stays empty until the course has been read. _Verify:_ manual. _Source:_ course.tsx:165-167
- **SIS-CRS-032** [MUST] The detail header shows the title (or else the name), `DEPT NUM[SECTION]`, and an `Open` (green) or `Closed` (salmon) badge, where Open means `status === 'O'`. _Verify:_ manual. _Source:_ course.tsx:120-141
- **SIS-CRS-033** [MUST] The `Information` section shows `Instructor`/`Instructors` (when present), `Type`, `GEs` (when present), `Pass/Fail: Yes` (when pass/no-pass), `Prerequisites` (the text, or `None`), and `Credits` (when non-zero). _Verify:_ UI `openResult` waits for `Prerequisites`; jest `uitest-courses.test.ts`. _Source:_ course.tsx:33-49
- **SIS-CRS-034** [MUST] The `Schedule` section groups meetings by day in first-appearance order. Each day has a full weekday label (raw value if unparseable) and `start – end (location)` lines. _Verify:_ jest `course-schedule.test.ts`. _Source:_ course-schedule.ts; course.tsx:51-85
- **SIS-CRS-035** [MUST] Meeting times are formatted in the campus zone, not the device zone, following the device locale's 12/24-hour convention. A 12-hour locale omits `:00` (e.g. `1:05 PM – 2 PM`). _Verify:_ jest `course-schedule.test.ts` "shows meeting times in the campus zone…", "formats the range in the locale". _Source:_ course-schedule.ts:36-58
- **SIS-CRS-036** [MUST] `Notes` and `Description` sections appear only when present, as selectable text. Description shows only its first paragraph. _Verify:_ manual. _Source:_ course.tsx:87-109
- **SIS-CRS-037** [MUST] Detail states: course → content; read threw → `The course could not be read.` with Try Again; reading → spinner; offline with no catalog → `Offline` notice; catalog pending → spinner; catalog error → `Couldn’t Load`; else → `Course Not Found`. _Verify:_ jest `list-state.test.ts` courseDetailState. _Source:_ list-state.ts:33-48; course.tsx:169-217
- **SIS-CRS-038** [MUST] The catalog address comes from the manifest (`course-catalog` rel, `application/vnd.sqlite3`), falling back to the bundled `courses/catalog.db`, resolved against the configured API root. _Verify:_ jest `refresh.test.ts` "fetches the catalog from the manifest's address…". _Source:_ refresh.ts:22-26
- **SIS-CRS-039** [MUST] The app sends `If-None-Match` with the stored ETag and any rejected ETag. It downloads nothing when the server answers 304 or returns the stored ETag. _Verify:_ jest `refresh.test.ts` "downloads nothing when the ETag is unchanged", "asks the server only for a file newer…", "downloads nothing new from a server that ignores If-None-Match". _Source:_ refresh.ts:83-99
- **SIS-CRS-040** [MUST] A new download is validated (required tables, columns and at least one section) and fully indexed before it replaces the current catalog. The swap is a single move. _Verify:_ jest `refresh.test.ts` "checks and indexes the new file before swapping it in", "replaces the old file in a single move"; `check.test.ts`. _Source:_ refresh.ts:101-130; check.ts
- **SIS-CRS-041** [MUST] A download that fails its check, fails to open, or fails to record its ETag leaves the old catalog in place and searchable. _Verify:_ jest `refresh.test.ts` "keeps the old catalog when…" (3 tests), "keeps the swapped-in catalog when attaching it fails". _Source:_ refresh.ts:131-141
- **SIS-CRS-042** [MUST] A file that failed its check is not downloaded again in the same process. A newly published file is tried. A failed index build is retried. _Verify:_ jest `refresh.test.ts` "does not download a file it has already rejected", "tries a newly published file…", "tries the same file again after its index build fails". _Source:_ refresh.ts:52-53, 90-92, 110-115
- **SIS-CRS-043** [MUST] A failed refresh is retried up to 3 times, except a rejected file, which is never retried. _Verify:_ jest `refresh.test.ts` shouldRetryCatalog. _Source:_ refresh.ts:43-45
- **SIS-CRS-044** [MUST] Only one refresh runs at a time. Concurrent callers share it. _Verify:_ jest "runs one refresh at a time". _Source:_ refresh.ts:65-70
- **SIS-CRS-045** [SHOULD] Indexing yields to the app between batches of 1000 sections, so the UI stays responsive during a refresh. _Verify:_ jest "lets the app run between index batches"; `index-build.test.ts`. _Source:_ index-build.ts:35-79
- **SIS-CRS-046** [MUST] The catalog is checked for a refresh at most hourly (staleTime 1 h) when a course screen is shown. The catalog query is not persisted to the query cache. _Verify:_ manual. _Source:_ read.ts:42-49
- **SIS-CRS-047** [MUST] After a new catalog is swapped in, every open results, detail and filter-option read refreshes once. _Verify:_ jest `read-hooks.test.tsx` (revision keys). _Source:_ revision.ts; read.ts:101,148,182
- **SIS-CRS-048** [MUST] The catalog file lives in Caches as `course-catalog.db`, with the ETag stored inside it. A file that will not open or lacks its index is deleted at launch and downloaded again. _Verify:_ jest `client.test.ts` "discards a catalog file it cannot search"; `index-build.test.ts` "the stored ETag…". _Source:_ catalog-file.ts; client.ts:80-99
- **SIS-CRS-049** [MUST] App reset deletes the database and the catalog file without throwing. _Verify:_ jest `client.test.ts` dropDatabase block. _Source:_ client.ts:131-151
- **SIS-CRS-050** [MUST] Course reads with no attached catalog report "no catalog" (empty results, null course, empty options) rather than an error. A course missing from the catalog reads as not found. _Verify:_ jest `read-hooks.test.tsx` "says there is no catalog…", "a course not in the catalog reads as null…". _Source:_ read.ts:59-67,104,151,185
- **SIS-CRS-051** [MUST] A read that throws is reported (Sentry) and shown as failed. `Try Again` re-runs it. _Verify:_ jest `read-hooks.test.tsx` "reports a read that throws as failed", "retrying a failed read". _Source:_ read.ts:103,135,169
- **SIS-CRS-052** [MUST] Results are not read until the filter options are known. _Verify:_ jest `read-hooks.test.tsx` "does not read results while told to wait". _Source:_ results/index.tsx:66-70
- **SIS-CRS-053** [DEV] Under UI testing the catalog is an in-memory fixture holding one course, `Hybrid Test Course` (CSCI 251A), with no download. Searching it and opening it reaches a detail screen with `Prerequisites`. _Verify:_ UI `testSearchingOpensACourseDetail`; jest `uitest-courses.test.ts`. _Source:_ client.ts:81-86; read.ts:45; __fixtures__/courses.ts
- **SIS-CRS-054** [MUST] ccc-server `GET /v1/courses/catalog.db` responds `307` to `https://stolaf.dev/course-data/catalog-recent.db` with a 1-hour cache, forwarding conditional headers. _Verify:_ ccc-server manual. _Source:_ ccc-server:source/ccci-stolaf-college/v1/courses.ts:17-21

### Student Work (SIS-JOB)

- **SIS-JOB-001** [MUST] The `Student Work` Home tile (`briefcase.fill`) opens `/student-work`, titled `Student Work`. _Verify:_ UI `testJobDescriptionOpensOnItsOwnScreen` (navigate). _Source:_ views.ts:179-185; app/student-work/index.tsx:57
- **SIS-JOB-002** [MUST] Opening the landing always refetches the job board, even if fresh. Lists opened from it reuse the board for 5 minutes. _Verify:_ jest `use-board.test.tsx` "refetches a fresh board only when asked to on mount"; `query.test.ts` "keeps the board fresh for five minutes". _Source:_ use-board.ts:38-41; modules/ccc-jobs/query.ts:38-42
- **SIS-JOB-003** [MUST] The landing shows the areas (tiles or rows, per the Layout menu), then the five presets in order: `New since your last visit`, `Recent postings`, `Entry-level jobs`, `Summer jobs`, `All job postings`. _Verify:_ UI test (layout + All job postings); manual for order. _Source:_ presets.ts:19-25; index.tsx:128-149
- **SIS-JOB-004** [MUST] The Layout menu (`⋯`, label `Layout`) switches areas between `Grid` and `List`. The choice persists, defaulting to Grid. _Verify:_ UI `chooseLayout`/`verifyAreaRowsShown`/`verifyAreaTilesShown`; jest `area-section.test.tsx`. _Source:_ layout-menu.tsx; store.ts:36
- **SIS-JOB-005** [MUST] In grid layout, area tiles show a count badge only above zero, dim empty areas, remain tappable when dimmed, and lay out three per row at phone width. _Verify:_ jest `area-section.test.tsx` "lays the grid out three a row"; manual. _Source:_ area-section.tsx:50-87; gradient-tile.tsx:133-146
- **SIS-JOB-006** [MUST] In list layout each area row has identifier `student-work-area:<slug>`, the area icon on its gradient, and a count badge when above zero. _Verify:_ UI `verifyAreaRowsShown`. _Source:_ area-section.tsx:91-107
- **SIS-JOB-007** [MUST] Tapping an area opens `/student-work/postings?area=<slug>` filtered to that area. _Verify:_ jest `prefill.test.ts` "prefills an area by its slug"; manual. _Source:_ index.tsx:132-134; prefill.ts:35-38
- **SIS-JOB-008** [MUST] Each preset opens `/student-work/postings` with its filter prefilled (`posted=new|recent`, `level=entry`, `term=summer`, or none). An unknown param value leaves that filter unset. _Verify:_ jest `prefill.test.ts`. _Source:_ prefill.ts
- **SIS-JOB-009** [MUST] Preset badges count, from the board alone: new postings; postings from the last 30 calendar days; tier-1 pay code; Summer term; all. _Verify:_ jest `presets.test.ts`. _Source:_ presets.ts:28-56
- **SIS-JOB-010** [MUST] Typing in the landing search (200 ms debounce) replaces the landing with the whole board's matching postings and hides the Layout menu. Clearing it restores the landing. _Verify:_ manual. _Source:_ index.tsx:32-74
- **SIS-JOB-011** [MUST] Landing and list states: with postings → content; error with nothing saved → `Couldn’t Load` + `Try Again`; offline with nothing saved → `Offline` / `Student Work needs a connection to load the job board the first time.` + `Try Again`; pending → spinner. _Verify:_ manual. _Source:_ index.tsx:76-114; postings-list.tsx:120-153
- **SIS-JOB-012** [MUST] Pull-to-refresh on the landing and the postings list refetches both the board and the units map. _Verify:_ jest `use-board.test.tsx` "refresh refetches the units map". _Source:_ use-board.ts:83-87
- **SIS-JOB-013** [MUST] Leaving Student Work saves the current board's posting IDs as seen. An empty board is never saved. _Verify:_ jest `store.test.ts`. _Source:_ index.tsx:41-46; store.ts:15-32
- **SIS-JOB-014** [MUST] A posting is "new" when a previous visit was saved and that visit did not include it. Nothing is new on the very first visit. _Verify:_ jest `new-postings.test.ts`. _Source:_ new-postings.ts
- **SIS-JOB-015** [MUST] The postings screen is titled `Job Postings` whatever it was opened with. _Verify:_ UI `openAllPostings` (postingsTitle). _Source:_ app/student-work/postings.tsx:10-31
- **SIS-JOB-016** [MUST] The postings list groups postings into `This Week` (<7 days, future included), `Last Week` (<14), and `Earlier` (older or undatable), in that order, newest first within each, dropping empty sections. _Verify:_ jest `recency.test.ts`; `filters.test.ts` "orders the sections…". _Source:_ recency.ts; filters.ts:188-211
- **SIS-JOB-017** [MUST] Each posting row shows a blue `New` dot (spoken `New`) when new, else an invisible dot. The title is the display title (2 lines). The detail is `[term ·] [$X.XX/hr ·] Posted <medium date>`. _Verify:_ jest `wage.test.ts` jobRowDetail. _Source:_ postings-list.tsx:40-75; lib.ts:56-71
- **SIS-JOB-018** [MUST] The display title strips a leading term prefix (AY, `YYYY-YY`, F26, Fall/Spring/Summer with optional year, Sp27/S27) and a readable `(WS-ST|NST|OSA n)` pay code. An unreadable code stays. _Verify:_ jest `posting.test.ts` displayTitle. _Source:_ posting.ts:14-60
- **SIS-JOB-019** [MUST] Level comes from the pay code tier (1 `Entry-level`, 2 `Experienced`, 3 `Lead`). Term comes from the title prefix, or `Academic Year` anywhere in it. Otherwise each is `Not stated`. _Verify:_ jest `posting.test.ts` jobCode/jobTerm; `filters.test.ts`. _Source:_ posting.ts; filters.ts:59-70
- **SIS-JOB-020** [MUST] The wage shown is the published hourly rate for the code's structure and tier, formatted `$12.00/hr`. It is omitted until wages load. _Verify:_ jest `wage.test.ts`. _Source:_ lib.ts:45-51
- **SIS-JOB-021** [MUST] The filter bar offers `Area` (as a sheet), `Posted`, `Level`, `Term`, in that order, each offering only values some posting has plus any already chosen. It is hidden when the board is empty. _Verify:_ jest `filters.test.ts` buildJobFilters and "the Area and Posted filters". _Source:_ filters.ts:84-145; postings-list.tsx:166-183
- **SIS-JOB-022** [MUST] Posted allows one choice at a time: choosing another replaces it, and unticking clears it. _Verify:_ jest `filters.test.ts` choosePosted. _Source:_ filters.ts:156-159
- **SIS-JOB-023** [MUST] Within each filter, choices are OR-ed. Across filters they are AND-ed. The search applies within the filtered postings. _Verify:_ jest `filters.test.ts` "requires a posting to match both filters", "searches within the filtered postings". _Source:_ filters.ts:188-201
- **SIS-JOB-024** [MUST] Search requires every query word, in any order, to prefix some word of the visible title. It ignores case, apostrophes and accents, and never matches the hidden term prefix or pay code. _Verify:_ jest `filters.test.ts` search tests. _Source:_ filters.ts:163-181
- **SIS-JOB-025** [MUST] Area options include every area once units load (empty ones too). Area choices are held by slug, so a renamed area stays selected. _Verify:_ jest `filters.test.ts` "offer every area once the units have loaded…", "still selects an area the live file has renamed". _Source:_ filters.ts:120-134, 148-152
- **SIS-JOB-026** [MUST] A posting belongs to every area whose units list its unit. Null or unknown units belong to none. _Verify:_ jest `areas.test.ts` areaMembership; `use-board.test.tsx`. _Source:_ areas.ts:43-61; use-board.ts:58-64
- **SIS-JOB-027** [MUST] With an area chosen, the list shows a spinner while units load. If units are unavailable, it shows `Couldn’t load this area’s postings.` / `Pull down to try again.`. With no area chosen it never waits on units. _Verify:_ jest `areas.test.ts` chosenAreaState; `units.test.ts`. _Source:_ postings-list.tsx:197-206; units.ts
- **SIS-JOB-028** [MUST] An empty list shows `No matching jobs.` / `Try a different search or filter.` when narrowed, else `There are no open job postings.` _Verify:_ manual. _Source:_ postings-list.tsx:207-212
- **SIS-JOB-029** [SHOULD] The list scrolls back to the top whenever the set of shown postings changes, and stays put when a change doesn't alter it. _Verify:_ manual (fixture fillers exist for this). _Source:_ postings-list.tsx:110-113,191-194
- **SIS-JOB-030** [MUST] Tapping a posting opens `/student-work/job?jobId=<id>`. _Verify:_ UI `openJobPosting`. _Source:_ postings-list.tsx:115-118
- **SIS-JOB-031** [MUST] The job detail shows title `Loading…` while loading, `Error` with `Couldn’t Load` on error, and `Unknown Job` / `Job Posting Not Found` when missing. Otherwise the title is the display title. _Verify:_ manual; jest `query.test.ts` "a posting missing from the fixture is an error". _Source:_ app/student-work/job/index.tsx:86-127
- **SIS-JOB-032** [MUST] The detail shows the title, then `Category`, `Schedule`, `Location`, `Posted` (medium date) when present. A `Details` section follows when non-empty. _Verify:_ UI `openJobPosting` (wrapping-field fixture); manual. _Source:_ job/index.tsx:36-63
- **SIS-JOB-033** [MUST] Details rows start with `Wage`: the listing's own value, else the pay-code wage. Then `Level` and `Term` from the title, then the other parsed fields in description order. _Verify:_ jest `detail-fields.test.ts`. _Source:_ lib.ts:92-110
- **SIS-JOB-034** [MUST] A `Description` row appears when the body is non-empty and opens `/student-work/job/description`. That screen is titled `Description` and renders the body as Markdown. Missing data there shows `No Description`. _Verify:_ UI `openJobDescription`, `checkJobDescriptionShown`. _Source:_ job/index.tsx:63-72; job/description.tsx
- **SIS-JOB-035** [MUST] `View on the St. Olaf jobs site` opens `<site>/job/<id>` outside the app and is marked as a link. _Verify:_ jest `urls.test.ts` "the job page url is the public posting". _Source:_ job/index.tsx:74-79; urls.ts:73-75
- **SIS-JOB-036** [MUST] The `Share Job` toolbar button shares the posting URL with the iOS share sheet. _Verify:_ jest `share-job.test.ts`. _Source:_ lib.ts:73-83; job/index.tsx:119-125
- **SIS-JOB-037** [MUST] The board is read directly from Oracle Candidate Experience: one categories-facet request, then one requisitions request per category (limit 200, sorted by posting date desc). _Verify:_ jest `urls.test.ts`; `requisitions.test.ts`. _Source:_ modules/ccc-jobs/query.ts:38-66; urls.ts
- **SIS-JOB-038** [MUST] The Oracle site comes from the manifest's `jobs` rel. A malformed site href is an error. _Verify:_ jest `urls.test.ts` parseSiteHref. _Source:_ modules/ccc-jobs/query.ts:33-36; modules/ccc-jobs/urls.ts:10-22
- **SIS-JOB-039** [MUST] Description parsing promotes `Department name`, `Wage range`, `Length of position`, `Contact person/supervisor` and `Classification` (with non-empty values) to fields. It drops `Job title`, `Unit number`, and `Name and address of employer`. It keeps everything else in the Markdown body, and handles numbered headings and `<br>`-separated labels. _Verify:_ jest `description.test.ts`. _Source:_ parsers/description.ts
- **SIS-JOB-040** [MUST] Postings are sorted into areas using ccc-server `/student-work/units` (fresh for 1 hour). Unlisted and null units are reported as `other`, which the `Other` area collects. _Verify:_ jest `use-board.test.tsx`; ccc-server `areas.test.ts`/`units.test.ts`. _Source:_ query.ts:144-156; ccc-server:source/ccci-stolaf-college/v1/student-work.ts:28-37
- **SIS-JOB-041** [MUST] Areas and wages come from ccc-server (`/student-work/areas`, `/student-work/wages`, fresh for 5 minutes) and are validated. A malformed file is rejected, keeping what was already loaded. _Verify:_ jest `areas-query.test.ts`, `wages-query.test.ts`, `wages-data.test.ts`, `areas-data.test.ts`. _Source:_ areas-query.ts; wages-query.ts; wages.ts
- **SIS-JOB-042** [MUST] The app never calls ccc-server's legacy `/v1/jobs`. _Verify:_ jest `no-legacy-jobs-endpoint.test.ts`. _Source:_ (absence)
- **SIS-JOB-043** [MUST] A previously loaded board, units map, areas and wages are restored from the persisted query cache at launch, so Student Work works offline after a first load. _Verify:_ manual. _Source:_ source/init/tanstack-query.ts:115-147
- **SIS-JOB-044** [DEV] Under UI testing, the board is the fixture: three named postings plus 20 filler `(WS-ST2)` postings dated against frozen 2026-09-05, with fixture units, bundled areas and fixed wages, and no network. _Verify:_ jest `query.test.ts` "under UI testing"; `wages-query-uitest.test.ts`. _Source:_ modules/ccc-jobs/fixtures/uitest-postings.ts

### stoPrint (SIS-PRT)

- **SIS-PRT-001** [MUST] The `stoPrint` Home tile (`printer.fill`) opens `/print-jobs`, titled `Print Jobs`. _Verify:_ UI `testAPendingJobReleasesThroughThePrinterList` (navigate). _Source:_ views.ts:165-171; app/print-jobs/index.tsx:148
- **SIS-PRT-002** [MUST] Without stored credentials, Print Jobs shows the `St. Olaf Login` form. While credentials are being read it shows `Loading…`. With credentials it shows jobs. _Verify:_ jest `print-jobs-gate.test.ts`. _Source:_ source/features/stoprint/lib.ts:37-52
- **SIS-PRT-003** [MUST] The login form has a `username` field (no autocorrect or autocapitalisation, Next moves to password) and a `password` secure field (Done submits). The `Sign in to St. Olaf` button is disabled until both fields are filled and while signing in. _Verify:_ manual. _Source:_ login-form.tsx:53,64-96
- **SIS-PRT-004** [MUST] Sign-in POSTs the base64 password to PaperCut `webclient/users/<username>/log-in?nocache=<ms>`. Only on `success: true` does it save the credentials to the Keychain and show jobs. _Verify:_ manual. _Source:_ source/lib/stoprint/api.ts:28-54; login-form.tsx:41-51
- **SIS-PRT-005** [MUST] A failed sign-in shows red text with the error, or `Sign in failed. Check your username and password.` when the error has no message. A Keychain failure shows `Signed in, but could not save your login to the keychain. Try again.` While pending, the button reads `Signing in to St. Olaf` and the fields are disabled. _Verify:_ manual. _Source:_ login-form.tsx:41-53,92-104
- **SIS-PRT-006** [MUST] When signed in, a `Sign out of St. Olaf` toolbar button deletes the stored credentials and returns to the login form. _Verify:_ manual. _Source:_ index.tsx:138-157
- **SIS-PRT-007** [MUST] Jobs are fetched from PaperCut `webclient/users/<username>/jobs/status` and grouped by `statusFormatted` (empty becomes `Other`), with `Pending Release` first. _Verify:_ UI `verifyJobsListed`. _Source:_ index.tsx:96-102; api.ts:59-67
- **SIS-PRT-008** [MUST] Each job row shows the document name and `Expires <relative> • <cost> • <n> page|pages`. The expiry is the next occurrence (today or tomorrow) of the job's `h:mm:ss A` time in the campus zone, refreshed every minute. _Verify:_ none (getTimeRemaining untested). _Source:_ index.tsx:26,119; lib.ts:3-24
- **SIS-PRT-009** [MUST] Pull-to-refresh on the job list refetches jobs. _Verify:_ manual. _Source:_ index.tsx:106-112
- **SIS-PRT-010** [MUST] With zero jobs the screen shows `Nothing to Print!` with `Need help getting started?` and `You can print from a computer, or by using the Print option in the Share Sheet.`, plus a `Learn how to use stoPrint` button opening `https://wp.stolaf.edu/it/stoprint/`. _Verify:_ manual. _Source:_ index.tsx:80-93; notice.tsx
- **SIS-PRT-011** [MUST] A job-list error shows `Connection Issue` with `<message> Make sure you are connected to the St. Olaf Network via eduroam or the VPN. If you are, please report this so we can make sure it doesn't happen again.`, a `Report` button that composes a support email, and pull-to-refresh. _Verify:_ manual. _Source:_ components/error.tsx
- **SIS-PRT-012** [MUST] Tapping a `Pending Release` job opens `/print-jobs/<id>/printers`. Any other job opens `/print-jobs/<id>/release`. _Verify:_ UI test (`openJob(aSentJob, until: jobInfo)`, `openJob(aPendingJob, until: printerPrefix)`). _Source:_ index.tsx:43-50
- **SIS-PRT-013** [MUST] `Select Printer` loads all printers, recent/popular printers (PaperCut mobilerelease) and colour printers (ccc-server). While any is loading it shows `Querying Available Printers…`. The first failure shows the Connection Issue view for that query. _Verify:_ manual. _Source:_ printers.tsx:41-64,82-112
- **SIS-PRT-014** [MUST] For a grayscale job the printer list shows `Recent`, `Popular`, then building sections. For a colour job (`grayscaleFormatted = 'No'`) it shows only building sections of colour-capable printers. _Verify:_ manual. _Source:_ printers.tsx:115-147
- **SIS-PRT-015** [MUST] Printers group by building code (the first word when the location reads like `RML 257`), else the full location. A missing location becomes `Unknown Building`. Groups sort alphabetically. _Verify:_ none. _Source:_ printers.tsx:121-137
- **SIS-PRT-016** [MUST] Each printer row shows the name, the location as detail, and a printer icon. Tapping opens `/print-jobs/<id>/release?printer=<name>`. _Verify:_ UI `choosePrinter`. _Source:_ printers.tsx:66-72, 160-168
- **SIS-PRT-017** [MUST] Pull-to-refresh on the printer list refetches all three printer queries and finishes when all are done. _Verify:_ manual. _Source:_ printers.tsx:76-80, 154-156
- **SIS-PRT-018** [MUST] `Release job` shows the document name and `Job Info` (`Status`, `Time`, `Pages`, `Cost`, `Grayscale`, `Paper Size`, and `Printer` only when `Sent to Printer`). _Verify:_ UI `openJob(aSentJob, until: "Job Info")`. _Source:_ release.tsx:50-63, 185-192
- **SIS-PRT-019** [MUST] When a printer is chosen and the job is pending, the release screen adds `Printer Info` (`Name`, `Location`) and the actions `Print` and a destructive `Cancel`. Both are disabled unless the job is `Pending Release` and idle. _Verify:_ UI `choosePrinter` (Print button). _Source:_ release.tsx:175-213
- **SIS-PRT-020** [MUST] `Print` asks `Print Job Release Confirmation` (`Nope!` / `Print`). On confirm it releases the held job at that printer and shows `Job Successfully Released` or `Error Releasing Job`, each returning to Print Jobs on `OK`. The button reads `Printing…` meanwhile. _Verify:_ manual. _Source:_ release.tsx:93-124, 167-173
- **SIS-PRT-021** [MUST] `Cancel` asks `Print Job Cancellation Confirmation` (`Keep Job` / destructive `Cancel Job`) and shows `Job Successfully Cancelled` or `Error Cancelling Job`, returning to Print Jobs on `OK`. _Verify:_ manual. _Source:_ release.tsx:126-165
- **SIS-PRT-022** [MUST] Releasing or cancelling without a matching held job, printer or username shows `An unexpected error occurred` / `We're sorry, but we have lost communication with Papercut. Please try again.` _Verify:_ manual. _Source:_ release.tsx:96-99,129-132; errors.ts
- **SIS-PRT-023** [MUST] A release that reports `numJobsReleased === 0` counts as a failure. _Verify:_ none. _Source:_ api.ts:175-177
- **SIS-PRT-024** [MUST] The release and printer screens show `Print Job Not Found` for an unknown job id, and the release screen shows `Printer Not Found` for an unknown printer name. _Verify:_ manual. _Source:_ printers.tsx:198-200; release.tsx:250-260
- **SIS-PRT-025** [MUST] Every PaperCut request goes directly to `https://papercut.stolaf.edu/rpc/api/rest/internal/` with form-encoded content type and `Origin: https://papercut.stolaf.edu`. Printer names are sent as `printers\<name>`. _Verify:_ manual / network trace. _Source:_ source/lib/stoprint/urls.ts; api.ts
- **SIS-PRT-026** [MUST] The colour printer list comes from ccc-server `/printing/color-printers` (`data.colorPrinters`), which serves the app's published `color-printers.json` cached for a day. _Verify:_ manual. _Source:_ api.ts:98-105; ccc-server:source/ccci-stolaf-college/v1/printing.ts
- **SIS-PRT-027** [DEV] Under UI testing stoPrint is fully mocked and uses the account `olethelion`, so the job list appears without signing in and no PaperCut request is made. _Verify:_ jest `print-jobs-gate.test.ts` (mocked cases); UI `ModuleStoPrintTests`. _Source:_ source/lib/stoprint/debug.ts; lib.ts:54-75

## Existing test evidence

| Test | What it proves | Covers |
|---|---|---|
| UI `ModuleCourseCatalogTests.testSearchingOpensACourseDetail` (+ `CourseCatalogScreen`) | `/course-search` mounts with title `Course Catalog`; `Recent` header visible; typing in the search field navigates to results; the fixture course row found and opens a detail with `Prerequisites` | CRS-001, 005, 006, 011, 033, 053 |
| UI `ModuleStudentWorkTests.testJobDescriptionOpensOnItsOwnScreen` (+ `StudentWorkScreen`) | Landing grid mounts; Layout menu → List rows (`student-work-area:` ids) and back to Grid; `All job postings` opens `Job Postings`; a posting opens its detail (nav title = posting title); `Description` row opens a screen titled `Description` containing `Transferable Skills:` | JOB-001, 003, 004, 006, 015, 030, 032, 034 |
| UI `ModuleStoPrintTests.testAPendingJobReleasesThroughThePrinterList` (+ `StoPrintScreen`) | Mocked jobs listed under `Pending Release`; a sent job opens Release with `Job Info`; a pending job opens the printer list (`mfc-…`); choosing one shows `Print` | PRT-001, 007, 012, 016, 018, 019, 027 |
| jest `features/__tests__/views.test.ts` | Tile list & order, Balances web vs native, opensInBrowser, visibleViews | BAL-001 |
| jest `features/home/__tests__/button.test.tsx` | Browser hint on url tiles (inferred from import of opensInBrowser) | BAL-003 |
| jest `sis/__tests__/acknowledgement-screen.test.tsx` | Terms + I Agree, dispatch, view after agreeing | BAL-005, 006, 007 |
| jest `sis/__tests__/balance-value.test.ts` | `…`/`N/A`/value/zero | BAL-009 |
| jest `sis/__tests__/uitest-balances.test.ts` | Fixture fills tiles, has plan, zero kept | BAL-010, 017 |
| jest `chaos/__tests__/blocked.test.ts` | OleCard auth and PaperCut blocked in chaos | BAL-021 |
| jest `course-search/lib/__tests__/build-filters.test.ts` | Landing waits for download; not when paused | CRS-002, 003 |
| jest `course-search/lib/__tests__/course-schedule.test.ts` | Grouping by day, 12h format, locale, campus zone, weekday fallback | CRS-034, 035 |
| jest `course-search/lib/__tests__/format-course-notes.test.ts` | Note whitespace handling | CRS-012 |
| jest `course-search/lib/__tests__/list-state.test.ts` | Results and detail state machines | CRS-014, 037 |
| jest `course-search/lib/__tests__/uitest-courses.test.ts` | Fixture course shape | CRS-033, 053 |
| jest `database/courses/check.test.ts` | Catalog validation | CRS-040 |
| jest `database/courses/filters.test.ts` | Toolbar → CourseFilters (all terms default) | CRS-017 |
| jest `database/courses/fixture.test.ts` | Fixture writer matches catalog layout | CRS-053 |
| jest `database/courses/index-build.test.ts` | Index build, folding, batches, openCatalog, isAttached, ETag storage | CRS-021, 045, 048 |
| jest `database/courses/queries.test.ts` | Search, ranking, code parsing, paging, every filter, options, row hydration | CRS-009, 016-025 |
| jest `database/courses/__tests__/read-hooks.test.tsx` | Results grouping, no-catalog, failure, waiting, retry, paging, missing course | CRS-009, 025, 047, 050, 051, 052 |
| jest `database/courses/__tests__/refresh.test.ts` | Manifest address, ETag/304 logic, check-then-swap, rollback, retries, single-flight, rejection memory | CRS-038-045 |
| jest `database/courses/__tests__/catalog-file.test.ts` | file URI → path | CRS-048 |
| jest `database/search/index.test.ts` | FTS index definition, terms, rank, escaping | CRS-021, 022 |
| jest `database/__tests__/client.test.ts` | dropDatabase, unsearchable catalog discarded | CRS-048, 049 |
| jest `student-work/__tests__/area-section.test.tsx` | Grid vs rows, three per row | JOB-004, 005 |
| jest `student-work/__tests__/areas-data.test.ts` | 17 areas, unique slugs/names, units valid, `other` area, named gradients | JOB-040, 041 |
| jest `student-work/__tests__/areas-query.test.ts` | Fetch failure, malformed rejection, no initial data | JOB-041 |
| jest `student-work/__tests__/areas.test.ts` | Membership, chosenAreaState, toAreas | JOB-026, 027 |
| jest `student-work/__tests__/detail-fields.test.ts` | Details row ordering & wage precedence | JOB-033 |
| jest `student-work/__tests__/filters.test.ts` | Filter building, sections, search, area/posted, prefilled-but-absent, choosePosted | JOB-016, 019, 021-025 |
| jest `student-work/__tests__/new-postings.test.ts` | New-ID logic | JOB-014 |
| jest `student-work/__tests__/no-legacy-jobs-endpoint.test.ts` | No `/jobs` calls | JOB-042 |
| jest `student-work/__tests__/posted-date.test.ts` | Medium date, locale, invalid | JOB-017, 032 |
| jest `student-work/__tests__/posting.test.ts` | jobCode, jobTerm, displayTitle | JOB-018, 019 |
| jest `student-work/__tests__/prefill.test.ts` | Route → chosen filters | JOB-007, 008 |
| jest `student-work/__tests__/presets.test.ts` | postedTags, presetCounts | JOB-009 |
| jest `student-work/__tests__/recency.test.ts` | Recency buckets & order | JOB-016 |
| jest `student-work/__tests__/share-job.test.ts` | Shares the URL | JOB-036 |
| jest `student-work/__tests__/store.test.ts` | Seen store | JOB-013 |
| jest `student-work/__tests__/units.test.ts` | Units availability | JOB-027 |
| jest `student-work/__tests__/use-board.test.tsx` | Context stability, area sorting, refetch on mount, refresh | JOB-002, 012, 026, 040 |
| jest `student-work/__tests__/wage.test.ts` | hourlyWage, jobRowDetail | JOB-017, 020 |
| jest `student-work/__tests__/wages-data.test.ts`, `wages-query.test.ts`, `wages-query-uitest.test.ts` | Wage file validity, fetch, UI-test fixed rates | JOB-041, 044 |
| jest [`modules/ccc-jobs/__tests__/description.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-jobs/__tests__/description.test.ts) | Description parsing & detail mapping | JOB-039 |
| jest [`modules/ccc-jobs/__tests__/query.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-jobs/__tests__/query.test.ts) | UI-test fixtures, 5-min staleTime | JOB-002, 031, 044 |
| jest [`modules/ccc-jobs/__tests__/requisitions.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-jobs/__tests__/requisitions.test.ts) | Category/requisition parsing | JOB-037 |
| jest [`modules/ccc-jobs/__tests__/urls.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/ccc-jobs/__tests__/urls.test.ts) | Oracle URL building, site href, job page url | JOB-035, 037, 038 |
| jest `stoprint/__tests__/print-jobs-gate.test.ts` | Gate & mocked username | PRT-002, 027 |
| ccc-server `source/student-work/{areas,units,unit-number}.test.ts` | Units grouping, cache, unit extraction | JOB-040 |

**No automated coverage:** BAL-002, 004, 008, 011-016, 018-020; CRS-004, 007, 008, 010, 013, 015, 026-032, 036, 046, 054; JOB-010, 011, 028, 029, 043; PRT-003-006, 008-011, 013-015, 017, 020-026.

## Open questions

1. _One item is withheld from this public copy under the project's [security policy](https://github.com/StoDevX/AAO-React-Native/blob/master/SECURITY.md)._
2. **PaperCut session lifetime.** `logIn` is called only from the sign-in form. Every later call (after a relaunch, for example) relies on whatever cookie session PaperCut set, and nothing re-authenticates with the stored credentials. Whether jobs still load after the session expires could not be confirmed without the live server.
3. **The Balances native screen is effectively dead.** It is disabled on the Home screen, its login now needs Google SSO (per the FAQ), and only the stoPrint form ever writes the shared credentials. So in production it would always show `N/A`, unless the user once signed in to stoPrint, in which case it attempts an OleCard login with the PaperCut credentials. `LoginFailedError` text is `Login failed: true`, which is unhelpful. `LANDING_URL` and `FINANCIALS_URL` are unused.
4. **Course detail shows only `description[0]`.** Multi-paragraph descriptions (split on `\n`) lose every paragraph after the first. This looks like a bug.
5. **Results filters are frozen at mount.** `useState(initialFilters || basicFilters)` is never updated when the filter options arrive or a new catalog bumps the revision. If `/course-search/results` is opened before the options have been read (deep link, or a cold cache), the Terms, GEs and Department pickers could stay empty for that screen's lifetime (inferred). Restoring a recent filter combo uses `useMemo([filterDescription])` with the same staleness.
6. `updateRecentSearches` does not move a re-used search to the front. A duplicate is simply ignored.
7. The filter-combo description says `Labs Only` while the toolbar says `Lab Only`. Level options are hard-coded to 100/200/300; there is no 100-level-only course data check, and there are no 400-level options.
8. **Job list not refreshed after release or cancel.** The mutations do not invalidate `['printing','jobs','all',user]`. `router.navigate('/print-jobs')` returns to the already-mounted list, so the released or cancelled job stays listed until the user pulls to refresh (inferred).
9. **The `Nothing to Print!` empty state has no pull-to-refresh.** `StoPrintNoticeView` attaches a RefreshControl only when `refreshing` is passed, and Print Jobs passes `onRefresh` without it (`notice.tsx:23-27`, `index.tsx:85-92`). The screen therefore cannot refresh from the empty state except by leaving and re-entering.
10. `Recent` and `Popular` printer sections are always added for grayscale jobs, even when the API returns empty arrays. Whether SwiftUI then draws empty headers is unconfirmed. The `''`-title sort guard in the printer grouping is unreachable, because empty locations become `Unknown Building`.
11. `getTimeRemaining` uses strict parsing. An unexpected `usageTimeFormatted` format would show `Expires Invalid date` (inferred).
12. Release matches held jobs with `heldJob.id.startsWith(jobId)`, so job `1` could match held job `12` (inferred risk).
13. If the areas file fails with nothing cached, the landing silently shows only presets, with no notice (inferred). Area tiles also depend on server data (the `student-work-areas.json` published copy), which could not be confirmed live.
14. The landing's `typedQuery` is not cleared after auto-navigating to results. Returning to the landing keeps the text but does not navigate again unless it is edited (inferred).
15. Oracle requisitions are capped at 200 per category (`REQUISITION_LIMIT`), and ccc-server's unit scrape at 200 board IDs total. Larger boards would be truncated.
16. [`source/lib/storage.ts:75-121`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/storage.ts#L75-L121) contains unused legacy course-data and recent-search storage helpers (dead code).

---

[← 07. Olaf Messenger (the Mess)](Spec-07-messenger) · [Spec index](Spec-00-Index) · [09. Streaming media: radio, webcams, schedules, movie →](Spec-09-streaming-media)
