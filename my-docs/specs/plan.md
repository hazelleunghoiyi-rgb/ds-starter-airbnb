# Plan

## Design system (Storybook)

### Brand

- Figma file: none
- Mood words: not written — my Figma design decides

### Token intent

- Main action: one main button per screen — "Reserve" on /listing and "Next" on /booking. Both go on or show the demo message.
- Text: the stay title, the section titles, the body lines, the small labels ("CHECK-IN", "CHECKOUT", "GUESTS", "Dates", "Guests", "Price details", "Total") and the prices.
- Notes from the documents: the old price "$500" is crossed out; the notice box "Some info has been automatically translated." is a grey box; the Step 1 box has a soft shadow and no border while the other boxes have a thin border and no shadow; the reservation card has a soft shadow.

### Parts

| Part | Used for | Stories / FR |
|---|---|---|
| Text (starter) | the stay title, the section titles, the body lines, the small labels ("CHECK-IN", "CHECKOUT", "GUESTS", "Dates", "Guests", "Price details", "Total"), the prices, and every word that does not travel: "Become a Host", "Show original", "Learn more about summaries", "리스팅 신고하기", "Full policy", "GBP", "Price breakdown", "More info", "Privacy", "Terms", "Sitemap", the header logo "Airbnb", the search pill words "Anywhere" "Any week" "Add guests" and "Check in" "Check out" "Who" | Story 1, 2, 5 / FR-007, FR-015, FR-016 |
| Button (starter) | "공유하기", "저장", "Show more", "Next", the 2 "Change" buttons. Looks (2026-12-10): "Next" is the one primary button on its screen; "공유하기", "저장" and "Show more" are tertiary; the 2 "Change" buttons are tertiary at size s | Story 1, 2 / FR-005, FR-006 |
| IconButton (starter) | the round search button in the Home header and in the /listing search pill (Icon "search") | Story 1, 5 / FR-012 |
| Icon (starter) | only `add`, `close` and `search` ship, so only `search` is used (in the 2 search buttons); the share, heart, flag, info, arrow, globe, menu, leaf and diamond pictures are left out | Story 5 / FR-007, FR-016 |
| Card (starter) | the Guest favourite box, the 5 highlight rows, the 2 bedroom cards, the Reservation card, the 3 step boxes, the Summary card, the notice box, the grey translation box | Story 1, 2 / FR-001, FR-002 |
| Tile (starter) | base: the "CHECK-IN", "CHECKOUT" and "GUESTS" boxes, which only show text. clickable + href: the 8 stay cards (→ /listing), the header logo (→ /), "Reserve" (→ /booking) | Story 1, 4, 5 / FR-003, FR-007, FR-013 |
| TextInput (starter) | the "Where" field in the Home header, which filters the 8 stay cards by title | Story 5 / FR-013 |
| RadioButton (starter) | the 3 pay choices in Step 1, as 3 single radios in rows sharing the name "pay-when"; and the 6 category tabs on /, as one horizontal group titled "Categories" | Story 2, 5 / FR-004, FR-014 |
| ContainedList (starter) | the 4 price lines and "Total before taxes" on /listing; "Price details" with its price lines and "Total" on /booking | Story 1, 2 / FR-007, FR-011 |
| Link (stale — blocked) | would carry "Become a Host", "Show original", "Learn more about summaries", "리스팅 신고하기", "Full policy", "GBP", "Price breakdown", "More info", "Privacy", "Terms", "Sitemap". Left out until I run `pnpm ds:review Link`; those words are Text now and travel nowhere | FR-016 |
| Search (stale — blocked) | would carry the Home search bar and the /listing search pill. Left out until I run `pnpm ds:review Search`; TextInput + Text + IconButton stand in | FR-016 |
| StructuredList (stale — blocked) | would carry the price lines on /listing and /booking. Left out until I run `pnpm ds:review StructuredList`; ContainedList stands in | FR-016 |
| Tabs (stale — blocked) | would carry the 6 category tabs on /. Left out until I run `pnpm ds:review Tabs`; a RadioButton group titled "Categories" stands in, because Tile's own CSS sets min-width 224px so 6 selectable tiles would need 1344px and wrap | FR-016 |
| Photos (new part — left out for now, 2026-12-10) | the Photos section on /listing: 1 big picture and 4 small pictures in 2 rows of 2, 9px gaps, 567px tall | Story 1 / FR-001, FR-008 |
| Rating stars (new part — left out for now, 2026-12-10) | the 5 stars next to "4.98" in the Guest favourite box on /listing | Story 1 / FR-001 |

## Website

