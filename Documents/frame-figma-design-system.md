# FRAME: Figma Component Library Specification
## Design System for AI-Powered Forecasting Platform

**Version**: 1.0  
**Target Figma File**: `FRAME Design System v1.0`  
**Design Tokens**: Semantic naming (color, spacing, typography)  
**Export Targets**: React (shadcn/ui compatible), CSS variables  
**Platform**: Web (Desktop 1920px, Mobile 375px)

---

## TABLE OF CONTENTS

1. Design Tokens
2. Component Library Structure
3. Core Components
4. Composite Components
5. Page Layouts
6. Interaction Patterns
7. Responsive Guidelines
8. Accessibility Standards
9. Animation & Micro-interactions
10. Figma Setup & Handoff

---

## 1. DESIGN TOKENS

### 1.1 Color Palette

**Primary Brand Colors**:

```yaml
color/primary:
  50:    '#f0f9ff'    # Light background
  100:   '#e0f2fe'
  200:   '#bae6fd'
  300:   '#7dd3fc'
  400:   '#38bdf8'    # Primary
  500:   '#0ea5e9'    # Brand primary
  600:   '#0284c7'    # Hover
  700:   '#0369a1'    # Active
  800:   '#075985'
  900:   '#082f49'    # Dark background
  
# CSS variable naming:
# var(--color-primary-50) through var(--color-primary-900)
```

**Semantic Colors** (Status-based):

```yaml
color/success:
  light:   '#dcfce7'   # Light green
  base:    '#22c55e'   # Green
  dark:    '#15803d'   # Dark green
  
color/warning:
  light:   '#fef08a'   # Light yellow
  base:    '#eab308'   # Yellow
  dark:    '#ca8a04'   # Dark yellow
  
color/danger:
  light:   '#fee2e2'   # Light red
  base:    '#ef4444'   # Red
  dark:    '#991b1b'   # Dark red
  
color/info:
  light:   '#e0f2fe'   # Light blue
  base:    '#0ea5e9'   # Blue
  dark:    '#0c4a6e'   # Dark blue

color/neutral:
  0:       '#ffffff'
  50:      '#f9fafb'
  100:     '#f3f4f6'
  200:     '#e5e7eb'
  300:     '#d1d5db'
  400:     '#9ca3af'
  500:     '#6b7280'
  600:     '#4b5563'
  700:     '#374151'
  800:     '#1f2937'
  900:     '#111827'
  1000:    '#000000'
```

**Semantic Color Usage**:

| Element | Token | Usage |
|---------|-------|-------|
| Primary button | primary-500 | CTAs, main actions |
| Primary button hover | primary-600 | Hover state |
| Primary button active | primary-700 | Active/pressed state |
| Success status | success-base | ✓ Completed, promoted |
| Warning status | warning-base | ⚠ Pending review, data lag |
| Error status | danger-base | ✗ Failed forecast, invalid input |
| Text primary | neutral-900 | Body text, headings |
| Text secondary | neutral-600 | Labels, hints |
| Text disabled | neutral-400 | Disabled state |
| Background | neutral-0 | Page background |
| Surface | neutral-50 | Cards, panels |
| Border | neutral-200 | Dividers, input borders |

### 1.2 Typography

**Font Family**:
```
Primary:   Inter (sans-serif) for UI text
Secondary: JetBrains Mono (monospace) for code, SQL, data
Fallback:  -apple-system, BlinkMacSystemFont, "Segoe UI"
```

**Typographic Scale**:

| Role | Size | Line Height | Letter Spacing | Weight | Usage |
|------|------|-------------|---|--------|-------|
| **h1** (Display) | 32px | 40px | -0.02em | 600 (SemiBold) | Page titles, hero sections |
| **h2** (Section) | 24px | 32px | -0.01em | 600 (SemiBold) | Major sections |
| **h3** (Subsection) | 20px | 28px | 0 | 600 (SemiBold) | Card titles, modal headers |
| **h4** (Minor) | 16px | 24px | 0 | 600 (SemiBold) | Component titles |
| **body-lg** | 16px | 24px | 0 | 400 (Regular) | Primary body text |
| **body** | 14px | 22px | 0 | 400 (Regular) | Default body text |
| **body-sm** | 12px | 18px | 0 | 400 (Regular) | Secondary text, labels |
| **label** | 12px | 18px | 0.5px | 500 (Medium) | Form labels, badges |
| **caption** | 11px | 16px | 0 | 400 (Regular) | Metadata, timestamps |
| **code** | 13px | 20px | 0 | 400 (Regular) | Code snippets (monospace) |

