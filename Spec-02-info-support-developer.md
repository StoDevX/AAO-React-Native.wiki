# 02. More, About, Support, FAQs/Notices, Contributing, Telemetry and Developer Tools

[← 01. App shell, home screen, navigation and deep links](Spec-01-app-shell-and-navigation) · [Spec index](Spec-00-Index) · [03. Dining menus →](Spec-03-menus)

This area covers the app's informational and help screens, plus the plumbing beneath them. The **More** screen is a searchable St. Olaf A–Z link index. **About** shows the version, the app's history, credits, Privacy and Legal. **Support** has emergency call buttons, FAQs, feedback and the telemetry consent switch. **Notices** lists FAQ banners now in force. **FAQs** shows FAQ cards and can highlight one. **Report a Problem** is a feedback form sent through Sentry, with an email fallback. **Contributing** has source, OpenStreetMap and data-source links. **Contacts** is a standalone grid of important contacts. The plumbing includes FAQ banners and their condition, versioning and dismissal logic. Telemetry covers consent, a closed event catalog, screen views, query-failure logs and Sentry scrubbing. The dev-only **Developer** menu holds Reset Everything, the component library, the API tester, the Bon Appétit picker, the banner builder, the Redux debug viewer, DebugSwift and a server URL override with mDNS discovery. The **chaos harness** is a seeded fault-injecting monkey with an accessibility-tree oracle. The shared `notice`, `markdown` and `html-content` modules are covered here too.

## Source map

