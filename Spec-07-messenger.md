# 07. Olaf Messenger (the Mess)

[← 06. Building hours, campus map and transit](Spec-06-hours-map-transit) · [Spec index](Spec-00-Index) · [08. Student services: Balances, Course Catalog, Student Work, stoPrint, St. Olaf login →](Spec-08-student-services)

The Olaf Messenger ("the Mess") is a reader for St. Olaf's student newspaper, built on the paper's WordPress REST API. Its front page has two views. **By Issue** groups every post into printed issues and draws each one as a hand-drawn folded broadsheet tile. The newest issue sits on top as a large tile that shows its lead story in columns. Tiles collect coffee or tea stains as the reader opens that issue's stories. **Latest** shows the newest stories, and can be narrowed to one print section with that section's column chips. An issue opens as its own front page: a lead story, a sideways shelf per print section, then a "More" grid. The story reader is set in a serif on warm "paper" colours. It picks a layout per column: article, horoscopes, poem, comic/artwork image, puzzle (PuzzleMe), Spotify playlist, recipe checklist, or photo/short-story feature. Further pieces are a zoom image viewer, a Contact page (built from the paper's About page), a staff directory with per-person pages, a Crossword column page, and a Customize sheet. The sheet sets the stain kind, the tone of the issue tiles' photos, and whether Photo stories are forced dark. All data comes straight from `olafmessenger.com` under the published manifest. ccc-server has a cached, allow-listed proxy of the same API that the published manifest does not currently use.

## Source map

- Routes: [`app/messenger/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/messenger/index.tsx), `about.tsx`, `column.tsx`, `crosswords.tsx`, `image.tsx`, `issue.tsx`, `issue-section.tsx`, `story.tsx`, `staff/index.tsx`, `staff/[id].tsx`, `customize/_layout.tsx`, `customize/index.tsx`; root stack options in [`app/_layout.tsx:131-150,187`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L131-L150).
- Screens/views: [`source/features/mess/front-page-screen.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx), `latest-page.tsx`, `section-page.tsx`, `column-screen.tsx`, `crosswords-screen.tsx`, `issue-screen.tsx`, `issue-page.tsx`, `issue-section-screen.tsx`, `issue-grid.tsx`, `issue-unavailable.tsx`, `story-screen.tsx`, `story-header.tsx`, `quiet-header.tsx`, `story-blocks.tsx`, `story-list.tsx`, `story-lookup-notice.tsx`, `series-row.tsx`, `author-card.tsx`, `byline-avatar.tsx`, `horoscopes-view.tsx`, `poem-view.tsx`, `image-view.tsx`, `image-viewer.tsx`, `gallery-view.tsx`, `feature-view.tsx`, `playlist-view.tsx`, `spotify-embed.tsx`, `recipe-view.tsx`, `photo-caption.tsx`, `remote-photo.tsx`, `chip.tsx`, `about-screen.tsx`, `staff-screen.tsx`, `mess-page.tsx`, `page-notice.tsx`, `next-page-row.tsx`, `issue-stains-row.tsx`, `photo-tone-row.tsx`.
- State/data: [`source/features/mess/query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts), `store.ts`, `palette.ts`, `types.ts`, `use-column-width.ts`, `use-mess-issues.ts`, `use-mess-story.ts`, `use-open-story.ts`.
- Pure logic: `source/features/mess/lib/*.ts` (about, alt, blocks, byline, feature, filter, fixtures, front-view, gallery, glyph-grid, horoscopes, issue-grid, issues, keys, layout, markdown, opening, paging, photo-story, playlist, poem, posts, profiles, prose, puzzle, recipe, row-glyph, series, shelves, spotify, srcset, staff, wp-root, zodiac).
- Native modules: `modules/mess-issue-tile/**` (SwiftUI tile), `modules/double-tap/**` (used by the zoom viewer), `modules/touch-claim/**` (not used by the Mess; noted only), [`modules/touchable/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/touchable/index.tsx) (not used by the Mess).
- Shared pieces used here: [`source/components/zoom-image-viewer.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/zoom-image-viewer.tsx), [`source/components/sheet-close-button.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/sheet-close-button.tsx), [`source/lib/use-dismiss-once.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-dismiss-once.ts), [`source/lib/infinite-data.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/infinite-data.ts), [`source/init/tanstack-query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts), `modules/data-sources/{resolve,fetch-source}.ts`, [`modules/notice/notice.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/notice/notice.tsx), `source/features/news/{sources,store}.ts`, [`source/features/views.ts:122-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L122-L128) (home tile), [`source/lib/sheet-dismissal.ts:17`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/sheet-dismissal.ts#L17).
- Manifest: [`data/sources.yaml:10-14`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/sources.yaml#L10-L14), [`modules/data-sources/bundled.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/bundled.json).
- Server: [`ccc-server:source/ccci-stolaf-college/v1/mess.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/mess.ts), [`ccc-server:source/ccci-stolaf-college/index.ts:141-147`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L141-L147), [`ccc-server:source/ccci-stolaf-college/v1/news.ts:52-60`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/news.ts#L52-L60) (legacy feed).
- Tests: [`uitests/ModuleNewsTests.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/ModuleNewsTests.swift), [`uitests/Screens/MessFrontPage.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/MessFrontPage.swift), `MessIssueScreen.swift`, `MessStoryScreen.swift`, `MessCustomizeScreen.swift`, [`uitests/TestIdentifiers.swift:479-649`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/TestIdentifiers.swift#L479-L649); Jest `source/features/mess/__tests__/*.test.ts(x)` (25 files), `source/features/mess/lib/__tests__/*.test.ts` (32 files); [`ccc-server:source/ccci-stolaf-college/v1/mess.test.ts`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/mess.test.ts); UI-test fixture [`source/features/mess/__fixtures__/mess.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/__fixtures__/mess.json).

## Screens

### Front page — `/messenger`

- **Reached from:** the Home tile "Olaf Messenger" ([`source/features/views.ts:122-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/views.ts#L122-L128), icon custom symbol `olaf-messenger`, serif title, purple gradient) and the matching Home Screen quick action (`href: '/messenger'`, see quick-actions tests). It can also be opened by a deep link carrying query params `view` and `section`, e.g. `/messenger?view=Latest&section=Variety` (`front-page-screen.tsx:159-179`).
- **Navigation bar:** opaque, painted in `paper`, no shadow or hairline (`PAPER_BAR`, `mess-page.tsx:27-31`). No large title ([`app/_layout.tsx:130-131`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L130-L131)). The title view is the custom castle image `olaf-messenger-castle` at `title2` size in `label` colour. VoiceOver reads it as `The Olaf Messenger` with the header trait, and its identifier is `navigation-title` (`front-page-screen.tsx:35-41,187-191`). The plain title, which the Back button of a pushed screen reads, is `The Olaf Messenger` (`:186`).
- **Toolbar (right):** two glass buttons. Both sit on the right so that the left keeps Back.
  - The paintbrush (`paintbrush`), labelled `Customize`, navigates to `/messenger/customize` (`:66-70,194`; `customize/labels.ts`).
  - The `ellipsis` menu, labelled `More, By Issue` or `More, Latest` (`:71`). It contains:
    - Inline group titled `View`: `By Issue` and `Latest`. The current one shows a checkmark (`isOn`).
    - Only while Latest is showing, an inline group titled `Section`: `All Stories`, then `News`, `Opinions`, `Arts & Entertainment`, `Sports`, `Variety`, with the chosen one checked (`:86-104`, `lib/posts.ts:65`).
    - An untitled inline group (so a divider sits above it): `Contact` (navigates to `/messenger/about`) and `Staff` (navigates to `/messenger/staff`) (`:106-113`).
- **View state:**
  - The view is kept in the news filter store under source id `mess` as the strings `Issues`, `Latest`, or `Latest:<Section>` / `Issues:<Section>` (`lib/front-view.ts:11-28`).
  - Choosing `By Issue` keeps the section, so Latest comes back narrowed as it was left (`:75,81`).
  - An unknown saved value opens By Issue with no section (`viewOf`).
  - A deep link changes the saved view only when `view` is exactly `Issues` or `Latest` and `section` (if present) is one of the five main sections. Any other link leaves the remembered view alone (`linkedView`, `front-view.ts:35-40`).
- **Body:** a scrolling column on the paper colour with 20pt side and 16pt vertical padding and 14pt spacing, built lazily (`MessPage`, `mess-page.tsx:61-78`). Pull to refresh refetches the active Mess queries, cutting every infinite query back to its first page first (`refetchFromFirstPage(queryClient, ['mess'])`). Only the visible view's queries are mounted, so only that view refreshes (`front-page-screen.tsx:198-204`; `lib/infinite-data.ts:28-34`).
- **By Issue states** (`ByIssuePage`, `:120-148`):
  - Issues loaded and non-empty: the issue grid (below).
  - Loaded but empty: `The Mess has no issues yet.`
  - Failed: the `PageNotice` (`A problem occurred while loading: <error>` and a bordered Mess-red `Try Again` button, which refetches). Under it, **saved Latest stories**: the persisted feed's first page as story rows, read without fetching (`SavedLatestStories`, `:154-157`).
  - Paused (offline, nothing cached): `No connection. This page loads when you’re back online.`, with the saved Latest stories under it.
  - Loading otherwise: a spinner (`ProgressView`).
- **Issue grid** (`issue-grid.tsx`):
  - **Top tile:** the newest issue. Its layout is `topPortrait` (aspect 0.96), or `topLandscape` (aspect 2.4) when window width is greater than height. It carries the lead story's paragraphs in columns. Its stories query is the issue's, with `persist: true` (`:104-122,165-173`).
  - **Grid:** the other issues, grouped by year (`YYYY` of the issue day).
    - Each year has a heading row: the year in bold `title3`, then right-aligned `N issue`/`N issues` in uppercase caption with 0.6 kerning in `faded`. The heading has the header trait and identifier `mess-year-header`.
    - A year's count includes every loaded issue of that year, the top tile's too (`lib/issue-grid.ts:17-31`).
  - **Rows:** 2 tiles per row in portrait, 4 in landscape, 12pt apart. A short last row keeps full-row tile widths, padded with spacers (`:143,184-197`).
  - **Tile kinds:** a grid tile whose lead has no photo asks for that lead's body text (`messLeadTextOptions`) and draws it in two columns below the fold. A lead that has a photo, even one whose address was not found, never asks for words (`:125-140`).
  - **Tapping a tile** navigates to `/messenger/issue?key=<issue.key>` (`front-page-screen.tsx:125-128`).
  - **Paging:** at the end, a `NextPageRow` (spinner) fetches the next page of the issue list when it appears. If a later page fails, the loaded tiles stay and a `PageNotice` with `Try Again` replaces the row. After the last page there is no row (`next-page-row.tsx`).
  - **Identifiers:** grid tiles use `mess-issue-tile`; the top tile uses `mess-top-tile`.
- **Latest states** (`latest-page.tsx`, `section-page.tsx`, `story-list.tsx`):
  - With no section: the feed's stories as rows, paged.
  - With a section, first a row of **column chips**. These are the section's child categories, sorted A–Z by `localeCompare` (`lib/filter.ts:15-24`), drawn as capsule `bordered` large chips tinted `faded`, each with an SF Symbol (`lib/row-glyph.ts`). The row scrolls sideways and bleeds to the screen edges. Every chip has identifier `mess-column-chip` and its column name as label. Tapping a chip navigates to `/messenger/column?id=<categoryId>`. Below the chips come the section category's stories, paged at 30.
  - Section name not in the category tree: `The Mess has no <name> section right now.`
  - Categories failed: `PageNotice`. Categories paused: offline line. Otherwise loading: spinner.
- **Story row** (`story-list.tsx:60-95`):
  - A full-width plain button at least 44pt tall (`TAP_TARGET`). From left to right:
    - A 56×56 thumbnail: the story photo (corner radius 2). With no photo, a glyph in a `wash` square for puzzles and for the photo-less columns Playlist, Short Story, Poetry and Horoscopes. Otherwise a blank `wash` square.
    - Headline in serif `headline` with tight leading, at most 3 lines.
    - Under it, the credit line `<writers> · <Mon D>` (or just `<Mon D>`).
    - A puzzle row also shows the external-link accessory.
  - Rows are separated by dividers.
  - Accessibility label: `<title>, <credit>`. Identifier: `mess-row-<postId>`. A puzzle row has the link trait and no button trait.
  - An empty list shows `No stories yet`.
- **Opening a story** (`use-open-story.ts`): a puzzle story (layout `puzzle`) is recorded as opened and its game URL is opened through `openUrl`, never the reader. Any other story navigates to `/messenger/story?id=<id>`.

### Column — `/messenger/column?id=<categoryId>`

- **Reached from:** a column chip in Latest. Also rendered in place by `/messenger/crosswords`.
- **Title:** `PaperTitle` with the column name: serif bold `title3`, 1 line, minimum scale 0.75. The name is empty until categories load (`column-screen.tsx:11-23`).
- **Body:** the category's stories as paged rows (`CategoryStories`), with the same states as Latest.
- **Pull to refresh:** refetches only `['mess','category',id]`, cut to the first page.

### Crosswords — `/messenger/crosswords`

- **Reached from:** no in-app link was found. The comment speaks of a "home tile", but none exists in `views.ts` (see Open questions). It is reachable by deep link.
- **Behaviour:** finds the category named exactly `Crossword` (`lib/puzzle.ts:68-73`) and renders the Column screen for its id. Until then the screen is titled `Crossword` and shows one of:
  - Categories failed: `PageNotice`.
  - Loaded but no such column: `The Messenger has no crosswords right now.`
  - Otherwise: loading or offline line.
- **Pull to refresh** refetches the categories (`crosswords-screen.tsx`).

### Issue — `/messenger/issue?key=<week:YYYY-MM-DD | special:YYYY-MM-DD>`

- **Reached from:** an issue tile.
- **Lookup:** the issue is found by key in the grouped issue list (`useMessIssue`). If it isn't there (list loading, list failed, or key absent), `IssueUnavailable` shows with an untitled paper bar. This is a `LoadingView` (`Loading…`), or a `LoadErrorView` (`Couldn’t Load`, error description, `Try Again`), or a `NoticeView` with SF Symbol `newspaper` and title `Issue Unavailable` (`issue-unavailable.tsx`, `story-lookup-notice.tsx`).
- **Title:** `PaperTitle` with title `The Olaf Messenger` and subtitle the issue name: `April 29, 2026`, or `Special Edition · April 29, 2026`. The Back button on screens pushed from here reads the issue date, e.g. `April 29, 2026` (`issue-screen.tsx:42-48`). VoiceOver reads the title as `<title>, <subtitle>` (`navigation-title.tsx:106`).
- **Body** (`issue-page.tsx`), from the issue's stories query (`messIssueOptions(issue, {persist})`; `persist` is true only for the newest issue):
  - **Lead story:** the story whose id equals the issue's `leadId`; if absent, the `leadStory` rule. It is a plain button showing:
    - The photo at column width, height `round(columnWidth × h / w)`.
    - The headline in serif bold `title`.
    - Under the headline, a credit `<Section short> · <writers>` in `subheadline`, `faded`.
    - Label: `<title>, <credit>` (or just the title). Identifier: `mess-lead-story`.
  - **Section shelves:** one per main section in print order (News, Opinions, Arts & Entertainment, Sports, Variety), skipping empty ones and excluding the lead (`lib/shelves.ts:33-46`).
    - **Heading:** a divider, then the section name in serif `headline` small caps with the header trait, then a right-aligned `All ›` in semibold Mess red with a 44×44 target. Its label is `All <Section>` and its identifier `mess-shelf-all`.
    - **Cards:** a sideways lazy row of 160pt cards, 12pt apart.
    - **Long shelves:** a shelf of more than seven stories shows six cards and then a **More tile**. The More tile shows up to 3 of the hidden headlines (serif `subheadline`, `faded`, 2 lines each) and `N more ›` in Mess red `headline`. Its label is `N more <Section> stories` and its identifier `mess-shelf-more`. A shelf of exactly seven shows all seven (`splitCarousel`; jest `issue-page.test.tsx` "shows a shelf of seven whole…").
    - `All ›` and the More tile both navigate to `/messenger/issue-section?key=<key>&section=<Section>`.
  - **More grid:** stories in no main section, or with no section, are all listed under a divider and the heading `More` (no `All ›`). They sit two to a row, each card `floor((columnWidth − 12)/2)` wide. Each row has identifier `mess-more-grid-row` and contains its cards' own elements (`:330-351`).
  - **Story card** (`:400-434`):
    - With a photo: the photo cropped 3:2 (height `round(width×2/3)`), then the headline in serif semibold `subheadline`, max 3 lines. Label: the title.
    - A Variety › Photo card while "Dark page for Photo stories" is on: dark paper `#1C1A17` behind, a 10pt inset, and the headline in `#EDE8DF`.
    - Without a photo: a `wash` text card 10pt padded, height = photo height + 73. It shows the kicker (column, else short section; caption bold small caps, Mess red), then the headline (serif `headline`, max 6 lines). Label: `<title>, <kicker>`.
    - Identifier: `mess-story-card`.
    - Taps use `useOpenStory` (puzzles open their game).
  - **States:** stories loaded show the layout; failed shows `PageNotice`; paused shows the offline line; otherwise a spinner. While an issue's story set changes, the previous stories of **the same issue** stay on screen. Another issue's stories never stand in (`query.ts:234-235`).
- **Pull to refresh:** first refetches the issue list (all loaded pages), then every active issue query (`refreshIssues`, `issue-screen.tsx:19-22`). Scroll position is preserved when coming back from a pushed section list (UI test).

### Issue section — `/messenger/issue-section?key=<key>&section=<Section>`

- **Title:** `PaperTitle` with title the section name and subtitle the issue name.
- **Body:** every story of that issue in that section as story rows, newest first, **including the lead**. They come from the issue's already-loaded query (`lib/shelves.ts:52-54`). The states and the unavailable fallback match the Issue screen. Pull to refresh uses `refreshIssues`.

### Story reader — `/messenger/story?id=<postId>[&from=<opener>]`

- **Reached from:** story rows, lead/cards on an issue page, issue-section rows, column lists, and series rows. Series rows add `from`.
- **Stack rule:** the screen is singular per `<id>:<from>`. A tap from a series row always pushes a new screen, even for a story already open lower in the stack, and Back retraces each step. A second tap on the same thumbnail finds the screen the first tap opened ([`app/_layout.tsx:33-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L33-L44)).
- **Navigation bar:** title `''`, transparent header so the paper runs behind the bars (`story-screen.tsx:92-98`). Toolbar (right):
  - `Share Story` (`square.and.arrow.up`): the system share sheet with `url: story.link`. A failure is ignored.
  - `Open in Safari` (`safari`): opens `story.link` via `Linking.openURL`, i.e. always outside the app regardless of the link setting.
- **Opened count:** on mount (even while loading) the id is recorded in `openedStories` (`:56-58`).
- **Lookup** (`use-mess-story.ts`):
  - The story is taken from the cached feed's loaded pages when it is there, with no extra fetch.
  - If the feed has loaded data (`dataUpdatedAt > 0`) but lacks the id, and the id is an integer, the single post is fetched.
  - While the feed is loading: `LoadingView`. Feed failed: `LoadErrorView` with `Try Again`.
  - A single post that parses to no story becomes `MissingMessStoryError`. It is not retried and shows `Story Unavailable` with icon `newspaper`.
  - A non-numeric id also ends at `Story Unavailable`.
- **Page:** a scroll view on `paper`. Links in the selectable text open through the app's link setting (`openURLAction(openUrl)`).
  - Column side margin is 20pt, or **28pt for "quiet" layouts** (poem, feature). Vertical padding is 16pt and block spacing 14pt.
  - Column width = window width − left/right safe areas − 2×margin (`use-column-width.ts`).
- **Header:**
  - **Standard** (`story-header.tsx`): kicker (`<Section short> · <Column>` or `<Section short>`, caption bold small caps, Mess red), headline (serif bold `title`, header trait, id `mess-story-headline`), divider, avatar + byline, divider, then the lead photo figure.
    - The byline is `By A`, `By A and B`, or `By A, B and C` in serif `subheadline`, with the date `MMMM D, YYYY` (en-US, device time zone) in caption `faded` under it.
    - The lead photo is omitted for the `image` and `playlist` layouts, which draw the picture in the body.
  - **Quiet** (`quiet-header.tsx`, poem and feature): kicker, the title in serif **italic** regular `title2` (same id/trait), then one line with the avatar and `<writers> · <Month D, YYYY>` in caption `faded`. No rules.
  - All header text is selectable.
- **Byline avatar** (`byline-avatar.tsx`): a 30pt round photo from the first writer's staff profile. While the profile loads, a blank `wash` circle holds the place (id `mess-byline-avatar-placeholder`). With no profile, no photo, a failed load, or no writer: nothing.
- **Body by layout** (`story-screen.tsx:146-196`):
  - `article`: the story blocks. If the body is empty, a bordered card `Read on olafmessenger.com` (safari icon) opens `story.link` via `openUrl`.
  - `horoscopes`: the Horoscopes view (below). The page uses a non-lazy stack and scroll-target layout.
  - `poem`: one line per poem line. Indent is 16pt per level (max 6). Wrapped remainders hang 14pt. Line spacing 6, stanza spacing 24. Serif, links Mess red (`poem-view.tsx`).
  - `image` (Comic/Artwork): a framed picture (1pt `faded` border, shadow `printShadow` radius 4 y 2) at column width, which opens the viewer. Then the remaining blocks, then the series row.
  - `puzzle` (Crossword/Puzzle): a prominent Mess-red card labelled `Solve the crossword` (icon `square.grid.3x3`) or `Solve the puzzle` (icon `puzzlepiece`), identifier `mess-puzzle-solve`. It opens the puzzle URL via `openUrl`. Then the remaining blocks.
  - `playlist`: see Playlist below.
  - `recipe`: see Recipe below.
  - `feature` (Photo/Short Story): see Feature below.
- **Story blocks** (`story-blocks.tsx`, `lib/prose.ts`):
  - **Prose:** consecutive paragraphs, quotes and lists form one selectable serif text, so a selection can cross paragraphs. Paragraph spacing is 14 and links are Mess red. Quotes are italic and indented 16pt. List items get a `•` or `1.` marker with 6pt spacing between items. Bare URLs are made links.
  - **Opening words:** the first paragraph's first up to four words (stopping at a line break) are set in small caps, but only when that paragraph opens with a plain run (`lib/opening.ts`).
  - **Figures** break the prose. A figure is drawn at column width with its caption in serif italic footnote `faded`, and it opens the viewer.
  - **Galleries:** see Gallery.
  - **Embeds** (iframes) become a bordered card `Open the playlist or video on the web` (`play.rectangle`) that opens `story.link`.
- **Gallery** (`gallery-view.tsx`):
  - An SNO slideshow appears as a horizontal pager with no index dots. Its height is the tallest photo at column width, capped at 1.5× width. Each photo fits within that height.
  - Each page is a viewer button. Under the pager: the current photo's caption, then the credit with a right-aligned `N of M` (caption `faded`, hidden from VoiceOver) when M > 1.
  - Until the media fetch succeeds (or if it fails), the slideshow's own first image (`cover`) is shown. With no photos at all, nothing.
- **Author cards** (`author-card.tsx`): after the body, a divider (id `mess-author-rule`) and one card per byline with a staff profile. Each card has a 44pt round photo when present, the name (serif `headline`), and the bio (serif footnote `faded`). Nothing, divider included, is drawn until at least one profile has arrived.
- **Series row** (`series-row.tsx`), shown after Comic/Artwork bodies (thumbnails) and Short Story bodies (titles):
  - **Heading:** serif small-caps headline, either `More <Series name>` or `More by <Writer>`.
  - **Thumbnails:** 120×120 framed pictures (the comic/artwork image, else the lead photo, else a 20%-opacity `faded` blank), each with its title (serif footnote, 2 lines) in a sideways row.
  - **Titles:** rows of serif body text with a push accessory, at least 44pt tall.
  - Every item has identifier `mess-series-story`. A tap navigates to `/messenger/story` with `id` and `from=<row's unique id>`.
  - Hidden while loading, on failure, or when empty.
- **Horoscopes** (`horoscopes-view.tsx`):
  - The intro paragraphs come first.
  - **No sign remembered:** `Pick your sign` (serif headline), then 12 rows in zodiac order. Each row shows the glyph, the name, the right-aligned dates, and the "action" accessory. Row label: `<Name>, <spoken dates>`.
  - **Sign remembered:**
    - A section scrolled to by id. It holds a **glyph grid** of all 12 signs, filling the column. Glyphs per row are 6, 4, 3 or 2, whichever first fits cells at least `max(44, line height at the current text size)` wide. The chosen glyph is drawn in `paper` on a Mess-red circle and carries the `isSelected` trait. Each glyph's label is the sign name.
    - Then a 56pt Mess-red glyph (hidden from VoiceOver), the name (serif bold `title3`), and the dates (caption; VoiceOver reads the spoken dates).
    - Then the reading paragraphs, a double rule, and the other 11 sign rows.
  - **Picking from a row:** stores the sign and scrolls the chosen section to the top (just under the bar) once it appears. **Picking from the grid:** stores the sign without scrolling. Tapping the already-chosen sign does nothing.
- **Playlist** (`playlist-view.tsx`):
  - The post's photo, framed, opens the viewer, with a caption.
  - If a Spotify reference is known: a prominent card `Open in Spotify` (`music.note.list`, id `mess-playlist-spotify`) that opens `https://open.spotify.com/<kind>/<id>` with `Linking.openURL` (always to iOS so universal links reach the Spotify app). Below it, Spotify's embed player (id `mess-playlist-embed`): 352pt tall, a non-scrolling web view loading `https://open.spotify.com/embed/<kind>/<id>`.
    - The player's own loads (top-frame URLs starting `https://open.spotify.com/embed/`, `about:blank`, or any sub-frame load) stay inside it. Any other navigation, and any new-window request, goes to `openUrl` (`spotify-embed.tsx`, `lib/spotify.ts:86-88`).
  - If the body names no reference, the post's web page (`story.link`) is fetched as text and searched. Meanwhile one 352pt placeholder spinner holds the place.
  - If none is found or the fetch fails: no button or player. After the blocks comes a bordered card `Open on the Mess` (safari) opening `story.link`, unless the body already holds an embed block (which has its own link card).
- **Recipe** (`recipe-view.tsx`):
  - The intro blocks come first. Each section then has a small-caps serif heading and its rows.
    - An ingredient row has a `circle` / `checkmark.circle.fill` mark.
    - A step row has a large serif bold Mess-red number (counted from 1 within its section); a ticked step shows a `checkmark` instead.
  - Tapping a row toggles its tick. Ticked rows have `faded` text and the `isSelected` trait. Labels: ingredient = its text; step = `Step <n>, <text>`. Identifiers: `mess-recipe-ingredient` / `mess-recipe-step`.
  - Ticks live only in screen state and are forgotten when the page is left.
  - The screen is kept awake (`expo-keep-awake`) only while the recipe screen is focused.
  - The "after" blocks follow, without small-caps opening.
- **Feature** (Photo / Short Story, `feature-view.tsx`):
  - Under the quiet header, every picture in order (featured photo first, then the body figures, de-duplicated against the featured photo), each framed at column width with its caption below, opening the viewer at its index.
  - Then the words:
    - Photo posts: footnote italic `faded`, with no small-caps opening.
    - Short Story posts: body prose with line spacing 6 and a small-caps opening, followed by the series row as titles.
  - A post with no pictures and no blocks gets `Read on olafmessenger.com`.
- **Dark Photo stories:** when the setting is on and the story is section `Variety`, column `Photo`, the page's host and the navigation bar use the dark scheme whatever the system appearance. Screens opened over it are unaffected (`story-screen.tsx:42-44,96,111`; `lib/photo-story.ts`).

### Image viewer — `/messenger/image?id=<postId>[&index=<n>][&url=<address>]`

- **Presentation:** a transparent modal with no header, over the story ([`app/_layout.tsx:45-50`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L45-L50)). A non-numeric `index` becomes `NaN`, which shows unavailable.
- **Reached from:** the framed comic/artwork image (`{id}`); a feature picture (`{id, index}`); the lead photo, a body figure, or a gallery photo (`{id, url}`).
- **Picture resolution** (`image-viewer.tsx:43-74`):
  - With `url`: match the story's lead photo, then its body figures, then the gallery photos, all by exact URL. Show the `largeUrl` (the largest `srcset` copy, or a gallery's full file) when there is one. An unknown URL shows nothing ("so a link cannot put any image on the web in the viewer").
  - Without `url`: the image layout's picture, or the feature's picture at `index`.
- **Display** (`zoom-image-viewer.tsx`):
  - Black backdrop. The image is fitted, with zoom from 1× to 4×, pinch to zoom, and double-tap to zoom in or back to fit (via `DoubleTapView`).
  - A drag at fit size carries the picture away and closes; a short slow drag springs back.
  - Buttons: `Share` (top left, shares the picture itself) and `Close` (top right, `xmark`).
  - The caption is the caption, or else readable alt text, overlaid at the bottom.
  - A single tap hides or shows the buttons and caption. They also hide while dragging.
  - The VoiceOver escape gesture closes. Close is latched so it dismisses once.
  - With no picture: the placeholder on black, in dark scheme: loading, `Couldn’t Load` / `Try Again`, or `Image Unavailable` with `newspaper` icon. Close stays and Share is absent.
  - Identifiers: `mess-image-viewer-image`, `mess-image-viewer-close`, `mess-image-viewer-share`.

### Contact — `/messenger/about`

- **Reached from:** the view menu `Contact`.
- **Title:** `PaperTitle` `Contact`, with no subtitle.
- **Body:** an inset-grouped list on `paper`, one section per `<h2>` of the paper's About page. The header is the heading text (minus a trailing `…` or `...`), in serif small-caps headline.
  - Rows are `wash`-coloured. First come the contacts: a paragraph containing a `mailto:` link becomes a disclosure row whose title is the role (the paragraph's other text), with the detail set to the email, the external accessory, and the serif paper typeface. Tapping opens a mail compose to that address (`sendEmail`).
  - Then come the other non-empty paragraphs as serif body text.
- **States:** pull to refresh refetches. Before data arrives, `UnloadedPage` (spinner, offline line, or `PageNotice` with `Try Again`) on paper. The parse fails, giving the error state, when no page has slug `about` or it has no `<h2>` (`lib/about.ts`).

### Staff — `/messenger/staff`

- **Reached from:** the view menu `Staff`.
- **Title:** `PaperTitle` `Staff` with subtitle the staff year of the first profile, e.g. `2026-2027`.
- **Body:** groups in masthead order: `Leadership`, `Section Editors`, `Writers`, `Visuals`, `Copy Desk`, `Other Staff`. Empty groups are omitted. Each group has a serif small-caps heading and the college directory's `PersonTile` grid: photo or initials, and name, with no role. Tile id is `mess-staff-tile-<profileId>`, grid id `mess-staff-<Group>`.
  - People are sorted within a group by matched rule, then assistants after those they assist, then role, then name (`lib/staff.ts`).
- **Tap:** navigates to `/messenger/staff/[id]` with the profile id.
- **States:**
  - Empty list: `The Messenger has listed no staff yet.` (with pull to refresh).
  - Not loaded: `UnloadedPage`.
- **Refresh:** pull to refresh refetches.

### Staff member — `/messenger/staff/[id]`

- **Bar:** untitled and transparent.
- **Lookup:** reads the person from the staff query, with no fetch of its own.
- **Body:** an inset-grouped list on paper. The first section is the directory `PersonHeader` (photo/initials, name, subtitle = role, paper typeface). Then, if the bio is non-empty, a section headed `About` with the bio in selectable serif body.
- **Refetch:** a refetch that drops the person keeps showing the last found person while the page is open.
- **States:**
  - Data loaded but no such id: `NoticeView` `Staff Member Not Found`, icon `questionmark.circle`.
  - Data not loaded: `UnloadedPage`.

### Customize sheet — `/messenger/customize`

- **Presentation:** a form sheet (`DETAIL_SHEET`: detents resting fraction and 0.999, grabber, dimmed), registered as a sheet route for dismissal handling (`sheet-dismissal.ts:17`). It has its own nested stack with Back shown as minimal (`customize/_layout.tsx`).
- **Reached from:** the front page paintbrush.
- **Content** ([`app/messenger/customize/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/messenger/customize/index.tsx)):
  - Title `Customize`, and a `Close` button (`xmark`) at the top left that dismisses once.
  - A SwiftUI Form on `systemGroupedBackground` (identifier `screen-mess-customize`).
    - Section `Issues`:
      - Menu picker `Paper Stains` (id `issue-stains`): `Coffee` / `Tea` / `None`.
      - Menu picker `Front Page Photos` (id `photo-tone`): `Automatic` / `Color` / `Sepia`.
    - Section `Stories`: toggle `Dark page for Photo stories` (id `keep-photo-stories-dark`).
  - Changes apply immediately and persist.

## Data

### Base URL and manifest

- **Feed href:** taken from the data-sources manifest: rel `https://frogpond.tech/rel/news`, id `mess`, type `application/vnd.wordpress.v2.posts+json` (`query.ts:28,36-39`).
  - The manifest is fetched from the API client at `sources`, i.e. `https://stolaf.frogpond.tech/v1/sources`. ccc-server proxies `https://stolaf.dev/AAO-React-Native/sources.json` there, cached 1 day (`ccc-server:v1/sources.ts`, `gh-pages.ts`).
  - The manifest is cached 1 day, persisted even after a failed refetch. When unreachable or malformed, the app uses the bundled copy ([`modules/data-sources/resolve.ts:16-47`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/data-sources/resolve.ts#L16-L47)).
  - A manifest entry of any other type for `mess`, such as an older `feed-items` entry, falls back to the bundled WordPress entry.
- **Published and bundled value:** `https://olafmessenger.com/wp-json/wp/v2/posts?per_page=50&_embed=true` ([`data/sources.yaml:10-14`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/data/sources.yaml#L10-L14)). The app therefore talks **directly** to `olafmessenger.com`.
- **REST root:** derived by stripping `/posts` and any query from the feed href (`lib/wp-root.ts`), e.g. `https://olafmessenger.com/wp-json/wp/v2`. Had the manifest named the proxy (`news/mess/wp/v2/posts…`), the root would be relative and resolved against `https://stolaf.frogpond.tech/v1/`.
- **Fetching** (`fetchSourceBody`):
  - Absolute hrefs use `fetch` with a manual 10s timeout. Relative hrefs use the API client (ky, 10s).
  - A non-2xx answer throws `SourceFetchError(status, code)`, where `code` is the WordPress error `code` field from a JSON body.
- **UI tests** (`lib/fixtures.ts`):
  - Under `--uitesting`, every Mess fetch is answered from [`source/features/mess/__fixtures__/mess.json`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/__fixtures__/mess.json), keyed `"<json|text> <href>"`. A missing key throws `No Olaf Messenger fixture for "<key>"; run mise run update-mess-fixtures`. A recorded `{status, code}` entry re-throws as `SourceFetchError`.
  - Under `--record-fixtures`, live answers and failures are appended to `Documents/fixture-recording.jsonl`.

### Endpoints (all GET, relative to `<root>` = `https://olafmessenger.com/wp-json/wp/v2`)

| Query (key) | Request | staleTime | Persisted | Notes |
|---|---|---|---|---|
| Categories `['mess','categories']` | `<root>/categories?per_page=100&_fields=id,name,parent` | 1 day | yes (default) | Names HTML-decoded. Every story/issue fetch awaits this; a failed categories fetch fails them. |
| Feed `['mess','feed']` (infinite) | Page 1: the manifest href verbatim (`…/posts?per_page=50&_embed=true`); page n>1: `…&page=n` | 5 min | first page only | Next page only while the last page is non-empty and as long as page 1 (page 1's length stands for the page size). |
| Story `['mess','story',id]` | `<root>/posts/<id>?_embed=true` | 5 min | yes | Object answer wrapped as list. Retry up to 3 failures, never for `MissingMessStoryError`. |
| Lead text `['mess','lead-text',id]` | `<root>/posts/<id>?_fields=content` | 1 day | **no** | Plain texts of paragraphs, quotes and list items. |
| Category `['mess','category',catId]` (infinite) | `<root>/posts?categories=<id>&per_page=30&_embed=true[&page=n]` | 5 min | first page only | Page size 30. |
| Issues `['mess','issues']` (infinite) | `<root>/posts?per_page=100&page=<n>&_fields=id,date,title,categories,featured_media`, then one `<root>/media?include=<ids>&per_page=100&_fields=id,source_url` | 5 min | first page only | Page 1 includes `&page=1` explicitly. Media failure leaves photo URLs null. |
| Issue `['mess','issue',key,storyIds]` | `<root>/posts?include=<≤100 ids>&per_page=100&_embed=true`, one request per 100 ids, in parallel | 1 day | only when `persist` (newest issue) | After loading, removes cached queries for the same key with a different id set. placeholderData = previous data of the same key. |
| Series `['mess','series',storyId]` | Uses the cached Category infinite query of the story's column; else `<root>/posts?categories=<col>&staff_name=<writerId>&per_page=7&_embed=true` | 1 day | yes | See Behaviors. |
| Playlist page `['mess','playlist-page',storyId]` | `story.link` fetched **as text** | 1 day | yes | `networkMode: 'always'`, `retry: 1`. |
| Gallery `['mess','gallery',photoIds]` | `<root>/media?include=<ids>&per_page=100&_fields=id,source_url,media_details,caption,alt_text` | 1 day | yes | Ordered by `photoIds`. |
| Profile `['mess','profile',staffId]` | `<root>/staff_profile?staff_name=<id>&_embed=true` | 1 day | yes | Newest `staff_year` profile, or null. |
| About `['mess','about']` | `<root>/pages?slug=about&_fields=content` | 1 day | yes | |
| Staff `['mess','staff']` | `<root>/staff_year?hide_empty=true&per_page=100&_fields=id,name`, then sequentially `<root>/staff_profile?staff_year=<id>&per_page=100&_embed=wp:featuredmedia,wp:term&_fields=id,title,content,excerpt,featured_media,_links,_embedded[&page=n]` | 1 day | yes | No `YYYY-YYYY` year → `[]`. |

Sources: `query.ts:41-422`, `lib/keys.ts`, `lib/paging.ts`.

- **Paging rule** (`lib/paging.ts`):
  - `pageHref` leaves page 1 unchanged and appends `?page=n` or `&page=n` otherwise (never re-encoding commas).
  - `nextPage` returns none after an empty page or a page shorter than the page size.
  - A HTTP 400 with WordPress code `rest_post_invalid_page_number` on page > 1 is read as an empty last page. Any other error, including a 400 without that code or on page 1, fails.
- **Global cache:**
  - `gcTime` is 1 day.
  - The persisted cache is one AsyncStorage blob, busted when the app version or build changes. Infinite queries with `persistPages` save only their first N pages, written as success ([`source/init/tanstack-query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts)).
  - Refetch triggers: app foreground (focusManager), reconnect (onlineManager), pull to refresh, and stale on mount.
- **Response fields used:**
  - Posts:
    - `id`, `date_gmt` (UTC without `Z`; `Z` is appended), `link`, `title.rendered` (decoded), `excerpt.rendered` (text, minus leading URLs), `content.rendered`, `categories`, `featured_media`.
    - `_embedded['wp:featuredmedia'][0]`: `source_url`, `media_details.width/height`, `caption.rendered` (text), `alt_text`.
    - `_embedded['wp:term'][][]`: entries with `taxonomy=='staff_name'` give bylines `{id,name}` (`lib/posts.ts`).
  - Light posts: `id`, `date` (paper-local, `YYYY-MM-DD` prefix taken), `title.rendered`, `categories`, `featured_media` (`lib/issues.ts`).
  - Profiles:
    - `id`, `title.rendered` (name), `content.rendered` (bio text).
    - `excerpt.rendered` (role, rejected when it ends in an ellipsis, has more than 8 words, or equals the bio).
    - Featured media `sizes.medium` preferred over the full file.
    - `wp:term` with `taxonomy=='staff_year'` gives the year (`lib/profiles.ts`).
- **Malformed data:** a malformed item is skipped. A non-empty list that yields nothing throws (`parseEach`).

### ccc-server handler (proxy, not currently in the published manifest)

- **Routes:** `GET /v1/news/mess/wp/v2/:resource` and `/:resource/:id` serve `mess.wordpress` ([`ccc-server:source/ccci-stolaf-college/index.ts:146-147`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/index.ts#L146-L147)).
- **Upstream:** `https://olafmessenger.com/wp-json/wp/v2/<resource>[/<id>]?<querystring as received>` (`ccc-server:v1/mess.ts:10,295`).
- **Allow-list** (`mess.ts:60-107`). Unknown resource or id → 404 `the Olaf Messenger has no <name>`. Unknown, repeated or malformed parameter → 400.
  - `posts` list: `per_page` (1–100), `page`, `_embed`, `_fields`, `categories`, `include`, `staff_name`. TTL 5 min, keep 20.
  - `posts/:id`: `_embed`, `_fields`. TTL 1 h, keep 100.
  - `categories`: `per_page`, `_fields`. TTL 1 day.
  - `media`: `include`, `per_page`, `_fields`. TTL 1 day, keep 50.
  - `staff_profile`: `staff_name`, `staff_year`, `per_page`, `page`, `_embed`, `_fields`. TTL 1 day.
  - `staff_year`: `hide_empty`, `per_page`, `_fields`. TTL 1 day.
  - `pages`: `slug`, `_fields`. TTL 1 day.
  - `_fields` may only name `id, name, parent, date, title, categories, featured_media, content, excerpt, source_url, media_details, caption, alt_text, _links, _embedded`. `_embed` must be `true`, `wp:featuredmedia[,wp:term]`, or `wp:term`.
- **Caching and outages:**
  - Answers go through the response cache with `Cache-Control` max-age equal to the TTL.
  - Upstream timeout is 7s, with no retries.
  - A 5xx, 403, 408 or 429, a non-JSON body, or a timeout counts as an outage. In an outage the last good 200 copy per canonical key (path plus decoded, name-sorted query; up to `keep`, 7-day max age) is served with a 1-minute TTL. With no copy: 502 `the Olaf Messenger could not be reached for <path>`.
  - Other 4xx answers are passed through uncached. A UTF-8 BOM is stripped.
  - WordPress paging headers are passed through. For pageable resources an RFC 8288 `Link` header (first/prev/next/last) is added.
- **Legacy:** `GET /v1/news/named/mess` returns the paper's posts (`per_page=10&_embed=true`) via `cachedWpJsonFeed`, cached 1 h. It is not used by the Mess reader (`news.ts:52-60`).

### Transformations

- **Section/column placement** (`lib/posts.ts:92-112`):
  - Each category is walked up to its top-level root (depth ≤ 10).
  - `featured` = any category named `/^featured\b/i`.
  - Section candidates exclude Featured roots and `Uncategorized`. Prefer a root among `News, Opinions, Arts & Entertainment, Sports, Variety`, else the first candidate.
  - Column = the first other category under the chosen root.
- **Photo:** null when `featured_media` is 0, is a Mess logo id (`35393, 22795, 28499`), has invalid embedded media, or has zero width/height.
- **Layout by column** (`lib/layout.ts`):
  - `Horoscopes` → horoscopes, when all 12 signs appear exactly once, else article.
  - `Poetry` → poem from raw HTML, when at least 2 lines and no stray text outside elements.
  - `Recipes` → recipe, when there is at least one steps section and no empty or stranded section.
  - `Comic`/`Artwork` → image: the featured photo, else the first body figure, removed from the body. With neither, article.
  - `Crossword`/`Puzzle` → puzzle, when a PuzzleMe placeholder `.pm-embed-div[data-puzzletype]` has a type, `data-id` and `data-set`. PuzzleMe parts are removed from the body.
  - `Playlist` → playlist, with the first Spotify playlist/album/track reference in the body; the block holding only that reference is removed.
  - `Photo`/`Short Story` → feature.
  - Anything else → article.
- **Issue grouping** (`lib/issues.ts:96-162`):
  - Posts are de-duplicated by id.
  - While another page remains, the week (Monday–Sunday, computed in UTC on the paper-local day) of the oldest loaded post is left out.
  - Each week's posts split into special (any category rooted at `Special Edition`) and regular groups.
  - A regular week with at least 5 posts is an issue. A quieter regular week's posts join the most recent regular issue before it, or are dropped if there is none.
  - A special group is always its own issue.
  - Key: `week:<Monday>` or `special:<Monday>`.
  - Day: the busiest day of the week's own posts, with the newest winning ties.
  - Lead: the first featured post, else the first News post with a photo, else the first post, all among the week's own posts newest first.
  - `storyIds` are all posts newest first, strays included.
  - Sort: by day descending; a special edition lists first on the same day.
- **Stains** (`lib/issue-grid.ts:51-118`):
  - Count by share read: 0 until 2 are read (1 for a 1-story issue); then 1; 2 at ≥50%; 3 at ≥75%; 4 at 100%.
  - Positions: 8 spots shuffled by FNV-1a(issueKey)-seeded Mulberry32. The k-th stain is jittered by its own seed `<key>#k`, so adding a stain never moves earlier ones.
- **Sheet shape:** seeded by `<key>#sheet`.
  - Tilt within ±0.8° (±0.3° on the top tile).
  - About 25% of sheets get a dog-ear at top right, bottom right or bottom left.
  - 2–3 creases, edge seed `<key>#edges`, and a bend of 4–9°.
- **Series** (`query.ts:270-307`, `lib/series.ts`):
  - The story's column must exist in the category tree.
  - Series name = the title before its first colon (position > 0), minus a trailing `episode <x>`, and only if it contains a letter.
  - Episodes: the column's cached or fetched stories with the same lowercase name, excluding the story. Up to 6 are shown, titled `More <newest episode's spelling>`.
  - Otherwise the first writer's other posts in the column (up to 6), titled `More by <name>`.
  - Otherwise empty.

## Persisted state

| Store / key | Field | Type | Default | Effect |
|---|---|---|---|---|
| zustand `mess-preferences` (AsyncStorage, JSON, version 2) | `lastSign` | zodiac key or null | `null` | Sign a Horoscopes post opens on |
| | `openedStories` | number[] (first-open order, unique) | `[]` | Issue stains and tile read counts |
| | `stainKind` | `coffee`/`tea`/`none` | `coffee` | Tile stain inks |
| | `photoTone` | `auto`/`color`/`sepia` | `auto` | Tile lead photo tint |
| | `keepPhotoStoriesDark` | boolean | `true` | Variety › Photo stories and their cards forced dark |

- **Migration** (`store.ts:42-46`): any older version keeps only a valid `lastSign` and resets the rest to defaults. A non-object resets everything.
- **zustand `news-filter-preferences`** (v2): `selectedCategories.mess` holds the front-page view key (`Issues`, `Latest`, `Latest:<Section>`, `Issues:<Section>`). Its v1 migration drops everything ([`source/features/news/store.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/news/store.ts)).
- **TanStack Query persisted cache** (AsyncStorage): the Mess queries listed above, with infinite queries cut to page 1. Not persisted: lead text, and issues other than the newest.
- **Recipe ticks** are in-memory only. **Tile images** live in an in-memory `NSCache` (64 MB) only.

## Behaviors and edge cases

- **Dates:**
  - Story bylines use the device time zone (`toLocaleDateString('en-US')`): long `April 29, 2026`, short `Apr 29`.
  - Issue dates are read and written in UTC from the paper-local `YYYY-MM-DD`, so the device zone never shifts them (`lib/issues.ts:168-175`).
  - Publish time comes from `date_gmt` treated as UTC.
- **HTML:** titles, category names, bylines and profile names are entity-decoded once. Body parsing collapses whitespace (including NBSP), keeps `<br>` as a newline, drops `script`/`style`, unwraps media from `<p>`, and treats unknown elements as paragraphs (`lib/blocks.ts`).
- **Images:**
  - `http://` upload URLs are upgraded to `https://`.
  - Figures without positive `width`/`height` attributes are dropped, but their caption is kept as a paragraph.
  - `largeUrl` is the widest `srcset` candidate (widths preferred over densities), resolved against the image URL.
- **Alt text** is kept only when it reads as words: it contains a space and is not a file name or camera name (`IMG`, `DSC`, `DSCN`, `PXL`, `Screenshot` + digits). Alt text is never used for VoiceOver labels (captions or title/writers are), but it is shown as the viewer caption when there is no caption.
- **Feature de-duplication:** a body figure matching the featured photo (after stripping scheme, query, `i<n>.wp.com/` CDN host and `-WxH` suffix) is dropped, and lends its caption and alt to the featured photo when that has none.
- **Markdown safety** (`lib/markdown.ts`): runs are escaped, bare `http/https/ftp` URLs become explicit links (trailing punctuation and unmatched closing brackets are trimmed), and emphasis markers are moved inside edge punctuation so CommonMark renders them.
- **Poem indentation:** only leading non-breaking spaces count. Distinct widths are ranked into levels 1–6. Stanzas break at blank paragraphs, or at every paragraph if any paragraph has several lines.
- **Recipe labels:** a paragraph of at most 6 words ending in `:`, or one of `ingredients`, `directions`, `instructions`, `method`, `steps`. A label matching `/direction|instruction|method|step/i` gives a steps section. An unlabelled ordered list becomes `Directions`.
- **Puzzle URL:** for types `codeword, crossword, jigsaw, krisskross, quiz, slide, sudoku, wordrow, wordsearch` it is `https://puzzleme.amuselabs.com/pmm/<type>?id=<enc>&set=<enc>&embed=1`. Any other type falls back to the post's link.
- **Spotify references:** match `https?://open.spotify.com/(intl-xx/)?(embed/)?(playlist|album|track)/<id>`. Artists, podcasts and `/user/…/playlist/` URLs are ignored.
- **Staff:**
  - The year must match `^\d{4}-\d{4}$` and the newest is chosen by string sort.
  - Initials come from the first and last words of the name, ignoring a final `Jr`, `Sr`, `II`, `III` or `IV` when the name has more than two words.
- **Issue tile visuals** (`modules/mess-issue-tile/ios/*`):
  - Nameplate `The Olaf Messenger` (serif bold, 12pt grid / 20pt top), a rule, the date in uppercase, and `Special Edition` in uppercase red when special.
  - Grid tiles: the photo plus a 3-line headline, or with no photo a 6-line headline with 2 columns of lead text below the 0.7 fold.
  - The sheet has paper texture, stains, creases, a fold shade, a dog-ear and edge sheets. The lower 30% bends back in 3D.
  - Photos are toned (Automatic: 30% grey in light mode, full greyscale in dark; Color; Sepia), with grain and a radial mask.
  - The photo is decoded off the main thread, at most 600px on grid tiles and 1400px on the top tile. A failed download retries with backoff from 2s, doubling to 60s, while the tile is on screen.
  - A completed tile becomes a cached bitmap, keyed by all visual inputs including appearance and Dynamic Type size. The landscape top tile is always drawn live.
- **Offline:** queries with nothing cached are paused and show the offline line rather than spinning. The playlist-page query fails at once offline, so the page falls back to its link card.
- **Refresh on story-set change:** when the issue list counts a new story for an issue, its key's id set changes, triggering a fetch. The stale set is evicted from the cache.

## Accessibility

- **Front page:**
  - The castle title is labelled `The Olaf Messenger` with the header trait.
  - Menu button `More, <By Issue|Latest>`; paintbrush `Customize`.
- **Issue tiles:**
  - Each tile is a single button. Its label is `<Month D, YYYY>[, special edition], <lead title>[, <read> of <count> stories read]` (`lib/issue-grid.ts:187-193`).
  - All drawing inside the tile is hidden from VoiceOver (`accessibilityElement(children: .ignore)`).
  - Year headings have the header trait.
- **Issue page:**
  - Lead label: `<title>, <credit>`.
  - Card labels: the title, or `<title>, <kicker>` for text cards.
  - `All <Section>`; More tile `N more <Section> stories`.
  - Shelf/section headings have the header trait. More-grid rows are accessibility containers.
- **Story rows:**
  - Label `<title>, <short credit>`.
  - Puzzle rows: link trait, button trait removed.
- **Reader:**
  - The headline has the header trait.
  - Pictures are buttons with the `isImage` trait. Labels:
    - Comic/artwork/feature: `<title>, by <writers>[, picture i of n]`.
    - Photo or figure: its caption, else `<title>, by <writers>`.
    - Gallery photo: `<title>, photo by <credit>, picture i of n`, or the image label when there is no credit.
  - Captions already read by their picture button are hidden from VoiceOver. The gallery count is hidden.
  - `RemotePhoto` images are not accessible elements.
  - Toolbar labels: `Share Story`, `Open in Safari`.
- **Horoscopes:**
  - Glyph buttons are labelled with the sign name. The chosen one has `isSelected`.
  - Row labels: `<Name>, <Month D to Month D>`.
  - The large glyph is hidden. Dates read their spoken form.
- **Recipe:** `Step <n>, <text>`; ticked rows have `isSelected`.
- **Chips:** label = name, and `isSelected` when on (none are on in the column-chip row).
- **Image viewer:**
  - The view is modal for VoiceOver, and the escape gesture closes it.
  - Buttons: `Share`, `Close`.
  - The caption is hidden from VoiceOver while put away.
- **Dynamic Type:**
  - The text is SwiftUI text styles and scales.
  - The glyph grid drops to 4, 3 or 2 per row based on `fontScale` (AX2–AX5 thresholds 1.965 / 2.393 / 2.893 / 3.357).
  - Paper titles shrink to 0.75 rather than wrap.
  - Tile type is fixed-size decoration, but Dynamic Type size keys the tile image cache.
- **Tap targets:** 44pt minimum (`TAP_TARGET`) on rows, `All ›`, glyph cells and recipe rows.

## Platform and environment differences

- **iOS only:** native SwiftUI via `@expo/ui`, a custom Expo module tile, and `DynamicColorIOS` palette.
- **Palette (light / dark):**

  | Token | Light | Dark |
  |---|---|---|
  | `paper` | `#FBF9F4` | `#1C1A17` |
  | `ink` | `#1A1A1A` | `#EDE8DF` |
  | `faded` | `#5C5850` | `#A8A196` |
  | `messRed` | `#8A1C1C` | `#E0736B` |
  | `onMessRed` | `#FFFFFF` | `#1C1A17` |
  | `wash` | `#ECE7DC` | `#2A2723` |
  | `printShadow` | `#0000004D` | `#000000B3` |

  Tiles have their own `PaperPalette` per appearance.
- **Serif typography:** SwiftUI `design: 'serif'` (New York). Tile column text uses Georgia at 4.6pt (3.4pt below a grid tile's fold).
- **Landscape / iPad (inferred: no iPad-specific code):** "landscape" means window width > height. It gives 4 tiles per row and the top tile in the wide layout. Column width subtracts the side safe-area insets.
- **Dark mode:** the system appearance, except that Variety › Photo stories are forced dark when the setting is on (`keepPhotoStoriesDark`).
- **UI testing:**
  - `--uitesting` serves the fixtures; `--record-fixtures` records.
  - The empty fixture in a release bundle throws `UI-test fixture mess.json is empty…`.
  - Content-size launch argument used by `testHoroscopesScrollToASignPickedFromTheLastRow` (AX5).
- **Diagnostics:** the customize sheet logs `probe(...)` diagnostics on toggle (`customize/index.tsx:27-35`).

## Requirements

**Front page and views**

- **MESS-001** [MUST] Opening `/messenger` with no saved view shows By Issue. _Verify:_ jest front-page-screen "opens on By Issue…"; UI `testOlafMessengerOpensOnTheIssueGridAndLoadsOlderPages`. _Source:_ [`source/features/mess/lib/front-view.ts:21-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/front-view.ts#L21-L28)
- **MESS-002** [MUST] The front page's title is the castle image read by VoiceOver as `The Olaf Messenger` with the header trait, and the Back title of pushed screens is `The Olaf Messenger`. _Verify:_ jest front-page-screen "opens on By Issue, titled with the paper's castle alone…". _Source:_ [`source/features/mess/front-page-screen.tsx:35-41,186-191`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L35-L41)
- **MESS-003** [MUST] The front page bar is opaque on the paper colour with no shadow, and has no large title. _Verify:_ manual. _Source:_ [`source/features/mess/mess-page.tsx:27-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/mess-page.tsx#L27-L31); [`app/_layout.tsx:131`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L131)
- **MESS-004** [MUST] The toolbar has a paintbrush labelled `Customize` that opens the Customize sheet. _Verify:_ UI `testPhotoStoriesOpenDarkUnlessTurnedOff` (openCustomize). _Source:_ [`source/features/mess/front-page-screen.tsx:66-70,194`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L66-L70)
- **MESS-005** [MUST] The menu button's accessibility label is `More, By Issue` or `More, Latest`, following the view shown. _Verify:_ jest front-page-screen "names the menu by the view it shows". _Source:_ [`source/features/mess/front-page-screen.tsx:71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L71)
- **MESS-006** [MUST] The menu offers a `View` group (`By Issue`, `Latest`, the current one checked), plus `Contact` and `Staff` in a separate group. _Verify:_ jest front-page-screen "offers the sections in Latest only…". _Source:_ [`source/features/mess/front-page-screen.tsx:72-113`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L72-L113)
- **MESS-007** [MUST] A `Section` group (`All Stories`, `News`, `Opinions`, `Arts & Entertainment`, `Sports`, `Variety`) appears only while Latest shows. _Verify:_ jest front-page-screen "offers the sections in Latest only…". _Source:_ [`source/features/mess/front-page-screen.tsx:86-104`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L86-L104)
- **MESS-008** [MUST] The chosen view and section persist across launches in the news filter store under `mess` (`Issues`, `Latest`, `Latest:<Section>`). _Verify:_ jest front-page-screen "remembers the view"; front-view.test "viewKey writes what viewOf reads". _Source:_ [`source/features/mess/lib/front-view.ts:12-15`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/front-view.ts#L12-L15)
- **MESS-009** [MUST] Switching to By Issue and back to Latest restores the previously narrowed section. _Verify:_ jest front-page-screen "narrows Latest to the section picked, and keeps it across a visit to By Issue". _Source:_ [`source/features/mess/front-page-screen.tsx:75,81`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L75)
- **MESS-010** [MUST] A saved view naming an unknown mode or section opens By Issue with no section. _Verify:_ jest front-view.test `viewOf`. _Source:_ [`source/features/mess/lib/front-view.ts:21-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/front-view.ts#L21-L28)
- **MESS-011** [MUST] A link `/messenger?view=<Issues|Latest>[&section=<main section>]` opens and saves that view. A link with any other `view` or `section` leaves the saved view unchanged. _Verify:_ jest front-page-screen "opens on the view a link names…", "keeps the remembered view when a link names none"; UI `navigate(latestNarrowedTo:)`. _Source:_ [`source/features/mess/lib/front-view.ts:35-40`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/front-view.ts#L35-L40)
- **MESS-012** [MUST] `Contact` navigates to `/messenger/about` and `Staff` to `/messenger/staff`. _Verify:_ manual. _Source:_ [`source/features/mess/front-page-screen.tsx:106-113,195`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L106-L113)
- **MESS-013** [MUST] Front-page pull to refresh refetches only the active view's Mess queries, each infinite query cut to its first page first. _Verify:_ jest front-page-screen "pull-to-refresh fetches only the first page…", "pull-to-refresh on a narrowed Latest fetches that section, and nothing else". _Source:_ [`source/features/mess/front-page-screen.tsx:198-202`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L198-L202); [`source/lib/infinite-data.ts:28-34`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/infinite-data.ts#L28-L34)

**By Issue grid**

- **MESS-014** [MUST] By Issue shows the newest issue as a top tile (id `mess-top-tile`), then the other issues as tiles (id `mess-issue-tile`) under year headings. _Verify:_ jest issue-grid "leads with the newest issue as the top tile…"; UI `testOlafMessengerIssuesListTheirSectionsAndGridTheRest`. _Source:_ [`source/features/mess/issue-grid.tsx:157-201`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L157-L201)
- **MESS-015** [MUST] Each year heading shows the year and `N issue`/`N issues`, counting every loaded issue of that year including the top tile. _Verify:_ jest issue-grid "heads each year…"; issue-grid.test `yearGroups`. _Source:_ [`source/features/mess/lib/issue-grid.ts:17-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issue-grid.ts#L17-L31); [`source/features/mess/issue-grid.tsx:175-181`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L175-L181)
- **MESS-016** [MUST] Tiles are 2 per row in portrait and 4 per row in landscape, and a short last row keeps full-row tile widths. _Verify:_ jest issue-grid.test `rowsOf`. _Source:_ [`source/features/mess/issue-grid.tsx:143,184-197`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L143)
- **MESS-017** [MUST] The top tile uses a wide layout when window width exceeds height, and a near-square portrait layout otherwise. _Verify:_ jest issue-grid "lays the top tile out wide in landscape". _Source:_ [`source/features/mess/issue-grid.tsx:116`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L116); [`modules/mess-issue-tile/ios/MessIssueTileView.swift:126-133`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/mess-issue-tile/ios/MessIssueTileView.swift#L126-L133)
- **MESS-018** [MUST] The top tile sets its lead story's paragraphs, quotes and list items in columns, with blank paper until the issue's stories load. _Verify:_ jest issue-grid "gives the top tile blank paper until its lead story loads"; issue-grid.test `leadParagraphs`. _Source:_ [`source/features/mess/issue-grid.tsx:104-122`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L104-L122)
- **MESS-019** [MUST] A grid tile whose lead has no photo fetches that post's text (`posts/<id>?_fields=content`) and sets it below the fold. A lead with a photo, found or not, triggers no such fetch. _Verify:_ jest issue-grid "sets a tile with no photo…", "asks for no words for a tile with a photo", "…whose address wasn't found". _Source:_ [`source/features/mess/issue-grid.tsx:125-140`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L125-L140)
- **MESS-020** [MUST] Tapping a tile opens `/messenger/issue?key=<issue key>`. _Verify:_ jest front-page-screen "opens an issue on its own page from its tile"; UI `openSecondIssue`. _Source:_ [`source/features/mess/front-page-screen.tsx:125-128`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L125-L128)
- **MESS-021** [MUST] The grid loads the next issue page whenever its end comes into view, until a short or empty page. _Verify:_ jest issue-grid "fetches the next page each time the end comes into view…"; UI `scrollIssues(untilAnIssueFrom: "2025")`. _Source:_ [`source/features/mess/next-page-row.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/next-page-row.tsx)
- **MESS-022** [MUST] When a later page fails, loaded tiles remain and the end row becomes `A problem occurred while loading: <error>` with `Try Again`. _Verify:_ jest issue-grid "keeps the loaded issues when a further page fails…". _Source:_ [`source/features/mess/next-page-row.tsx:23-25`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/next-page-row.tsx#L23-L25)
- **MESS-023** [MUST] By Issue with an empty issue list shows `The Mess has no issues yet.`. _Verify:_ jest front-page-screen "says so when the paper has no issues". _Source:_ [`source/features/mess/front-page-screen.tsx:132`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L132)
- **MESS-024** [MUST] When the issue list fails, By Issue shows the error notice with `Try Again` and, below it, Latest's saved stories without fetching them. _Verify:_ jest front-page-screen "when the issue list fails, offers Try Again over the saved latest stories". _Source:_ [`source/features/mess/front-page-screen.tsx:133-140,154-157`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/front-page-screen.tsx#L133-L140)
- **MESS-025** [MUST] Offline with nothing cached, a page shows `No connection. This page loads when you’re back online.` instead of a spinner. By Issue also shows the saved Latest stories under it. _Verify:_ jest front-page-screen "says the issues load once back online…", "offline with no issues cached, shows the saved latest stories…". _Source:_ [`source/features/mess/page-notice.tsx:28-36`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/page-notice.tsx#L28-L36)
- **MESS-026** [MUST] A tile's stain count is 0 until 2 stories are read (1 for a one-story issue), then 1, 2 at ≥50%, 3 at ≥75%, and 4 when all are read. _Verify:_ jest issue-grid.test `stainCount`. _Source:_ [`source/features/mess/lib/issue-grid.ts:51-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issue-grid.ts#L51-L58)
- **MESS-027** [MUST] Stain positions and sheet handling are deterministic per issue key, and adding a stain never moves earlier ones. _Verify:_ jest issue-grid.test `stainMarks`, `sheetShape`. _Source:_ [`source/features/mess/lib/issue-grid.ts:100-146`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issue-grid.ts#L100-L146)
- **MESS-028** [MUST] Tiles use the stain kind (coffee/tea/none) and photo tone (auto/color/sepia) chosen in Customize. With `none`, no rings are drawn. _Verify:_ jest issue-grid "stains an issue…in the kind they chose", "hands each tile the reader's photo tone". _Source:_ [`source/features/mess/issue-grid.tsx:77-96`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L77-L96); [`modules/mess-issue-tile/ios/Stains.swift:15-26,34-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/mess-issue-tile/ios/Stains.swift#L15-L26)
- **MESS-029** [MUST] A tile's VoiceOver label is `<Month D, YYYY>[, special edition], <lead title>[, <r> of <n> stories read]`, and the tile is one button. _Verify:_ jest issue-grid.test `tileLabel`. _Source:_ [`source/features/mess/lib/issue-grid.ts:187-193`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issue-grid.ts#L187-L193); [`modules/mess-issue-tile/ios/MessIssueTileView.swift:82-84`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/mess-issue-tile/ios/MessIssueTileView.swift#L82-L84)
- **MESS-030** [SHOULD] The tile draws the nameplate `The Olaf Messenger`, the date in uppercase, and `Special Edition` in red for special issues. A lead with a known photo shows a placeholder until the photo loads. _Verify:_ manual. _Source:_ [`modules/mess-issue-tile/ios/TileSheet.swift:140-162,229-251`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/mess-issue-tile/ios/TileSheet.swift#L140-L162)
- **MESS-031** [SHOULD] A tile's photo download that fails retries with backoff (2s doubling to 60s) while the tile stays on screen. _Verify:_ manual. _Source:_ [`modules/mess-issue-tile/ios/MessIssueTileView.swift:142-159`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/mess-issue-tile/ios/MessIssueTileView.swift#L142-L159)
- **MESS-032** [SHOULD] Opening a story redraws only the tile of the issue it belongs to. Tiles that stay in their row keep their view when a newer issue arrives. _Verify:_ jest issue-grid "draws again only the tile…", "keeps the tiles that stay in their row…". _Source:_ [`source/features/mess/issue-grid.tsx:67-101,182-186`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-grid.tsx#L67-L101)

**Issue grouping**

- **MESS-033** [MUST] Issues are formed from Monday–Sunday weeks of paper-local post days. A week of at least 5 regular posts is an issue. _Verify:_ jest issues.test `groupIssues` "finds the spring's eight issues…", "runs a week from Monday…". _Source:_ [`source/features/mess/lib/issues.ts:96-130`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issues.ts#L96-L130)
- **MESS-034** [MUST] A regular week with fewer than 5 posts joins the most recent regular issue before it (never a special edition), and is dropped if no issue is older. _Verify:_ jest issues.test "joins a quiet week to the regular issue before it, not to a special edition between", "leaves out a stray older than every issue". _Source:_ [`source/features/mess/lib/issues.ts:118-134`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issues.ts#L118-L134)
- **MESS-035** [MUST] Posts in any category under `Special Edition` form a separate issue for their week, whatever their count, keyed `special:<Monday>`. _Verify:_ jest issues.test "makes a special edition…however few there are", "keeps a special edition apart…". _Source:_ [`source/features/mess/lib/issues.ts:110-115,127`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issues.ts#L110-L115)
- **MESS-036** [MUST] An issue's day is the busiest day of its own week's posts, with the newest winning ties. Strays never set the day or the lead. _Verify:_ jest issues.test "names a week's issue by its busiest day…", "leads and names an issue by its own week's posts…". _Source:_ [`source/features/mess/lib/issues.ts:62-74,138-140`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issues.ts#L62-L74)
- **MESS-037** [MUST] The lead is the newest featured story, else the newest News story with a real photo, else the newest story. _Verify:_ jest shelves.test `leadStory`. _Source:_ [`source/features/mess/lib/shelves.ts:17-23`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/shelves.ts#L17-L23)
- **MESS-038** [MUST] While more pages remain, the oldest loaded week (special edition included) is left out. Posts repeated across pages count once. _Verify:_ jest issues.test "leaves out the oldest week…", "counts a post once when it arrives on two pages". _Source:_ [`source/features/mess/lib/issues.ts:97-107`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issues.ts#L97-L107)
- **MESS-039** [MUST] Issues sort newest day first, and a special edition on the same day lists first. _Verify:_ jest issues.test "tells apart a special edition and the regular issue printed the same day". _Source:_ [`source/features/mess/lib/issues.ts:158-161`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issues.ts#L158-L161)
- **MESS-040** [MUST] Issue dates display as `MMMM D, YYYY` computed in UTC, so the device time zone never changes the day. Issue names prefix `Special Edition · ` for specials. _Verify:_ jest issues.test `issueName`. _Source:_ [`source/features/mess/lib/issues.ts:168-181`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/issues.ts#L168-L181)
- **MESS-041** [MUST] Featured media ids 35393, 22795 and 28499 (Mess logos), and media id 0, count as no photo. _Verify:_ jest posts.test "treats the Mess logo as no photo", "treats the white Mess logo…". _Source:_ [`source/features/mess/lib/posts.ts:13,127`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/posts.ts#L13)

**Issue page**

- **MESS-042** [MUST] The issue screen is titled `The Olaf Messenger` over the issue name, and its Back title (for pushed screens) is the issue date. _Verify:_ jest issue-screen "lays out the issue its key names, titled…". _Source:_ [`source/features/mess/issue-screen.tsx:43-48`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-screen.tsx#L43-L48)
- **MESS-043** [MUST] An issue key not in the loaded issue list shows `Issue Unavailable` with the `newspaper` icon. It shows loading while the list loads and `Couldn’t Load`/`Try Again` if the list fails. _Verify:_ jest issue-screen "says an issue the list does not hold is unavailable". _Source:_ [`source/features/mess/issue-unavailable.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-unavailable.tsx)
- **MESS-044** [MUST] The issue page leads with the story whose id is the issue's `leadId` (falling back to the lead rule). The lead is left off its shelf. _Verify:_ jest issue-page "leads with the story the issue list named…". _Source:_ [`source/features/mess/issue-page.tsx:206-212`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L206-L212)
- **MESS-045** [MUST] The lead shows its photo at column width (aspect kept), its headline, and the credit `<Section short> · <writers>`. Its label is `<title>, <credit>` and its id `mess-lead-story`. _Verify:_ jest issue-page "lays an issue out…". _Source:_ [`source/features/mess/issue-page.tsx:232-255`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L232-L255); [`source/features/mess/lib/byline.ts:108-112`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/byline.ts#L108-L112)
- **MESS-046** [MUST] After the lead come shelves for News, Opinions, Arts & Entertainment, Sports and Variety, in that order, skipping empty ones. Stories newest first. _Verify:_ jest shelves.test `shelvesOf`. _Source:_ [`source/features/mess/lib/shelves.ts:33-46`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/shelves.ts#L33-L46)
- **MESS-047** [MUST] Each shelf heading has `All ›` (label `All <Section>`), which opens `/messenger/issue-section?key=…&section=<Section>`. _Verify:_ jest issue-screen "\"All ›\" opens the list…"; UI `openSectionAndComeBack`. _Source:_ [`source/features/mess/issue-page.tsx:264-286`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L264-L286); [`source/features/mess/issue-screen.tsx:36-38`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-screen.tsx#L36-L38)
- **MESS-048** [MUST] A shelf of up to 7 stories shows all of them. A longer shelf shows 6 cards and a More tile with up to 3 hidden headlines and `N more ›`, labelled `N more <Section> stories`, which opens the section list. _Verify:_ jest issue-page "shows a shelf of seven whole…", "ends a longer shelf after six…". _Source:_ [`source/features/mess/issue-page.tsx:299-316,365-386`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L299-L316)
- **MESS-049** [MUST] Stories in no main section appear last under `More` (no `All ›`) as a grid of two cards per row, both fully on screen. _Verify:_ jest issue-page "lays the More shelf out last as a grid…", "ends a short More grid on a lone card"; UI `verifyMoreGridsItsStories`. _Source:_ [`source/features/mess/issue-page.tsx:330-351`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L330-L351)
- **MESS-050** [MUST] A card with a photo shows the photo cropped 3:2 and the headline (≤3 lines). A card without a photo is a tinted card headed by its column (else short section) with the headline (≤6 lines), labelled `<title>, <kicker>`. _Verify:_ jest issue-page "gives a story with no photo a text-only card…". _Source:_ [`source/features/mess/issue-page.tsx:400-434`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L400-L434)
- **MESS-051** [MUST] A Variety › Photo card is drawn on dark paper (`#1C1A17`, ink `#EDE8DF`) while `keepPhotoStoriesDark` is on. _Verify:_ manual. _Source:_ [`source/features/mess/issue-page.tsx:94-110,402-424`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L94-L110)
- **MESS-052** [MUST] Tapping the lead or a card opens the reader. A crossword or puzzle card opens its game URL directly and records the story as opened. _Verify:_ jest issue-page "opens a card's story…", "opens a crossword's card straight to its puzzle". _Source:_ [`source/features/mess/use-open-story.ts:14-21`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/use-open-story.ts#L14-L21)
- **MESS-053** [MUST] An issue's stories are fetched by id in batches of at most 100 (`posts?include=…&per_page=100&_embed=true`), and all of them are kept. _Verify:_ jest query.test "asks for an issue of more than 100 stories 100 at a time…". _Source:_ [`source/features/mess/query.ts:239-252`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L239-L252)
- **MESS-054** [MUST] Only the newest issue's stories are persisted for the next launch. _Verify:_ jest front-page-screen "saves the top tile's issue…and no other issue"; issue-screen "saves the newest issue…". _Source:_ [`source/features/mess/use-mess-issues.ts:33-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/use-mess-issues.ts#L33-L41); [`source/features/mess/query.ts:228-230`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L228-L230)
- **MESS-055** [MUST] When an issue's story-id set changes, the new set is fetched, the previous set's stories stay visible meanwhile, and the old set's cache entry is removed. Another issue's stories are never shown. _Verify:_ jest query.test "drops an issue's older sets…", "shows an issue's stories while its changed set loads…"; front-page-screen "fetches the top tile's issue again…". _Source:_ [`source/features/mess/query.ts:234-259`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L234-L259)
- **MESS-056** [MUST] Issue-page pull to refresh refetches the issue list and then the active issue queries, picking up a story added to the issue. _Verify:_ jest issue-screen "pull-to-refresh fetches the issue list again…". _Source:_ [`source/features/mess/issue-screen.tsx:19-22`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-screen.tsx#L19-L22)
- **MESS-057** [MUST] If an issue's stories fail, the page shows the error notice with `Try Again`; offline with nothing cached, the offline line. _Verify:_ jest issue-page "offers Try Again…", "says it loads once back online…". _Source:_ [`source/features/mess/issue-page.tsx:170-181`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-page.tsx#L170-L181)
- **MESS-058** [MUST] Returning from a section list leaves the issue page scrolled where it was. _Verify:_ UI `testOlafMessengerIssuesListTheirSectionsAndGridTheRest`. _Source:_ [`uitests/Screens/MessIssueScreen.swift:23-36`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/uitests/Screens/MessIssueScreen.swift#L23-L36)
- **MESS-059** [MUST] The issue-section screen is titled with the section name over the issue name, and lists every story of that issue in the section (lead included) as rows from the already-loaded issue. _Verify:_ jest issue-section-screen tests. _Source:_ [`source/features/mess/issue-section-screen.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/issue-section-screen.tsx); [`source/features/mess/lib/shelves.ts:52-54`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/shelves.ts#L52-L54)

**Latest, sections and columns**

- **MESS-060** [MUST] Latest with no section lists the feed's stories as rows, loading the next page when the end appears. A page counts as full when it is as long as the first page. _Verify:_ jest latest-page "lists the newest stories", "loads the next page…until the last", "asks for no more after a short first page". _Source:_ [`source/features/mess/query.ts:103-117`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L103-L117)
- **MESS-061** [MUST] Latest narrowed to a section shows that section's child columns as chips, A–Z, then the section category's stories, 30 per page. _Verify:_ jest section-page "offers a section's columns A–Z as chips…"; latest-page "narrowed to a section…". _Source:_ [`source/features/mess/section-page.tsx:26-79`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/section-page.tsx#L26-L79); [`source/features/mess/lib/filter.ts:15-24`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/filter.ts#L15-L24)
- **MESS-062** [MUST] A section without child columns shows no chip row. _Verify:_ jest section-page "offers no column chips…". _Source:_ [`source/features/mess/section-page.tsx:65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/section-page.tsx#L65)
- **MESS-063** [MUST] Tapping a column chip opens `/messenger/column?id=<categoryId>`, titled with the column name. _Verify:_ jest section-page "opens a column on a page of its own…"; column-screen "is titled with the column's name alone"; UI `openColumn`. _Source:_ [`source/features/mess/section-page.tsx:37-39`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/section-page.tsx#L37-L39); [`source/features/mess/column-screen.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/column-screen.tsx)
- **MESS-064** [MUST] A saved section the category tree lacks shows `The Mess has no <Section> section right now.`. _Verify:_ jest section-page "says the section is missing…". _Source:_ [`source/features/mess/section-page.tsx:69-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/section-page.tsx#L69-L71)
- **MESS-065** [MUST] A section's story failure shows `Try Again` and keeps the column chips. _Verify:_ jest section-page "offers Try Again when its stories fail, and still offers its columns". _Source:_ [`source/features/mess/section-page.tsx:62-68`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/section-page.tsx#L62-L68); `story-list.tsx:115-121`
- **MESS-066** [MUST] Column pull to refresh refetches only that column's first page. _Verify:_ jest column-screen "pull-to-refresh fetches the column's first page, and nothing else". _Source:_ [`source/features/mess/column-screen.tsx:19`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/column-screen.tsx#L19)
- **MESS-067** [MUST] A story row shows a 56pt photo (or a kind glyph for puzzles, Playlist, Short Story, Poetry and Horoscopes; else a blank tinted square), the serif headline (≤3 lines), and `<writers> · <Mon D>`. Label `<title>, <credit>`, id `mess-row-<id>`. _Verify:_ jest row-glyph.test; latest-page "lists the newest stories". _Source:_ [`source/features/mess/story-list.tsx:60-95`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-list.tsx#L60-L95); [`source/features/mess/lib/row-glyph.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/row-glyph.ts)
- **MESS-068** [MUST] A puzzle row shows the external accessory, is exposed as a link, and opens the puzzle URL rather than the reader. _Verify:_ jest column-screen "opens a crossword's puzzle straight from its row", "opens a puzzle from its row among other stories too". _Source:_ [`source/features/mess/story-list.tsx:62-92`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-list.tsx#L62-L92)
- **MESS-069** [MUST] An empty story list shows `No stories yet`. _Verify:_ manual. _Source:_ [`source/features/mess/story-list.tsx:100`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-list.tsx#L100)
- **MESS-070** [MUST] A column chip shows the column's glyph (unknown columns show `newspaper`), has id `mess-column-chip`, and is labelled by the column name. _Verify:_ jest row-glyph.test `columnGlyph`. _Source:_ [`source/features/mess/chip.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/chip.tsx); [`source/features/mess/lib/row-glyph.ts:6-47`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/row-glyph.ts#L6-L47)
- **MESS-071** [MUST] `/messenger/crosswords` shows the column named `Crossword` (found by name). If there is none it shows `The Messenger has no crosswords right now.` under the title `Crossword`. _Verify:_ jest puzzle.test `crosswordColumnId`; manual. _Source:_ [`source/features/mess/crosswords-screen.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/crosswords-screen.tsx)

**Story reader – loading and chrome**

- **MESS-072** [MUST] The reader's bar is transparent and untitled, with right toolbar buttons `Share Story` (shares the story link) and `Open in Safari` (opens the link in the system browser). _Verify:_ jest story-screen "leaves the navigation bar untitled"; manual for buttons. _Source:_ [`source/features/mess/story-screen.tsx:92-110`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-screen.tsx#L92-L110)
- **MESS-073** [MUST] Opening the reader records the story id in `openedStories` immediately, even while loading, and each id is stored once. _Verify:_ jest story-screen "counts a story as read once it opens", "…while it is still loading"; store.test "recordOpened remembers each story once". _Source:_ [`source/features/mess/story-screen.tsx:56-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-screen.tsx#L56-L58); `store.ts:53-56`
- **MESS-074** [MUST] A story present in any loaded feed page renders without fetching the single post. _Verify:_ jest story-screen "reads a story in the cached feed…", "reads a story from a later page of the feed…". _Source:_ [`source/features/mess/use-mess-story.ts:21-33`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/use-mess-story.ts#L21-L33)
- **MESS-075** [MUST] A story not in the loaded feed is fetched alone (`posts/<id>?_embed=true`), and stays shown if a later feed refetch fails. _Verify:_ jest story-screen "fetches a story that is not in the feed on its own", "keeps a story from outside the feed…". _Source:_ [`source/features/mess/use-mess-story.ts:30-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/use-mess-story.ts#L30-L44)
- **MESS-076** [MUST] The reader shows `Loading…` while the feed loads, and `Couldn’t Load`/`Try Again` when the feed or single fetch fails. _Verify:_ jest story-screen "shows the loading view…", "offers Try Again when the feed fails", "offers Try Again when a story outside the feed fails". _Source:_ [`source/features/mess/story-lookup-notice.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-lookup-notice.tsx)
- **MESS-077** [MUST] A post that parses to no story, or a non-numeric id, shows `Story Unavailable` with no retry. _Verify:_ jest story-screen "says a story is unavailable when its post comes back empty, without retrying", "…when the id is not a number". _Source:_ [`source/features/mess/query.ts:120-139`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L120-L139); `use-mess-story.ts:35-43`
- **MESS-078** [MUST] Opening a story already open further down the stack from a series row pushes a new screen, and Back retraces each step in order. _Verify:_ UI `testSeriesStoriesStackInTheOrderTheyWereOpened`. _Source:_ [`app/_layout.tsx:40-44`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L40-L44); [`source/features/mess/series-row.tsx:83-91`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/series-row.tsx#L83-L91)

**Story reader – header and body**

- **MESS-079** [MUST] The standard header shows the kicker (`<Section short> · <Column>`; `Arts & Entertainment` shortened to `A&E`), the serif bold headline (id `mess-story-headline`, header trait), the byline `By A, B and C`, and the date `Month D, YYYY`. _Verify:_ jest story-screen "shows the headline, kicker and byline"; byline.test. _Source:_ [`source/features/mess/story-header.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-header.tsx); `lib/byline.ts`
- **MESS-080** [MUST] Poem and feature stories use the quiet header: kicker, italic serif title, and one line `<writers> · <Month D, YYYY>`, with wider (28pt) margins. _Verify:_ jest story-screen "sets a poem under a quieter header…", "sets a feature page under the quiet header…". _Source:_ [`source/features/mess/quiet-header.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/quiet-header.tsx); `story-screen.tsx:63-65`
- **MESS-081** [MUST] Next to the byline, the first writer's staff-profile photo (30pt round) appears. A blank circle holds the place while loading. Nothing shows for no writer, no profile, no photo, or a failed load. _Verify:_ jest byline-avatar tests; quiet-header tests. _Source:_ [`source/features/mess/byline-avatar.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/byline-avatar.tsx)
- **MESS-082** [MUST] The lead photo appears under the header at column width with its caption, except for comic/artwork and playlist layouts. _Verify:_ jest story-screen "draws a comic once…", "draws a Playlist post's picture once…". _Source:_ [`source/features/mess/story-screen.tsx:120-124`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-screen.tsx#L120-L124)
- **MESS-083** [MUST] Consecutive paragraphs, quotes and lists render as one selectable serif text, with links in Mess red and 14pt paragraph spacing. Figures, embeds and galleries end the stretch. _Verify:_ jest story-screen "draws the paragraphs…as one text…", "sets prose as serif body text…", "ends a stretch of prose at a figure"; prose.test. _Source:_ [`source/features/mess/lib/prose.ts:60-74`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/prose.ts#L60-L74); `story-blocks.tsx:131-166`
- **MESS-084** [MUST] The first paragraph's first up to 4 words (before any line break) are set in small caps when it starts with a plain run. _Verify:_ jest story-screen "sets the opening words…"; opening.test. _Source:_ [`source/features/mess/lib/opening.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/opening.ts)
- **MESS-085** [MUST] Bare URLs in prose become tappable links, excluding trailing punctuation and unmatched closing brackets. _Verify:_ jest markdown.test, prose.test "links a bare URL…". _Source:_ [`source/features/mess/lib/markdown.ts:10-66`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/markdown.ts#L10-L66)
- **MESS-086** [MUST] Links in story text open according to the app's link setting (`openUrl`). _Verify:_ manual. _Source:_ [`source/features/mess/story-screen.tsx:32`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-screen.tsx#L32)
- **MESS-087** [MUST] An article with an empty body shows a card `Read on olafmessenger.com` that opens the story link. _Verify:_ jest story-screen "sends a story with no body to olafmessenger.com". _Source:_ [`source/features/mess/story-screen.tsx:187-195`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-screen.tsx#L187-L195)
- **MESS-088** [MUST] An iframe embed in the body appears as a card `Open the playlist or video on the web` that opens the story link. _Verify:_ jest story-screen "offers one link, not two…". _Source:_ [`source/features/mess/story-blocks.tsx:156-163`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-blocks.tsx#L156-L163)
- **MESS-089** [MUST] Tapping a lead photo or body figure opens the image viewer with `{id, url}`. Its VoiceOver label is the caption, or `<title>, by <writers>` when uncaptioned, and the caption text below is hidden from VoiceOver. _Verify:_ jest story-screen "opens an article's lead photo in the viewer…", "opens a figure with no caption…", "hides a caption from VoiceOver…". _Source:_ [`source/features/mess/story-blocks.tsx:178-199`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-blocks.tsx#L178-L199)
- **MESS-090** [MUST] After the body, if any writer has a staff profile, a divider and a card per profiled writer (photo, name, bio) appear. Nothing appears until a profile arrives. _Verify:_ jest story-screen "shows a card only for a writer with a profile", "rules off…", "draws no rule…", "holds the rule back…". _Source:_ [`source/features/mess/author-card.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/author-card.tsx)
- **MESS-091** [MUST] Body images given over `http://` load from `https://`. Images without positive width and height are omitted, but their captions are kept. _Verify:_ jest blocks.test. _Source:_ [`source/features/mess/lib/blocks.ts:151-175,255-262`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/blocks.ts#L151-L175)

**Gallery**

- **MESS-092** [MUST] An SNO slideshow shows its first (HTML) photo with its credit at once. Once the media fetch succeeds, it pages through all photos in slideshow order. _Verify:_ jest story-screen "draws a gallery's first photo with its credit…", "pages through a gallery's photos once they load, counting them". _Source:_ [`source/features/mess/gallery-view.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/gallery-view.tsx); `lib/gallery.ts:59-65`
- **MESS-093** [MUST] A gallery shows `N of M` for M > 1, hidden from VoiceOver, and each photo's label is `<title>, photo by <credit>, picture i of M`. _Verify:_ jest byline.test `galleryPhotoLabel`. _Source:_ [`source/features/mess/gallery-view.tsx:75-77`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/gallery-view.tsx#L75-L77)
- **MESS-094** [MUST] Gallery page height is the tallest photo at column width, capped at 1.5× the width; taller photos are narrowed to fit. _Verify:_ jest gallery.test `galleryPageHeight`, `photoFit`. _Source:_ [`source/features/mess/lib/gallery.ts:76-86`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/gallery.ts#L76-L86)
- **MESS-095** [MUST] Gallery photos display the `large` size and zoom to the full file. Photos missing from the response are skipped. _Verify:_ jest gallery.test. _Source:_ [`source/features/mess/lib/gallery.ts:32-56`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/gallery.ts#L32-L56)

**Templates**

- **MESS-096** [MUST] A Horoscopes post with all 12 signs exactly once uses the horoscopes template. Otherwise it is an article. _Verify:_ jest horoscopes.test "falls back to an article…". _Source:_ [`source/features/mess/lib/horoscopes.ts:80-112`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/horoscopes.ts#L80-L112)
- **MESS-097** [MUST] With no remembered sign, the Horoscopes view shows the intro, `Pick your sign`, and 12 rows in zodiac order, each labelled `<Name>, <Month D to Month D>`. _Verify:_ jest horoscopes-view "asks the reader to pick a sign from twelve rows in zodiac order". _Source:_ [`source/features/mess/horoscopes-view.tsx:109-117,196-218`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/horoscopes-view.tsx#L109-L117)
- **MESS-098** [MUST] Picking a sign from the rows saves it (`lastSign`) and scrolls its section to just below the nav bar, even at AX5 text size. _Verify:_ UI `testHoroscopesOpenOnAChosenSign`, `testHoroscopesScrollToASignPickedFromTheLastRow`; jest "shows, remembers and scrolls…". _Source:_ [`source/features/mess/horoscopes-view.tsx:85-95,122-127`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/horoscopes-view.tsx#L85-L95)
- **MESS-099** [MUST] With a remembered sign, the view shows a 12-glyph grid with the chosen glyph filled and `isSelected`, the large glyph, name, dates and reading, then rows for the other 11 signs. _Verify:_ jest horoscopes-view "with Taurus remembered" tests. _Source:_ [`source/features/mess/horoscopes-view.tsx:119-148`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/horoscopes-view.tsx#L119-L148)
- **MESS-100** [MUST] Tapping a glyph in the grid saves that sign without scrolling. Tapping the current sign does nothing. _Verify:_ jest "shows and remembers the sign whose glyph is pressed, without scrolling", "does nothing when the chosen glyph is pressed again"; UI `tapSignGlyphKeepingThePlace`. _Source:_ [`source/features/mess/horoscopes-view.tsx:98-101`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/horoscopes-view.tsx#L98-L101)
- **MESS-101** [MUST] The glyph grid uses 6, 4, 3 or 2 per row (always even rows), the largest whose cells are at least the tap target and the glyph's line height at the current text size. _Verify:_ jest glyph-grid.test. _Source:_ [`source/features/mess/lib/glyph-grid.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/glyph-grid.ts)
- **MESS-102** [MUST] A remembered sign never affects a non-horoscope article. _Verify:_ jest story-screen "draws an article as an article even with a sign remembered". _Source:_ [`source/features/mess/story-screen.tsx:146-151`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-screen.tsx#L146-L151)
- **MESS-103** [MUST] A Poetry post renders line by line as written: stanzas broken by blank paragraphs, indentation ranked from leading non-breaking spaces (max 6 levels, 16pt each), and wrapped lines hanging 14pt. _Verify:_ jest poem.test; poem-view; story-screen "draws a poem's lines, each once…". _Source:_ [`source/features/mess/lib/poem.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/poem.ts); `poem-view.tsx`
- **MESS-104** [MUST] A Comic or Artwork post draws its featured photo, or else its first body figure, as one framed picture (removed from the body), then the remaining text and the series row, with no site link. _Verify:_ jest story-screen "draws a comic as a framed image…", "follows a comic's image with its remaining text and its series…"; layout.test. _Source:_ [`source/features/mess/lib/layout.ts:31-58`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/layout.ts#L31-L58)
- **MESS-105** [MUST] A Crossword/Puzzle post with a PuzzleMe placeholder shows a red `Solve the crossword` / `Solve the puzzle` button (id `mess-puzzle-solve`) opening `https://puzzleme.amuselabs.com/pmm/<type>?id=…&set=…&embed=1` (for known types; otherwise the post link), then the rest of the text. _Verify:_ jest story-screen "draws a Crossword post with a button…"; puzzle.test. _Source:_ [`source/features/mess/lib/puzzle.ts:18-65`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/puzzle.ts#L18-L65)
- **MESS-106** [MUST] A Playlist post with a Spotify reference shows its framed picture, then `Open in Spotify` (opens `https://open.spotify.com/<kind>/<id>` via the system), then Spotify's 352pt embed player, then the rest of the text. _Verify:_ jest story-screen "draws a Playlist post as a button to Spotify and Spotify's player…". _Source:_ [`source/features/mess/playlist-view.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/playlist-view.tsx)
- **MESS-107** [MUST] A Playlist post whose body names no reference fetches the post's web page as text to find one, holding one loading placeholder meanwhile. _Verify:_ jest story-screen "reads a Playlist post with nothing in its body from its web page", "holds one loading place…"; query.test messPlaylistPageOptions. _Source:_ [`source/features/mess/query.ts:315-330`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L315-L330)
- **MESS-108** [MUST] If no reference is found, or the page fails (immediately when offline), the post renders as an article plus `Open on the Mess`, unless the body already contains an embed. _Verify:_ jest story-screen "falls back to the article with a link…", "offers one link, not two…", "falls back the same way when the web page cannot be read"; query.test "fails at once when offline". _Source:_ [`source/features/mess/playlist-view.tsx:40-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/playlist-view.tsx#L40-L71)
- **MESS-109** [MUST] The Spotify player keeps its own loads, and sends any other navigation or new-window link to `openUrl`. _Verify:_ jest spotify-embed tests; spotify.test `loadsInPlayer`. _Source:_ [`source/features/mess/spotify-embed.tsx:19-28`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/spotify-embed.tsx#L19-L28)
- **MESS-110** [MUST] A Recipes post with at least one steps section and no empty or stranded section renders as intro, labelled sections of tickable rows, then what follows. Otherwise it is an article. _Verify:_ jest story-screen "draws a recipe as…"; recipe.test. _Source:_ [`source/features/mess/lib/recipe.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/recipe.ts); `recipe-view.tsx`
- **MESS-111** [MUST] Tapping a recipe row toggles its tick (faded text, check mark, `isSelected`). Ticks are per section and position, and are forgotten when the page is left. _Verify:_ jest "ticks an ingredient and a step…", "ticks a step without ticking the row in the same place…", "forgets the ticks…". _Source:_ [`source/features/mess/recipe-view.tsx:124-157`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/recipe-view.tsx#L124-L157)
- **MESS-112** [MUST] Step rows show their number counted from 1 within the section, and are labelled `Step <n>, <text>`. _Verify:_ jest story-screen recipe tests. _Source:_ [`source/features/mess/recipe-view.tsx:83,146`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/recipe-view.tsx#L83)
- **MESS-113** [MUST] The screen stays awake while a recipe is the focused page, and not on other layouts or when covered. _Verify:_ jest "keeps the screen awake on a recipe page, and not on an article", "lets the screen sleep while a recipe page is covered…", "does not keep the screen awake on a feature page". _Source:_ [`source/features/mess/recipe-view.tsx:103-106,123,135`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/recipe-view.tsx#L103-L106)
- **MESS-114** [MUST] A Photo or Short Story post shows every picture (featured first, duplicates removed) framed with its caption, each opening the viewer at its index. _Verify:_ jest story-screen "draws a Photo post's pictures, captioned…"; feature.test. _Source:_ [`source/features/mess/feature-view.tsx:36-42`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/feature-view.tsx#L36-L42); `lib/feature.ts`
- **MESS-115** [MUST] Photo-post words are footnote italic with no small-caps opening. Short-story words are body prose with a small-caps opening, followed by the series listed as titles. _Verify:_ jest "sets a Photo post's words as a caption…", "sets a Short Story as prose…", "lists a short story's series as titles…", "leaves the series row off a Photo post". _Source:_ [`source/features/mess/feature-view.tsx:12-14,43-53`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/feature-view.tsx#L12-L14)
- **MESS-116** [MUST] A Photo post with neither pictures nor words shows `Read on olafmessenger.com`; one with pictures shows no site link. _Verify:_ jest "sends a Photo post with neither picture nor words…", "offers no site link on a Photo post that has its pictures". _Source:_ [`source/features/mess/feature-view.tsx:32,49-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/feature-view.tsx#L32)
- **MESS-117** [MUST] With `keepPhotoStoriesDark` on (the default), a Variety › Photo story's page and bar are dark whatever the system appearance. The screen below stays light. Turned off, the story follows the system. _Verify:_ UI `testPhotoStoriesOpenDarkUnlessTurnedOff`; photo-story.test. _Source:_ [`source/features/mess/story-screen.tsx:42-44,61,96,111`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/story-screen.tsx#L42-L44)

**Series**

- **MESS-118** [MUST] A story's series name is the title text before its first colon (with a letter, minus `episode <x>`). Its row lists up to 6 other same-column stories with that name (case-insensitive), headed `More <newest spelling>`. _Verify:_ jest query.test messSeriesOptions "gathers the other episodes…", "heads the row with the newest episode's spelling…", "shows at most six…"; series.test. _Source:_ [`source/features/mess/query.ts:280-292`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L280-L292)
- **MESS-119** [MUST] Without other episodes, the row shows up to 6 of the first writer's other posts in the column, headed `More by <Writer>`. With no column or writer, nothing. _Verify:_ jest query.test "falls back to the writer's other work…", "gives nothing…". _Source:_ [`source/features/mess/query.ts:294-305`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L294-L305)
- **MESS-120** [MUST] The series row is hidden while loading, on failure, and when empty. _Verify:_ jest image-view "shows nothing for a series with no other stories", "shows nothing when the series fails to load". _Source:_ [`source/features/mess/series-row.tsx:85`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/series-row.tsx#L85)

**Image viewer**

- **MESS-121** [MUST] The viewer opens as a transparent modal over the story: the picture on black, `Share` top-left and `Close` top-right. _Verify:_ jest image-viewer "closes on Close", "shares the picture it shows on Share"; UI `openImageViewer`. _Source:_ [`source/components/zoom-image-viewer.tsx:136-207`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/zoom-image-viewer.tsx#L136-L207); [`app/_layout.tsx:146-149`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/_layout.tsx#L146-L149)
- **MESS-122** [MUST] The viewer shows the largest available copy (srcset maximum or the gallery's full file) of the requested picture. _Verify:_ jest image-viewer "shows the largest copy…" tests. _Source:_ [`source/features/mess/image-viewer.tsx:43-74`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/image-viewer.tsx#L43-L74)
- **MESS-123** [MUST] A `url` that isn't the story's lead photo, a body figure, or a gallery photo shows `Image Unavailable`, as does an index with no picture. Close still works. _Verify:_ jest image-viewer "says the image is unavailable for an address that is not one of the story's", "…for an index with no picture…". _Source:_ [`source/features/mess/image-viewer.tsx:50-73,116-123`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/image-viewer.tsx#L50-L73)
- **MESS-124** [MUST] The viewer shows the caption, or readable alt text if there is no caption, over the picture. _Verify:_ jest image-viewer caption/alt tests; alt.test. _Source:_ [`source/features/mess/lib/alt.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/alt.ts)
- **MESS-125** [MUST] Double-tap zooms in, and double-tap again fits. Pinch zooms up to 4×. A drag on a zoomed picture pans. _Verify:_ UI `testComicViewerZoomsPansAndClosesByDragging`. _Source:_ [`source/components/zoom-image-viewer.tsx:91-133`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/zoom-image-viewer.tsx#L91-L133); [`modules/double-tap/ios/DoubleTapModule.swift`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/modules/double-tap/ios/DoubleTapModule.swift)
- **MESS-126** [MUST] At fit, a long drag closes the viewer and a short slow drag springs back. Buttons and caption hide during a drag and return on spring-back. _Verify:_ UI `testComicViewerZoomsPansAndClosesByDragging`; jest image-viewer "closes when a drag…", "hides its buttons while…". _Source:_ [`source/components/zoom-image-viewer.tsx:140-147`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/zoom-image-viewer.tsx#L140-L147)
- **MESS-127** [MUST] A single tap on the picture toggles the buttons and caption, and an expanded caption stays expanded. _Verify:_ jest image-viewer "hides its buttons and caption on a tap…", "keeps an opened caption open…". _Source:_ [`source/components/zoom-image-viewer.tsx:77-79,186-205`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/zoom-image-viewer.tsx#L77-L79)
- **MESS-128** [MUST] The VoiceOver escape gesture closes the viewer, and a double press of Close dismisses only once. _Verify:_ jest image-viewer "closes on the VoiceOver escape gesture". _Source:_ [`source/components/zoom-image-viewer.tsx:139`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/zoom-image-viewer.tsx#L139); [`source/lib/use-dismiss-once.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/lib/use-dismiss-once.ts)
- **MESS-129** [MUST] Without a picture there is no Share button. _Verify:_ jest image-viewer "offers no Share when there is no picture". _Source:_ [`source/components/zoom-image-viewer.tsx:157-170`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/components/zoom-image-viewer.tsx#L157-L170)

**Contact, Staff**

- **MESS-130** [MUST] Contact is titled `Contact` and lists one section per `<h2>` of the paper's About page (trailing ellipsis removed), with contact rows (role + email) and then prose paragraphs. _Verify:_ jest about-screen "is titled Contact alone", "lists the About page's headings…"; about.test. _Source:_ [`source/features/mess/about-screen.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/about-screen.tsx); `lib/about.ts`
- **MESS-131** [MUST] Tapping a contact row composes an email to its address. The row is styled as leaving the app. _Verify:_ jest about-screen "writes to the address a row names…". _Source:_ [`source/features/mess/about-screen.tsx:31-38`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/about-screen.tsx#L31-L38)
- **MESS-132** [MUST] Contact shows the error notice with `Try Again` when the page fails, is missing, or has no headings. _Verify:_ jest about-screen "says the page failed to load…"; about.test "fails when…". _Source:_ [`source/features/mess/lib/about.ts:21,45`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/about.ts#L21)
- **MESS-133** [MUST] Staff is titled `Staff` over the newest staff year (the newest `YYYY-YYYY` term with members), and fetches all pages of 100 profiles in sequence. _Verify:_ jest staff-screen "is titled Staff, over the year it lists"; query.test messStaffOptions. _Source:_ [`source/features/mess/query.ts:391-422`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L391-L422)
- **MESS-134** [MUST] Staff groups people as `Leadership`, `Section Editors`, `Writers`, `Visuals`, `Copy Desk`, `Other Staff` by role keywords, hides empty groups, and orders by rule, then assistants, then role, then name. _Verify:_ jest staff.test `groupStaff`; staff-screen "lists the staff as tiles in groups…". _Source:_ [`source/features/mess/lib/staff.ts:8-71`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/staff.ts#L8-L71)
- **MESS-135** [MUST] Staff tiles show photo or initials and name (no role). A tap opens `/messenger/staff/<profileId>`. _Verify:_ jest staff-screen "opens a person's page by their profile's id". _Source:_ [`source/features/mess/staff-screen.tsx:73-92`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/staff-screen.tsx#L73-L92)
- **MESS-136** [MUST] Staff with no populated year shows `The Messenger has listed no staff yet.`. _Verify:_ jest staff-screen "says so when the paper lists nobody…"; query.test "lists nobody, rather than failing…". _Source:_ [`source/features/mess/staff-screen.tsx:56-59`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/staff-screen.tsx#L56-L59)
- **MESS-137** [MUST] A staff member page shows name, role and photo, plus an `About` section with the bio when the bio is non-empty, without fetching anything itself. _Verify:_ jest staff-screen "shows the person's name, role and bio". _Source:_ [`source/features/mess/staff-screen.tsx:116-174`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/staff-screen.tsx#L116-L174)
- **MESS-138** [MUST] A staff member page keeps showing the person if a refetch drops them. An unknown id shows `Staff Member Not Found`. _Verify:_ jest staff-screen "keeps showing the person…", "says so when nobody on the staff has that id". _Source:_ [`source/features/mess/staff-screen.tsx:120-145`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/staff-screen.tsx#L120-L145)
- **MESS-139** [MUST] A profile's role comes from its excerpt, unless WordPress generated the excerpt (ellipsis-terminated, more than 8 words, or equal to the bio). Photos use the `medium` size when available. _Verify:_ jest profiles.test. _Source:_ [`source/features/mess/lib/profiles.ts:29-36,70-87`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/profiles.ts#L29-L36)

**Customize sheet and persisted state**

- **MESS-140** [MUST] The Customize sheet is a form sheet titled `Customize` with a `Close` button. Its `Issues` section holds `Paper Stains` (`Coffee`/`Tea`/`None`) and `Front Page Photos` (`Automatic`/`Color`/`Sepia`). Its `Stories` section holds the toggle `Dark page for Photo stories`. _Verify:_ UI `MessCustomizeScreen.checkOpen/close`; jest issue-stains-row, photo-tone-row. _Source:_ [`app/messenger/customize/index.tsx`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/app/messenger/customize/index.tsx)
- **MESS-141** [MUST] Customize changes apply immediately and persist in `mess-preferences`. _Verify:_ UI `testPhotoStoriesOpenDarkUnlessTurnedOff`; jest store.test. _Source:_ [`source/features/mess/store.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/store.ts)
- **MESS-142** [MUST] The defaults are stain `coffee`, tone `auto`, Photo stories dark `true`, no sign, and no opened stories. _Verify:_ jest store.test. _Source:_ [`source/features/mess/store.ts:33-39`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/store.ts#L33-L39)
- **MESS-143** [MUST] Migrating from an older `mess-preferences` keeps a valid `lastSign` and resets everything else to defaults. A non-object resets all. _Verify:_ jest store.test "a saved sign from before…", "a saved state that is not an object starts over". _Source:_ [`source/features/mess/store.ts:42-46`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/store.ts#L42-L46)

**Data and caching**

- **MESS-144** [MUST] The Mess feed and REST root come from manifest entry `mess` of type `application/vnd.wordpress.v2.posts+json`. Any other type falls back to the bundled `https://olafmessenger.com/wp-json/wp/v2/posts?per_page=50&_embed=true`. _Verify:_ jest query.test "reads the WordPress feed even when the live manifest lists feed-items"; wp-root.test. _Source:_ [`source/features/mess/query.ts:36-39`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L36-L39); `lib/wp-root.ts`
- **MESS-145** [MUST] Every story, issue and series fetch also needs the category tree, and fails if it fails. The tree is shared and cached for 1 day. _Verify:_ jest query.test "shares one category tree with the feed". _Source:_ [`source/features/mess/query.ts:42-55,69-72`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L42-L55)
- **MESS-146** [MUST] A page past the end (HTTP 400, code `rest_post_invalid_page_number`, page > 1) ends a list quietly. Any other error fails that page. _Verify:_ jest paging.test; query.test "reads WordPress's answer for a page past the last…", "still fails a page on any other error". _Source:_ [`source/features/mess/lib/paging.ts:29-41`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/paging.ts#L29-L41)
- **MESS-147** [MUST] Pages after the first are requested by appending `page=<n>` to the unchanged URL. _Verify:_ jest paging.test `pageHref`. _Source:_ [`source/features/mess/lib/paging.ts:7-12`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/paging.ts#L7-L12)
- **MESS-148** [MUST] Stale times: feed, story, category and issue list 5 min; categories, issue stories, lead text, series, playlist page, gallery, profile, About and staff 1 day. _Verify:_ jest query.test "keys an issue…and keeps it for a day". _Source:_ [`source/features/mess/query.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts)
- **MESS-149** [MUST] Infinite lists (feed, category, issues) persist only their first page. Lead text is never persisted. _Verify:_ jest query.test "saves only its first page for the next launch". _Source:_ [`source/features/mess/query.ts:110,172,188,153`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L110); [`source/init/tanstack-query.ts:75-88`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/init/tanstack-query.ts#L75-L88)
- **MESS-150** [MUST] The issue list fetches light fields (`id,date,title,categories,featured_media`, 100 per page) plus one `media?include=` lookup per page for photo URLs. If the lookup fails, URLs are null and the page is still kept. _Verify:_ jest query.test "looks up the page's photos in one request". _Source:_ [`source/features/mess/query.ts:183-216`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/query.ts#L183-L216)
- **MESS-151** [MUST] Post placement: the section is the top-level root (preferring the five main sections; never a Featured flag or `Uncategorized`), and the column is a child of that root. `featured` is true when any category name starts with "Featured". _Verify:_ jest posts.test. _Source:_ [`source/features/mess/lib/posts.ts:92-112`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/posts.ts#L92-L112)
- **MESS-152** [MUST] A malformed post is skipped. A non-empty answer in which every post is malformed fails. _Verify:_ jest posts.test, issues.test "throws when every post is malformed". _Source:_ [`source/features/mess/lib/posts.ts:184-189`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/posts.ts#L184-L189)
- **MESS-153** [MUST] A story excerpt drops leading web addresses. _Verify:_ jest posts.test "a story excerpt". _Source:_ [`source/features/mess/lib/posts.ts:145-153`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/posts.ts#L145-L153)
- **MESS-154** [DEV] Under `--uitesting` every Mess fetch is answered from `__fixtures__/mess.json` by `"<format> <href>"`; a missing fixture throws a named error. Under `--record-fixtures`, answers are appended to `fixture-recording.jsonl`. _Verify:_ jest fixtures.test, fixtures-stubbed.test. _Source:_ [`source/features/mess/lib/fixtures.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/fixtures.ts)

**Server proxy (ccc-server)**

- **MESS-155** [SHOULD] ccc-server's `/v1/news/mess/wp/v2/:resource[/:id]` forwards only allow-listed resources and parameters to `https://olafmessenger.com/wp-json/wp/v2`. Anything else returns 404 or 400. _Verify:_ ccc-server mess.test `rulesFor`. _Source:_ [`ccc-server:source/ccci-stolaf-college/v1/mess.ts:60-136`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/mess.ts#L60-L136)
- **MESS-156** [SHOULD] During an upstream outage (timeout of 7s, 5xx, 403/408/429, or non-JSON), the proxy serves the last good copy with a 1-minute TTL, or 502 if it has none. _Verify:_ ccc-server mess.test "serves the last good copy on …", "is a 502 on an outage with no copy to serve". _Source:_ [`ccc-server:source/ccci-stolaf-college/v1/mess.ts:203-318`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/mess.ts#L203-L318)
- **MESS-157** [SHOULD] The proxy adds RFC 8288 `Link` paging headers to pageable lists and passes WordPress paging headers through. _Verify:_ ccc-server mess.test `paginationLinks`, `wordpress`. _Source:_ [`ccc-server:source/ccci-stolaf-college/v1/mess.ts:153-170,238-250`](https://github.com/frog-pond/ccc-server/blob/1e791af/source/ccci-stolaf-college/v1/mess.ts#L153-L170)

**Accessibility (additional)**

- **MESS-158** [MUST] Story photo thumbnails and avatars are hidden from VoiceOver. _Verify:_ jest remote-photo "keeps the photo out of VoiceOver". _Source:_ [`source/features/mess/remote-photo.tsx:25-31`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/remote-photo.tsx#L25-L31)
- **MESS-159** [MUST] Comic, artwork and feature pictures have the image trait, labelled `<title>, by <writers>[, picture i of n]` (no place for a set of one). _Verify:_ jest byline.test `imageLabel`; image-view tests. _Source:_ [`source/features/mess/lib/byline.ts:51-59`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/lib/byline.ts#L51-L59); `image-view.tsx:44-64`
- **MESS-160** [SHOULD] Mess page titles in the bar are serif bold `title3` on one line, shrinking to 75% rather than wrapping. _Verify:_ manual. _Source:_ [`source/features/mess/mess-page.tsx:46-51`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/mess-page.tsx#L46-L51)
- **MESS-161** [MUST] The column width used for photos is the window width minus the left and right safe-area insets and twice the page margin. _Verify:_ manual (landscape on notched device). _Source:_ [`source/features/mess/use-column-width.ts`](https://github.com/StoDevX/AAO-React-Native/blob/1e5933f/source/features/mess/use-column-width.ts)

## Existing test evidence

| Test | What it proves | Requirements |
|---|---|---|
| UI `ModuleNewsTests.testOlafMessengerOpensOnTheIssueGridAndLoadsOlderPages` | Default By Issue grid; scrolling loads older pages to 2025 | 001, 014, 021 |
| UI `…testOlafMessengerIssuesListTheirSectionsAndGridTheRest` | Newest issue opens with lead; `All News` opens section list titled `News`; Back keeps scroll; second issue (special edition) More grid two-up | 014, 020, 042, 047, 049, 058, 059 |
| UI `…testHoroscopesOpenOnAChosenSign` | Section filter + column chip; pick from list scrolls; remembered on reopen; grid tap doesn't scroll | 007, 061, 063, 098, 099, 100 |
| UI `…testHoroscopesScrollToASignPickedFromTheLastRow` | Deep link to Latest:Variety; AX5 scroll to Pisces/Aquarius | 011, 098, 101 |
| UI `…testSeriesStoriesStackInTheOrderTheyWereOpened` | Series rows push new screens; Back retraces | 078, 118 |
| UI `…testComicViewerZoomsPansAndClosesByDragging` | Comic opens viewer; double-tap/pinch zoom; pan; drag to close | 104, 121, 125, 126 |
| UI `…testPhotoStoriesOpenDarkUnlessTurnedOff` | Photo story forced dark; list light after Back; Customize toggle off → light | 004, 117, 140, 141 |
| jest `front-page-screen.test.tsx` | Views, menu, link, persistence, offline, error, refresh, top-tile persistence | 001, 002, 005–011, 013, 020, 023–025, 054, 055 |
| jest `issue-grid.test.tsx` | Tile layout, landscape, year heads, stains, tone, words, paging, failures | 014–022, 028, 032 |
| jest `issue-page.test.tsx` | Lead, shelves, More tile, More grid, cards, puzzle cards, errors | 044–052, 057 |
| jest `issue-screen.test.tsx` | Title, All ›, persistence, unavailable, refresh | 042, 043, 047, 054, 056 |
| jest `issue-section-screen.test.tsx` | Title, list incl. lead, open, unavailable | 059, 043 |
| jest `latest-page.test.tsx`, `section-page.test.tsx`, `column-screen.test.tsx` | Feed/section/column lists, chips, paging, errors, offline, refresh, puzzle rows | 060–068 |
| jest `story-screen.test.tsx` | Lookup, opened count, header, prose, all templates, keep-awake, site links, captions | 072–117 (most) |
| jest `horoscopes-view.test.tsx` | Sign picking and scrolling | 097–100 |
| jest `image-viewer.test.tsx`, `image-view.test.tsx` | Viewer resolution, captions, share, close, gestures; series row | 089, 118–129, 159 |
| jest `byline-avatar.test.tsx`, `quiet-header.test.tsx`, `remote-photo.test.tsx`, `poem-view.test.tsx`, `spotify-embed.test.tsx` | Avatar states, quiet header, a11y, poem lines, player routing | 080, 081, 103, 109, 158 |
| jest `about-screen.test.tsx`, `staff-screen.test.tsx` | Contact and Staff screens | 130–138 |
| jest `store.test.ts`, `issue-stains-row.test.tsx`, `photo-tone-row.test.tsx` | Store defaults/migration, pickers | 073, 140–143 |
| jest `query.test.ts` | Every query's URL, paging, persistence, retry, series, gallery, playlist, staff, issues | 053, 055, 075, 077, 107, 118, 119, 133, 136, 144–150 |
| jest `lib/__tests__/*` (about, alt, blocks, byline, feature, filter, fixtures, front-view, gallery, glyph-grid, horoscopes, issue-grid, issues, layout, markdown, opening, paging, photo-story, playlist, poem, posts, profiles, prose, puzzle, recipe, row-glyph, series, shelves, spotify, srcset, staff, wp-root) | Pure parsing and computation | 010, 011, 026, 027, 029, 033–041, 046, 079, 083–085, 091–096, 101, 103–106, 110, 114, 118, 124, 134, 139, 146, 147, 151–154 |
| ccc-server `v1/mess.test.ts` | Allow-list, paging links, outage copy, cache | 155–157 |

**Requirements with no automated test:** MESS-003, 012 (menu navigation to Contact/Staff), 030, 031 (tile native drawing and retry), 051 (dark Photo card on issue page), 069 (`No stories yet`), 071 (crosswords screen, other than `crosswordColumnId`), 072 (Share Story / Open in Safari buttons, beyond the untitled bar), 086, 160, 161.

## Open questions

- **Crosswords entry:** `crosswords-screen.tsx` says "the home tile keeps working", but no Home tile or link to `/messenger/crosswords` exists in `views.ts` or elsewhere. The route may be dead or deep-link only.
- **Unused proxy:** the published manifest points the Mess at `olafmessenger.com` directly, so ccc-server's `news/mess/wp/v2` proxy (with outage copies) is unused in production today. `wpRoot` supports both. A rewrite should decide which one to target.
- **Feed page size:** the bundled and published feed href uses `per_page=50`, and "next page" is inferred from page 1's length. If the paper had exactly 50 posts, the 400 `rest_post_invalid_page_number` handling covers it.
- **Special Edition section:** `filterTree` includes `Special Edition`, but neither the Section menu (`MAIN_SECTIONS` only) nor `viewOf` accepts it, so Special Edition can never be chosen in Latest. Its chips logic is unreachable.
- **`Issues:<Section>` view key:** `viewOf` accepts `Issues:<Section>`, and choosing By Issue preserves the section, but the section has no effect in By Issue (by design).
- **Error text format:** `PageNotice` renders `${error}`, which for an `Error` yields e.g. `Error: Olaf Messenger fetch failed: 500`. The exact visible text depends on the error class name (inferred).
- **Light-mode stain inks:** for `photoTone`/`stainKind`, the `(.coffee, _)` and `(.tea, _)` cases also cover any future appearance (inferred harmless).
- **Byline time zone:** `bylineDate` uses the device time zone, while issue dates use UTC on the paper-local day. A story published late evening Central could show a different date than its issue's day for readers in other zones.
- **Unused modules:** `modules/touch-claim` and `modules/touchable` are not used by the Mess. `double-tap` is used only through the shared zoom viewer.
- **Non-numeric viewer index:** `index` from the route becomes `Number(index)`; a non-numeric value yields `NaN` and shows `Image Unavailable`, as jest confirms.
- **Recipe stay-awake test coverage (inferred):** the recipe keeps the screen awake via `useKeepAwake` only while focused; if focus handling differs in a native rewrite, a covered recipe must still release the wake lock.

---

[← 06. Building hours, campus map and transit](Spec-06-hours-map-transit) · [Spec index](Spec-00-Index) · [08. Student services: Balances, Course Catalog, Student Work, stoPrint, St. Olaf login →](Spec-08-student-services)
