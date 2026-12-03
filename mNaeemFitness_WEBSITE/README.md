<div align="center">
mNaeem Fitness

A full-stack, AI-assisted fitness portal for a personal-training gym

Workout logging and analytics · Evidence-based nutrition calculator · LLM-powered virtual coach · Session booking · Membership plans

Show Image Show Image Show Image Show Image Show Image Show Image

<img width="1569" height="984" alt="mNaeem Fitness home screen" src="https://github.com/user-attachments/assets/a737f630-6185-4657-bed8-a2304f5ed653" /> </div>
Table of Contents
Overview
Key Features
Technology Stack
System Architecture
Frontend Architecture
AI Coach: Design and Request Flow
Data Model
Algorithms
REST API Reference
Project Structure
Getting Started
Design Decisions and Trade-offs
Limitations and Future Work
Authors
1. Overview

mNaeem Fitness is a single-page web application built for a coach-led bodybuilding gym. It brings together the tools a gym member uses day to day — logging training sessions, planning nutrition, booking slots and asking a coach for advice — in one interactive portal.

The project explores three engineering questions:

Applied LLM integration: how to put a large language model behind a domain-specific persona (the head coach) through a secure server-side proxy, and keep the feature working when the model is unavailable.
Client-side data and analytics: how to give users persistent workout and booking history, with charts, without a database.
Interactive front-end design: how to build a scroll-driven, animated interface with a modern React 19 + Tailwind CSS 4 stack while keeping the code modular and type-safe.
2. Key Features
Module	What it does	Implementation highlights
Entry Gate (PillGate)	A themed "red pill / blue pill" landing screen before the portal	Animated with Motion; controls entry via app-level state
3D Pose Experience (BodybuilderScroll3D)	Scroll-driven showcase of bodybuilding poses	Maps scroll position to the active section; perspective transforms and animated transitions
Workout Dashboard (WorkoutDashboard)	Log exercises (sets, reps, weight, muscle group) and see progress	Training-volume line chart and per-muscle-group bar chart (Recharts); category filtering; persisted in localStorage
Nutrition Calculator (NutritionCalculator)	Daily calorie and macronutrient targets	Mifflin-St Jeor BMR → TDEE → goal-adjusted macro split (Section 8)
AI Coach Chat (TrainerChat)	Conversational coach "mNaeem" answers training and diet questions	Express proxy to the Groq LLM API with a persona system prompt; keyword-based fallback if the API is unreachable
Gym Calendar (GymCalendar)	Book gym slots or personal-trainer sessions	Typed Booking records with status; persisted in localStorage
Membership Plans (MembershipPlans)	Silver / Gold / Elite tiers with a checkout flow	Multi-step state machine (form → processing → receipt) with input validation; simulated, no real payment is taken
Notification Center (NotificationCenter)	In-app alerts and toast messages for user actions	Event-driven toasts that dismiss themselves; persistent inbox with read/unread state
3. Technology Stack
Layer	Technology	Role
UI framework	React 19 + TypeScript 5.8	Component-based, type-safe UI
Build tool	Vite 6	Dev server (middleware mode) and production bundling
Styling	Tailwind CSS 4	Utility-first styling with a custom brand theme
Animation	Motion (motion/react)	Page transitions, toasts, scroll-driven effects
Charts	Recharts 3	Workout volume and muscle-group charts
Icons	lucide-react	Icon set
Backend	Node.js + Express 4	REST API, LLM proxy, static file serving
AI	Groq API (OpenAI-compatible, model openai/gpt-oss-20b)	Generates the coach's replies
Tooling	tsx, esbuild, dotenv	Runs TypeScript directly in dev, bundles the server, loads config
4. System Architecture

The application is a monolithic full-stack TypeScript app: one Express process serves both the React single-page app and a small REST API. In development, Vite runs inside Express as middleware. In production, Express serves the pre-built dist/ bundle.