- Routes: [`app/more/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx), [`app/about/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx), [`app/about/legal.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/legal.tsx), [`app/about/privacy.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/privacy.tsx), [`app/support/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx), [`app/support/notices.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx), [`app/faq.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx), [`app/report-problem.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx), [`app/contributing/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contributing/index.tsx), [`app/contacts.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contacts.tsx), [`app/chaos-crash.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/chaos-crash.tsx), [`app/chaos-canary-targets.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/chaos-canary-targets.tsx), [`app/developer/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/index.tsx), [`app/developer/api-test/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/api-test/index.tsx), [`app/developer/api-test/detail.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/api-test/detail.tsx), [`app/developer/banner-builder.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/banner-builder.tsx), [`app/developer/bon-app-picker.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/bon-app-picker.tsx), `app/developer/component-library/{index,badges,buttons,colors,context-menus,faq-banners,rows}.tsx`, [`app/developer/debug/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/debug/index.tsx), [`app/developer/debug/[...keyPath].tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/debug/[...keyPath].tsx); root wiring in [`app/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx); entry points in [`app/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx), [`source/features/views.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts).
- More: `source/features/more/{helpers,query,types}.ts`, `source/features/more/parsers/{a-z-extras,merge}.ts`; manifest/resolution in `modules/data-sources/{resolve,fetch-source,parse-each,bundled.json}`.
- About: `source/features/about/{card-carousel.tsx,card-index.ts,credits.ts,logo.tsx,timeline.ts,version.ts}`; [`data/privacy.md`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/privacy.md) (bundled to `docs/privacy.json`).
- Support: [`source/features/support/open-email.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/open-email.ts), `source/features/support/report-problem/{attachments,submit}.ts`; shared helpers `source/components/{send-email.ts,call-phone.ts,open-or-offer-copy.ts,use-image-attachments.ts,image-attachments-section.tsx}`.
- FAQs: `source/features/faqs/{banner.tsx,conditions.ts,constants.ts,dev-banner-store.ts,local-faqs.ts,notices.ts,query.ts,schema.ts,store.ts,types.ts}`; [`data/faqs.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/faqs.yaml), [`scripts/build-faqs.mjs`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/build-faqs.mjs).
- Contributing: [`source/features/contributing/data-sources.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/contributing/data-sources.ts).
- Telemetry: `source/features/telemetry/{calendar-events,catalog,catalog.type-test,consent-toggle,query-failures,route-pattern,store,track,use-screen-views}.ts(x)`; `source/init/{sentry,sentry-options,scrub,reporting-build,sentry.mock,constants}.ts`.
- Developer: `source/features/developer/{developer.tsx,server-url.tsx,store.ts,query.ts,use-server-discovery.ts,floating-button.ts,debugswift-section.tsx}`, `source/features/developer/api-test/{query.ts,util/*}`, `source/features/developer/debug/*`, `source/features/developer/component-library/{base/library-wrapper.tsx,lib/button-playground.ts}`; `modules/debug-tools/{index.ts,ios/DebugToolsModule.swift}`; [`source/lib/refresh.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/refresh.ts), [`source/lib/clear-stored-data.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/clear-stored-data.ts), [`source/lib/use-is-dev-mode.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-is-dev-mode.ts).
- Chaos: [`source/init/chaos.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/chaos.ts), [`source/init/logbox.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/logbox.ts), `source/chaos/*.ts(x)`, [`modules/launch-arguments/ios/LaunchArgumentsModule.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/launch-arguments/ios/LaunchArgumentsModule.swift), [`scripts/chaos-routes.mjs`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/chaos-routes.mjs), `uitests/Chaos/*`.
- Shared modules: `modules/notice/{notice.tsx,loading.tsx,list-state.ts}`, [`modules/markdown/markdown.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/markdown/markdown.tsx), [`modules/html-content/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/html-content/index.tsx), [`modules/open-url/open-url.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/open-url/open-url.ts).
- Server: [`ccc-server:source/ccci-stolaf-college/index.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts), `ccc-server:source/ccci-stolaf-college/v1/{faqs,sources,app-data,deprecated,gh-pages}.ts`.
- Tests: [`uitests/ModuleAboutTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleAboutTests.swift), `uitests/Screens/{AboutScreen,MoreScreen,SupportScreen,ContributingScreen}.swift`, `uitests/Chaos/*.swift`, plus the Jest `__tests__` folders listed in "Existing test evidence".

## Screens

### More (A–Z index) — `/more`
- **Reached from:** the Home tile `More` (icon `ellipsis.circle.fill`, mint gradient) ([`source/features/views.ts:158-164`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L158-L164)). It can also be deep-linked as `AllAboutOlaf://more`.
- **Title:** `More` ([`app/more/index.tsx:85`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L85)).
- **Layout:** a search bar sits in a bottom toolbar search slot ([`app/more/index.tsx:37-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L37-L41)). Below it is an inset-grouped list with one section per letter group. The section title is the letter, and the same letter is the native A–Z jump-rail label on iOS 26+ ([`app/more/index.tsx:59-63`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L59-L63), [`source/lib/section-index-label.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/section-index-label.ts)). Each link row is a `DisclosureRow`:
  - It has the `external` destination, so it shows an `arrow.up.right` accessory and carries the link trait.
  - The title is the link label, up to 2 lines.
  - Tapping it opens the URL with `openUrl` ([`app/more/index.tsx:65-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L65-L71)). That means the in-app browser when the user's "open links in app" preference is on and the URL is http(s); otherwise iOS opens it ([`modules/open-url/open-url.ts:55-67`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/open-url/open-url.ts#L55-L67)).
- **States:**
  - **Loading** (first load): `LoadingView`, which shows a spinner and `Loading…` ([`app/more/index.tsx:31-33`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L31-L33)).
  - **Error:** `LoadErrorView` with the title `Couldn’t Load`, the error message as the description, icon `exclamationmark.triangle` and a `Try Again` button that refetches ([`app/more/index.tsx:27-29`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L27-L29), [`modules/notice/notice.tsx:77-99`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx#L77-L99)). The error check runs before the loading check, so any error state, including a failed background refetch while cached data exists, shows the error view (see Open questions).
  - **Empty or no matches:** `ContentUnavailableView` with icon `magnifyingglass`. The title is `No results found for "<query>"` when a query is entered; otherwise it is `No results found.` ([`app/more/index.tsx:52-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L52-L56)).
- **Search:** input is debounced by 200 ms ([`app/more/index.tsx:21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L21)). Matching rules ([`source/features/more/helpers.ts:17-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/helpers.ts#L17-L28)):
  - The query is lower-cased and stripped of diacritics.
  - Each label is lower-cased, stripped of diacritics and split into words.
  - A link matches if any word *contains* the needle, so "cal" matches "Academic Calendar" and "rolvaag" matches "Rølvaag".
  - A group with no remaining links is dropped.
  - An empty query returns every group.
- **Pull to refresh:** refetches the query ([`app/more/index.tsx:47-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L47-L49)).

### About — `/about`
- **Reached from:** Home's `Home menu` (⋯) → `About` (icon `info.circle`) ([`app/index.tsx:214-216`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L214-L216)). It can also be deep-linked as `AllAboutOlaf://about`.
- **Title:** `About`. The accessibility identifier `screen-about` is on the host ([`app/about/index.tsx:71-73`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L71-L73)).
- **Layout (a SwiftUI Form), top to bottom:**
  1. **Header row** (no background, insets or separator):
     - The app logo, 100×100. It is the preview of the app icon currently chosen (light or dark variant by color scheme), read from the native icon API and defaulting to `DEFAULT_ICON` ([`source/features/about/logo.tsx:22-38`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/logo.tsx#L22-L38)).
     - `All About Olaf` in title2 bold.
     - The intro sentence `All About Olaf is a collaborative application created by alumni of St. Olaf College in Northfield, MN under the name StoDevX.`, in subheadline, secondary color, centered ([`app/about/index.tsx:75-93`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L75-L93), [`source/features/about/timeline.ts:2-3`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/timeline.ts#L2-L3)).
  2. **Version row:**
     - A `LabeledContent` that cycles through readings on each tap: `App Version` → `App Build` → `App Commit`, wrapping back to the first ([`app/about/index.tsx:95-108`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L95-L108)).
     - Readings come from `versionDetails(nativeApplicationVersion, nativeBuildVersion, extra.commit)` ([`source/features/about/version.ts:23-36`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/version.ts#L23-L36)):
       - The version falls back to `unknown`.
       - The build appears only when it is truthy.
       - The commit appears only when it is truthy and differs from the build. Local builds use the SHA as the build number.
     - The whole row is the tap target.
  3. **`Our story` paged section** ([`source/features/about/card-carousel.tsx:43-103`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/card-carousel.tsx#L43-L103)):
     - A horizontal paging scroll view with one card per era. Each card has a headline-styled heading and hyphenated body text, with 16 pt padding, and fills the row width.
     - The footer shows page dots (7 pt circles, 8 pt gap). The current dot uses `label` color; the others use `tertiaryLabel`.
     - Dots are always shown. The current card is tracked from the scroll position: no report yet, or an unknown id, means the first card ([`source/features/about/card-index.ts:5-8`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/card-index.ts#L5-L8)).
     - The eras, newest first ([`source/features/about/timeline.ts:12-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/timeline.ts#L12-L28)):
       - `🏡 October 2017 — Today`
       - `🧱 July 2016 — September 2017`
       - `🏗 2014`
       - Each has the story text quoted in the source.
  4. **`Contributors` and `Acknowledgements` sections** ([`app/about/index.tsx:112-135`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L112-L135)):
     - Names are in body text, secondary color, wrapping rather than truncating.
     - Layout depends on font scale ([`source/features/about/credits.ts:6-20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/credits.ts#L6-L20)):
       - At `fontScale <= 1.5`, names sit in two columns that read down the left column, then down the right. With an odd count, the extra name ends the left column.
       - At `fontScale > 1.5`, each name gets its own row.
     - Both lists are alphabetical and fixed ([`source/features/about/credits.ts:23-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/credits.ts#L23-L49)).
  5. **Navigation section:** `Privacy` → `/about/privacy` and `Legal` → `/about/legal` ([`app/about/index.tsx:137-140`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L137-L140)).
- **States:** the screen is static, with no loading or error states.

### Privacy — `/about/privacy`
- **Reached from:** the About `Privacy` row.
- **Title:** `Privacy`.
- **Content:** a scroll view (system background, 15 pt padding) that renders the Markdown in `docs/privacy.json`'s `text` field. That file is generated at build time from [`data/privacy.md`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/privacy.md) and bundled into the app; it makes no network request ([`app/about/privacy.tsx:7,17-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/privacy.tsx#L7), [`scripts/convert-data-file.mjs:55`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/convert-data-file.mjs#L55)).
- **Links:** links in the policy open through `openUrl` ([`modules/markdown/markdown.tsx:68-70`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/markdown/markdown.tsx#L68-L70)).
- **Substance of the policy:** see [`data/privacy.md`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/privacy.md). It mentions the Support switch `Share anonymous usage and crash data` and states what Sentry receives.

### Legal — `/about/legal`
- **Reached from:** the About `Legal` row.
- **Title:** `Legal`.
- **Content:** a fixed Markdown string ([`app/about/legal.tsx:16-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/legal.tsx#L16-L31)):
  - `## The MIT License (MIT)`, `Copyright (c) 2018 StoDevX`, the full MIT text, then `This software is in no way supported by or sponsored by St. Olaf College.`
  - Then the Google Play and Apple trademark notices.

### Support — `/support`
- **Reached from:** Home menu → `Support` (icon `lifepreserver`) ([`app/index.tsx:208-213`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L208-L213)).
- **Title:** `Support`. The accessibility identifier `screen-support` is on the Form, not the host ([`app/support/index.tsx:62,72`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L62)).
- **Layout:**
  - **FAQ banner slot:** shows banners targeted at `SettingsRoot` ([`app/support/index.tsx:69`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L69)). No `onPressFaq` is passed, so these banners are non-interactive cards with no `Learn more` CTA (see FAQ banners).
  - **Emergency buttons row:** three equal-width bordered buttons, `PubSafe`, `SARN` and `911`. Their accessibility labels are `Call PubSafe`, `Call SARN` and `Call 911` ([`app/support/index.tsx:36-94`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L36-L94)).
    - The PubSafe and SARN numbers come from the shared contacts query, matched by contact `title` exactly `PubSafe` / `SARN`. The bundled contacts are `5077863666` and `5076493367` ([`data/contact-info/1-1-pubsafe.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/contact-info/1-1-pubsafe.yaml), [`data/contact-info/2-1-sarn.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/contact-info/2-1-sarn.yaml)).
    - A button is **disabled** while its number is unknown, for example while contacts are still loading or failed to load. `911` is always enabled.
    - Tapping shows an alert:
      - Title `Call <title>`; the message is the formatted number. A 10-digit number becomes `(507) 786-3666`; with a leading 1 it gets a `+1 ` prefix ([`source/components/call-phone.ts:30-42`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/call-phone.ts#L30-L42)).
      - Buttons `Cancel` and `Call` ([`source/components/call-phone.ts:44-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/call-phone.ts#L44-L49)).
      - `Call` opens `tel:<number>` if the device can. Otherwise a second alert says `Apologies, we couldn't call that number` / `We were trying to call "<number>".` with `Darn` and `Copy number`, which copies the number to the clipboard ([`source/components/call-phone.ts:21-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/call-phone.ts#L21-L28), [`source/components/open-or-offer-copy.ts:21-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/open-or-offer-copy.ts#L21-L31)).
  - **Section:** `FAQs` → `/faq`; `Send Feedback` → `/report-problem` ([`app/support/index.tsx:96-102`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L96-L102)).
  - **Section:** a toggle labelled `Share anonymous usage and crash data`, bound to the telemetry store ([`source/features/telemetry/consent-toggle.tsx:8-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/consent-toggle.tsx#L8-L17)). See Telemetry.
- **States:** the contacts query drives only whether the buttons are enabled. No loading or error UI is shown.

### Notices — `/support/notices`
- **Reached from:** no in-app link was found. It is reachable by deep link (`AllAboutOlaf://support/notices`) and by the chaos route table ([`uitests/Chaos/ChaosRoutes.swift:79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosRoutes.swift#L79)). `SupportScreen.swift` mentions "Notices" in its doc comment, but no row exists (see Open questions).
- **Title:** `Notices`.
- **States:**
  - **Loading:** `LoadingView`.
  - **Error:** shown **only if no data** was ever loaded. It is `LoadErrorView` with `Try Again`. A failed refetch keeps the cached list ([`app/support/notices.tsx:19-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx#L19-L31)).
  - **Empty:** `NoticeView` with title `No Notices`, description `Nothing needs your attention right now.` and icon `bell.slash` ([`app/support/notices.tsx:35-43`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx#L35-L43)).
  - **List:** a Form section (identifier `screen-notices`) with one `NavigationRow` per notice, titled with `bannerTitle`. Tapping one navigates to `/faq?faqId=<id>` ([`app/support/notices.tsx:45-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx#L45-L58)).
- **Which entries count as notices:** FAQs whose `targets` include at least one banner-drawing screen, meaning `Home`, `Balances` or `SettingsRoot`. Order is preserved ([`source/features/faqs/notices.ts:4-13`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/notices.ts#L4-L13)).

### FAQs — `/faq` (param `faqId?`)
- **Reached from:**
  - Support → `FAQs`.
  - A Notices row (with `faqId`).
  - The `Learn more` CTA of an interactive FAQ banner on Home ([`app/index.tsx:244-246,281-283`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L244-L246)) or Balances ([`source/features/sis/balances.tsx:55`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/balances.tsx#L55)), which passes `faqId`.
- **Title:** `FAQs` ([`app/faq.tsx:117`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L117)).
- **States (checked in this order, [`app/faq.tsx:66-111`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L66-L111)):**
  - **Loading:** `LoadingView`.
  - **Error:** `LoadErrorView` with `Try Again`. Because `isError` is checked before data, this also appears when a background refetch fails while cached data exists (see Open questions).
  - **Empty:** when there are no FAQs and no legacy text, a `NoticeView` with title `No FAQs`, description `There aren’t any FAQs to show right now.`, icon `questionmark.bubble` and action `Try Again` (refetch). This is practically unreachable, because the query falls back to bundled FAQs.
  - **Content:**
    - A scroll view on the grouped background (15 pt horizontal padding, 24 pt bottom padding) with pull-to-refresh.
    - If there are no FAQs but legacy text exists, the legacy Markdown is rendered (`hasLegacy = legacyText && !hasFaqs`).
    - Each FAQ is a card (`testID` `faq-card-<id>`):
      - Rounded corners (12), a hairline separator border and a secondary grouped background.
      - The question as the title (17 pt, semibold).
      - The answer rendered as Markdown below it.
    - The card whose `id === faqId` gets an **accent-colored border**. The screen does not auto-scroll to it (inferred: no scroll code).

### Report a Problem — `/report-problem` (modal)
- **Reached from:**
  - Home menu → `Feedback` (icon `exclamationmark.bubble`) ([`app/index.tsx:224-231`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L224-L231)).
  - Support → `Send Feedback`.
  - Contributing → `Report a Problem`.
  - A screen-level render error fallback's `Report a Problem` action, which is omitted when already on `/report-problem` ([`source/components/screen-error-boundary.tsx:47-48`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/screen-error-boundary.tsx#L47-L48)).
- **Presentation:** a modal ([`app/_layout.tsx:188`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L188)).
- **Title:** `Report a Problem`.
- **Toolbar:**
  - Left: an `xmark` button with accessibility label `Close Screen`; it closes the modal.
  - Right: a `paperplane` button with accessibility label `Submit`. It is **disabled** while the trimmed message is empty, while sending, or while images are still being picked or loaded ([`app/report-problem.tsx:133-147`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L133-L147)).
- **Form:**
  - Section `Contact (optional)`:
    - `Name` field: word autocapitalization, name content type.
    - `Email` field: email keyboard, email content type, no autocapitalization, no autocorrect.
  - Section `Description`: a multi-line field (3–80 lines) with placeholder `What's the problem? What did you expect?`.
  - Section `Images (optional)` ([`source/components/image-attachments-section.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/image-attachments-section.tsx)):
    - Footer `Screenshots or photos help show the problem. Up to 3.`
    - Each image row is titled `Image N`, has detail `Tap to remove` and a 44×44 thumbnail. Tapping it asks `Remove this image?` (`Cancel` / `Remove`). A trailing full swipe action `Remove` (trash icon) removes it without confirmation.
    - The last row is `Add Image`, which reads `Adding Images…` while picking. It is disabled while picking or at 3 images.
    - Picking opens the photo library for images only, with multi-select limited to the remaining slots. HEIC is converted to a compatible JPEG.
    - Every image is re-encoded to JPEG at quality 0.7, downscaled so its long edge is at most 2048 px, and stripped of EXIF.
    - A picking failure alerts `Could not add images` / `A photo could not be loaded. If it is stored in iCloud, check your connection and try again.` ([`source/components/use-image-attachments.ts:7-115`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/use-image-attachments.ts#L7-L115)).
- **Submit flow** ([`app/report-problem.tsx:75-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L75-L128)):
  1. A re-entrancy guard means two quick taps send once.
  2. If telemetry sharing is **off**, the images are not read. The app shows the alert `Sharing is off` with message `Problem reports go through the same service as crash data, which you turned off. Send this report by email instead?` and buttons `Cancel` and `Send by Email`.
     - `Send by Email` composes an email to `allaboutolaf@frogpond.tech`, subject `All About Olaf problem report`.
     - The body is the message, then a blank line, then `Name: …` and/or `Email: …` lines for whichever contact details were given ([`source/features/support/report-problem/submit.ts:77-88`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/submit.ts#L77-L88)).
     - Images go along as attachments.
     - With no images, the app opens a `mailto:` link in the default mail app. With images, it opens Apple Mail's compose sheet.
     - If Apple Mail has no account, the alert `Images cannot be attached` / `Apple Mail has no account set up on this device, and only Apple Mail can attach the images. You can still send the report without them.` appears with `Cancel` / `Send Without Images` ([`source/components/send-email.ts:42-85`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts#L42-L85)).
     - The modal closes only if the email was handed off: sent or saved from the sheet, or the `mailto:` link opened.
  3. Otherwise each image is read into bytes and named `image-N.jpg` (from 1), content type `image/jpeg` ([`source/features/support/report-problem/attachments.ts:11-18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/attachments.ts#L11-L18)). A read failure alerts `Could not attach images` / `Remove the images and try again, or send the report without them.` and re-enables Submit.
  4. If the modal was closed while images were being read, nothing is sent.
  5. `submitReport` ([`source/features/support/report-problem/submit.ts:29-74`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/submit.ts#L29-L74)):
     - In a non-reporting build it returns `disabled`, and the app alerts `Sentry is disabled` / `Problem reporting only works in App Store and TestFlight builds.` while the modal stays open.
     - If sharing is opted out, it returns `opted-out`, which leads to the email offer above.
     - Otherwise it sends Sentry user feedback with the message, name and email (empty fields become undefined after trimming), attachments, and tags `deviceBrand`, `deviceModel`, `deviceModelId`, `osName`, `osVersion`, `appVersion` and `buildNumber`. The feedback goes on a fresh scope whose processor strips `user`, `breadcrumbs` and `contexts.app.device_app_hash`. On `sent` the modal closes.

### Contributing — `/contributing`
- **Reached from:** Home menu → `Contributing` (icon `curlybraces`) ([`app/index.tsx:217-222`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L217-L222)).
- **Title:** `Contributing`; identifier `screen-contributing`.
- **Sections** ([`app/contributing/index.tsx:43-95`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contributing/index.tsx#L43-L95)):
  - `Send feedback`: `Report a Problem` → `/report-problem`.
  - `Other questions?`: an `Email us` action row, tinted with no accessory.
    - It opens a `mailto:` to `allaboutolaf@frogpond.tech` with subject `Support: All About Olaf`.
    - The body is a blank area, then `----- Please do not edit below here -----`, then lines with the device brand and model name, model id, OS name and version, and `<appVersion>.<buildNumber>` ([`source/features/support/open-email.ts:5-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/open-email.ts#L5-L21)).
    - If no mail client can open it, the alert `Apologies, we couldn't open an email client` / `We were trying to email "allaboutolaf@frogpond.tech".` offers `Darn` / `Copy addresses` ([`source/components/send-email.ts:15-25`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts#L15-L25)).
  - `We have source code`:
    - Blurb: `All About Olaf and the server behind it are open source on GitHub. Read the code, report a bug, or send a change.`
    - External rows: `All About Olaf` (detail `This app`) → `https://github.com/StoDevX/AAO-React-Native`; `ccc-server` (detail `The server that gathers the app’s data`) → `https://github.com/frog-pond/ccc-server`.
  - `OpenStreetMap`:
    - Blurb: `The campus map is drawn from OpenStreetMap, a map anyone can edit. If something on campus is missing or wrong, you can fix it there.`
    - Row `OpenStreetMap` → `https://www.openstreetmap.org/`.
  - `Data sources`: one external row per source, with the `provides` text as detail, in this order ([`source/features/contributing/data-sources.ts:11-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/contributing/data-sources.ts#L11-L53)):
    - St. Olaf College
    - The Olaf Messenger
    - Presence
    - Bon Appétit
    - KSTO
    - KRLX
    - Three Rivers Community Action
    - StoDevX → `https://github.com/StoDevX/AAO-React-Native/tree/master/data`
- **States:** the screen is static.

### Contacts — `/contacts`
- **Reached from:** no in-app link was found. The comment says it is "for the Help group on home", but no view or tile references `/contacts` ([`app/contacts.tsx:12-14`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contacts.tsx#L12-L14)). It is reachable by deep link and by chaos.
- **Title:** `Contacts`.
- **Content:** an inset-grouped list that hosts the Directory's `ImportantContactsGrid`, fed by the shared contacts query, with pull-to-refresh. Tapping a contact navigates to `/directory/named/[title]` ([`app/contacts.tsx:15-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contacts.tsx#L15-L44)). The grid and the detail sheet are specified by the Directory area.

### Developer — `/developer` (dev mode only)
- **Reached from:** the Home tile `Developer` (`hammer.fill`, `devOnly: true`) ([`source/features/views.ts:209-216`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L209-L216)). It shows only when the build is a debug build, or when the persisted Redux `settings.devModeOverride` is on ([`source/lib/use-is-dev-mode.ts:9-12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-is-dev-mode.ts#L9-L12)). That override is toggled from the Home notice's long-press menu item `Enable dev mode` ([`app/index.tsx:136-142`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L136-L142)).
- **Title:** `Developer`; identifier `screen-developer`.
- **Section 1** ([`source/features/developer/developer.tsx:56-65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/developer.tsx#L56-L65)):
  - `Reset Everything`:
    - It shows the alert `Reset Everything` / `Are you sure you want to clear everything?` with `Nope!` (cancel) and `Reset it!` (destructive).
    - Confirming pauses and flushes redux-persist, clears the query cache and its persisted copy, clears AsyncStorage and drops the calendar SQLite database.
    - It then resets the SIS keychain credentials, resets the app icon to Default if it was changed, and restarts the app ([`source/lib/refresh.ts:7-23`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/refresh.ts#L7-L23), [`source/lib/clear-stored-data.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/clear-stored-data.ts)).
  - `Components` → `/developer/component-library`.
  - `API Tester` → `/developer/api-test`.
  - `Bon Appetit Picker` → `/developer/bon-app-picker`.
  - `Banner Builder` → `/developer/banner-builder`.
  - `Debug` → `/developer/debug`.
  - `Send a Sentry Message`: captures info message `A Sentry Message`.
  - `Send a Sentry Exception`: captures `Error('Debug Exception')`.
  - Both Sentry actions then alert. In dev mode the alert is `Sentry button pressed` / `Nothing will appear in the dashboard during development.`; otherwise it is `Sent an event to Sentry.` / `The dashboard should show a new event since this is not development.`
- **DebugSwift section** ([`source/features/developer/debugswift-section.tsx:30-90`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/debugswift-section.tsx#L30-L90)): present only when DebugSwift is available, which means a Debug native build not launched for UI tests or chaos ([`modules/debug-tools/index.ts:21-25`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/debug-tools/index.ts#L21-L25)).
  - Title `DebugSwift`.
  - Toggle `Enable DebugSwift`, persisted in `UserDefaults` key `DebugSwiftEnabled`. Turning it on starts DebugSwift at once and at every later launch ([`modules/debug-tools/ios/DebugToolsModule.swift:23-62`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/debug-tools/ios/DebugToolsModule.swift#L23-L62)).
  - While enabled: action `Open DebugSwift` presents DebugSwift as a page sheet with a grabber, and toggle `Floating Button` (default off, persisted).
  - Footer `DebugSwift stays on until the app restarts.` appears when the switch is off but DebugSwift is still running.
  - The floating button is drawn with the Old Main Retro icon preview (light and dark) and has the accessibility label `DebugSwift` ([`source/features/developer/floating-button.ts:14-29`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/floating-button.ts#L14-L29), [`modules/debug-tools/ios/DebugToolsModule.swift:173-261`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/debug-tools/ios/DebugToolsModule.swift#L173-L261)).
- **Server URL section** ([`source/features/developer/server-url.tsx:21-96`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/server-url.tsx#L21-L96)):
  - Title `Server URL`; footer `Empty means we will use the default URL.`
  - While the stored value loads, the field is disabled with placeholder `Loading…`.
  - Otherwise the field has placeholder `https://stolaf.frogpond.tech/v1/`, return key `done` (submit saves), plus an action row.
  - The row reads `Save` when the value is empty or a valid `http:`/`https:` URL, and `Invalid URL!` (disabled) otherwise.
  - Saving stores the value in AsyncStorage `settings:server-address`, adding a trailing `/` if missing, then restarts the app.
- **Local Servers section:** shown only when mDNS discovery found something.
  - Title `Local Servers`; footer `Tap a server to use it.`
  - Each row shows a URL. Tapping it fills the field but does not save.
  - Discovery runs only in dev mode, scans for Bonjour `_ccc-server._tcp.local.` and builds `http://<firstAddress or host without trailing dot>:<port><txt.path or /v1/>`. IPv6 hosts are bracketed and duplicate URLs are skipped. A server is removed when its service name disappears ([`source/features/developer/use-server-discovery.ts:19-68`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/use-server-discovery.ts#L19-L68)).

### Component Library — `/developer/component-library` and children
- **Index** (title `Component Library`): rows `Badges`, `Buttons`, `Colors`, `Context Menus`, `FAQ Banners`, `Rows` ([`app/developer/component-library/index.tsx:11-18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/component-library/index.tsx#L11-L18)).
- **Badges:** examples of outline and solid badges (`Default`, `Overriding styles`, `Hours open`, `Hours closed`, `Accent color`, `Accent and text color`).
- **Buttons** (title `Buttons`):
  - A toolbar button labelled `Adjust the Playground Button` (`slider.horizontal.3`) opens a bottom sheet (detents 50% and 100%, drag indicator).
  - The sheet edits label, symbol, style, size, shape, tint, role and disabled, and has a `Reset` button.
  - The page shows the `Playground` section (footer `Change it with the sliders button at the top right.`), then sections `Styles`, `Roles`, `Sizes` and `States`. Tapping an example alerts `Tapped` / `<what>`.
  - Defaults: label `Tap Me`, style `bordered`, size `regular`, role `default`, shape `automatic`, tint Default ([`source/features/developer/component-library/lib/button-playground.ts:62-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/component-library/lib/button-playground.ts#L62-L71)).
- **Colors:** sections `Platform Colors`, `Fallback Colors`, `iOS Dynamic Colors`, `Variant Colors` ([`app/developer/component-library/colors.tsx:236-253`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/component-library/colors.tsx#L236-L253)).
- **Context Menus:** a `Top-level menu` whose label is the selected animal. The menu section title is `Select an animal.` and the items are Bird, Cat, Cow and Dog. Identifier `component-library-context-menu`.
- **FAQ Banners:** sections `Severity`, `Icon`, `Color overrides`, `Dismissable`, `Text`, each holding presentational banners. Tapping alerts `Tapped` / id; dismissing alerts `Dismissed` / id.
- **Rows:** `DisclosureRow` and `DetailRow` examples for push, action and external destinations, plus a static `No onPress` row.

### API Tester — `/developer/api-test` and `/developer/api-test/detail?displayName=`
- **Index** (title `API Tester`):
  - The search field (placeholder `/path/to/uri`, no autocapitalization) navigates to the detail screen with the typed text when the user presses Search.
  - The list shows the server's routes from `GET {apiRoot}/routes`, grouped by the first non-empty path segment. Section titles are those segments; row titles are `displayName` ([`source/features/developer/api-test/query.ts:15-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/api-test/query.ts#L15-L30)).
  - States: loading, error (`LoadErrorView`), and `No Routes`. Pull-to-refresh is supported.
- **Detail:**
  - The title is the cleaned name (trimmed, lower-cased).
  - It fetches `GET {apiRoot}/<cleanedName>` as text with no caching (`staleTime: 0`, `gcTime: 0`).
  - The toolbar menu (`ellipsis.circle`) has the toggle `Parse as JSON`.
  - States:
    - error: the error text, read-only, in brick red;
    - empty name: `Route Not Found` (`questionmark.circle`);
    - loading;
    - empty body: `Empty Response` (`tray`);
    - non-JSON: the raw text, read-only and scrollable;
    - JSON in raw mode: pretty-printed with 2-space indentation and syntax-highlighted in a WebView (strings, numbers, booleans, null and keys colored, with dark-mode colors);
    - JSON in parsed mode: the Debug tree view ([`app/developer/api-test/detail.tsx:19-104`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/api-test/detail.tsx#L19-L104), [`source/features/developer/api-test/util/parse-body.ts:12-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/api-test/util/parse-body.ts#L12-L21)).

### Bon Appétit Picker — `/developer/bon-app-picker`
- **Title:** `Dev BonApp Picker`.
- **Layout:** a numeric text field (placeholder `id`) in a toolbar.
- **Behavior:** on end-editing, only digit strings are accepted. With no id, a `NoticeView` shows title `No Café ID` and description `Enter a café’s ID to see its menu.` (`fork.knife`). With an id, the BonApp menu for that café is shown, with loading text `Loading…` ([`app/developer/bon-app-picker.tsx:10-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/bon-app-picker.tsx#L10-L51)).

### Banner Builder — `/developer/banner-builder`
- **Title:** `Banner Builder` ([`app/developer/banner-builder.tsx:132`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/banner-builder.tsx#L132)).
- **Sections:**
  - `Preview`: a live `FaqBannerPresentation`.
  - `Content`: `Title`, `Text` (multi-line), `CTA` (placeholder `Learn more`), `Question`, `Answer` (multi-line).
  - `Appearance`: segmented `Severity` picker with Notice, Info and Alert.
  - `Colors & Icon`: `Icon`, `BG Color`, `FG Color`.
  - `Behavior`: toggle `Dismissable` (default on).
  - `Target Screens`: one toggle per entry in `FAQ_TARGET_SCREENS`. **That list is empty**, so no toggles render, and the selected targets stay at their default `['Home']` ([`source/features/faqs/types.ts:11-24`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/types.ts#L11-L24)).
  - `Actions`: `Apply Banner to App` and `Export as YAML`.
- **Preview fallbacks:**
  - question → bannerTitle → `Untitled FAQ`
  - answer → bannerText → `No answer provided.`
  - bannerTitle → `Banner Title`
  - bannerText → `Banner description text.`
- **The id** is `dev-<Date.now() base36>`.
- **`Apply Banner to App`:** upserts the banner into the in-memory dev banner store and alerts `Banner Applied` / `Banner "<title>" will persist on: <targets>. Clear it from Settings > Dev > Dev Banner Overlay.` No such clear UI exists, and the store is not persisted (see Open questions).
- **`Export as YAML`:** opens the system share sheet with title `FAQ Banner YAML`. The message is a `faqs:` YAML list holding one entry with fields id, question, answer, bannerTitle, bannerText, targets, severity, dismissable and `updatedAt` (now, ISO), plus bannerCta, icon, backgroundColor and foregroundColor when set ([`app/developer/banner-builder.tsx:34-59`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/banner-builder.tsx#L34-L59)).

### Debug state viewer — `/developer/debug`, `/developer/debug/[...keyPath]`
- **Title:** `Debug` at the root; otherwise `.<lastKey>` ([`app/developer/debug/[...keyPath].tsx:12-16`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/debug/[...keyPath].tsx#L12-L16)).
- **Content:** the Redux state at that key path ([`source/features/developer/debug/get-at-key-path.ts:1-20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/debug/get-at-key-path.ts#L1-L20)).
  - Objects and arrays are lists of rows.
  - Primitives, functions and symbols are a single selectable text in a section titled with the `typeof`.
  - An empty object or array shows `ContentUnavailableView` with `Nothing found.` (`curlybraces`).
- **Rows** ([`source/features/developer/debug/lib.ts:17-38`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/debug/lib.ts#L17-L38), [`source/features/developer/debug/row.tsx:13-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/debug/row.tsx#L13-L30)):
  - An array row reads `Array(N)` and can be drilled into.
  - An object row shows `toString()` (for example `[object Object]`) and can be drilled into.
  - A string longer than 20 characters is shown as `"<first 20>…"`; otherwise strings are JSON-quoted.
  - Other values are JSON.
  - A drillable row pushes `/developer/debug/<…keyPath>/<key>`.
- **Path resolution:** a missing path, a primitive or null mid-path, or a non-numeric index into an array resolves to `undefined`.

### Chaos canary routes — `/chaos-crash`, `/chaos-canary-targets`
- Outside a chaos launch, both redirect to `/`.
- Under `--chaos`:
  - `chaos-crash` throws `Error('chaos canary')` on render.
  - `chaos-canary-targets` shows one unlabelled 20×20 gray `Pressable` button (`testID` `chaos.canary-target`), centered ([`app/chaos-crash.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/chaos-crash.tsx), [`app/chaos-canary-targets.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/chaos-canary-targets.tsx)).

## Data

### A–Z index (More)
- **Query key:** `['a-z']`. No `staleTime` is set, so data is stale immediately and refetches on mount and focus. `gcTime` is 1 day (app default). The cache is persisted to AsyncStorage on success and dropped on build change by the buster `<nativeVersion>+<nativeBuild>` ([`source/features/more/query.ts:33-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/query.ts#L33-L56), [`source/init/tanstack-query.ts:22-28,115-147`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts#L22-L28)).
- **Resolution** ([`modules/data-sources/resolve.ts:41-116`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/resolve.ts#L41-L116)):
  - Fetch the source manifest. On any failure, use the bundled manifest.
  - Resolve every link with rel `https://frogpond.tech/rel/a-to-z` whose type the build supports: `application/vnd.stolaf.a-z+json` and `application/vnd.frogpond.a-z-extras+json`.
  - A missing or unsupported entry falls back to the bundled entry.
  - If there is no `vnd.stolaf.a-z+json` source, the query throws `no A–Z index source`.
- **Upstream (St. Olaf):**
  - An absolute href, `GET https://wp.stolaf.edu/wp-json/site-data/sidebar/a-z`, fetched **directly from the device**, not through ccc-server, with a 10 s timeout. A non-2xx response throws `SourceFetchError` with the status and any WordPress `code` ([`modules/data-sources/fetch-source.ts:26-41,115-121`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/fetch-source.ts#L26-L41)).
  - The response shape is `{az_nav: {menu_items: [{letter, values: [{label, url}]}]}}`.
  - ccc-server's own `/v1/a-to-z` is deprecated and returns placeholder groups, because WordPress blocks the server's IP ([`ccc-server:source/ccci-stolaf-college/index.ts:83-86`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L83-L86), [`ccc-server:source/ccci-stolaf-college/v1/deprecated.ts:30-35`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/deprecated.ts#L30-L35)).
- **Extras:**
  - A relative href, `GET {apiRoot}/a-to-z/extras` (default `https://stolaf.frogpond.tech/v1/a-to-z/extras`).
  - It is served by `appData.aToZExtras`, which proxies `https://stolaf.dev/AAO-React-Native/a-to-z.json` with a 1-day server cache and `Cache-Control` ([`ccc-server:source/ccci-stolaf-college/v1/app-data.ts:12-22`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/app-data.ts#L12-L22)).
  - That file is built from `data/a-to-z/*.yaml` as `{data: [{letter, values}]}`; it currently holds M → Moodle and T → TES.
  - Extras failures are swallowed and contribute nothing ([`source/features/more/query.ts:46-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/query.ts#L46-L53)).
- **Parsing** ([`source/features/more/parsers/a-z-extras.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/parsers/a-z-extras.ts)):
  - The outer shape is strict and throws if `az_nav.menu_items` or `data` is missing.
  - Each group is parsed on its own and malformed groups are dropped. If a non-empty list yields zero groups, it throws `every A–Z group was malformed`.
  - A group's title is the first character of `letter`.
  - Each value's label and url are trimmed:
    - A value with an empty label and an empty url is dropped.
    - A url starting with `/` is prefixed with `https://stolaf.edu`.
    - An invalid url or an empty label is dropped.
  - If there were input values but zero valid output values overall, it throws `every A–Z value was malformed`.
- **Merge** ([`source/features/more/parsers/merge.ts:6-25`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/parsers/merge.ts#L6-L25)):
  - Extras groups are merged into the upstream group with the same letter, and that group is re-sorted by `localeCompare` of the label.
  - A letter missing upstream is created and inserted in `localeCompare` order.
  - Empty extras groups are ignored.
  - Upstream group order and upstream link order within untouched groups are preserved.

### FAQs and banners
- **Endpoint:** `GET {apiRoot}/faqs`. The ccc-server handler `faqs` proxies `https://stolaf.dev/AAO-React-Native/faqs.json` with a 1-day cache ([`ccc-server:source/ccci-stolaf-college/v1/faqs.ts:6-11`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/faqs.ts#L6-L11)). That JSON is generated from [`data/faqs.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/faqs.yaml) as `{faqs: [...], text: legacyText}` ([`scripts/build-faqs.mjs:6-23`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/build-faqs.mjs#L6-L23)).
- **Bundled fallback:** the same file, bundled as `docs/faqs.json`. Fallback FAQs get `targets` defaulted to `[]`, `severity` to `notice` and `dismissable` to `true` ([`source/features/faqs/local-faqs.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/local-faqs.ts)).
- **Query:** key `['faqs']`, no staleTime, default retries. The `select` step normalizes the response ([`source/features/faqs/query.ts:17-43`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L17-L43)):
  - A non-object response yields the bundled fallback.
  - Otherwise each entry in `faqs` is normalized and filtered by `evaluateConditions`.
  - If **zero** FAQs survive, the bundled fallback FAQs are used.
  - `legacyText` is the response's `text` when it is a string; otherwise the bundled text.
- **Per-entry normalization** ([`source/features/faqs/query.ts:55-93`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L55-L93)):
  - `answer` is the first non-blank string of `answer`, `body` or `text`; `question` is the first of `question` or `title`. The entry is dropped if either is missing.
  - `id` is the first of `id` or `slug`; otherwise the question slugified (lower-cased, runs of non-`[a-z0-9]` become `-`, leading and trailing dashes trimmed); otherwise `faq-<index>`.
  - `targets` is the deduplicated union of the `targets` array, the `screens` array and a single `target` string.
  - `bannerTitle` is the metadata `bannerTitle`, falling back to the question.
  - `bannerText` is the metadata `bannerText`, then `summary`, then an auto summary. The auto summary strips Markdown images, links (keeping their text) and `` ` * _ > # ``, collapses whitespace, and is cut to 137 characters plus `…` when over 140.
  - `updatedAt` is kept when it is a non-blank string.
- **Metadata schema** ([`source/features/faqs/schema.ts:63-122`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/schema.ts#L63-L122)):
  - `bannerTitle` and `bannerText` are **required** non-empty strings. Other fields: `bannerCta` (or `ctaText`), `severity` (`notice`|`info`|`alert`, default `notice`), `icon`, `backgroundColor`, `foregroundColor`, `dismissable` (default true), `repeatInterval` and `conditions`.
  - If the metadata fails to parse, for example because `bannerTitle` is missing or `severity` is unknown, **all** metadata falls back to severity `notice`, dismissable true, and no conditions or repeat rule.
- **`repeatInterval`:** either a simple duration, `^(\d+)\s*(minute|minutes|min|hour|hours|day|days|week|weeks|m|h|d|w)$` (case-insensitive), or an ISO duration `P[nD][T[nH][nM][nS]]` with a positive total ([`source/features/faqs/schema.ts:132-206`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/schema.ts#L132-L206)).
- **Conditions** ([`source/features/faqs/conditions.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/conditions.ts)):
  - **Input:** a node or an array of nodes. A node is one of:
    - `{and: [...]}`, `{or: [...]}` or `{not: node}`;
    - a rule with `platform`/`platforms` (`ios`|`android`|`native`, case-insensitive; `native` matches either), `versionRange` (semver range, prereleases included), and `startDate`/`endDate` (anything `Date.parse` accepts);
    - an array nested inside a list, read as an implicit AND.
  - Empty rules and empty groups are dropped.
  - **Evaluation:**
    - No conditions → shown.
    - A top-level list is an **OR** (`some`).
    - A rule fails when the platform does not match, the version is outside the range (or the range is invalid), `now < startDate`, or `now > endDate`.
    - The version is the full app semver from `extra.fullVersion`; the platform is iOS.
  - Conditions are evaluated once per `select`, which is memoized per data, so a date window that opens or closes while data stays cached does not re-evaluate until the next fetch or re-select (inferred).
- **Server data today** ([`data/faqs.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/faqs.yaml)):
  - Legacy text: Support and Known Issues.
  - FAQ `support` targets `Faq`, which is not a banner target.
  - FAQ `sis-login-disabled` targets `Balances` and `SIS`; severity alert; colors `#fef3f2`/`#b42318`; not dismissable.

### FAQ banner selection and rendering ([`source/features/faqs/banner.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx))
- **`FaqBannerSlot`/`FaqBannerGroup(target)`:**
  - Renders nothing until FAQ data exists. Data failures never hide cached banners.
  - Matching FAQs are those whose `targets` include the target, in data order.
  - Dev banners targeting the screen, if the dev overlay is enabled (default `true`), are prepended. Dev banners whose id matches a server FAQ are skipped.
  - Banners stack with a 12 pt gap.
  - Each banner is interactive only if the screen provided `onPressFaq`: Home and Balances do; Support does not.
- **Single banner** (`FaqBanner`):
  - Dev banner matches win.
  - It is hidden when dismissed. A dismissal counts when the stored dismissal `version` equals the current version (`updatedAt`, otherwise `<question>::<answer.length>`) and the repeat interval has not yet elapsed since `dismissedAt`.
  - **Rendering:**
    - Container: radius 14, hairline border, 16 pt padding.
    - Header row: SF Symbol (18 pt, hidden from accessibility), title `bannerTitle ?? question` (16 pt semibold), and a 24×24 `×` dismiss button when `dismissable`.
    - Subtitle: `bannerText` (14/18) when present.
    - When interactive, a CTA row shows `bannerCta ?? 'Learn more'` (semibold, link color).
    - The `testID` is `faq-banner-<faqId|target|unknown>`.
  - **Palette by severity** ([`source/features/faqs/banner.tsx:254-288`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L254-L288)):
    - `notice`: border separator, icon `info.circle` (blue).
    - `info`: border system blue, icon `questionmark.circle`.
    - `alert`: border and link system red, icon `exclamationmark.circle`.
    - The background is the secondary grouped background unless `backgroundColor` overrides it. `foregroundColor` overrides both title and subtitle colors. `icon` overrides the symbol.
  - Tapping dismiss stops propagation and records `{version, dismissedAt: now}` under the FAQ's id.

### Contacts (Support buttons, Contacts screen)
- `contactsOptions` from [`source/features/directory/contacts-query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/directory/contacts-query.ts) is owned by the Directory area. Support uses only `title` and `phoneNumber`.

### Server routes (API Tester)
- `GET {apiRoot}/routes` returns `[{path, displayName, params}]`, built from the Koa router stack. `displayName` is the path without its leading `/vN/`, and the list is sorted by path ([`ccc-server:source/ccci-stolaf-college/index.ts:178-189`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L178-L189)).

### Source manifest (shared)
- `GET {apiRoot}/sources` is proxied from `https://stolaf.dev/AAO-React-Native/sources.json` with a 1-day cache ([`ccc-server:source/ccci-stolaf-college/v1/sources.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/sources.ts)).
- In the app the query key is `['data-sources','manifest']`, with `staleTime` 1 day, `networkMode: 'offlineFirst'`, `retry: false`, and the persisted copy kept after a failure ([`modules/data-sources/resolve.ts:45-66`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/resolve.ts#L45-L66)).

### Telemetry and Sentry
- **DSN:** `https://7f68e814c5c24c32a582f2ddc3d42b4c@o524787.ingest.sentry.io/5637838` ([`source/init/constants.ts:4-5`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/constants.ts#L4-L5)).
- **Init** ([`source/init/sentry.ts:19-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry.ts#L19-L50)):
  - `Sentry.init` always runs at module load.
  - Sending is enabled only when it is a reporting build *and* the user consents.
  - The native SDK is enabled only in reporting builds.
  - Sampling: traces 0.2, profiles 0.1. MetricKit is on; user interaction tracing is off; failed-request capture is on. Trace propagation targets are `localhost`, `frogpond.tech` and relative URLs. The integrations are navigation and Hermes profiling.
  - After init, if consented, `setUser({id: deviceId})` is called. The device id is a random UUID created on first ask.
- **Reporting build** ([`source/init/reporting-build.ts:10-11`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/reporting-build.ts#L10-L11)): `IS_PRODUCTION && !isChaos && !isUITesting && !isSimulator && !isDebugNativeBuild`.
- **Privacy options** ([`source/init/sentry-options.ts:39-83`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry-options.ts#L39-L83)):
  - `sendDefaultPii: false`.
  - Screenshot and view hierarchy are attached only for prerelease (TestFlight) builds.
  - Metrics and logs are enabled with logs origin `js`. Auto console logs are off, and native network breadcrumbs are off.
  - Each `beforeSend*` hook drops the item if the user has opted out at send time.
  - `beforeSend` also scrubs the event.
  - `beforeSendLog` strips `user.id`, `user.email`, `user.name`, `sentry.trace.parent_span_id` and the marker from logs marked `telemetry.anonymous`.
- **Scrubbing** ([`source/init/scrub.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/scrub.ts)):
  - URLs lose their query string and fragment, and `/users/<x>` becomes `/users/[username]`.
  - Breadcrumbs in categories `console`, `touch` and `ui.multiClick` are dropped.
  - Request breadcrumbs lose the `http.query` and `http.fragment` fields and have their URL scrubbed.
  - Spans get their description and the `url`, `http.url` and `url.full` fields scrubbed, and the query and fragment fields dropped.
  - Events lose `request.query_string` and `request.cookies`, have the request URL scrubbed and breadcrumbs re-scrubbed, and lose `contexts.app.device_app_hash`.
- **Catalog:** the closed set of events is [`source/features/telemetry/catalog.ts:58-108`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/catalog.ts#L58-L108), with destinations at lines 114-133.
  - Metrics (count 1, with attributes): `screen.view`, `calendar.filter.apply`, `map.search.empty`, `map.group.open`, `calendar.add_to_device`, `dictionary.edit.submit`, `app.launch`, `app_icon.change`, `open_links.change`, `radio_player.change`, `quick_action.toggle`, `radio.control`, `radio.station.browse`, `radio.action`, `radio.play.error`, `radio.stream.fallback`.
  - Logs: `api.failure` (warn) and `calendar.event.added` (info, anonymous, on a fresh scope).
  - Attribute types are closed: literal unions, numbers or branded strings, enforced at compile time. Public free text, which is only the calendar event title, is allowed solely on anonymous events.
  - `track()` never throws ([`source/features/telemetry/track.ts:10-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/track.ts#L10-L31)).
- **Screen views:** one `screen.view` is sent per change of route *pattern*: Expo Router segments joined with `/`, keeping `[param]` brackets so values are never sent. The root is `/` ([`source/features/telemetry/use-screen-views.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/use-screen-views.ts), `route-pattern.ts`).
- **Query failures:** every query-cache update whose action is `error` (after retries) produces one `api.failure` ([`source/features/telemetry/query-failures.ts:20-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/query-failures.ts#L20-L51)):
  - `source` is the first element of the query key when it is a string; otherwise `unknown`.
  - `kind`/`status` is `http`/HTTP status for `SourceFetchError` or ky `HTTPError`, `timeout`/0, `network`/0, or `other`/0.
- **Calendar events:** `addToCalendarEvents` always sends `calendar.add_to_device {result, source}`. On `saved` it also sends an anonymous `calendar.event.added {source, title}`. A source not in `stolaf`, `presence`, `ksto-schedule` or `krlx-schedule` is reported as `other` ([`source/features/telemetry/calendar-events.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/calendar-events.ts)).

## Persisted state

| Store / key | Medium | Shape and default | Affects |
|---|---|---|---|
| `telemetry-consent` (zustand persist v1) | `expo-sqlite/kv-store`, synchronous | `{enabled: true, deviceId: null}`; only `enabled` and `deviceId` are persisted | Support toggle, Sentry enabled flag, `setUser`, report routing. Opt-out sets `{enabled:false, deviceId:null}` and closes Sentry. Opt-in sets a new UUID and restarts Sentry after any pending close ([`source/features/telemetry/store.ts:35-62`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/store.ts#L35-L62), [`source/init/sentry.ts:57-67`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry.ts#L57-L67)) |
| `faq-banner-preferences` (zustand persist v1) | AsyncStorage | `{dismissed: {[faqId]: {version, dismissedAt}}}`, default `{}` | Banner dismissal ([`source/features/faqs/store.ts:22-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/store.ts#L22-L40)) |
| `developer-preferences` (zustand persist v1) | AsyncStorage | `{floatingButtonEnabled: false}` | DebugSwift floating button ([`source/features/developer/store.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/store.ts)) |
| `settings:server-address` | AsyncStorage ([`source/lib/storage.ts:54-62`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/storage.ts#L54-L62)) | string; empty means default; saved with a trailing `/` | API root at launch ([`source/init/api.ts:11-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/api.ts#L11-L21)); Carleton root is fixed |
| `DebugSwiftEnabled` | iOS `UserDefaults` | Bool, false | Whether DebugSwift starts at launch |
| Redux `settings.devModeOverride` | redux-persist | false | Dev-only UI, including the Developer tile and server discovery |
| React Query cache (`['a-z']`, `['faqs']`, `['data-sources','manifest']`, `['routes']`) | AsyncStorage persister; buster `<version>+<build>` | successful queries | Offline display of More and FAQs. The API test detail query has `gcTime: 0` |
| Dev banner store | **in memory only** | `{devBanners: [], enabled: true}` | Banner overlay; lost on restart |
| Chaos files `chaos-findings.jsonl`, `chaos-tape-<launch>.jsonl` | app Documents | JSON lines | Chaos runs only |

Reset Everything clears AsyncStorage, the query cache, redux-persist and the calendar DB, the SIS keychain item and the icon. It does not obviously clear the kv-store telemetry consent or DebugSwift's `UserDefaults` (inferred).

## Behaviors and edge cases

- **A–Z labels and URLs** are trimmed, root-relative URLs are made absolute against `https://stolaf.edu`, and one bad link never blanks the index. An index whose every value is bad throws, which shows the error view rather than a blank list.
- **Search** is accent-insensitive and matches inside any word. It is not a prefix-of-label match: "academic cal" matches nothing, because the needle must sit inside a single word (inferred from the word-split logic).
- **Credits** switch from two columns to one at `fontScale > 1.5`.
- **Version row** with a nil native version shows `unknown`. A local build whose build number equals the commit shows only two readings.
- **FAQ fallback:** an empty or malformed server FAQ list silently falls back to the bundled FAQs, and the fallback FAQs skip condition filtering.
- **Banner dismissal** is per FAQ id and per version. Editing `updatedAt` (or the question or answer length, when `updatedAt` is absent) re-shows a dismissed banner. A `repeatInterval` re-shows it once the interval since dismissal has elapsed.
- **Non-dismissable banners** draw no `×`.
- **Phone formatting** applies only to 10-digit numbers (11 with a leading 1); other numbers are shown as is.
- **Email bodies** are percent-encoded per RFC 6068 (spaces become `%20`, not `+`) ([`source/components/send-email.ts:87-115`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts#L87-L115)).
- **Report text fields** are trimmed. An empty name or email is omitted from both the Sentry feedback and the email body.
- **Chaos guards:** under chaos, `openUrl`, `Linking.openURL`, `Share.share` and `composeEmail` open nothing. Each records an `out-of-app` finding instead.
- **HtmlContent** ([`modules/html-content/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/html-content/index.tsx)): any navigation to a URL other than `about:`/`data:` or the `baseUrl` is stopped, the WebView goes back, and the URL opens through `openUrl`.
- **Markdown** ([`modules/markdown/markdown.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/markdown/markdown.tsx)):
  - Uses the GitHub flavor.
  - `$…$` is rendered literally (LaTeX math is off).
  - Body, list and blockquote text is 17 pt.
  - Colors are dynamic system colors (label, link, secondarySystemBackground, separator).
  - Links open through `openUrl`.
- **Notice module:**
  - `describeError` uses the Error message, else the string itself, else `Something went wrong.`
  - `listState` decides what a list screen shows, in this order ([`modules/notice/list-state.ts:12-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/list-state.ts#L12-L26)):
    - Saved data wins over an error.
    - An error with no data shows the error.
    - A query paused while the device is offline is `offline`.
    - A pending query is `loading`.
    - Otherwise the list is shown.
- **Telemetry route patterns** keep the brackets of dynamic segments (`/dictionary/[word]`) and never include param values.
- **Sentry consent changes** are serialized: opting in waits for any in-flight `Sentry.close()`.

## Accessibility

- **About version row:** has the `isButton` trait and hint `Shows the build number and commit`. The whole row is the hit area ([`app/about/index.tsx:98-104`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L98-L104)). Its label and value read as one element starting with `App Version`.
- **About page dots:** one accessibility element with label `Page` and value `N of M`, for example `1 of 3` ([`source/features/about/card-carousel.tsx:49-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/card-carousel.tsx#L49-L56)).
- **About credits:** at accessibility text sizes (`fontScale > 1.5`), names get one per row so words are not broken.
- **About logo:** `accessibilityIgnoresInvertColors`.
- **Rows:** `external` rows carry the link trait instead of button and draw `arrow.up.right`. `push` rows draw `chevron.right`. `action` rows are tinted with no accessory ([`source/components/rows.tsx:56-97`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/rows.tsx#L56-L97)).
- **Support emergency buttons:** labels `Call PubSafe`, `Call SARN`, `Call 911`. A button is disabled (not hidden) while its number is unknown.
- **Report a Problem toolbar:** buttons labelled `Close Screen` and `Submit`.
- **FAQ banner:**
  - The dismiss button is labelled `Dismiss FAQ banner` with the button role. It is 24 pt with a 10 pt hit slop, giving a 44 pt target.
  - The severity icon is hidden from accessibility.
  - The card has the button role only when interactive.
  - In the presentational banner, the dismiss button is hidden from accessibility unless an `onDismiss` handler is given.
- **Debug viewer:** primitive values are selectable text.
- **DebugSwift floating button:** label `DebugSwift`, button trait.
- **Dynamic Type:** About uses text styles throughout (title2, subheadline, headline, body). The FAQ card title is a fixed 17 pt React Native `Text` and the banner text uses fixed 16/14 pt sizes; React Native default font scaling applies (inferred).
- **Chaos oracle accessibility warnings** ([`uitests/Chaos/ChaosOracle.swift:221-245`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosOracle.swift#L221-L245)). These are warnings, not failures:
  - Any button, link, switch, tab, segmented control or slider with an empty label.
  - Any target narrower or shorter than 44 pt, except text and search fields, switches, bar items, the Back button, the sheet grabber and an allow-list.
- **Identifiers used by tests:** `screen-about`, `screen-support`, `screen-contributing`, `screen-notices`, `screen-developer`, `faq-card-<id>`, `faq-banner-<id>`, `faq-banner-preview-<id>`, `component-library-context-menu`, `chaos.findings`, `chaos.network`, `chaos.vocab`, `chaos.fatal-boundary`, `chaos.canary-target`.

## Platform and environment differences

- **Dev mode:** shown when `isDebugBuild()` or the persisted `devModeOverride` is on. It reveals the Developer tile and the dev Home messages, and enables mDNS discovery.
- **DebugSwift:** exists only in Debug native builds that were not launched with `--uitesting` or `--chaos`.
- **Sentry sending:** happens only in reporting builds, meaning a Release bundle on a physical device, launched by a person, not chaos, UI tests, a simulator or a debug native build.
  - Screenshots and the view hierarchy are attached only for prerelease versions (`isDebugBuild()`, TestFlight).
  - The Report screen's `Sentry is disabled` alert appears in every non-reporting build.
  - With `APP_MODE=mocked`, `sentry.mock.ts` replaces Sentry, and the consent toggle only updates the store.
- **Launch arguments** ([`modules/launch-arguments/ios/LaunchArgumentsModule.swift:36-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/launch-arguments/ios/LaunchArgumentsModule.swift#L36-L56)):
  - `--uitesting` serves fixtures and hides LogBox toasts.
  - `--record-fixtures`.
  - `--chaos`, with `--chaos-seed <n>`, `--chaos-launch <n>`, `--chaos-replay`, `--chaos-fault-rate <0..1>` (default 0.25) and `--chaos-profile fuzz|session`.
  - `--reset-state`.
  - `--uitest-reset-channel <dir>`.
  - Under chaos, LogBox is uninstalled ([`source/init/logbox.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/logbox.ts)).
- **URL schemes:** production `AllAboutOlaf://`, development variant `AllAboutOlafDev://` ([`app.config.ts:30-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app.config.ts#L30-L41)). Every route here can be deep-linked.
- **A–Z jump rail:** the section index label is native on iOS 26+ only.
- **Dark mode:**
  - All colors are dynamic system colors.
  - The About logo uses the dark preview of the icon.
  - The API tester WebView CSS has a `prefers-color-scheme: dark` block.
- **iPad and landscape:** the FAQ banner slot measures height at the proposed width so it wraps correctly in landscape ([`source/features/faqs/banner.tsx:217-240`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L217-L240)).

### Chaos harness (what it exercises, and its oracle)

**App side, active only under `--chaos`.** It is imported first in [`app/_layout.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx) and installed by `installChaos` ([`source/chaos/install.ts:35-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/install.ts#L35-L53)).

- **Fetch wrapper** ([`source/chaos/fetch.ts:121-192`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/fetch.ts#L121-L192)):
  - Every JS `fetch` is keyed `"<launch> <METHOD> <url without a numeric _ param> #<occurrence>"`.
  - Requests to blocked URLs (the OleCard sign-in page, the PaperCut host) fail with `TypeError('Network request failed')` ([`source/chaos/blocked.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/blocked.ts)).
- **Fuzz profile** ([`source/chaos/faults.ts:31-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/faults.ts#L31-L51)). With probability `faultRate`, a request is faulted:
  - Half of faults are **mutations**: one JSON array, string, number or boolean is changed to another value of the same type ([`source/chaos/mutate.ts:82-101`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/mutate.ts#L82-L101)):
    - arrays become `[]`, the first element only, or 200 elements;
    - strings become `''`, `'lefse '`×400, an emoji, Arabic text or Zalgo text;
    - numbers become 0, -1 or 2147483647;
    - booleans are flipped.
  - The other half are spread evenly over latency (500–8000 ms), HTTP 500, HTTP 404, network failure, an empty body, a malformed body (`{"chaos":` prefix) and a truncated body (first half).
- **Session profile** ([`source/chaos/faults.ts:69-89`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/faults.ts#L69-L89)):
  - 3% of online requests start an offline window of 5–30 s, during which every request fails.
  - 5% of the remaining requests are faulted: 40% latency, 30% HTTP 500, 30% mutation.
  - A hidden `chaos.network` view is labelled `online`/`offline`.
- **Recording and replay:**
  - Every answer is taped to `chaos-tape-<launch>.jsonl`, with a `pending` line first so a kill leaves a mark ([`source/chaos/tape.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/tape.ts)).
  - Replay serves answers from the tape. A missing entry is a `divergence` finding and a network error. A pending entry never resolves.
  - Binary bodies (non-text content types) pass through live and are never mutated or taped.
  - Randomness is seeded Mulberry32 with `launchSeed(seed, launch)` ([`source/chaos/random.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/random.ts)).
- **Probe** ([`source/chaos/probe.ts:42-79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/probe.ts#L42-L79)):
  - Fatal JS errors, render errors reaching `ExceptionsManager`, unhandled promise rejections and every `console.error` become findings.
  - Fatals are swallowed rather than crashing the app.
- **Stall watch:** a 250 ms interval that fires more than 1000 ms late becomes a `stall` finding. The first tick, and stalls overlapping an AppState change, are ignored ([`source/chaos/stall.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/stall.ts)).
- **Findings:** written to `chaos-findings.jsonl` with kind, message, stack, ISO time, launch and ms since load. The kinds `fatal`, `unhandled-rejection` and `divergence` are *stopping* ([`source/chaos/findings.ts:30-35`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/findings.ts#L30-L35)).
- **Guard** ([`source/chaos/guard.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/guard.tsx)):
  - A root error boundary draws `NoticeView` with title `Render Error` and the error message, under identifier `chaos.fatal-boundary`.
  - Three 1×1, opacity-0.02 hidden views:
    - the **beacon** `chaos.findings`, labelled with the first stopping finding as `<kind>: <message>`, or `none`;
    - `chaos.network`;
    - `chaos.vocab`, the sorted, deduplicated set of up to 100 received JSON strings (3–40 characters, containing a letter, no newline), joined by U+001F.
- **Out-of-app guards:** `Linking.openURL` and `Share.share` are replaced with recorders. `Share.share` resolves as if the sheet was dismissed.

**Test side** (`uitests/Chaos/`):

- **Monkey actions** ([`uitests/Chaos/ChaosAction.swift:7-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosAction.swift#L7-L49)):
  - Fuzz weights: tap 55, scroll 15, type 8, back 10, openRoute 7, background 3, rotate 2.
  - Session weights: tap 60 (58 with rotate), scroll 17, type 8, back 10, background 3, kill 2, rotate 0 (2 with rotate).
  - A session never opens routes by chance. It teleports by in-app URL only after 40 steps without a new screen title, and only to top-level routes.
- **Text and targets:**
  - Typed text comes from `chaosStrings`: empty, `olaf`, emoji, RTL, Zalgo, a long string, an HTML script tag, a SQL injection, whitespace and `%s%n%x`.
  - Session typing uses the app's vocab, whole or as a prefix.
  - Target and route picks are weighted by `1/(1+uses)`.
  - The routes come from `ChaosRoutes.all`, generated from `app/` minus `chaos-*` and `developer/*` ([`scripts/chaos-routes.mjs:13-16`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/chaos-routes.mjs#L13-L16)).
- **Oracle** ([`uitests/Chaos/ChaosOracle.swift:158-199`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosOracle.swift#L158-L199)). It takes one accessibility snapshot per step and stops the run on:
  - (a) the beacon labelled anything other than `none`, reported as `js: <finding>`;
  - (b) an error screen, meaning an element with identifier `router_error_message` or `chaos.fatal-boundary`, or the label `A problem occurred while showing places.`;
  - (c) no snapshot, reported as `hang: no accessibility snapshot`;
  - (d) the app not running, reported as `native crash`;
  - (e) a screen with nothing to press for 15 s that escapes (rotate, drag, swipe) cannot leave, reported as `hang: nothing to press for 15 seconds`;
  - (f) after a launch, no beacon element, reported as `probe silent`.
- **Warnings** (non-stopping): `dead end` (Back changed nothing 3 times), `no escape hatch`, `escaped the app`, `system alert`, `stuck spinner` (spinner still up 20 s after an offline window ends), `unlabelled` and `small target`.
- **Exit codes:** 0 for clean, 1 for a finding, 2 for not started ([`uitests/Chaos/README.md`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/README.md)).

## Requirements

- **INFO-001** [MUST] The Home tile `More` opens `/more`, titled `More`. _Verify:_ `MoreScreen.mounted` (nav bar `More`); manual. _Source:_ [`source/features/views.ts:158-164`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L158-L164), [`app/more/index.tsx:85`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L85)
- **INFO-002** [MUST] More lists A–Z link groups as inset-grouped sections titled by letter, with rows that open the link URL externally (or in-app per preference). _Verify:_ manual. _Source:_ [`app/more/index.tsx:58-74`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L58-L74)
- **INFO-003** [MUST] More search is debounced by 200 ms and matches when any word of a label contains the lower-cased, accent-stripped query; groups with no matches are hidden. _Verify:_ [`source/features/more/__tests__/helpers.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/__tests__/helpers.test.ts). _Source:_ [`source/features/more/helpers.ts:17-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/helpers.ts#L17-L28), [`app/more/index.tsx:21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L21)
- **INFO-004** [MUST] More with no matches shows `No results found for "<query>"`, or `No results found.` when the query is empty. _Verify:_ manual. _Source:_ [`app/more/index.tsx:52-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L52-L56)
- **INFO-005** [MUST] More shows a loading view on first load and `Couldn’t Load` with `Try Again` on error; pull-to-refresh refetches. _Verify:_ manual. _Source:_ [`app/more/index.tsx:27-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L27-L50)
- **INFO-006** [MUST] The A–Z upstream is fetched directly from `https://wp.stolaf.edu/wp-json/site-data/sidebar/a-z` (as resolved from the manifest, falling back to the bundled manifest) with a 10 s timeout. _Verify:_ manual (network log). _Source:_ [`source/features/more/query.ts:33-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/query.ts#L33-L44), [`modules/data-sources/fetch-source.ts:3,26-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/fetch-source.ts#L3)
- **INFO-007** [MUST] A–Z extras are fetched from `{apiRoot}/a-to-z/extras`; a failure fetching extras does not fail the index. _Verify:_ manual. _Source:_ [`source/features/more/query.ts:46-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/query.ts#L46-L53)
- **INFO-008** [MUST] A–Z values have their labels and URLs trimmed; root-relative URLs are prefixed with `https://stolaf.edu`; invalid URLs or empty labels are dropped. _Verify:_ `merge.test.ts` "resolves root-relative urls", "drops entries whose url is unusable". _Source:_ [`source/features/more/parsers/a-z-extras.ts:18-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/parsers/a-z-extras.ts#L18-L31)
- **INFO-009** [MUST] A malformed A–Z group is dropped while valid groups remain; a non-empty list in which every group, or every value, is malformed is an error. _Verify:_ `a-z-extras.test.ts`. _Source:_ [`source/features/more/parsers/a-z-extras.ts:50-64`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/parsers/a-z-extras.ts#L50-L64)
- **INFO-010** [MUST] Extras merge into the matching letter and the group is re-sorted by label; a letter missing upstream is created in sorted position. _Verify:_ `merge.test.ts`. _Source:_ [`source/features/more/parsers/merge.ts:6-25`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/parsers/merge.ts#L6-L25)
- **INFO-011** [MUST] The A–Z query is cached under key `a-z` and persisted to disk for offline display, invalidated on app version or build change. _Verify:_ manual (airplane mode relaunch). _Source:_ [`source/features/more/query.ts:13-15`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/query.ts#L13-L15), [`source/init/tanstack-query.ts:115-147`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts#L115-L147)
- **INFO-012** [MUST] On iOS 26+, each A–Z section contributes its letter to the native section index rail. _Verify:_ manual. _Source:_ [`app/more/index.tsx:61`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L61), [`source/lib/section-index-label.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/section-index-label.ts)
- **INFO-013** [MUST] Home menu → `About` opens `/about`, titled `About`, with identifier `screen-about`. _Verify:_ `ModuleAboutTests` (via route). _Source:_ [`app/index.tsx:214-216`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L214-L216), [`app/about/index.tsx:71-73`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L71-L73)
- **INFO-014** [MUST] The About header shows the current app icon preview (light or dark per scheme), `All About Olaf`, and the intro sentence. _Verify:_ manual. _Source:_ [`app/about/index.tsx:75-93`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L75-L93), [`source/features/about/logo.tsx:22-38`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/logo.tsx#L22-L38)
- **INFO-015** [MUST] The About version row first reads `App Version` with the native version, or `unknown` when unavailable. _Verify:_ `version.test.ts`; `ModuleAboutTests.testTheStoryOpensOnItsNewestEraAndSwipesToTheNext` (reveals version). _Source:_ [`source/features/about/version.ts:23-36`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/version.ts#L23-L36)
- **INFO-016** [MUST] Each tap anywhere on the version row advances cyclically through `App Version` → `App Build` (if present) → `App Commit` (if present and different from the build). _Verify:_ `version.test.ts`; manual tap. _Source:_ [`app/about/index.tsx:95-108`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L95-L108)
- **INFO-017** [MUST] The version row has the button trait and hint `Shows the build number and commit`. _Verify:_ manual VoiceOver. _Source:_ [`app/about/index.tsx:102-103`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L102-L103)
- **INFO-018** [MUST] The `Our story` section pages horizontally one era per page, opening on `🏡 October 2017 — Today`, followed by `🧱 July 2016 — September 2017` and `🏗 2014`. _Verify:_ `ModuleAboutTests.testTheStoryOpensOnItsNewestEraAndSwipesToTheNext`; `credits.test.ts` (timeline). _Source:_ [`source/features/about/timeline.ts:12-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/timeline.ts#L12-L28), [`source/features/about/card-carousel.tsx:43-103`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/card-carousel.tsx#L43-L103)
- **INFO-019** [MUST] Page dots under the story are one accessibility element labelled `Page` with value `N of 3`, and follow swipes. _Verify:_ `ModuleAboutTests.testTheStoryOpensOnItsNewestEraAndSwipesToTheNext`. _Source:_ [`source/features/about/card-carousel.tsx:48-68`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/card-carousel.tsx#L48-L68)
- **INFO-020** [MUST] An unknown or not-yet-reported scroll position counts as the first card. _Verify:_ `card-index.test.ts`. _Source:_ [`source/features/about/card-index.ts:5-8`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/card-index.ts#L5-L8)
- **INFO-021** [MUST] The `Contributors` section appears above `Acknowledgements`, each listing its fixed, alphabetical names with no duplicates across the two. _Verify:_ `ModuleAboutTests.testTheCreditsStackAndPrivacyAndLegalOpen`; `credits.test.ts`. _Source:_ [`source/features/about/credits.ts:23-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/credits.ts#L23-L49), [`app/about/index.tsx:52-55`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L52-L55)
- **INFO-022** [MUST] Credit names lay out in two columns read down-left then down-right at `fontScale <= 1.5`, and one per row above that. _Verify:_ `credits.test.ts` (`inTwoColumns`, `creditRows`). _Source:_ [`source/features/about/credits.ts:6-20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/credits.ts#L6-L20)
- **INFO-023** [MUST] The About rows `Privacy` and `Legal` push screens titled `Privacy` and `Legal`, and Back returns to About. _Verify:_ `ModuleAboutTests.testTheCreditsStackAndPrivacyAndLegalOpen`. _Source:_ [`app/about/index.tsx:137-140`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/index.tsx#L137-L140)
- **INFO-024** [MUST] Privacy renders the bundled privacy policy Markdown (from [`data/privacy.md`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/privacy.md)) with no network request. _Verify:_ manual. _Source:_ [`app/about/privacy.tsx:7-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/privacy.tsx#L7-L28)
- **INFO-025** [MUST] Legal renders the MIT License for `Copyright (c) 2018 StoDevX`, the St. Olaf non-sponsorship sentence, and the Google and Apple trademark notices. _Verify:_ manual. _Source:_ [`app/about/legal.tsx:16-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/about/legal.tsx#L16-L31)
- **INFO-026** [MUST] Markdown links in Privacy, Legal and FAQs open through the app's URL opener. _Verify:_ manual. _Source:_ [`modules/markdown/markdown.tsx:68-70`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/markdown/markdown.tsx#L68-L70)
- **INFO-027** [MUST] Markdown renders `$` literally (no math) and uses 17 pt body text with dynamic system colors. _Verify:_ manual. _Source:_ [`modules/markdown/markdown.tsx:25-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/markdown/markdown.tsx#L25-L58)
- **INFO-028** [MUST] Home menu → `Support` opens `/support`, titled `Support`, with identifier `screen-support` on its Form. _Verify:_ `SupportScreen.host` (no test uses it); manual. _Source:_ [`app/index.tsx:208-213`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L208-L213), [`app/support/index.tsx:62-72`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L62-L72)
- **INFO-029** [MUST] Support shows three emergency buttons `PubSafe`, `SARN`, `911`, with accessibility labels `Call PubSafe`, `Call SARN`, `Call 911`. _Verify:_ manual. _Source:_ [`app/support/index.tsx:54-94`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L54-L94)
- **INFO-030** [MUST] The PubSafe and SARN buttons take their numbers from the contacts whose `title` is exactly `PubSafe` / `SARN`, and are disabled until a number is known; `911` is always enabled. _Verify:_ manual (offline first launch). _Source:_ [`app/support/index.tsx:50-58,87`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L50-L58)
- **INFO-031** [MUST] Tapping an emergency button shows the alert `Call <title>` with the formatted number and `Cancel` / `Call`; `Call` dials `tel:<number>`. _Verify:_ manual. _Source:_ [`source/components/call-phone.ts:9-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/call-phone.ts#L9-L49)
- **INFO-032** [MUST] On a device that cannot dial, `Call` shows `Apologies, we couldn't call that number` with `Darn` and `Copy number`. _Verify:_ manual (simulator). _Source:_ [`source/components/call-phone.ts:21-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/call-phone.ts#L21-L28), [`source/components/open-or-offer-copy.ts:21-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/open-or-offer-copy.ts#L21-L31)
- **INFO-033** [MUST] Phone numbers of 10 digits (or 11 with a leading 1) display as `(AAA) BBB-CCCC`, prefixed with `+1 ` when the 1 is present. _Verify:_ jest for call-phone (outside scope); manual. _Source:_ [`source/components/call-phone.ts:30-42`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/call-phone.ts#L30-L42)
- **INFO-034** [MUST] Support rows `FAQs` → `/faq` and `Send Feedback` → `/report-problem`. _Verify:_ manual. _Source:_ [`app/support/index.tsx:96-102`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L96-L102)
- **INFO-035** [MUST] Support shows a toggle `Share anonymous usage and crash data`, on by default, reflecting the persisted consent. _Verify:_ `store.test.ts`; manual. _Source:_ [`source/features/telemetry/consent-toggle.tsx:8-17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/consent-toggle.tsx#L8-L17)
- **INFO-036** [MUST] Support shows FAQ banners targeted at `SettingsRoot` above its form, as non-interactive cards with no `Learn more`. _Verify:_ `banner.test.tsx` "renders as a non-interactive card…"; manual. _Source:_ [`app/support/index.tsx:69`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/index.tsx#L69), [`source/features/faqs/banner.tsx:104`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L104)
- **INFO-037** [MUST] `/support/notices` (title `Notices`) lists, in data order, FAQs whose targets include `Home`, `Balances` or `SettingsRoot`, each row titled with `bannerTitle`. _Verify:_ `notices.test.ts`. _Source:_ [`app/support/notices.tsx:33-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx#L33-L58), [`source/features/faqs/notices.ts:11-13`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/notices.ts#L11-L13)
- **INFO-038** [MUST] Tapping a notice opens `/faq` with `faqId` set to that notice's id. _Verify:_ manual. _Source:_ [`app/support/notices.tsx:52`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx#L52)
- **INFO-039** [MUST] Notices with no qualifying FAQs shows `No Notices` / `Nothing needs your attention right now.` with icon `bell.slash`. _Verify:_ manual. _Source:_ [`app/support/notices.tsx:35-43`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx#L35-L43)
- **INFO-040** [MUST] Notices shows an error only when no FAQ data has ever loaded; a failed refetch keeps the cached list. _Verify:_ manual. _Source:_ [`app/support/notices.tsx:27-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/support/notices.tsx#L27-L31)
- **INFO-041** [MUST] `/faq` is titled `FAQs` and shows one card per FAQ with the question as the bold title and the answer as Markdown. _Verify:_ manual. _Source:_ [`app/faq.tsx:51-64,106-108`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L51-L64)
- **INFO-042** [MUST] When `faqId` is given, the matching FAQ card gets an accent-colored border. _Verify:_ manual (`faq-card-<id>`). _Source:_ [`app/faq.tsx:32-34,107`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L32-L34)
- **INFO-043** [MUST] When there are no FAQs but legacy text exists, the FAQ screen renders the legacy Markdown instead. _Verify:_ manual. _Source:_ [`app/faq.tsx:70-104`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L70-L104)
- **INFO-044** [MUST] With no FAQs and no legacy text, the FAQ screen shows `No FAQs` / `There aren’t any FAQs to show right now.` with a `Try Again` action. _Verify:_ manual. _Source:_ [`app/faq.tsx:81-90`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L81-L90)
- **INFO-045** [MUST] The FAQ screen supports pull-to-refresh and shows loading and `Couldn’t Load` states. _Verify:_ manual. _Source:_ [`app/faq.tsx:73-79,96`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L73-L79)
- **INFO-046** [MUST] FAQs are fetched from `{apiRoot}/faqs`, which ccc-server proxies from `https://stolaf.dev/AAO-React-Native/faqs.json` with a one-day cache. _Verify:_ manual. _Source:_ [`source/features/faqs/query.ts:17-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L17-L21), [`ccc-server:source/ccci-stolaf-college/v1/faqs.ts:6-11`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/faqs.ts#L6-L11)
- **INFO-047** [MUST] A non-object response, or one in which zero FAQs survive normalization and conditions, falls back to the FAQs and legacy text bundled in the app. _Verify:_ manual (server stub). _Source:_ [`source/features/faqs/query.ts:23-43`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L23-L43)
- **INFO-048** [MUST] An FAQ entry needs a non-blank answer (`answer`/`body`/`text`) and question (`question`/`title`), or it is dropped. _Verify:_ manual. _Source:_ [`source/features/faqs/query.ts:60-65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L60-L65)
- **INFO-049** [MUST] An FAQ id is `id`, else `slug`, else the slugified question, else `faq-<index>`. _Verify:_ manual. _Source:_ [`source/features/faqs/query.ts:67,138-147`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L67)
- **INFO-050** [MUST] FAQ targets are the deduplicated union of `targets`, `screens` and `target`. _Verify:_ manual. _Source:_ [`source/features/faqs/query.ts:107-136`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L107-L136)
- **INFO-051** [MUST] When no banner text is given, it is the answer stripped of Markdown with whitespace collapsed, truncated to 137 characters plus `…` when longer than 140. _Verify:_ manual. _Source:_ [`source/features/faqs/query.ts:149-164`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/query.ts#L149-L164)
- **INFO-052** [MUST] Banner metadata requires non-empty `bannerTitle` and `bannerText`; if metadata fails validation, severity defaults to `notice`, dismissable to true, and conditions and repeat are ignored. _Verify:_ manual. _Source:_ [`source/features/faqs/schema.ts:63-122`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/schema.ts#L63-L122)
- **INFO-053** [MUST] FAQ conditions: an empty or absent list shows the FAQ; a top-level list is OR; `and`/`or`/`not` nest; a rule requires all of its platform, semver range (prereleases included) and date window. _Verify:_ `conditions.test.ts`. _Source:_ [`source/features/faqs/conditions.ts:19-79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/conditions.ts#L19-L79)
- **INFO-054** [MUST] An invalid semver range in a condition rule makes that rule false. _Verify:_ manual. _Source:_ [`source/features/faqs/conditions.ts:56-67`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/conditions.ts#L56-L67)
- **INFO-055** [MUST] The platform condition `native` matches iOS and Android; platform names are case-insensitive. _Verify:_ manual. _Source:_ [`source/features/faqs/conditions.ts:160-183,218-224`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/conditions.ts#L160-L183)
- **INFO-056** [MUST] `repeatInterval` accepts `<n> minute(s)|min|m|hour(s)|h|day(s)|d|week(s)|w` (case-insensitive) or ISO `P[nD][T[nH][nM][nS]]` with a positive total. _Verify:_ manual. _Source:_ [`source/features/faqs/schema.ts:132-206`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/schema.ts#L132-L206)
- **INFO-057** [MUST] A screen with a banner target shows every FAQ targeting it, stacked 12 pt apart, in data order; nothing is shown when none match or no data has loaded. _Verify:_ `banner.test.tsx` FaqBannerGroup. _Source:_ [`source/features/faqs/banner.tsx:175-213`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L175-L213)
- **INFO-058** [MUST] Cached banners keep showing when a background refetch fails. _Verify:_ `banner.test.tsx` "keeps showing cached banner(s)…". _Source:_ [`source/features/faqs/banner.tsx:80-87,180-185`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L80-L87)
- **INFO-059** [MUST] A banner shows the severity icon, `bannerTitle` (or the question), optional `bannerText`, and for dismissable FAQs a `×` button labelled `Dismiss FAQ banner`. _Verify:_ `banner.test.tsx`. _Source:_ [`source/features/faqs/banner.tsx:110-166`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L110-L166)
- **INFO-060** [MUST] A banner is interactive (button role plus a CTA reading `bannerCta` or `Learn more`) only where the host screen routes taps; tapping calls back with that banner's own id. _Verify:_ `banner.test.tsx` "calls onPressOverride…", "renders as a non-interactive card…", "calls onPressFaq with each banner's own id". _Source:_ [`source/features/faqs/banner.tsx:104-166,206`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L104-L166)
- **INFO-061** [MUST] Tapping a Home or Balances banner opens `/faq?faqId=<id>`. _Verify:_ manual. _Source:_ [`app/index.tsx:244-246`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L244-L246), [`source/features/sis/balances.tsx:55`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/sis/balances.tsx#L55)
- **INFO-062** [MUST] Severity palettes: `notice` has a separator border and `info.circle`; `info` has a blue border and `questionmark.circle`; `alert` has a red border and red link with `exclamationmark.circle`; `backgroundColor`, `foregroundColor` and `icon` override them. _Verify:_ Component Library → FAQ Banners (manual). _Source:_ [`source/features/faqs/banner.tsx:254-371`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L254-L371)
- **INFO-063** [MUST] Dismissing a banner hides it and persists `{version, dismissedAt}` under its id; it stays hidden across launches. _Verify:_ `banner.test.tsx` "dismisses…", "stays hidden when this version…". _Source:_ [`source/features/faqs/store.ts:22-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/store.ts#L22-L40)
- **INFO-064** [MUST] A dismissed banner reappears when its version (`updatedAt`, otherwise `question::answer.length`) changes. _Verify:_ `banner.test.tsx` "shows again once the FAQ is updated…". _Source:_ [`source/features/faqs/store.ts:19-20`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/store.ts#L19-L20), [`source/features/faqs/banner.tsx:89-96`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L89-L96)
- **INFO-065** [MUST] A dismissed banner with a repeat interval reappears once the interval since dismissal has passed, and not before. _Verify:_ `banner.test.tsx` "with a repeat interval of a day". _Source:_ [`source/features/faqs/banner.tsx:373-379`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L373-L379)
- **INFO-066** [MUST] The banner dismiss control presents at least a 44 pt touch target (24 pt plus 10 pt slop). _Verify:_ manual. _Source:_ [`source/features/faqs/banner.tsx:381-382,396-402`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L381-L382)
- **INFO-067** [MUST] Report a Problem opens as a modal titled `Report a Problem` from Home menu `Feedback`, Support `Send Feedback`, Contributing `Report a Problem`, and screen error fallbacks. _Verify:_ manual. _Source:_ [`app/_layout.tsx:188`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L188), [`app/index.tsx:224-231`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L224-L231), [`source/components/screen-error-boundary.tsx:47-48`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/screen-error-boundary.tsx#L47-L48)
- **INFO-068** [MUST] The Report form has `Contact (optional)` (Name, Email), `Description` (multi-line, placeholder `What's the problem? What did you expect?`), and `Images (optional)`. _Verify:_ manual. _Source:_ [`app/report-problem.tsx:150-176`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L150-L176)
- **INFO-069** [MUST] The Report toolbar has `Close Screen` (xmark), which dismisses, and `Submit` (paperplane), which is disabled when the trimmed description is empty, while sending, or while images are being picked. _Verify:_ `report-problem-screen.test.tsx` "holds Submit while picked images are still loading". _Source:_ [`app/report-problem.tsx:133-147`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L133-L147)
- **INFO-070** [MUST] Two quick Submit taps send exactly one report. _Verify:_ `report-problem-screen.test.tsx` "sends one report for two quick taps". _Source:_ [`app/report-problem.tsx:76-89`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L76-L89)
- **INFO-071** [MUST] Up to 3 images can be attached; `Add Image` reads `Adding Images…` while picking and is disabled at 3. _Verify:_ manual. _Source:_ [`source/components/image-attachments-section.tsx:60-64`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/image-attachments-section.tsx#L60-L64), [`source/components/use-image-attachments.ts:7`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/use-image-attachments.ts#L7)
- **INFO-072** [MUST] Attached images are re-encoded as JPEG (quality 0.7), long edge capped at 2048 px, with EXIF removed. _Verify:_ jest for use-image-attachments (outside scope); manual. _Source:_ [`source/components/use-image-attachments.ts:14-52`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/use-image-attachments.ts#L14-L52)
- **INFO-073** [MUST] An attached image row (`Image N`, `Tap to remove`) asks `Remove this image?` on tap and removes on a full trailing swipe `Remove`. _Verify:_ manual. _Source:_ [`source/components/image-attachments-section.tsx:25-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/image-attachments-section.tsx#L25-L58)
- **INFO-074** [MUST] With sharing on in a reporting build, Submit sends Sentry feedback with the message, trimmed name and email (omitted when blank), images `image-N.jpg` (`image/jpeg`), and device and app tags, then closes. _Verify:_ `submit.test.ts`; `attachments.test.ts`; `report-problem-screen.test.tsx` "closes once the report is sent". _Source:_ [`source/features/support/report-problem/submit.ts:29-74`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/submit.ts#L29-L74), `attachments.ts:11-18`
- **INFO-075** [MUST] A sent report carries no device ID, breadcrumbs or device app hash, and has its own trace. _Verify:_ `submit.test.ts`. _Source:_ [`source/features/support/report-problem/submit.ts:45-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/submit.ts#L45-L53)
- **INFO-076** [MUST] In a non-reporting build, Submit alerts `Sentry is disabled` / `Problem reporting only works in App Store and TestFlight builds.` and stays open. _Verify:_ `report-problem-screen.test.tsx` "says so, and stays open…". _Source:_ [`app/report-problem.tsx:119-125`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L119-L125)
- **INFO-077** [MUST] With sharing off, Submit does not read the images and offers `Sharing is off` with `Cancel` / `Send by Email`. _Verify:_ `report-problem-screen.test.tsx` "offers email without reading the images…". _Source:_ [`app/report-problem.tsx:53-86`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L53-L86)
- **INFO-078** [MUST] `Send by Email` composes to `allaboutolaf@frogpond.tech`, subject `All About Olaf problem report`, body = message plus `Name:`/`Email:` lines, with the images attached, and closes only if the email was handed off. _Verify:_ `submit.test.ts` reportEmail; `report-problem-screen.test.tsx` "offers email, with the images…", "stays open when the email is abandoned". _Source:_ [`app/report-problem.tsx:60-69`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L60-L69), `submit.ts:77-88`
- **INFO-079** [MUST] Email with images and no Apple Mail account shows `Images cannot be attached` with `Cancel` / `Send Without Images`. _Verify:_ manual. _Source:_ [`source/components/send-email.ts:69-84`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts#L69-L84)
- **INFO-080** [MUST] An image that cannot be read alerts `Could not attach images`, sends nothing, and re-enables Submit. _Verify:_ `attachments.test.ts` "fails rather than attach nothing"; manual. _Source:_ [`app/report-problem.tsx:91-102`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L91-L102)
- **INFO-081** [MUST] Closing Report while images are being read sends nothing. _Verify:_ `report-problem-screen.test.tsx` "sends nothing when the screen closes…". _Source:_ [`app/report-problem.tsx:104-107`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/report-problem.tsx#L104-L107)
- **INFO-082** [MUST] Home menu → `Contributing` opens `/contributing`, titled `Contributing`, with identifier `screen-contributing`. _Verify:_ `ContributingScreen.host` (unused); manual. _Source:_ [`app/index.tsx:217-222`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/index.tsx#L217-L222), [`app/contributing/index.tsx:39-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contributing/index.tsx#L39-L41)
- **INFO-083** [MUST] Contributing sections appear in this order with these rows: `Send feedback` (`Report a Problem`), `Other questions?` (`Email us`), `We have source code` (blurb plus `All About Olaf`, `ccc-server`), `OpenStreetMap` (blurb plus row), `Data sources`. _Verify:_ manual. _Source:_ [`app/contributing/index.tsx:43-95`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contributing/index.tsx#L43-L95)
- **INFO-084** [MUST] Source rows open `https://github.com/StoDevX/AAO-React-Native` and `https://github.com/frog-pond/ccc-server`; OpenStreetMap opens `https://www.openstreetmap.org/`. _Verify:_ manual. _Source:_ [`app/contributing/index.tsx:15-16,59-81`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contributing/index.tsx#L15-L16)
- **INFO-085** [MUST] Data sources list 8 entries in fixed order, each with its `provides` detail and a unique https URL. _Verify:_ `data-sources.test.ts`. _Source:_ [`source/features/contributing/data-sources.ts:11-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/contributing/data-sources.ts#L11-L53)
- **INFO-086** [MUST] `Email us` opens a mail to `allaboutolaf@frogpond.tech`, subject `Support: All About Olaf`, with a body footer `----- Please do not edit below here -----` and device and app version lines. _Verify:_ manual. _Source:_ [`source/features/support/open-email.ts:5-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/open-email.ts#L5-L21)
- **INFO-087** [MUST] When no mail client can open, the app shows `Apologies, we couldn't open an email client` with `Darn` / `Copy addresses`. _Verify:_ manual. _Source:_ [`source/components/send-email.ts:15-25`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts#L15-L25)
- **INFO-088** [MUST] `mailto:` query values are percent-encoded per RFC 6068, so spaces become `%20`. _Verify:_ jest send-email (outside scope). _Source:_ [`source/components/send-email.ts:87-115`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts#L87-L115)
- **INFO-089** [SHOULD] `/contacts` shows the Important Contacts grid titled `Contacts`, with pull-to-refresh, and opens `/directory/named/[title]` on tap. _Verify:_ manual (deep link). _Source:_ [`app/contacts.tsx:15-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contacts.tsx#L15-L44)
- **INFO-090** [MUST] Telemetry consent defaults to on; the device ID is created on first request and kept across launches. _Verify:_ `store.test.ts`. _Source:_ [`source/features/telemetry/store.ts:35-62`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/store.ts#L35-L62)
- **INFO-091** [MUST] Turning sharing off forgets the device ID and closes Sentry, including native; turning it on makes a new ID and restarts Sentry after any close completes. _Verify:_ `store.test.ts`; `sentry.test.ts` setTelemetryConsent. _Source:_ [`source/init/sentry.ts:57-67`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry.ts#L57-L67)
- **INFO-092** [MUST] Consent is readable synchronously at launch, before Sentry starts, so an opted-out user sends nothing from the first moment. _Verify:_ `store.test.ts` "has an opted-out choice the moment the store loads"; `sentry.test.ts` "an opted-out person starts…". _Source:_ [`source/features/telemetry/store.ts:12-18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/store.ts#L12-L18)
- **INFO-093** [MUST] Sentry sends only from reporting builds: production bundle, not chaos, not UI testing, not a simulator, not a debug native build. _Verify:_ `sentry.test.ts` "sends nothing", "does not start the native SDK". _Source:_ [`source/init/reporting-build.ts:10-11`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/reporting-build.ts#L10-L11), [`source/init/sentry.ts:22-33`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry.ts#L22-L33)
- **INFO-094** [MUST] Anything queued before an opt-out is dropped at send time (events, transactions, metrics, logs). _Verify:_ `sentry-options.test.ts` "drops anything sent after an opt-out". _Source:_ [`source/init/sentry-options.ts:45-81`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry-options.ts#L45-L81)
- **INFO-095** [MUST] Sentry sends no default PII, no console logs, and no native network breadcrumbs; the only user field is the device ID. _Verify:_ `sentry-options.test.ts`; `sentry.test.ts` "with the device ID as the only user field". _Source:_ [`source/init/sentry-options.ts:50-67`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry-options.ts#L50-L67), [`source/init/sentry.ts:46-49`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry.ts#L46-L49)
- **INFO-096** [MUST] Screenshots and the view hierarchy are attached only for prerelease builds. _Verify:_ `sentry-options.test.ts`. _Source:_ [`source/init/sentry-options.ts:57-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry-options.ts#L57-L58)
- **INFO-097** [MUST] Touch interaction tracing is off. _Verify:_ `sentry.test.ts` "does not trace touches". _Source:_ [`source/init/sentry.ts:37-38`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry.ts#L37-L38)
- **INFO-098** [MUST] URLs sent to Sentry drop their query and fragment, and `/users/<name>` becomes `/users/[username]`, in breadcrumbs, spans and event requests. _Verify:_ `scrub.test.ts`. _Source:_ [`source/init/scrub.ts:19-70`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/scrub.ts#L19-L70)
- **INFO-099** [MUST] Breadcrumbs of category `console`, `touch` and `ui.multiClick` are dropped; events lose their query string, cookies and `device_app_hash`. _Verify:_ `scrub.test.ts`. _Source:_ [`source/init/scrub.ts:29-103`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/scrub.ts#L29-L103)
- **INFO-100** [MUST] Each visible route change sends one `screen.view` metric whose `route` is the file-path pattern with `[param]` brackets, never values. _Verify:_ `use-screen-views.test.ts`; `route-pattern.test.ts`. _Source:_ [`source/features/telemetry/use-screen-views.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/use-screen-views.ts), `route-pattern.ts`
- **INFO-101** [MUST] Every query that finally errors sends one `api.failure` log with `source` (the key head, or `unknown`), `kind` (`http`|`network`|`timeout`|`other`) and `status` (the HTTP status, else 0). _Verify:_ `query-failures.test.ts`. _Source:_ [`source/features/telemetry/query-failures.ts:14-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/query-failures.ts#L14-L51)
- **INFO-102** [MUST] Metric events are counted once with their attributes; `api.failure` is a warn log; anonymous events go on a fresh scope with the device ID and span link stripped. _Verify:_ `track.test.ts`; `sentry-options.test.ts` "strips the device ID…". _Source:_ [`source/features/telemetry/track.ts:10-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/track.ts#L10-L31), [`source/init/sentry-options.ts:16-25`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/sentry-options.ts#L16-L25)
- **INFO-103** [MUST] Telemetry never breaks a screen: a failure inside Sentry is swallowed. _Verify:_ `track.test.ts` "swallows a failure…". _Source:_ [`source/features/telemetry/track.ts:27-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/track.ts#L27-L30)
- **INFO-104** [MUST] Telemetry attributes are restricted to the closed catalog; free text such as a calendar event title appears only on the anonymous `calendar.event.added`. _Verify:_ `catalog.type-test.ts` (tsc). _Source:_ [`source/features/telemetry/catalog.ts:58-170`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/catalog.ts#L58-L170)
- **INFO-105** [MUST] Add to Calendar sends `calendar.add_to_device {result, source}`; a save also sends anonymous `calendar.event.added {source, title}`; unknown sources are reported as `other`. _Verify:_ `calendar-events.test.ts`. _Source:_ [`source/features/telemetry/calendar-events.ts:14-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/calendar-events.ts#L14-L40)
- **INFO-106** [DEV] The Developer tile and `/developer` are available only in dev mode (debug build or the persisted dev-mode override). _Verify:_ manual. _Source:_ [`source/features/views.ts:209-216`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L209-L216), [`source/lib/use-is-dev-mode.ts:9-12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-is-dev-mode.ts#L9-L12)
- **INFO-107** [DEV] Developer lists `Reset Everything`, `Components`, `API Tester`, `Bon Appetit Picker`, `Banner Builder`, `Debug`, `Send a Sentry Message`, `Send a Sentry Exception`. _Verify:_ manual. _Source:_ [`source/features/developer/developer.tsx:56-65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/developer.tsx#L56-L65)
- **INFO-108** [DEV] `Reset Everything` confirms (`Nope!` / `Reset it!`), then clears persisted caches, settings, the calendar DB and SIS keychain credentials, resets the icon, and restarts. _Verify:_ manual. _Source:_ [`source/features/developer/developer.tsx:12-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/developer.tsx#L12-L21), [`source/lib/refresh.ts:7-23`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/refresh.ts#L7-L23)
- **INFO-109** [DEV] The Sentry test actions alert `Sentry button pressed` in dev mode and `Sent an event to Sentry.` otherwise. _Verify:_ manual. _Source:_ [`source/features/developer/developer.tsx:32-52`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/developer.tsx#L32-L52)
- **INFO-110** [DEV] Server URL: an empty value or a valid http(s) URL can be saved; anything else shows `Invalid URL!` (disabled); saving persists the value (trailing `/` ensured) and restarts the app, which then uses it as the API root. _Verify:_ manual. _Source:_ [`source/features/developer/server-url.tsx:12-79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/server-url.tsx#L12-L79), [`source/lib/storage.ts:56-59`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/storage.ts#L56-L59), [`source/init/api.ts:11-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/api.ts#L11-L21)
- **INFO-111** [DEV] Local ccc-server instances advertised over Bonjour `_ccc-server._tcp` appear under `Local Servers` as `http://<addr>:<port><path or /v1/>`; tapping fills the field; vanished services disappear. _Verify:_ `use-server-discovery.test.ts`. _Source:_ [`source/features/developer/use-server-discovery.ts:24-68`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/use-server-discovery.ts#L24-L68)
- **INFO-112** [DEV] The DebugSwift section exists only when DebugSwift is available; it offers `Enable DebugSwift`, and while that is on, `Open DebugSwift` and `Floating Button`. _Verify:_ `debugswift-section.test.tsx`. _Source:_ [`source/features/developer/debugswift-section.tsx:30-90`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/debugswift-section.tsx#L30-L90)
- **INFO-113** [DEV] When DebugSwift is switched off but still running, the footer reads `DebugSwift stays on until the app restarts.` _Verify:_ `debugswift-section.test.tsx`. _Source:_ [`source/features/developer/debugswift-section.tsx:72-73`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/debugswift-section.tsx#L72-L73)
- **INFO-114** [DEV] The floating-button preference defaults to off, persists across launches, and is applied after hydration and on each change, drawn as the Old Main Retro icon. _Verify:_ `floating-button.test.ts`. _Source:_ [`source/features/developer/floating-button.ts:14-69`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/floating-button.ts#L14-L69)
- **INFO-115** [DEV] API Tester lists server routes grouped by first path segment; typing a path and pressing Search opens its detail. _Verify:_ manual. _Source:_ [`app/developer/api-test/index.tsx:47-89`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/api-test/index.tsx#L47-L89), [`source/features/developer/api-test/query.ts:15-30`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/api-test/query.ts#L15-L30)
- **INFO-116** [DEV] API Tester detail fetches `{apiRoot}/<path lower-cased and trimmed>` uncached and shows: an error text, `Route Not Found`, loading, `Empty Response`, plain text, highlighted JSON, or (with `Parse as JSON`) a tree. _Verify:_ `parse-body.test.ts`; manual. _Source:_ [`app/developer/api-test/detail.tsx:19-104`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/api-test/detail.tsx#L19-L104)
- **INFO-117** [DEV] Bon Appétit Picker accepts digits only and shows `No Café ID` until an id is entered, then that café's menu. _Verify:_ manual. _Source:_ [`app/developer/bon-app-picker.tsx:10-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/bon-app-picker.tsx#L10-L51)
- **INFO-118** [DEV] Banner Builder previews the banner live as fields change; `Apply Banner to App` makes it appear on its target screens (default `Home`) until restart. _Verify:_ manual. _Source:_ [`app/developer/banner-builder.tsx:61-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/banner-builder.tsx#L61-L128), [`source/features/faqs/dev-banner-store.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/dev-banner-store.ts)
- **INFO-119** [DEV] Dev banners take priority over server FAQs with the same id or target, and are prepended to a screen's banner group. _Verify:_ manual. _Source:_ [`source/features/faqs/banner.tsx:27-44,188-194`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/banner.tsx#L27-L44)
- **INFO-120** [DEV] `Export as YAML` shares a `faqs:` YAML entry that includes the current `updatedAt` and only the optional fields that are set. _Verify:_ manual. _Source:_ [`app/developer/banner-builder.tsx:34-59,122-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/banner-builder.tsx#L34-L59)
- **INFO-121** [DEV] The Debug viewer shows Redux state; arrays read `Array(N)`, objects are drillable, strings over 20 characters are truncated with `…`, and an empty collection shows `Nothing found.` _Verify:_ `describe-value.test.ts`; `get-at-key-path.test.ts`. _Source:_ `source/features/developer/debug/*`
- **INFO-122** [DEV] Debug screen titles are `Debug` at the root and `.<lastKey>` below it. _Verify:_ manual. _Source:_ [`app/developer/debug/[...keyPath].tsx:12-16`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/debug/[...keyPath].tsx#L12-L16)
- **INFO-123** [DEV] Component Library offers Badges, Buttons (with an adjustable playground sheet), Colors, Context Menus, FAQ Banners and Rows. _Verify:_ `button-playground.test.ts`; manual. _Source:_ [`app/developer/component-library/index.tsx:11-18`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/developer/component-library/index.tsx#L11-L18)
- **INFO-124** [MUST] `LoadingView` reads `Loading…` by default; `LoadErrorView` reads `Couldn’t Load`, shows the error message (or `Something went wrong.`) and has `Try Again`. _Verify:_ `LoadingView.test.tsx`; `NoticeView.test.tsx`. _Source:_ [`modules/notice/loading.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/loading.tsx), [`modules/notice/notice.tsx:70-99`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx#L70-L99)
- **INFO-125** [MUST] List screens using `listState` show saved data over errors, show `offline` only when the query is paused and the device is offline, and show loading only for a first load. _Verify:_ `list-state.test.ts`. _Source:_ [`modules/notice/list-state.ts:12-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/list-state.ts#L12-L26)
- **INFO-126** [MUST] `HtmlContent` keeps the WebView on its document and opens tapped links externally via `openUrl`. _Verify:_ manual. _Source:_ [`modules/html-content/index.tsx:15-48`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/html-content/index.tsx#L15-L48)
- **INFO-127** [DEV] Under `--chaos`, every JS fetch is wrapped: seeded faults are injected (fuzz: rate `--chaos-fault-rate`, default 0.25; session: offline windows plus 5% faults) and every answer is taped per launch. _Verify:_ `faults.test.ts`; `fetch.test.ts`; `tape.test.ts`. _Source:_ [`source/chaos/fetch.ts:121-192`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/fetch.ts#L121-L192), `faults.ts`
- **INFO-128** [DEV] A chaos replay answers from the launch's tape; an untaped request is a `divergence` finding plus a network error. _Verify:_ `fetch.test.ts`. _Source:_ [`source/chaos/fetch.ts:142-160`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/fetch.ts#L142-L160)
- **INFO-129** [DEV] Chaos never reaches the OleCard sign-in page or the PaperCut host. _Verify:_ `blocked.test.ts`. _Source:_ [`source/chaos/blocked.ts:18-26`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/blocked.ts#L18-L26)
- **INFO-130** [DEV] Under chaos, opening URLs, sharing and composing email are suppressed and recorded as `out-of-app` findings. _Verify:_ `linking-guard.test.ts`; `share-guard.test.ts`; `out-of-app.test.ts`. _Source:_ [`source/chaos/linking-guard.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/linking-guard.ts), `share-guard.ts`, [`modules/open-url/open-url.ts:56-59`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/open-url/open-url.ts#L56-L59), [`source/components/send-email.ts:43-47`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/send-email.ts#L43-L47)
- **INFO-131** [DEV] Under chaos, fatal errors, unhandled rejections, `console.error` and JS stalls over 1 s are recorded to `chaos-findings.jsonl`; the first stopping finding labels the hidden `chaos.findings` beacon (otherwise `none`). _Verify:_ `probe.test.ts`; `findings.test.ts`; `stall.test.ts`; `guard.test.tsx`. _Source:_ [`source/chaos/probe.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/probe.ts), `findings.ts`, `stall.ts`, `guard.tsx`
- **INFO-132** [DEV] Under chaos, a render error shows `Render Error` with the message under identifier `chaos.fatal-boundary` instead of crashing. _Verify:_ `guard.test.tsx`; `ChaosCanaryTests.testFindsAJsFatal`. _Source:_ [`source/chaos/guard.tsx:60-86`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/chaos/guard.tsx#L60-L86)
- **INFO-133** [DEV] Outside chaos, `/chaos-crash` and `/chaos-canary-targets` redirect to Home; under chaos they throw `chaos canary` and show a 20×20 unlabelled button, respectively. _Verify:_ `ChaosCanaryTests.testFindsAJsFatal`, `testWarnsOfAnUnlabelledSmallTarget`. _Source:_ [`app/chaos-crash.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/chaos-crash.tsx), [`app/chaos-canary-targets.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/chaos-canary-targets.tsx)
- **INFO-134** [DEV] The chaos oracle stops the run on a non-`none` beacon, an error screen, a missing snapshot, a native crash, or a 15 s inescapable screen, and warns on unlabelled or sub-44 pt controls. _Verify:_ `ChaosCanaryTests.*`; `ChaosTargetCheckTests`. _Source:_ [`uitests/Chaos/ChaosOracle.swift:158-245`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosOracle.swift#L158-L245)
- **INFO-135** [DEV] A launch without `--chaos` has no beacon, so the oracle reports `probe silent`. _Verify:_ `ChaosCanaryTests.testABlindProbeIsReported`. _Source:_ [`uitests/Chaos/ChaosOracle.swift:178-181`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosOracle.swift#L178-L181)
- **INFO-136** [DEV] Under chaos and UI testing, LogBox is removed or hidden so it cannot cover the app. _Verify:_ `logbox.test.ts`. _Source:_ [`source/init/logbox.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/logbox.ts)
- **INFO-137** [DEV] Every non-developer, non-chaos route in `app/` is in the chaos route table. _Verify:_ [`scripts/chaos-routes.test.mjs`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/chaos-routes.test.mjs) (outside scope); `ChaosSessionTests.testTeleportsOnlyToScreensThatNeedNothingPassedIn`. _Source:_ [`scripts/chaos-routes.mjs:13-16`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/scripts/chaos-routes.mjs#L13-L16), [`uitests/Chaos/ChaosRoutes.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosRoutes.swift)

## Existing test evidence

| Test | What it proves | Requirements |
|---|---|---|
| [`uitests/ModuleAboutTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleAboutTests.swift) `testTheStoryOpensOnItsNewestEraAndSwipesToTheNext` | About mounts via `/about`; the version row exists; `Our story`; first era on screen; dots read `1 of 3`, then `2 of 3` after a swipe | INFO-013, 015, 018, 019 |
| [`uitests/ModuleAboutTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleAboutTests.swift) `testTheCreditsStackAndPrivacyAndLegalOpen` | Contributors above Acknowledgements; Privacy and Legal push their screens and Back returns | INFO-021, 023 |
| [`uitests/Screens/AboutScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/AboutScreen.swift) | Page object (route, page dots, version by `App Version` prefix) | — |
| [`uitests/Screens/MoreScreen.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/MoreScreen.swift), `SupportScreen.swift`, `ContributingScreen.swift` | Page objects only; **no test uses them** | — |
| [`uitests/Chaos/ChaosTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosTests.swift) `ChaosCanaryTests.testFindsAJsFatal` | A render error under chaos stops the oracle with `chaos canary` | INFO-132, 133, 134 |
| … `testABlindProbeIsReported` | Without `--chaos`, the oracle reports `probe silent` | INFO-135 |
| … `testATeleportKeepsTheAppRunning`, `testAKillKeepsTheSavedSettings`, `testTapsTheRightPlaceInLandscape`, `testTapsPastTheIconChangeAlert`, `testLeavesASheetInPortraitAndEscapesItInLandscape` | Monkey mechanics (teleport without relaunch, kill keeps settings, landscape taps, SpringBoard alert dismissal, sheet escape) | INFO-134 |
| … `testWarnsOfAnUnlabelledSmallTarget` | `unlabelled` and `small target` warnings fire once each | INFO-133, 134 |
| [`uitests/Chaos/ChaosTargetCheckTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosTargetCheckTests.swift) | Which targets get accessibility warnings | INFO-134 |
| [`uitests/Chaos/ChaosSessionTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Chaos/ChaosSessionTests.swift), `ChaosWeightingTests.swift` | Action weights, session typing, spinner watch, novelty, teleport routes, weighted pick | INFO-127, 137 |
| [`source/features/more/__tests__/helpers.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/__tests__/helpers.test.ts) | Search filter (word contains, case, accents, empty) | INFO-003 |
| [`source/features/more/__tests__/a-z-extras.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/__tests__/a-z-extras.test.ts) | Group and value malformation handling | INFO-009 |
| [`source/features/more/__tests__/merge.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/more/__tests__/merge.test.ts) | Relative URL resolution, bad entry drop, merge, sort, insert | INFO-008, 010 |
| [`source/features/about/__tests__/version.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/__tests__/version.test.ts) | Version readings | INFO-015, 016 |
| [`source/features/about/__tests__/credits.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/__tests__/credits.test.ts) | Columns, accessibility layout, alphabetical and unique, timeline | INFO-018, 021, 022 |
| [`source/features/about/__tests__/card-index.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/about/__tests__/card-index.test.ts) | Card index fallback | INFO-020 |
| [`source/features/faqs/__tests__/banner.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/__tests__/banner.test.tsx) | Dismiss, persisted dismissal, version change, repeat interval, interactivity, stale cache, per-banner id | INFO-036, 057–060, 063–065 |
| [`source/features/faqs/__tests__/conditions.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/__tests__/conditions.test.ts) | Platform, nested groups, date windows, not/or | INFO-053 |
| [`source/features/faqs/__tests__/notices.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/faqs/__tests__/notices.test.ts) | Notice selection and order | INFO-037 |
| [`source/features/support/report-problem/__tests__/report-problem-screen.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/__tests__/report-problem-screen.test.tsx) | Submit gating, double tap, close-while-reading, close on send, disabled build, email fallback | INFO-069, 070, 074, 076–078, 081 |
| [`source/features/support/report-problem/__tests__/submit.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/__tests__/submit.test.ts) | Sentry feedback payload and tags, attachments, own scope, stripping, opt-out, email body, disabled build | INFO-074, 075, 078 |
| [`source/features/support/report-problem/__tests__/attachments.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/support/report-problem/__tests__/attachments.test.ts) | JPEG naming, read failure | INFO-074, 080 |
| [`source/features/contributing/__tests__/data-sources.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/contributing/__tests__/data-sources.test.ts) | Unique names, provides, https | INFO-085 |
| [`source/features/telemetry/__tests__/store.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/__tests__/store.test.ts) | Consent defaults, ID lifecycle, synchronous load | INFO-035, 090–092 |
| [`source/features/telemetry/__tests__/track.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/__tests__/track.test.ts) | Metric, log, anonymous scope, swallow errors | INFO-102, 103 |
| [`source/features/telemetry/__tests__/use-screen-views.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/__tests__/use-screen-views.test.ts), `route-pattern.test.ts` | Screen view counting and pattern | INFO-100 |
| [`source/features/telemetry/__tests__/query-failures.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/__tests__/query-failures.test.ts) | Failure classification and subscription | INFO-101 |
| [`source/features/telemetry/__tests__/calendar-events.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/__tests__/calendar-events.test.ts) | Calendar telemetry | INFO-105 |
| [`source/features/telemetry/catalog.type-test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/telemetry/catalog.type-test.ts) | Compile-time catalog closure | INFO-104 |
| [`source/init/__tests__/sentry.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/__tests__/sentry.test.ts) | Non-reporting build sends nothing, user ID, no touch tracing, consent toggling | INFO-091–093, 095, 097 |
| [`source/init/__tests__/sentry-options.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/__tests__/sentry-options.test.ts) | Prerelease attachments, logs, PII, anonymous stripping, breadcrumbs, scrub, opt-out drop | INFO-094–096, 098, 102 |
| [`source/init/__tests__/scrub.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/__tests__/scrub.test.ts) | URL, breadcrumb, span and event scrubbing | INFO-098, 099 |
| [`source/init/__tests__/logbox.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/__tests__/logbox.test.ts) | LogBox hidden or removed | INFO-136 |
| [`source/features/developer/__tests__/debugswift-section.test.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/__tests__/debugswift-section.test.tsx) | DebugSwift section | INFO-112, 113 |
| [`source/features/developer/__tests__/floating-button.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/__tests__/floating-button.test.ts) | Floating button store and sync | INFO-114 |
| [`source/features/developer/__tests__/use-server-discovery.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/__tests__/use-server-discovery.test.ts) | mDNS URL building, removal, cleanup | INFO-111 |
| [`source/features/developer/api-test/util/__tests__/parse-body.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/api-test/util/__tests__/parse-body.test.ts) | Body classification | INFO-116 |
| [`source/features/developer/component-library/lib/__tests__/button-playground.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/component-library/lib/__tests__/button-playground.test.ts) | Playground modifiers | INFO-123 |
| [`source/features/developer/debug/__tests__/describe-value.test.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/developer/debug/__tests__/describe-value.test.ts), `get-at-key-path.test.ts` | Debug viewer helpers | INFO-121 |
| `modules/notice/__tests__/*` | LoadingView, NoticeView, LoadErrorView, describeError, listState | INFO-124, 125 |
| `source/chaos/__tests__/*` (blocked, faults, fetch, findings, guard, install, linking-guard, mutate, network, out-of-app, probe, random, share-guard, stall, tape, vocab) | Chaos internals | INFO-127–133 |

**Requirements with no automated coverage:** INFO-001, 002, 004–007, 011, 012, 014, 017, 024–034, 038–052, 054–056, 061, 062, 066–068, 071–073, 079, 082–084, 086–089, 106–110, 115, 117–120, 122, 126. The More, Support, Contributing, Notices, FAQ screen and Report-a-Problem UI flows have **no XCUITest** at all; the More, Support and Contributing page objects exist but are unused.

## Open questions

1. **FAQ and More screens hide cached data after a failed refetch.** Both check `isError` before data ([`app/faq.tsx:77`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/faq.tsx#L77), [`app/more/index.tsx:27`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/more/index.tsx#L27)). In React Query v5, a failed background refetch sets `isError` while keeping `data`. Notices and banners deliberately do the opposite. Is replacing the list with `Couldn’t Load` intended?
2. **Unreachable screens.** `/support/notices` and `/contacts` are not linked from any screen. `SupportScreen.swift` describes Support as including "Notices", and [`app/contacts.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/contacts.tsx) says it is "for the Help group on home", but neither entry point exists. Should a rewrite add the links, or drop the routes?
3. **Banner Builder targets and messaging.** `FAQ_TARGET_SCREENS` is entirely commented out, so Banner Builder's `Target Screens` section is empty and every applied banner targets `Home` only. Its alert text says the banner "will persist" and points to "Settings > Dev > Dev Banner Overlay", but the dev banner store is in-memory and no such clear or toggle UI exists. `useDevBannerStore.enabled` defaults to `true` and nothing toggles it.
4. **Strict metadata schema drops valid fields.** An FAQ with valid `conditions` but no `bannerTitle` or `bannerText`, or with a misspelled `severity`, loses *all* metadata, including conditions and `dismissable: false`. A condition-gated notice could then show everywhere and be dismissable. Is the all-or-nothing behavior intended?
5. **Server data in the legacy `SIS` target.** [`data/faqs.yaml`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/faqs.yaml) targets `SIS`, which is not in `FaqTarget`. It is harmless but untyped. The `support` FAQ targets `Faq`, which draws no banner.
6. **When conditions are evaluated.** Conditions are evaluated in `select`, so a `startDate`/`endDate` boundary crossed while data is cached and unchanged may not take effect until the next fetch or select re-run (inferred; React Query memoizes select by data reference).
7. **`faqId` highlight does not scroll.** The highlighted FAQ card is not scrolled into view; with many FAQs the highlight may be off-screen.
8. **What Reset Everything leaves behind.** It does not appear to clear the telemetry consent and device ID (kv-store), the DebugSwift `UserDefaults`, or the server URL if it lives outside AsyncStorage. `setItem` in [`source/lib/storage.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/storage.ts) likely uses AsyncStorage, so the server URL probably is cleared (inferred).
9. **The `ctaText` alias.** It is accepted as an alias for `bannerCta`, but the Banner Builder YAML export writes only `bannerCta`.
10. **`trackedOpenUrl` ignores its `id`.** No telemetry is sent for Contributing link taps despite the name ([`modules/open-url/open-url.ts:69-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/open-url/open-url.ts#L69-L71)).
11. **A–Z behavior depends on WordPress.** The A–Z upstream is fetched from WordPress directly. If St. Olaf blocks or changes it, the More screen fails entirely, because extras alone are not shown. The bundled manifest pins the URL if the manifest cannot be fetched.
12. **The Sentry test alert keys off the wrong flag.** The Developer screen's Sentry alert keys off dev mode, not `IS_REPORTING_BUILD`. A Release build with the dev-mode override shows "Sent an event…" even when Sentry is disabled, for example on a simulator.

---

[← 01. App shell, home screen, navigation and deep links](Spec-01-app-shell-and-navigation) · [Spec index](Spec-00-Index) · [03. Dining menus →](Spec-03-menus)
