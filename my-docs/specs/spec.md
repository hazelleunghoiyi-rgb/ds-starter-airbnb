# Spec: Airbnb

## User stories

### Story 1 — See one stay (Priority: P1)

As a visitor, I want to see one stay with its photos, details, bedrooms and price so that I can decide whether to book it.

Why P1: It is the reason the /listing page exists (from: "For: showing one stay with its photos, details, bedrooms and price").

Acceptance scenarios:

1. Given I open /listing, When the page loads, Then I see the sections of my document in order: Header, Title row, Photos, Summary, Guest favourite box, Highlights, Translation notice, About this place, Where you'll sleep, Reservation card.
2. Given I open /listing, When I read the Summary, Then I see "Entire home in Gangneung-si, South Korea" and "4 guests · 2 bedrooms · 2 beds · 2 bathrooms".
3. Given I open /listing, When I read the Highlights, Then I see the 5 rows with the titles and lines my document gives.
4. Given I open /listing, When I look at Where you'll sleep, Then I see "Bedroom 1 · 1 queen bed" and "Bedroom 2 · 1 queen bed".
5. Given I open /listing, When I look at the Reservation card, Then I see "$500" crossed out, "$440" "night", the 4 price lines and "Total before taxes" "$2,400".

### Story 2 — Confirm and pay (demo) (Priority: P1)

As a visitor, I want to choose when to pay and see a summary of the stay and its price so that I can confirm the booking.

Why P1: It is the reason the /booking page exists (from: "For: showing the steps to confirm and pay, next to a summary of the stay and its price").

Acceptance scenarios:

1. Given I am on /booking, When the page opens, Then no pay choice is selected.
2. Given I am on /booking, When I click a pay choice in Step 1, Then that choice becomes the selected choice and only one choice is selected at a time.
3. Given I have selected a pay choice, When I click "Next", Then I see "Thanks! This is a demo. No payment was made." and no payment is made.
4. Given I am on /booking, When I read the Summary card, Then I see "STAY 2572", "4.98 (487)", "Guest favourite", "Free cancellation" with "Cancel before 21 January for a full refund.", "Dates" "22–24 Jan 2027", "Guests" "1 adult", the price lines and "Total".

### Story 5 — Browse and open a stay (Priority: P1)

As a visitor, I want to browse the available stays, filter them by category and search them by title so that I can find a stay and open its details.

Why P1: It is the reason the / page exists (from: "For: browsing available stays, filtering by category, and clicking any stay card to open its listing detail page").

Acceptance scenarios:

1. Given I open /, When the page loads, Then I see the sections of my document in order: Header, Category filter bar, Stays grid, Footer.
2. Given I am on /, When the page loads, Then I see the 8 stay cards, each with its title, "4.98", "22-24 Jan" and "$128 night", and no picture.
3. Given I am on /, When I type in the "Where" field, Then only the stay cards whose title matches what I typed stay visible; when the field is empty, all 8 cards are visible.
4. Given I am on /, When I click a category tab, Then that tab becomes active and all 8 stay cards stay visible.
5. Given I am on /, When I click any stay card, Then I go to /listing.

### Story 4 — Move between the pages (Priority: P2)

As a visitor, I want to move between the pages so that I can go on or go back.

Acceptance scenarios:

1. Given I am on /listing, When I click "Reserve" in the Reservation card, Then I go to /booking.
2. Given I am on /, /listing or /booking, When I click the header logo, Then I go to /.
3. Given I am on /, When I click any stay card, Then I go to /listing.

Taken out on 2026-12-10: the old scenario "Given I am on /booking, When I click the round back button, Then I go to /listing" — the back button has no words in my documents and there is no arrow icon, so it is left out.

## Edge cases

- No pay choice is selected when /booking opens.
- Step 2 and Step 3 on /booking do not open: "nothing, just shows them."
- An empty "Where" field on / shows all 8 stay cards; a word that matches no title shows no card.
- Clicking a category tab on / never hides a card: the 8 stay cards have no category in my documents.
- Every picture in my documents is written as "picture none", so those items are made without a picture.
- No picture files are used for now: every picture my documents name is "picture none", and the unnamed ones (the logo, the profile picture, the two leaves, the small diamond, the stay photos and the share, heart, flag, info, arrow and globe icons) are left empty. `my-assets/images`, `my-assets/icons` and `my-assets/typo` hold no files.
- The kit's Icon ships only `add`, `close` and `search`, so the header's globe icon button and menu button are left out on all 3 pages (2026-12-10).
- The "저장" heart toggle is taken out (Story 3 and the old FR-006): there is no heart icon, so the "저장" button only shows its words and does nothing when clicked (2026-12-10).
- The round back button on /booking is left out: it has no words in my documents and there is no arrow icon (2026-12-10).
- Inspiration is left out of all 3 pages; the Photos section and the Rating stars are left out of /listing (2026-12-10).
- The Footer is now on all 3 pages: page-1-home.md defines it and page-2/page-3 say "the same as on the Home page" (2026-12-10).
- Phones and tablets are not designed: all 3 pages are for a computer only (1440px).
- The catalog marks Link, Search, StructuredList, Tabs and Tag as `stale` ("Page use: blocked"), so the pages use only eligible starter parts: Text for the words that do not travel, Tile(clickable) for every trip, Tile(selectable) for the category tabs, TextInput for the "Where" field, and ContainedList for the price lines (2026-12-10).

