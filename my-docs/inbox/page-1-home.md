# My website plan

## 1. What pages are you building?

- Home
  - Address: /
  - Tab title: Home — Airbnb
  - For: browsing available stays, filtering by category, and clicking any stay card to open its listing detail page

## 2. Do you have a Figma link for each page?

- Home: https://www.figma.com/design/xWDFTD0yqu0S1CpVekp0ya/Airbnb-UI-Kit--Community-?node-id=348-492&m=dev

## 3. What sections does each page have?

**Home**

1. Header: Airbnb logo on the left (links to "/"), search bar in the center ("Where", "Check in", "Check out", "Who", search button), and on the right: "Become a Host" link, globe icon button, and menu button with profile icon.
2. Category filter bar: horizontal row of category tabs ("All", "Cabins", "Beachfront", "Amazing views", "City stays", "Trending").
3. Stays grid (4 columns x 2 rows = 8 stay cards): each card shows a stay image, title ("Cozy Modern Stay in Seoul", "Minimalist Loft in Gangnam", "Hanok Courtyard Retreat", "Riverside Studio in Hongdae", "Skyline Penthouse in Itaewon", "Garden Villa in Jeju", "Ocean View Suite in Busan", "Artisan Flat in Seongsu"), rating ("4.98"), dates ("22-24 Jan"), and price per night ("$128 night").
4. Footer: copyright text ("© 2026 Airbnb Redesign") and links ("Privacy", "Terms", "Sitemap").

## 4. What does each section do?

- Header logo: navigates to "/" (Home).
- Search bar input and search button: filters stays by title or keeps all stays visible when empty.
- "Become a Host" link, globe icon button, and profile menu button: leave as non-navigating buttons for now.
- Category filter tabs: clicking a tab sets it active and filters the stay cards ("All" shows all 8 cards).
- Stay cards: clicking any stay card navigates to "/listing".
- Footer links ("Privacy", "Terms", "Sitemap"): leave as non-navigating links for now.

## 5. Do you have design rules?

- Left and right page margin: 80px on a computer, 24px on a phone
- Space between sections: 48px
- Space between cards (gap): 24px
- Widest content: 1280px
- Cards in one row: 4 on a computer, 2 on a tablet, 1 on a phone
- Other rules: use the approved design system semantic color tokens and starter components.