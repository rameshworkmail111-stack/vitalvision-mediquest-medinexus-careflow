# MediNexus AI — CareFlow Role-wise Prototype

**Team:** VitalVision  
**Competition:** MediQuest AI 2027 — Challenge 03: CareFlow  
**Project:** MediNexus AI — CareFlow

## Run the prototype
1. Extract this ZIP.
2. Open `index.html` in a modern browser.
3. Select Hospital Administrator, OPD Manager or Command Centre Manager from **View as**.
4. Explore the role-specific navigation, facility/horizon selectors, scenario cards and CareFlow Copilot demo.

No Node.js installation or build step is required. Alternatively run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Included
- Three role-based dashboard experiences.
- Role-specific navigation and KPI cards.
- Demand forecast visualization with uncertainty-band concept.
- Department capacity snapshot and resource utilization.
- Operational risk alerts.
- Scenario comparison and simulated approval interactions.
- CareFlow Copilot interaction placeholder.
- Responsive layout for desktop and mobile.

## Important prototype limitations
This is a **frontend-only interaction prototype**. All displayed metrics are illustrative sample values, not real or validated hospital data. There is no FastAPI backend, PostgreSQL database, trained LightGBM model, OR-Tools optimizer, SimPy simulation, Gemini API connection, authentication or server-side RBAC. Buttons that appear to approve or submit scenarios only show local demo feedback; they do not change real hospital operations. English/Telugu selection, PDF/CSV exports and live notifications are UI concepts for later implementation.

## Agreed target technology direction
React + Tailwind CSS + Recharts; FastAPI; PostgreSQL; LightGBM; Google OR-Tools; SimPy; Gemini API; LangGraph; LangChain.

## Suggested next updates
1. Confirm screen-level functional requirements and permissions.
2. Define synthetic data contracts and database schema.
3. Finalize API contracts.
4. Implement authentication and server-side RBAC.
5. Connect forecasting, capacity, optimization and simulation services.
6. Integrate Gemini Copilot with controlled tools and human-triggered actions.

**VitalVision · MediQuest AI 2027**