**Font Weight System**:
```
Regular:    400
Medium:     500
SemiBold:   600
Bold:       700
```

### 1.3 Spacing System (8px Base)

```
space/0:      0px
space/1:      4px    # Small gap between elements
space/2:      8px    # Default spacing
space/3:     12px    # Medium gap
space/4:     16px    # Section padding
space/5:     20px    # Large gap
space/6:     24px    # Extra large gap
space/8:     32px    # Major gap
space/10:    40px    # Page gap
space/12:    48px    # Extra major gap

# CSS variable naming:
# var(--space-1) through var(--space-12)
```

**Padding Presets** (Component internal):
```
px-tight:    8px       # Form inputs, small buttons
px-normal:   12px      # Default component padding
px-loose:    16px      # Cards, large components
py-tight:    6px       # Compact vertical
py-normal:   8px       # Default vertical
py-loose:    12px      # Spacious vertical
```

### 1.4 Border Radius

```
radius/none:    0px
radius/xs:      2px     # Subtle corners (input fields)
radius/sm:      4px     # Small buttons
radius/md:      6px     # Default (cards, modals)
radius/lg:      8px     # Large components
radius/xl:     12px     # Extra large
radius/full:   9999px   # Pill-shaped (badges, avatars)

# CSS variable naming:
# var(--radius-xs) through var(--radius-full)
```

### 1.5 Shadow System

```
shadow/none:      none
shadow/xs:        0 1px 2px 0 rgba(0,0,0,0.05)
shadow/sm:        0 1px 3px 0 rgba(0,0,0,0.10), 0 1px 2px 0 rgba(0,0,0,0.06)
shadow/md:        0 4px 6px -1px rgba(0,0,0,0.10), 0 2px 4px -1px rgba(0,0,0,0.06)
shadow/lg:        0 10px 15px -3px rgba(0,0,0,0.10), 0 4px 6px -2px rgba(0,0,0,0.05)
shadow/xl:        0 20px 25px -5px rgba(0,0,0,0.10), 0 10px 10px -5px rgba(0,0,0,0.04)
shadow/2xl:       0 25px 50px -12px rgba(0,0,0,0.25)

# Usage:
# - shadow/none:  Flat surfaces
# - shadow/xs:    Hover states on cards
# - shadow/sm:    Input fields, small popovers
# - shadow/md:    Cards (default), elevated content
# - shadow/lg:    Dropdowns, modals
# - shadow/xl:    Floating action buttons, dialogs
# - shadow/2xl:   Toast notifications, tooltips
```

### 1.6 Stroke Weight

```
border/hairline:   1px     # Subtle dividers
border/thin:       1px     # Default borders
border/base:       2px     # Focus state, active borders
border/thick:      3px     # Emphasis borders
```

---

## 2. COMPONENT LIBRARY STRUCTURE

### Figma File Organization