### Pages

| Page | Route | Title | What it's for | Stories / FR |
|---|---|---|---|---|
| Home | / | Home — Airbnb | browsing available stays, filtering by category, and clicking any stay card to open its listing detail page | Story 4, 5 / FR-003, FR-012, FR-013, FR-014, FR-015, FR-016 |
| ListingDetail | /listing | Listing Detail | showing one stay with its photos, details, bedrooms and price | Story 1, 4 / FR-001, FR-003, FR-006, FR-007, FR-008, FR-010, FR-015, FR-016 |
| BookingConfirmation | /booking | Booking Confirmation | showing the steps to confirm and pay, next to a summary of the stay and its price | Story 2 / FR-002, FR-004, FR-005, FR-007, FR-008, FR-011, FR-015, FR-016 |

Figma screens: all 3 are already saved as pictures in `my-website/figma/` — `Home.png` (node 348-492), `ListingDetail.png` (node 348-493), `BookingConfirmation.png` (node 348-494). They are the layout reference only: the sections and the exact words come from my documents (2026-12-10 answer).

### Sections and copy

#### Home (/)

| Section | Parts | Copy (exact words) |
|---|---|---|
| 1. Header | Tile (clickable, href "/"), Text, TextInput, IconButton, Icon | logo on the left: the word "Airbnb" in a clickable Tile that goes to /; in the middle the search bar: a TextInput labelled "Where", then the words "Check in", "Check out", "Who", then a round search IconButton with the `search` icon; on the right the words "Become a Host". The globe icon button and the menu button are left out (no icon ships for them) |
| 2. Category filter bar | RadioButton | one horizontal group titled "Categories" with the 6 options "All", "Cabins", "Beachfront", "Amazing views", "City stays", "Trending"; "All" is active when the page opens. Chosen on 2026-12-10 because Tile's own CSS sets min-width 224px, so 6 selectable tiles would need 1344px and wrap inside the 1280px content width |
| 3. Stays grid | Text, Tile (clickable, href "/listing") | the page's h1 "Home" (chosen in chat; my document gives Home no visible heading), then 8 stay cards in 4 columns x 2 rows. Each card is a clickable Tile that goes to /listing and shows, with no picture: "Cozy Modern Stay in Seoul", "Minimalist Loft in Gangnam", "Hanok Courtyard Retreat", "Riverside Studio in Hongdae", "Skyline Penthouse in Itaewon", "Garden Villa in Jeju", "Ocean View Suite in Busan", "Artisan Flat in Seongsu"; and on every card "4.98", "22-24 Jan", "$128 night" |
| 4. Footer | Text | "© 2026 Airbnb Redesign"; "Privacy", "Terms", "Sitemap" |

Layout rules from part 5 of page-1-home.md: left and right page margin 80px; 48px between sections; 24px gap between cards; widest content 1280px; 4 cards in one row; computer only (1440px). The phone and tablet rules in that file (24px margins, 2 and 1 cards per row) are left out, because all 3 pages are for a 1440px computer only (2026-12-10).

#### ListingDetail (/listing)

