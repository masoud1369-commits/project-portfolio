# Masoud Moeini · Engineering portfolio

[فارسی](README.fa.md)

I designed and built [Datak](https://datak.ir/) and [Shasta](https://ssic.ir/) end to end. At Datak I built the site and its features, including the customer assistant, campaign reporting and two browser games. At Shasta I built the corporate site, company directory, product catalog and interactive map.

### Two games, two different clocks

I built [Datak Game Club](https://datak.ir/game_club/) with **JavaScript, PHP, WordPress REST API and MySQL**.

- **Persian Word Finder** gives players ten words a day and six attempts per word. A double tap must not cost a guess. The server compares the submitted turn number with the stored guess count before accepting a move.
- **Datak Trivia** is a timed quiz with one entry per month. Editors set the duration and question count. At the finish, players see correct, missed and unanswered questions alongside their rank.

Both games share one player profile. I kept the daily word leaderboard separate from the monthly quiz results.

### Maps and 3D interfaces

**[Fiber field operations](https://fiber.datak.ir/)** · Python, JavaScript, MapLibre. I built the visit workflow around buildings. A second visit changes the pin and the visit history, but adds no new building to coverage. [Try the public demo with fictional records](https://github.com/masoud1369-commits/fiber-field-operations).

**TPICO web design concept** · Three.js, WebGL. I modeled a capsule from cylinders and hemispheres, then tied its position and rotation to page scroll. I used the bounds of text blocks to mask the scene where it would compete with the copy.

### Tools

**Day to day:** PHP, JavaScript, Python, SQL · WordPress, Django, React  
**Also worked with:** ASP.NET · Some hands-on experience with C

### AI and retrieval

**[Avakav](https://github.com/masoud1369-commits/avakav)** · React, TypeScript, Python and FastAPI. I built a prototype that transcribes Persian calls locally. Reviewers can correct the speaker or wording and jump from a mark to the exact sentence. When a policy is missing, they can leave the advice unverified without counting it as a mistake.

[Context Meter](https://github.com/masoud1369-commits/context-meter) · My open-source retrieval lab. Reduce the token budget to see which shorter passage replaces a longer match.

**Internal RAG system** · I built the component that indexes company information as vectors and controls token use. I’m working on the retrieval step: selecting passages that answer the question while keeping the model input within budget. The index and company data are private.

**[Datak customer assistant](https://datak.ir/)** · In my WordPress REST implementation, the assistant draws on two sources: current service information and relevant excerpts from a reference file. I kept archived prices separate from current offers. The request takes at most six recent messages, up to 700 characters each, and reserves a separate limit of 700 tokens for the reply.

### CMS

**[Shasta catalog](https://github.com/masoud1369-commits/shasta-cms)** · Try renaming a company in [the PHP example](https://github.com/masoud1369-commits/shasta-cms/blob/HEAD/demo.php). Two product cards change because both refer to the company by ID. On the website, the directory, map and catalog are separate views editors can manage in Elementor.

## Interactive demos

Each case study includes a downloadable browser demo, a technical walkthrough and screenshots of the demo with fictional data.

- [Avakav](https://github.com/masoud1369-commits/avakav) · Hear the line behind a support score and change the verdict. [Live demo](https://masoud1369-commits.github.io/avakav/#en)
- [Shasta CMS](https://github.com/masoud1369-commits/shasta-cms) · Edit one product and preview the company catalog. [Live demo](https://masoud1369-commits.github.io/shasta-cms/)
- [Datak analytics](https://github.com/masoud1369-commits/datak-campaign-analytics) · Switch landing pages without losing visit history. [Live demo](https://masoud1369-commits.github.io/datak-campaign-analytics/)
- [Rasad media monitor](https://github.com/masoud1369-commits/rasad-media-monitor) · Trace a weekly change back to individual headlines. [Live demo](https://masoud1369-commits.github.io/rasad-media-monitor/)
- [Fiber field operations](https://github.com/masoud1369-commits/fiber-field-operations) · Record repeat visits without double-counting buildings. [Live demo](https://masoud1369-commits.github.io/fiber-field-operations/)

## Shasta CMS

**Custom content management on WordPress** · PHP · Elementor · JavaScript

A product at a large holding company has several identities. A visitor might know the manufacturer, recognize the holding company or simply want to see what is made in a particular province. An editor should be able to maintain one product record for all of those routes.

I built the PHP modules that connect the editorial tools to the public catalog. I used a custom post type for products, with revisions and featured images, and four hierarchical taxonomies: **product group, company, holding and province**. Company details live alongside the company term. That decision lets editors update shared information without rewriting individual product descriptions.

```mermaid
flowchart LR
    Editor[Editorial team] --> Form[Product editor]
    Form --> Product[Product record]
    Form --> Terms[Four taxonomies]
    Product --> View[PHP rendering layer]
    Terms --> View
    View --> Catalog[Product catalog]
    View --> Directory[Company directory]
```

| Component | Engineering decision |
| --- | --- |
| Product editor | Verify editing permissions and form origin, ignore autosaves and revisions, validate terms, and normalize text and URLs before saving. |
| Catalog and directory | Keep the data model separate from view settings. Render the catalog through a shortcode or an Elementor widget. |
| Holding pages | Build editable company directories and reusable page shells so content owners can adjust the layout. |
| Interactive map | Separate province data from rendering and expose visual controls in the page editor. |
| Organization chart | Separate profile controls from layout and chart interactions. |
| Homepage | Compose navigation, sliders, market ticker and strategic-product widgets. A second homepage design was tested on staging. |

## PHP projects

| Project | A concrete problem I worked on |
| --- | --- |
| **Persian WooCommerce toolkit** | Keep a Jalali delivery date and time slot consistent from checkout to the saved order. Handle classic checkout and block field registration separately. |
| **Storefront and customer portal** | Connect editable product layouts to customer orders, favorites, coupons and installment options. |
| **Datak customer assistant** | Use cached service information and a bounded conversation history in a WordPress REST integration. Resume sessions and handle duplicate submissions. |
| **Campaign analytics** | Preserve historical visits when a campaign changes its tracked page. Export summaries and individual records to a workbook. |
| **Video feed integration** | Keep the last successful video listing available when the upstream feed is temporarily unavailable. |
| **Form and calendar extensions** | Maintain Persian date inputs across page-builder edits and apply submission limits on the server. |

## Full-stack applications

**Rasad · Django, React, TypeScript.** Analysts can trace a news event across publishers, refine keyword matching, investigate a rise or fall in coverage and export the selected evidence.

**RizHesab · Node.js, JavaScript.** A local personal ledger combines bank imports with manual entries. Monthly spending avoids double counting and supports drill-down to individual transactions.

**Operations and BI · Django, Streamlit, Pandas, SQL.** A support desk routes tickets between departments. A separate reporting application turns sales data into management views.

## How I ship

I test the workflow at both ends: what a person sees in the browser and what is actually saved. For example, a delivery date appearing in checkout is only half the check. I also verify that the order carries the chosen value. For production changes I work through staging, scoped releases and a recovery plan.

Client implementations and operational data remain private.
