# PatternFly Figma Quick Start (Frodo UI)

Quick start for designing Frodo screens in Figma with PatternFly 6 and implementing them in this repo.

## Scope

- Design tool: Figma (official PatternFly 6 design kit)
- Code target: `src/main/webui/` (React 19 + Vite 6 + PatternFly 6, served by Quinoa)
- No official PatternFly drag-and-drop app builder; workflow is Figma design -> React implementation.

## 1. Prerequisites

### Accounts / tools
- Figma account (editor access for team work).
- Browser or Figma desktop app.
- Local dev tools for implementation: Java 25+, Docker (Firebird), Node not required manually (Quinoa downloads Node).

### Repo references (read before designing)
- `README.md` — product/features.
- `docs/UI_IMPLEMENTATION_PLAN.md` — existing UI direction.
- `src/main/webui/package.json` — actual UI deps (PatternFly 6, React 19, Vite 8 config present).
- `src/main/webui/src/App.js` — routes.
- `src/main/webui/src/components/layout/Sidebar.jsx` — navigation structure.

## 2. Set up PatternFly in Figma

1. Open PatternFly design kit:
   - https://www.patternfly.org/get-started/design
   - https://figma.com/@patternfly
2. Duplicate/install PatternFly 6 files into your Figma workspace:
   - Components / styles / tokens library
   - Patterns & extensions / demos (as available in community files)
3. Install PatternFly fonts (Red Hat Text/Display):
   - https://github.com/RedHatOfficial/RedHatFont (install TTF files)
4. Create a new Figma design file for Frodo, e.g. `Frodo UI (PF6)`.
5. Enable/use the PatternFly 6 library in that file (Assets/Libraries).
6. Confirm token/variable usage is available (PF6 uses design tokens/variables).

Notes:
- Red Hat employees may get auto-updates in Red Hat workspace.
- Community copy: manual updates (re-check Figma community page).

## 3. Create Frodo design structure in Figma

Create pages:
- `00 Cover` — goal, owners, links, version/date.
- `01 Foundations` — used tokens, typography, spacing, color modes, icon rules.
- `02 Layout` — app shell (masthead/sidebar/content), responsive breakpoints.
- `03 Screens` — one frame per route/screen.
- `04 Components` — Frodo-specific composites (cards/forms/tables) built from PF components.
- `05 Handoff` — redlines/notes, interaction states, API/data mapping.

Suggested frame baseline:
- Desktop: 1440x900 (primary)
- Tablet: 768px width
- Mobile: 390px width (only for flows that must work small)

## 4. Map Frodo routes to Figma screens

Design one main frame per route (from `src/main/webui/src/App.js`):

| Route | Screen | Primary PF patterns/components |
|---|---|---|
| `/` | Dashboard | Page, Cards, Grid, Charts placeholders, Alert/Spinner/EmptyState |
| `/devices` | Devices list | Toolbar, Table, Pagination, Button, Modal, EmptyState |
| `/devices/:id` | Device detail | DescriptionList, Tabs, Card, Drawer/Modal |
| `/devices/:id/metrics` | Metrics config | Form, Select, Switch, Table, ActionList |
| `/metrics-docs` | Metrics docs | SearchInput, Table/Expandable, Label |
| `/grafana` | Grafana links/embed view | PageSection, Card, List, External link actions |
| `/gpio` | GPIO control | Card, Switch, Form, Alert, Status labels |
| `/solar-api` | Solar API status | DescriptionList, Card, Refresh action, Alert |
| `/cost-control` | Cost control | Tabs, Table, Form, Modal, Date/Number inputs |
| `/settings` | Settings | Form sections, Switch/TextInput/NumberInput, Buttons |
| `/about` | About | DescriptionList/Card |
| `*` | Not found | EmptyState |

Navigation must match `Sidebar.jsx` labels/icons/order.

## 5. Design workflow (complete)

