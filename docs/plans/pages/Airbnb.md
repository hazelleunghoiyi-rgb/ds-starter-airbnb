---
kind: page
site: Airbnb
revision: 3
status: approved
source_ref: my-docs/specs/plan.md; my-docs/specs/spec.md; my-docs/inbox/page-1-home.md; my-docs/inbox/page-2-listing-detail.md; my-docs/inbox/page-3-booking.md; my-website/figma/Home.png; my-website/figma/ListingDetail.png; my-website/figma/BookingConfirmation.png
facts_complete: true
open_questions: 0
---

# Website assembly plan — Airbnb (3 pages)

Revision 1. Sources read 2026-12-10: `my-docs/specs/plan.md` (Website part), `my-docs/specs/spec.md`, and the 3 inbox documents. The saved Figma screen pictures `my-website/figma/Home.png` (node 348-492), `ListingDetail.png` (node 348-493) and `BookingConfirmation.png` (node 348-494), with their `.layers.xml` files, are the layout reference only; every word and every behavior comes from my documents and my chat answers. Catalog hashes were read on 2026-12-10 with `pnpm ds:catalog`.

Only parts whose catalog Status is `starter` are used. Link, Search, StructuredList, Tabs and Tag are `stale` ("Page use: blocked") and stay out. Colors and fonts come only from the kit's tokens (`docs/plans/tokens.md` revision 1, approved). No `my-assets` file is used: `my-assets/images`, `my-assets/icons` and `my-assets/typo` hold no files, so no item has an `image`.

