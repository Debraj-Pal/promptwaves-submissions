# Sift
## Participant
- *Name:* <Jazeem Anwar V.P>
- *GitHub:* @Jazeemanwar
- *Team:* Nova Core
- *Teammates:* @Jazeemanwar, @asifshaa0, @adithiyan-vr
## Project
- *Repository:* https://github.com/Jazeemanwar/hack3
- *Demo / video:* https://www.youtube.com/watch?v=PWAEZ3Dbfbo
### Problem
First-time Indian retail investors constantly navigate noisy stock tips, forwarded WhatsApp/Telegram rumours, and AI chat tools that hallucinate numbers, fall for hidden prompt injections, and give confident buy/sell advice without showing uncertainty or portfolio risk.
### Approach
Sift separates AI reasoning from deterministic verification and quantitative math: Python code gathers live market/news sources, scrubs untrusted inputs for prompt injections, enforces strict verbatim and mathematical citation checks, runs quantitative forecasting and portfolio risk math, and audits every outbound string before it streams via Server-Sent Events (SSE) to the React UI.
### Tech stack
Frontend: React, TypeScript, Vite, Tailwind CSS, Recharts
Backend & ML: Python, FastAPI, Pydantic, pandas, scikit-learn, yfinance
AI, Search & Media: OpenAI, Tavily, HyperFrames (used via /brag for the launch video)
Database, Auth & Hosting: Supabase, PostgreSQL, Netlify
## My contribution
## Contribution of member 1

As **(Frontend & UX)**, I designed and built the entire React 19 + TypeScript + Tailwind interface (`apps/web/`) and responsive editorial research experience for first-time Indian investors:

- **Design System & Reusable UI Library (`src/styles/`, `src/components/ui/`):** Defined the editorial design tokens (`#F5F3EB` cream canvas, `#0F3B30` forest ink, `#2E9E6B` mint accents, semantic Mint/Rose/Sky/Sand status badges, `Instrument Serif`/`Fraunces`/`Inter` typography) and built `Card`, `StatTile`, `Badge` (`Verified`/`Unverified`/`Flagged`), `AgentAvatar`, `CitationChip`, `DisclaimerBanner`, `ChartCard`, `Skeleton`, `EmptyState`, `ErrorState`, `ExplainerPanel`, and `GlossaryTerm`.
- **App Shell, Auth & Multilingual UX (`src/components/layout/AppShell.tsx`, `src/pages/auth/`, `src/lib/`):** Built the responsive layout (desktop sidebar collapsing to mobile bottom nav), global ticker/alias search bar, IST market `OPEN/CLOSED` pill, Supabase authentication guards (`auth.tsx`, `SignInPage`, `SignUpPage`), `en`/`hi`/`ml` language selector (`i18n.ts`), and typed SSE streaming client (`sse.ts`, `hooks/useSseStream.ts`).
- **End-to-End Product Pages (`src/pages/`):** Implemented all interactive views wired to live FastAPI endpoints and mock toggles (`api.ts`, `mockEngine.ts`): `DashboardPage`, `ResearchDeskPage` (citation-linked report sections and financials), `DebateRoomPage` (live streamed Bull/Bear/Neutral turns and Judge verdict), `ForecastCentrePage` (Recharts reliability diagram and Brier metrics), `EvidenceExplorerPage`, `PortfolioPage` (limit-violation feedback), `RiskCentrePage` (stress-test controls), and `ShieldShockPage` (Shock Lab presets, file upload, before/after diff, and blocked items).
## What I learned
Freezing the API contracts and mock fixtures upfront let me build the design tokens, reusable UI components, SSE stream client, and all nine research pages in parallel without waiting on live backend endpoints. Early integration hit friction around split-origin deployments (Netlify SPA routing, CORS allow-lists, and translating live streamed report bullets cleanly without breaking tickers or numeric formatting), which taught us to verify real end-to-end SSE payloads and batch translation edge cases early. Next, I would add richer interactive chart drill-downs and offline-first React Query caching so slower connections stay responsive between live NIFTY refreshes.
