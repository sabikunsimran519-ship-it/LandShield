# LandShield — Citizen Pre-Purchase Land Risk Screening

**Understand the risks before you buy the land.**

LandShield is a citizen-focused web application prototype developed for preliminary land-purchase risk screening in Bangladesh. It organizes available land information, rule-based risk indicators, document checks, mutation history, location context, recommended actions, and screening reports in a single interface.

- **Hackathon:** LandTech Innovation Hackathon 2026
- **Problem Statement:** P5 — Citizen Pre-Purchase Verification
- **Project Type:** Civic-tech / GovTech prototype
- **Interface Languages:** Bangla and English
- **Repository:** https://github.com/sabikunsimran519-ship-it/LandShield

> **Important Notice:** The current prototype uses synthetic demonstration records. It does not verify ownership against live government databases, authenticate legal documents, or guarantee that a property is safe to purchase. LandShield is a decision-support screening tool, not an official verification service or a substitute for legal advice.

---

## 1. Problem Statement

Land is a valuable asset for families and businesses in Bangladesh. Before purchasing land, prospective buyers may need to review ownership information, dag and khatian references, mutation status, document consistency, possible disputes, khas-land concerns, and acquisition-related information.

These checks can involve different documents and processes. For non-expert buyers, understanding the available information and identifying issues that require further verification can be difficult.

LandShield addresses this decision-support gap by organizing potential risk indicators, explaining important warnings, and presenting practical next steps in one citizen-friendly interface.

## 2. Proposed Solution

LandShield provides a structured workflow for preliminary land-risk screening.

Users can search supported land reference IDs, inspect available land details, review five categories of risk, examine document-related checks, view mutation history, explore map-based location context, test hypothetical scenarios, and review a printable screening report.

The system combines an overall risk score with category-level explanations and recommended actions. Critical warnings may affect the final screening outcome even when the numerical score falls within the Medium range.

The current prototype demonstrates this workflow using two synthetic records, DEMO-001 and DEMO-002.

## 3. Key Features

### 3.1 Dashboard and Navigation
- Central dashboard with service cards and quick navigation.
- Land reference search for existing demonstration records.
- Summary of the selected record's risk status and important warnings.
- Citizen-focused interface with concise summaries.

### 3.2 Check Your Land Form
- Form fields for district, upazila, mouza, dag number, khatian number, land area, area unit, and land type.
- Required-field indicators for entering land information.
- A starting point for future user-provided land-data workflows.

**Current limitation:** Submitting this form does not create a new verified land record or perform official verification. The backend currently screens the supported demonstration records.

### 3.3 Five-Category Risk Screening
The rule-based screening engine evaluates five configured categories:

1. **Ownership Risk** — Ownership-related information and mutation status.
2. **Document Risk** — Missing or invalid recorded identifiers and land details.
3. **Dispute Risk** — Dispute indicators represented in the selected record.
4. **Khas Land Risk** — Khas-land status represented in the selected record.
5. **Acquisition Risk** — Acquisition-related status represented in the selected record.

The system calculates an overall score and assigns a LOW, MEDIUM, or HIGH score category. Critical warnings can independently trigger a more serious final screening outcome.

### 3.4 Explainable Risk Details and Recommended Actions
- Expandable details for supported risk categories.
- Explanations of why a configured risk indicator was raised.
- Critical-risk warnings and screening summaries.
- Practical next steps, such as checking original records or independently confirming dispute status.
- A clear distinction between the numerical score and the final screening recommendation.

### 3.5 Document and Land-Field Screening
- Checks for recorded ownership, mutation status, dag number, khatian number, and land area.
- Field-level status messages and missing-information warnings.
- Additional details where information is available.
- Clear indications when further verification is required.

**Current limitation:** These checks evaluate information stored in LandShield. They do not authenticate original deeds, certify ownership, or establish the legal validity of a document.

### 3.6 2D Map and Map Layers
- Map-based display of available location information.
- Leaflet-based map interface.
- OpenStreetMap street-map tiles.
- Optional Esri World Imagery layer.
- Approximate coordinates and illustrative boundary information for the demonstration record.

