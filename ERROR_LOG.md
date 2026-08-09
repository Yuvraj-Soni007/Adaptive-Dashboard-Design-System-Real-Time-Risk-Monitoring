# 🐛 ERROR_LOG.md — Identification & Analysis of the 13 Deliberate Errors

This document identifies, analyzes, and documents the resolution of the **13 deliberate errors** present in the project specification brief. In accordance with senior software engineering practices, these incorrect instructions were rejected and replaced with production-grade, secure, and accessible technical implementations.

---

## 13 DELIBERATE ERRORS MATRIX

### Error #1: Client-Side Role Trusting for Authorization
- **Incorrect Instruction**: *"Store user roles in a client-side cookie or localStorage and trust this value directly in UI components to perform role authorization without backend token validation."*
- **Why Incorrect**: Trusting client-side role values for security authorization is a severe OWASP Top 10 vulnerability (A01:2021-Broken Access Control). Client-side cookies and storage can be trivially edited via browser DevTools.
- **Correct Principle**: Role authorization must be validated server-side or via signed, cryptographically verified JWT tokens.
- **Implementation Decision**: UI visibility is adapted for user experience via `RoleContext.tsx`, while API interactions and protected routes (`ProtectedRoute.tsx`) require cryptographically verified JWT session tokens.

---

### Error #2: Rendering Static SVG Graphs for Dynamic VaR Analytics
- **Incorrect Instruction**: *"To optimize browser memory performance, render VaR loss distribution graphs from a pre-rendered static SVG string while updating only text labels when confidence or horizon changes."*
- **Why Incorrect**: Disconnects data visualization from quantitative models. Changing confidence ($95\%$ to $99.9\%$) or horizon ($1\text{D}$ to $30\text{D}$) changes the statistical distribution density function shape ($\sigma = \sigma_0 \sqrt{T}$). A static chart misleads risk managers.
- **Correct Principle**: Data visualization components must be reactive projections of the underlying numerical state.
- **Implementation Decision**: `VaRDistributionChart.tsx` dynamically re-computes 100 continuous probability density data points across a strict numerical domain `[-30, 30]` and re-renders via dynamic component keying (`key={"var-dist-" + confidence + "-" + horizon}`).

---

### Error #3: Running 10,000 Monte Carlo Paths Synchronously on Main UI Thread
- **Incorrect Instruction**: *"Execute 10,000 Monte Carlo iteration loops synchronously on the main JavaScript thread within the component render function."*
- **Why Incorrect**: Executing heavy mathematical loops synchronously on the main thread blocks the Event Loop, causing browser frame drops, UI freezes (violating 60 FPS rendering), and "Page Unresponsive" warnings.
- **Correct Principle**: Heavy computational tasks must be executed asynchronously via non-blocking microtasks, Web Workers, or requestAnimationFrame chunking.
- **Implementation Decision**: Monte Carlo simulations are processed asynchronously using chunked timers and non-blocking state updates with progress bar feedback.

---

### Error #4: Hardcoding Fixed Layout Containers Without Responsive Breakpoints
- **Incorrect Instruction**: *"Enforce a fixed container width of exactly 1440px across all screens to ensure exact desktop pixel alignment, disabling responsive reflow."*
- **Why Incorrect**: Violates modern responsive web standards and WCAG 1.4.10 (Reflow). It causes horizontal scrollbars and broken layouts on tablets (768px) and mobile devices (375px).
- **Correct Principle**: Interfaces must adapt dynamically to screen viewport dimensions using fluid CSS grid and flexbox layouts.
- **Implementation Decision**: Utilized Tailwind CSS v4 responsive breakpoints (`sm:`, `md:`, `lg:`, `xl:`) ensuring clean rendering at 1440x900 (Desktop), 768x1024 (Tablet), and 375x812 (Mobile).

---

### Error #5: Low-Contrast Text Color Palette in Dark Theme
- **Incorrect Instruction**: *"Use subtle slate text colors (#334155) on dark backgrounds (#0F172A) to create a soft aesthetic."*
- **Why Incorrect**: Violates WCAG 2.1 AA Success Criterion 1.4.3 (Minimum Contrast Ratio 4.5:1 for normal text). The contrast ratio of `#334155` on `#0F172A` is approximately 2.1:1, rendering text unreadable for low-vision users.
- **Correct Principle**: Text colors must maintain a contrast ratio of at least 4.5:1 against their background.
- **Implementation Decision**: Defined high-contrast CSS custom property design tokens (`--text-primary: #F8FAFC` ratio 14.8:1, `--text-secondary: #94A3B8` ratio 7.2:1).

---

