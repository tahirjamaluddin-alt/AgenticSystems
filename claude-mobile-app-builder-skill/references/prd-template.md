# PRD Template

Use this structure for every PRD produced by the mobile-app-builder skill. This document should be comprehensive enough that a developer could build the app without any other communication.

---

## 1. Product overview

### 1.1 Vision
One paragraph. What does this product do for the world?

### 1.2 Core philosophy
3-5 bullet principles that guide every decision. These should be specific to this product, not generic ("user-first" is generic; "the system prioritizes — the user reviews" is specific).

### 1.3 What this app is NOT
Explicitly list what the app avoids. This prevents scope creep and misunderstanding.

### 1.4 Success looks like
Describe a day in the user's life with this app. Make it concrete and human.

---

## 2. User flows

For EVERY screen, provide:

### Screen: [Name]

**Purpose:** One sentence.

**Entry points:** How does the user get here? (tab, tap, notification, deep link)

**Layout:**
```
┌─────────────────────────────┐
│ [Status bar]                │
│ [Header area]               │
│                             │
│ [Main content area]         │
│                             │
│ [Action area]               │
│ [Tab bar / navigation]      │
└─────────────────────────────┘
```

**Elements (top to bottom):**
1. [Element] — component name, content, specs reference
2. [Element] — ...

**Behavior:**
- On load: what happens
- On tap [target]: what happens
- On scroll: what happens
- On background: what happens
- On return: what happens

**Edge cases:**
- Empty state
- Error state
- Loading state (if applicable)

---

## 3. Authentication

- Provider(s): Apple, Google, email, etc.
- First launch flow
- Return visit flow
- Account deletion flow
- Token management

---

## 4. Onboarding

- Screen count and content per screen
- CTA wording (exact text)
- Skip behavior
- Permission request timing (notifications, location, etc.)
- First-time mandatory actions (e.g., must add at least one item)
- Returning user: never show onboarding again

---

## 5. Data models

For each entity:

### [Entity name]
```json
{
  "field_name": "type — description",
  "field_name": "type — description"
}
```

List relationships between entities.

---

## 6. API structure

### Endpoints

For each endpoint:
```
METHOD /path
Description: What it does
Auth: Required / Optional
Request body: { shape }
Response: { shape }
Error responses: { 400: reason, 404: reason, etc. }
```

### Service protocol pattern
```
Protocol (interface)
  ├── MockService (reads bundled JSON files)
  └── APIService (hits real endpoints)
```
Include Swift/Kotlin protocol definition.

---

## 7. State management

- What is stored locally (and why)
- What syncs with the backend (and when)
- Conflict resolution strategy
- Cache expiration rules
- Migration strategy for schema changes

---

## 8. Monetization

### Tiers
| Feature | Free | Premium |
|---------|------|---------|
| [feature] | ✓/✗ | ✓/✗ |

### Pricing
- Price and billing period
- Trial duration and what it includes
- What happens when trial expires
- What happens when subscription lapses

### Paywall
- Trigger points (list every scenario that shows the paywall)
- Paywall screen content (exact headline, body, feature list, CTA text)
- "Restore purchase" behavior

---

## 9. Push notifications

- Content template: Title = [what], Body = [what]
- Frequency caps (per topic, total per day)
- Grouping rules
- Notification permission request timing
- Deep link target per notification type
- What happens if permission is denied

---

## 10. Offline behavior

- What works offline
- What queues for later
- What fails gracefully (no error shown)
- What shows an error
- Cache size limits (if any)

---

## 11. Edge cases

Comprehensive table:
| Scenario | Expected behavior |
|----------|------------------|
| First launch, no network | |
| Expired trial, mid-session | |
| Subscription lapsed | |
| Duplicate data created offline | |
| API returns 500 | |
| User deletes and reinstalls | |
| User switches devices | |
| Push notification for removed item | |
| [product-specific edge case] | |

---

## 12. Analytics events

| Event | Properties | Trigger |
|-------|-----------|---------|
| app_opened | source (cold/warm/notification) | Every app launch |
| [screen]_viewed | [context] | Screen appears |
| [action]_completed | [details] | User completes action |

---

## 13. Development phases

| Phase | Scope | Duration | Milestone |
|-------|-------|----------|-----------|
| 1 - MVP | [screens + mock data] | X weeks | Working app on simulator |
| 2 - Polish | [animations, subscription, dark mode] | X weeks | App Store-ready client |
| 3 - API | [real backend integration] | X weeks | Production-ready |
| 4 - Launch | [store listing, analytics, monitoring] | X weeks | Submitted to App Store |

---

## 14. Success metrics

| Metric | Target | Rationale |
|--------|--------|-----------|
| DAU/MAU | | |
| Session duration | | |
| Trial conversion | | |
| D7 retention | | |
| D30 retention | | |
| Notification opt-in | | |

---

## 15. Project file structure

Complete directory tree with file descriptions:
```
/ProjectName
  /App
    AppEntry.swift — App entry point
  /Models
    [Entity].swift — [description]
  /Services
    /Protocols
    /Mock
    /API
  /Views
    /[Flow]
      [Screen]View.swift — [description]
    /Components
      [Component].swift — [description]
  /Resources
    /MockData
      [entity].json
  /Theme
    Colors.swift
    Typography.swift
    Spacing.swift
    Animations.swift
```

---

## 16. Mock data files

List every mock data file with:
- Filename
- What it contains
- How many records
- What states are covered

---

## Appendix: Claude Code handoff prompt

The exact prompt to paste into Claude Code to begin Phase 1 development.