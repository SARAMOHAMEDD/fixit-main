# FixIt Aswan — مين يصلحها؟ • أسوان

Arabic-first (RTL) web platform connecting Aswan residents with verified repair technicians and workshops.

**Stack:** Next.js 16 (App Router, Cache Components) · React 19 · TypeScript · Tailwind CSS v4 · lucide-react

## Getting started

```bash
npm install
npm run dev      # http://localhost:3000
npm run build && npm start
npm run lint
```

> The Arabic font (IBM Plex Sans Arabic) is loaded with `next/font/google`, so the first build needs internet access to `fonts.googleapis.com`.
> To switch to **Cairo**, change the import and call in `src/app/layout.tsx`. The CSS variable `--font-arabic` stays the same.

## Phase 1 scope (this release)

| Route | What it contains |
| --- | --- |
| `/` | Hero (trust badge, dual CTAs, 3 stats, photo card with a floating trust badge, quick-category rail) · 8-card service grid · "كيف تعمل المنصة؟" · "ليه تختار FixIt Aswan؟" · Aswan coverage (interactive map synced with 6 district cards) · transparent pricing table · navy CTA banner |
| `/services` | Header + stats · pricing notice · search / district / sort filters · category pills · service cards · AI-diagnosis, coverage and support sidebar · quality journey. Supports `?category=phones` deep links |
| `/services/[slug]` | Breadcrumbs · photo hero + specs strip · common issues · selectable repair options · safety tips · pricing factors · FAQ accordion · standards banner · sticky quote card + testimonial. All 8 services are pre-rendered |

Shared on every page: `Navbar` (with active state, EN/عربي toggle as UI state only, and a mobile menu), `Footer`, and `FloatingAiHelper`.

## Phase 2 scope

| Route | What it contains |
| --- | --- |
| `/request-repair` | 5-step wizard: customer data (guest toggle, preferred contact method) → department & device → diagnosis (symptoms, smart pre-diagnosis hint, description, urgency, attachments) → district, visit type, day & time slot → review with edit shortcuts + terms. Per-step validation, focus management, and a live "ملخص التقدير الاسترشادي" sidebar with technicians available in the chosen district, plus an instant support box. Accepts `?service=&device=&district=` deep links from Phase 1 pages |
| `/track-order` | Lookup by order ID + phone (demo order `ASW-4829` / `01148291034`), demo state switcher (new / repairing / completed), status, printable receipt, delay report, info tiles, field attachments, 6-step timeline, technician card, visit location map, cost breakdown and 3 guarantee cards. An order submitted from the wizard can be tracked in the same browser tab (`?id=&phone=`) |
| `/contact` | Validated inquiry form (EG +20 phone, device dropdown, district chips), support channels, working hours, field presence map, partner recruitment card, appointment commitment notice, 3 visual cards, 4 quick FAQs and a call CTA |

Phase 2 also adds:

- **Form atoms** in `components/ui/form`: `Field`, `TextInput`, `SelectInput`, `TextArea`, `CheckboxCard` and `ChoiceGroup`. `ChoiceGroup` follows the radio-group keyboard pattern and handles RTL arrow keys.
- **`Stepper`** in `components/ui`.
- **Helpers** in `lib/`: `validation.ts` (Egyptian mobile numbers and Arabic-Indic digits), `requestValidation.ts`, `estimate.ts` (a pure estimate builder) and `recentOrder.ts`.
- **Data** in `data/`: `technicians`, `requestWizard`, `orderTracking` and `contact`.
- **A central `routes` map** in `data/site.ts`.

Submissions are mocked: the wizard generates an `ASW-xxxx` number and the contact form an `INQ-xxxxx` reference. Each spot to replace with an API call or Server Action in Phase 3 is marked in the code.

## Phase 3 scope

