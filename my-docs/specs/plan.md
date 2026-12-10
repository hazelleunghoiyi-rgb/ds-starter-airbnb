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
| Button | "공유하기", "저장", "사진 모두 보기", "Show more", "Reserve", "Next", the "Change" buttons | Story 1–4 / FR-003, FR-005, FR-006 |
| IconButton | the globe button, the menu button, the round back button | Story 4 / FR-003 |
| Icon | the share, heart, flag, info, arrow and globe pictures inside buttons and links | Story 1, 3 / FR-007 |
| Link | "Become a Host", "Show original", "Learn more about summaries", "리스팅 신고하기", "Full policy", "GBP", "Price breakdown", "More info" | Story 1, 2 / FR-007 |
| Text | the stay title, the section titles, the body lines, the labels and the prices | Story 1, 2 / FR-007 |
| Card | the Guest favourite box, the 5 highlight rows, the 2 bedroom cards, the Reservation card, the 3 step boxes, the Summary card, the notice box | Story 1, 2 / FR-001, FR-002 |
| Search | the header search pill ("Anywhere", "Any week", "Add guests") — shows only | Story 1 / FR-007 |
| RadioButton | the 3 pay choices in Step 1 | Story 2 / FR-004 |
| Tile | the "CHECK-IN", "CHECKOUT" and "GUESTS" boxes, which only show text | Story 1 / FR-007 |
| StructuredList | the 4 price lines and "Total before taxes" on /listing, the price lines and "Total" on /booking | Story 1, 2 / FR-007 |
| Photos (new part, built from my Figma frame) | the Photos section on /listing: 1 big picture and 4 small pictures in 2 rows of 2, 9px gaps, 567px tall | Story 1 / FR-001, FR-008 |
| Rating stars (new part, built from my Figma frame) | the 5 stars next to "4.98" in the Guest favourite box on /listing | Story 1 / FR-001 |

## Website

### Pages

| Page | Route | Title | What it's for | Stories / FR |
|---|---|---|---|---|
| ListingDetail | /listing | Listing Detail | showing one stay with its photos, details, bedrooms and price | Story 1, 3, 4 / FR-001, FR-003, FR-006, FR-007, FR-008, FR-010 |
| BookingConfirmation | /booking | Booking Confirmation | showing the steps to confirm and pay, next to a summary of the stay and its price | Story 2, 4 / FR-002, FR-003, FR-004, FR-005, FR-007, FR-008, FR-011 |
| Home | / | left out for now — page-1-home.md is empty | left out for now; the header logo goes to / but no page is built yet | Story 4 / FR-003 |

### Sections and copy

#### ListingDetail (/listing)

| Section | Parts | Copy (exact words) |
|---|---|---|
| 1. Header | Icon, Search, Link, IconButton | logo picture on the left; search pill "Anywhere", "Any week", "Add guests" with a round search button; link "Become a Host", a globe icon button, a menu button with a profile picture |
| 2. Title row | Text, Button, Icon | "서면/전포역5분/최대8인/프라이빗독채/계단없음/조용한숙소/사잇길"; button "공유하기" with a share icon; button "저장" with a heart icon |
| 3. Photos | Photos (new part), Button | 1 big picture on the left, 4 small pictures in 2 rows of 2 on the right; button "사진 모두 보기" on the last picture |
| 4. Summary | Text | "Entire home in Gangneung-si, South Korea"; "4 guests · 2 bedrooms · 2 beds · 2 bathrooms" |
| 5. Guest favourite box | Card, Text, Rating stars (new part) | "Guest favourite" between two leaf pictures; "One of the most loved homes on Airbnb, according to guests"; "4.98" with 5 stars; "487" "Reviews" |
| 6. Highlights | Card, Text, Icon, Link | "Top 10% of homes" · "This home is highly ranked based on ratings, reviews and reliability."; "Near Anmok Beach" · "Anmok Beach is about an 8-min walk away, with the coast close by for a seaside outing."; "Roomy home with a full kitchen" · "A roomy private home with a full kitchen gives your group space to cook and settle in."; "Guests praise the cleanliness" · "Guests repeatedly praise the spotless rooms and thoughtful upkeep throughout the home."; "Hosted by (host name)" · "Superhost · 6 years hosting"; then "Learn more about summaries" with an info icon |
| 7. Translation notice | Card, Text, Link | "Some info has been automatically translated." with the link "Show original" |
| 8. About this place | Text, Button | "This is' stay 2572 ', located on the way to Anmok Coffee Street." / "We will try to provide a complete 'rest' for our guests." / "Stay 2572 provides a 40-pyeong space used by the host as a private house." / "(This is for 4 people)"; button "Show more" |
| 9. Where you'll sleep | Text, Card | "Where you'll sleep"; "Bedroom 1" · "1 queen bed"; "Bedroom 2" · "1 queen bed" |
| 10. Reservation card | Card, Text, Tile, Button, StructuredList, Link, Icon | "$500" crossed out, "$440" "night", "4.99", "337 reviews", "CHECK-IN" "2/6/2023", "CHECKOUT" "2/11/2023", "GUESTS" "1 guest", button "Reserve", "You won't be charged yet", "500 x 5 nights" "$2,500", "Long stay discount" "-$300", "Cleaning fee" "$200", "Service fee" "$0", "Total before taxes" "$2,400"; under the card link "리스팅 신고하기" with a flag icon |
| 11. Inspiration | left out for now | left out for now — my document says: the same as on the Home page |
| 12. Footer | left out for now | left out for now — my document says: the same as on the Home page |