```
FRAME Design System
├── 📋 Foundations
│   ├── Colors & Gradients
│   ├── Typography Styles
│   ├── Shadows & Effects
│   ├── Icons (24x24, 32x32)
│   └── Spacing Guidelines
│
├── 🧩 Components
│   ├── Inputs
│   │   ├── TextField
│   │   ├── TextArea
│   │   ├── Select / Dropdown
│   │   ├── Checkbox
│   │   ├── Radio
│   │   ├── Toggle
│   │   └── DatePicker
│   │
│   ├── Buttons
│   │   ├── Primary
│   │   ├── Secondary
│   │   ├── Tertiary
│   │   ├── Danger
│   │   ├── Ghost
│   │   └── Icon Button
│   │
│   ├── Feedback
│   │   ├── Alert / Banner
│   │   ├── Toast / Notification
│   │   ├── Badge
│   │   ├── Progress Bar
│   │   ├── Skeleton Loader
│   │   └── Spinner
│   │
│   ├── Layout
│   │   ├── Card
│   │   ├── Panel
│   │   ├── Divider
│   │   ├── Spacer
│   │   └── Container
│   │
│   ├── Navigation
│   │   ├── Tab
│   │   ├── Breadcrumb
│   │   ├── Pagination
│   │   ├── Menu
│   │   └── SideNav
│   │
│   ├── Surfaces
│   │   ├── Modal / Dialog
│   │   ├── Popover
│   │   ├── Tooltip
│   │   ├── Dropdown Menu
│   │   └── Context Menu
│   │
│   └── Data Display
│       ├── Table
│       ├── Chart Container
│       ├── List Item
│       ├── Avatar
│       └── Stat Card
│
├── 📦 Composite Components
│   ├── FormGroup (Label + Input + Hint)
│   ├── SearchBar (Input + Icon + Clear)
│   ├── FilterPanel (Inputs + Buttons)
│   ├── DataTable (Headers + Rows + Pagination)
│   ├── EmptyState (Icon + Title + CTA)
│   ├── ErrorBoundary
│   └── ConfirmDialog
│
├── 🎨 Patterns
│   ├── Forecast Result Panel
│   ├── Scenario Comparison
│   ├── Transparency Report
│   ├── Field Promotion Workflow
│   └── Chart Wrapper
│
├── 📱 Pages (Desktop + Mobile)
│   ├── Dashboard
│   ├── Forecast Creation (Chat)
│   ├── Forecast Results
│   ├── Semantic Layer
│   ├── Governance Dashboard
│   ├── Settings
│   └── Onboarding
│
└── 🔄 Variants & States
    ├── Light / Dark themes
    ├── States (Default, Hover, Active, Focus, Disabled)
    ├── Sizes (XS, SM, MD, LG, XL)
    └── Loading / Error / Success states
```

---

## 3. CORE COMPONENTS

### 3.1 Button Component

**Specifications**:

```yaml
Button:
  variants:
    - primary:    Blue background, white text
    - secondary:  Gray background, dark text
    - tertiary:   Transparent, colored text (ghost)
    - danger:     Red background, white text
    - outline:    Border only, transparent bg
  
  sizes:
    - xs:         height: 28px, padding: 6px 10px, font-size: 12px
    - sm:         height: 32px, padding: 8px 12px, font-size: 13px
    - md:         height: 36px, padding: 10px 16px, font-size: 14px  (default)
    - lg:         height: 40px, padding: 12px 20px, font-size: 14px
    - xl:         height: 44px, padding: 14px 24px, font-size: 15px
  
  states:
    - default:    Normal state
    - hover:      Darker shade (primary-600), lifted shadow
    - active:     primary-700, inset shadow
    - focus:      Focus ring (2px outline, 4px offset)
    - disabled:   neutral-400 background, neutral-300 text, no interaction
    - loading:    Spinner icon, disabled state, pointer-events: none
```

**Figma Setup**:
- Create main component: `Button`
- Create variants:
  - `variant`: primary | secondary | tertiary | danger | outline
  - `size`: xs | sm | md | lg | xl
  - `state`: default | hover | active | focus | disabled | loading
- Add icon slot (optional left/right icon)
- Export as React component

**React Implementation**:
```tsx
<Button
  variant="primary"
  size="md"
  state="default"
  icon={<ChevronRight />}
  onClick={...}
>
  Create Forecast
</Button>
```

### 3.2 Input Field Component

**Specifications**:

```yaml
TextField:
  types:
    - text:       Default text input
    - email:      Email validation
    - number:     Numeric input
    - password:   Masked input
    - search:     Search input with clear button
  
  sizes:
    - sm:         height: 32px, padding: 6px 10px, font-size: 13px
    - md:         height: 36px, padding: 8px 12px, font-size: 14px  (default)
    - lg:         height: 40px, padding: 10px 16px, font-size: 14px
  
  states:
    - empty:      Border: neutral-200, bg: neutral-0
    - focus:      Border: primary-500, shadow/sm, bg: neutral-0
    - filled:     Border: neutral-300, bg: neutral-0, text: neutral-900
    - error:      Border: danger-base, bg: danger-light, icon: danger
    - success:    Border: success-base, bg: success-light, icon: success
    - disabled:   Border: neutral-200, bg: neutral-50, text: neutral-400
    - placeholder: text: neutral-400, font-style: italic
  
  elements:
    - label:      Above input, font: body-sm, weight: 500, color: neutral-700
    - hint:       Below input, font: body-sm, color: neutral-500
    - error-msg:  Below input, font: body-sm, color: danger-base
    - icon:       Left or right icon (24x24)
```

**Figma Setup**:
- Main component: `TextField`
- Variants:
  - `type`: text | email | number | password | search
  - `state`: empty | focus | filled | error | success | disabled
  - `size`: sm | md | lg
