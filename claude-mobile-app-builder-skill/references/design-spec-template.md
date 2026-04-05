# Design Specification Template

Use this structure for every design spec produced by the mobile-app-builder skill. Adapt section depth to the project's complexity, but never skip a section entirely — even a one-line note is better than silence.

---

## 1. Design philosophy
- 3-5 principles written in the product's voice (not generic design jargon)
- Each principle should be actionable: "We do X because Y" not "We believe in simplicity"
- Include anti-patterns: "This app will NEVER..."

## 2. Color system

### Primary palette
| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| [Accent] | #XXXXXX | R, G, B | CTAs, labels, toggles, navigation |
| [Background] | #XXXXXX | R, G, B | App background |
| [Surface] | #XXXXXX | R, G, B | Card surfaces |

### Secondary / semantic palette
| Name | Hex | Usage |
|------|-----|-------|
| [Success] | #XXXXXX | Confirmations, completed states |
| [Warning] | #XXXXXX | Caution states, trial badges |
| [Destructive] | #XXXXXX | Delete actions, errors |

### Opacity scale
| Level | Value | Usage |
|-------|-------|-------|
| Muted | 0.6 | Previously seen / secondary content |
| Faded | 0.4 | Old content, read states |
| Hint | 0.2 | Decorative elements, disabled |

### Dark mode mapping
- For each primary color, specify the dark mode equivalent
- Accent colors that work in both modes should be noted
- Shadow adjustments for dark surfaces

## 3. Typography

### Font stack
- Display: [font name] — why this choice
- Body: [font name] — why this choice
- Fallback chain: [system fonts]
- Where to load from (Google Fonts URL, bundled, system)

### Complete type scale
| Role | Font | Size | Weight | Tracking | Line height |
|------|------|------|--------|----------|-------------|
| App title | | | | | |
| Page title | | | | | |
| Section title | | | | | |
| Card title | | | | | |
| Body | | | | | |
| Caption | | | | | |
| Label (uppercase) | | | | | |
| Metadata | | | | | |
| Button text | | | | | |
| Tab label | | | | | |
| Badge text | | | | | |
| Price display | | | | | |

### Typographic rules
- Case rules (where uppercase is used)
- Weight usage rules (what weights mean what)
- Read vs. unread state (weight + opacity change)

## 4. Spacing system

### Base grid
State the base unit (e.g., 2px, 4px, 8px) and rationale.

### Spacing tokens
| Token | Value | Usage |
|-------|-------|-------|
| xs | | Tight internal gaps |
| sm | | Between related elements |
| md | | Between form elements |
| lg | | Between content blocks |
| xl | | Component padding |
| 2xl | | Section spacing |
| 3xl | | Screen edge padding |
| 4xl | | Generous content areas |

### Component spacing table
| Component | Outer margin | Inner padding |
|-----------|-------------|---------------|
| Card | | |
| List row | | |
| Input field | | |
| Button | | |
| Section header | | |
| Tab bar | | |

## 5. Component library

For EVERY reusable component, document:

### [Component name]

**Dimensions:**
- Width, height (or auto), padding, margin, corner radius

**Visual properties:**
- Background, shadow, border (or lack thereof)
- Dark mode adaptation

**Content structure:**
```
┌─────────────────────────────┐
│ [Element 1 — role, specs]   │
│ [Element 2 — role, specs]   │
│ [Separator — style]         │
│ [Element 3 — role, specs]   │
└─────────────────────────────┘
```

**States:**
- Default
- Pressed / active
- Disabled
- Selected
- Loading
- Error

**Interaction:**
- Tap animation (scale, shadow, duration, easing)
- Entry animation
- Transition to next screen

## 6. Animation system

### Entry animations
- Type, duration, easing, stagger delay
- When they trigger (screen load, data arrival, scroll)

### Press / tap feedback
- Scale value, duration, easing
- Shadow change
- Color change (if any)

### Screen transitions
- Push (forward), pop (back), modal (up)
- Duration and easing for each

### Toggle / switch
- Thumb movement, track color change
- Duration and easing

### What is NOT animated
- Explicitly list elements that should not animate (prevents over-animation)

## 7. Iconography
- Style: outline, filled, or mixed
- Stroke weight
- Size scale (small, default, large)
- Icon source (SF Symbols, Material Icons, custom)

## 8. Notification design

### Lock screen
```
┌─────────────────────────────────┐
│ [icon] App Name          X ago  │
│ Title (bold)                    │
│ Body text (1-2 lines)           │
└─────────────────────────────────┘
```

### In-app banner
- Same content structure
- Auto-dismiss timing
- Tap behavior

## 9. Accessibility

### Contrast ratios
| Combination | Ratio | WCAG level |
|-------------|-------|------------|
| [text on background] | X:1 | AA/AAA |

### Tap targets
- Minimum size (44x44 iOS, 48x48 Android)
- Components that need special attention

### Screen reader
- Label patterns for common components
- Navigation order

### Adaptive text
- Dynamic Type support (iOS)
- Scalable text (Android)
- Maximum scale before layout breaks

### Reduce Motion
- What changes when reduce motion is enabled

## 10. Platform-specific notes

### iOS
- System integrations (SF Symbols, haptics, Dynamic Type)
- Safe area handling
- Home indicator accommodation

### Android
- Material Design alignment points
- Edge-to-edge content
- Gesture navigation insets
- Predictive back animation

## 11. App icon
- Design description
- Colors used
- Required export sizes per platform