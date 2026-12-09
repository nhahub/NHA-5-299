# FLUXA — AI Commerce OS

**FLUXA** is an AI-powered operating platform for small and medium-sized online brands. It brings customer conversations, order handling, content planning, social publishing, comment management, customer retention, and growth analysis into one coordinated operating model.

> **AI proposes. Code verifies. Humans approve.**

The project was developed by **Team FLUXA** as part of the Digital Egypt Pioneers Initiative (DEPI), *AI Automation Workflow with n8n Professional*. **ALORA Jewellery** is the reference storefront used in the supplied implementation; FLUXA itself is designed as a reusable, brand-neutral platform.

The repository contains the n8n automation exports for **W1–W5**. **Growth Intelligence** is documented separately as an AI intelligence dashboard; it is not an n8n workflow and is not included in the supplied n8n exports.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Objectives and Design Principles](#objectives-and-design-principles)
- [Key Features](#key-features)
- [Implementation Status and Scope](#implementation-status-and-scope)
- [System Architecture](#system-architecture)
- [Architecture Diagrams](#architecture-diagrams)
- [Technology Stack](#technology-stack)
- [n8n Workflow Inventory](#n8n-workflow-inventory)
- [Detailed Workflow Documentation](#detailed-workflow-documentation)
  - [W1 — Chat Assistant](#w1--chat-assistant)
  - [W2 — Content Engine](#w2--content-engine)
  - [W3 — Publish Posts](#w3--publish-posts)
  - [W4 — Comment Manager](#w4--comment-manager)
  - [W5 — Remarketing](#w5--remarketing)
- [Workflow Dependencies and Execution Sequence](#workflow-dependencies-and-execution-sequence)
- [Growth Intelligence Dashboard](#growth-intelligence-dashboard)
- [Google Sheets Database Architecture](#google-sheets-database-architecture)
- [External Integrations and APIs](#external-integrations-and-apis)
- [Installation and Setup](#installation-and-setup)
- [n8n Workflow Import](#n8n-workflow-import)
- [Credentials and Configuration](#credentials-and-configuration)
- [Usage Guide](#usage-guide)
- [Testing and Quality Assurance](#testing-and-quality-assurance)
- [Screenshots and Visual Documentation](#screenshots-and-visual-documentation)
- [Limitations and Known Issues](#limitations-and-known-issues)
- [Future Improvements](#future-improvements)
- [Suggested Repository Structure](#suggested-repository-structure)
- [Contributors](#contributors)
- [License](#license)

---

## Project Overview

FLUXA addresses the operational fragmentation experienced by social-commerce brands. Instead of managing customer messages, orders, content, comments, retention campaigns, and performance analysis through disconnected manual processes, the platform provides a shared operating model built around brand data and controlled automation.

The project has two distinct layers:

| Layer | Responsibility | Supplied implementation evidence |
|---|---|---|
| **AI Automation Layer** | Executes customer support, order operations, content preparation, image generation, social publishing, comment handling, and remarketing. | Ten n8n JSON exports: W1, three W2 components, W3, four W4 components, and W5. |
| **AI Intelligence Layer** | Presents growth and advertising intelligence, with deterministic KPI calculations and AI-assisted interpretation. | The presentation and infographic identify a Growth Intelligence dashboard built with Gemini Live and Google Antigravity. No dashboard source code or integration specification was supplied. |

The automation MVP uses **n8n** for orchestration and **Google Sheets + Google Drive** as its principal business-data layer. Some W1 capabilities also use n8n Data Tables, PostgreSQL chat memory, and a Supabase vector store. The project documentation describes PostgreSQL/Supabase as a future production data-platform direction, not as a completed migration of the shared commerce database.

## Problem Statement

Small online brands commonly face four connected problems:

1. **Slow and inconsistent customer support:** messages arrive across several channels and depend on whoever is available to respond.
2. **Lost, incomplete, or duplicated orders:** details captured in conversations are not always transferred consistently into order records.
3. **Uncontrolled content operations:** ideas and posts are prepared manually, and publishing may happen without a clear approval sequence.
4. **Fragmented marketing insight:** advertising data is stored in files and is difficult to translate into evidence-based decisions.

Using AI without deterministic controls creates additional risks, including invented prices or policies, unconfirmed orders, unapproved posts, duplicate actions, and marketing messages sent without consent.

## Objectives and Design Principles

- Reduce repetitive operational work while retaining human control over sensitive decisions.
- Ground customer-facing facts in the brand's product, inventory, shipping, and policy records.
- Require explicit customer confirmation before an order is written.
- Separate content approval from creative approval before publishing.
- Route complaints and uncertain cases to a human rather than forcing an automated answer.
- Apply consent and suppression checks before retention email delivery.
- Keep the solution reusable across brands, with a documented path from a Sheets-based MVP to a more robust data platform.
- Support Egyptian Arabic, Franco-Arabic, English, EGP, and the Africa/Cairo timezone where configured in the supplied workflows.

### Operating principle

| Responsibility | AI | Deterministic code / workflow rules | Human |
|---|---|---|---|
| Customer conversations | Interpret language, classify intent, draft wording, recommend relevant catalog items. | Read verified product and policy data; validate order fields, stock, shipping, and totals. | Confirm the order; resolve complaints, returns, and uncertain cases. |
| Content | Draft hooks, captions, CTAs, and creative prompts. | Validate required fields, campaign references, product assignments, dates, and approval status. | Approve the content, then approve the generated creative. |
| Social comments | Classify the comment and draft a grounded response. | Apply confidence and routing rules; call the relevant Meta endpoint; record the result. | Review escalations and sensitive cases. |
| Retention | Personalise email subject and introductory wording. | Select eligible customers, verify consent and suppression conditions, select real products, and log attempts. | Configure campaigns and approve the operating policy and offers. |
| Growth analysis | Explain KPI patterns and possible causes. | Calculate metrics from source data. | Review recommendations and decide what action to take. |

## Key Features

- Multi-channel customer conversation handling through Telegram, Facebook Messenger, Instagram, and the n8n chat trigger used for the website chat surface.
- Product and policy answers grounded in Google Sheets data.
- Order quoting and validation, explicit customer confirmation, customer/order/item writes, stock reservation, and Telegram team notification.
- Event-based and daily content-draft generation using brand, campaign, product, special-date, and recent-content inputs.
- Image generation from approved creative prompts, with Google Drive storage and Instagram image sharing.
- Scheduled Facebook and Instagram publishing based on content status, approval, date, and existing post identifiers.
- Facebook and Instagram comment intake, structured intent classification, automatic-response routing, and a complaint/product-return handoff path.
- Consent-aware email remarketing with customer segmentation, cooldown checks, suppression rules, unsubscribe handling, and send logging.
- A separate Growth Intelligence dashboard concept for KPI analysis and plain-language interpretation.

## Implementation Status and Scope

The following labels are used throughout this README:

- **Verified in supplied export:** a corresponding node, connection, trigger, or configuration is present in the uploaded JSON.
- **Documented, not verified in supplied export:** the manual or presentation describes the capability, but the corresponding implementation was not supplied or could not be confirmed from the exports.
- **Future / proposed:** explicitly part of the roadmap or a target architecture rather than the current exported implementation.

| Capability | Evidence-based status |
|---|---|
| W1 customer chat and order-service logic | Present in the W1 export. The export combines multiple channel adapters, AI components, a Sheets-backed service tool, and an additional remarketing branch. |
| W2 draft creation | Two draft-generation exports are supplied: event/special-date planning and daily draft creation. Both use manual triggers in the exported files. |
| W2 image generation | Present in a separate scheduled export. Its schedule interval is incomplete and must be configured before activation. |
| W3 Facebook/Instagram publishing | Present in a separate scheduled export. Its schedule interval is incomplete and must be configured before activation. |
| W4 comment management | Four connected exports are supplied: receiver, classifier/router, human-review workflow, and public-response generator. |
| W5 remarketing | Present in a dedicated scheduled workflow with manual test trigger, Gmail delivery, logging, and unsubscribe handling. Test mode is enabled in the export. |
| Growth Intelligence | Described in the presentation and infographic as a separate dashboard using Gemini Live and Google Antigravity. Dashboard source code, dashboard screenshots, and a data-exchange specification were not supplied. |
| Shared Error Handler, AI Quality Lab, and Control Tower | Described in the manual, but no dedicated workflow exports or implementation assets for these components were supplied. |
| PostgreSQL/Supabase as the production commerce database | Future architecture. W1 uses PostgreSQL for chat memory and Supabase for vector retrieval, but the shared commerce records remain Sheets-based in the supplied implementation. |

The project manual and presentation describe six overall capabilities. This README documents only **five n8n automation workflows (W1–W5)**. Growth Intelligence is the separate intelligence dashboard, not an additional n8n workflow.

---

## System Architecture

The automation architecture is event-driven and orchestrated by n8n. Channel-specific triggers normalise incoming events and pass them into workflow logic. Business state is primarily exchanged through Google Sheets rows; media assets are stored in Google Drive. AI components are used for language and content tasks, while code and workflow conditions govern validations and external actions.

The supplied implementation does not establish a direct runtime connection between the Growth Intelligence dashboard and the n8n workflows. They are therefore represented as separate components below.

## Architecture Diagrams

### Overall platform architecture

```mermaid
flowchart TB
  subgraph Channels[Customer and operator channels]
    Website[Website chat surface]
    Telegram[Telegram]
    Messenger[Facebook Messenger]
    Instagram[Instagram]
    MetaComments[Facebook and Instagram comments]
  end

  subgraph Automation[AI Automation Layer - n8n]
    W1[W1 Chat Assistant]
    W2[W2 Content Engine<br/>drafts and creative generation]
    W3[W3 Publish Posts]
    W4[W4 Comment Manager<br/>receiver, classifier, review, response]
    W5[W5 Remarketing]
  end

  Sheets[(Google Sheets<br/>shared business records)]
  Drive[(Google Drive<br/>creative assets)]
  Meta[Meta Graph API]
  Gmail[Gmail]
  DataTable[(n8n Data Table<br/>message registry)]
  Memory[(PostgreSQL chat memory<br/>and Supabase vector store)]

  Website --> W1
  Telegram --> W1
  Messenger --> W1
  Instagram --> W1
  MetaComments --> W4
  W1 <--> Sheets
  W1 <--> DataTable
  W1 <--> Memory
  W2 <--> Sheets
  W2 --> Drive
  W3 <--> Sheets
  W3 --> Meta
  W4 <--> Sheets
  W4 <--> Meta
  W5 <--> Sheets
  W5 --> Gmail

  subgraph Intelligence[Separate AI Intelligence Layer]
    AdsFile[Ads CSV or XLSX input]
    KPI[Deterministic KPI calculations]
    Gemini[Gemini Live interpretation]
    Dashboard[Growth Intelligence dashboard<br/>built with Google Antigravity]
    AdsFile --> KPI --> Gemini --> Dashboard
  end
```

### Content creation and publishing lifecycle

```mermaid
flowchart TD
  A[W2.1 Create Drafts<br/>special-date plan] --> S[(Content_Calendar)]
  B[W2.3 Create Daily Drafts<br/>daily slots] --> S
  S --> C[Human reviews draft]
  C -->|status: Content Approved| D[W2.2 Generate Images<br/>scheduled scan]
  D --> E[Upload image to Google Drive]
  E --> F[Human reviews creative]
  F -->|status: Creative Approved| G[W3 Publish Posts<br/>scheduled scan]
  G --> H[Facebook or Instagram API]
  H --> I[Update Content_Calendar<br/>post ID and status]
  I --> S
  C -->|Rejected or not approved| S
  F -->|Not approved| S
```

### Comment-management relationships

```mermaid
flowchart TD
  A[Facebook / Instagram webhook] --> B[W4.1 Comment Receiver]
  B --> C[W4.2 Classifier and Router]
  C -->|Human review route| D[W4.3 Complaint and Product Return Review]
  C -->|Response generation route| E[W4.4 Public Comment AI Response Generator]
  E --> C
  C --> F[Meta public reply or private message]
  C --> G[(Comments_Log)]
  D --> H[(Handoff_Queue)]
  D --> I[Customer Contact Form]
  I --> H
```

### Remarketing data flow

```mermaid
flowchart TD
  A[Daily 11 AM or Manual Test] --> B[Read customer, order, product, inventory, bundle, handoff and log data]
  B --> C[Code-based segmentation and eligibility checks]
  C -->|Eligible| D[Gemini writes subject and introduction]
  D --> E[Code renders email using verified product and offer data]
  E --> F[Gmail send or test delivery]
  F --> G[(Remarketing_Log)]
  F --> H[Conversion matching within seven days]
  H --> G
  U[Unsubscribe webhook] --> V[Verify unsubscribe link]
  V --> W[Update Customers.unsubscribed]
```

---

## Technology Stack

| Area | Technology | Role in the supplied project |
|---|---|---|
| Workflow orchestration | **n8n** | Webhooks, schedule triggers, routing, code nodes, AI nodes, Google Sheets, Google Drive, Telegram, Gmail, and Execute Workflow calls. |
| LLM drafting and chat | **OpenAI** | W1 chat agent/model and W2 content-drafting model. |
| LLM classification and response | **Google Gemini** | W1 media/embedding-related components, W4 comment classification, W4.4 comment response generation, and W5 email copy. |
| Image generation | **Cloudflare Workers AI — FLUX.1 Schnell** | Generates image content from an approved `creative_prompt` in W2.2. |
| Business data | **Google Sheets API** | Products, inventory, customers, orders, content calendar, handoffs, comments, settings, and remarketing records. |
| Asset storage | **Google Drive** | Stores generated creative files and provides shared image access for Instagram publishing. |
| Messaging | **Telegram Bot API** | Chat channel and team notifications. |
| Social platforms | **Meta Graph API** | Facebook and Instagram comment operations and post publishing. |
| Email | **Gmail** | W5 retention email delivery. |
| Conversation memory | **PostgreSQL** | W1 Postgres Chat Memory node. This is not evidence of a PostgreSQL commerce-database migration. |
| Retrieval / embeddings | **Supabase Vector Store + Google Gemini embeddings** | W1 vector retrieval tool using a configured Supabase table. |
| Duplicate-message registry | **n8n Data Tables** | W1 Telegram message registry. |
| Growth dashboard | **Gemini Live + Google Antigravity** | Identified in project visuals as the technology used for the separate Growth Intelligence dashboard. Implementation details were not supplied. |
| Version control | **GitHub** | Repository target for workflow JSON, documentation, and supporting project assets. |

---

## n8n Workflow Inventory

The repository export set contains ten JSON files. The W2 and W4 components are split across multiple files rather than implemented as one exported workflow each.

| Project ID | Supplied export | n8n workflow name in JSON | Trigger / invocation | Main responsibility |
|---|---|---|---|---|
| W1 | [`W1 - Chat Assistant.json`](workflows/W1%20-%20Chat%20Assistant.json) | `Alora platforms v2` | Website chat trigger, Telegram trigger, Facebook/Instagram webhooks; also includes a service-workflow trigger and a separate 11 AM branch. | Customer conversation, product lookup, order service operations, channel responses. The export also contains an overlapping remarketing branch. |
| W2.1 | [`W2.1 - Create Drafts V5.json`](workflows/W2.1%20-%20Create%20Drafts%20V5.json) | `WF2 - Create Drafts copy 5` | Manual trigger | Creates content drafts from active special-date records, the active campaign, brand data, products, and recent calendar history. |
| W2.2 | [`W2.2 - Generate Images V5.json`](workflows/W2.2%20-%20Generate%20Images%20V5.json) | `WF3-A - Generate Images copy 5` | Schedule trigger; interval configuration is incomplete in the export. | Generates and stores images for content-approved image rows. |
| W2.3 | [`W2.3 - Create Daily Drafts V5.json`](workflows/W2.3%20-%20Create%20Daily%20Drafts%20V5.json) | `WF2 - Create Daily Drafts copy 5` | Manual trigger | Creates two daily content slots: Facebook text and Instagram image, with distinct active products. |
| W3 | [`W3 - Publish Posts V5.json`](workflows/W3%20-%20Publish%20Posts%20V5.json) | `WF3-B - Publish Posts copy 5` | Schedule trigger; interval configuration is incomplete in the export. | Publishes due, approved Facebook and Instagram posts and writes platform IDs/statuses back to the calendar. |
| W4.1 | [`W4.1 - Social Media Comment Receiver.json`](workflows/W4.1%20-%20Social%20Media%20Comment%20Receiver.json) | `W4.1 - Social Media Comment Receiver` | Facebook and Instagram webhooks | Verifies/acknowledges Meta webhook calls, normalises comment payloads, filters non-comment and page-authored events, then invokes W4.2. |
| W4.2 | [`W4.2 - Comment Classifier, Router & Social Media Responder.json`](workflows/W4.2%20-%20Comment%20Classifier%2C%20Router%20%26%20Social%20Media%20Responder.json) | `W4.2 - Comment Classifier, Router & Social Media Responder` | Execute Workflow trigger from W4.1 | Classifies comment intent and confidence, routes comments, calls human review or response generation, performs Meta actions, and updates the comment log. |
| W4.3 | [`W4.3 - Complaint & Product Return Human Review.json`](workflows/W4.3%20-%20Complaint%20%26%20Product%20Return%20Human%20Review.json) | `W4.3 - Complaint & Product Return Human Review` | Execute Workflow trigger and customer contact form trigger | Creates or updates human handoff records for complaints and returns. |
| W4.4 | [`W4.4 - Public Comment AI Response Generator.json`](workflows/W4.4%20-%20Public%20Comment%20AI%20Response%20Generator.json) | `W4.4 - Public Comment AI Response Generator` | Execute Workflow trigger from W4.2 | Generates structured public-reply and private-message content using product and policy tools. The parent workflow performs the Meta send/reply operations. |
| W5 | [`W5 - Alora Remarketing_v2.json`](workflows/W5%20-%20Alora%20Remarketing_v2.json) | `Alora Remarketing v2` | Daily 11 AM schedule and manual test trigger; separate unsubscribe webhook | Segments eligible customers, personalises and sends consented email, logs attempts, matches conversions, and processes unsubscribe requests. |

**Export metadata:** W4.1–W4.4 have `active: true` in their supplied JSON metadata. W1, W2.1–W2.3, W3, and W5 have `active: false`. This records the state represented in the exports only; it is not a live availability or health check. Review activation state after importing into your own n8n instance.

---

## Detailed Workflow Documentation

### W1 — Chat Assistant

**Export:** [`W1 - Chat Assistant.json`](workflows/W1%20-%20Chat%20Assistant.json)  
**Internal n8n name:** `Alora platforms v2`  
**Primary role:** customer support, product discovery, and guarded order operations.

#### Channels and input handling

The export contains multiple channel adapters:

- **Telegram:** a Telegram Trigger normalises message data, captures channel/user/message identifiers, and routes text, voice, and image input. Voice transcription and image analysis use Google Gemini nodes in the Telegram path.
- **Facebook Messenger and Instagram:** Meta webhooks acknowledge incoming events, filter/normalise payloads, and route text or media input to the shared response path. Additional OpenAI media-analysis/transcription nodes are present in the Meta-related branches.
- **Website chat:** an n8n Chat Trigger is configured as a public chat surface with an allowed origin in the export. A custom website front-end source was not supplied.

The channel paths converge on customer context lookup and an OpenAI-backed AI Agent. The agent is configured to respond in the customer's language, using natural Egyptian Arabic for Arabic conversations, and to keep answers concise.

#### AI tools and data access

The AI Agent is connected to:

- **Read Alora Sheets:** a read-only Google Sheets API tool that reads product, inventory, bundle, shipping-rate, policy, settings, and brand-profile ranges.
- **Alora Service:** a workflow tool used for order operations, tracking, change/cancel requests, and human handoff.
- **Supabase Vector Store:** a retrieval tool using Google Gemini embeddings and a configured Supabase vector table.
- **Postgres Chat Memory:** conversation memory with a configured context window.

A separate customer lookup reads the `Customers` tab and matches channel identity to add customer name, phone, governorate, address, and returning-customer context to the AI input.

#### Order lifecycle and deterministic service logic

The service logic supports the following operations:

1. **Quote / validation:** the agent first calls `create_order` with `confirmed=false`. Code validates customer name, Egyptian phone format, governorate, detailed address, SKU, variant, quantity, active product status, inventory, shipping rate, and any bundle rules. It computes item totals, shipping, and the final EGP amount.
2. **Customer confirmation:** the agent presents the order summary and asks the customer for a clear confirmation. The service does not write the order during the quote-only call.
3. **Order creation:** after explicit confirmation, the service creates or updates the customer, writes an `Orders` row and associated `Order_Items` rows, and increases reserved stock in `Inventory`. The created order is marked `Pending Confirmation`, and the team is notified through Telegram.
4. **Order tracking:** `track_order` returns recent order information when the customer can be matched by channel identity, or when an order ID is paired with the phone number associated with the order.
5. **Handoff / change / cancellation:** `handoff`, `cancel_request`, and `modify_request` create a handoff record and notify the team. These actions do not themselves complete a cancellation or modification.

The agent is instructed not to claim an order was saved unless the service returns `ok=true` and to state that the team will follow up on cancellation or modification requests.

#### Duplicate handling and notifications

The Telegram path has a validation step and an n8n Data Table registry keyed by an `idempotency_key` derived from the Telegram update. This protects that message path from replayed Telegram updates. The order service also checks for a recent matching customer/items summary before writing a new order.

The supplied code does **not** persist or check a dedicated order `idempotency_key` in the Orders write. The manual's stronger statement about universal idempotency should therefore not be assumed for every channel or concurrent order request.

#### Sheets and other data stores

W1 reads and writes the following commerce tabs through the Google Sheets API: `Products`, `Inventory`, `Bundles`, `Shipping_Rates`, `Settings`, `Customers`, `Orders`, `Order_Items`, and `Handoff_Queue`. The AI's read-only sheet tool also reads `Policies_FAQ` and `Brand_Profile`. The Telegram duplicate registry is an n8n Data Table, not a Google Sheets tab.

#### Important export boundary

The W1 file contains **103 nodes** and includes a second Daily 11 AM email-remarketing/unsubscribe branch with functionality that overlaps the dedicated W5 export. Treat W5 as the separately documented remarketing workflow and review/disable the overlapping W1 branch before enabling both exports. The W1 file's internal name is broader than “Chat Assistant”; it is not a clean chat-only export.

---

### W2 — Content Engine

W2 is represented by three exports. These are not directly linked by Execute Workflow calls in the supplied files. They exchange work primarily through `Content_Calendar` status fields and stored creative URLs.

#### W2.1 — Create Drafts

**Export:** [`W2.1 - Create Drafts V5.json`](workflows/W2.1%20-%20Create%20Drafts%20V5.json)  
**Trigger:** manual.

Execution sequence:

1. Read `Brand_Profile`, `Campaigns`, `Products`, `Special_Dates`, and `Content_Calendar`.
2. Select active special-date events and the brand's configured active campaign.
3. Validate event IDs/names, publish dates, configured platform/format combinations, and any assigned product SKU against active products.
4. Include recent content history (the latest 12 calendar rows) as planning context.
5. Use an OpenAI chat model and structured output parser to draft the hook, caption, CTA, pillar, and—where the format is Image—a creative prompt.
6. Validate the generated caption, required scheduling fields, campaign ID, assigned SKU consistency, and image prompt.
7. Append the resulting rows to `Content_Calendar` with status `Draft`.

The model prompt directs the copy toward light Egyptian Arabic by default and limits factual product/campaign claims to the supplied data. The code validates that the returned product SKU matches the event's assigned SKU.

#### W2.2 — Generate Images

**Export:** [`W2.2 - Generate Images V5.json`](workflows/W2.2%20-%20Generate%20Images%20V5.json)  
**Internal n8n name:** `WF3-A - Generate Images copy 5`  
**Trigger:** schedule trigger; the exported rule specifies a seconds-based interval without an explicit interval value.

Execution sequence:

1. Read rows from `Content_Calendar`.
2. Keep only rows with `format = Image`, `status = Content Approved`, a non-empty `content_approved_by`, a non-empty `creative_prompt`, and no existing `image_drive_url`.
3. Send the creative prompt to Cloudflare Workers AI using the FLUX.1 Schnell image model.
4. Convert the returned image payload into a JPEG file and upload it to Google Drive.
5. For Instagram rows, share the Drive file and capture a public image URL.
6. Update the content row with the Drive URL and, where applicable, the public URL needed by the publisher.

This workflow implements the first approval gate: image generation does not proceed until the content row is marked `Content Approved`. A human must still review the generated image and set the creative approval state before W3 can publish it.

#### W2.3 — Create Daily Drafts

**Export:** [`W2.3 - Create Daily Drafts V5.json`](workflows/W2.3%20-%20Create%20Daily%20Drafts%20V5.json)  
**Trigger:** manual.

This export creates two daily content slots using the Africa/Cairo date:

- Facebook / Text — daily product spotlight.
- Instagram / Image — styling tip featuring the assigned product.

It reads `Brand_Profile`, `Campaigns`, `Products`, and `Content_Calendar`, verifies that Facebook and Instagram are allowed brand platforms and that an active campaign exists, and avoids creating slots whose daily content IDs already exist. It rotates through active product SKUs and assigns distinct products to the two missing slots. Recent calendar history is supplied to the drafting model.

An OpenAI chat model and structured output parser generate the copy. Code checks that the returned SKU matches the assigned SKU and that Image posts include a creative prompt. The workflow appends the resulting records to `Content_Calendar` as `Draft` rows.

#### W2 notes

- W2.1 and W2.3 are manually triggered in the supplied exports; they are not shown as automatically scheduled.
- The draft planners check that assigned products are active, but the supplied planning code does not read the `Inventory` tab to validate stock availability before drafting.
- In both draft exports, the `Campaigns` reader points to a different spreadsheet document reference from the other brand/calendar data readers. Confirm whether this is intentional and configure it consistently.
- The W2.2 schedule trigger must be given an explicit interval before it is relied upon.

---

### W3 — Publish Posts

**Export:** [`W3 - Publish Posts V5.json`](workflows/W3%20-%20Publish%20Posts%20V5.json)  
**Internal n8n name:** `WF3-B - Publish Posts copy 5`  
**Trigger:** schedule trigger; the exported rule specifies a seconds-based interval without an explicit interval value.

W3 reads `Content_Calendar` and filters for rows whose `publish_date` equals the current Africa/Cairo date, whose caption is populated, and which do not already contain the relevant media or platform post identifiers.

The publisher accepts these combinations:

| Platform | Format | Required state in export | Publishing path |
|---|---|---|---|
| Facebook | Text | `Content Approved` | Facebook Graph API feed endpoint. |
| Facebook | Image | `Creative Approved` and `image_drive_url` present | Download image from Google Drive, then publish through the Facebook photo endpoint. |
| Instagram | Image | `Creative Approved` and `image_public_url` present | Create an Instagram media container, then call the media-publish endpoint. |

After successful publishing, the workflow updates `Content_Calendar` with the platform identifiers/status data and loops to the next row. Existing post IDs are part of the readiness filter to prevent normal reruns from republishing the same row.

**Important:** the JSON contains a `Check Instagram Container` HTTP node, but it is not connected to the main execution path. Do not assume container-status polling is active. The schedule interval is also incomplete and must be configured before activation. The exported publishing nodes do not show a dedicated error branch that records every Meta API failure to a central `Errors_Log` table.

---

### W4 — Comment Manager

W4 consists of four workflows linked by Execute Workflow calls. The receiver normalises platform events, the classifier decides the route, and the child workflows either prepare a human handoff or generate response content.

#### W4.1 — Social Media Comment Receiver

**Export:** [`W4.1 - Social Media Comment Receiver.json`](workflows/W4.1%20-%20Social%20Media%20Comment%20Receiver.json)

- Receives Facebook and Instagram webhook events.
- Handles Meta webhook verification using query parameters and a configured verification token.
- Acknowledges POST events, then maps the platform payload into a shared structure containing platform, account ID, user ID, username, comment ID, comment text, post ID, parent ID, event type, action, and timestamp.
- Filters for newly added comment events and excludes comments authored by the page/account itself.
- Invokes W4.2 through an Execute Workflow node.

The supplied receiver includes a literal webhook verification token in its node configuration. Replace it with a secure deployment-specific value and register the correct production webhook callback URLs in Meta.

#### W4.2 — Comment Classifier, Router & Social Media Responder

**Export:** [`W4.2 - Comment Classifier, Router & Social Media Responder.json`](workflows/W4.2%20-%20Comment%20Classifier%2C%20Router%20%26%20Social%20Media%20Responder.json)

**Input:** normalised comment event from W4.1.  
**AI:** Gemini chat model with a structured output parser.

The classifier returns:

- Primary intent: `price_question`, `product_question`, `policy_question`, `buying_intent`, `praise`, `complaint`, `spam`, or `other`.
- Secondary intents, sentiment, product SKU, confidence score, escalation flag, and escalation reason.

Routing logic in the export uses a confidence threshold of **0.7**:

- Complaint, secondary complaint, `other`, low confidence, or an explicit escalation flag is marked for human review and invokes W4.3.
- Non-spam comments with confidence at or above the threshold are eligible for the automatic-response path and invoke W4.4.
- High-confidence spam is routed to the spam path, which can delete the Facebook or Instagram comment.
- After response generation, W4.2 performs the relevant Meta public-comment/private-message operation and appends or updates the comment log.

**Routing issue to fix:** the current `has_safe_auto_intent` expression is true for every non-spam intent with confidence at least 0.7; it does not exclude complaints, `other`, or records with `escalate = true`. The Switch is configured with `allMatchingOutputs = true`. Consequently, a high-confidence complaint or another flagged case can match both the human-review and automatic-response routes. Tighten the safe-auto predicate so that human/escalated categories cannot also be sent to W4.4.

The supplied W4.1/W4.2 chain does not show a read-before-write duplicate-comment check. The manual describes duplicate comment suppression, but the uploaded JSON does not establish that replayed comment IDs are ignored before classification/reply. Add and test this guard before relying on at-most-once replies.

#### W4.3 — Complaint & Product Return Human Review

**Export:** [`W4.3 - Complaint & Product Return Human Review.json`](workflows/W4.3%20-%20Complaint%20%26%20Product%20Return%20Human%20Review.json)

This workflow is invoked by W4.2 for human-review cases and also exposes a Customer Contact Form trigger. The form collects:

- Customer name, email, and phone.
- Inquiry type: Product Return, Complaint, or Other.
- Optional order ID and product SKU.
- A required inquiry description.
- Hidden handoff/comment identifiers and an initial status.

The workflow creates a handoff record in `Handoff_Queue` and can update the record after the customer submits the contact form. It prepares a bilingual private-message link so the customer can complete the form. The workflow is a handoff and data-collection path; it does not itself approve a refund or complete a product return.

#### W4.4 — Public Comment AI Response Generator

**Export:** [`W4.4 - Public Comment AI Response Generator.json`](workflows/W4.4%20-%20Public%20Comment%20AI%20Response%20Generator.json)

This child workflow is responsible for **response generation only**. Its system prompt explicitly reserves public publishing, private messaging, customer registration, and database mutations to the parent workflow or other deterministic nodes.

- Looks up post/product context using `Content_Calendar` and `Products` references.
- Provides Google Sheets tools for `Products` and `Policies_FAQ` to the Gemini-powered comment agent.
- Uses structured output with `comment_id`, `public_reply_text`, `private_message_text`, `requires_private_message`, and a response status.
- Contains a buying-intent branch that can create a customer record in `Customers` when needed.
- Returns response content to W4.2, which handles the external Meta response operations.

The system prompt instructs the agent to respond in the customer's language/dialect when it can be identified reliably, to keep public replies concise, and to use verified product and policy facts rather than inventing prices, availability, shipping rules, or return conditions.

---

### W5 — Remarketing

**Export:** [`W5 - Alora Remarketing_v2.json`](workflows/W5%20-%20Alora%20Remarketing_v2.json)  
**Internal n8n name:** `Alora Remarketing v2`  
**Triggers:** daily at 11:00, manual test, and an unsubscribe webhook. The workflow timezone is set to `Africa/Cairo`.

#### Execution sequence

1. Read `Customers`, `Orders`, `Order_Items`, `Products`, `Inventory`, `Bundles`, `Remarketing_Log`, `Handoff_Queue`, and `Settings` through the Google Sheets API.
2. Use code to identify active, in-stock products and valid bundles.
3. Filter customers using email validity/duplication, `opt_in_email`, `unsubscribed`, unresolved handoffs, orders still in progress, weekly send limits, and segment-specific cooldowns.
4. Assign customer segments such as Welcome, Inactive, VIP, Post-Purchase, Repeat, or First-Time based on customer/order history and configured thresholds.
5. Select relevant products the customer has not already purchased, then choose an eligible bundle or configured free-shipping offer.
6. Use Gemini to draft only the subject and introductory copy. Product names, prices, links, bundles, and offer details are rendered from the sheet-backed data by code.
7. Send through Gmail, or route to the configured test email while test mode is enabled.
8. Log sent/failed attempts in `Remarketing_Log` and match sent emails to eligible orders created within seven days.

The workflow includes a `daily_limit` setting and limits the test-mode run to a small sample. The exported configuration has **`test_mode = true`** and a placeholder test-email value; configure the test destination before executing a test send. Do not switch to live delivery until consent fields, suppression rules, Gmail credentials, the unsubscribe endpoint, and the store links have been validated.

#### Unsubscribe handling

The `alora-unsubscribe` webhook receives a customer identifier and signed token, verifies them, updates `Customers.unsubscribed`, and returns a confirmation or invalid-link response. The supplied token-generation code uses a short, non-cryptographic 32-bit hash construction with a hard-coded secret. Replace this with a cryptographically sound keyed signature and a securely stored secret before production use.

---

## Workflow Dependencies and Execution Sequence

### Explicit workflow calls

| Caller | Target | Purpose |
|---|---|---|
| W4.1 | W4.2 | Pass the normalised Facebook/Instagram comment event. |
| W4.2 | W4.3 | Start complaint/product-return human review. |
| W4.2 | W4.4 | Generate public-reply and/or private-message content. |
| W1 AI Agent | W1 service tool | Invoke the order/tracking/handoff service logic through the workflow-tool node and service trigger contained in the W1 export. |

### Shared-data dependencies

W2.1, W2.2, W2.3, and W3 are coordinated primarily through `Content_Calendar` status and URL fields; the supplied exports do not connect them with direct Execute Workflow calls. W1, W4, and W5 exchange business state through the shared Sheets store and their own workflow-specific records.

### Typical operating sequence

1. Configure the brand, products, stock, policies, shipping rates, campaigns, and settings in the data store.
2. Receive customer conversations through W1 and comments through W4.1.
3. Use W2.1 for event/special-date planning or W2.3 for the daily content slots.
4. Review and approve draft rows in `Content_Calendar`.
5. Let W2.2 generate images only after content approval; review the creative and update the creative approval state.
6. Let W3 publish rows when their date is due and their platform/format/status requirements are satisfied.
7. Run W5 for consent-eligible customer retention, initially in test mode.
8. Use Growth Intelligence separately for advertising/growth analysis; the supplied materials do not define an automated data handoff from n8n to that dashboard.

---

## Growth Intelligence Dashboard

Growth Intelligence is the **AI Intelligence Layer**, separate from the n8n automation workflows. The supplied infographic and presentation identify it as a dashboard built using **Gemini Live** and **Google Antigravity**.

The project documentation describes the intended intelligence capability as:

- Importing advertising data from CSV/XLSX exports.
- Calculating metrics deterministically in code, including CTR, CPC, CPA, ROAS, frequency, and funnel rates.
- Handling zero denominators and missing values without producing invalid values such as Infinity or NaN.
- Asking AI to explain KPI combinations as a *probable cause*, with supporting evidence and a suggested next test.
- Keeping budget changes and campaign decisions under human control.

### Evidence boundary

No Growth Intelligence source code, dashboard export, dashboard screenshots, ads-data workbook, or integration specification was included in the supplied files. The presentation and infographic support the dashboard's role and technology labels, while the manual provides the intended KPI-analysis behaviour. This README therefore does **not** claim a specific runtime architecture, API, database connection, or automatic data exchange between Growth Intelligence and the n8n layer.

---

## Google Sheets Database Architecture

Google Sheets is the MVP's shared commerce/business-data store. The manual models the data relationally, using immutable IDs for joins, and describes a future migration to PostgreSQL/Supabase. W1 additionally uses n8n Data Tables for its Telegram message registry, PostgreSQL for chat memory, and Supabase for vector retrieval.

### Main tabs described by the manual and referenced by the exports

| Tab / logical table | Main purpose | Observed use |
|---|---|---|
| `Brand_Profile` | Brand name, identity, tone, audience, platforms, timezone, and active campaign settings. | W1 read tool; W2.1 and W2.3 draft planners. |
| `Products` | Product SKU, name, category, price, product details, URLs, and active status. | W1, W2, W4.4, and W5. |
| `Inventory` | Available and reserved stock by SKU/variant. | W1 and W5. |
| `Bundles` | Active product bundles, included SKUs, price, and validity. | W1 and W5. |
| `Shipping_Rates` | Active governorate/shipping options and fees. | W1. |
| `Policies_FAQ` | Approved customer-facing policy and FAQ content. | W1 and W4.4. |
| `Settings` | Runtime thresholds and brand/operator configuration. | W1 and W5. |
| `Customers` | Customer identity, channel identity, contact fields, segments, email opt-in, unsubscribe state, and activity. | W1, W4.4, and W5. |
| `Orders` | Order header, customer, items summary, status, totals, address, payment method, and timestamps. | W1 and W5. |
| `Order_Items` | Order line items, SKU, variant, quantity, and price. | W1 and W5. |
| `Handoff_Queue` | Complaint, return, cancellation, modification, and other human-review records. | W1, W4.3, and W5 suppression logic. |
| `Campaigns` | Campaign objective, dates, offer, focus products, and active status. | W2.1, W2.3, and W5-related campaign data references. |
| `Special_Dates` | Seasonal/event prompts and assigned content slots. | W2.1. |
| `Content_Calendar` | Draft text, assigned platform/product, dates, approval states, creative URLs, published IDs, and errors. | W2.1, W2.2, W2.3, W3, W4.4 context lookup. |
| `Comments_Log` | Comment classification, reply, status, and escalation information. | W4.2 uses a sheet identifier mapped to this tab in the manual's data model. |
| `Remarketing_Log` | Email attempts, segment/offer, status, send time, and conversion association. | W5. |

### Additional logical tables in the manual

The manual also describes `Conversations_Log`, `Ads_Data`, `Growth_Insights`, and `Errors_Log`, plus consent fields modelled as part of customer records. These tables are part of the documented logical data model, but the supplied n8n JSON does not establish that every one is created or actively read/written as a standalone tab. In particular, no supplied workflow writes to a central `Errors_Log` tab.

### Data integrity notes

- W1 calculates available stock as `qty_available - qty_reserved` and reserves stock when a confirmed order is written.
- W1's service uses `Orders`, `Order_Items`, and `Inventory` updates to record a confirmed order.
- W5 checks opt-in and unsubscribe state and applies frequency/cooldown and open-handoff/in-progress-order exclusions before email selection.
- W2/W3 use status fields in `Content_Calendar` as the approval and publication state machine.
- Google Sheets does not provide database transactions or the relational constraints expected from a production OLTP store. Multi-step writes and concurrent events require additional protection before a production rollout.

**Workbook note:** an Excel/Google Sheets database template was not included in the supplied upload set. The table purposes above come from the manual's logical schema and the tabs/ranges named in the JSON exports; exact workbook headers, validation rules, and sample rows must be checked against the actual workbook before deployment.

---

## External Integrations and APIs

| Integration | Where used | Purpose / configuration dependency |
|---|---|---|
| Google Sheets API | W1, W2, W4, W5 | Read/write the shared brand, commerce, content, comment, handoff, and remarketing records. Requires OAuth access to the correct spreadsheet. |
| Google Drive API | W2.2, W3, W1 media paths | Store generated creative files and retrieve/share image assets. |
| Telegram Bot API | W1 | Receive customer messages, send responses, and notify the team. |
| Meta Graph API | W1, W3, W4 | Messenger/Instagram messaging, comment replies/deletion, and Facebook/Instagram publishing. Requires a correctly configured Meta app, page/account permissions, tokens, and webhook subscription. |
| OpenAI API | W1, W2.1, W2.3 | Chat agent/model and content drafting. |
| Google Gemini API | W1, W4.2, W4.4, W5 | Media/embedding-related operations, comment classification, comment response generation, and email copy personalisation. |
| Cloudflare Workers AI | W2.2 | Generates images from approved creative prompts. Requires a Cloudflare account and API authentication. |
| PostgreSQL | W1 | Chat conversation memory. |
| Supabase | W1 | Vector store used by the chat agent. |
| Gmail | W5 | Sends remarketing emails and requires Gmail OAuth access. |
| Google Antigravity / Gemini Live | Growth Intelligence | Identified by the supplied presentation/infographic as dashboard development and AI interaction technologies; no API-level integration details were supplied. |

The manual notes that Meta access is permission-dependent and may require app review. WhatsApp Business, live Meta Ads API ingestion, and GA4 ingestion are described as future or out-of-scope integrations, not current verified integrations.

---

## Installation and Setup

The supplied documentation does not specify a single n8n version, hosting image, or reproducible deployment script. Use an n8n installation that supports the node types and node versions present in the exports, and validate the imported flows in a non-production instance first.

### Prerequisites

- An n8n instance with public HTTPS access for inbound webhooks.
- Google account access to the intended Sheets workbook and Drive storage.
- Telegram bot and n8n Telegram credentials for W1.
- Meta developer app, Facebook Page, Instagram professional account, required permissions, and webhook configuration for W1/W3/W4.
- OpenAI and Google Gemini API access for the nodes that use those models.
- Cloudflare Workers AI access for W2.2 image generation.
- Gmail OAuth access for W5.
- PostgreSQL and Supabase credentials/resources for the W1 chat-memory and vector-store nodes.
- The shared Google Sheets workbook with the required tabs and compatible headers.

### Preparation checklist

1. Create or identify the Google Sheets workbook and Google Drive destination folder.
2. Create the tabs listed in [Google Sheets Database Architecture](#google-sheets-database-architecture) and verify the column names expected by the workflow code.
3. Populate a test brand profile, active campaign, products, inventory, shipping rates, policies, settings, and synthetic customers/orders.
4. Create the n8n credentials required by the exports. Do not paste API keys or access tokens into node parameters.
5. Create/configure the W1 PostgreSQL chat-memory and Supabase vector resources if those W1 features are to be used.
6. Configure Meta webhook callback URLs and verification values using the production webhook URLs generated by your n8n instance.
7. Resolve the spreadsheet-document reference discrepancy for the `Campaigns` reader nodes in W2.1 and W2.3.
8. Review the duplicate remarketing branch inside W1 before importing/enabling the dedicated W5 workflow.
9. Configure the W2.2 and W3 schedule intervals explicitly; the supplied exports do not contain a complete interval value.
10. Keep all external-send workflows in a test environment until the end-to-end checks have passed.

---

## n8n Workflow Import

1. Open your n8n instance and use the workflow import option to import each JSON file from the repository's `workflows/` directory.
2. Import all related W4 workflows, then open the Execute Workflow nodes and reselect the corresponding imported targets if n8n does not resolve their exported IDs automatically:
   - W4.1 → W4.2
   - W4.2 → W4.3
   - W4.2 → W4.4
3. Open W1's `Alora Service` workflow-tool node and verify that its workflow reference points to the intended W1 service trigger in the imported workflow.
4. Reassign every Google Sheets, Google Drive, Telegram, Gmail, Meta/HTTP, OpenAI, Gemini, PostgreSQL, and Supabase credential to credentials in your n8n instance.
5. Replace all spreadsheet, sheet, folder, page, Instagram account, webhook, and store URL references with your own resources. Do not reuse the reference brand's live identifiers.
6. Verify the W4 exports' active state after import. Their source JSON has `active: true`; deactivate webhooks until their callback paths and credentials have been checked.
7. Correct the W2.2 and W3 schedule trigger interval settings before enabling them.
8. Review the W4.2 routing predicate, W4 duplicate handling, and W5 unsubscribe-token implementation before enabling automatic customer-facing actions.
9. Run the workflows manually with synthetic test records and confirm all data writes and external API actions before enabling schedules or production webhooks.

Import order is not a substitute for checking Execute Workflow references: verify the actual target selected in each node after the import is complete.

---

## Credentials and Configuration

Create credentials in n8n's credential store and assign them to the appropriate nodes. The exports reference or require the following credential families:

| Credential family | Used by |
|---|---|
| Google Sheets OAuth2 | Google Sheets nodes and Google Sheets API HTTP requests. |
| Google Drive OAuth2 | Image upload, file download, and image sharing. |
| Telegram API | Telegram trigger, response, and team notification nodes. |
| OpenAI API | W1 AI Agent/model and W2 drafting models. |
| Google Gemini API | Gemini model, embeddings, transcription, and analysis nodes. |
| HTTP Header Auth / Meta API token | Cloudflare image-generation request and Meta Graph API requests, as configured by each node. |
| PostgreSQL | W1 Postgres Chat Memory. |
| Supabase API | W1 Supabase Vector Store. |
| Gmail OAuth2 | W5 email delivery. |

### Values that must be configured

- Google Sheets spreadsheet IDs and sheet references.
- Google Drive folder and sharing settings for creative files.
- Telegram bot credentials and operator chat destination.
- Meta webhook callback URLs, verification token, page/account IDs, and permissions.
- Cloudflare account/API authentication for image generation.
- W5 store URL, n8n webhook base URL, test destination, daily limit, and secure unsubscribe-signing secret.
- W5 consent fields, suppression rules, and campaign/product offer data.
- Africa/Cairo timezone where intended by the workflow.

**Security warning:** the supplied W1 and W5 exports contain hard-coded credential-like values, and W4.1 contains a literal webhook verification token. These values are intentionally not reproduced here. Before placing exports in a public repository, remove the literals, rotate/revoke any exposed tokens or secrets, and re-export clean workflows. Also remove personal test addresses, temporary tunnel URLs, and reference account identifiers. Store secrets only in n8n credentials or an approved secrets-management mechanism.

---

## Usage Guide

### Customer chat and orders (W1)

1. Send a text, voice, or image message through a configured supported channel.
2. The assistant uses customer context and reads current product/policy data before giving factual answers.
3. For an order, provide item/variant/quantity and the required customer/shipping details.
4. Review the exact item, shipping, and total summary returned by the service.
5. Confirm clearly in the conversation. The order write happens only after confirmation.
6. For an existing order, request its status. For a complaint, return, cancellation, or modification, the assistant creates a human follow-up request rather than claiming the issue is already resolved.

### Draft content and publishing (W2/W3)

1. Maintain `Brand_Profile`, `Campaigns`, `Products`, `Special_Dates`, and `Content_Calendar` records.
2. Run W2.1 for special-date planning or W2.3 for the two daily slots.
3. Review the generated `Draft` rows and update the content approval fields through the agreed human review process.
4. W2.2 scans for content-approved Image rows and generates the creative.
5. Review the generated asset, then update the row to the creative-approved state with the required approver information.
6. W3 selects rows due on the current Africa/Cairo date and publishes supported Facebook/Instagram format combinations.
7. Verify platform IDs and status fields in `Content_Calendar` after publishing.

The approval process in the supplied exports is driven by sheet fields/status values. A standalone approval-console application was not supplied.

### Public comments (W4)

1. Configure the Meta webhook subscriptions and make W4.1 reachable over HTTPS.
2. W4.1 acknowledges and normalises supported comment events.
3. W4.2 classifies the comment and routes it to a human-review path or response-generation path.
4. W4.3 collects additional customer information for handoff cases.
5. W4.4 generates grounded reply content; W4.2 carries out the corresponding Meta reply/message action.
6. Review `Comments_Log` and `Handoff_Queue` for the resulting record.

Do not enable the automatic route until the W4.2 overlapping-route condition and duplicate-comment protection have been corrected and tested.

### Remarketing (W5)

1. Verify email opt-in/unsubscribe data, customer/order status, campaign offers, and product links.
2. Configure a valid test destination and leave `test_mode` enabled.
3. Run the manual test trigger and inspect the generated email and `Remarketing_Log` entry.
4. Validate the unsubscribe link and confirm that the customer record is updated.
5. Enable live sending only after all consent, cooldown, suppression, signing, and delivery checks have been completed.

### Growth Intelligence

Use the separate dashboard deliverable and its own setup documentation. Those materials were not included in this source set, so dashboard-specific navigation and operating instructions are not documented here.

---

## Testing and Quality Assurance

The project manual describes a three-level QA approach:

1. Code-level checks for validators and KPI calculations.
2. Integration scenarios for each workflow.
3. Repeatable AI Quality Lab scenarios producing pass/fail evidence.

The manual lists scenarios covering Egyptian Arabic/Franco-Arabic questions, order confirmation, duplicate requests, prompt injection, content validation, publishing approval gates, comment escalation, remarketing consent, cooldowns, KPI reconciliation, and simulated external failures.

However, no standalone Quality Lab workflow, labeled test dataset, exported test results, or screenshot evidence pack was included with the uploads. The manual's test section also contains inconsistent status wording: it says the status column is intentionally “Not run” while the individual rows are marked “Done”; a later note says the team ran the workflows end-to-end but that per-case evidence still needs to be attached. Treat these as project-reported test claims, not independently verified results from this README review.

Before release, test at least:

- No order is written before explicit confirmation.
- Invalid phone, address, variant, stock, shipping, and bundle cases are rejected safely.
- Telegram message replays do not create duplicate processing effects.
- Meta and website message paths have their own replay/deduplication tests.
- Content cannot be published without both approval stages.
- A generated/published post is not repeated on a normal schedule rerun.
- Complaints, `other`, low-confidence, and explicitly escalated comments cannot enter the automatic-response path.
- Replayed comments do not generate duplicate public replies.
- Unconsented, unsubscribed, suppressed, in-progress-order, and open-handoff customers are excluded from email delivery.
- The unsubscribe link cannot be forged or reused to update another customer's record.
- Growth Intelligence KPI outputs reconcile with a manual calculation of the same ads-data sample.

---

## Screenshots and Visual Documentation

The supplied visual references are available as PDFs:

- [Project infographic](docs/FLUXA%20Project%20Infograph.pdf) — overview, six capabilities, system architecture, AI components, technology stack, project timeline, outcomes, and future direction.
- [Project presentation](docs/FLUXA%20Project%20Presentration.pdf) — problem statement, solution, workflow overview, AI/rules distinction, trust gates, delivery timeline, and technology stack.
- [Project documentation manual](docs/FLUXA%20Project_Documentation%20Manual.pdf) — requirements, use cases, architecture, data model, workflow logic, implementation guidance, test plan, and roadmap.

No separate screenshot image files were supplied. Add current n8n workflow canvases, approval-state examples, representative chat/comment journeys, and Growth Intelligence dashboard captures under `assets/screenshots/` when available. Do not publish screenshots containing customer data, tokens, webhook secrets, or private account identifiers.

---

## Limitations and Known Issues

The following items were identified by comparing the project manual with the supplied exports. Resolve them before treating the repository as a deployable production package.

| Priority | Finding | Impact / recommended action |
|---|---|---|
| Critical | W1 and W5 exports contain overlapping remarketing and unsubscribe branches. | Review the W1 branch and ensure the same campaign is not activated twice alongside W5. Use the dedicated W5 export as the separately managed remarketing workflow. |
| Critical | Hard-coded access-token/secret-like values and a webhook verification token are present in the exports. | Remove them from version control and rotate/revoke exposed values before publishing the repository. |
| Critical | W4.2's safe-auto predicate can overlap with the human-review predicate, and the Switch allows all matching outputs. | Exclude complaints, `other`, and escalated cases from automatic response; add routing tests. |
| High | W4 does not show a duplicate-comment lookup before classification/reply. | Add a persistent platform + comment ID replay guard and test duplicate webhook delivery. |
| High | W1's message-registry guard is connected to the Telegram path, not all visible channel paths. | Add and test equivalent deduplication/validation for Messenger, Instagram, and website events. |
| High | W1 order service does not store/check a dedicated order idempotency key, despite the manual describing one. | Replace the time-window duplicate heuristic with a deterministic, persisted idempotency key and concurrency-safe write strategy. |
| High | W2.2 and W3 schedule triggers contain a seconds unit but no explicit interval value. | Configure the intended schedule explicitly before activation. |
| High | W1, W4, W2, and W5 include external URLs, account references, or spreadsheet IDs that are environment-specific. | Remap every endpoint/resource reference to the target brand and instance. |
| High | W2.1 and W2.3 read `Campaigns` from a different spreadsheet document reference than their other shared data reads. | Confirm whether this is deliberate; otherwise point the campaign nodes to the correct shared workbook. |
| High | W5 unsubscribe signing uses a short non-cryptographic hash with a hard-coded secret. | Replace with a secure keyed signature and secret storage before live email delivery. |
| Medium | W1's 103-node export includes extra and overlapping branches; its internal name is `Alora platforms v2`. | Review the canvas after import and document/disable legacy or duplicated paths that are not part of the intended W1 runtime. |
| Medium | W3's `Check Instagram Container` node is disconnected from the main execution path. | Either wire in the intended status check or remove the unused node and document the actual publish behaviour. |
| Medium | Meta Graph API version strings differ between W1 and the W3/W4 exports. | Validate endpoint versions and permissions against the Meta app used for deployment. |
| Medium | No separate `SW_Error_Handler` export or central `Errors_Log` write path is present in the supplied JSON set. | Implement and test centralised failure logging/alerting if required by the operating design. |
| Medium | The manual describes `SW_Chat_Core`, `SW_Error_Handler`, `TOOL_order_create`, an AI Quality Lab, and an operations Control Tower, but these are not supplied as separate implementation assets. | Treat them as documented design components unless their source/export is added and verified. |
| Medium | No database template workbook or Growth Intelligence source project was supplied. | Add those deliverables and validate exact columns, dashboard setup, and data inputs before claiming the full repository is reproducible. |

Additional limitations from the project documentation include Meta permission/app-review dependencies, Google Sheets transaction and request-rate limitations, and the need to expand testing across Arabic dialects and input variations.

## Future Improvements

The project manual identifies the following roadmap directions:

- Move the shared commerce database from Google Sheets to PostgreSQL/Supabase, with transaction-safe writes and brand-scoped isolation.
- Add queue-mode execution, workers, backups, monitoring, and stronger operational observability for a supervised pilot.
- Add a properly secured multi-brand data contract and an onboarding/admin experience.
- Complete central error handling, AI Quality Lab automation, and the operations Control Tower.
- Add live advertising data ingestion (Meta Ads/GA4) and richer growth reporting where access and permissions allow.
- Evaluate WhatsApp Business after template and permission requirements are confirmed.
- Extend language evaluation sets and support additional channels and customer-voice insights.
- Add predictive analytics only after reliable data collection and KPI validation are established.

These are roadmap items unless explicitly marked as implemented in the workflow sections above.

---

## Suggested Repository Structure

The actual GitHub repository tree was not included in the supplied materials. The following is a **proposed layout** matching the relative links used in this README. Adjust the links if your repository uses different directories or filenames.

```text
.
├── README.md
├── workflows/
│   ├── W1 - Chat Assistant.json
│   ├── W2.1 - Create Drafts V5.json
│   ├── W2.2 - Generate Images V5.json
│   ├── W2.3 - Create Daily Drafts V5.json
│   ├── W3 - Publish Posts V5.json
│   ├── W4.1 - Social Media Comment Receiver.json
│   ├── W4.2 - Comment Classifier, Router & Social Media Responder.json
│   ├── W4.3 - Complaint & Product Return Human Review.json
│   ├── W4.4 - Public Comment AI Response Generator.json
│   └── W5 - Alora Remarketing_v2.json
├── docs/
│   ├── FLUXA Project_Documentation Manual.pdf
│   ├── FLUXA Project Infograph.pdf
│   └── FLUXA Project Presentration.pdf
├── data/
│   └── [Google Sheets / Excel database template — not supplied]
└── assets/
    └── screenshots/
        └── [screenshots — not supplied]
```

## Contributors

| Contributor | Role / project focus documented in the project manual |
|---|---|
| **Hatem** | Team Leader; architecture, W1 critical path, documentation, presentation, and final delivery. |
| **Khalid** | W4 Comment Manager; comment webhooks, intent classification, safe replies, and human escalation. |
| **Rana** | W2 Content Engine and W3 approval/publishing; content planning, image generation, approval gates, and publishing. |
| **Asmaa** | W5 retention; segmentation, consent gate, email automation, and dry-run. |
| **Ahmed** | Shared data schema and integration, Growth Intelligence, and AI Quality Lab / QA evidence. |

## License

No license file or explicit license statement was included in the supplied materials. **All rights reserved by default until the project owners select and add a license.** Add a `LICENSE` file before granting permission for reuse, modification, or redistribution.

---

*Documentation basis: supplied FLUXA project manual, infographic, presentation, and ten n8n workflow JSON exports. This README distinguishes exported workflow behaviour from design statements and roadmap descriptions; it does not certify that the workflows are currently deployed, fully configured, or production-ready.*