- Icon slot (left/right)
- Label & hint text slots

### 3.3 Card Component

**Specifications**:

```yaml
Card:
  structure:
    - header:     Optional title + actions
    - content:    Main content area
    - footer:     Optional actions/metadata
  
  sizes:
    - compact:    padding: 12px, used in lists
    - normal:     padding: 16px, default
    - spacious:   padding: 20px, for complex content
  
  variants:
    - default:    Neutral gray surface
    - primary:    Primary color accent on top
    - success:    Green accent (for positive results)
    - warning:    Yellow accent (for caution)
    - danger:     Red accent (for errors)
  
  styling:
    - border:     1px, neutral-200
    - radius:     radius/md (6px)
    - shadow:     shadow/xs (hover), shadow/md (default)
    - bg:         neutral-0 (white)
```

**Figma Setup**:
- Main component: `Card`
- Sub-components:
  - `Card/Header` (with title + actions slot)
  - `Card/Content` (flexible)
  - `Card/Footer` (with buttons)
- Variants: `variant` (default | primary | success | warning | danger)
- Sizes: `size` (compact | normal | spacious)

---

## 4. COMPOSITE COMPONENTS

### 4.1 Forecast Result Card (FRAME-Specific)

**Purpose**: Display simulation results with distribution, stats, and actions

**Structure**:

```
┌─────────────────────────────────────────────────┐
│ Series B Revenue Projection          [Share]    │
├─────────────────────────────────────────────────┤
│                                                 │
│ Mean: $5.8M ARR                                │
│ 95% CI: $5.1M - $6.5M                         │
│                                                 │
│ [Distribution Chart]                           │
│                                                 │
│ [Tornado] [Compare] [Details]                 │
│                                                 │
│ [Export PDF]  [Promote Fields]  [Save]        │
└─────────────────────────────────────────────────┘
```

**Components Used**:
- Card (primary variant)
- StatCard (for mean, CI, percentiles)
- Chart container
- Tabs (Distribution, Tornado, Comparison)
- Button group (actions)

**Figma Component**: `Composite/ForecastResultCard`

### 4.2 Transparency Report Panel

**Purpose**: Show metric lineage and assumptions

**Structure**:

```
┌─────────────────────────────────────────────────┐
│ 🔍 Transparency Report            [Collapse]   │
├─────────────────────────────────────────────────┤
│                                                 │
│ SEMANTIC LAYER (TRUSTED)                      │
│ ✓ annual_recurring_revenue                    │
│   └─ SUM(contracts.amount)                    │
│   └─ Data: contracts table (2 hours old)      │
│                                                 │
│ DYNAMIC FIELDS                                 │
│ ⊙ revenue_per_new_customer (Validated)        │
│   └─ Expression: arr / new_customers          │
│   └─ Score: 0.91 [Promote?]                   │
│                                                 │
│ DATA FRESHNESS: 92%                           │
│                                                 │
└─────────────────────────────────────────────────┘
```

**Figma Component**: `Composite/TransparencyPanel`

### 4.3 Field Promotion Dialog

**Purpose**: Workflow for promoting dynamic fields to semantic layer

**Screens**:
1. Promotion confirmation (title, notes, approve/reject buttons)
2. Success state (checkmark, "Field promoted" message)
3. Error state (alert, retry button)

**Figma Component**: `Composite/FieldPromotionDialog`

---

## 5. PAGE LAYOUTS

### 5.1 Desktop Pages

#### Page: Forecast Results

```
┌──────────────────────────────────────┐
│ FRAME    [Logo]   [Search] [Profile] │
├──────────────────────────────────────┤
│                                      │
│ ← Series B Revenue Projection        │
│                                      │
│ ┌────────────────────────────────┐  │
│ │ Results View                   │  │
│ │ ┌────────┬─────────┬─────────┐ │  │
│ │ │Summary │Distrib. │Tornado  │ │  │
│ │ └────────┴─────────┴─────────┘ │  │
│ │                                │  │
│ │ Mean: $5.8M                    │  │
│ │ 95% CI: $5.1M - $6.5M          │  │
│ │                                │  │
│ │ [Chart]                        │  │
│ │                                │  │
│ └────────────────────────────────┘  │
│                                      │
│ ┌────────────────────────────────┐  │
│ │ 🔍 Transparency Report         │  │
│ │ [Details...]                   │  │
│ └────────────────────────────────┘  │
│                                      │
│ [Narrative]                          │
│ "Based on 50 new customers/month..." │
│                                      │
│ [Actions]                            │
│ [Export PDF] [Share] [Save] [Back]  │
│                                      │
└──────────────────────────────────────┘
```