| Route | What it contains |
| --- | --- |
| `/faq` | Hero search with Arabic-tolerant matching (أ/إ/ا, ة/ه, ى/ي, tashkeel), quick keyword pills, category tabs with counts, accordion with icons and step lists, trust metrics (94% ring, `+3,400`, `5 / 4.9`), certified technicians card, a **real downloadable PDF guide** (`public/guides/fixit-aswan-customer-guide.pdf`), a dark support CTA, and FAQPage JSON-LD. Supports `?category=pricing` and `?q=` deep links |
| `/login` | Customer / technician role switcher that changes both the form and the dark trust panel, login and register modes, Google/Apple buttons, phone (+20) or e-mail sign-in, password show/hide, forgot-password flow, remember for 30 days, a guest repair link, technician sign-up fields (specialty and district), stats and the service-centres strip. Supports `?role=technician&mode=register`, which the "انضم كفني معتمد" links now use |

Authentication is simulated (the page shows a demo notice): any valid input succeeds. `LoginForm.fakeRequest` is the single place to connect a real auth provider or Server Action.

The Google/Apple buttons show placeholder marks (`data-slot="brand-google"` and `data-slot="brand-apple"`). Use the official assets from each provider's brand kit when you wire up real OAuth.

Other Phase 3 changes:

- `Accordion` now accepts icons and rich answers. Existing usages are unchanged.
- The Arabic search normaliser moved to `lib/text.ts` and is shared by `/services` and `/faq`.
- Text-input adornments use physical sides so `dir="ltr"` phone and e-mail fields don't flip them.

Links to routes still to be built (`/about`, `/dashboard`, `/ai-assistant`, `/terms`, `/privacy`, `/warranty`, `/admin`, `/technicians/dashboard`) render the custom `not-found` page.

## Project structure

```
src/
├─ app/                     # App Router pages (server components by default)
│  ├─ layout.tsx            # <html lang="ar" dir="rtl">, font, Navbar/Footer/AI helper
│  ├─ globals.css           # Design tokens (@theme) + base styles
│  ├─ page.tsx              # Home
│  ├─ not-found.tsx
│  └─ services/
│     ├─ page.tsx           # Catalog
│     └─ [slug]/page.tsx    # Service detail (generateStaticParams)
├─ components/
│  ├─ ui/                   # Atomic: Button, Badge, Card, SectionHeader, RatingPill,
│  │                        #         Accordion, IconTile, ImageSlot, Breadcrumbs, Icon
│  ├─ layout/               # Navbar, Footer, FloatingAiHelper, BrandMark
│  ├─ shared/               # AswanMap (used by Home + Services)
│  ├─ home/                 # Home sections
│  ├─ services/             # Catalog: ServicesExplorer (client container), ServiceCard, sidebar…
│  └─ service-detail/       # Detail sections, QuoteCard (client), RepairOptions (client)
├─ data/                    # Typed mock data: site/nav, home, districts, pricing,
│                           # services, serviceDetails, faqs, orderTracking
├─ lib/utils.ts             # cn(), formatEGP()
└─ types/index.ts           # Shared domain interfaces
```

### Conventions

- **Container / presentation split.** Only the components that need state are client components: `ServicesExplorer`, `CoverageSection`, `QuoteCard`, `RepairOptions`, `Accordion`, `Navbar` and `FloatingAiHelper`, plus, in Phase 2, `RequestWizard` (one `useReducer`), `TrackingView` and `ContactForm`. Everything else renders on the server. Server-rendered pieces are passed into client containers as props (for example, the services sidebar).
- **Icons by key.** Data files reference icons by string (`icon: "smartphone"`), which keeps the data serializable. The registry lives in `components/ui/Icon.tsx`.
- **RTL-safe spacing.** Layouts use logical utilities (`ms-*`, `pe-*`, `start-*`, `end-*`, `text-start`). The only physical positions are the bottom-right AI launcher (as in the mockups) and map pins.
- **Accessibility.** Pages include a skip link, landmark labels, `aria-current` on nav and breadcrumbs, and `aria-pressed` on filter pills and map pins. The FAQ accordion follows the WAI-ARIA disclosure pattern, repair options use native radios, and every control has a visible focus ring. Reduced motion is respected.
- **Numbers.** Prices and metrics use `tabular-nums` and Western digits through `formatEGP()`.

