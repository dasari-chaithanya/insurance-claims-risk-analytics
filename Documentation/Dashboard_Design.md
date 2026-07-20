# Dashboard Design & UX Decisions

This document outlines the design philosophy, visual layout, and user experience (UX) choices made during the development of the Power BI dashboard.

## 🎨 Design Philosophy
The primary goal was to create an "executive-ready" interface that avoids visual clutter while maximizing data-ink ratio. The design prioritizes:
- **Clarity over Complexity:** Using appropriate chart types that convey the message instantly.
- **Consistent Navigation:** Implementing a persistent left-hand or top navigation bar for seamless page switching.
- **Progressive Disclosure:** Using tooltips and drill-throughs to hide granular data until the user requests it.

## 📐 Layout Architecture
The dashboard utilizes a consistent grid layout across all pages:
1. **Top Banner:** Contains the page title, critical high-level KPI cards, and global date slicers.
2. **Left/Top Navigation:** Buttons linked to page navigation actions to simulate a web app experience.
3. **Main Content Area:** 
   - *Left/Top Side:* High-level summary charts (e.g., Donut charts, Bar charts).
   - *Right/Bottom Side:* Detailed granular data (e.g., Matrices, Scatter plots, Line charts for trend analysis).

## 🧭 Interactivity & Filtering
- **Cross-Filtering:** All visuals are set to cross-filter rather than highlight, providing a clearer view of exact numbers when exploring segments.
- **Bookmarks:** Used extensively to toggle between different views (e.g., switching between "Volume" and "Severity" on a single chart without consuming extra canvas space).
- **Custom Tooltips:** Report page tooltips were created to provide secondary context (e.g., hovering over a state on a map reveals the top 3 vehicle makes involved in claims in that state).

## 👁️ Accessibility
- **Color Contrast:** Ensured text and visual elements meet standard contrast ratios.
- **Categorical Colors:** Avoided using purely red/green combinations to accommodate color-blind users, favoring a color-blind-friendly categorical palette.