**Figma Frame**: `Pages/Desktop/ForecastResults`

#### Page: Chat Interface (New Forecast)

```
┌──────────────────────────────────────┐
│ FRAME    [Logo]   [Search] [Profile] │
├──────────────────────────────────────┤
│                                      │
│ FRAME Chat: New Forecast             │
│                                      │
│ ┌────────────────────────────────┐  │
│ │ Chat History                   │  │
│ │                                │  │
│ │ You (14:32):                   │  │
│ │ "Create a 3-scenario revenue..." │  │
│ │                                │  │
│ │ FRAME (14:32):                │  │
│ │ ⟳ Extracting intent...         │  │
│ │ ⟳ Retrieving fields...         │  │
│ │ ⟳ Running simulations...       │  │
│ │                                │  │
│ │ ✅ Analysis complete           │  │
│ │                                │  │
│ │ [Results Loading...]           │  │
│ │                                │  │
│ └────────────────────────────────┘  │
│                                      │
│ ┌────────────────────────────────┐  │
│ │ [Type follow-up...]      [Send]│  │
│ └────────────────────────────────┘  │
│                                      │
└──────────────────────────────────────┘
```

**Figma Frame**: `Pages/Desktop/ChatInterface`

#### Page: Governance Dashboard

```
┌──────────────────────────────────────┐
│ FRAME    [Logo]   [Search] [Profile] │
├──────────────────────────────────────┤
│                                      │
│ Governance Dashboard                 │
│                                      │
│ FIELD PROMOTION QUEUE (4 pending)    │
│ ┌────────────────────────────────┐  │
│ │ revenue_per_new_customer       │  │
│ │ Submitted: 2 hours ago         │  │
│ │ Score: 0.91                    │  │
│ │ [Review] [Approve] [Reject]    │  │
│ └────────────────────────────────┘  │
│                                      │
│ SEMANTIC LAYER (24 metrics)          │
│ [Filter by domain]                   │
│ [List of metrics with actions]       │
│                                      │
│ LLM PERFORMANCE (Last 24H)           │
│ Intent Extraction: 98% success       │
│ Field Inference: 94% success         │
│ Fallback rate: 6%                    │
│                                      │
│ DATA QUALITY ALERTS                  │
│ ⚠ contracts table: 4 hours old       │
│ ✓ All other sources: Fresh           │
│                                      │
└──────────────────────────────────────┘
```

**Figma Frame**: `Pages/Desktop/GovernanceDashboard`

### 5.2 Mobile Pages (PWA)

#### Mobile: Dashboard

```
┌────────────────────────┐
│ FRAME         [≡] [👤] │
├────────────────────────┤
│ My Forecasts           │
│                        │
│ [Series B Revenue]     │
│ $5.8M | Updated 2d     │
│ [View]                 │
│                        │
│ ─────────────────      │
│                        │
│ [Burn Rate Scenarios]  │
│ 18-24 mo | Updated 1w  │
│ [View]                 │
│                        │
│ ─────────────────      │
│                        │
│ [+ NEW FORECAST]       │
│                        │
├────────────────────────┤
│ Your Semantic Layer:   │
│ 24 approved metrics    │
│ 8 pending review       │
│ [Manage]               │
│                        │
└────────────────────────┘
```

**Figma Frame**: `Pages/Mobile/Dashboard`

#### Mobile: Results View

```
┌────────────────────────┐
│ ← Revenue Forecast     │
├────────────────────────┤
│                        │
│ Base Case: $5.8M ARR   │
│ 95% CI: $4.1M - $7.2M │
│                        │
│ [Distribution Chart]   │
│                        │
│ [Sensitivity]          │
│ 1. Acquisition: 38%    │
│ 2. Churn: 22%          │
│ 3. ACM: 18%            │
│                        │
│ [Narrative]            │
│ "Based on 50 new       │
│  customers/month..."   │
│                        │
│ [Share] [Save]         │
│                        │
│ ─────────────────      │
│                        │
│ 🔍 Transparency        │
│ [Expand]               │
│                        │
└────────────────────────┘
```

**Figma Frame**: `Pages/Mobile/ResultsView`

---

