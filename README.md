# SnoozeBrew Café — Cozy Kawaii Marketing Game ☕🧸✨

A cozy kawaii storybook browser game that teaches real-world startup marketing fundamentals in 6 bite-sized launch days — built with vanilla JavaScript, HTML5 Canvas, and a compiled Tailwind CSS build.

![SnoozeBrew Café Preview](./og-preview.png)

## What the Game Teaches

Each day, a new marketing task pops over **Bear Manager's** head outside SnoozeBrew Café (between Bunny Bistro and Bear Books). Every decision unlocks a plain-English **Marketing Secret** paired with its real industry concept:

1. **Day 1 — Audience & Focus (`Target Market & Positioning`):** Why starting narrow with an audience that loves your vibe beats chasing everyone with broad discounts.
2. **Day 2 — The Hook (`Value Proposition & Copywriting`):** Leading with emotional benefits or relatable humor instead of listing dry specs or generic categories.
3. **Day 3 — Channels & Word of Mouth (`Distribution & Earned Media`):** Borrowing genuine trust from local micro-creators, neighbor collaborations, and shareable experiences instead of paying for low-fit vanity reach.
4. **Day 4 — Pricing Psychology (`Price Anchoring & Perceived Value`):** Why underpricing erodes perceived quality, and how 3-tier bundles and honest scarcity lift both margins and demand.
5. **Day 5 — Trust & Proof (`Social Proof, Transparency & Risk Reversal`):** Why hiding negative feedback backfires, and how honesty, customer reviews, and guarantees convert skeptics into fans.
6. **Day 6 — Compounding Growth (`Referrals, Retention & Loyalty Loops`):** Turning delighted regulars into a self-fueling growth engine through friend referrals and warm follow-ups.

Every run shuffles the **A / B / C** display order and randomly draws from **2 task variations per day** (12 handcrafted scenarios total) for replayability.

## How Scoring Works

You start Opening Day with **1,000 Coins (🪙)**, **0 Customers (🐾)**, **3/5 Trust Hearts (❤️)**, and **2/5 Buzz Stars (⭐)**.

- **Trust & Buzz Multiplier:** Your current Trust and Buzz amplify every campaign's reach:
  $$\text{boost} = 0.8 + \frac{\text{hearts} + \text{stars}}{10} \times 0.45$$
  At low Trust/Buzz (`1 + 1`), campaigns run at `0.89×` efficiency; at max (`5 + 5`), they surge to `1.25×`.
- **Coin Jar Math:** Each campaign deducts its upfront cost and earns `54%` net profit from the day's gross sales (`earnedCustomers × revenuePerCustomer × 0.54`).
- **Strategic Trade-Offs:** Strong choices balance different levers — **❤️ Trust focus**, **⭐ Buzz focus**, **🪙 Budget saver**, or **💎 High margin** — and weaker options reflect tempting beginner mistakes rather than obvious throwaways.
- **4 Endings + 1 Bonus Badge:**
  - **🧸 Grand Bear Master of SnoozeBrew:** `1,000+` customers **and** `4+` Trust hearts.
  - **🌸 Viral Cozy Café Legend:** `1,000+` customers with `3` Trust hearts.
  - **☕ Rising SnoozeBrew Strategist:** `600–999` customers with `3+` Trust hearts.
  - **🌱 Sleepy Start — Keep Brewing!:** Under `600` customers **or** `2` or fewer Trust hearts — a gentle, encouraging nudge to review your Marketing Notebook and try again.
  - **🎈 Bonus Badge — Sky-Balloon Showstopper:** Awarded alongside your main ending if you launch the giant SnoozeBrew sky balloon on Day 6!

## Tech Stack & Local Development

- **Zero runtime frameworks:** Single `index.html` + HTML5 Canvas + Web Audio API chime synthesis (unlocked only after the first user tap).
- **Production CSS:** Compiled and minified via Tailwind CSS CLI (`src/input.css` → `styles.min.css`, ~21 KB, zero CDN script).
- **Accessible & Mobile-Ready:** Responsive `860×440` canvas with accurate scaled pointer mapping, `44px+` touch targets, keyboard controls (`A`/`D` or Arrow keys, `Space`/`Enter`, `Escape`), and WCAG AA color contrast (`>= 4.5:1`).

To rebuild the stylesheet after editing classes in `index.html`:

```bash
tailwindcss -i ./src/input.css -o ./styles.min.css --minify
```

## What I'd Build Next

1. **Custom Product & Café Builder:** Let players name their own café or invent a non-coffee startup (bakery, indie bookstore, pet spa) and dynamically theme the awning, rooftop prop, and animal reactions.
2. **Staff & Operations Layer:** Add hireable animal baristas (e.g., Bunny on espresso, Fox on social media) so players balance marketing demand against service capacity and wait times.
3. **Mini-Funnel Visualizer:** Show an animated weekly funnel (Passersby → Stopped to Look → Stepped Inside → Repeat Regulars) so beginners visually connect awareness, conversion, and retention.
4. **Shareable End-of-Run Score Card:** Export a crisp downloadable PNG card of the player's final café, archetype, stats, and favorite Marketing Secret for sharing on LinkedIn or with study groups.
5. **Local High-Score & Badge Shelf:** Save unlocked endings, bonus badges, and best profit/customer records in `localStorage` so learners are motivated to experiment with different strategies.
