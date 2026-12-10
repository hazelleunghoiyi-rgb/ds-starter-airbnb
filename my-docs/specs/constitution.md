# Constitution

## Project

- Name: Airbnb
- In one sentence: A website that lets a visitor browse available stays (Home), see one stay with its details, bedrooms and price (Listing Detail), and go through the steps to confirm and pay next to a summary of that stay and its price (Booking Confirmation).

## Audience

- Main users: people looking for a stay, and people looking at one stay
- What they want to do: browse the stays, filter them by category and search them by title, open one stay's details and price, then go through the steps to confirm and pay

## Principles

1. A visitor browses the stays on Home, opens one stay, then goes to the booking page (from: "Stay cards: clicking any stay card navigates to '/listing'" and "Reservation card, 'Reserve' link: goes to /booking").
2. Nothing is really paid: the demo action only shows a message (from: "Step 1, 'Next' button: shows 'Thanks! This is a demo. No payment was made.'").
3. Page copy stays exactly as my documents write it, in Korean and in English (from: the exact words in quotes in my documents).
4. A thing my documents mark "nothing, just shows it" only shows it (from: part 4 of my documents).
5. The pages are made for a computer at 1440px (from: "This page is designed for a computer only (1440px)" and the 2026-12-10 answer "all 3 pages for a 1440px computer only").
6. Only kit parts that are eligible today are used: parts the catalog marks `stale` (Link, Search, StructuredList, Tabs, Tag) stay out until I check them with `pnpm ds:review` (from: the 2026-12-10 answer "Eligible starter parts only").

## Voice and tone

- Not written: my documents give none, so the page copy stays exactly as my documents write it.

## Look and feel

- Figma file: the screens are saved as pictures in `my-website/figma/` (Home = node 348-492, Listing Detail = node 348-493, Booking Confirmation = node 348-494); the colors and text styles are already in the kit's tokens from node 245-3518 (`docs/plans/tokens.md`, approved).
- Mood words: not written — my Figma design decides
- Notes from the documents: No color or font is named in my documents, so they come from the Figma file through the kit's tokens. Corners are 24px, 20px, 12px and 8px as my documents say. All 3 pages are designed for a computer only (1440px).

## Out of scope

- Real bookings and payments: "Next" only shows "Thanks! This is a demo. No payment was made."
- Phone and tablet layouts: "This page is designed for a computer only (1440px)", and the 2026-12-10 answer: all 3 pages for a 1440px computer only.
- Inspiration on all 3 pages: the 2026-12-10 answer "leave Inspiration out of all 3 pages".
- The Photos section and the Rating stars on /listing: the 2026-12-10 answer "leave both parts out for now".
- Opening Step 2 and Step 3 on /booking: "nothing, just shows them."
- Filtering the stay cards by category: the 2026-12-10 answer "the clicked tab becomes active and all 8 cards stay visible".
- Pictures and icons: every picture in my documents is "picture none", and the kit's Icon ships only `add`, `close` and `search` while `my-assets/icons` is empty — so the logo, the profile picture, the two leaves, the small diamond, the stay photos, the globe and menu buttons, and the share, heart, flag, info and arrow icons are all left out.
- The heart save toggle on /listing: the 2026-12-10 answer "Keep the button, no toggle" — the "저장" button shows its words and does nothing.
- The round back button on /booking: the 2026-12-10 answer "Cards, logo and 'Reserve'" — it has no words in my documents and no arrow icon, so it is left out.
- Parts the catalog marks `stale` (Link, Search, StructuredList, Tabs, Tag): the 2026-12-10 answer "Eligible starter parts only". They come back when I check them with `pnpm ds:review`.

## Kit rules

These come from the starter kit. Don't change them.

- Build pages from the kit's parts: unchanged starter parts, or parts you changed and checked with `pnpm ds:review`.
- Use only design tokens from Figma. No made-up colors, sizes or fonts.
- Never invent facts. If something is missing, ask.