```page-spec
{
  "title": "Airbnb",
  "locale": "en",
  "catalog": {
    "Button": { "codeHash": "c08f05ffb88e39fd5c8a4dc662abe12a530c0549c793f12aa23e825629c0d26a", "cssHash": "d0b00eb69004d8d44e1e4a9e4163b675aa6320c5791a55b4deb8b10556cdf233", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "Card": { "codeHash": "b6afb317afa6409944b9d912c0c8bd012619c0225ba66d04d2605593e1223676", "cssHash": "4622b6439ee7ace70d3b7e59094db2302975d8bf1de951f810a8c22feabf1c36", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "ContainedList": { "codeHash": "0bfbf246f54e8cd0c9f970715e9561d1224381d5110e5c4a61b129e91f8ebac1", "cssHash": "d9fc49c4cbada1df460e528b32cb77400e5341529bd4bbafba0fa58602d2347b", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "Icon": { "codeHash": "b1dea3d1ba435fed9971acfdfcfabc13406de26beaf0b48f038178cceeb3a525", "cssHash": "90618475f26ad96e8828c508cc9ea804b463da82c89814896a777d24834fe580", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "IconButton": { "codeHash": "74a18609328cc083136d57b58a26fec89587b54e70de3fad5944bcb6487a9068", "cssHash": "a27e8a6f1ab6702d959f2edc200e965706d18d29a474486e29f47995835e56c8", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "RadioButton": { "codeHash": "ee5ee3f7c7df2dc195275c28ed8dd3362d881e0b747ef648a32e658f8560b53b", "cssHash": "c90a941dc80141a4087e87014e83aff99869ce726e870b0f5cd5592cbdff3fec", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "Text": { "codeHash": "6a4988876058e71f062874b336212e9d0be9833fcec2949a77409f5818013fd7", "cssHash": "3324044cee78fc329d9cb2df9e9a6eeb153eef8c25f168a79ff797f875a43b5d", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "TextInput": { "codeHash": "ea7aa66f550dfb462c51c3a8bba93d44925e424fd360d5579c01af4550d4561d", "cssHash": "390cc18d732cd02b6ca7808d86443abf2c24fc98af785fbd95a03823aeab00b2", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" },
    "Tile": { "codeHash": "e24b336b4990f4656b9fedfa1383c65fbcc844a9fb4b6c9576c814876150ec51", "cssHash": "8f1cc36dcd38fcae79b9245961b46325495f46df43e1f0fd7792fb79f8e33140", "dependencyHash": "46420e41e0ef48b3a83d591c9b1237dea688ebde6250f08e1207346f503425de", "tokensHash": "bb5f8c8210bdf48605af9098f40380f2a6eb17bb1b683aa870ccf406dade4921" }
  },
  "pages": [
    {
      "name": "Home",
      "path": "/",
      "title": "Home — Airbnb",
      "evidence": "my-docs/inbox/page-1-home.md parts 1, 3, 4, 5; my-docs/specs/plan.md Website → Home; my-docs/specs/spec.md Story 5 and FR-012…FR-016; layout reference my-website/figma/Home.png (Figma node 348-492) and Home.layers.xml, read 2026-12-10. Catalog hashes from pnpm ds:catalog on 2026-12-10. Student answers in chat on 2026-12-10 (Q-01, Q-02, Q-03, Q-06, Q-08, Q-09).",
      "responsive": "Computer only at 1440px, from page-1-home.md part 5 and the 2026-12-10 answer that all 3 pages are for a 1440px computer. No media queries are planned. The phone rules (24px margins, 1 card per row) and the tablet rule (2 cards per row) in that file are deliberately left out. Expected result: 80px side margins give exactly 1280px of content at 1440px, and the stays grid is 4 columns by 2 rows.",
      "sections": [
        {
          "id": "header",
          "tag": "div",
          "items": [
            { "id": "logo-link", "component": "Tile", "props": { "variant": "clickable", "href": "/" }, "children": [ { "id": "logo-word", "component": "Text", "props": { "as": "span", "variant": "title" }, "children": ["Airbnb"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible"] },
            { "id": "where-field", "component": "TextInput", "props": { "label": "Where" }, "bindings": { "value": { "name": "whereValue", "purpose": "Data slot: the words typed in the Where field. An empty string when the page loads, so all 8 stay cards are visible." }, "onChange": { "name": "handleWhereChange", "purpose": "Event slot: stores the typed words in whereValue, which decides which of the 8 stay cards stay visible by title match." } }, "states": ["default", "focus-visible", "typing"] },
            { "id": "check-in-word", "component": "Text", "props": { "as": "span" }, "children": ["Check in"], "states": ["default"] },
            { "id": "check-out-word", "component": "Text", "props": { "as": "span" }, "children": ["Check out"], "states": ["default"] },
            { "id": "who-word", "component": "Text", "props": { "as": "span" }, "children": ["Who"], "states": ["default"] },
            { "id": "search-button", "component": "IconButton", "props": { "label": "Search", "variant": "secondary" }, "children": [ { "id": "search-icon", "component": "Icon", "props": { "name": "search" }, "states": ["default"] } ], "states": ["default", "hover", "focus-visible"] },
            { "id": "host-words", "component": "Text", "props": { "as": "span" }, "children": ["Become a Host"], "states": ["default"] }
          ]
        },
        {
          "id": "categories",
          "tag": "div",
          "items": [
            { "id": "category-tabs", "component": "RadioButton", "props": { "label": "Categories", "orientation": "horizontal", "items": [ { "value": "all", "label": "All" }, { "value": "cabins", "label": "Cabins" }, { "value": "beachfront", "label": "Beachfront" }, { "value": "amazing-views", "label": "Amazing views" }, { "value": "city-stays", "label": "City stays" }, { "value": "trending", "label": "Trending" } ] }, "bindings": { "selected": { "name": "activeCategory", "purpose": "Data slot: the value of the active category tab. \"all\" when the page loads." }, "onSelectedChange": { "name": "handleCategoryChange", "purpose": "Event slot: stores the clicked tab value in activeCategory, so exactly one tab is active. No card is hidden by it." } }, "states": ["default", "one-active", "focus-visible"] }
          ]
        },
        {
          "id": "page-heading",
          "tag": "div",
          "items": [
            { "id": "home-heading", "component": "Text", "props": { "as": "h1", "variant": "title" }, "children": ["Home"], "states": ["default"] }
          ]
        },
        {
          "id": "stays",
          "tag": "div",
          "items": [
            { "id": "stay-card-1", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "stayOneHidden", "purpose": "Data slot: true when the Where text matches no part of \"Cozy Modern Stay in Seoul\"; otherwise the card is visible." } }, "children": [ { "id": "stay-1-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Cozy Modern Stay in Seoul"], "states": ["default"] }, { "id": "stay-1-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-1-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-1-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] },
            { "id": "stay-card-2", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "stayTwoHidden", "purpose": "Data slot: true when the Where text matches no part of \"Minimalist Loft in Gangnam\"; otherwise the card is visible." } }, "children": [ { "id": "stay-2-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Minimalist Loft in Gangnam"], "states": ["default"] }, { "id": "stay-2-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-2-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-2-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] },
            { "id": "stay-card-3", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "stayThreeHidden", "purpose": "Data slot: true when the Where text matches no part of \"Hanok Courtyard Retreat\"; otherwise the card is visible." } }, "children": [ { "id": "stay-3-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Hanok Courtyard Retreat"], "states": ["default"] }, { "id": "stay-3-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-3-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-3-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] },
            { "id": "stay-card-4", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "stayFourHidden", "purpose": "Data slot: true when the Where text matches no part of \"Riverside Studio in Hongdae\"; otherwise the card is visible." } }, "children": [ { "id": "stay-4-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Riverside Studio in Hongdae"], "states": ["default"] }, { "id": "stay-4-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-4-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-4-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] },
            { "id": "stay-card-5", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "stayFiveHidden", "purpose": "Data slot: true when the Where text matches no part of \"Skyline Penthouse in Itaewon\"; otherwise the card is visible." } }, "children": [ { "id": "stay-5-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Skyline Penthouse in Itaewon"], "states": ["default"] }, { "id": "stay-5-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-5-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-5-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] },
            { "id": "stay-card-6", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "staySixHidden", "purpose": "Data slot: true when the Where text matches no part of \"Garden Villa in Jeju\"; otherwise the card is visible." } }, "children": [ { "id": "stay-6-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Garden Villa in Jeju"], "states": ["default"] }, { "id": "stay-6-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-6-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-6-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] },
            { "id": "stay-card-7", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "staySevenHidden", "purpose": "Data slot: true when the Where text matches no part of \"Ocean View Suite in Busan\"; otherwise the card is visible." } }, "children": [ { "id": "stay-7-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Ocean View Suite in Busan"], "states": ["default"] }, { "id": "stay-7-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-7-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-7-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] },
            { "id": "stay-card-8", "component": "Tile", "props": { "variant": "clickable", "href": "/listing" }, "bindings": { "hidden": { "name": "stayEightHidden", "purpose": "Data slot: true when the Where text matches no part of \"Artisan Flat in Seongsu\"; otherwise the card is visible." } }, "children": [ { "id": "stay-8-title", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["Artisan Flat in Seongsu"], "states": ["default"] }, { "id": "stay-8-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98"], "states": ["default"] }, { "id": "stay-8-dates", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["22-24 Jan"], "states": ["default"] }, { "id": "stay-8-price", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["$128 night"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible", "hidden-by-search"] }
          ]
        },
        {
          "id": "footer",
          "tag": "div",
          "items": [
            { "id": "copyright", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["© 2026 Airbnb Redesign"], "states": ["default"] },
            { "id": "privacy-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Privacy"], "states": ["default"] },
            { "id": "terms-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Terms"], "states": ["default"] },
            { "id": "sitemap-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Sitemap"], "states": ["default"] }
          ]
        }
      ],
      "layout": {
        "root": { "display": "grid", "row-gap": "calc(var(--spacing) * 12)", "max-width": "calc(var(--spacing) * 360)", "margin-inline": "auto", "padding-inline": "calc(var(--spacing) * 20)" },
        "header": { "display": "flex", "flex-wrap": "wrap", "align-items": "center", "justify-content": "space-between", "gap": "calc(var(--spacing) * 6)" },
        "categories": { "display": "flex", "flex-wrap": "wrap" },
        "stays": { "display": "grid", "grid-template-columns": "repeat(4, minmax(0, 1fr))", "gap": "calc(var(--spacing) * 6)" },
        "footer": { "display": "flex", "flex-wrap": "wrap", "align-items": "center", "gap": "calc(var(--spacing) * 6)" }
      }
    },
    {
      "name": "ListingDetail",
      "path": "/listing",
      "title": "Listing Detail",
      "evidence": "my-docs/inbox/page-2-listing-detail.md parts 1, 3, 4, 5; my-docs/specs/plan.md Website → ListingDetail; my-docs/specs/spec.md Story 1, Story 4 and FR-001, FR-003, FR-006…FR-011, FR-015, FR-016; layout reference my-website/figma/ListingDetail.png (Figma node 348-493) and ListingDetail.layers.xml, read 2026-12-10. Catalog hashes from pnpm ds:catalog on 2026-12-10. Student answers in chat on 2026-12-10 (Q-01, Q-04, Q-05, Q-06, Q-08, Q-09, Q-10).",
      "responsive": "Computer only at 1440px, from page-2-listing-detail.md part 5 (\"This page is designed for a computer only (1440px)\"). No media queries are planned. Expected result: 80px margins on the header and the title row (1280px wide), 160px margins on the two columns (1120px wide: left 653px, reservation card 373px), 48px margins on the footer.",
      "sections": [
        {
          "id": "header",
          "tag": "div",
          "items": [
            { "id": "logo-link", "component": "Tile", "props": { "variant": "clickable", "href": "/" }, "children": [ { "id": "logo-word", "component": "Text", "props": { "as": "span", "variant": "title" }, "children": ["Airbnb"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible"] },
            { "id": "anywhere-word", "component": "Text", "props": { "as": "span" }, "children": ["Anywhere"], "states": ["default"] },
            { "id": "any-week-word", "component": "Text", "props": { "as": "span" }, "children": ["Any week"], "states": ["default"] },
            { "id": "add-guests-word", "component": "Text", "props": { "as": "span" }, "children": ["Add guests"], "states": ["default"] },
            { "id": "search-button", "component": "IconButton", "props": { "label": "Search", "variant": "secondary" }, "children": [ { "id": "search-icon", "component": "Icon", "props": { "name": "search" }, "states": ["default"] } ], "states": ["default", "hover", "focus-visible"] },
            { "id": "host-words", "component": "Text", "props": { "as": "span" }, "children": ["Become a Host"], "states": ["default"] }
          ]
        },
        {
          "id": "title-row",
          "tag": "div",
          "items": [
            { "id": "stay-title", "component": "Text", "props": { "as": "h1", "variant": "title", "lang": "ko" }, "children": ["서면/전포역5분/최대8인/프라이빗독채/계단없음/조용한숙소/사잇길"], "states": ["default"] },
            { "id": "share-button", "component": "Button", "props": { "variant": "tertiary" }, "children": ["공유하기"], "states": ["default", "hover", "focus-visible"] },
            { "id": "save-button", "component": "Button", "props": { "variant": "tertiary" }, "children": ["저장"], "states": ["default", "hover", "focus-visible"] }
          ]
        },
        {
          "id": "summary",
          "tag": "div",
          "items": [
            { "id": "summary-title", "component": "Text", "props": { "as": "h2", "variant": "title" }, "children": ["Entire home in Gangneung-si, South Korea"], "states": ["default"] },
            { "id": "summary-facts", "component": "Text", "props": { "as": "p" }, "children": ["4 guests · 2 bedrooms · 2 beds · 2 bathrooms"], "states": ["default"] }
          ]
        },
        {
          "id": "guest-favourite",
          "tag": "div",
          "items": [
            { "id": "guest-favourite-card", "component": "Card", "props": {}, "children": [ { "id": "guest-favourite-label", "component": "Text", "props": { "as": "h2", "variant": "title" }, "children": ["Guest favourite"], "states": ["default"] }, { "id": "guest-favourite-line", "component": "Text", "props": { "as": "p" }, "children": ["One of the most loved homes on Airbnb, according to guests"], "states": ["default"] }, { "id": "guest-favourite-rating", "component": "Text", "props": { "as": "p", "variant": "title" }, "children": ["4.98"], "states": ["default"] }, { "id": "guest-favourite-count", "component": "Text", "props": { "as": "span", "variant": "body-sm" }, "children": ["487"], "states": ["default"] }, { "id": "guest-favourite-reviews", "component": "Text", "props": { "as": "span", "variant": "body-sm" }, "children": ["Reviews"], "states": ["default"] } ], "states": ["default"] }
          ]
        },
        {
          "id": "highlights",
          "tag": "div",
          "items": [
            { "id": "highlight-1", "component": "Card", "props": {}, "children": [ { "id": "highlight-1-title", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Top 10% of homes"], "states": ["default"] }, { "id": "highlight-1-line", "component": "Text", "props": { "as": "p" }, "children": ["This home is highly ranked based on ratings, reviews and reliability."], "states": ["default"] } ], "states": ["default"] },
            { "id": "highlight-2", "component": "Card", "props": {}, "children": [ { "id": "highlight-2-title", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Near Anmok Beach"], "states": ["default"] }, { "id": "highlight-2-line", "component": "Text", "props": { "as": "p" }, "children": ["Anmok Beach is about an 8-min walk away, with the coast close by for a seaside outing."], "states": ["default"] } ], "states": ["default"] },
            { "id": "highlight-3", "component": "Card", "props": {}, "children": [ { "id": "highlight-3-title", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Roomy home with a full kitchen"], "states": ["default"] }, { "id": "highlight-3-line", "component": "Text", "props": { "as": "p" }, "children": ["A roomy private home with a full kitchen gives your group space to cook and settle in."], "states": ["default"] } ], "states": ["default"] },
            { "id": "highlight-4", "component": "Card", "props": {}, "children": [ { "id": "highlight-4-title", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Guests praise the cleanliness"], "states": ["default"] }, { "id": "highlight-4-line", "component": "Text", "props": { "as": "p" }, "children": ["Guests repeatedly praise the spotless rooms and thoughtful upkeep throughout the home."], "states": ["default"] } ], "states": ["default"] },
            { "id": "highlight-5", "component": "Card", "props": {}, "children": [ { "id": "highlight-5-title", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Hosted by (host name)"], "states": ["default"] }, { "id": "highlight-5-line", "component": "Text", "props": { "as": "p" }, "children": ["Superhost · 6 years hosting"], "states": ["default"] } ], "states": ["default"] },
            { "id": "summaries-words", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["Learn more about summaries"], "states": ["default"] }
          ]
        },
        {
          "id": "translation-notice",
          "tag": "div",
          "items": [
            { "id": "translation-card", "component": "Card", "props": {}, "children": [ { "id": "translation-line", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["Some info has been automatically translated."], "states": ["default"] }, { "id": "show-original-words", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Show original"], "states": ["default"] } ], "states": ["default"] }
          ]
        },
        {
          "id": "about",
          "tag": "div",
          "items": [
            { "id": "about-line-1", "component": "Text", "props": { "as": "p" }, "children": ["This is' stay 2572 ', located on the way to Anmok Coffee Street."], "states": ["default"] },
            { "id": "about-line-2", "component": "Text", "props": { "as": "p" }, "children": ["We will try to provide a complete 'rest' for our guests."], "states": ["default"] },
            { "id": "about-line-3", "component": "Text", "props": { "as": "p" }, "children": ["Stay 2572 provides a 40-pyeong space used by the host as a private house."], "states": ["default"] },
            { "id": "about-line-4", "component": "Text", "props": { "as": "p" }, "children": ["(This is for 4 people)"], "states": ["default"] },
            { "id": "show-more-button", "component": "Button", "props": { "variant": "tertiary" }, "children": ["Show more"], "states": ["default", "hover", "focus-visible"] }
          ]
        },
        {
          "id": "sleep-heading",
          "tag": "div",
          "items": [
            { "id": "sleep-title", "component": "Text", "props": { "as": "h2", "variant": "title" }, "children": ["Where you'll sleep"], "states": ["default"] }
          ]
        },
        {
          "id": "bedrooms",
          "tag": "div",
          "items": [
            { "id": "bedroom-1", "component": "Card", "props": {}, "children": [ { "id": "bedroom-1-name", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Bedroom 1"], "states": ["default"] }, { "id": "bedroom-1-bed", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["1 queen bed"], "states": ["default"] } ], "states": ["default"] },
            { "id": "bedroom-2", "component": "Card", "props": {}, "children": [ { "id": "bedroom-2-name", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Bedroom 2"], "states": ["default"] }, { "id": "bedroom-2-bed", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["1 queen bed"], "states": ["default"] } ], "states": ["default"] }
          ]
        },
        {
          "id": "reservation",
          "tag": "div",
          "items": [
            { "id": "reservation-card", "component": "Card", "props": {}, "children": [ { "id": "old-price", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["$500"], "states": ["default"] }, { "id": "price", "component": "Text", "props": { "as": "span", "variant": "title" }, "children": ["$440"], "states": ["default"] }, { "id": "price-unit", "component": "Text", "props": { "as": "span", "variant": "body-sm" }, "children": ["night"], "states": ["default"] }, { "id": "reservation-rating", "component": "Text", "props": { "as": "span", "variant": "body-sm" }, "children": ["4.99"], "states": ["default"] }, { "id": "reservation-reviews", "component": "Text", "props": { "as": "span", "variant": "body-sm" }, "children": ["337 reviews"], "states": ["default"] }, { "id": "checkin-box", "component": "Tile", "props": { "variant": "base" }, "children": [ { "id": "checkin-label", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["CHECK-IN"], "states": ["default"] }, { "id": "checkin-value", "component": "Text", "props": { "as": "p" }, "children": ["2/6/2023"], "states": ["default"] } ], "states": ["default"] }, { "id": "checkout-box", "component": "Tile", "props": { "variant": "base" }, "children": [ { "id": "checkout-label", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["CHECKOUT"], "states": ["default"] }, { "id": "checkout-value", "component": "Text", "props": { "as": "p" }, "children": ["2/11/2023"], "states": ["default"] } ], "states": ["default"] }, { "id": "guests-box", "component": "Tile", "props": { "variant": "base" }, "children": [ { "id": "guests-label", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["GUESTS"], "states": ["default"] }, { "id": "guests-value", "component": "Text", "props": { "as": "p" }, "children": ["1 guest"], "states": ["default"] } ], "states": ["default"] }, { "id": "reserve-link", "component": "Tile", "props": { "variant": "clickable", "href": "/booking" }, "children": [ { "id": "reserve-word", "component": "Text", "props": { "as": "span", "variant": "title" }, "children": ["Reserve"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible"] }, { "id": "charge-note", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["You won't be charged yet"], "states": ["default"] }, { "id": "price-lines", "component": "ContainedList", "props": { "items": [ { "id": "nights", "label": "500 x 5 nights", "meta": "$2,500" }, { "id": "discount", "label": "Long stay discount", "meta": "-$300" }, { "id": "cleaning", "label": "Cleaning fee", "meta": "$200" }, { "id": "service", "label": "Service fee", "meta": "$0" }, { "id": "total-before-taxes", "label": "Total before taxes", "meta": "$2,400" } ] }, "states": ["default"] } ], "states": ["default"] }
          ]
        },
        {
          "id": "report",
          "tag": "div",
          "items": [
            { "id": "report-words", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary", "lang": "ko" }, "children": ["리스팅 신고하기"], "states": ["default"] }
          ]
        },
        {
          "id": "footer",
          "tag": "div",
          "items": [
            { "id": "copyright", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["© 2026 Airbnb Redesign"], "states": ["default"] },
            { "id": "privacy-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Privacy"], "states": ["default"] },
            { "id": "terms-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Terms"], "states": ["default"] },
            { "id": "sitemap-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Sitemap"], "states": ["default"] }
          ]
        }
      ],
      "layout": {
        "root": { "display": "grid", "grid-template-columns": "calc(var(--spacing) * 163.25) calc(var(--spacing) * 93.25)", "column-gap": "calc(var(--spacing) * 23.5)", "row-gap": "calc(var(--spacing) * 10)", "justify-content": "center", "max-width": "calc(var(--spacing) * 360)", "margin-inline": "auto" },
        "header": { "grid-column": "1 / -1", "grid-row": "1", "margin-inline": "calc(var(--spacing) * -20)", "display": "flex", "flex-wrap": "wrap", "align-items": "center", "justify-content": "space-between", "gap": "calc(var(--spacing) * 6)" },
        "title-row": { "grid-column": "1 / -1", "grid-row": "2", "margin-inline": "calc(var(--spacing) * -20)", "display": "flex", "flex-wrap": "wrap", "align-items": "center", "justify-content": "space-between", "gap": "calc(var(--spacing) * 6)" },
        "summary": { "grid-column": "1", "grid-row": "3" },
        "guest-favourite": { "grid-column": "1", "grid-row": "4" },
        "highlights": { "grid-column": "1", "grid-row": "5", "display": "grid", "row-gap": "calc(var(--spacing) * 6)" },
        "translation-notice": { "grid-column": "1", "grid-row": "6" },
        "about": { "grid-column": "1", "grid-row": "7", "display": "grid", "row-gap": "calc(var(--spacing) * 4)" },
        "sleep-heading": { "grid-column": "1", "grid-row": "8" },
        "bedrooms": { "grid-column": "1", "grid-row": "9", "display": "grid", "grid-template-columns": "repeat(2, minmax(0, 1fr))", "gap": "calc(var(--spacing) * 4)" },
        "reservation": { "grid-column": "2", "grid-row": "3 / span 7" },
        "report": { "grid-column": "2", "grid-row": "10" },
        "footer": { "grid-column": "1 / -1", "grid-row": "11", "margin-inline": "calc(var(--spacing) * -28)", "display": "flex", "flex-wrap": "wrap", "align-items": "center", "gap": "calc(var(--spacing) * 6)" }
      }
    },
    {
      "name": "BookingConfirmation",
      "path": "/booking",
      "title": "Booking Confirmation",
      "evidence": "my-docs/inbox/page-3-booking.md parts 1, 3, 4, 5; my-docs/specs/plan.md Website → BookingConfirmation; my-docs/specs/spec.md Story 2 and FR-002, FR-004, FR-005, FR-007, FR-008, FR-011, FR-015, FR-016; layout reference my-website/figma/BookingConfirmation.png (Figma node 348-494) and BookingConfirmation.layers.xml, read 2026-12-10. Catalog hashes from pnpm ds:catalog on 2026-12-10. Student answers in chat on 2026-12-10 (Q-01, Q-05, Q-07, Q-08, Q-09, Q-10).",
      "responsive": "Computer only at 1440px, from page-3-booking.md part 5 (\"This page is designed for a computer only (1440px)\"). No media queries are planned. Expected result: 80px margins on the header, 215px margins on the title row and the two columns (1010px wide: left 540px, right 390px, 80px between them), 48px margins on the footer.",
      "sections": [
        {
          "id": "header",
          "tag": "div",
          "items": [
            { "id": "logo-link", "component": "Tile", "props": { "variant": "clickable", "href": "/" }, "children": [ { "id": "logo-word", "component": "Text", "props": { "as": "span", "variant": "title" }, "children": ["Airbnb"], "states": ["default"] } ], "states": ["default", "hover", "focus-visible"] },
            { "id": "host-words", "component": "Text", "props": { "as": "span" }, "children": ["Become a Host"], "states": ["default"] }
          ]
        },
        {
          "id": "title-row",
          "tag": "div",
          "items": [
            { "id": "page-title", "component": "Text", "props": { "as": "h1", "variant": "title" }, "children": ["Confirm and pay"], "states": ["default"] }
          ]
        },
        {
          "id": "steps",
          "tag": "div",
          "items": [
            { "id": "step-1-card", "component": "Card", "props": {}, "children": [ { "id": "step-1-title", "component": "Text", "props": { "as": "h2", "variant": "title" }, "children": ["1. Choose when to pay"], "states": ["default"] }, { "id": "pay-now-choice", "component": "RadioButton", "props": { "name": "pay-when", "label": "Pay £340.91 now" }, "states": ["default", "focus-visible", "selected"] }, { "id": "pay-later-choice", "component": "RadioButton", "props": { "name": "pay-when", "label": "Pay £0 now" }, "states": ["default", "focus-visible", "selected"] }, { "id": "pay-later-note", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["£340.91 charged on 13 Jan 2027. No extra fees. More info"], "states": ["default"] }, { "id": "klarna-choice", "component": "RadioButton", "props": { "name": "pay-when", "label": "Pay in 3 payments with Klarna" }, "states": ["default", "focus-visible", "selected"] }, { "id": "klarna-note", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["3 payments of £113.63 each (0% APR). 18+, T&C apply, Credit subject to status. More info"], "states": ["default"] }, { "id": "next-button", "component": "Button", "props": { "variant": "primary" }, "bindings": { "onClick": { "name": "handleNext", "purpose": "Event slot: puts \"Thanks! This is a demo. No payment was made.\" into demoMessage. Nothing is booked and no payment is made." } }, "children": ["Next"], "states": ["default", "hover", "focus-visible", "active"] }, { "id": "demo-message", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "bindings": { "children": { "name": "demoMessage", "purpose": "Data slot: an empty string until \"Next\" is clicked, then \"Thanks! This is a demo. No payment was made.\"" } }, "states": ["empty", "demo-message-shown"] } ], "states": ["default"] },
            { "id": "step-2-card", "component": "Card", "props": {}, "children": [ { "id": "step-2-title", "component": "Text", "props": { "as": "h2", "variant": "title" }, "children": ["2. Add a payment method"], "states": ["default"] } ], "states": ["default"] },
            { "id": "step-3-card", "component": "Card", "props": {}, "children": [ { "id": "step-3-title", "component": "Text", "props": { "as": "h2", "variant": "title" }, "children": ["3. Review your reservation"], "states": ["default"] } ], "states": ["default"] }
          ]
        },
        {
          "id": "right-column",
          "tag": "div",
          "items": [
            { "id": "summary-card", "component": "Card", "props": {}, "children": [ { "id": "stay-name", "component": "Text", "props": { "as": "h2", "variant": "title" }, "children": ["STAY 2572"], "states": ["default"] }, { "id": "stay-rating", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["4.98 (487)"], "states": ["default"] }, { "id": "guest-favourite-label", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["Guest favourite"], "states": ["default"] }, { "id": "cancellation-title", "component": "Text", "props": { "as": "h3", "variant": "title" }, "children": ["Free cancellation"], "states": ["default"] }, { "id": "cancellation-line", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["Cancel before 21 January for a full refund."], "states": ["default"] }, { "id": "full-policy-words", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Full policy"], "states": ["default"] }, { "id": "dates-label", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["Dates"], "states": ["default"] }, { "id": "dates-value", "component": "Text", "props": { "as": "p" }, "children": ["22–24 Jan 2027"], "states": ["default"] }, { "id": "change-dates", "component": "Button", "props": { "variant": "tertiary", "size": "s" }, "children": ["Change"], "states": ["default", "hover", "focus-visible"] }, { "id": "guests-label", "component": "Text", "props": { "as": "p", "variant": "body-sm", "tone": "secondary" }, "children": ["Guests"], "states": ["default"] }, { "id": "guests-value", "component": "Text", "props": { "as": "p" }, "children": ["1 adult"], "states": ["default"] }, { "id": "change-guests", "component": "Button", "props": { "variant": "tertiary", "size": "s" }, "children": ["Change"], "states": ["default", "hover", "focus-visible"] }, { "id": "price-details", "component": "ContainedList", "props": { "title": "Price details", "items": [ { "id": "nights", "label": "2 nights x £170.46", "meta": "£340.91" }, { "id": "total", "label": "Total", "meta": "£340.91" } ] }, "states": ["default"] }, { "id": "gbp-words", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["GBP"], "states": ["default"] }, { "id": "price-breakdown-words", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Price breakdown"], "states": ["default"] } ], "states": ["default"] },
            { "id": "notice-card", "component": "Card", "props": {}, "children": [ { "id": "notice-line", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["Rare find! This place is usually booked"], "states": ["default"] } ], "states": ["default"] }
          ]
        },
        {
          "id": "footer",
          "tag": "div",
          "items": [
            { "id": "copyright", "component": "Text", "props": { "as": "p", "variant": "body-sm" }, "children": ["© 2026 Airbnb Redesign"], "states": ["default"] },
            { "id": "privacy-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Privacy"], "states": ["default"] },
            { "id": "terms-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Terms"], "states": ["default"] },
            { "id": "sitemap-word", "component": "Text", "props": { "as": "span", "variant": "body-sm", "tone": "secondary" }, "children": ["Sitemap"], "states": ["default"] }
          ]
        }
      ],
      "layout": {
        "root": { "display": "grid", "grid-template-columns": "calc(var(--spacing) * 135) calc(var(--spacing) * 97.5)", "column-gap": "calc(var(--spacing) * 20)", "row-gap": "calc(var(--spacing) * 6)", "justify-content": "center", "max-width": "calc(var(--spacing) * 360)", "margin-inline": "auto" },
        "header": { "grid-column": "1 / -1", "grid-row": "1", "margin-inline": "calc(var(--spacing) * -33.75)", "display": "flex", "flex-wrap": "wrap", "align-items": "center", "justify-content": "space-between", "gap": "calc(var(--spacing) * 6)" },
        "title-row": { "grid-column": "1 / -1", "grid-row": "2" },
        "steps": { "grid-column": "1", "grid-row": "3", "display": "grid", "row-gap": "calc(var(--spacing) * 6)", "align-content": "start" },
        "right-column": { "grid-column": "2", "grid-row": "3", "display": "grid", "row-gap": "calc(var(--spacing) * 6)", "align-content": "start" },
        "footer": { "grid-column": "1 / -1", "grid-row": "4", "margin-inline": "calc(var(--spacing) * -41.75)", "display": "flex", "flex-wrap": "wrap", "align-items": "center", "gap": "calc(var(--spacing) * 6)" }
      }
    }
  ]
}
```