External service
Node.js / Express server (server.ts)
Browser (React 19 SPA)
on failure / no key
HTTP GET (HTML/JS/CSS)
fetch() JSON
HTTPS + Bearer key(server side only)
UI components(Dashboard, Nutrition, Chat,Calendar, Plans, Alerts)
localStorageworkouts · bookings ·chat · alerts
REST API/api/*
LLM proxy+ persona prompt
Keyword-basedfallback engine
Vite middleware (dev)or static dist/ (prod)
Groq CloudLLM inference API
.envGROQ_API_KEY

Why this shape?

The API key never reaches the browser. All LLM calls go through the Express proxy, which reads the key from environment variables.
One origin, one process. Serving the SPA and API from the same server avoids CORS setup and keeps deployment to a single node dist/server.cjs command.
Graceful degradation. If the key is missing or the LLM call fails, the server answers from a rule-based engine, so the chat never shows an error to the user.
Deployment / runtime modes
development
production
npm run dev / npm start
NODE_ENV
tsx server.tsVite in middleware mode(on-demand TS/JSXcompilation)
vite build → dist/esbuild server.ts →dist/server.cjs
Express serves dist/statically+ SPA fallback (GET * →index.html)
Bind to port 3000(auto-retries 3001…3009 ifbusy)
5. Frontend Architecture

App.tsx is the root container. It owns cross-cutting state (gate status, the active portal tab and notifications) and passes callbacks down to feature components. Each feature component owns its own domain state and saves it to localStorage.

hasEntered = false
hasEntered = true
workout
nutrition
chat
calendar
onNotification()
onNotification()
onNotification()
onNotification()
main.tsxcreateRoot + StrictMode
App.tsxstate: hasEntered, activeTab,notifications, activeToasts
PillGate(entry screen)
Portal layout
Header + NotificationCenter
Toast stack(AnimatePresence)
Hero / feature bento grid
BodybuilderScroll3D
activeTab
MembershipPlans
WorkoutDashboard
NutritionCalculator
TrainerChat
GymCalendar

Patterns used

Container / feature components. App coordinates; feature modules are self-contained and can be reused.
Lifting state up only where needed. Notifications are global (many components raise them), so they live in App. Workouts, bookings and chat history stay local to their components.
Callback-based event bus. Child components report events (onNotification(title, body)) instead of changing global state directly.
Shared domain types. src/types.ts defines the interfaces (WorkoutLog, Booking, ChatMessage, …) used across the UI, so data shapes are checked at compile time.
6. AI Coach: Design and Request Flow

The coach is built with persona-based prompt engineering. A system instruction tells the model to act as "mNaeem", an energetic professional bodybuilding coach. It must answer the user's question directly, cover workouts, nutrition, exercise form and memberships, and keep replies under 200 words. Generation runs with temperature = 0.7 and max_tokens = 500.

Fallback engine
Groq LLM API
Express /api/free-chat
localStorage
TrainerChat (React)
Fallback engine
Groq LLM API
Express /api/free-chat
localStorage
TrainerChat (React)
alt
[Success]
[Network / API error]
alt
[API key configured]
[No API key]
User
GET /api/free-chat/status
1
{ provider: "Groq" | "Fallback" }
2
Types a question
3
Save user message
4
POST /api/free-chat { message }
5
POST /chat/completions
(system persona + user message)
6
Completion text
7
{ text, provider: "Groq" }
8
Keyword match on message
9
Canned coaching reply
10
{ text, provider: "Fallback" }
11
Keyword match on message
12
Canned coaching reply
13
{ text, provider: "Fallback" }
14
Sanitize reply (remove label prefixes)
15
Save coach message
16
Show reply + raise notification
17
User

Fallback engine. If the LLM is unavailable, the server looks for keywords in the message — plateau, macro, motivation, membership, diet, workout, cardio, sleep, supplement — and returns a matching reply written by hand. If no keyword matches, it returns a general motivational reply. This keeps the feature usable offline, at no cost, and in demos.

7. Data Model

All user data is stored in the browser under namespaced localStorage keys. The shapes are defined in src/types.ts.

WorkoutLog
+string id
+string date
+string exercise
+Category category
+number sets
+number reps
+number weight
Booking
+string id
+BookingType type
+string title
+string date
+string time
+BookingStatus status
ChatMessage
+string id
+Sender sender
+string text
+string timestamp
NotificationItem
+number id
+string title
+string body
+string timestamp
+boolean read
SubscriptionPlan
+string id
+string name
+string price
+string period
+string[] features
+boolean popular
MacroGoals
+number calories
+number protein
+number carbs
+number fat
+GoalType goal
+ActivityLevel activity
localStorage key	Contents	Owner component
mnaeem_workouts	WorkoutLog[]	WorkoutDashboard
mnaeem_bookings	Booking[]	GymCalendar
mnaeem_chat	ChatMessage[]	TrainerChat
mnaeem_alerts	NotificationItem[]	App / NotificationCenter

On first visit each store is filled with sample data, so the dashboards are not empty. If a stored value cannot be parsed, the component falls back to its defaults.

8. Algorithms
8.1 Nutrition calculator

The calculator uses the Mifflin-St Jeor equation, a widely used predictive formula for resting energy expenditure.

Unit conversion: weight in lb → kg (× 0.45359237); height in in → cm (× 2.54)
Basal Metabolic Rate (BMR)
Male: BMR = 10·W + 6.25·H − 5·A + 5
Female: BMR = 10·W + 6.25·H − 5·A − 161
Total Daily Energy Expenditure: TDEE = BMR × activity factor
sedentary 1.2 · moderate 1.55 · active 1.725 · extreme 1.9
Goal adjustment: cut = TDEE − 500 kcal · maintain = TDEE · bulk = TDEE + 500 kcal
Macronutrient split
Protein: 1.1 g per lb of body weight (≈ 2.4 g/kg) → 4 kcal/g
Fat: 25 % of target calories → 9 kcal/g
Carbohydrates: the remaining calories → 4 kcal/g (never below 0)
8.2 Workout analytics
Training volume per day = Σ (sets × reps × weight) over all exercises logged that day, sorted by date → line chart.
Muscle-group distribution = total sets per category (Chest, Back, Legs, Arms, Shoulders, Cardio, Core) → bar chart.
9. REST API Reference
Method	Endpoint	Description	Response
GET	/api/health	Liveness check	{ status, time }
GET	/api/free-chat/status	Which chat provider is active	{ configured, provider }
GET	/api/gemini/status	LLM configuration details (legacy route name)	{ configured, model, provider }
POST	/api/free-chat	Send a message to the AI coach	{ text, provider, configured }
GET	/api/notifications	List server-side notifications (in-memory)	{ notifications }
POST	/api/notifications	Create a notification	201 + notification object

Example:

bash
curl -X POST http://localhost:3000/api/free-chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What is the best workout split for hypertrophy?"}'
10. Project Structure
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
11. Getting Started
Prerequisites
Node.js 18+ (needed for the built-in fetch used by the server)
(Optional) a free Groq API key from https://console.groq.com/keys. Without one, the coach runs in fallback mode.
Installation
bash
git clone https://github.com/HassaanAwan786/mNAeemFitness.git
cd mNAeemFitness/mNaeemFitness_WEBSITE
npm install
Configuration

Create a .env file in mNaeemFitness_WEBSITE/:

env
GROQ_API_KEY=gsk_your_key_here
NODE_ENV=development

Note: server.ts reads GROQ_API_KEY. The GEMINI_* entries in .env.example are left over from an earlier version and are not used.

Run
Command	Purpose
npm run dev	Start the dev server (Express + Vite middleware) at http://localhost:3000
npm run build	Build the client into dist/ and bundle the server into dist/server.cjs
npm start	Build, then run the production server (set NODE_ENV=production)
npm run lint	Type-check the project (tsc --noEmit)

If port 3000 is busy, the server tries the next port automatically (up to 10 attempts). The terminal shows the URL in use.

12. Design Decisions and Trade-offs
Decision	Rationale	Trade-off
Server-side LLM proxy	Keeps the API key secret; one place to apply the persona and clean up replies	Adds one network hop per message
Groq with the open-weight gpt-oss-20b model	Free tier, very low latency, OpenAI-compatible API (easy to switch providers)	Smaller model than frontier LLMs
Rule-based fallback	Chat always responds, even offline or without a key	Fallback answers are fixed, not context-aware
localStorage persistence	No database to run; works offline; instant reads	Data is tied to one browser, not synced, and not secure
Single Express process for API + SPA	Simple to deploy; no CORS	Front end and back end cannot be scaled separately
TypeScript end to end	Type checking at compile time across UI and server	Slightly more boilerplate
13. Limitations and Future Work

Current limitations

No user accounts or authentication. All data is per-browser.
The membership checkout is a UI simulation. No payment is processed, and card data is not sent or stored.
The chat sends only the latest message to the LLM, so the model has no memory of earlier turns (a history mapper exists in server.ts but is not yet connected).
Server-side notifications are kept in memory and are lost on restart.

Planned improvements

[ ] Authentication (e.g. JWT or OAuth) and a persistent database (PostgreSQL / MongoDB) with per-user data
[ ] Multi-turn chat by sending conversation history to the LLM
[ ] Retrieval-augmented generation (RAG) over the gym's own programs and nutrition guides, so answers are grounded
[ ] Real payments through a provider's sandbox (e.g. Stripe test mode)
[ ] Real web push notifications (Service Worker + Push API)
[ ] Unit tests (Vitest) for the nutrition and analytics functions; end-to-end tests (Playwright)
[ ] Accessibility audit (WCAG 2.1 AA) and a mobile-first layout review
[ ] Containerization (Docker) and CI/CD with GitHub Actions
14. Authors
Name	Role	Profile
Your Name	e.g. Full-stack development, AI integration	GitHub · LinkedIn
Collaborator Name	e.g. UI/UX design, frontend	GitHub
<div align="center">

Built with React, TypeScript and Express. AI responses are for general fitness guidance only and are not medical advice.

</div>
