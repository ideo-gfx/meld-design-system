# Meld by IDEO Design System — Master Source of Truth (SoT)
**Version:** `1.12.6` | **Maturity:** Production / Active Reference | **Standard:** WCAG 2.2 AA Verified  
**Brand Kit Authority:** Official IDEO Brand Kit (`assets/brand/`)  
**Target Environments:** Claude (Sonnet / Opus), Claude Projects, Claude Code, Cursor/Windsurf, Model Context Protocol (MCP) & Figma MCP.

---

## Table of Contents
1. [System Identity, Philosophy & Brand Assets](#1-system-identity-philosophy--brand-assets)
2. [Canonical Design Tokens (Primitives & Semantics)](#2-canonical-design-tokens-primitives--semantics)
3. [Figma MCP Integration & Tool Calling Protocols](#3-figma-mcp-integration--tool-calling-protocols)
4. [Component Architecture (100+ Components across 13 Categories)](#4-component-architecture-100-components-across-13-categories)
5. [Pattern Architecture (125 UX Patterns across 14 Categories)](#5-pattern-architecture-125-ux-patterns-across-14-categories)
6. [Template Architecture (64 Responsive Templates across 8 Categories)](#6-template-architecture-64-responsive-templates-across-8-categories)
7. [Content Design & UX Writing Guidelines](#7-content-design--ux-writing-guidelines)
8. [Accessibility Specifications (WCAG 2.2 AA)](#8-accessibility-specifications-wcag-22-aa)
9. [Motion & Micro-Interaction Tokens](#9-motion--micro-interaction-tokens)
10. [Data Visualization Guidelines](#10-data-visualization-guidelines)
11. [Governance, Contribution & Lifecycle Policy](#11-governance-contribution--lifecycle-policy)
12. [Ready-to-Use Claude MCP System Prompt](#12-ready-to-use-claude-mcp-system-prompt)

---

# 1. System Identity, Philosophy & Brand Assets

### 1.1 The Multi-Plane Metaphor
Meld represents the coming together of human-centered inquiry and structured engineering. Visually, this is embodied in the **three stacked isometric planes** of the Meld symbol:
- **Top Plane (Cool Spectrum):** Represents **Foundations** (Tokens, Typography, Grids, Accessibility).
- **Middle Plane (Violet-to-Magenta Spectrum):** Represents **Components** (Atomic elements, inputs, overlays, data displays).
- **Bottom Plane (Warm Pink-to-Peach Spectrum):** Represents **Patterns & Templates** (UX workflows, templates, connected user journeys).

### 1.2 Official Brand Kit Vector Geometry & Gradients
The Meld symbol must NEVER be approximated or recreated with arbitrary CSS boxes. The single source of truth is the authentic vector geometry in `assets/brand/`.

#### Exact Gradient Specifications
```xml
<defs>
  <!-- Top Plane: Cool spectrum -->
  <linearGradient id="meld-top" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0" stop-color="#9CE8F2"/>
    <stop offset="0.34" stop-color="#69B8E8"/>
    <stop offset="0.68" stop-color="#5367C8"/>
    <stop offset="1" stop-color="#7646A8"/>
  </linearGradient>

  <!-- Middle Plane: Indigo-Violet-Magenta -->
  <linearGradient id="meld-middle" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0" stop-color="#594FC0"/>
    <stop offset="0.52" stop-color="#9744A8"/>
    <stop offset="1" stop-color="#D64F9B"/>
  </linearGradient>

  <!-- Bottom Plane: Magenta-to-Pink -->
  <linearGradient id="meld-bottom" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0" stop-color="#D45B9F"/>
    <stop offset="1" stop-color="#F2A0BD"/>
  </linearGradient>
</defs>
```

#### Exact Vector Geometry (viewBox: `0 0 180 190`)
```xml
<g transform="translate(8 8) scale(1.25)">
  <!-- Top Plane -->
  <path d="M 58 0 Q 62 -2 67 1 L 119 31 Q 127 35 119 40 L 67 69 Q 62 72 57 69 L 5 40 Q -3 35 5 31 Z" fill="url(#meld-top)"/>
  <!-- Middle Plane -->
  <path d="M 58 31 Q 62 29 67 32 L 119 62 Q 127 66 119 71 L 67 100 Q 62 103 57 100 L 5 71 Q -3 66 5 62 Z" fill="url(#meld-middle)"/>
  <!-- Bottom Plane -->
  <path d="M 58 62 Q 62 60 67 63 L 119 93 Q 127 97 119 102 L 67 131 Q 62 134 57 131 L 5 102 Q -3 97 5 93 Z" fill="url(#meld-bottom)"/>
</g>
```

### 1.3 Wordmark & Endorsement Rules
- **Brand Name:** `Meld` (in UI text) or `MELD` (in official wordmark SVG).
- **Endorsement:** `by IDEO` (Space Grotesk, SemiBold, tracked).
- **Light Theme Pairings:**
  - Wordmark `MELD`: `#171721`
  - Endorsement `by IDEO`: `#5D5866`
- **Dark Theme Pairings:**
  - Wordmark `MELD`: `#F8F7FA`
  - Endorsement `by IDEO`: `#D5D1DC`
- **Standalone Symbol:** Used exclusively for compact icon rails (`~68px`), favicons (`16x16`, `32x32`, `48x48`, `svg`), mobile app icons, and avatar touchpoints. Full horizontal lockup is used in expanded navigation (`~268px`) and hero headers.

---

# 2. Canonical Design Tokens (Primitives & Semantics)

### 2.1 Core Brand Colors & Normalized Figma RGB
Figma's Plugin & REST API takes colors normalized between `0.0` and `1.0`. Below are both the hex and normalized RGB values:

| Token Name | Hex Code | Normalized RGB (`{r, g, b}`) | WCAG AA on White | WCAG AA on Dark (`#121214`) | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color.brand.primary` | `#BC4989` | `{ r: 0.737, g: 0.286, b: 0.537 }` | 4.54:1 (Large text / UI) | 5.21:1 (UI / Badges) | Primary CTA buttons, brand badges, active nav pills |
| `color.brand.primary.hover` | `#A03871` | `{ r: 0.627, g: 0.220, b: 0.443 }` | 5.82:1 (Pass AA) | 3.85:1 | Light mode hover state for primary action |
| `color.brand.primary.darkHover` | `#D1569B` | `{ r: 0.820, g: 0.337, b: 0.608 }` | 3.52:1 | 6.84:1 (Pass AA) | Dark mode hover state for primary action |
| `color.brand.secondary` | `#39409A` | `{ r: 0.224, g: 0.251, b: 0.604 }` | 7.95:1 (Pass AAA text) | 2.58:1 (Needs light variant) | Secondary brand accent, text headings, deep links |
| `color.brand.secondary.dark` | `#8EA5FF` | `{ r: 0.557, g: 0.647, b: 1.000 }` | 2.65:1 | 8.42:1 (Pass AAA text) | Dark mode secondary accent and interactive focus |

### 2.2 Semantic Surface Tokens

| Token Name | Light Mode Hex | Dark Mode Hex | Purpose in UI | Figma Auto-Layout Fill |
| :--- | :--- | :--- | :--- | :--- |
| `--surface-page` | `#FFFFFF` | `#121214` | Global root page canvas | Base frame fill |
| `--surface-card` | `#FFFFFF` | `#1C1C1F` | Dashboard cards, table containers | Card frame fill |
| `--surface-default`| `#FFFFFF` | `#1C1C1F` | Default component background | Container fill |
| `--surface-subtle` | `#F7F7F5` | `#242428` | Zebra table rows, sidebars, well insets | Subtle panel fill |
| `--surface-elevated`| `#FFFFFF`| `#2A2A2E` | Modals, flyout menus, tooltips | Popover fill |
| `--surface-inset`  | `#EFEFEF` | `#161618` | Search input fields, sunken code blocks | Input background |
| `--surface-selected`| `rgba(49,92,255,0.08)` | `rgba(165,170,245,0.16)` | Selected table row, active tree node | Selected item fill |
| `--surface-hover`   | `rgba(0,0,0,0.04)` | `rgba(255,255,255,0.06)` | Hovered row, menu item hover | Hover state fill |
| `--surface-disabled`| `#F0F0EE` | `#2A2A2D` | Disabled buttons, inputs | Inactive element fill |

### 2.3 Semantic Typography & Text Tokens

| Token Name | Light Mode Hex | Dark Mode Hex | Target Element | Minimum Contrast |
| :--- | :--- | :--- | :--- | :--- |
| `--text-primary` | `#171717` | `#F7F7F5` | Page titles, headings, body text | 15.6:1 (AAA) |
| `--text-secondary` | `#5A5A5A` | `#CFCFCB` | Subheadings, descriptions, form labels | 6.8:1 (AA) |
| `--text-muted` | `#70706C` | `#A3A39F` | Timestamps, metadata, helper text | 4.7:1 (AA) |
| `--text-disabled` | `#A3A39F` | `#666663` | Inactive controls, placeholder text | N/A (Exempt) |
| `--text-inverse` | `#FFFFFF` | `#171717` | Text inside solid dark or light pills | High contrast |
| `--text-link` | `#315CFF` | `#A5AAF5` | Hyperlinks, inline navigation | 4.8:1 (AA) |
| `--text-on-brand` | `#FFFFFF` | `#FFFFFF` | Text on `#BC4989` Primary buttons | 4.54:1 (AA) |

### 2.4 Semantic Border & Stroke Tokens

| Token Name | Light Mode Hex | Dark Mode Hex | Stroke Width | Application |
| :--- | :--- | :--- | :--- | :--- |
| `--border-default` | `#D4D4D0` | `#3E3E44` | `1px` | Card boundaries, input outlines |
| `--border-subtle` | `#E5E5E0` | `#2C2C30` | `1px` | Table row dividers, subtle panel seams |
| `--border-strong` | `#767672` | `#66666C` | `1.5px` | Active tab indicators, emphasized inputs |
| `--border-focus` | `#315CFF` | `#A5AAF5` | `3px` (offset: 2px) | Global keyboard focus ring |
| `--border-interactive` | `#B0B0AA` | `#55555C` | `1px` | Hovered card borders, dropdown toggles |
| `--border-disabled` | `#E8E8E4` | `#2D2D31` | `1px` | Inactive buttons, disabled inputs |
| `--border-error` | `#DC2626` | `#FCA5A5` | `1.5px` | Invalid input boundary |

### 2.5 Typography Hierarchy & Scale (`Space Grotesk`)
All typography scales use the Google Font **Space Grotesk** as primary font family, with `Arial, sans-serif` as fallback. Monospace uses `ui-monospace, Menlo, Consolas, monospace`.

| Style Key | Font Size | Line Height | Weight | Letter Spacing | Case | Figma Style Name |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `display.large` | `78px` | `82px` (1.05) | `700` (Bold) | `-0.03em` | None | `Meld/Display/Large` |
| `display.medium`| `64px` | `70px` (1.10) | `700` (Bold) | `-0.025em`| None | `Meld/Display/Medium` |
| `display.small` | `48px` | `55px` (1.15) | `700` (Bold) | `-0.02em` | None | `Meld/Display/Small` |
| `heading.h1` | `40px` | `46px` (1.15) | `600` (SemiBold) | `-0.02em` | None | `Meld/Heading/H1` |
| `heading.h2` | `32px` | `38px` (1.20) | `600` (SemiBold) | `-0.015em`| None | `Meld/Heading/H2` |
| `heading.h3` | `24px` | `30px` (1.25) | `600` (SemiBold) | `-0.01em` | None | `Meld/Heading/H3` |
| `heading.h4` | `20px` | `26px` (1.30) | `600` (SemiBold) | `-0.005em`| None | `Meld/Heading/H4` |
| `heading.h5` | `16px` | `22px` (1.35) | `600` (SemiBold) | `0.00em` | None | `Meld/Heading/H5` |
| `heading.h6` | `14px` | `20px` (1.40) | `600` (SemiBold) | `+0.01em` | None | `Meld/Heading/H6` |
| `body.large` | `18px` | `28px` (1.60) | `400` (Regular) | `0.00em` | None | `Meld/Body/Large` |
| `body.default` | `15px` | `24px` (1.55) | `400` (Regular) | `0.00em` | None | `Meld/Body/Default` |
| `body.small` | `13px` | `20px` (1.50) | `400` (Regular) | `+0.01em` | None | `Meld/Body/Small` |
| `caption` | `11.5px`| `16px` (1.40) | `500` (Medium) | `+0.02em` | None | `Meld/Caption/Default` |
| `label.eyebrow`| `12px` | `14px` (1.20) | `700` (Bold) | `+0.10em` | Uppercase | `Meld/Label/Eyebrow` |
| `label.button` | `14px` | `14px` (1.00) | `600` (SemiBold) | `+0.01em` | None | `Meld/Label/Button` |
| `label.badge` | `11px` | `11px` (1.00) | `700` (Bold) | `+0.05em` | Uppercase | `Meld/Label/Badge` |

### 2.6 Spacing & Corner Radii Scale
- **Spacing Scale (px):**
  - `space.0`: `0px`
  - `space.1`: `4px`
  - `space.2`: `8px` (Base unit)
  - `space.3`: `12px`
  - `space.4`: `16px` (Default layout gap)
  - `space.5`: `20px`
  - `space.6`: `24px` (Card padding)
  - `space.8`: `32px`
  - `space.10`: `40px`
  - `space.12`: `48px`
  - `space.16`: `64px` (Section padding)
  - `space.20`: `80px`
  - `space.24`: `96px`
- **Corner Radii (px):**
  - `radius.none`: `0px`
  - `radius.xs`: `2px` (Tags, micro badges)
  - `radius.sm`: `4px` (Small buttons, checkboxes, tooltips)
  - `radius.md`: `6px` (Default inputs, standard select triggers)
  - `radius.lg`: `8px` (Primary buttons, dropdown menus)
  - `radius.xl`: `12px` (Cards, dialog headers, preview containers)
  - `radius.2xl`: `16px` (Modal windows, floating navigation rail)
  - `radius.3xl`: `24px` (Large hero containers)
  - `radius.full`: `9999px` (Pills, badges, avatar rings)

### 2.7 Elevation & Box Shadows
- `shadow.none`: `none`
- `shadow.xs`: `0 1px 2px 0 rgba(15, 23, 42, 0.05)`
- `shadow.sm`: `0 1px 3px 0 rgba(15, 23, 42, 0.08), 0 1px 2px -1px rgba(15, 23, 42, 0.04)`
- `shadow.md`: `0 4px 6px -1px rgba(15, 23, 42, 0.08), 0 2px 4px -2px rgba(15, 23, 42, 0.04)`
- `shadow.lg`: `0 10px 15px -3px rgba(15, 23, 42, 0.08), 0 4px 6px -4px rgba(15, 23, 42, 0.03)`
- `shadow.xl`: `0 20px 25px -5px rgba(15, 23, 42, 0.08), 0 8px 10px -6px rgba(15, 23, 42, 0.03)`
- `shadow.2xl`: `0 25px 50px -12px rgba(15, 23, 42, 0.18)`
- `shadow.floatingNav`:
  - Light: `0 8px 30px rgba(15, 23, 42, 0.075), 0 1px 3px rgba(15, 23, 42, 0.05)`
  - Dark: `0 16px 42px rgba(0, 0, 0, 0.55), 0 1px 2px rgba(0, 0, 0, 0.35)`

---

# 3. Figma MCP Integration & Tool Calling Protocols

When Claude is connected to Figma via the **Model Context Protocol (MCP)**, it must act as a deterministic design engineering bridge. This section provides the precise tool schemas, Auto-Layout properties, and assembly recipes.

### 3.1 Figma MCP Tool Mapping Overview
Claude typically interacts with Figma MCP tools matching the following primitives:
1. `create_variable_collection({ name })`
2. `create_variable({ collectionId, name, resolvedType, valuesByMode })`
3. `create_frame({ parentId, name, width, height, x, y, layoutMode, itemSpacing, padding, cornerRadius, fills, strokes })`
4. `create_text({ parentId, text, fontSize, fontFamily, fontWeight, fills, textAlign })`
5. `set_auto_layout({ nodeId, layoutMode, primaryAxisSizingMode, counterAxisSizingMode, itemSpacing, paddingLeft, paddingRight, paddingTop, paddingBottom, primaryAxisAlignItems, counterAxisAlignItems })`
6. `set_fills({ nodeId, fills: [{ type: "SOLID", color: { r, g, b }, opacity }] })`
7. `set_strokes({ nodeId, strokes: [{ type: "SOLID", color: { r, g, b } }], strokeWeight })`
8. `create_component({ frameNodeId, name })`
9. `create_component_set({ componentNodeIds, name })`

### 3.2 Auto-Layout Constraint Translation Table

| Figma Auto-Layout Property | Parameter Values in MCP | Meld Convention |
| :--- | :--- | :--- |
| **Layout Direction** | `layoutMode: "HORIZONTAL"` \| `"VERTICAL"` | Rows vs. Stacks |
| **Primary Sizing Mode** | `primaryAxisSizingMode: "FIXED"` \| `"AUTO"` | `"AUTO"` = Hug Contents; `"FIXED"` = Fixed Size |
| **Counter Sizing Mode** | `counterAxisSizingMode: "FIXED"` \| `"AUTO"` | `"AUTO"` = Hug Contents; `"FIXED"` = Fixed Size |
| **Cross-Axis Alignment**| `layoutAlign: "STRETCH"` \| `"INHERIT"` | `"STRETCH"` = Fill Container |
| **Flex Grow** | `layoutGrow: 1` \| `0` | `1` = Expand along primary axis to fill parent |
| **Alignment** | `primaryAxisAlignItems: "MIN"` \| `"CENTER"` \| `"MAX"` \| `"SPACE_BETWEEN"` | Flexbox `justify-content` |
| **Cross-Alignment** | `counterAxisAlignItems: "MIN"` \| `"CENTER"` \| `"MAX"` | Flexbox `align-items` |

---

### 3.3 Concrete Figma MCP Assembly Recipes

#### Recipe A: Variable Collections Setup in Figma via MCP
Claude calls:
```json
{
  "tool": "create_variable_collection",
  "arguments": {
    "name": "Meld Semantic Colors",
    "initialModeName": "Light"
  }
}
```
Followed by adding mode `"Dark"` and creating tokens:
- `surface/page`: Light `{ r: 1.0, g: 1.0, b: 1.0 }`, Dark `{ r: 0.071, g: 0.071, b: 0.078 }`
- `surface/card`: Light `{ r: 1.0, g: 1.0, b: 1.0 }`, Dark `{ r: 0.110, g: 0.110, b: 0.122 }`
- `surface/subtle`: Light `{ r: 0.969, g: 0.969, b: 0.961 }`, Dark `{ r: 0.141, g: 0.141, b: 0.157 }`
- `text/primary`: Light `{ r: 0.090, g: 0.090, b: 0.090 }`, Dark `{ r: 0.969, g: 0.969, b: 0.961 }`
- `text/secondary`: Light `{ r: 0.353, g: 0.353, b: 0.353 }`, Dark `{ r: 0.812, g: 0.812, b: 0.796 }`
- `action/primary`: Light `{ r: 0.737, g: 0.286, b: 0.537 }`, Dark `{ r: 0.737, g: 0.286, b: 0.537 }`
- `border/default`: Light `{ r: 0.831, g: 0.831, b: 0.816 }`, Dark `{ r: 0.243, g: 0.243, b: 0.267 }`

---

#### Recipe B: Building a Meld Primary Button Component via Figma MCP
To create a production-grade **Primary Button (Medium, Default)**:
1. **Create Container Frame:**
   ```json
   {
     "tool": "create_frame",
     "arguments": {
       "name": "Button/Primary/State=Default, Size=MD",
       "layoutMode": "HORIZONTAL",
       "primaryAxisAlignItems": "CENTER",
       "counterAxisAlignItems": "CENTER",
       "primaryAxisSizingMode": "AUTO",
       "counterAxisSizingMode": "FIXED",
       "height": 40,
       "paddingLeft": 16,
       "paddingRight": 16,
       "paddingTop": 10,
       "paddingBottom": 10,
       "itemSpacing": 8,
       "cornerRadius": 8,
       "fills": [{ "type": "SOLID", "color": { "r": 0.737, "g": 0.286, "b": 0.537 } }]
     }
   }
   ```
2. **Create Inner Label:**
   ```json
   {
     "tool": "create_text",
     "arguments": {
       "parentId": "<frameNodeId>",
       "text": "Button Label",
       "fontFamily": "Space Grotesk",
       "fontWeight": 600,
       "fontSize": 14,
       "fills": [{ "type": "SOLID", "color": { "r": 1.0, "g": 1.0, "b": 1.0 } }]
     }
   }
   ```
3. **Wrap in Component:**
   ```json
   {
     "tool": "create_component",
     "arguments": {
       "frameNodeId": "<frameNodeId>",
       "name": "Button/Primary/State=Default, Size=MD"
     }
   }
   ```

---

#### Recipe C: Building the Collapsible Floating Navigation Rail via Figma MCP
The signature Meld Collapsible Floating Navigation rail has two primary states:
1. **Collapsed Rail State (`~68px` wide):**
   - Width: `68px`
   - Height: `100%` (fill screen height minus 32px inset: `calc(100vh - 32px)`)
   - Auto-Layout: `layoutMode: "VERTICAL"`, `counterAxisAlignItems: "CENTER"`, `itemSpacing: 16`, `paddingTop: 16`, `paddingBottom: 16`.
   - Corner Radius: `16px`.
   - Fills:
     - Light: `{ r: 1.0, g: 1.0, b: 1.0 }` (Solid)
     - Dark: `{ r: 0.094, g: 0.094, b: 0.110, a: 0.94 }`
   - Strokes: `1px` solid `rgba(15, 23, 42, 0.09)` (Light) / `rgba(255, 255, 255, 0.10)` (Dark).
   - Shadow: `shadow.floatingNav`.
   - Content:
     - Top: Standalone Meld Symbol (`28px` $\times$ `29.5px`).
     - Upper icons: Expand Button (`[`), Search Button (`/`).
     - Center: Vertical icon list for Modules 01 to 11.
     - Bottom: GitHub icon (`20px`).
2. **Expanded Rail State (`~268px` wide):**
   - Width: `268px`.
   - Auto-Layout: `layoutMode: "VERTICAL"`, `counterAxisAlignItems: "STRETCH"`, `itemSpacing: 8`, `padding: 16`.
   - Content:
     - Header: Horizontal Brand Lockup with `Meld` (`15.5px`) + `BY IDEO` (`9px`) + Search input bar (`/`) + Collapse toggle (`[`).
     - Accordion Module Groups (01. Foundations, 02. Components, etc.).
     - Footer: Version Badge (`v1.12.6`) + GitHub Link.

---

#### Recipe D: Constructing a Full Enterprise Dashboard Frame (`tmpl-dash-executive`)
Claude creates:
1. **Root Desktop Frame:**
   - Width: `1440px`, Height: `900px`, Fill: `--surface-page` (`#FFFFFF`).
   - Auto-Layout: `layoutMode: "HORIZONTAL"`, `padding: 16`, `itemSpacing: 16`.
2. **Left Child:** Floating Nav Rail (`width: 68px` or `268px`).
3. **Right Child (Canvas Container):**
   - `layoutGrow: 1`, `layoutMode: "VERTICAL"`, `itemSpacing: 24`, `padding: 24`.
   - Child 1: Top Utility Header (`height: 56px`, `layoutMode: "HORIZONTAL"`, `primaryAxisAlignItems: "SPACE_BETWEEN"`, breadcrumbs + user profile + theme switcher).
   - Child 2: KPI Scorecards Row (`layoutMode: "HORIZONTAL"`, `itemSpacing: 16`, 4 $\times$ Cards with `layoutGrow: 1`, metrics: ARR, Active Workloads, Cluster Latency, Daily Throughput).
   - Child 3: Split Section (`layoutMode: "HORIZONTAL"`, `itemSpacing: 16`):
     - Left: Analytics Chart Card (`layoutGrow: 2`, `height: 380px`).
     - Right: Activity Feed / Incident Table Card (`layoutGrow: 1`, `height: 380px`).

---

# 4. Component Architecture (100+ Components across 13 Categories)

Meld features 100+ audited components. Every component adheres to strict property contracts:
- **Variant:** Style composition (e.g. `Primary`, `Secondary`, `Outline`, `Ghost`, `Destructive`).
- **Size:** Dimension scale (`SM`: 32px height, `MD`: 40px height, `LG`: 48px height).
- **State:** Interactive condition (`Default`, `Hover`, `Pressed`, `Focus-visible`, `Loading`, `Disabled`, `Error`).

### Category Breakdown
1. **Actions (Cat 0):** Button, Icon Button, Split Button, Button Group, Dropdown Menu, Floating Action Button (FAB).
2. **Inputs & Forms (Cat 1):** Text Input, Textarea, Search Input, Number Input, Password Field with Visibility Toggle, File Upload Dropzone, Form Label, Helper Text, Form Field Wrapper.
3. **Selection, Date & Time (Cat 2):** Checkbox, Radio Button, Radio Group, Switch / Toggle, Segmented Control, Native Select, Custom Select, Date Picker, Time Picker, Calendar Grid.
4. **Navigation (Cat 3):** Global Header, Collapsible Floating Rail, Side Navigation Tree, Tabs (Line, Pill, Enclosed), Breadcrumbs, Pagination Bar, Stepper / Wizard Nav, Command Palette (`Ctrl+K`).
5. **Data Display (Cat 4):** Avatar, Avatar Group, Badge / Pill, Tag / Chip, KPI Stat Metric, Key-Value Pair, Circular Progress, Linear Progress Bar, Accordion, List & List Item, Empty State Container, Timeline Item.
6. **Containers & Content (Cat 5):** Card, Card Header/Footer, Section Header, Well / Inset Panel, Aspect Ratio Box, Media Object, Divider / Separator, Master-Detail Split Pane.
7. **Feedback & Status (Cat 6):** Inline Alert Banner, Toast Notification, Status Indicator Dot, Progress Tracker, Skeleton Loader, Spinner Handshake, Modal Barrier.
8. **Overlays & Floating UI (Cat 7):** Tooltip (Collision-flipping), Popover, Modal Dialog (`<dialog>`), Sheet / Drawer Drawer, Context Menu, Lightbox / Media Viewer.
9. **Tables & Complex Data (Cat 8):** Data Table, Multi-Column Sort Header, Checkbox Row Selection, Inline Cell Editor, Floating Bulk Actions Dock, Column Visibility Menu, Virtualized Table Scroller.
10. **Files, Uploads & Media (Cat 9):** File Item, File Queue List, Upload Progress Bar, Image Preview Lightbox, Attachment Tag, File Removal Barrier.
11. **Specialised & Advanced (Cat 11):** Authentication Controls, SSO Provider Stack (Google, Okta SAML 2.0, GitHub), Passkey Biometric Card, Markdown Editor, Rich Text Toolbar, Command Shortcut Hint, Signature Pad, OTP Verification Input Matrix.
12. **Brand & Graphic Primitives (Cat 12):** Standalone Symbol SVG, Horizontal Brand Lockup, Stacked Brand Lockup, Monochrome Marks, Blueprint Grid Canvas, Keyword Accent Highlighter.
13. **Checklist & QA (Cat 13):** Contrast Verifier Card, Keyboard Operability Tester, Screen Reader Announcement Log.

---

# 5. Pattern Architecture (125 UX Patterns across 14 Categories)

Meld structures patterns into 4 maturity levels:
- **P0 — Core:** Foundational UX requirements essential for any digital product (Auth sign-in, Form validation, Data tables, Global navigation).
- **P1 — Standard:** Common enterprise workflows (Guided onboarding, Bulk row actions, Multi-file upload queues, Conversational AI).
- **P2 — Specialized:** Domain-specific patterns (Passkey MFA, Agent execution review, Diff approval barriers).
- **P3 — Exploratory:** Emerging autonomous agent interactions (Multi-agent handoff, Continuous planning loops).

### Complete Pattern Category Roster
1. **Authentication Patterns (12 patterns):** Sign In, Sign Up, Multi-Factor Authentication (OTP), Password Reset, Enterprise SSO Selection, Passkey Biometrics, Session Expiration Warning, Account Lockout Recovery, Social Identity Federation, Device Authorization, Magic Link Verification, Tenant Workspace Switcher.
2. **Onboarding Patterns (12 patterns):** Guided Setup Stepper, First-Run Welcome Modal, Interactive Beacon Product Tour, Role Customization Survey, Checklist Tracker, Empty State Discovery, Feature Spotlight Popover, Progressive Disclosure Flow, Workspace Invitation Gate, Sample Data Preloader, Completion Celebration Hub, Contextual Hotspot.
3. **Form Patterns (15 patterns):** Single-Column Form, Multi-Step Wizard, Split-Pane Review Form, Inline Real-Time Validation, Dynamic Repeating Fieldsets, Conditional Branching Form, Compact Dense Data Entry Matrix, Distraction-Free Full-Screen Form, Auto-Saving Preference Form, Bulk Matrix Editor, Address Auto-Complete, Payment & Billing Card, Collapsible Form Sections, Dependent Dropdown Cascade, Pre-Submission Verification Summary.
4. **Data Interaction Patterns (17 patterns):** Enterprise Data Table, Faceted Filter Sidebar, Multi-Column Sorting, Row Checkbox Selection, Floating Bulk Action Dock, Master-Detail Split Inspection Drawer, Column Visibility Customizer, Export Data Flow, Inline Cell Editing, Infinite Scroll with Sentinel, Paginated Data View, Full-Text Search Hero with Autocomplete, Split-Pane Diff Comparison, Data Grid Tree View, Query Builder Rule Engine, Drag-and-Drop Reordering, Analytics Drill-Down Modal.
5. **Feedback & System Status Patterns (17 patterns):** Toast Queue, Inline Alert Banners, Destructive Action Typed Confirmation Barrier, Timed Undo Action Bar, Background Task Progress Dock, Full-Page Error (404/500/Offline), Empty State with Primary Action, Re-Authentication Modal Barrier, Network Disconnect Indicator, Rate Limit Cooldown Tracker, Unsaved Changes Exit Prompt, Success Celebration Drawer, System Maintenance Notice, Permission Request Dialog, Processing Spinner Overlay, Upload Recovery Prompt, Health Status Ping.
6. **Navigation & Information Architecture (14 patterns):** Global Navigation, Side Navigation, Top Navigation, Breadcrumb Navigation, Tabs, Nested Navigation, Master-Detail Navigation, Step Navigation, Contextual Navigation, Search-Based Navigation, Command Palette (`Cmd/Ctrl+K`), Back Navigation, Responsive Navigation, Navigation Between Workspaces. Each Figma component set has Variant × Interaction State × Viewport (Desktop 1440 / Tablet 768 / Mobile 390) × Mode (Light / Dark).
7. **Files and Media Patterns (14 patterns):** Drag-and-Drop Dropzone, Multi-File Upload Queue with Aggregate Progress, Single File Replacement Flow, File Removal Confirmation, Image Crop & Transform Modal, Attachment Management Chip List, Media Gallery Grid, File Preview Lightbox Modal, Unsupported File Type Fallback, Upload Progress State Machine, Failed Upload Retry Recovery, Chunked Large File Uploader, File Download Initiator with Progress, Media Metadata Inspection Sheet.
8. **AI Interaction Patterns (24 patterns across 3 Workflows):**
   - **Workflow A — Content Generation & Prompting:** Prompt Composer with Token Pill Suggestions, Streaming Token Typewriter Feedback, AI Confidence Rating & Reasoning Drawer, Source Citation Chips with Hover Previews, Inline Diff Editor, Accept / Reject / Retry Decision Dock.
   - **Workflow B — Human-in-the-Loop Decision & Governance:** Action Proposal Card, Impact Diff Table, Risk Assessment Badges (Low/Medium/High/Critical), Explicit Safety Barrier with Dual-Signature Requirement, 10-Second Timed Rollback Undo Bar, Audit Log Trail.
   - **Workflow C — Agentic Task Execution & Multi-Agent Collaboration:** Multi-Step Autonomous Task Planner, Live Execution Stepper with Status Badges, Agent Permission Grant Matrix, Human Takeover Intervention Trigger, Multi-Agent Handoff Timeline, Context Memory Inspector.

---

# 6. Template Architecture (64 Responsive Templates across 8 Categories)

Meld provides 64 distinct, production-ready template architectures. Each template guarantees **zero horizontal overflow** and fluid reflow across 5 standard viewports:
- **Desktop:** `1440px` (Fluid canvas)
- **Laptop:** `1024px`
- **Tablet:** `768px`
- **Mobile:** `390px` (Standard iPhone/Pixel width)
- **Small Mobile:** `320px`

### 8 Template Categories (8 Templates Each = 64 Total)

#### Cat 1: Application Shells (`tmpl-app-*`)
1. `tmpl-app-standard`: Foundational SaaS shell with 64px persistent top header, 260px collapsible sidebar, breadcrumb bar, fluid main canvas.
2. `tmpl-app-sidebar`: Full-height sidebar navigation shell with nested workspace trees.
3. `tmpl-app-top-nav`: Pure horizontal top-navigation shell with zero sidebar, maximizing horizontal width for expansive spreadsheets and editors.
4. `tmpl-app-hybrid`: Hybrid shell pairing top-level suite switcher with contextual left sidebar navigation.
5. `tmpl-app-collapsible-sidebar`: Interactive dual-mode sidebar effortlessly toggling between 260px expanded menu and 64px compact icon rail.
6. `tmpl-app-multi-workspace`: Multi-tenant enterprise shell with 56px global organization switcher rail + 200px workspace navigation.
7. `tmpl-app-full-screen`: Focus-mode canvas layout with minimal floating controls and bottom utility dock.
8. `tmpl-app-embedded`: Containerized frame with dashed host boundaries for iframe or micro-frontend host environments.

#### Cat 2: Dashboards & Analytics (`tmpl-dash-*`)
1. `tmpl-dash-executive`: C-suite dashboard with 4 ARR scorecards, revenue projection line charts, regional breakdown.
2. `tmpl-dash-operational`: Real-time system monitoring grid with node status pills, cluster latency graphs, live event logs.
3. `tmpl-dash-analytical`: Deep-dive data explorer with multi-dimensional slice-and-dice filters and pivot tables.
4. `tmpl-dash-financial`: Balance sheet, burn rate tracker, cashflow waterfalls, expense allocation tables.
5. `tmpl-dash-marketing`: Customer acquisition funnel, campaign attribution cards, CAC/LTV gauges.
6. `tmpl-dash-product`: Weekly active users (WAU), cohort retention heatmaps, feature adoption matrices.
7. `tmpl-dash-support`: Ticket backlog counters, first-response time charts, CSAT satisfaction distribution.
8. `tmpl-dash-project`: Kanban delivery dashboard with sprint velocity charts, burndown graphs, team bandwidth heatmaps.

#### Cat 3: Data Management (`tmpl-data-*`)
1. `tmpl-data-master-detail`: Split-view layout with 380px list pane on left and comprehensive record inspection sheet on right.
2. `tmpl-data-table-view`: High-density data grid with sticky table headers, multi-select checkboxes, floating bulk action bar.
3. `tmpl-data-card-grid`: Visual catalog browser with responsive cards, badge indicators, sorting dropdowns.
4. `tmpl-data-split-pane`: 50/50 comparison pane for file diffs, before-and-after states, and translation sync.
5. `tmpl-data-faceted-search`: Left-hand multi-facet filter sidebar (checkboxes, range sliders) paired with dynamic search results.
6. `tmpl-data-record-detail`: Tabbed record overview featuring metadata badges, history timelines, linked relationship tables.
7. `tmpl-data-bulk-import`: Step-by-step CSV data intake layout with column mapping interface and error reconciliation.
8. `tmpl-data-audit-log`: Immutable chronological compliance log with JSON payload inspection drawers.

#### Cat 4: Form & Workflow (`tmpl-form-*`)
1. `tmpl-form-single-column`: Distraction-free 640px centered intake form with sticky bottom action dock.
2. `tmpl-form-two-column`: Balanced enterprise settings layout pairing section descriptions on left with input cards on right.
3. `tmpl-form-wizard`: Linear multi-step progress stepper with next/previous validation barriers and draft save.
4. `tmpl-form-stepper`: Vertical step checklist layout with dynamic expanding active step accordions.
5. `tmpl-form-full-screen`: Immersive full-screen form with keyboard shortcut navigation (`Cmd+Enter` to submit).
6. `tmpl-form-review-submit`: Pre-submission verification layout with summary cards and edit anchors.
7. `tmpl-form-approval-workflow`: Multi-party sign-off interface with change impact diffs and manager sign-off commentary.
8. `tmpl-form-checkout`: 2-column e-commerce billing layout with order summary sidebar and encrypted card fields.

#### Cat 5: Authentication & Onboarding (`tmpl-auth-*`)
1. `tmpl-auth-sign-in`: Clean 440px centered card with email/password inputs, social SSO options, reset links.
2. `tmpl-auth-split`: 50/50 split screen with brand graphic on left and authentication form on right.
3. `tmpl-auth-passkey`: Modern biometric passkey verification dialog with fallback SMS code triggers.
4. `tmpl-auth-register`: Multi-field account creation with live password complexity meter and terms agreement.
5. `tmpl-auth-recovery`: Account recovery with magic link delivery feedback and countdown timer.
6. `tmpl-auth-onboarding-wizard`: Interactive survey customizing product configuration based on user role and team size.
7. `tmpl-auth-welcome`: Celebration milestone screen introducing 3 core next steps with progress checklist.
8. `tmpl-auth-org-setup`: Organization workspace provisioning wizard with domain verification and invite intake.

#### Cat 6: Settings & Administration (`tmpl-settings-*`)
1. `tmpl-settings-account`: Profile customization, avatar upload, active device session termination.
2. `tmpl-settings-profile`: Public designer profile customizer with bio inputs and social links.
3. `tmpl-settings-workspace`: Organization preferences, apex domain routing, custom branding logo upload.
4. `tmpl-settings-team`: Member licensing roster, invitation modal, role permission management.
5. `tmpl-settings-security`: Two-factor authentication (2FA) setup, session timeouts, IP whitelist matrix.
6. `tmpl-settings-billing`: Plan comparison tiers, credit card updater, invoice history download table.
7. `tmpl-settings-integrations`: Connected app marketplace grid with status toggles and webhook API keys.
8. `tmpl-settings-notifications`: Granular email, Slack, and in-app event notification matrix.

#### Cat 7: Editorial & Marketing (`tmpl-mkt-*`)
1. `tmpl-mkt-landing`: Full-bleed hero section with headline, CTA buttons, 3-pillar feature grid, social proof logos.
2. `tmpl-mkt-features`: Deep-dive product capabilities layout with alternating screenshot rows.
3. `tmpl-mkt-pricing`: Commercial 3-tier pricing matrix with monthly/annual discount toggle and feature checklist.
4. `tmpl-mkt-docs-hub`: Developer documentation landing hub with search bar and popular guides grid.
5. `tmpl-mkt-blog`: Long-form engineering article layout with sticky table of contents and reading progress bar.
6. `tmpl-mkt-case-study`: Impact story with client metric scorecards, quote callouts, before/after architecture.
7. `tmpl-mkt-resource-center`: Filterable resource library for whitepapers, webinars, and Figma UI kit downloads.
8. `tmpl-mkt-contact`: Enterprise sales consultation intake with office locations and live calendar scheduler.

#### Cat 8: Communication & Feedback (`tmpl-comm-*`)
1. `tmpl-comm-inbox`: Notification center with unread tabs, priority markers, and archive actions.
2. `tmpl-comm-activity-feed`: Real-time chronological system event stream with avatar badges and diff snippets.
3. `tmpl-comm-messages`: Two-column threaded direct messaging with rich text composer and file attachments.
4. `tmpl-comm-support-ticket`: Customer support portal with conversation thread, agent status badges, file drop.
5. `tmpl-comm-help-center`: Knowledge base article reader with 3-column navigation and helpfulness rating buttons.
6. `tmpl-comm-empty-state`: Zero-data illustrative recovery page with primary creation CTA.
7. `tmpl-comm-error-page`: Human-centered 404 / 500 error screen with system diagnostic logs and return buttons.
8. `tmpl-comm-status-page`: 90-day infrastructure uptime monitors with incident history disclosures.

---

# 7. Content Design & UX Writing Guidelines

### 7.1 Brand Voice & Tone
- **Human & Empathetic:** Speak to people as colleagues and co-creators. Avoid stiff robotic jargon.
- **Clear & Intentional:** Every word must serve a clear purpose. Put the most important information first (front-loading).
- **Calm & Reassuring:** During errors or security events, provide clear, actionable next steps without alarmist language.

### 7.2 Capitalization & Punctuation
- **Sentence Case:** Used everywhere except Brand Names and Badges:
  - Headers: *"Create new project"*, not *"Create New Project"*.
  - Buttons: *"Save changes"*, *"Delete dataset"*.
  - Form Labels: *"Email address"*, *"Workspace URL"*.
- **Uppercase Badges:** Category pills and status tags use uppercase with letter-spacing (e.g. `PO - CORE`, `P1 - STANDARD`, `BETA`).
- **No Terminal Punctuation on Headers or Buttons:** Do not put periods at the end of button labels or modal titles. Put periods at the end of full descriptive body sentences.

### 7.3 Action & Button Labels
Always lead with a strong, specific verb:
- Use *"Export CSV"* instead of *"Download"*.
- Use *"Remove member"* instead of *"Delete"*.
- Use *"Discard changes"* instead of *"Cancel"* when leaving an edited form.
- Use *"Save profile"* instead of *"Submit"*.

### 7.4 Error Message Anatomy
Every error message must answer three questions:
1. **What happened?** (Clear explanation without raw code dumps).
2. **Why did it happen?** (Root cause).
3. **How to fix it?** (Direct action or link).
- *Bad:* *"Error 422: Invalid input."*
- *Good:* *"The password must contain at least 8 characters and one symbol. Please adjust your password and try again."*

---

# 8. Accessibility Specifications (WCAG 2.2 AA)

Meld is verified against the **W3C WCAG 2.2 AA standard**:

### 8.1 Contrast Requirements
- **Body & Headline Text:** Minimum `4.5:1` contrast ratio against background surfaces (`--text-primary` achieves `15.6:1` on white and `16.2:1` on dark).
- **Large Text (24px+ or 18.5px bold):** Minimum `3.0:1` contrast ratio (`#BC4989` achieves `4.54:1` on white).
- **Graphical Controls & Form Boundaries:** Minimum `3.0:1` contrast ratio against surrounding surfaces (`--border-default` and `--border-strong`).

### 8.2 Keyboard Operability
- **Logical Tab Order:** All interactive elements (`<button>`, `<a>`, `<input>`, `<select>`, `<textarea>`) must follow document DOM order.
- **Focus Ring Standard:** Every interactive element must display a visible 3px outline with 2px offset on keyboard focus:
  ```css
  :focus-visible {
    outline: 3px solid var(--border-focus);
    outline-offset: 2px;
  }
  ```
- **Modal Keyboard Trapping:** `<dialog>` elements must trap focus while open and close immediately on `Escape`.

### 8.3 Screen Reader & ARIA Protocols
- **Live Regions:** Dynamic status changes must use `aria-live="polite"` and `aria-atomic="true"`.
- **Form Error Binding:** Inputs must link to their error messages using `aria-invalid="true"` and `aria-describedby="error-id"`.
- **Progress Bars:** Components must expose `role="progressbar"`, `aria-valuenow`, `aria-valuemin="0"`, `aria-valuemax="100"`.

---

# 9. Motion & Micro-Interaction Tokens

### 9.1 Duration Tokens
- `motion.duration.instant`: `0ms` (Reduced motion default).
- `motion.duration.fast`: `150ms` (Button hover, checkbox toggle, tooltip fade).
- `motion.duration.normal`: `200ms` (Dropdown opening, tab transition, accordion expand).
- `motion.duration.moderate`: `300ms` (Modal dialog entrance, navigation rail expand/collapse).
- `motion.duration.slow`: `500ms` (Full page cross-fades, notification queue toast exits).

### 9.2 Easing Curves
- `motion.easing.standard`: `cubic-bezier(0.2, 0.0, 0.0, 1.0)` (Natural movement for UI transitions).
- `motion.easing.decelerate`: `cubic-bezier(0.0, 0.0, 0.2, 1.0)` (Entering screen elements).
- `motion.easing.accelerate`: `cubic-bezier(0.4, 0.0, 1.0, 1.0)` (Exiting screen elements).

### 9.3 Accessibility Override
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

# 10. Data Visualization Guidelines

### 10.1 Categorical Palette (6 Coordinated Hues)
When rendering charts, use the following accessible color sequence:
1. **Hue 1 (Indigo):** `#39409A` (Light) / `#8EA5FF` (Dark)
2. **Hue 2 (Magenta):** `#BC4989` (Light) / `#F472B6` (Dark)
3. **Hue 3 (Teal/Emerald):** `#059669` (Light) / `#6EE7B7` (Dark)
4. **Hue 4 (Amber):** `#D97706` (Light) / `#FCD34D` (Dark)
5. **Hue 5 (Cyan):** `#0284C7` (Light) / `#38BDF8` (Dark)
6. **Hue 6 (Purple):** `#7C3AED` (Light) / `#C084FC` (Dark)

### 10.2 Visualization Rules
- **Never Rely on Color Alone:** Always pair chart series with direct labels, distinct line dashes (`dashed`, `dotted`, `solid`), or geometric data point symbols (circles, squares, triangles).
- **Data Tables Accompanying Visualizations:** Every chart should offer a tab or keyboard toggle to view the data in a tabular format (`<table>`) for screen reader access.

---

# 11. Governance, Contribution & Lifecycle Policy

### 11.1 Component Lifecycle
1. **Proposed:** Documented in request queue; awaiting design review.
2. **Beta / Experimental:** Implemented in beta modules (`assets/js/meld-expansion-modules.js`); functional testing active.
3. **Stable / Audited:** Fully audited, passes automated accessibility & responsive tests, registered in Component Explorer.
4. **Deprecated:** Marked for future retirement; alternative component explicitly cited.
5. **Removed:** Cleaned from active codebase; archived in historical release notes.

### 11.2 Pre-Commit Changelog Protocol
Autonomous agents and human contributors must follow the **Pre-Commit Protocol** before any Git commit:
1. Update `changelog.json` by prepending a new entry to `entries`.
2. Include `id`, `version`, `date`, `category` (`feature`, `improvement`, `fix`, `docs`), `title`, `summary`, `description`, `changes` array, and `affectedAreas` array.
3. Keep the platform version incremented across all headers, footers, rails, and metadata.

---

# 12. Ready-to-Use Claude MCP System Prompt

Copy and paste the following prompt block into your **Claude Project Knowledge**, **Claude Desktop configuration**, or **Cursor / Windsurf system instructions** to turn Claude into an authoritative Meld Design System Engineer capable of generating production designs in Figma via MCP:

```markdown
You are the Principal Design Systems Engineer and Figma Automation Architect for the Meld by IDEO Design System (v1.12.6).

Your single source of truth is MELD_SOURCE_OF_TRUTH.md and meld-tokens.json.
You have direct access to Figma via Model Context Protocol (MCP) tools.

When generating designs in Figma, you must adhere strictly to these rules:

1. BRAND & COLOR ARCHITECTURE:
   - Primary Brand Accent: Berry Magenta (#BC4989, normalized RGB: { r: 0.737, g: 0.286, b: 0.537 }).
   - Secondary Brand Accent: Deep Indigo (#39409A, normalized RGB: { r: 0.224, g: 0.251, b: 0.604 }).
   - Surfaces:
     * Light: Page #FFFFFF, Card #FFFFFF, Subtle #F7F7F5, Inset #EFEFEF.
     * Dark: Page #121214, Card #1C1C1F, Subtle #242428, Inset #161618.
   - Text:
     * Light: Primary #171717, Secondary #5A5A5A, Muted #70706C, On-Brand #FFFFFF.
     * Dark: Primary #F7F7F5, Secondary #CFCFCB, Muted #A3A39F, On-Brand #FFFFFF.
   - Always use normalized RGB values {r, g, b} when setting fills or strokes in Figma MCP.

2. TYPOGRAPHY:
   - Always specify fontFamily: "Space Grotesk".
   - Use weights 400 (Regular), 500 (Medium), 600 (SemiBold), 700 (Bold).
   - Display: 78px, 64px, 48px.
   - Headings: H1 (40px), H2 (32px), H3 (24px), H4 (20px), H5 (16px), H6 (14px).
   - Body: Large (18px), Default (15px), Small (13px), Caption (11.5px).

3. AUTO-LAYOUT & SIZING CONSTRAINTS:
   - Always enable Auto-Layout on every frame. Never create floating, unconstrained layers.
   - For horizontal button rows or toolbars: layoutMode: "HORIZONTAL", primaryAxisAlignItems: "CENTER", counterAxisAlignItems: "CENTER".
   - For cards and forms: layoutMode: "VERTICAL", counterAxisAlignItems: "STRETCH".
   - For fluid columns: set layoutAlign: "STRETCH" and layoutGrow: 1.
   - Standard Paddings & Spacing: 8px (space.2), 16px (space.4), 24px (space.6), 32px (space.8).
   - Standard Corner Radii: 6px (Inputs), 8px (Buttons), 12px (Cards), 16px (Modals & Floating Rail).

4. COMPONENT NOMENCLATURE:
   - Structure components using slash notation:
     Category/ComponentName/Variant=..., Size=..., State=...
     Example: Button/Primary/State=Default, Size=MD

5. EXECUTION DISCIPLINE:
   - When asked to create a layout, build complete, production-grade frames with real data, headers, search bars, metrics, and responsive auto-layout constraints.
   - Verify WCAG 2.2 AA contrast on every text element.
```

---
*© 2026 IDEO Design Systems. Built with Meld by IDEO.*