## 1. Sourced facts, AI interpretations and student decisions

| Topic | Sourced facts and evidence | AI interpretation | Student decision/correction |
|---|---|---|---|
| Complete screens, sections, copy, data and optional matching images | 3 pages from `my-docs/specs/plan.md` and the 3 inbox documents: Home (/, tab title "Home — Airbnb", sections Header, Category filter bar, Stays grid, Footer), ListingDetail (/listing, tab title "Listing Detail", 10 built sections), BookingConfirmation (/booking, tab title "Booking Confirmation", 8 built sections). Every word in the page-spec is quoted from those documents. `my-assets/images` is empty, so no item has an `image`. | Sections that my documents mark as left out (Photos, Rating stars, Inspiration) are absent from the page-spec. The Home h1 "Home" sits in its own `page-heading` section between the category bar and the stays grid, because my documents give Home no visible heading position. | Decided in chat 2026-12-10: Home is built; Photos, Rating stars and Inspiration stay out; the footer is on all 3 pages; Home cards have no picture; the h1 words are "Home". |
| Parts, public props, eligible scope and versions | `pnpm ds:catalog` on 2026-12-10: Button, Card, ContainedList, Icon, IconButton, RadioButton, Text, TextInput and Tile are `Status: starter`, `Page use: full public API`, review scope "full public API and shipped states". Their 4 hashes are copied into `catalog`. Link, Search, StructuredList, Tabs and Tag are `Status: stale`, `Page use: blocked`. `IconName` is only `add`, `close`, `search`. Tile's own CSS sets `min-width: calc(var(--spacing) * 56)` (224px). | Blocked parts are replaced by eligible ones: Text for words that do not travel, Tile(clickable + href) for every trip, TextInput for the "Where" field, RadioButton group for the category tabs, ContainedList (`label` + `meta`) for the price lines. Only `search` is used from Icon. | Decided in chat 2026-12-10: eligible starter parts only; category tabs are a RadioButton group titled "Categories" (6 selectable tiles would need 1344px and wrap); "Next" is the one primary button and every other button is tertiary ("Change" at size s). |
| Routes, events, and real/demo outcomes | Routes `/`, `/listing`, `/booking` from `my-docs/specs/plan.md`. Trips from part 4 of my documents: logo goes to /, a stay card goes to /listing, "Reserve" goes to /booking. Demo outcomes: "Next" shows "Thanks! This is a demo. No payment was made."; the "Where" field filters by title; a clicked tab becomes active and all 8 cards stay visible. Everything else is "nothing, just shows it". All data is demo data; nothing is really booked or paid. | 14 slots to fill: `whereValue` + `handleWhereChange`, `activeCategory` + `handleCategoryChange`, 8 `stay…Hidden` flags, `demoMessage` + `handleNext`. Because a page's JSX must stay exactly the approved static tree, filtering uses the native `hidden` attribute on each stay card and the demo message is a Text whose `children` come from a slot (empty until "Next" is clicked). The 3 pay choices are single RadioButtons sharing `name="pay-when"`, so the browser itself keeps one choice selected and none selected at first. | Decided in chat 2026-12-10: build the cards, logo and "Reserve" trips; leave the /booking back button out; keep the "저장" button with no toggle; 3 single RadioButtons in rows. |
| Layout tokens, viewports and responsive behavior | Part 5 of my documents: Home 80px margins, 48px between sections, 24px card gap, 1280px widest, 4 cards per row. /listing 80px margins on the header and title row, 160px on sections 4–10, 40px between the header and the title row, 16px between bedroom cards, 24px between highlight rows, 1120px widest (left 653px, reservation card 373px). /booking 80px header margin, 215px on the title row and the two columns, 24px between the title and the columns, 24px gaps, 80px between the columns, 1010px widest (left 540px, right 390px). All three: computer only, 1440px. `src/tokens/tokens.css` has one spacing token, `--spacing: 4px`. | Page CSS is layout-only and may not use raw lengths, so every length is `calc(var(--spacing) * N)`: 80px = *20, 48px = *12, 24px = *6, 16px = *4, 40px = *10, 1440px = *360, 653px = *163.25, 373px = *93.25, 540px = *135, 390px = *97.5, and the derived 94px = *23.5 column gap on /listing (1120 − 653 − 373). Wider rows use a negative `margin-inline` inside the centered grid. No `media` entries: 1440px only. | Decided in chat 2026-12-10: all 3 pages for a 1440px computer only, so the phone and tablet rules in page-1-home.md are left out. |