### Step A — Define user task
For each screen, write:
- User goal (one sentence)
- Primary action
- Data shown (API source)
- Error/empty/loading states

### Step B — Start from PatternFly layout
1. Place `Page` structure: masthead + sidebar + main content.
2. Reuse Frodo shell decisions:
   - Sidebar nav groups/items same as app.
   - Page title + breadcrumb/action area per screen.
3. Use PF spacing/layout tokens (no ad-hoc pixel values when token exists).

### Step C — Compose with PF components
- Prefer existing PF components/variants before custom UI.
- Use Auto Layout for responsive behavior.
- Define component states: default, hover, focus, active, disabled, loading, error, empty.
- For tables/forms: include validation, long text, no-data, permission/disabled cases.

### Step D — Model real Frodo data
Use realistic values from domain:
- Device: host/port/unitId/enabled/deviceType.
- Metrics: parameter name, unit, interval, last value, timestamp.
- Cost control: EUR/ct/kWh/kWh values, tariff windows, fixed/grid fees.
- GPIO: pair name, output state, assignment.

### Step E — Interaction notes
For each interactive element add Figma note:
- Trigger
- API call (`/api/...`)
- Success/failure UI
- Optimistic update? (usually no; follow existing React Query behavior)

### Step F — Review
Checklist before handoff:
- PF6 components/tokens used consistently.
- All routes/states covered.
- Accessibility: contrast, focus visible, labels, keyboard flow, table headers.
- Responsive behavior defined.
- Copy matches domain terms (Modbus/SunSpec/GPIO/Cost Control).

## 6. Handoff package (Figma -> dev)

For each screen provide:
- Figma frame link.
- Component names/variants used.
- Token names for custom spacing/color/typography.
- Content rules (empty/loading/error text).
- API mapping table:

```text
UI field/action -> endpoint -> request/response field -> validation
```

Example:
```text
"Refresh prices" button -> POST /api/market-prices/refresh -> 202/200 -> show success/error toast
```

## 7. Implement in Frodo (code workflow)

### Step A — Run app
```bash
docker compose up -d firebird
./scripts/setup-firebird-docker.sh   # first time only
./gradlew quarkusDev
```
App: http://localhost:8082 (Quarkus + Quinoa dev).

### Step B — Locate code
- Routes: `src/main/webui/src/App.js`
- Shell: `src/main/webui/src/components/layout/AppShell.jsx`, `Header.jsx`, `Sidebar.jsx`
- Pages: `src/main/webui/src/pages/*.jsx`
- Shared UI: `src/main/webui/src/components/`
- API/hooks/stores: `src/main/webui/src/services/`, `hooks/`, `stores/`

### Step C — Implement by screen
1. Reuse existing PF component/pattern already used in codebase.
2. Keep route/path and nav label consistent.
3. Wire data with existing React Query/API layer.
4. Add loading/empty/error states.
5. Keep styling PF-first; avoid custom CSS unless needed.

### Step D — Verify
```bash
./gradlew test
./gradlew build
```
Manual UI check:
- Desktop + narrow width.
- Keyboard navigation/focus.
- Main flow + error/empty states.
- No console errors.

## 8. Definition of done

- Figma frame approved for screen/state coverage.
- Implementation matches approved frame (layout, states, copy, interactions).
- Uses PatternFly 6 components/tokens; no accidental new UI library.
- Tests/build pass (`./gradlew test`, `./gradlew build`).
- Changes summarized for review (no commit without explicit approval).

## 9. Useful links

- PatternFly design start: https://www.patternfly.org/get-started/design
- PatternFly Figma community: https://figma.com/@patternfly
- PatternFly components: https://www.patternfly.org/components/all-components
- PatternFly patterns: https://www.patternfly.org/patterns/overview
- PatternFly tokens: https://www.patternfly.org/tokens/about-tokens
- Red Hat font: https://github.com/RedHatOfficial/RedHatFont
