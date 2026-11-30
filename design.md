# DESIGN.md — AdMob Revenue Tracker (iOS)

## 1. Product Overview & Design Philosophy

**AdMob Revenue Tracker** (`com.sevincaeren.admob`) is a native iOS financial analytics & publisher dashboard app that connects directly to the **Google AdMob API v1**. It gives indie developers and mobile studios instant, real-time visibility into their daily ad earnings, eCPM, impressions, CTR, match rates, and app/country/ad-unit breakdowns.

### Aesthetic Direction

- **Archetype:** High-Craft Light Mode Fintech & Executive Analytics (inspired by **Stripe Dashboard iOS**, **Copilot Money**, **Linear Mobile**, and **Google Analytics / AdMob Brand Identity**).
- **Core Vibe:** Crisp, ultra-legible, warm-daylight financial precision. Numbers are the hero. Zero visual clutter, subtle 1px borders, soft elevated surfaces, and purposeful color accents derived from the official AdMob brand icon (Blue, Amber Gold, Coral Red).
- **Target Platform:** iOS 18+ (iPhone 16 Pro / Pro Max portrait viewport, `393 × 852 pt`), honoring iOS Safe Areas, Dynamic Island, SF Symbols, and native bottom tab ergonomics.
- **Language:** 100% English (`en-US`), tabular numerals (`tabular-nums`) for all currency, percentage, and metric values.

---

## 2. Color Palette & Surface Tokens

The app uses a **Warm Alabaster (`#fffefd`)** canvas rather than sterile `#FFFFFF`, paired with cool-slate elevated cards and the three signature colors from our app icon (`assets/images/icon.png`).

| Token                           | Hex       | Usage                                                                                 |
| :------------------------------ | :-------- | :------------------------------------------------------------------------------------ |
| **Background Canvas**           | `#fffefd` | Primary app background, native splash screen background, scroll canvas                |
| **Surface Card (Primary)**      | `#F6F7F9` | KPI summary cards, chart containers, list group containers                            |
| **Surface Elevated / Pill**     | `#FFFFFF` | Active segmented control pill, floating filter chips, modal sheets                    |
| **Surface Pressed / Selected**  | `#ECEEF2` | Pressed row state, selected chip background                                           |
| **Border Hairline**             | `#E4E7EC` | `1px` card outlines, list row dividers                                                |
| **Text Primary**                | `#0F172A` | Primary headings, hero revenue figures, app names                                     |
| **Text Secondary**              | `#475467` | Card titles, metric labels (Impressions, eCPM, Clicks, Match Rate)                    |
| **Text Muted / Caption**        | `#667085` | Timestamps, publisher ID (`pub-XXXX`), currency notice, secondary metadata            |
| **Brand Blue (Primary Accent)** | `#208AEF` | Primary CTAs, active tab icon, interactive links, primary trend line                  |
| **Brand Amber (AdMob Gold)**    | `#F5B027` | Mediation badge accent, secondary chart bar, warning banner accent                    |
| **Brand Coral (AdMob Red)**     | `#FF5A4F` | High-attention metric highlight, top-earning bar gradient accent                      |
| **Positive Delta (Success)**    | `#16A34A` | Positive period-over-period growth (`+14.2%`), subtle green pill background `#DCFCE7` |
| **Negative Delta (Danger)**     | `#E5484D` | Negative period-over-period delta (`-4.8%`), error alerts, subtle red pill `#FEE2E2`  |

---

## 3. Typography (`Google Sans` + `SF Mono`)

All text uses **Google Sans** (`assets/fonts/GoogleSans-*.ttf`) for UI and headlines, paired with iOS **`SF Mono` (`ui-monospace`)** for technical IDs (`pub-XXXX`, `ca-app-pub-XXXX`) and compact badges. All numeric displays enforce `font-variant-numeric: tabular-nums`.