## 2. Q&A

| Question ID | Decision needed, choices and impact | Student answer | Status |
|---|---|---|---|
| Q-01 | Link, Search, StructuredList, Tabs and Tag are `stale` ("Page use: blocked") after the catalog hash fix, although git shows those parts and their dependencies untouched. Choices: plan with eligible starter parts only; or the student runs `pnpm ds:review Link Search StructuredList Tabs` first; or leave those sections out. Impact: which parts can carry the links, the search fields, the tabs and the price lines. | Eligible starter parts only (chosen in chat) | answered |
| Q-02 | Home has no visible heading in page-1-home.md but every page needs one h1. Choices: "Home", "Home — Airbnb", "Airbnb". Impact: the words of Home's main heading. | "Home" (chosen in chat) | answered |
| Q-03 | page-1-home.md says the header search bar filters the stays by title, but Search is blocked. Choices: one "Where" TextInput that filters, or a field that only shows. Impact: FR-013 and 8 `hidden` slots. | One "Where" field that filters the 8 cards by title; "Check in", "Check out", "Who" and the round search button only show (chosen in chat) | answered |
| Q-04 | Story 3 / FR-006 wants the "저장" heart to turn full or empty, but no heart icon exists (Icon ships only add, close, search; my-assets/icons is empty). Choices: keep the button with no toggle, use a Toggle, or leave the button out. Impact: FR-006 is rewritten and Story 3 is taken out. | Keep the button, no toggle (chosen in chat) | answered |
| Q-05 | Only Tile(clickable) has an `href` among the eligible parts, so every trip must be a Tile. Choices: cards + logo + "Reserve"; those three plus a "Back" tile (an added word); only the cards; no trips. Impact: FR-003 and Story 4. | Cards, logo and "Reserve" — the /booking back button is left out (chosen in chat) | answered |
| Q-06 | The header's globe icon button and menu button have no icon. Choices: leave both out, keep them as empty IconButtons with added labels, or use the closest shipping icons. Impact: the header contents on all 3 pages. | Leave both out (chosen in chat) | answered |
| Q-07 | Each Step 1 choice has a title and a small line, but RadioButton's group options take only a text label. Choices: 3 single RadioButtons in rows sharing one name; 3 Tile(selectable) boxes; one RadioButton group with the titles only. Impact: FR-004 and the look of Step 1. | 3 single RadioButtons in rows, sharing the name "pay-when" (chosen in chat) | answered |
| Q-08 | The Footer was left out on 2026-12-09 because page-1-home.md was empty; it now defines one and page-2/page-3 say "the same as on the Home page". Choices: the same footer on all 3 pages, Home only, or still left out. Impact: FR-015. | Same footer on all 3 pages (chosen in chat) | answered |
| Q-09 | Tile's own CSS sets min-width 224px, so 6 selectable tiles need 1344px and cannot fit the 1280px row. Choices: a RadioButton group titled "Categories"; the same group with no title; keep the 6 tiles and let them wrap. Impact: the category bar's part and FR-014. | RadioButton group, title "Categories" (chosen in chat) | answered |
| Q-10 | My documents name the buttons but never their variant. Choices: "Next" primary and the rest tertiary; "Next" primary and the rest secondary; all secondary except "Next". Impact: the look of "공유하기", "저장", "Show more", "Next" and the 2 "Change" buttons. | "Next" primary, rest tertiary (chosen in chat) | answered |
| Q-11 | On /booking the Step 1/2/3 boxes sat about 150px apart instead of the document's 24px, because the summary card shared their grid rows. Choices: revision 2 with two independent column sections (`steps` holding the 3 step cards, `right-column` holding the summary and notice cards), or accept the wide spacing. Impact: the /booking section ids and grid rows; the 6 generated page files must be deleted and regenerated. | Revision 2: independent columns (chosen in chat) | answered |