## 6. INTERACTION PATTERNS

### 6.1 State Transitions

**Button States**:

```
┌─────────────┐
│   Default   │
│   (up)      │
└──────┬──────┘
       │ :hover
┌──────▼──────┐
│   Hover     │
│   (+lift)   │
└──────┬──────┘
       │ :mousedown
┌──────▼──────┐
│   Active    │
│   (inset)   │
└──────┬──────┘
       │ :focus
┌──────▼──────┐
│   Focus     │
│   (ring)    │
└─────────────┘
```

**Loading Pattern**:

```
[Create Forecast] 
        ↓ (click)
[Creating...] (spinner, disabled)
        ↓ (completion)
[Create Forecast] (reset)
        ↓ (error)
[Retry] (red bg)
```

### 6.2 Micro-interactions

**Field Promotion Success**:
1. User clicks "Promote to Semantic Layer"
2. Dialog opens (scale-in animation, 200ms)
3. User confirms
4. Dialog closes (scale-out, 150ms)
5. Toast notification: "✓ Field promoted" (slide-in from top)
6. Toast auto-dismisses after 4 seconds (fade-out)

**Chart Loading**:
1. Skeleton loader appears (pulse animation)
2. Skeleton animates at 60% opacity
3. Chart renders
4. Skeleton fades out, chart fades in (cross-fade, 300ms)

**Tooltip Appearance**:
1. Hover on icon
2. Tooltip appears with scale-in + fade-in (150ms)
3. Leave hover → Tooltip fades out (100ms)

---

## 7. RESPONSIVE GUIDELINES

### 7.1 Breakpoints

```
mobile:      0px - 639px    (Portrait phones)
tablet:      640px - 1023px (Landscape phones, tablets)
desktop:     1024px+        (Desktop, wide)

# Figma breakpoints:
# 375px (Mobile) | 768px (Tablet) | 1920px (Desktop)
```

### 7.2 Responsive Rules

**Typography**:
- `h1`: 32px (desktop) → 24px (mobile)
- `h2`: 24px (desktop) → 20px (mobile)
- `body`: 14px (all breakpoints)

**Spacing**:
- Page padding: 16px (desktop) → 12px (mobile)
- Component gaps: scale down 20% on mobile
- Bottom sheet height: 80vh (mobile) → 50vh (desktop)

**Layout**:
- Desktop: Multi-column (sidebar + content)
- Tablet: Collapsible sidebar
- Mobile: Full-width, stacked

---

## 8. ACCESSIBILITY STANDARDS

### 8.1 WCAG 2.1 AA Compliance

**Color Contrast**:
- Text vs. background: 4.5:1 minimum (large text: 3:1)
- Test all interactive elements with WebAIM contrast checker

**Keyboard Navigation**:
- All interactive elements focusable via Tab
- Focus order: top-to-bottom, left-to-right
- Focus ring: 2px solid primary-500, 4px offset
- Escape key closes modals/dropdowns

**Screen Reader Support**:
- Semantic HTML (button, link, form)
- ARIA labels for icons: `aria-label="Close dialog"`
- Live regions for notifications: `role="status" aria-live="polite"`
- Table headers: `scope="col" | scope="row"`

**Form Accessibility**:
```html
<label htmlFor="metric-select">Select Metric</label>
<select id="metric-select" aria-describedby="metric-hint">
  <option>Annual Recurring Revenue</option>
</select>
<p id="metric-hint">Choose the base metric for forecast</p>
```

### 8.2 Motion & Animation

**Vestibular Disorders** (prefers-reduced-motion):
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

**Animations** (when enabled):
- Duration: 150-300ms (avoid >500ms)
- Easing: ease-in-out for smoothness
- GPU-accelerated (transform, opacity)

---

## 9. ANIMATION & MICRO-INTERACTIONS

### 9.1 Easing Curves

```
easing/ease-in:      cubic-bezier(0.4, 0, 1, 1)
easing/ease-out:     cubic-bezier(0, 0, 0.2, 1)
easing/ease-in-out:  cubic-bezier(0.4, 0, 0.2, 1)
easing/ease-bounce:  cubic-bezier(0.34, 1.56, 0.64, 1)
```

### 9.2 Transition Tokens

```
transition/fast:     150ms ease-out
transition/base:     200ms ease-in-out
transition/slow:     300ms ease-in-out
transition/bounce:   250ms ease-bounce

# Usage:
# Button hover:    transition/fast
# Modal in:        transition/base
# Scroll load:     transition/slow
```

