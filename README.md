# Masoud Moeini · Engineering portfolio

[فارسی](README.fa.md)

I built the entire [Shasta corporate website](https://ssic.ir/), including its product catalog, company directory and interactive map. My current work is on a different kind of search: how much of a company's knowledge should an AI assistant read to answer one question?

**Day to day:** PHP, JavaScript, Python, SQL · WordPress, Django, React  
**Also worked with:** ASP.NET · Some hands-on experience with C

### AI and retrieval

**Internal RAG system** · I built the component that indexes company information as vectors and controls token use. I’m working on the retrieval step: selecting passages that answer the question while keeping the model input within budget. The index and company data are private.

**[Datak customer assistant](https://datak.ir/)** · In my WordPress REST implementation, the assistant draws on two sources: current service information and relevant excerpts from a reference file. I kept archived prices separate from current offers. The request takes at most six recent messages, up to 700 characters each, and reserves a separate limit of 700 tokens for the reply.

### Web applications

**[Datak game club](https://datak.ir/game_club/)** · I built a shared registration flow for multiple activities. A phone number entered with Persian digits is normalized before validation. If the form fails, the player can correct the field and retry without starting over.

**[Shasta catalog](https://github.com/masoud1369-commits/shasta-cms)** · Try renaming a company in [the PHP example](https://github.com/masoud1369-commits/shasta-cms/blob/HEAD/demo.php). Two product cards change because both refer to the company by ID. On the website, the directory, map and catalog are separate views editors can manage in Elementor.

## Interactive demos

Each case study includes a downloadable browser demo, a technical walkthrough and screenshots of the demo with fictional data.

- [Shasta CMS](https://github.com/masoud1369-commits/shasta-cms) · Edit one product and preview the company catalog.
- [Datak analytics](https://github.com/masoud1369-commits/datak-campaign-analytics) · Switch landing pages without losing visit history.
- [Rasad media monitor](https://github.com/masoud1369-commits/rasad-media-monitor) · Trace a weekly change back to individual headlines.
- [Fiber field operations](https://github.com/masoud1369-commits/fiber-field-operations) · Record repeat visits without double-counting buildings.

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
| **Registration and quiz platform** | Share configurable registration fields across activities, normalize Persian digits and preserve retryable validation errors. |
| **Video feed integration** | Keep the last successful video listing available when the upstream feed is temporarily unavailable. |
| **Form and calendar extensions** | Maintain Persian date inputs across page-builder edits and apply submission limits on the server. |

## Full-stack applications

**Rasad · Django, React, TypeScript.** Analysts can trace a news event across publishers, refine keyword matching, investigate a rise or fall in coverage and export the selected evidence.

**Fiber field operations · Python, JavaScript, MapLibre.** A building connects map geometry to visit history, follow-ups and orders. Managers edit territories and review daily activity. Representatives see the information relevant to their work.

**RizHesab · Node.js, JavaScript.** A local personal ledger combines bank imports with manual entries. Monthly spending avoids double counting and supports drill-down to individual transactions.

**Operations and BI · Django, Streamlit, Pandas, SQL.** A support desk routes tickets between departments. A separate reporting application turns sales data into management views.

**Interactive corporate sites · Three.js, WebGL.** I developed a series of TPICO design concepts exploring interactive navigation, company discovery and motion on the web.

## How I ship

I test the workflow at both ends: what a person sees in the browser and what is actually saved. For example, a delivery date appearing in checkout is only half the check. I also verify that the order carries the chosen value. For production changes I work through staging, scoped releases and a recovery plan.

Client implementations and operational data remain private.