| Style Name            | Font Family           | Size / Line Height | Letter Spacing | Usage                                                                         |
| :-------------------- | :-------------------- | :----------------- | :------------- | :---------------------------------------------------------------------------- |
| **Hero Revenue**      | `GoogleSans-Bold`     | `36pt / 42pt`      | `-0.8px`       | Today's primary estimated earnings on Overview hero card                      |
| **Screen Title**      | `GoogleSans-Bold`     | `28pt / 34pt`      | `-0.5px`       | Top screen header (`Overview`, `Apps & Units`, `Breakdowns`, `Settings`)      |
| **Section Header**    | `GoogleSans-SemiBold` | `17pt / 24pt`      | `-0.2px`       | Card headers (`Revenue Trend`, `Period Comparison`, `Top Apps`)               |
| **KPI Card Value**    | `GoogleSans-Bold`     | `20pt / 26pt`      | `-0.3px`       | Period card earnings (`Yesterday`, `Last 7 Days`, `This Month`, `Last Month`) |
| **Body / Row Title**  | `GoogleSans-Medium`   | `15pt / 22pt`      | `0px`          | App display names, country names, setting row labels                          |
| **Secondary / Label** | `GoogleSans-Regular`  | `13pt / 18pt`      | `0px`          | Metric titles (`Impressions`, `eCPM`, `CTR`, `Match Rate`)                    |
| **Mono Badge / ID**   | `ui-monospace`        | `12pt / 16pt`      | `0px`          | Delta badges (`+12.4%`), `pub-1234567890`, `ca-app-pub-...`, format tags      |

---

## 4. Layout, Spacing & Corner Radius System

- **Base Grid:** `4pt` spatial scale (`4, 8, 12, 16, 20, 24, 32 pt`).
- **Horizontal Screen Padding:** `16pt` on iPhone portrait.
- **Card Corner Radius:** `16pt` (`borderRadius: 16`) with `16pt` internal padding and `1px solid #E4E7EC` border.
- **Pill / Chip Corner Radius:** `999pt` (fully rounded) for Report Mode switcher (`Mediation` vs `Network`), Date Range pills (`Today`, `7D`, `30D`, `This Month`), and `%` delta badges.
- **Icon Container Radius:** `12pt` squircle for app icons and ad format badges.

---

## 5. Screen-by-Screen Specification (5 Core Screens)

### Screen 1: Onboarding & Google OAuth 2.0 Sign-In

- **Purpose:** Build immediate trust and authenticate with Google (`admob.readonly`).
- **Layout:**
  - Centered brand mark (`assets/images/icon.png` — three ascending blue, amber, and coral bars in a `88 × 88 pt` rounded squircle).
  - Title: **"AdMob Revenue, Clarified."** (`GoogleSans-Bold`, `28pt`).
  - Subtitle: _"Real-time earnings, weighted eCPM, and mediation analytics directly from the official Google AdMob API."_
  - **3 Feature Pills / Trust Bullets:**
    1. `lock.shield.fill` — **100% Client-Only & Private:** Your revenue data never touches a third-party server.
    2. `chart.bar.xaxis` — **Weighted Financial Accuracy:** True weighted eCPM, CTR, and Match Rate calculations.
    3. `bolt.horizontal.fill` — **Instant SQLite Cache:** Snappy offline-ready dashboard with smart TTL refresh.
  - **Primary CTA Button:** Full-width (`height: 52pt`, `borderRadius: 14pt`, `#0F172A` dark slate or `#208AEF` brand blue) **"Continue with Google"** button with Google "G" emblem, followed by a subtle caption: _"Requests read-only `admob.readonly` permission. Never modifies your ads."_

### Screen 2: Main Dashboard (`Overview` Tab)

- **Top Bar:**
  - Left: Greeting / Screen Title **"Overview"** + active publisher pill (`pub-9876...` + timezone badge `Europe/Istanbul` or `America/Los_Angeles` + currency badge `USD`).
  - Right: **Segmented Mode Toggle** (`Mediation` | `Network`) so the publisher can switch between total mediation earnings and AdMob Network-only earnings in one tap.
- **Hero Card ("Today's Estimated Earnings"):**
  - Prominent card (`#F6F7F9` surface with subtle top accent border or soft gradient tint).
  - Label: `"TODAY SO FAR"` + live status dot (`Updated 2m ago`).
  - Hero Value: **`$142.85`** (`36pt GoogleSans-Bold`, tabular numerals) + Delta Pill **`+18.4% vs yesterday`** (`#DCFCE7` bg, `#16A34A` text).
  - **4-Column Sub-Metric Strip** inside the hero card separated by vertical hairlines:
    - **Impressions:** `48,210`
    - **eCPM:** `$2.96`
    - **Clicks:** `964`
    - **CTR:** `2.00%`
- **2×2 Period Comparison Grid:**
  - Compact cards side-by-side:
    1. **Yesterday:** `$120.65` (`eCPM $2.81 • 42.9K impr.`)
    2. **Last 7 Days:** `$984.20` (`+11.2%` badge • `eCPM $3.04`)
    3. **This Month (MTD):** `$3,840.50` (`+6.8%` badge • `eCPM $2.92`)
    4. **Last Month:** `$4,190.15` (`eCPM $2.88 • 1.45M impr.`)
