<div align="center">

# mNaeem Fitness

**A full-stack, AI-assisted fitness portal for a personal-training gym**

Workout logging and analytics · Evidence-based nutrition calculator · LLM-powered virtual coach · Session booking · Membership plans

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq_API-F55036)

<img width="1569" height="984" alt="mNaeem Fitness home screen" src="https://github.com/user-attachments/assets/a737f630-6185-4657-bed8-a2304f5ed653" />

</div>

> **Client project — public showcase edition.**
> I developed this application for a client, mNaeem Fitness. This repository contains a **partial demo build** published to show the architecture and the main features. The full version delivered to the client is private and is not included here.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Key Features](#2-key-features)
3. [Technology Stack](#3-technology-stack)
4. [System Architecture](#4-system-architecture)
5. [Frontend Architecture](#5-frontend-architecture)
6. [AI Coach: Design and Request Flow](#6-ai-coach-design-and-request-flow)
7. [Data Model](#7-data-model)
8. [Algorithms](#8-algorithms)
9. [REST API Reference](#9-rest-api-reference)
10. [Project Structure](#10-project-structure)
11. [Getting Started](#11-getting-started)
12. [Design Decisions and Trade-offs](#12-design-decisions-and-trade-offs)
13. [Limitations and Future Work](#13-limitations-and-future-work)
14. [Author](#14-author)

---

## 1. Overview

**mNaeem Fitness** is a single-page web application built as a commercial client project for a coach-led bodybuilding gym. It brings together the tools a gym member uses day to day — logging training sessions, planning nutrition, booking slots and asking a coach for advice — in one interactive portal.

The project explores three engineering questions:

- **Applied LLM integration:** how to put a large language model behind a domain-specific persona (the head coach) through a secure server-side proxy, and keep the feature working when the model is unavailable.
- **Client-side data and analytics:** how to give users persistent workout and booking history, with charts, without a database.
- **Interactive front-end design:** how to build a scroll-driven, animated interface with a modern React 19 + Tailwind CSS 4 stack while keeping the code modular and type-safe.

---

## 2. Key Features

| Module | What it does | Implementation highlights |
|---|---|---|
| **Entry Gate** (`PillGate`) | A themed "red pill / blue pill" landing screen before the portal | Animated with Motion; controls entry via app-level state |
| **3D Pose Experience** (`BodybuilderScroll3D`) | Scroll-driven showcase of bodybuilding poses | Maps scroll position to the active section; perspective transforms and animated transitions |
| **Workout Dashboard** (`WorkoutDashboard`) | Log exercises (sets, reps, weight, muscle group) and see progress | Training-volume line chart and per-muscle-group bar chart (Recharts); category filtering; persisted in `localStorage` |
| **Nutrition Calculator** (`NutritionCalculator`) | Daily calorie and macronutrient targets | Mifflin-St Jeor BMR → TDEE → goal-adjusted macro split ([Section 8](#8-algorithms)) |
| **AI Coach Chat** (`TrainerChat`) | Conversational coach "mNaeem" answers training and diet questions | Express proxy to the Groq LLM API with a persona system prompt; keyword-based fallback if the API is unreachable |
| **Gym Calendar** (`GymCalendar`) | Book gym slots or personal-trainer sessions | Typed `Booking` records with status; persisted in `localStorage` |
| **Membership Plans** (`MembershipPlans`) | Silver / Gold / Elite tiers with a checkout flow | Multi-step state machine (form → processing → receipt) with input validation; **simulated, no real payment is taken** |
| **Notification Center** (`NotificationCenter`) | In-app alerts and toast messages for user actions | Event-driven toasts that dismiss themselves; persistent inbox with read/unread state |

---

## 3. Technology Stack

| Layer | Technology | Role |
|---|---|---|
| UI framework | **React 19** + **TypeScript 5.8** | Component-based, type-safe UI |
| Build tool | **Vite 6** | Dev server (middleware mode) and production bundling |
| Styling | **Tailwind CSS 4** | Utility-first styling with a custom brand theme |
| Animation | **Motion** (`motion/react`) | Page transitions, toasts, scroll-driven effects |
| Charts | **Recharts 3** | Workout volume and muscle-group charts |
| Icons | **lucide-react** | Icon set |
| Backend | **Node.js** + **Express 4** | REST API, LLM proxy, static file serving |
| AI | **Groq API** (OpenAI-compatible, model `openai/gpt-oss-20b`) | Generates the coach's replies |
| Tooling | `tsx`, `esbuild`, `dotenv` | Runs TypeScript directly in dev, bundles the server, loads config |

---

## 4. System Architecture

The application is a **monolithic full-stack TypeScript app**: one Express process serves both the React single-page app and a small REST API. In development, Vite runs *inside* Express as middleware. In production, Express serves the pre-built `dist/` bundle.

```mermaid
%%{init: {"flowchart": {"curve": "basis"}}}%%
flowchart LR
    subgraph Client["🖥️ Browser (React 19 SPA)"]
        UI["UI components<br/>(Dashboard, Nutrition, Chat,<br/>Calendar, Plans, Alerts)"]
        LS[("localStorage<br/>workouts · bookings ·<br/>chat · alerts")]
        UI <--> LS
    end

    subgraph Server["⚙️ Node.js / Express server (server.ts)"]
        API["REST API<br/>/api/*"]
        PROXY["LLM proxy<br/>+ persona prompt"]
        FB["Keyword-based<br/>fallback engine"]
        STATIC["Vite middleware (dev)<br/>or static dist/ (prod)"]
        API --> PROXY
        PROXY -. on failure / no key .-> FB
    end

    subgraph External["☁️ External service"]
        GROQ["Groq Cloud<br/>LLM inference API"]
    end

    UI -- "HTTP GET (HTML/JS/CSS)" --> STATIC
    UI -- "fetch() JSON" --> API
    PROXY -- "HTTPS + Bearer key<br/>(server side only)" --> GROQ
    ENV[".env<br/>GROQ_API_KEY"] -.-> PROXY

    classDef ui fill:#3B82F6,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px
    classDef store fill:#10B981,stroke:#047857,color:#FFFFFF,stroke-width:2px
    classDef api fill:#F59E0B,stroke:#B45309,color:#1F2937,stroke-width:2px
    classDef proxy fill:#8B5CF6,stroke:#6D28D9,color:#FFFFFF,stroke-width:2px
    classDef fallback fill:#EF4444,stroke:#B91C1C,color:#FFFFFF,stroke-width:2px
    classDef static fill:#06B6D4,stroke:#0E7490,color:#FFFFFF,stroke-width:2px
    classDef ext fill:#EC4899,stroke:#BE185D,color:#FFFFFF,stroke-width:2px
    classDef env fill:#6B7280,stroke:#374151,color:#FFFFFF,stroke-width:2px

    class UI ui
    class LS store
    class API api
    class PROXY proxy
    class FB fallback
    class STATIC static
    class GROQ ext
    class ENV env

    style Client fill:#EFF6FF,stroke:#3B82F6,stroke-width:2px,color:#1E3A8A
    style Server fill:#FFFBEB,stroke:#F59E0B,stroke-width:2px,color:#78350F
    style External fill:#FDF2F8,stroke:#EC4899,stroke-width:2px,color:#831843
```

**Why this shape?**

- The **API key never reaches the browser.** All LLM calls go through the Express proxy, which reads the key from environment variables.
- **One origin, one process.** Serving the SPA and API from the same server avoids CORS setup and keeps deployment to a single `node dist/server.cjs` command.
- **Graceful degradation.** If the key is missing or the LLM call fails, the server answers from a rule-based engine, so the chat never shows an error to the user.

### Deployment / runtime modes

```mermaid
flowchart TB
    START(["▶ npm run dev / npm start"]) --> MODE{NODE_ENV}
    MODE -- "development" --> DEV["tsx server.ts<br/>Vite in middleware mode<br/>(on-demand TS/JSX compilation)"]
    MODE -- "production" --> BUILD["vite build → dist/<br/>esbuild server.ts → dist/server.cjs"]
    BUILD --> PROD["Express serves dist/ statically<br/>+ SPA fallback (GET * → index.html)"]
    DEV --> PORT["Bind to port 3000<br/>(auto-retries 3001…3009 if busy)"]
    PROD --> PORT

    classDef start fill:#8B5CF6,stroke:#6D28D9,color:#FFFFFF,stroke-width:2px
    classDef decision fill:#FACC15,stroke:#A16207,color:#1F2937,stroke-width:2px
    classDef dev fill:#3B82F6,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px
    classDef build fill:#F97316,stroke:#C2410C,color:#FFFFFF,stroke-width:2px
    classDef prod fill:#10B981,stroke:#047857,color:#FFFFFF,stroke-width:2px
    classDef port fill:#14B8A6,stroke:#0F766E,color:#FFFFFF,stroke-width:2px

    class START start
    class MODE decision
    class DEV dev
    class BUILD build
    class PROD prod
    class PORT port
```

---

## 5. Frontend Architecture

`App.tsx` is the root container. It owns cross-cutting state (gate status, the active portal tab and notifications) and passes callbacks down to feature components. Each feature component owns its own domain state and saves it to `localStorage`.

```mermaid
flowchart TB
    MAIN["main.tsx<br/>createRoot + StrictMode"] --> APP

    APP["App.tsx<br/>state: hasEntered, activeTab,<br/>notifications, activeToasts"]

    APP -->|"hasEntered = false"| GATE["PillGate<br/>(entry screen)"]
    APP -->|"hasEntered = true"| SHELL["Portal layout"]

    SHELL --> HDR["Header + NotificationCenter"]
    SHELL --> TOAST["Toast stack (AnimatePresence)"]
    SHELL --> HERO["Hero / feature bento grid"]
    SHELL --> POSE["BodybuilderScroll3D"]
    SHELL --> TABS{"activeTab"}
    SHELL --> PLANS["MembershipPlans"]

    TABS -->|workout| WD["🏋️ WorkoutDashboard"]
    TABS -->|nutrition| NC["🥗 NutritionCalculator"]
    TABS -->|chat| TC["💬 TrainerChat"]
    TABS -->|calendar| GC["📅 GymCalendar"]

    WD -. "onNotification()" .-> APP
    TC -. "onNotification()" .-> APP
    GC -. "onNotification()" .-> APP
    PLANS -. "onNotification()" .-> APP

    classDef entry fill:#6B7280,stroke:#374151,color:#FFFFFF,stroke-width:2px
    classDef root fill:#F59E0B,stroke:#B45309,color:#1F2937,stroke-width:3px
    classDef gate fill:#8B5CF6,stroke:#6D28D9,color:#FFFFFF,stroke-width:2px
    classDef shell fill:#3B82F6,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px
    classDef layout fill:#06B6D4,stroke:#0E7490,color:#FFFFFF,stroke-width:2px
    classDef decision fill:#FACC15,stroke:#A16207,color:#1F2937,stroke-width:2px
    classDef workout fill:#EF4444,stroke:#B91C1C,color:#FFFFFF,stroke-width:2px
    classDef nutrition fill:#10B981,stroke:#047857,color:#FFFFFF,stroke-width:2px
    classDef chat fill:#EC4899,stroke:#BE185D,color:#FFFFFF,stroke-width:2px
    classDef calendar fill:#6366F1,stroke:#4338CA,color:#FFFFFF,stroke-width:2px
    classDef plans fill:#F97316,stroke:#C2410C,color:#FFFFFF,stroke-width:2px

    class MAIN entry
    class APP root
    class GATE gate
    class SHELL shell
    class HDR,TOAST,HERO,POSE layout
    class TABS decision
    class WD workout
    class NC nutrition
    class TC chat
    class GC calendar
    class PLANS plans
```

**Patterns used**

- **Container / feature components.** `App` coordinates; feature modules are self-contained and can be reused.
- **Lifting state up only where needed.** Notifications are global (many components raise them), so they live in `App`. Workouts, bookings and chat history stay local to their components.
- **Callback-based event bus.** Child components report events (`onNotification(title, body)`) instead of changing global state directly.
- **Shared domain types.** `src/types.ts` defines the interfaces (`WorkoutLog`, `Booking`, `ChatMessage`, …) used across the UI, so data shapes are checked at compile time.

---

## 6. AI Coach: Design and Request Flow

The coach is built with **persona-based prompt engineering**. A system instruction tells the model to act as "mNaeem", an energetic professional bodybuilding coach. It must answer the user's question directly, cover workouts, nutrition, exercise form and memberships, and keep replies under 200 words. Generation runs with `temperature = 0.7` and `max_tokens = 500`.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"actorBkg": "#3B82F6", "actorBorder": "#1D4ED8", "actorTextColor": "#FFFFFF", "actorLineColor": "#94A3B8", "signalColor": "#64748B", "signalTextColor": "#334155", "labelBoxBkgColor": "#F59E0B", "labelBoxBorderColor": "#B45309", "labelTextColor": "#1F2937", "loopTextColor": "#1F2937", "noteBkgColor": "#FEF3C7", "activationBkgColor": "#DBEAFE", "sequenceNumberColor": "#FFFFFF"}}}%%
sequenceDiagram
    autonumber
    actor U as User
    participant TC as TrainerChat (React)
    participant LS as localStorage
    participant API as Express /api/free-chat
    participant G as Groq LLM API
    participant FB as Fallback engine

    rect rgba(59, 130, 246, 0.15)
        Note over TC,API: Startup: check which provider is active
        TC->>API: GET /api/free-chat/status
        API-->>TC: { provider: "Groq" | "Fallback" }
    end

    rect rgba(139, 92, 246, 0.15)
        Note over U,API: User sends a message
        U->>TC: Types a question
        TC->>LS: Save user message
        TC->>API: POST /api/free-chat { message }
    end

    alt API key configured
        rect rgba(16, 185, 129, 0.18)
            API->>G: POST /chat/completions<br/>(system persona + user message)
        end
        alt Success
            rect rgba(16, 185, 129, 0.18)
                G-->>API: Completion text
                API-->>TC: { text, provider: "Groq" }
            end
        else Network / API error
            rect rgba(239, 68, 68, 0.15)
                API->>FB: Keyword match on message
                FB-->>API: Canned coaching reply
                API-->>TC: { text, provider: "Fallback" }
            end
        end
    else No API key
        rect rgba(249, 115, 22, 0.15)
            API->>FB: Keyword match on message
            FB-->>API: Canned coaching reply
            API-->>TC: { text, provider: "Fallback" }
        end
    end

    rect rgba(236, 72, 153, 0.15)
        Note over U,TC: Show the reply
        TC->>TC: Sanitize reply (remove label prefixes)
        TC->>LS: Save coach message
        TC->>U: Show reply + raise notification
    end
```

**Fallback engine.** If the LLM is unavailable, the server looks for keywords in the message — `plateau`, `macro`, `motivation`, `membership`, `diet`, `workout`, `cardio`, `sleep`, `supplement` — and returns a matching reply written by hand. If no keyword matches, it returns a general motivational reply. This keeps the feature usable offline, at no cost, and in demos.

---

## 7. Data Model

All user data is stored in the browser under namespaced `localStorage` keys. The shapes are defined in `src/types.ts`.

```mermaid
classDiagram
    class WorkoutLog {
        +string id
        +string date
        +string exercise
        +Category category
        +number sets
        +number reps
        +number weight
    }
    class Booking {
        +string id
        +BookingType type
        +string title
        +string date
        +string time
        +BookingStatus status
    }
    class ChatMessage {
        +string id
        +Sender sender
        +string text
        +string timestamp
    }
    class NotificationItem {
        +number id
        +string title
        +string body
        +string timestamp
        +boolean read
    }
    class SubscriptionPlan {
        +string id
        +string name
        +string price
        +string period
        +string[] features
        +boolean popular
    }
    class MacroGoals {
        +number calories
        +number protein
        +number carbs
        +number fat
        +GoalType goal
        +ActivityLevel activity
    }

    style WorkoutLog fill:#FEE2E2,stroke:#EF4444,stroke-width:2px,color:#7F1D1D
    style Booking fill:#E0E7FF,stroke:#6366F1,stroke-width:2px,color:#312E81
    style ChatMessage fill:#FCE7F3,stroke:#EC4899,stroke-width:2px,color:#831843
    style NotificationItem fill:#FEF3C7,stroke:#F59E0B,stroke-width:2px,color:#78350F
    style SubscriptionPlan fill:#FFEDD5,stroke:#F97316,stroke-width:2px,color:#7C2D12
    style MacroGoals fill:#D1FAE5,stroke:#10B981,stroke-width:2px,color:#064E3B
```

| `localStorage` key | Contents | Owner component |
|---|---|---|
| `mnaeem_workouts` | `WorkoutLog[]` | `WorkoutDashboard` |
| `mnaeem_bookings` | `Booking[]` | `GymCalendar` |
| `mnaeem_chat` | `ChatMessage[]` | `TrainerChat` |
| `mnaeem_alerts` | `NotificationItem[]` | `App` / `NotificationCenter` |

On first visit each store is filled with sample data, so the dashboards are not empty. If a stored value cannot be parsed, the component falls back to its defaults.

---

## 8. Algorithms

### 8.1 Nutrition calculator

The calculator uses the **Mifflin-St Jeor equation**, a widely used predictive formula for resting energy expenditure.

1. **Unit conversion:** weight in lb → kg (× 0.45359237); height in in → cm (× 2.54)
2. **Basal Metabolic Rate (BMR)**
   - Male: `BMR = 10·W + 6.25·H − 5·A + 5`
   - Female: `BMR = 10·W + 6.25·H − 5·A − 161`
3. **Total Daily Energy Expenditure:** `TDEE = BMR × activity factor`
   - sedentary 1.2 · moderate 1.55 · active 1.725 · extreme 1.9
4. **Goal adjustment:** cut = TDEE − 500 kcal · maintain = TDEE · bulk = TDEE + 500 kcal
5. **Macronutrient split**
   - Protein: 1.1 g per lb of body weight (≈ 2.4 g/kg) → 4 kcal/g
   - Fat: 25 % of target calories → 9 kcal/g
   - Carbohydrates: the remaining calories → 4 kcal/g (never below 0)

### 8.2 Workout analytics

- **Training volume per day** = Σ (sets × reps × weight) over all exercises logged that day, sorted by date → line chart.
- **Muscle-group distribution** = total sets per category (Chest, Back, Legs, Arms, Shoulders, Cardio, Core) → bar chart.

---

## 9. REST API Reference

| Method | Endpoint | Description | Response |
|---|---|---|---|
| `GET` | `/api/health` | Liveness check | `{ status, time }` |
| `GET` | `/api/free-chat/status` | Which chat provider is active | `{ configured, provider }` |
| `GET` | `/api/gemini/status` | LLM configuration details (legacy route name) | `{ configured, model, provider }` |
| `POST` | `/api/free-chat` | Send a message to the AI coach | `{ text, provider, configured }` |
| `GET` | `/api/notifications` | List server-side notifications (in-memory) | `{ notifications }` |
| `POST` | `/api/notifications` | Create a notification | `201` + notification object |

Example:

```bash
curl -X POST http://localhost:3000/api/free-chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What is the best workout split for hypertrophy?"}'
```

---

## 10. Project Structure

```
mNaeemFitness_WEBSITE/
├── server.ts                  # Express server: REST API, LLM proxy, fallback engine, Vite/static hosting
├── index.html                 # SPA entry HTML
├── vite.config.ts             # Vite + React + Tailwind plugins
├── tsconfig.json              # TypeScript configuration
├── package.json               # Scripts and dependencies
├── .env.example               # Environment variable template
├── API_SETUP_GUIDE.md         # Detailed guide to setting up the LLM key
└── src/
    ├── main.tsx               # React root (StrictMode)
    ├── App.tsx                # Root container: gate, layout, tabs, notifications, toasts
    ├── types.ts               # Shared domain interfaces
    ├── index.css              # Tailwind layers + brand theme tokens
    ├── assets/images/         # Pose imagery for the 3D scroll section
    └── components/
        ├── PillGate.tsx            # Entry screen
        ├── BodybuilderScroll3D.tsx # Scroll-driven pose showcase
        ├── WorkoutDashboard.tsx    # Workout logging + Recharts analytics
        ├── NutritionCalculator.tsx # Mifflin-St Jeor macro calculator
        ├── TrainerChat.tsx         # AI coach chat client
        ├── GymCalendar.tsx         # Slot / trainer booking
        ├── MembershipPlans.tsx     # Plans + simulated checkout flow
        └── NotificationCenter.tsx  # Alert inbox dropdown
```

---

## 11. Getting Started

### Prerequisites

- **Node.js 18+** (needed for the built-in `fetch` used by the server)
- *(Optional)* a free **Groq API key** from <https://console.groq.com/keys>. Without one, the coach runs in fallback mode.

### Installation

```bash
git clone https://github.com/HassaanAwan786/mNAeemFitness.git
cd mNAeemFitness/mNaeemFitness_WEBSITE
npm install
```

### Configuration

Create a `.env` file in `mNaeemFitness_WEBSITE/`:

```env
GROQ_API_KEY=gsk_your_key_here
NODE_ENV=development
```

> **Note:** `server.ts` reads `GROQ_API_KEY`. The `GEMINI_*` entries in `.env.example` are left over from an earlier version and are not used.

### Run

| Command | Purpose |
|---|---|
| `npm run dev` | Start the dev server (Express + Vite middleware) at `http://localhost:3000` |
| `npm run build` | Build the client into `dist/` and bundle the server into `dist/server.cjs` |
| `npm start` | Build, then run the production server (set `NODE_ENV=production`) |
| `npm run lint` | Type-check the project (`tsc --noEmit`) |

If port 3000 is busy, the server tries the next port automatically (up to 10 attempts). The terminal shows the URL in use.

---

## 12. Design Decisions and Trade-offs

| Decision | Rationale | Trade-off |
|---|---|---|
| Server-side LLM proxy | Keeps the API key secret; one place to apply the persona and clean up replies | Adds one network hop per message |
| Groq with the open-weight `gpt-oss-20b` model | Free tier, very low latency, OpenAI-compatible API (easy to switch providers) | Smaller model than frontier LLMs |
| Rule-based fallback | Chat always responds, even offline or without a key | Fallback answers are fixed, not context-aware |
| `localStorage` persistence | No database to run; works offline; instant reads | Data is tied to one browser, not synced, and not secure |
| Single Express process for API + SPA | Simple to deploy; no CORS | Front end and back end cannot be scaled separately |
| TypeScript end to end | Type checking at compile time across UI and server | Slightly more boilerplate |

---

## 13. Limitations and Future Work

**Limitations of this public demo build**

The points below describe the code in this repository only. They are not a description of the version delivered to the client.

- No user accounts or authentication. All data is per-browser.
- The membership checkout is a **UI simulation**. No payment is processed, and card data is not sent or stored.
- The chat sends only the latest message to the LLM, so the model has no memory of earlier turns (a history mapper exists in `server.ts` but is not yet connected).
- Server-side notifications are kept in memory and are lost on restart.

**Possible extensions**

- [ ] Authentication (e.g. JWT or OAuth) and a persistent database (PostgreSQL / MongoDB) with per-user data
- [ ] Multi-turn chat by sending conversation history to the LLM
- [ ] Retrieval-augmented generation (RAG) over the gym's own programs and nutrition guides, so answers are grounded
- [ ] Real payments through a provider's sandbox (e.g. Stripe test mode)
- [ ] Real web push notifications (Service Worker + Push API)
- [ ] Unit tests (Vitest) for the nutrition and analytics functions; end-to-end tests (Playwright)
- [ ] Accessibility audit (WCAG 2.1 AA) and a mobile-first layout review
- [ ] Containerization (Docker) and CI/CD with GitHub Actions

---

## 14. Author

**Muhammad Hassaan** — Software Engineer<br/>
Design, full-stack development and AI integration

[GitHub](https://github.com/HassaanAwan786) · [LinkedIn](https://www.linkedin.com/in/hassaan712/) · hassaanawan777@gmail.com

**Client:** mNaeem Fitness. The brand name and imagery belong to the client and are shown here with their permission, for portfolio purposes only.

---

<div align="center">

*Built with React, TypeScript and Express. AI responses are for general fitness guidance only and are not medical advice.*

</div>