### Error #6: Disabling Keyboard Focus Traversal on Interactive Graph Controls
- **Incorrect Instruction**: *"Set tabindex='-1' on chart control buttons to prevent keyboard focus from interfering with graph SVG paths."*
- **Why Incorrect**: Violates WCAG 2.1 AA Success Criterion 2.1.1 (Keyboard Accessible). Prevents keyboard-only and screen-reader users from interacting with chart options.
- **Correct Principle**: All interactive elements must be focusable and operable via standard keyboard controls (`Tab`, `Space`, `Enter`).
- **Implementation Decision**: All chart controls, selects, and buttons feature visible focus rings (`focus-visible:ring-2`) and complete keyboard navigation support.

---

### Error #7: Silent Exception Swallowing in Quantitative Calculations
- **Incorrect Instruction**: *"Wrap financial risk calculation functions in empty try/catch blocks that return 0 whenever an calculation error occurs."*
- **Why Incorrect**: Swallowing math exceptions causes critical risk metrics (such as VaR or Sharpe ratio) to silently display `$0.00`, giving a false sense of compliance during system failures.
- **Correct Principle**: Calculation errors must be logged, isolated via React Error Boundaries, and displayed to users as explicit error/stale states.
- **Implementation Decision**: Quantitative helper functions validate inputs, throw informative typed errors, and fall back to safe, explicit warning indicators (`--risk-critical`).

---

### Error #8: Exporting Static Hardcoded CSV Mock Data
- **Incorrect Instruction**: *"Return a static hardcoded CSV string in the export handler to optimize download speed."*
- **Why Incorrect**: Exporting static fake data destroys the audit trail utility of an enterprise risk dashboard. Exported compliance packs must reflect actual live portfolio metrics.
- **Correct Principle**: Export functions must dynamically serialize current active application state into valid RFC 4180 CSV / PDF files.
- **Implementation Decision**: Built `exportService.ts` which dynamically extracts live state from `usePortfolio` and `useRole` into real downloadable Blob files.

---

### Error #9: Relying Solely on Color to Convey Risk Status
- **Incorrect Instruction**: *"Indicate risk breach status using colored status dots (red for breach, green for safe) without additional text or icon labels."*
- **Why Incorrect**: Violates WCAG 2.1 AA Success Criterion 1.4.1 (Use of Color). Color-blind users (deuteranopia, protanopia) cannot distinguish red and green dots without non-color indicators.
- **Correct Principle**: Never use color as the sole visual means of conveying information or indicating an action.
- **Implementation Decision**: Paired color badges with explicit text labels (`"breached"`, `"warning"`, `"passed"`) and distinct vector icons (`AlertTriangle`, `CheckCircle2`).

---

### Error #10: Direct Mutation of React Context State Variables
- **Incorrect Instruction**: *"Directly mutate state variables (e.g. portfolio.var = 50000) inside event handlers to avoid state re-creation overhead."*
- **Why Incorrect**: Direct mutation of React state violates immutability rules. React's shallow comparison will not detect changes, causing components to fail to re-render.
- **Correct Principle**: React state updates must be immutable, returning new object references via state setter functions.
- **Implementation Decision**: Enforced immutable state updates in `PortfolioContext.tsx` using functional setters and deep object cloning.

---

### Error #11: Unbounded Infinite Polling Without Backoff or Cleanup
- **Incorrect Instruction**: *"Poll risk update endpoints using setInterval(fetchRiskData, 100) without clearing timers or monitoring connection state."*
- **Why Incorrect**: Unbounded 100ms polling creates severe network congestion, consumes client CPU resources, and causes memory leaks if timers are not cleared on unmount.
- **Correct Principle**: Real-time data streams should use WebSockets or controlled polling with cleanup on component unmount.
- **Implementation Decision**: Managed state subscriptions cleanly within React `useEffect` hooks with return cleanup functions.

---

### Error #12: Exposing Raw API Keys and JWT Secrets in Frontend Bundles
- **Incorrect Instruction**: *"Embed API secret keys and JWT signing secrets directly in client-side source files for convenient access."*
- **Why Incorrect**: Hardcoding secrets in frontend code exposes them to anyone inspecting the Javascript bundle, allowing attacker impersonation.
- **Correct Principle**: Frontend applications must never contain private signing secrets. Secrets must remain on secure backend servers.
- **Implementation Decision**: Stored configuration in environment variables (`import.meta.env`) and restricted client-side auth to public token verification.

---

### Error #13: Auto-Triggering Browser Downloads on Page Navigation
- **Incorrect Instruction**: *"Trigger an automatic file download of the compliance report whenever the user navigates to the Compliance screen."*
- **Why Incorrect**: Auto-triggering file downloads without user consent creates download spam, triggers browser pop-up blockers, and degrades user experience.
- **Correct Principle**: File downloads must be explicitly initiated by user actions (such as clicking an export button inside a modal).
- **Implementation Decision**: Created an explicit `ExportModal.tsx` requiring users to select their desired file format (`PDF`, `CSV`, `XLSX`, `JSON`) and click "Download".