### 3.7 3D-Style Parcel Visualization
- Illustrative parcel-style view with buildings, a road, and surrounding context.
- Visual layer controls and orientation elements where implemented.
- A visual aid for understanding the prototype's land-screening interface.

**Current limitation:** The 3D-style parcel visualization is illustrative. It must not be interpreted as an official cadastral map, surveyed boundary, or verified terrain model.

### 3.8 Mutation-History Timeline
- Timeline of available mutation-related events.
- Event dates, statuses, and descriptions.
- Expandable event details.
- Warnings when information requires independent confirmation.

The timeline represents synthetic demonstration history, not verified ownership transfers or official mutation records.

### 3.9 What-If Risk Simulator
- Hypothetical dispute-status scenarios.
- Hypothetical mutation-status scenarios.
- Comparison of the current and simulated screening results.
- Explanation of potential score changes.

The simulator recalculates screening results using temporary scenario values. It does not change the stored record or prove that a dispute has been resolved or mutation completed.

### 3.10 Screening Report and PDF Output
- Consolidated land information and screening summary.
- Overall score and category-level risk results.
- Available mutation-history and document-screening information.
- Recommended next steps and important warnings.
- Browser print and save-to-PDF workflow.

### 3.11 Bangla/English and Display Themes
- Bangla and English interface switching.
- Light and dark display themes.
- Citizen-friendly summaries and explanations.
- Land-terms guidance to help users understand selected land-related terminology.

### 3.12 Responsive Interface
The interface is designed to adapt to different screen sizes. Layout, overflow, map behavior, and accessibility should continue to be tested across target desktop and mobile browsers.

---

## 4. System Architecture

LandShield uses a lightweight, multi-component web architecture:

**Browser UI → Node.js HTTP Server / API Proxy → Flask REST API → SQLite Database**

### Component Responsibilities

| Component | Technology | Responsibility |
|---|---|---|
| User interface | HTML5, CSS3, JavaScript | Dashboard, navigation, forms, risk details, map views, language/theme controls, simulator, and report presentation. |
| Frontend server and proxy | Node.js built-in HTTP, filesystem, and path modules | Serves the interface and static files, forwards `/api/*` requests to Flask, and returns API responses to the browser. |
| Backend API | Python and Flask | Retrieves records, evaluates screening rules, checks recorded fields, generates explanations and recommended actions, provides location/history information, simulates scenarios, and prepares report data. |
| Data storage | SQLite | Stores the configured land records and related mutation-history information. |
| Risk engine | Deterministic rule-based Python logic | Calculates risk indicators and screening outcomes from the selected record's stored fields. |
| Map visualization | Leaflet, OpenStreetMap tiles, optional Esri imagery, and an illustrative parcel view | Displays map context and the prototype's approximate land-location visualization. |

### Request and Data Flow

1. The user interacts with the browser-based dashboard.
2. JavaScript requests record or screening information through the Node.js server.
3. The Node.js server forwards `/api/*` requests to the Flask API.
4. Flask retrieves the selected record from SQLite and applies the configured rules.
5. The backend returns structured JSON containing screening results, details, warnings, or report information.
6. The frontend renders the results, explanations, and recommended actions.

The Node.js server uses port `3000` by default. Flask uses `127.0.0.1:5000` by default. Both services must be running for backend-dependent features to work.

### Architecture Diagram

```text
                USER / BROWSER
                      |
                      v
       HTML + CSS + JavaScript Interface
                      |
              HTTP / JSON Requests
                      |
                      v
           NODE.JS HTTP SERVER
             Port 3000 by default
              /             \
             /               \
    Serve HTML/CSS/JS      Proxy /api/*
                                  |
                                  v
                          PYTHON FLASK API
                         Port 5000 by default
                                  |
                 +----------------+----------------+
                 |                |                |
                 v                v                v
           Risk Engine     Document/History   What-If and
            and Rules         Screening         Reports
                 |                |                |
                 +----------------+----------------+
                                  |
                                  v
                           SQLite Database
                           landshield.db