| Section | Parts | Copy (exact words) |
|---|---|---|
| 1. Header | Tile (clickable, href "/"), Text, IconButton, Icon | the word "Airbnb" in a clickable Tile that goes to /; the search pill with the words "Anywhere", "Any week", "Add guests" and a round search IconButton with the `search` icon, which shows only; the words "Become a Host". The globe icon button and the menu button are left out (no icon ships for them) |
| 2. Title row | Text, Button | h1 "서면/전포역5분/최대8인/프라이빗독채/계단없음/조용한숙소/사잇길"; button "공유하기"; button "저장". No share or heart icon ships, and "저장" does nothing when clicked (2026-12-10) |
| 3. Photos | left out for now | left out for now — the Photos part needs its own Figma part link (2026-12-10), so the 5 stay photos and the "사진 모두 보기" button are not built |
| 4. Summary | Text | "Entire home in Gangneung-si, South Korea"; "4 guests · 2 bedrooms · 2 beds · 2 bathrooms" |
| 5. Guest favourite box | Card, Text | "Guest favourite"; "One of the most loved homes on Airbnb, according to guests"; "4.98"; "487" "Reviews". The two leaf pictures are left out (no leaf icon ships) and the 5 stars are left out (the Rating stars part is left out for now, 2026-12-10) |
| 6. Highlights | Card, Text | "Top 10% of homes" · "This home is highly ranked based on ratings, reviews and reliability."; "Near Anmok Beach" · "Anmok Beach is about an 8-min walk away, with the coast close by for a seaside outing."; "Roomy home with a full kitchen" · "A roomy private home with a full kitchen gives your group space to cook and settle in."; "Guests praise the cleanliness" · "Guests repeatedly praise the spotless rooms and thoughtful upkeep throughout the home."; "Hosted by (host name)" · "Superhost · 6 years hosting"; then "Learn more about summaries". The 5 small pictures and the info icon are left out, and "Learn more about summaries" does not travel |
| 7. Translation notice | Card, Text | "Some info has been automatically translated." with the words "Show original", which do not travel |
| 8. About this place | Text, Button | "This is' stay 2572 ', located on the way to Anmok Coffee Street." / "We will try to provide a complete 'rest' for our guests." / "Stay 2572 provides a 40-pyeong space used by the host as a private house." / "(This is for 4 people)"; button "Show more" |
| 9. Where you'll sleep | Text, Card | "Where you'll sleep"; "Bedroom 1" · "1 queen bed"; "Bedroom 2" · "1 queen bed" |
| 10. Reservation card | Card, Text, Tile (base), Tile (clickable, href "/booking"), ContainedList | "$500" crossed out, "$440" "night", "4.99", "337 reviews", "CHECK-IN" "2/6/2023", "CHECKOUT" "2/11/2023", "GUESTS" "1 guest" in 3 base Tiles, "Reserve" as a clickable Tile that goes to /booking, "You won't be charged yet", then a ContainedList with the rows "500 x 5 nights" "$2,500", "Long stay discount" "-$300", "Cleaning fee" "$200", "Service fee" "$0", "Total before taxes" "$2,400"; under the card the words "리스팅 신고하기" (the flag icon is left out and the words do not travel) |
| 11. Inspiration | left out for now | left out for now — page-1-home.md has no Inspiration section (2026-12-10: leave Inspiration out of all 3 pages) |
| 12. Footer | Text | the same footer as on Home: "© 2026 Airbnb Redesign"; "Privacy", "Terms", "Sitemap" (2026-12-10) |

Layout rules from part 5 of my document: margins 80px (Header, Title row), 160px (sections 4 to 10), 48px (Footer); 40px between the Header and the Title row; the left column sections are split by a thin line with 32px or 48px above and below; gaps 16px (bedroom cards), 24px (highlight rows); widest 1120px (sections 4 to 10: left column 653px, reservation card 373px); the reservation card is 373px wide, 532px tall, 12px corners, soft shadow; corners 12px on boxes and "Show more", 8px on bedroom pictures, "Reserve" and the grey notice box; computer only (1440px). Left out with the Photos and Inspiration sections: the 1280px Photos width, the 567px Photos height, the 9px photo gaps, the 80px between the Photos and the Summary, and the 250px of empty space before Inspiration.

#### BookingConfirmation (/booking)

| Section | Parts | Copy (exact words) |
|---|---|---|
| 1. Header | Tile (clickable, href "/"), Text | the word "Airbnb" in a clickable Tile that goes to /; the words "Become a Host". The globe icon button and the menu button are left out (no icon ships for them) |
| 2. Title row | Text | h1 "Confirm and pay". The round back button is left out (2026-12-10): my document gives it no words and no arrow icon ships |
| 3. Step 1 box (open) | Card, Text, RadioButton, Button | "1. Choose when to pay"; then 3 rows, each one single RadioButton sharing the name "pay-when" with the choice title as its label and its small line under it: "Pay £340.91 now"; "Pay £0 now" · "£340.91 charged on 13 Jan 2027. No extra fees. More info"; "Pay in 3 payments with Klarna" · "3 payments of £113.63 each (0% APR). 18+, T&C apply, Credit subject to status. More info"; button "Next" |
| 4. Step 2 box (closed) | Card, Text | "2. Add a payment method" |
| 5. Step 3 box (closed) | Card, Text | "3. Review your reservation" |
| 6. Summary card | Card, Text, Button, ContainedList | no stay picture ("picture none"); "STAY 2572"; "4.98 (487)"; "Guest favourite"; "Free cancellation" · "Cancel before 21 January for a full refund." with the words "Full policy"; "Dates" · "22–24 Jan 2027" with a "Change" button; "Guests" · "1 adult" with a "Change" button; a ContainedList titled "Price details" with the rows "2 nights x £170.46" · "£340.91" and "Total" · "£340.91"; the words "GBP" next to "Total" and the words "Price breakdown" under the list — neither travels |
| 7. Notice box | Card, Text | "Rare find! This place is usually booked" (the small diamond picture is left out — no diamond icon ships) |
| 8. Inspiration | left out for now | left out for now — page-1-home.md has no Inspiration section (2026-12-10: leave Inspiration out of all 3 pages) |
| 9. Footer | Text | the same footer as on Home: "© 2026 Airbnb Redesign"; "Privacy", "Terms", "Sitemap" (2026-12-10) |

