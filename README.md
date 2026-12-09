# La Joie — The Door to Love

> **Bespoke Digital Wedding Invitations & Event Management Platform**  
> Built with Next.js (App Router), TypeScript, Tailwind CSS, Supabase, and Vercel.

![Next.js](https://img.shields.io/badge/Next.js-App_Router-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Editorial_UI-38B2AC?logo=tailwind-css&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Auth-3ECF8E?logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?logo=vercel)

---
-showcase
[Open the web experience](https://la-joie-eg.vercel.app)

## Overview

**La Joie** is a full-stack digital wedding invitation and celebration management platform designed around refined editorial typography, curated visual collections, and seamless guest coordination.

Rather than generic static cards, La Joie delivers interactive wedding websites paired with a token-secured **RSVP engine**, moderated **Guestbook Wishes**, timezone-accurate event schedules, and synchronized **Couple & Admin Dashboards**.

---

## Visual Showcase

| Landing Experience (`KeyholeIntro`) | Editorial Collections Showcase |
| :---: | :---: |
| ![Landing Keyhole](docs/screenshots/01-landing-keyhole.png) | ![Collections Showcase](docs/screenshots/02-collections-showcase.png) |

| Interactive Invitation, RSVP & Wishes | Couple Operations Dashboard |
| :---: | :---: |
| ![Invitation & RSVP](docs/screenshots/03-invitation-rsvp-wishes.png) | ![Couple Dashboard](docs/screenshots/04-couple-dashboard.png) |

| Concierge & Request Flow |
| :---: |
| ![Concierge Flow](docs/screenshots/05-admin-concierge.png) |

---

## Core Features

### 1. Four Bespoke Editorial Collections
Each wedding collection features an independent visual system, typography pairing, color palette, and motion choreography:
- **Atelier Lumière** — Warm ivory editorial minimalism with refined serif hierarchy and clean daylight contrast.
- **Dark Romance** — Dramatic evening atmosphere with deep charcoal surfaces and warm metallic accents.
- **Enchanted Garden** — Botanical softness with organic framing and airy romantic pacing.
- **Royal Heritage** — Classic ceremonial elegance inspired by traditional archival stationery.

### 2. Guest Experience & Privacy-First Access
- **Token-Secured Invitation & RSVP Flow:** Guests access private invitations (`/w/[slug]/invite/[token]`), confirm attendance, party size, and dietary/event notes, and update responses seamlessly without friction.
- **Guestbook & Wishes:** Dedicated wishes submission and review flow with graceful empty-state handling and clean editorial formatting.
- **Timezone-Accurate Event Scheduling:** Consistent digital time rendering (`7:00 PM` Cairo time) across all four collections, venue blocks, and countdown sections.
- **Search Privacy Isolation:** Private wedding and token routes (`/w/*`) are isolated from public search indexing (`noindex`), while public marketing and collection preview pages remain crawlable.

### 3. Couple & Admin Dashboards
- **Couple Dashboard (`/dashboard`):** Real-time attendance and wishes counters, guided onboarding checklist, and event details management.
- **Admin Operations (`/admin`):** Payment verification, collection assignment, wedding creation, and full operational parity with couple views.

### 4. Conversion Concierge & Technical SEO
- **Context-Aware WhatsApp Concierge (`/request` & Home):** Remembers the visitor's explored collection in-session and pre-fills a structured WhatsApp inquiry (`encodeURIComponent`) containing the wedding date, approximate guest count, and selected collection.
- **Search & Social Optimization:** Configured `Metadata`, `OpenGraph`, `Twitter` cards, dynamic `sitemap.ts`, `robots.ts`, and `JSON-LD` structured data.

---

## Application Routes

| Area | Path | Access |
| :--- | :--- | :--- |
| Brand & Collections Landing | `/` | Public |
| Concierge Service Request | `/request` | Public |
| Couple Dashboard | `/dashboard` | Authenticated |
| Admin Operations | `/admin` | Admin |
| Wedding Experience | `/w/[slug]` | Private (`noindex`) |
| Tokenized Guest Invitation & RSVP | `/w/[slug]/invite/[token]` | Private (`noindex`) |

---

## Architecture & Product Documentation

- [Product Definition](docs/product/PRODUCT_DEFINITION.md)
- [Technical Architecture](docs/architecture/TECHNICAL_ARCHITECTURE.md)
- [RSVP and Guest Access Architecture](docs/architecture/RSVP_GUEST_ACCESS_ARCHITECTURE.md)

---
## Product and source

- **Web experience:** [hr-emora.vercel.app](https://la-joie-eg.vercel.app)
- **Product:** la joie - wedding invitation with rsvp and automated chapters
- **Built by:** Mohamed Ahmed Emam — Full-stack development with Next.js, TypeScript, Supabase, Tailwind CSS,  and PostgreSQL

For a showcase review or a guided product walkthrough, contact the maintainer. Access to the commercial source repository and production administration is restricted.

## Local Development

1. **Install dependencies:**
   ```bash
   npm install