## 3. Known limits of this revision (no question left, recorded for the review)

- "$500" cannot be crossed out: Text has no strike-through prop and a page may not add `className`, `style` or `.ds-*` rules. The words show in the secondary tone.
- Tile's own `min-width: 224px` applies to the logo tile, the "Reserve" tile and the 3 date/guest boxes, so those 3 boxes stack inside the 373px reservation card instead of sitting side by side.
- The thin divider lines between the /listing left-column sections cannot be drawn: page CSS allows layout properties only, no borders. One 40px `row-gap` is used for all of them instead of 32px or 48px per divider.
- The reservation card's fixed 532px height and the Photos block's 567px are not set; cards grow with their content. The 9px photo gaps and the 250px/270px spaces before Inspiration are not used because those sections are left out.
- Two accessible names are not page copy: the IconButton `label` "Search" (from "a round search button") and the RadioButton group title "Categories" (chosen in chat, Q-09). Both are needed because `label` is required on those parts.
- The demo message on /booking has no `role="status"`, so a screen reader may not announce it when "Next" is clicked; it appears as text under the button.
- The category tabs are radio buttons, not a tab strip, and the pay choices are radios outside a fieldset; both follow from the blocked Tabs part and the chosen Step 1 structure.
- On /booking the document's sections 3–5 are grouped into one layout section `steps` and sections 6–7 into one layout section `right-column`, so each column keeps its own 24px gaps instead of sharing grid rows with the taller summary card (revision 2, chosen in chat Q-11). The grouping changes only the section ids and grid rows; every word, part and order is unchanged.

After approval: run `pnpm ds:page docs/plans/pages/Airbnb.md`, fill the 14 declared slots only, then run `pnpm ai:check-page Home`, `pnpm ai:check-page ListingDetail`, `pnpm ai:check-page BookingConfirmation`, `pnpm typecheck`, `pnpm ds:guard`, `pnpm web:build`, and finally `pnpm web:compare` for all 3 saved pictures.