## Functional requirements

- FR-001: The site MUST show the Listing Detail page at /listing with the tab title "Listing Detail" and the sections of my document in order.
- FR-002: The site MUST show the Booking Confirmation page at /booking with the tab title "Booking Confirmation" and the sections of my document in order.
- FR-003: Users MUST be able to go from /listing to /booking with "Reserve", from / to /listing with any stay card, and to / with the header logo on every page. The round back button on /booking is left out (2026-12-10).
- FR-004: Users MUST be able to select one pay choice in Step 1 on /booking; only one choice is selected at a time and none is selected when the page opens.
- FR-005: "Next" on /booking MUST show "Thanks! This is a demo. No payment was made." and MUST NOT make a real payment.
- FR-006: The "저장" button on /listing MUST show its exact words and MUST NOT change state when clicked — the heart toggle was taken out on 2026-12-10 because no heart icon exists.
- FR-007: Every page MUST show the exact copy my documents give, in Korean and in English, with no added or changed words.
- FR-008: The pages MUST follow the margins, gaps, widths and corner rules in part 5 of my documents (for example 80px page margins and 1280px widest content on /, 1120px for sections 4 to 10 on /listing, 373px for the reservation card, 1010px on /booking).
- FR-009: The site MUST take its colors and fonts only from my Figma file through the kit's tokens.
- FR-010: /listing MUST show both ratings exactly as my document writes them: "4.98" with "487" "Reviews" in the Guest favourite box, and "4.99" with "337 reviews" in the Reservation card.
- FR-011: Each page MUST show its own stay data exactly as my documents write it: /listing shows "2/6/2023" to "2/11/2023", "500 x 5 nights" and "Total before taxes" "$2,400"; /booking shows "22–24 Jan 2027", "2 nights x £170.46" and "Total" "£340.91".

- FR-012: The site MUST show the Home page at / with the tab title "Home — Airbnb" and the sections of my document in order: Header, Category filter bar, Stays grid, Footer.
- FR-013: The "Where" field on / MUST filter the 8 stay cards by title as the visitor types, and MUST show all 8 cards when the field is empty.
- FR-014: Clicking a category tab on / MUST make that tab the active one and MUST keep all 8 stay cards visible; "All" is the active tab when the page opens.
- FR-015: All 3 pages MUST show the same Footer with "© 2026 Airbnb Redesign" and the words "Privacy", "Terms" and "Sitemap", which do not travel anywhere.
- FR-016: The pages MUST use only catalog parts whose Status is `starter`; parts marked `stale` (Link, Search, StructuredList, Tabs, Tag) MUST stay out until the student runs `pnpm ds:review` for them.

## Key entities

- Stay: title, place, guests · bedrooms · beds · bathrooms, rating and review count, about text, price per night, photos.
- Stay card (Home): title, rating "4.98", dates "22-24 Jan", price per night "$128 night", picture ("picture none").
- Category tab: name ("All", "Cabins", "Beachfront", "Amazing views", "City stays", "Trending"), active or not.
- Highlight: title, one line of text, picture ("picture none" for all 5).
- Bedroom: name, bed.
- Price line: label, amount.
- Pay choice: title, small text.
- Booking summary: stay picture ("picture none"), name, rating, "Guest favourite", cancellation text, dates, guests, price lines, total.
- Footer: copyright text, 3 link words that do not travel.

## Success criteria

- SC-001: Each page looks like its Figma frame on a 1440px computer screen.

## Clarifications

### Session 2026-12-09

- Q: What is the name of your website? → A: Airbnb (chosen in chat)
- Q: Who are the main users of your website, and what do they want to do? → A: people looking at one stay, who want to see it and then go through the steps to confirm and pay (chosen in chat)
- Q: What are your website's mood words, voice and tone? → A: leave them out — my documents give none, the Figma design decides the look (chosen in chat)
- Q: Which picture files in my-assets should I use for the logo, the profile picture, the two leaves, the small diamond, the stay photos and the share, heart, flag, info, arrow and globe icons, or no pictures? → A: no pictures for now (chosen in chat)
- Q: page-1-home.md is empty: leave the Home page, Inspiration and Footer out for now, or will you fill it in and send it? → A: leave them out for now (chosen in chat)
- Q: /listing shows "4.98" with "487 Reviews" in the Guest favourite box and "4.99" with "337 reviews" in the Reservation card: keep both exactly as my document writes them, or use one number everywhere? → A: keep both as written (chosen in chat)
- Q: /listing shows 5 nights and "Total before taxes" "$2,400", but /booking shows "22–24 Jan 2027", 2 nights and "Total" "£340.91": keep both exactly as my documents write them, or make them match? → A: keep both as written (chosen in chat)
- Q: How will you know the website works? → A: each page looks like its Figma frame on a 1440px computer screen (chosen in chat)
- Q: No kit part for the photo grid (1 big picture and 4 small pictures in 2 rows of 2): build one from Figma, or leave it out? → A: build a Photos part from my Figma frame (chosen in chat)
- Q: No kit part for the 5 stars next to "4.98": build one from Figma, or leave it out? → A: build a Rating stars part from my Figma frame (chosen in chat)
- Q: My document writes "Hosted by (host name)" and leaves the real name out: show those exact words, leave this highlight row out, or what name should I write? → A: show those exact words (chosen in chat)
- Q: My document calls "Reserve" a button in part 3 and a link in part 4, and the kit's Link is only for going to another page: which one do you want? → A: a Button that goes to /booking (chosen in chat)

