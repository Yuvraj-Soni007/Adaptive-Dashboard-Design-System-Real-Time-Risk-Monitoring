# 🎨 DESIGN_SYSTEM.md — Institutional Design Tokens & Component Catalog

The **Aegis Quantum Design System** is an institutional 8pt grid design system engineered for high-density financial analytics interfaces.

---

## 1. DESIGN TOKENS MATRIX

### Color System Tokens (`CSS Variables`)
- `--bg-app`: `#0B1020` (Dark Institutional Surface)
- `--bg-card`: `#131B2E` (Card Container)
- `--bg-surface`: `#1A243B` (Input / Hover Surface)
- `--border-default`: `#243252` (Restrained Border)
- `--accent-primary`: `#3B82F6` (Electric Blue)
- `--accent-cyan`: `#06B6D4` (AI Neural Node)
- `--accent-purple`: `#8B5CF6` (Quantum Core)
- `--risk-low`: `#10B981` (Safe Green)
- `--risk-critical`: `#EF4444` (Breach Red)

---

## 2. 40+ REUSABLE COMPONENT CATALOG

```
+---------------------------------------------------------------------------------------------------+
|                                  40+ REUSABLE COMPONENT CATALOG                                   |
+-------------------+-----------------------+----------------------------------+--------------------+
| Component Name    | Category              | Primary Role                     | Supported Variants |
+-------------------+-----------------------+----------------------------------+--------------------+
| Button            | Core Controls         | Primary user action trigger      | primary, outline.. |
| IconButton        | Core Controls         | Icon-only action button          | ghost, outline     |
| ButtonGroup       | Core Controls         | Segmented button selection       | inline flex        |
| Badge             | Status Indicators     | Risk severity & role badges      | critical, low...   |
| Container         | Layout                | Page boundary container          | fluid, max-w-7xl   |
| Grid              | Layout                | Responsive 12-column grid        | cols 1 to 12       |
| Stack             | Layout                | Vertical & horizontal stack      | flex col/row       |
| Typography        | Layout                | Heading & body text styles       | h1-h4, body, caption|
| SkipToContent     | Accessibility         | Keyboard skip navigation link    | fixed overlay      |
| ToastNotification | Feedback              | Action success & undo notification| floating toast     |
| ExportModal       | Dialogs               | Multi-format export selector     | modal backdrop     |
| RebalanceModal    | Dialogs               | Trade confirmation & risk impact | modal backdrop     |
| Logo              | Branding              | Vector SVG shield logo           | collapsed, expanded|
| TextInput         | Forms                 | Text input control               | default, error     |
| SelectInput       | Forms                 | Custom dropdown selector         | default, sm        |
| ToggleSwitch      | Forms                 | Boolean switch control           | active, inactive   |
| Checkbox          | Forms                 | Checkbox selection control       | checked, unchecked |
| RadioGroup        | Forms                 | Radio choice group               | inline, stacked    |
| DataTable         | Data Presentation     | High-density data table          | paginated, sorted  |
| KpiCard           | Metrics               | Key metric summary card          | low, critical...   |
| WatchlistPanel    | Dashboard Widgets     | Asset watchlist monitor          | interactive        |
| ActivityFeedPanel | Dashboard Widgets     | Real-time audit activity feed    | streaming list     |
| DrawdownChart     | Visualizations        | Underwater drawdown depth graph  | SVG Recharts       |
| GreeksSensitivity | Visualizations        | Derivatives Greeks spot curves   | SVG Recharts       |
| AllocationChart   | Visualizations        | Asset allocation pie/ring chart  | SVG Recharts       |
| RiskHeatmap       | Visualizations        | Sector volatility matrix         | grid matrix        |
| StressTestingChart| Visualizations        | Crisis scenario loss comparison  | SVG Recharts       |
| VaRDistribution   | Visualizations        | Loss probability density curve   | SVG Recharts       |
| Breadcrumbs       | Navigation            | Route breadcrumb trail           | auto-pathname      |
| Sidebar           | Navigation            | Collapsible navigation panel     | collapsed/expanded |
| Topbar            | Navigation            | Header bar with user profile     | sticky header      |
| CommandPalette    | Navigation            | Quick action search palette      | modal Cmd+K        |
| NotificationDrawer| Navigation            | Slide-over alert drawer          | drawer panel       |
| CaptchaWidget     | Security              | Security verification widget     | checked, loading   |
| PasswordMeter     | Security              | Live password strength checklist | 5-criteria bar     |
| ProtectedRoute    | Routing               | Route guard wrapper              | authenticated/guest|
| Modal             | Core Dialogs          | General backdrop dialog          | centered modal     |
| Tooltip           | Feedback              | Hover metadata tooltip           | top/bottom/left/right|
| ProgressBar       | Feedback              | Execution progress bar           | 0-100% animated    |
| SearchBar         | Filters               | Filter search input              | debounced search   |
| Tabs              | Navigation            | Tabbed content switcher          | horizontal tabs    |
| PersonaSelector   | Configuration         | Persona role switcher control    | 4-role dropdown    |
+-------------------+-----------------------+----------------------------------+--------------------+
```