Layout rules from part 5 of my document: margins 80px (Header, Title row, Photos), 160px (sections 4 to 10), 48px (Inspiration, Footer); 40px between the Header and the Title row, 80px between the Photos and the Summary; the left column sections are split by a thin line with 32px or 48px above and below; gaps 9px (photos), 16px (bedroom cards), 24px (highlight rows); widest 1280px (Photos) and 1120px (sections 4 to 10: left column 653px, reservation card 373px); the Photos block is 567px tall; the reservation card is 373px wide, 532px tall, 12px corners, soft shadow; corners 12px on boxes and "Show more", 8px on bedroom pictures, "Reserve" and the grey notice box; 250px of empty space before Inspiration; computer only (1440px).

#### BookingConfirmation (/booking)

| Section | Parts | Copy (exact words) |
|---|---|---|
| 1. Header | Icon, Link, IconButton | logo picture on the left; link "Become a Host", a globe icon button, a menu button with a profile picture |
| 2. Title row | IconButton, Text | a round back button with an arrow; "Confirm and pay" |
| 3. Step 1 box (open) | Card, Text, RadioButton, Link, Button | "1. Choose when to pay"; "Pay £340.91 now"; "Pay £0 now" · "£340.91 charged on 13 Jan 2027. No extra fees. More info"; "Pay in 3 payments with Klarna" · "3 payments of £113.63 each (0% APR). 18+, T&C apply, Credit subject to status. More info"; button "Next" |
| 4. Step 2 box (closed) | Card, Text | "2. Add a payment method" |
| 5. Step 3 box (closed) | Card, Text | "3. Review your reservation" |
| 6. Summary card | Card, Text, Icon, Link, Button, StructuredList | stay picture; "STAY 2572"; "4.98 (487)"; "Guest favourite"; "Free cancellation" · "Cancel before 21 January for a full refund." with the link "Full policy"; "Dates" · "22–24 Jan 2027" with a "Change" button; "Guests" · "1 adult" with a "Change" button; "Price details"; "2 nights x £170.46" · "£340.91"; "Total" · "£340.91" with the link "GBP"; link "Price breakdown" |
| 7. Notice box | Card, Text | a small diamond picture and "Rare find! This place is usually booked" |
| 8. Inspiration | left out for now | left out for now — my document says: the same as on the Home page |
| 9. Footer | left out for now | left out for now — my document says: the same as on the Home page |

Layout rules from part 5 of my document: margins 80px (Header), 215px (Title row and the two columns), 48px (Inspiration, Footer); 24px between the title and the two columns, 80px between the left column and the right column; gaps 24px (step boxes), 24px (summary card and notice box); widest 1010px (left column 540px, right column 390px); corners 24px (Step 1 box, summary card), 20px (Step 2 and Step 3 boxes), 12px (notice box), 8px ("Next", the "Change" buttons, the stay picture); the back button is a 44px circle 24px to the left of the title; the Step 1 box has a soft shadow and no border, the other boxes a thin border and no shadow; 270px of empty space before Inspiration; computer only (1440px).

#### Pictures

- Every picture in my documents is written as "picture none" (the 5 stay photos, the 5 highlight pictures, the 2 bedroom pictures, the stay picture in the summary card), so those items are made without a picture.
- Not named in my documents: no picture files for now — the logo, the profile picture, the two leaves, the small diamond, the stay photos and the share, heart, flag, info, arrow and globe icons are left empty.

### Data and actions

All data is demo data written in my documents. Nothing is really booked or paid.

Listing Detail (/listing)

- Header, logo: goes to /
- Header, search pill: nothing, just shows it
- Header, "Become a Host" link, globe button, menu button: nothing, just shows them
- Title row, "공유하기" button: nothing, just shows it
- Title row, "저장" button: the heart turns full or empty when clicked. Not saved after the page reloads.
- Photos, a picture: nothing, just shows it
- Photos, "사진 모두 보기" button: nothing, just shows it
- Guest favourite box: nothing, just shows it
- Highlights, a row: nothing, just shows it
- Highlights, "Learn more about summaries": nothing, just shows it
- Translation notice, "Show original" link: nothing, just shows it
- About this place, "Show more" button: nothing, just shows it
- Where you'll sleep, a bedroom card: nothing, just shows it
- Reservation card, "CHECK-IN", "CHECKOUT" and "GUESTS" boxes: nothing, just shows them
- Reservation card, "Reserve" button: goes to /booking
- Reservation card, price lines: nothing, just shows them
- Reservation card, "리스팅 신고하기" link: nothing, just shows it
- Inspiration and Footer: the same as on the Home page — left out for now

Booking Confirmation (/booking)

- Header, logo: goes to /
- Header, "Become a Host" link, globe button, menu button: nothing, just shows them
- Title row, back button: goes to /listing
- Step 1, a choice: the clicked choice becomes the selected choice. Only one choice is selected at a time. No choice is selected when the page opens.
- Step 1, "More info" links: nothing, just shows them
- Step 1, "Next" button: shows "Thanks! This is a demo. No payment was made."
- Step 2 box and Step 3 box: nothing, just shows them
- Summary card, "Full policy" link: nothing, just shows it
- Summary card, "Change" buttons: nothing, just shows them
- Summary card, "GBP" link: nothing, just shows it
- Summary card, "Price breakdown" link: nothing, just shows it
- Notice box: nothing, just shows it
- Inspiration and Footer: the same as on the Home page — left out for now