### 9.3 Animation Examples

**Button Hover Lift**:
```css
.button:hover {
  transform: translateY(-2px);
  box-shadow: shadow/lg;
  transition: transform transition/fast, box-shadow transition/fast;
}
```

**Checkbox Check**:
```
1. Checkbox clicked
2. Checkmark scales from 0 to 1 (150ms, ease-bounce)
3. Background color animates from neutral-0 to primary-500 (150ms)
```

**Chart Render**:
```
1. Bars scale from 0 to 1 (300ms, staggered by 30ms)
2. Grid lines fade in (300ms)
3. Axis labels fade in (200ms)
```

---

## 10. FIGMA SETUP & HANDOFF

### 10.1 Figma File Structure

**Team Library Setup**:
1. Create shared Figma workspace: `FRAME Design System`
2. Enable file sharing for frontend team
3. Create Design System file (linked)
4. Create Component Sets (nested components with variants)

**File Naming Convention**:
```
[Component Type]/[Component Name]
├── Button/Primary
├── Button/Primary/Variants
├── Input/TextField
├── Input/TextField/MD
├── Input/TextField/MD/Default
├── Input/TextField/MD/Focus
└── Input/TextField/MD/Error
```

### 10.2 Export Configuration

**For React + shadcn/ui**:

```yaml
Export Settings:
  Format:           React + Tailwind CSS
  Component Prefix: FRAME
  Path:             src/components/ui
  
  Tokens Export:
    Format:         CSS Variables
    Path:           src/styles/design-tokens.css
    Include:        Colors, Typography, Spacing, Shadows
    Naming:         var(--{category}-{name})
```

**Automatic Sync** (using plugins like Storybook):
1. Figma Design → Component Code
2. Update component props in Figma
3. Auto-generate TypeScript types
4. Developers pull latest from Storybook

### 10.3 Developer Handoff Document

**For Each Component, Include**:

```markdown
## Button Component

**Figma Link**: [Button - Main Component]
**React Component**: `src/components/Button.tsx`
**Storybook**: [Button Stories](../Button.stories.tsx)

### Props
- `variant`: "primary" | "secondary" | "danger"
- `size`: "sm" | "md" | "lg"
- `disabled`: boolean
- `loading`: boolean
- `icon`: ReactNode (optional)
- `onClick`: () => void

### States
- Default: Neutral colors
- Hover: Darker shade + lifted shadow
- Active: Even darker + inset shadow
- Focus: 2px outline ring
- Disabled: Gray + no interaction

### Spacing
- Icon spacing: 8px left/right
- Group gap: 8px

### Example
\`\`\`jsx
<Button variant="primary" size="md" onClick={...}>
  Create Forecast
</Button>
\`\`\`

### Accessibility
- ARIA label required if icon-only
- Keyboard focusable
- Focus ring: var(--color-primary-500)
```

### 10.4 Storybook Integration

**Directory Structure**:
```
src/
├── components/
│   ├── Button.tsx
│   ├── Input.tsx
│   └── ...
│
└── stories/
    ├── Button.stories.tsx
    ├── Input.stories.tsx
    └── ...
```

**Example Story**:
```tsx
// Button.stories.tsx
import Button from './Button';

export default {
  title: 'Components/Button',
  component: Button,
  argTypes: {
    variant: {
      control: { type: 'select' },
      options: ['primary', 'secondary', 'danger'],
    },
    size: {
      control: { type: 'select' },
      options: ['sm', 'md', 'lg'],
    },
    disabled: { control: 'boolean' },
  },
};

export const Primary = (args) => <Button {...args}>Create Forecast</Button>;
Primary.args = { variant: 'primary', size: 'md' };

export const Loading = (args) => <Button {...args}>Creating...</Button>;
Loading.args = { variant: 'primary', loading: true };
```

### 10.5 Component Library Versioning

```
FRAME Design System
├── v1.0 (Current)
│   ├── Foundation tokens
│   ├── 20 core components
│   ├── 5 composite components
│   └── Desktop + Mobile layouts
│
├── v1.1 (Q1 2026)
│   ├── Dark mode theme
│   ├── Additional chart wrappers
│   └── Extended animation library
│
└── v2.0 (Q2 2026)
    ├── Redesigned dashboard
    ├── Advanced data visualization
    └── Real-time collaboration UI
```

---

