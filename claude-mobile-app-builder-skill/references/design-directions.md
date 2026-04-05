# Design Direction Reference

When presenting design directions to the user, draw from these established philosophies. Always present at least 3 options. Customize the specifics (fonts, colors) to the product's domain.

---

## 1. Warm editorial (Things 3 + Artifact)

**Philosophy:** The UI should feel like opening a beautifully typeset letter from a trusted advisor. Typography carries hierarchy. Whitespace is a feature. Content is the only thing the user remembers.

**When to use:** Content-first apps, news/digest, wellness, productivity, journaling, reading, calm utilities.

**Reference apps:** Things 3 (Cultured Code), Artifact (Instagram founders), Bear (Shiny Frog), Day One, Notion (minimal mode).

**Characteristics:**
- Font pairing: Serif display (Source Serif 4, Newsreader, Lora, Crimson Pro) + clean sans body (DM Sans, Plus Jakarta Sans)
- Background: warm off-white (#FAFAF7 to #F8F6F0), never sterile white
- Cards: no visible borders, float on subtle shadows (0 1px 3px rgba(0,0,0,0.04))
- Single muted accent (sage green, dusty blue, warm terracotta)
- Animations: gentle, 400ms, deceleration curves
- Corner radius: 14-16px
- Density: low — generous whitespace

**Risk:** Can feel too quiet or "empty" if content is sparse. Needs strong content to carry the experience.

---

## 2. Apple native (iOS HIG)

**Philosophy:** Feel like a first-party Apple app. Familiar, trustworthy, performant. The best interface is one the user already knows.

**When to use:** Utilities, settings-heavy apps, health/fitness, finance, any app where trust and reliability matter more than personality.

**Reference apps:** Apple Health, Apple Weather, Apple Reminders, Fantastical, Halide.

**Characteristics:**
- Font: SF Pro (-apple-system) exclusively
- Large title navigation pattern (34px bold, collapses on scroll)
- System blue (#007AFF) for interactive elements
- Grouped inset list style (rounded containers for settings rows)
- Standard tab bar with SF Symbols
- System toggle switches (green #34C759)
- Animations: iOS spring physics
- Corner radius: 10-14px
- Density: medium

**Risk:** Can feel generic. Differentiation must come from content and features, not visual design.

---

## 3. Linear / monochrome precision

**Philosophy:** Every pixel earns its place. Fewer elements, stronger hierarchy. Not minimal for aesthetics — minimal for efficiency. The interface should feel like a precision instrument.

**When to use:** Developer tools, SaaS products, dashboards, analytics, power-user apps, project management.

**Reference apps:** Linear, Raycast, Vercel, Arc Browser, Superhuman.

**Characteristics:**
- Font: system sans-serif with tight tracking (-0.02em to -0.03em)
- Near-black (#0A0A0A) or pure white backgrounds
- Monochrome palette with 1-2 sharp accent colors (electric blue, violet)
- Subtle translucent surfaces, glassmorphism accents
- Keyboard shortcuts and command palette patterns
- Animations: fast (200ms), snappy, functional
- Corner radius: 8-10px
- Density: high — information-dense layouts

**Risk:** Intimidating for non-technical users. Dark mode can feel cold or serious. Requires excellent content hierarchy to avoid cognitive overload.

---

## 4. Soft playful (Headspace / Duolingo)

**Philosophy:** The app should make you smile. Learning and doing should feel like play, not work. Approachable, inclusive, encouraging.

**When to use:** Consumer social, education, kids' apps, habit trackers, fitness for beginners, onboarding-heavy products.

**Reference apps:** Headspace, Duolingo, Opal, Finch, Streaks.

**Characteristics:**
- Font: rounded sans-serif (Nunito, Poppins, Quicksand, Circular)
- Bright, saturated palette (2-3 primary colors + pastels)
- Illustrations and characters
- Large corner radius (20px+)
- Bouncy spring animations, celebration effects
- Progress indicators, streaks, micro-rewards
- Animations: bouncy, 300-500ms, overshoot easing
- Corner radius: 16-24px
- Density: low to medium

**Risk:** Can feel juvenile for serious products. Color overload without restraint. Illustration quality must be high or it looks cheap.

---

## 5. Swiss / neo-brutalist

**Philosophy:** Raw honesty in design. Visible structure. No decoration without function. The grid is the design.

**When to use:** Media platforms, editorial products, art/culture apps, portfolio tools, creative communities.

**Reference apps:** Bloomberg (app), The New York Times app, Arena, Cosmos, Read.cv.

**Characteristics:**
- Font: strong grotesque (Helvetica Neue, Suisse Intl, ABC Diatype) or mono (JetBrains Mono, Space Mono)
- High contrast: black on white, or inverted
- Visible borders (1px solid), no shadows
- Grid-based layout with strict alignment
- Minimal color (often just black + one accent)
- Bold typographic hierarchy (large size jumps: 11px body, 48px headline)
- Animations: minimal or none — instant transitions
- Corner radius: 0-4px (sharp corners)
- Density: high — editorial grid

**Risk:** Polarizing. Some users find it harsh or unfriendly. Requires strong typography skills to execute well.

---

## 6. Luxury / premium

**Philosophy:** Every moment should feel considered. Materials, motion, and space communicate quality. Less is more, but what remains must be exquisite.

**When to use:** Finance, luxury retail, premium subscriptions, exclusive communities, high-end services.

**Reference apps:** Amex app, Net-a-Porter, YNAB (premium feel), Copilot Money, Private banking apps.

**Characteristics:**
- Font: refined sans (Söhne, GT America, Untitled Sans) or elegant serif (Canela, Tiempos)
- Dark surfaces with warm tones (#1A1A1A, not pure black)
- Gold/brass accents, or single jewel-tone accent
- Generous whitespace, large type, slow reveals
- Card shadows with depth (layered surfaces)
- Haptic feedback on key actions
- Animations: slow (500-700ms), deliberate, ease-in-out
- Corner radius: 12-16px
- Density: very low — spacious and breathing

**Risk:** Slow performance perception (animations too slow). Can feel pretentious if content doesn't match the polish. High production cost.

---

## How to present these to users

1. Select 3-4 directions that could work for the product (not all 6)
2. For each, provide: name, 2-sentence philosophy, 2 reference apps, suggested font pair, suggested accent color, one "best for" line, one "risk" line
3. Use `image_search` to show visual references of the reference apps
4. Make a clear recommendation with reasoning
5. Accept the user's choice without resistance