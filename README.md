# Aegis Risk — Adaptive Dashboard Design System & Real-Time Risk Monitoring

> Production-Grade Enterprise Financial Risk Monitoring Dashboard & Design System built for Zetheta Internship Submission.

[![React 19](https://img.shields.io/badge/React-19.0-61dafb.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178c6.svg)](https://www.typescriptlang.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4.0-38bdf8.svg)](https://tailwindcss.com/)
[![WCAG 2.1 AA](https://img.shields.io/badge/WCAG-2.1%20AA-success.svg)](https://www.w3.org/WAI/WCAG2AA-Conformance)

---

## 🌟 Overview & Highlights

**Aegis Risk** is an enterprise-grade UI/UX Dashboard Design System and frontend risk analytics engine tailored for institutional financial risk managers, senior portfolio managers, quantitative analysts, and compliance officers. Inspired by platforms such as Bloomberg Terminal (modernized UI), Stripe Dashboard, Linear, Vercel, and Figma.

### Core Features:
- 📊 **Real-Time Value at Risk (VaR) & CVaR (Expected Shortfall)** distribution curves.
- 📐 **Options Sensitivity (Greeks) Multi-Axis Profile** (Delta, Gamma, Vega, Theta).
- 📉 **Peak-to-Trough Drawdown Analysis** & recovery episode tracking.
- 🗺️ **Asset Class x Sector Risk Concentration Heatmap**.
- 🧪 **Macro Scenario Stress Testing Engine** (2008 Financial Crisis, COVID-19, Rate Hikes, Custom Shocks).
- 👤 **Dynamic 4-Persona Role Switcher** (CRO, Portfolio Manager, Risk Analyst, Compliance Officer).
- ⌨️ **Cmd+K Command Palette Modal** for keyboard navigation.
- 🔔 **Real-Time Risk Alert Drawer** with active limit breach feeds.
- ♿ **WCAG 2.1 AA Compliant** with screen reader support, keyboard focus rings, and skip links.

---

## 🚀 Tech Stack

- **Core**: React 19 + TypeScript + Vite
- **Styling**: TailwindCSS v4 + CSS Variables (Design Tokens) + `clsx` + `tailwind-merge`
- **Animation**: Framer Motion
- **Icons**: Lucide Icons (`lucide-react`)
- **Data Visualization**: Recharts
- **Form System**: React Hook Form + Zod
- **Routing**: React Router DOM (v7)

---

## 📁 Scalable Project Structure

```
src/
├── app/                  # Application router & root component
├── tokens/               # Design tokens (Colors, Typography, Spacing, Radius, Shadows, Motion)
├── components/
│   ├── core/             # Base design system primitives (Button, Input, Select, Checkbox, Slider, Table, Badge, Typography, Grid)
│   ├── charts/           # Financial visualizations (VaR, Greeks, Drawdown, Heatmap, Allocation, Stress Testing)
│   ├── navigation/       # Sidebar, Topbar, CommandPalette, NotificationDrawer, Breadcrumbs
│   └── dashboard/        # Shell layout, KpiCards, WatchlistPanel, ActivityFeedPanel
├── contexts/             # State providers (RoleContext, RBAC, Risk feeds)
├── pages/                # 7 Full Risk Monitoring Screens
├── utils/                # Financial calculators & mock data generators
└── index.css             # Root CSS Custom Properties & Design Tokens
```

---

## 🛠️ Quick Start & Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/zetheta-submission/aegis-risk.git
cd aegis-risk

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Production build & type check
npm run build
```

---

## 📖 Complete Documentation Suite

- 🎨 [Design System & Tokens Guide](file:///c:/Users/Yuvraj/Desktop/Zencoder/docs/DESIGN_SYSTEM.md)
- 🏗️ [Project Architecture & Directory Layout](file:///c:/Users/Yuvraj/Desktop/Zencoder/docs/ARCHITECTURE.md)
- ♿ [WCAG 2.1 AA Accessibility Guidelines](file:///c:/Users/Yuvraj/Desktop/Zencoder/docs/ACCESSIBILITY.md)

---

## 📄 License & Attribution

Submitted for Zetheta Internship Assessment. Developed with production-ready standards.