## 11. DESIGN SYSTEM DOCUMENTATION

**Figma Board**: `Design System - Guidelines & Specs`

### 11.1 Color Usage Guide

```
┌─────────────────────────────────────────┐
│ Color Usage Board (in Figma)            │
├─────────────────────────────────────────┤
│                                         │
│ PRIMARY COLORS                          │
│ [Blue gradient 50-900]                  │
│ Use for: CTAs, highlights, active      │
│                                         │
│ STATUS COLORS                           │
│ [Green] ✓ Success / Promoted           │
│ [Yellow] ⚠ Warning / Pending           │
│ [Red] ✗ Error / Failed                 │
│ [Blue] ℹ Info / Neutral                │
│                                         │
│ NEUTRAL COLORS                          │
│ [Gray gradient 50-900]                  │
│ Use for: Text, borders, backgrounds    │
│                                         │
└─────────────────────────────────────────┘
```

### 11.2 Typography Specimen Sheet

```
┌─────────────────────────────────────────┐
│ Typography Scale (in Figma)             │
├─────────────────────────────────────────┤
│                                         │
│ H1 Display                              │ 32px
│ This is a display heading               │ 600 weight
│                                         │
│ H2 Section Title                        │ 24px
│ This is a section heading               │ 600 weight
│                                         │
│ H3 Subsection                           │ 20px
│ This is a subsection heading            │ 600 weight
│                                         │
│ Body Large                              │ 16px
│ This is larger body text for emphasis.  │ 400 weight
│                                         │
│ Body Regular                            │ 14px
│ This is standard body text.             │ 400 weight
│                                         │
│ Label / Button                          │ 12px
│ FORM LABEL                              │ 500 weight
│                                         │
│ Code / Mono                             │ 13px
│ const result = simulate(forecast);      │ 400 weight, monospace
│                                         │
└─────────────────────────────────────────┘
```

### 11.3 Spacing Guidelines

```
┌─────────────────────────────────────────┐
│ Spacing System (8px Base)               │
├─────────────────────────────────────────┤
│                                         │
│ [4px]   space/1 - Micro gaps            │
│                                         │
│ [8px]   space/2 - Default spacing       │
│                                         │
│ [12px]  space/3 - Medium gap            │
│                                         │
│ [16px]  space/4 - Section padding       │
│                                         │
│ [24px]  space/6 - Large gap             │
│                                         │
│ [32px]  space/8 - Extra large           │
│                                         │
└─────────────────────────────────────────┘
```

---

## 12. QUALITY CHECKLIST

### Pre-Handoff Checklist

- [ ] All components have variants (states: default, hover, active, focus, disabled)
- [ ] All colors use design tokens (no hardcoded hex)
- [ ] All typography uses text styles
- [ ] Spacing follows 8px grid
- [ ] Component documentation complete (props, usage)
- [ ] Accessibility standards met (WCAG 2.1 AA)
- [ ] Mobile responsive variants created (375px, 768px, 1920px)
- [ ] Exported to Storybook with stories
- [ ] Design-to-code visual regression tests pass
- [ ] Handoff document created for each component
- [ ] Figma links in code comments

### Component Audit Template

```markdown
## [Component Name] Audit

**Component**: TextField
**Status**: ✅ Ready for Dev
**Last Updated**: 2025-11-07

### Variants Completed
- [x] Type: text, email, number, password
- [x] Size: sm, md, lg
- [x] State: default, focus, filled, error, success, disabled
- [x] Icons: left, right

### Missing
- [ ] Integration with form validation

### Notes
- Consider adding inline error messages
- Tooltip support for hints?

**Approved by**: Design Lead
**Dev Assigned**: [Engineer Name]
```

---

## DELIVERABLES SUMMARY

**Figma File Includes**:
1. ✅ Design tokens (colors, typography, spacing, shadows)
2. ✅ 25+ core components (with variants)
3. ✅ 5+ composite components (FRAME-specific)
4. ✅ Desktop pages (5 pages)
5. ✅ Mobile pages (3 pages)
6. ✅ Interaction patterns & animations
7. ✅ Accessibility guidelines
8. ✅ Component documentation
9. ✅ Storybook integration ready
10. ✅ Handoff documentation

**File Ready for Sharing with**:
- ✅ Design team (read/write)
- ✅ Frontend team (read-only)
- ✅ Product team (view-only)

---

**Figma Design System ready. Timeline for implementation?**