## Design tokens

Tokens are defined in `src/app/globals.css` under `@theme`. Use them as normal Tailwind classes (`bg-navy-900`, `text-teal-600`, `border-line`, `shadow-card`…).

| Token | Value | Use |
| --- | --- | --- |
| `canvas` / `canvas-alt` | `#F7FAF9` / `#F1F5F3` | Page background / alternating bands |
| `surface` | `#FFFFFF` | Cards |
| `line` | `#E2ECE9` | Borders |
| `mint-100` / `mint-300` | `#E6F4F1` / `#A7E9DB` | Badges / active nav and secondary CTA |
| `teal-600` / `teal-700` | `#0F6E5C` / `#135D66` | Accents |
| `navy-800` / `navy-900` | `#0F2942` / `#0B2545` | Primary CTAs, banners, headings |

## Adding real photos

Every image is an `ImageSlot` with a fixed aspect ratio and a `data-slot` name. The placeholder shows that name, so you can find each slot in the browser.

1. Put the photo in `public/images/…`, for example `public/images/services/phones.jpg`.
2. Add `src` to the matching entry in `src/data`:

```ts
image: { slot: "service-phones", alt: "…", src: "/images/services/phones.jpg" },
```

The layout stays the same size, so nothing shifts. The slots are:

- Home: `home-hero`
- Services: `service-phones`, `service-laptops`, `service-fridges`, `service-washers`, `service-ac`, `service-tv`, `service-electrical`, `service-small-appliances`
- Service detail: `detail-<service>-hero`
- Tracking: `track-attachment-pressure`, `track-attachment-board`, `track-attachment-parts`
- Technician photos: `tech-<name>`. Until a photo is added, the slot shows the technician's initials.
- Contact: `contact-feature-ac`, `contact-feature-boards`, `contact-feature-van`
- FAQ: `faq-certified-technician`
- Login reviews: `login-review-customer`, `login-review-technician`

## Botpress AI agent

The floating "مساعد FixIt الذكي" launcher, the quick-diagnosis buttons on `/services`, the "استشارة FixIt AI" button on service pages, and the FAQ CTA all open the Botpress Webchat. Quick questions are sent on the customer's behalf.

1. In Botpress, open your bot, then **Webchat → Deploy Settings**:
   - **Floating + Chat Launcher: Custom element** (current setup, `toggleChatId: "bp-toggle-chat"`). Our floating launcher *is* the custom element: the app reads `toggleChatId` from the bot's `init` call and gives the launcher that id before init runs, so any Element Selector id works.
   - **Embedded** (optional). The app reads `embeddedChatId` and mounts the chat inside its own panel above the launcher.

   Click **Publish Changes** after any change. If the chat doesn't open, the console prints a `[FixIt Bot]` warning and the built-in help opens instead.
2. In the same place, copy the two script URLs from the **Embed Code** into `.env.local` (see `.env.example`):
   ```bash
   NEXT_PUBLIC_BOTPRESS_INJECT_URL=https://cdn.botpress.cloud/webchat/v5.0/inject.js
   NEXT_PUBLIC_BOTPRESS_CONFIG_URL=https://files.bpcontent.cloud/.../....js
   ```
3. Restart `npm run dev`. Env vars are read at start-up and baked in at build time, so add them to your hosting provider (Vercel etc.) too.

Without the env vars the site works as before: the launcher shows its built-in quick-help panel, and the AI buttons link to `/contact`.

Code: `components/layout/BotpressWebchat.tsx` loads the scripts in order, `lib/botpress.ts` holds `askBot()` and queues a question until `webchat:ready`, `components/shared/AskBotLink.tsx` is the progressive-enhancement link, and `types/botpress.d.ts` declares the global.