### Session 2026-12-10

- Q: The old Figma links in the specs (node-id 812-393 for Listing Detail and node-id 812-1056 for Booking Confirmation): keep them or take them out? → A: replace them with none (chosen in chat)
- Q: Your inbox documents still list those two old links: what should the specs say about your design source? → A: leave it as none — I send a Figma link in the chat when we build the parts or the pages (chosen in chat)
- Q: The 3 frames you sent (nodes 348-492, 348-493, 348-494) show the kit's sample design, but my specs describe the other frames (812-393, 812-1056): which design is the website? → A: the new frames' layout with my specs' words — sections and exact copy come only from my documents, the saved pictures are only the layout reference (chosen in chat)
- Q: Photos and Rating stars are new parts that need their own Figma part links: send them now, or leave them out? → A: leave both parts out for now (chosen in chat)
- Q: /listing and /booking say "Inspiration: the same as on the Home page", but page-1-home.md has no Inspiration section: what should the pages show? → A: leave Inspiration out of all 3 pages (chosen in chat)
- Q: page-1-home.md gives phone and tablet sizes, but /listing and /booking say "computer only (1440px)" and SC-001 is a 1440px screen: which viewport do I build? → A: all 3 pages for a 1440px computer only (chosen in chat)
- Q: The 6 category tabs have nothing to match, because the 8 stay cards have no category in my document: what does clicking a tab do? → A: the clicked tab becomes active and all 8 cards stay visible (chosen in chat)
- Q: My Home cards show "a stay image", but my-assets/images has no picture files: what do I do? → A: build the cards without a picture (chosen in chat)
- Q: The catalog marks Link, Search, StructuredList, Tabs and Tag as stale ("Page use: blocked") after the catalog.mjs hash fix, but my documents need them: plan with eligible starter parts only, run `pnpm ds:review` first, or leave those sections out? → A: Eligible starter parts only — Text for the words that do not travel, Tile(clickable + href) for every trip, TextInput for the "Where" field, ContainedList for the price lines (chosen in chat)
- Q: Home has no visible heading in page-1-home.md, but every page needs one h1: which words? → A: "Home" (chosen in chat)
- Q: page-1-home.md says the header search bar filters the stays by title, but Search is blocked: what should the "Where" field do? → A: One "Where" TextInput that filters the 8 cards by title as I type; "Check in", "Check out", "Who" and the round search button only show (chosen in chat)
- Q: The "저장" heart should turn full or empty when clicked, but no heart icon exists: what do I do? → A: Keep the button, no toggle — it shows its words and does nothing (chosen in chat)
- Q: Only Tile(clickable) has an href among the eligible parts, so which page trips do I build? → A: Cards, logo and "Reserve" — the 8 stay cards go to /listing, the header logo (Text "Airbnb") goes to /, "Reserve" goes to /booking; the /booking back button is left out (chosen in chat)
- Q: Each Step 1 choice on /booking has a title and a small line, but RadioButton's group options take only a text label: how do I build the 3 choices? → A: 3 single RadioButtons in rows, all sharing the name "pay-when", with each small line and "More info" as text under it (chosen in chat)
- Q: The header's globe icon button and menu button have no icon (the kit ships only add, close, search): what do I do? → A: Leave both out (chosen in chat)
- Q: On 2026-12-09 the Footer was left out because page-1-home.md was empty; it now defines one, and page-2/page-3 say "the same as on the Home page": what should the pages show? → A: Same footer on all 3 pages (chosen in chat)
- Q: Tile's own CSS sets min-width 224px, so 6 selectable tiles need 1344px and cannot fit the 1280px category row: which part should the category tabs use? → A: RadioButton group, title "Categories" — one horizontal group with the 6 category names, "All" active when the page opens (chosen in chat)
- Q: My documents name the buttons but never their variant, and the kit's Button has primary / secondary / outline / tertiary: which looks should I plan? → A: "Next" primary, rest tertiary — "공유하기", "저장", "Show more" and the 2 "Change" buttons are tertiary, and the 2 "Change" buttons use size s (chosen in chat)
- Q: On /booking the 24px gaps between the step boxes were right after the two-column fix, but the root grid row is as tall as the right column, so the 3 step cards stretched with dead space inside them: add `align-content: start` to the `steps` and `right-column` sections, or accept the stretched cards? → A: add align-content start (page plan revision 3, chosen in chat)
