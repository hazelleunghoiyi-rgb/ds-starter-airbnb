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

### Story 3 — Save the stay with the heart (Priority: P2)

As a visitor, I want to click the heart on /listing so that I can mark the stay as saved.

Acceptance scenarios:

1. Given I am on /listing, When I click the "저장" button, Then the heart turns full or empty.
2. Given I clicked the heart, When I reload the page, Then the heart is not saved.

### Story 4 — Move between the pages (Priority: P2)

As a visitor, I want to move between the pages so that I can go on or go back.

Acceptance scenarios:

1. Given I am on /listing, When I click "Reserve" in the Reservation card, Then I go to /booking.
2. Given I am on /booking, When I click the round back button, Then I go to /listing.
3. Given I am on /listing or /booking, When I click the header logo, Then I go to / — but no Home page is built yet, so this goes nowhere for now.

## Edge cases

- No pay choice is selected when /booking opens.
- The heart is not saved after the page reloads.
- Step 2 and Step 3 on /booking do not open: "nothing, just shows them."
- Every picture in my documents is written as "picture none", so those items are made without a picture.
- No picture files are used for now: every picture my documents name is "picture none", and the unnamed ones (the logo, the profile picture, the two leaves, the small diamond, the stay photos and the share, heart, flag, info, arrow and globe icons) are left empty.
- The Home page, Inspiration and Footer are left out for now: page-1-home.md is empty, so the header logo's trip to / has no page yet.
- Phones and tablets are not designed: "This page is designed for a computer only (1440px)."

## Functional requirements

- FR-001: The site MUST show the Listing Detail page at /listing with the tab title "Listing Detail" and the sections of my document in order.
- FR-002: The site MUST show the Booking Confirmation page at /booking with the tab title "Booking Confirmation" and the sections of my document in order.
- FR-003: Users MUST be able to go from /listing to /booking with "Reserve" and from /booking to /listing with the back button. The header logo goes to /, which has no page yet.
- FR-004: Users MUST be able to select one pay choice in Step 1 on /booking; only one choice is selected at a time and none is selected when the page opens.
- FR-005: "Next" on /booking MUST show "Thanks! This is a demo. No payment was made." and MUST NOT make a real payment.
- FR-006: The "저장" heart on /listing MUST turn full or empty when clicked and MUST NOT be saved after a reload.
- FR-007: Every page MUST show the exact copy my documents give, in Korean and in English, with no added or changed words.
- FR-008: The pages MUST follow the margins, gaps, widths and corner rules in part 5 of my documents (for example 1280px for the Photos, 1120px for sections 4 to 10 on /listing, 373px for the reservation card, 1010px on /booking).
- FR-009: The site MUST take its colors and fonts only from my Figma file through the kit's tokens.
- FR-010: /listing MUST show both ratings exactly as my document writes them: "4.98" with "487" "Reviews" in the Guest favourite box, and "4.99" with "337 reviews" in the Reservation card.
- FR-011: Each page MUST show its own stay data exactly as my documents write it: /listing shows "2/6/2023" to "2/11/2023", "500 x 5 nights" and "Total before taxes" "$2,400"; /booking shows "22–24 Jan 2027", "2 nights x £170.46" and "Total" "£340.91".

## Key entities

- Stay: title, place, guests · bedrooms · beds · bathrooms, rating and review count, about text, price per night, photos.
- Highlight: title, one line of text, picture ("picture none" for all 5).
- Bedroom: name, bed.
- Price line: label, amount.
- Pay choice: title, small text.
- Booking summary: stay picture ("picture none"), name, rating, "Guest favourite", cancellation text, dates, guests, price lines, total.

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
