
# SevaSetu — AI-Powered Urban Cleanliness & Waste Management Platform

<p align="center">
  <strong>Connecting communities, sanitation workers, and administrators to build cleaner cities.</strong>
  <br />
  <br />
  <a href="https://glow-lunar-12633624.figma.site/">SevaSetu</a>
  <br />
  <br />
  Developed for SquareHacks Hackathon at IIT Delhi
</p>

---

## Overview

SevaSetu is an AI-powered cleanliness and waste management platform designed to improve how communities identify, report, monitor, and manage waste in their surroundings.

Developed during SquareHacks at IIT Delhi, I built SevaSetu around a simple idea: maintaining clean urban spaces requires more than just reporting garbage. It requires coordination between citizens, sanitation workers, and local administrators.

The platform brings these stakeholders together through interconnected interfaces that support waste reporting, waste identification, cleanup coordination, monitoring, and administrative analytics.

By combining AI-inspired waste analysis, location-based reporting, drone monitoring simulations, and centralized management, SevaSetu demonstrates a technology-driven approach to making cleanliness operations more organized and responsive.

## Key Features

### 1. Citizen / Community Application
- Report litter and waste accumulation with location information.
- Identify waste categories through camera-based scanning workflows.
- Use voice input to describe waste and cleanliness issues.
- Access location-based maps and waste-related information.
- English and Hindi language support.

### 2. AI-Powered Waste Analysis
- Waste categorization with confidence scores.
- AI inference engine for identifying potential waste hotspots.
- Analysis of multiple signals, including community reports, voice reports, and historical patterns.
- Predictive alerts and recommended cleanup actions.
- Explainability interface for understanding AI-generated insights.

### 3. Drone Monitoring Dashboard
- Simulated drone-based waste detection workflows.
- Waste hotspot monitoring.
- Severity-based waste detection.
- Visual monitoring of affected locations.
- Automatic generation of cleanup jobs for high-priority detections.

### 4. Sanitation Worker Application
- View and manage assigned cleanup jobs.
- Track pending, ongoing, and completed tasks.
- Location-based job navigation.
- Job status updates and completion tracking.
- SMS notification demonstration.
- Local job caching and online/offline status handling.

### 5. Administrative Dashboard
- Centralized cleanliness monitoring.
- Waste collection and cleanup statistics.
- Active hotspot tracking.
- Response-time and cleanliness metrics.
- Interactive analytics and visualizations.
- Village comparison and administrative reporting.

### 6. Interactive Demo Mode
- Guided demonstration of the complete platform workflow.
- Step-by-step walkthrough of interconnected portals.
- Automated demo progression.
- Visual transitions and workflow highlights.

---

## How It Works

SevaSetu connects different stakeholders through a coordinated cleanliness management workflow.

1. **Waste Identification:** Community members identify waste through scanning, voice input, or direct reporting.
2. **Issue Reporting:** Waste-related information and location details are submitted to the platform.
3. **AI Analysis:** The platform demonstrates waste classification, signal analysis, and hotspot identification workflows.
4. **Monitoring:** Drone monitoring simulations provide additional waste detection and severity information.
5. **Job Assignment:** Detected issues can generate cleanup tasks for sanitation workers.
6. **Cleanup Operations:** Workers access assigned jobs, update their status, and record completion.
7. **Administrative Monitoring:** Administrators monitor reports, cleanup activities, and cleanliness analytics.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React 18 | Frontend application development |
| TypeScript | Type-safe application logic |
| Vite | Development server and build tooling |
| Tailwind CSS v4 | Responsive styling |
| Supabase | Backend infrastructure and data storage |
| Supabase Edge Functions | Server-side API endpoints |
| Hono | Backend routing and API handling |
| Motion | UI animations and transitions |
| Recharts | Data visualization and analytics |
| Radix UI | Accessible UI primitives |
| Lucide React | Interface icons |
| Browser Local Storage | Local data caching and persistence |

---

## System Architecture

The application consists of multiple interconnected interfaces supported by a centralized backend.

```mermaid
flowchart TD
    A[Community / Citizen App] --> E[SevaSetu Platform]
    B[Drone Monitoring] --> E
    C[Sanitation Worker App] --> E
    D[Admin Dashboard] --> E

    E --> F[Supabase Edge Functions]
    F --> G[Hono API]
    G --> H[Supabase KV Store]

    A --> I[Waste Reporting]
    I --> F

    B --> J[Waste Detection]
    J --> F

    F --> K[Cleanup Job Management]
    K --> C

    F --> L[Analytics and Monitoring]
    L --> D
```

---

## Project Structure

```text
SevaSetu/
│
├── guidelines/
│   └── Guidelines.md
│
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   └── components/
│   │       ├── AdminDashboard.tsx
│   │       ├── AIInferenceEngine.tsx
│   │       ├── AIRoleModal.tsx
│   │       ├── DemoMode.tsx
│   │       ├── DroneDashboard.tsx
│   │       ├── DroneMonitoring.tsx
│   │       ├── MapNavigation.tsx
│   │       ├── VillagerApp.tsx
│   │       ├── WorkerApp.tsx
│   │       ├── api.ts
│   │       ├── translations.ts
│   │       ├── villager/
│   │       └── ui/
│   │
│   ├── assets/
│   ├── styles/
│   └── main.tsx
│
├── supabase/
│   └── functions/
│       └── server/
│           ├── index.tsx
│           └── kv_store.tsx
│
├── utils/
│   └── supabase/
│       └── info.tsx
│
├── index.html
├── package.json
├── postcss.config.mjs
├── vite.config.ts
└── README.md
```

---

## Getting Started

Follow these steps to run SevaSetu locally.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/akshat1509-web/SevaSetu.git
```

**2. Navigate to the project directory**

```bash
cd SevaSetu
```

**3. Install dependencies**

```bash
npm install
```

**4. Install React dependencies**

```bash
npm install react@18.3.1 react-dom@18.3.1
```

**5. Start the development server**

```bash
npm run dev
```

**6. Open the application**

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### Backend Configuration

SevaSetu uses Supabase Edge Functions for backend operations.

The frontend API configuration is located at:

```text
utils/supabase/info.tsx
```

The backend implementation is located at:

```text
supabase/functions/server/
```

To use the complete application with backend functionality, configure the Supabase project details and deploy the Edge Function using the Supabase CLI.

---

## Project Vision

I believe cleaner cities require a connected approach where citizens can report problems, sanitation workers can respond efficiently, and administrators can make informed decisions using reliable information.

With SevaSetu, I wanted to explore how AI-assisted waste identification, intelligent monitoring, and coordinated cleanup workflows could contribute to that vision.

The broader goal is to create a connected cleanliness ecosystem that makes waste management more accessible, transparent, and efficient for the communities it serves.

---

## License

Copyright © 2026 Akshat Kumar Taank. All rights reserved.

No permission is granted to copy, modify, redistribute, or commercially use this source code without prior written consent.