- **Interactive Daily Revenue Trend Card:**
  - Header: **"Daily Revenue Trend"** + range selector pills (`7D` | `14D` | `30D` | `60D`).
  - Smooth bar or area chart using Brand Blue (`#208AEF`) and Amber (`#F5B027`) for the selected day, with a floating tooltip showing exact Date, Earnings, eCPM, and Impressions.
- **Secondary Performance Ratios Card:**
  - Horizontal progress/gauge bars for **Match Rate (`94.5%`)**, **Show Rate (`91.2%`)**, and **Ad Requests (`51,015`)**.
- **Conditional Footer Warning Banner (When applicable):**
  - Amber-tinted info banner (`#FFFBEB` bg, `#D97706` icon) when AdMob API returns `REPORT_CURRENCY_NOT_ACCOUNT_CURRENCY` or `DATA_DELAYED`.

### Screen 3: Apps & Ad Units (`Inventory` Tab)

- **Top Summary Strip:** Total registered apps count (`e.g., 6 Apps`), active ad units count (`24 Ad Units`), and date range filter pill (`Last 30 Days`).
- **App List Cards:**
  - Each card represents an `AdMobApp` (`IOS` or `ANDROID` platform badge, store display name, `ca-app-pub-...~...` monospace ID, and approval status pill `APPROVED`).
  - Right side shows the app's **Period Earnings (`$1,420.10`)** and **Weighted eCPM (`$3.45`)** + horizontal contribution bar (`37% of total revenue`).
  - Tapping an App opens an **App Detail Sheet / Screen** showing its specific Ad Units (`BANNER`, `INTERSTITIAL`, `NATIVE`, `APP_OPEN`) and per-unit eCPM/CTR performance.

### Screen 4: Dimension Breakdowns (`Analytics` Tab)

- **Segmented Dimension Bar:**
  - **`Countries`** (`COUNTRY`) | **`Formats`** (`FORMAT`) | **`Ad Units`** (`AD_UNIT`) | **`Ad Sources`** (`AD_SOURCE`)
- **Date Preset Bar:** `Today` | `Yesterday` | `7D` | `30D` | `This Month` | `Last Month`
- **Ranked Breakdown List:**
  - Each row displays rank (`#1`, `#2`...), dimension label (e.g., `United States`, `Germany`, `Turkey` or `Interstitial`, `Banner`, `App Open` or `AdMob Network`, `AppLovin`, `Meta Audience Network`), proportional progress bar under the title, **Earnings**, **Share `%`**, **eCPM**, and **Impressions**.

### Screen 5: Settings & Privacy Controls (`Settings` Tab)

- **Publisher Account Card:**
  - Google Account email + avatar initial.
  - Active `Publisher ID` (`pub-XXXX`), `Reporting Time Zone`, and default `Account Currency`.
  - Option to override/switch `Publisher ID` (for users managing multiple AdMob accounts).
- **Preferences Group:**
  - **Display Currency:** Picker (`Account Default`, `USD`, `EUR`, `TRY`, `GBP`).
  - **Default Report Mode:** `Mediation (Total Earnings)` vs. `AdMob Network Only`.
  - **Privacy Blur in App Switcher:** Toggle switch (blurs revenue numbers when app goes to iOS background).
- **Cache & Session Actions:**
  - **"Clear Local Report Cache"** button (shows last sync timestamp & SQLite cache status).
  - **"Sign Out"** button & destructive **"Revoke Google Access & Wipe Data"** button (`#E5484D`).

---

## 6. Component Library & Reusable Building Blocks

When generating UI screens or component specs, maintain consistency with our existing React Native component architecture:

1. **`SectionCard`**: Elevated `#F6F7F9` card container (`borderRadius: 16`, `1px` `#E4E7EC` border) with `GoogleSans-SemiBold` header and optional right action link.
2. **`KpiRow` & `KpiStatCard`**: Tabular-numeral currency display, color-coded `%` change pill (`+` green / `-` red), and compact monospace sub-metrics (`impr. • eCPM • CTR`).
3. **`SegmentedPillControl`**: Compact iOS-style pill switcher for `Mediation / Network` and date presets.
4. **`BreakdownProgressRow`**: Ranked list item with horizontal revenue share bar and dual metric columns.
5. **`ActionButton`**: `primary` (`#208AEF`), `secondary` (outline `#D0D4DC`), and `danger` (`#E5484D`) variants with `44pt+` iOS touch targets.