Layout rules from part 5 of my document: margins 80px (Header), 215px (Title row and the two columns), 48px (Footer); 24px between the title and the two columns, 80px between the left column and the right column; gaps 24px (step boxes), 24px (summary card and notice box); widest 1010px (left column 540px, right column 390px); corners 24px (Step 1 box, summary card), 20px (Step 2 and Step 3 boxes), 12px (notice box), 8px ("Next", the "Change" buttons); the Step 1 box has a soft shadow and no border, the other boxes a thin border and no shadow; computer only (1440px). Left out with the back button, the stay picture and Inspiration: the 44px circle 24px to the left of the title, the 8px corners on the stay picture, and the 270px of empty space before Inspiration.

#### Pictures

- Every picture in my documents is written as "picture none" (the 8 stay card images on Home, the 5 stay photos, the 5 highlight pictures, the 2 bedroom pictures, the stay picture in the summary card), so those items are made without a picture.
- Not named in my documents: no picture files for now — the logo, the profile picture, the two leaves, the small diamond, the stay photos and the share, heart, flag, info, arrow and globe icons are left empty. `my-assets/images`, `my-assets/icons` and `my-assets/typo` hold no files, so no page item has an `image`.
- The kit's Icon ships only `add`, `close` and `search`: only `search` is used, in the round search button on Home and in the /listing search pill.

### Data and actions

All data is demo data written in my documents. Nothing is really booked or paid.

Home (/)

- Header, logo: goes to /
- Header, "Where" field: filters the 8 stay cards by title as I type. When it is empty, all 8 cards stay visible (2026-12-10)
- Header, "Check in", "Check out", "Who" and the round search button: nothing, just shows them
- Header, "Become a Host" words: nothing, just shows them (the globe and menu buttons are left out)
- Category filter bar, a tab: the clicked tab becomes the active tab. All 8 cards stay visible. "All" is active when the page opens (2026-12-10)
- Stays grid, a stay card: goes to /listing
- Footer, "Privacy", "Terms", "Sitemap": nothing, just shows them
- Inspiration: left out for now

Listing Detail (/listing)

- Header, logo: goes to /
- Header, search pill: nothing, just shows it
- Header, "Become a Host" words: nothing, just shows them (the globe and menu buttons are left out)
- Title row, "공유하기" button: nothing, just shows it
- Title row, "저장" button: nothing, just shows it — the heart toggle is taken out because no heart icon ships (2026-12-10)
- Photos section: left out for now (the Photos part is left out)
- Guest favourite box: nothing, just shows it
- Highlights, a row: nothing, just shows it
- Highlights, "Learn more about summaries": nothing, just shows it
- Translation notice, "Show original" words: nothing, just shows them
- About this place, "Show more" button: nothing, just shows it
- Where you'll sleep, a bedroom card: nothing, just shows it
- Reservation card, "CHECK-IN", "CHECKOUT" and "GUESTS" boxes: nothing, just shows them
- Reservation card, "Reserve": goes to /booking (a clickable Tile, because Button never navigates)
- Reservation card, price lines: nothing, just shows them
- Reservation card, "리스팅 신고하기" words: nothing, just shows them
- Footer: the same as on Home — "Privacy", "Terms", "Sitemap" go nowhere
- Inspiration: left out for now

Booking Confirmation (/booking)

- Header, logo: goes to /
- Header, "Become a Host" words: nothing, just shows them (the globe and menu buttons are left out)
- Title row, back button: left out (2026-12-10) — it has no words in my document and no arrow icon ships
- Step 1, a choice: the clicked choice becomes the selected choice. Only one choice is selected at a time. No choice is selected when the page opens. The 3 single radios share the name "pay-when", so the browser does this natively
- Step 1, "More info" words: nothing, just shows them
- Step 1, "Next" button: shows "Thanks! This is a demo. No payment was made."
- Step 2 box and Step 3 box: nothing, just shows them
- Summary card, "Full policy" words: nothing, just shows them
- Summary card, "Change" buttons: nothing, just shows them
- Summary card, "GBP" words: nothing, just shows them
- Summary card, "Price breakdown" words: nothing, just shows them
- Notice box: nothing, just shows it
- Footer: the same as on Home — "Privacy", "Terms", "Sitemap" go nowhere
- Inspiration: left out for now
