# Angular Interview Mastery Plan (Lead / Senior Level — 2026 Edition)

> **Duration:** 8 weeks — **1–2 hours every day** (~70–84 focused hours total, no marathon weekends required)

---

## 1. How Modern Angular Interviews Are Structured

Prepare specifically for each round instead of just reading theory Q&A:

```mermaid
flowchart LR
    R1["1. Screening / Resume<br/>(30 min)"] --> R2["2. JS / TS + Angular<br/>Deep Dive (60 min)"]
    R2 --> R3["3. Machine Coding<br/>Live UI Build (60-90 min)"]
    R3 --> R4["4. Frontend System Design<br/>+ Perf/Security (60 min)"]
    R4 --> R5["5. Lead / Managerial<br/>& Hiring Bar (45 min)"]
```

| Round | Weight | Primary Focus |
| :--- | :--- | :--- |
| JS / TS + Core Angular | ~30% | Event loop, closures, `this`, Promises, TS generics/utility types, Signals, Zoneless, Change Detection, DI, RxJS operators & memory leaks |
| Machine Coding | ~25% | Building a clean, working mini-app (e.g., debounced search, dynamic form, sortable/editable grid, RBAC screen) with proper state & edge cases |
| Frontend System Design | ~25% | Architecture of large enterprise modules, state strategy, caching, pagination/virtualization, SSR/hydration, microfrontends, bundle optimization, security |
| Resume & Lead Round | ~20% | Defending enterprise architecture decisions, trade-offs, code reviews, mentoring, conflict resolution, ownership, debugging war stories |

---

## 2. The 8-Week Preparation Roadmap

### Week 1: JavaScript (ES6+), Browser Internals & TypeScript Mastery
*Senior Angular rejections happen more often on weak JS/TS than on Angular syntax.*

- **JS Core:** Execution context, hoisting, TDZ, closures (real-world Angular use cases), `this` binding (`call`/`apply`/`bind`, arrow vs regular functions), prototypes & inheritance.
- **Async JS:** Event loop, call stack, microtask queue (`Promise`, `queueMicrotask`) vs macrotask queue (`setTimeout`, DOM events), `Promise.all` / `allSettled` / `race` / `any`, `async/await` error handling.
- **Memory & Performance:** Garbage collection, detached DOM nodes, common leak patterns (timers, event listeners, unclosed subscriptions, Blob URLs), debounce vs throttle (code both from scratch).
- **Browser Internals:** Critical Rendering Path (DOM → CSSOM → Render Tree → Layout → Paint → Composite), reflow vs repaint, CORS (preflight), cookies vs `localStorage` vs `sessionStorage` vs `IndexedDB`, Service Workers.
- **TypeScript (up to TS 5/6):** Generics, `keyof`, `typeof`, mapped types, conditional types, discriminated unions (huge for state & forms), `unknown` vs `any` vs `never`, type guards/narrowing, utility types (`Partial`, `Required`, `Pick`, `Omit`, `Record`, `ReturnType`).
- **Exit Criteria:** Implement `debounce`, `throttle`, `deepClone`, `Promise.all`, and a typed event emitter from scratch in 30 minutes without looking up syntax.

---

### Week 2: Modern Angular Architecture (v14 → v22 Bridge)
*Close the "Angular 14+" gap completely.*

- **Version Evolution Narrative:** Be able to summarize v14 → v22 cleanly:
  - v14–16: Standalone APIs, typed Reactive Forms, `inject()`, Signals introduced.
  - v17–18: Built-in control flow (`@if`, `@for`, `@switch`), `@defer` deferrable views, new SSR/hydration, zoneless experimental.
  - v19–21: Standalone default, `linkedSignal()`, `resource()` / `httpResource()`, Incremental Hydration, Signal-based inputs/outputs/models/queries, zoneless stabilizing.
  - **v22 (June 2026):** `OnPush` as default (`Eager` replaces legacy default), stable **Signal Forms** (plus `SignalFormControl` bridge to Reactive Forms), stable `resource()` / `httpResource()`, `@Service` decorator, enhanced template expressions (spread, arrow functions, `instanceof`, multi-case `@switch`), parent route param inheritance, `provideStabilityDebugging()`, TS 6 / Node 22 baseline, early WebMCP integration.
- **Standalone & DI:** `bootstrapApplication`, `provideRouter`, `provideHttpClient`, functional guards/interceptors, `inject()` function vs constructor injection, hierarchical injectors (`root`, `platform`, `any`, route-level, component `providers` vs `viewProviders`), `InjectionToken`, `multi: true`, resolution modifiers (`Optional`, `Self`, `SkipSelf`, `Host`).
- **Signals Deep Dive:** `signal`, `computed` (lazy + memoized + glitch-free), `effect` (and why NOT to write signals inside `effect`), `untracked`, `linkedSignal`, `resource` / `httpResource`.
- **Component APIs:** `input()`, `input.required()`, `output()`, `model()`, `viewChild()` / `contentChildren()`, lifecycle hooks order (including `afterNextRender` / `afterEveryRender` vs `ngAfterViewInit`).
- **Templates:** `@if`/`@else`, `@for` with mandatory `track` (and why wrong `track` destroys DOM/perf), `@switch`, `@let`, `@defer` triggers (`on viewport`, `on interaction`, `on hover`, `on idle`, `@placeholder`, `@loading`, `@error`).
- **Hands-on:** Build a small **Angular 20+ Standalone app** using `inject()`, `@for`/`@defer`, `input()`/`output()`, `linkedSignal()`, and `httpResource()`.

---

### Week 3: Change Detection, Zoneless & Performance Optimization
*Directly reinforces performance-optimization interview stories.*

- **How `Zone.js` Works:** Monkey-patching async APIs, dirty marking, full tree check, `ExpressionChangedAfterItHasBeenCheckedError` (causes & proper fixes, not `setTimeout` hacks).
- **OnPush (Now Default in v22):** Exact 5 triggers for change detection under `OnPush` (input reference change, template event, `async` pipe, signal read update, `markForCheck()`). Immutability & pure pipes.
- **Zoneless Architecture:** `provideZonelessChangeDetection()`, what triggers rendering without `Zone.js`, wrapping 3rd-party libs (charts, Wijmo, jQuery plugins) cleanly, migrating a legacy `Zone.js` app step by step.
- **ChangeDetectorRef:** `markForCheck()` vs `detectChanges()` vs `detach()`/`reattach()` vs `ApplicationRef.tick()`.
- **Runtime Performance:**
  - `ngFor` / `@for` tracking strategies.
  - Pure vs impure pipes vs calling functions in templates.
  - `cdk-virtual-scroll-viewport` / pagination / windowing for large lists and grids.
  - `NgZone.runOutsideAngular()` (legacy) for mousemove/scroll/canvas.
  - Image optimization (`NgOptimizedImage`).
- **Bundle & Load Performance:**
  - Route-level lazy loading (`loadComponent`, `loadChildren`), preloading strategies (`PreloadAllModules`, custom selective preload).
  - `@defer` for heavy widgets (PDF viewer, video player, charts, modals).
  - Tree-shaking, `esbuild`/application builder, `@angular/cli` bundle analysis (`source-map-explorer` / stats JSON).
  - Core Web Vitals: **LCP, INP, CLS** (and TTFB) — how to profile each in **Chrome DevTools** (Performance, Coverage, Memory, Network tabs).
- **Hands-on:** Take a slow mock list (10,000 rows + heavy child components + template function calls) and profile before/after using DevTools; optimize with `OnPush`, Signals, `track`, pure pipe, and virtual scroll.

---

### Week 4: RxJS Mastery, Interop & State Management (NgRx)
*Covers the single most-tested practical Angular topic.*

- **RxJS Core:** Cold vs Hot observables, `Observable` vs `Subject` vs `BehaviorSubject` vs `ReplaySubject` vs `AsyncSubject`, `of` vs `from`, `shareReplay` (and `refCount: true` pitfall!).
- **Higher-Order Mapping Operators (memorize real scenarios):**
  - `switchMap`: Typeahead / FTS search, route param fetches (cancel stale requests).
  - `exhaustMap`: Login / Save / Submit button (ignore duplicate clicks while in flight).
  - `concatMap`: Ordered sequential operations (drag-drop reorder, sequential uploads, queue).
  - `mergeMap`: Independent parallel requests (with optional concurrency limit).
- **Combination & Error Handling:** `combineLatest` vs `forkJoin` vs `withLatestFrom` vs `zip`, `debounceTime` + `distinctUntilChanged`, `retry` (with backoff), `catchError` (inner vs outer stream placement so the stream doesn't die!).
- **Subscription Lifecycle:** `takeUntilDestroyed()` (v16+), `DestroyRef`, `async` pipe, `takeUntil(destroy$)`, `take(1)`.
- **Signals ↔ RxJS Interop:** `toSignal()` (including `initialValue`, `requireSync`, injector context) and `toObservable()`, when to keep RxJS vs convert to Signals.
- **State Management:**
  - Local component signals vs Signal-based service store vs **NgRx Store** vs **NgRx ComponentStore** vs **NgRx SignalStore**.
  - Full NgRx flow: Actions (`createActionGroup`), Reducers (pure/immutable), Selectors (memoized via `createSelector`, parameterized selectors), Effects (non-dispatching, error handling inside inner pipe!), `@ngrx/entity`.
  - How you'd decide *not* to use global NgRx for simple CRUD screens.
- **Hands-on:** Build a mini **RxJS + SignalStore** state slice for a searchable, filterable product attribute catalog with optimistic update + rollback on error.

---

### Week 5: Enterprise Angular Patterns
*Turn every feature you shipped into an architectural showcase.*

- **Forms at Scale:**
  - Reactive Forms vs Template-driven vs **Angular 22 Signal Forms** (`SignalFormControl` interop).
  - Dynamic forms driven by backend metadata (e.g., Manage Attributes pattern).
  - `ControlValueAccessor` (CVA) — build a custom reusable input/dropdown component.
  - Cross-field & async validators (e.g., unique attribute name check with debounce), `updateOn: 'blur'`, typed `FormGroup<T>`, handling 100+ attribute fields smoothly.
- **Routing & RBAC (User Management pattern):**
  - Functional `CanActivateFn`, `CanMatchFn` (vs `CanActivate` — prevents downloading unauthorized lazy chunks!), `CanDeactivateFn` (unsaved changes guard), `ResolveFn`.
  - Parent route param inheritance (v22 default), query params for shareable search/filter state (FTS pattern).
  - Persona/role/permission matrix design: backend-enforced API security vs frontend UI gating (structural directive `*hasPermission` or helper signal/pipe).
  - HTTP Interceptors (functional `HttpInterceptorFn`): Auth header injection, **refresh token rotation queue** (avoiding 5 simultaneous refresh calls on 401), global error handling, request cancellation/timeouts, retry logic.
- **Data Grids & Media Features:**
  - Copy-paste in data grids (Clipboard API, parsing TSV/CSV from Excel, schema validation per column, batch diffing, undo/redo stack, keyboard navigation, handling Wijmo quirks).
  - PDF Viewer & Video Streaming (HTTP Range requests, Blob URL memory cleanup via `URL.revokeObjectURL`, `DomSanitizer` safety, lazy loading heavy viewers, auth headers on media URLs).
- **Content Projection & Reusable Component Libraries:**
  - `<ng-content>` (single & multi-slot), `ngTemplateOutlet` with typed context, compound components, CDK (`Overlay`, `Portal`, `DragDrop`, `A11y`), Angular Material vs Tailwind vs Wijmo trade-offs, design tokens / SCSS architecture.

---

### Week 6: Machine Coding & Live Angular UI Challenges
*Practice under a strict 60–75 min timer. Talk aloud while coding. Prioritize clean state, edge cases, and working UX over pixel perfection.*

Build these **from scratch** (no AI autocomplete during timed runs):

1. **Free Text Search (FTS) with Typeahead & Filters:** Debounced search, `switchMap` cancellation, highlight matched text (safe from XSS), URL query param sync, loading/empty/error states, keyboard navigation (Up/Down/Enter/Esc), recent searches.
2. **Dynamic Metadata-Driven Form ("Mini Manage Attributes"):** JSON schema input → renders text, number, select, checkbox, date, repeatable groups → conditional visibility rules → cross-field validation → dirty/reset tracking → preview JSON output.
3. **Reusable Data Grid with Copy-Paste & Inline Edit:** Sortable columns, pagination, row selection, inline editing with validation, paste TSV block from Excel/spreadsheet into cells, undo last change.
4. **Role/Permission Matrix Editor (RBAC):** Personas × Modules × Permissions (`Read`/`Write`/`Delete`/`Export`), bulk toggle per row/column, search modules, dirty state diff showing exact changes before Save, unsaved-changes guard.
5. **Custom `ControlValueAccessor` (Multi-Select Chip / Tag Input):** Works with `formControlName`, `ngModel`, disabled state, validation errors, keyboard support, searchable dropdown.
6. **File Upload + Preview Queue:** Drag-and-drop, file type/size validation, simulated progress bar per file, cancel in-flight upload, retry failed upload, clean up preview Blob URLs on destroy.
7. **Infinite Scroll / Virtualized Card List** with category filters and preserved scroll position.
8. **Custom Reusable Toast / Modal Service** using Angular CDK Overlay (or dynamic component creation) with auto-dismiss pause on hover and stacking.

---

### Week 7: Frontend System Design, SSR, Microfrontends, Security, Testing & DevOps
*This is what separates Lead Engineers from Mid-level Angular developers.*

- **Frontend System Design Framework (use RADIO):**
  - **R**equirements (functional + scale + NFRs: 100k rows, offline?, a11y, i18n, browser matrix)
  - **A**rchitecture (component tree, module boundaries, smart vs dumb/presentational)
  - **D**ata Model & State (local signal vs shared store vs URL vs server cache; pagination vs cursor)
  - **I**nterface / API contracts (REST shape, error codes, optimistic updates, batching, caching headers)
  - **O**ptimizations (virtualization, `@defer`, CDN, RBAC, security, observability/Sentry, testing)
- **SSR & Hydration:** Angular SSR flow, Event Replay, Non-destructive Hydration, **Incremental Hydration**, `isPlatformBrowser` / `afterNextRender` for `window`/`document` access, `TransferState`, SEO & LCP trade-offs (and when CSR is actually better, e.g., authenticated internal MDM portals).
- **Architecture at Scale:** Monorepo (Nx — affected builds, module boundary lint rules), **Microfrontends** (Module Federation / Native Federation — versioning, shared deps, routing, auth sharing, CSS isolation, *and when NOT to use MFEs*).
- **Security (OWASP Frontend):**
  - **XSS** (how Angular auto-escapes, risks of `[innerHTML]` & `bypassSecurityTrust*`, CSP headers).
  - **CSRF** (`SameSite` cookies, XSRF tokens).
  - **Auth storage trade-offs** (`HttpOnly` secure cookies vs `localStorage` JWT).
  - Supply chain & dependency auditing, never trusting frontend RBAC alone.
- **Accessibility (a11y) & i18n:** Semantic HTML, ARIA roles/live regions, keyboard focus trapping in modals/drawers, color contrast, `@angular/localize` vs `ngx-translate`/Transloco.
- **Testing Strategy:**
  - Testing pyramid (Unit → Integration/Component → E2E).
  - Jasmine/Karma (`TestBed`, `ComponentFixture`, `HttpTestingController`, `fakeAsync`/`tick`, spies, stubbing child components) + **Angular Testing Library** / **Component Harnesses** + **Vitest / Jest** awareness + **Playwright** basics.
  - How to test Signals, `input()`, `effect()`, RxJS marble tests, and functional guards/interceptors.
- **Docker & CI/CD:** Multi-stage Dockerfile (`node:22-alpine` build → `nginx:alpine` serve), Nginx `try_files $uri $uri/ /index.html;`, runtime environment config (no secrets baked into JS bundle!), CI pipeline (lint → typecheck → test → build → bundle budget check → deploy).
- **Node.js / Express / MongoDB Quick Refresh:** REST status codes, middleware, CORS, JWT access + refresh flow, MongoDB indexing (`explain()`), pagination (`skip/limit` vs cursor), basic aggregation pipeline, Mongoose lean queries.

---

### Week 8: Resume Defense, Lead Stories & Mock Interviews
*Convert knowledge into calm, structured, senior-level communication.*

- Drill every question in **Section 3** out loud (keep each initial answer to **90–120 seconds**, then invite follow-ups).
- Do **3–4 full mock interviews** (record yourself on at least one to catch filler words, rambling, and jumping into code without clarifying requirements).
- Prepare **8–10 STAR stories** specifically calibrated for Lead Engineer scope (details below).
- Review **Angular release highlights** once more so you sound fluent and current without bluffing.
- Prepare **5 sharp questions to ask interviewers** (e.g., Angular version & migration roadmap, state management philosophy, testing stack & CI budgets, frontend architecture ownership, definition of success at 90 days).

---

## 3. Resume-Specific Deep-Dive Question Bank

Prepare crisp, battle-tested answers for these — you are almost guaranteed to get at least 5 of them:

### On Free Text Search (FTS) — *"reduced page load time by 35%"*
1. **What exact bottleneck caused the slowness before your redesign?** (Was it initial JS bundle, API latency/over-fetching, synchronous rendering of huge DOM, missing debouncing, or change detection thrashing?)
2. **How did you measure the 35% improvement?** (Name the metric: LCP, Time to Interactive, API response time, DOM nodes, Chrome DevTools Performance trace, Lighthouse — and conditions like throttling/dataset size.)
3. **If you had to redesign FTS again today in Angular 22, what would you change?** (`@defer` heavy panels, Signals + `linkedSignal` for dependent filters, `httpResource` or `switchMap` + `toSignal`, URL-synced filters, virtual scrolling, server-side search tuning.)

### On User Management — *"personas, roles, permissions, security settings"*
4. **Walk through how a user logs in, fetches permissions, and gets gated across routes, tabs, and buttons.**
5. **What's the difference between Authentication and Authorization? Where can frontend RBAC fail?** (Always emphasize backend enforcement + `CanMatchFn` to avoid loading privileged bundles + handling mid-session permission revocation/403.)
6. **How do you handle an expired JWT when 6 dashboard API calls fire simultaneously?** (Single-flight refresh token queue with `BehaviorSubject`/promise lock inside functional `HttpInterceptorFn`.)

### On Manage Attributes & Data Grid — *"copy-paste support, Wijmo, Bravo Award"*
7. **How did you implement Excel-like copy-paste in the data grid?** (Parsing clipboard TSV, handling quoted newlines, column type validation, mapping header/selection offsets, batching updates instead of triggering change detection per cell, partial failure UX, undo/redo.)
8. **How do you dynamically render heterogeneous attribute editors (text, LOV, date, boolean, multi-value) without turning the component into a 2,000-line monster?** (Config/schema-driven renderer, registry map or dynamic component / `@switch`, custom CVAs, shared validation factory.)
9. **What caused the Bravo Award impact — what technical or UX problem did you solve that others missed?**

### On Video Streaming, PDF Viewer & Show More Panel
10. **How did you prevent memory leaks and bloated initial bundles from the Video/PDF viewers?** (Lazy routes / `@defer`, dynamic imports, `URL.revokeObjectURL`, aborting fetches on destroy, HTTP Range streaming, avoiding unsafe `DomSanitizer` bypasses.)

### On Angular Version, NgRx & Testing
11. **Your resume says "Angular 14+" — which version are you on in production, and how would you migrate a large enterprise app to Standalone + OnPush + Zoneless?** (Incremental plan: schematics, route-by-route standalone, fix impure mutations, `OnPush` lint/audit, RxJS → Signals where it clarifies code, remove `Zone.js` last with stability debugging.)
12. **You list NgRx — describe a real feature where NgRx helped and one where you would avoid it.**
13. **You list Jasmine/Karma and "<1% defect rate" — how do you decide what to unit test vs integration test vs E2E test, and how do you handle Karma's deprecation?**

### On Lead Engineer Ownership (STAR Stories to Prepare)
| Theme | Story Idea from Your Resume |
| :--- | :--- |
| **Architecture & Ambiguity** | Designing User Management (personas/roles/permissions) from vague requirements with POs & architects |
| **Performance Win** | Free Text Search redesign (35% improvement) |
| **Innovation / Impact** | Manage Attributes / Copy-paste Data Grid (Bravo Award) |
| **Debugging Under Pressure** | Hardest production bug / critical customer support escalation (from 50+ calls) |
| **Mentoring & Code Quality** | A PR review where you caught a subtle architectural/memory/RxJS issue and coached a junior |
| **Conflict / Trade-off** | Disagreeing constructively with a PO, architect, or backend dev on scope vs tech debt |
| **Failure / Lesson Learned** | A mistake that shipped or delayed a sprint and what process/guardrail you added afterward |
| **Reusability / Scale** | Reusable component library/patterns that drove the 25% dev-time reduction |

---

## 4. High-Frequency Frontend System Design Prompts

Practice whiteboarding each in 35–40 minutes (using RADIO):

1. **Design an Enterprise MDM Attribute Management Console** (100+ dynamic attributes per SKU, draft vs published, bulk edit, permissions, audit trail, validation).
2. **Design a Large Editable Data Grid (50,000+ rows)** (virtualization, sticky headers/columns, filtering/sorting, Excel copy-paste, conflict handling on concurrent edits).
3. **Design a Global Free Text Search & Faceted Filter Experience** (autocomplete, caching, stale cancellation, shareable URLs, analytics/highlighting, graceful degradation).
4. **Design a Multi-Tenant RBAC & Admin Portal** (dynamic menus, permission caching, token refresh, audit logs, session timeout warning, feature flags).
5. **Design a Media Document Review Platform** (PDF viewer + video streaming + annotations + Show More metadata panel + lazy loading + security).
6. **Design a Scalable Angular Microfrontend Platform** for 5 product teams shipping independently (shell app, design system, auth/state sharing, version drift, rollback).

---

## 5. Daily 1–2 Hour Execution Schedule (56-Day Tracker)

Every day follows a simple **90-minute split** (scale down to 60 min on busy days, up to 120 min when coding feels good):
- **Learn (30–40 min):** Focused YouTube video from **Section 6** (at 1.25×–1.5× speed — pause and rewind only on tough mechanics).
- **Practice (40–60 min):** Code it, profile it, or whiteboard it — no passive watching.
- **Recall (10–20 min):** Close notes and explain 2–3 interview answers out loud (or jot bullet answers).

### Week 1 — JS, Browser Internals & TypeScript (Dec 21 – Dec 27)
- [ ] **Day 1 (Mon):** Execution context, hoisting, TDZ, closures, `this` (`call`/`apply`/`bind`) — 90 min
- [ ] **Day 2 (Tue):** Prototypes, classes, ES6+ quirks + Event loop (microtasks vs macrotasks) — 90 min
- [ ] **Day 3 (Wed):** Promises (`all`, `allSettled`, `race`, `any`), `async/await` + code `Promise.all` — 90 min
- [ ] **Day 4 (Thu):** Code `debounce`, `throttle`, and `deepClone` from scratch + explain memory leaks — 90 min
- [ ] **Day 5 (Fri):** Browser internals: Critical Rendering Path, reflow/repaint, CORS, storage options — 90 min
- [ ] **Day 6 (Sat):** TS generics, `keyof`/`typeof`, narrowing, `unknown`/`never`, utility types — 90–120 min
- [ ] **Day 7 (Sun):** TS mapped/conditional types, discriminated unions + 30-min Week 1 self-quiz — 90 min

### Week 2 — Modern Angular Core: v14 → v22 (Dec 28 – Jan 3)
- [ ] **Day 8 (Mon):** Standalone architecture, `bootstrapApplication`, `provideRouter`/`provideHttpClient`, v14→v22 changelog — 90 min
- [ ] **Day 9 (Tue):** DI deep dive: `inject()`, hierarchical injectors, `InjectionToken`, `multi`, modifiers, `@Service` — 90 min
- [ ] **Day 10 (Wed):** Signals core: `signal`, `computed`, `effect` (and pitfalls), `untracked`, `linkedSignal` — 90 min
- [ ] **Day 11 (Thu):** `resource()` & `httpResource()`, component signal APIs (`input`, `output`, `model`, queries) — 90 min
- [ ] **Day 12 (Fri):** Modern templates: `@if`, `@for` (`track`), `@switch` (multi-case), `@let`, `@defer` triggers — 90 min
- [ ] **Day 13 (Sat):** Build a mini Angular Standalone app using Signals + `@defer` + `httpResource` (Part 1) — 90–120 min
- [ ] **Day 14 (Sun):** Finish mini app + practice explaining *"How v22 differs from v14"* aloud — 90 min

### Week 3 — Change Detection, Zoneless & Performance (Jan 4 – Jan 10)
- [ ] **Day 15 (Mon):** How `Zone.js` works + `ExpressionChangedAfterItHasBeenCheckedError` causes & real fixes — 90 min
- [ ] **Day 16 (Tue):** `OnPush` (default in v22 vs `Eager`), exact 5 triggers, immutability, pure vs impure pipes — 90 min
- [ ] **Day 17 (Wed):** Zoneless architecture (`provideZonelessChangeDetection`), 3rd-party lib integration, migration steps — 90 min
- [ ] **Day 18 (Thu):** `ChangeDetectorRef` methods + virtual scrolling (`cdk-virtual-scroll-viewport`) — 90 min
- [ ] **Day 19 (Fri):** Bundle optimization: lazy routes, preloading, tree-shaking, bundle analyzer, budgets — 90 min
- [ ] **Day 20 (Sat):** Hands-on: build & profile a slow 10k-row list in Chrome DevTools; fix with `OnPush`/Signals/`track` — 90–120 min
- [ ] **Day 21 (Sun):** Core Web Vitals (LCP/INP/CLS) + draft your **FTS 35% speedup** technical explanation — 90 min

### Week 4 — RxJS Mastery, Interop & NgRx (Jan 11 – Jan 17)
- [ ] **Day 22 (Mon):** Cold vs Hot, `Subject`/`BehaviorSubject`/`ReplaySubject`/`AsyncSubject`, `shareReplay` pitfall — 90 min
- [ ] **Day 23 (Tue):** `switchMap`, `exhaustMap`, `concatMap`, `mergeMap` — code one real scenario for each — 90 min
- [ ] **Day 24 (Wed):** `combineLatest`/`forkJoin`/`withLatestFrom`/`zip`, `debounceTime` + `distinctUntilChanged` — 90 min
- [ ] **Day 25 (Thu):** Error handling (`catchError` placement, `retry`) + cleanup (`takeUntilDestroyed`, `DestroyRef`) — 90 min
- [ ] **Day 26 (Fri):** Signals ↔ RxJS interop (`toSignal`, `toObservable`) + when to pick each — 90 min
- [ ] **Day 27 (Sat):** NgRx full flow (Actions, Reducers, Selectors, Effects, Entity) + **SignalStore** — 90–120 min
- [ ] **Day 28 (Sun):** Build a mini SignalStore/RxJS attribute catalog slice + answer *"when NOT to use NgRx"* — 90 min

### Week 5 — Enterprise Patterns (Jan 18 – Jan 24)
- [ ] **Day 29 (Mon):** Reactive Forms deep dive + typed forms + **Angular 22 Signal Forms** (`SignalFormControl` bridge) — 90 min
- [ ] **Day 30 (Tue):** Dynamic metadata-driven forms (Manage Attributes pattern) + async/cross-field validators — 90 min
- [ ] **Day 31 (Wed):** Build a custom `ControlValueAccessor` (reusable input/tag picker) — 90 min
- [ ] **Day 32 (Thu):** Routing & RBAC: `CanMatchFn` vs `CanActivateFn`, `CanDeactivateFn`, parent param inheritance, `*hasPermission` — 90 min
- [ ] **Day 33 (Fri):** Functional `HttpInterceptorFn`: auth headers + **single-flight JWT refresh token queue** — 90 min
- [ ] **Day 34 (Sat):** Data Grid copy-paste design (Clipboard API, TSV parse, batch diff, undo/redo) + PDF/Video Blob cleanup — 90–120 min
- [ ] **Day 35 (Sun):** Content projection (`ng-content`, `ngTemplateOutlet`), CDK Overlay/A11y, reusable library design — 90 min

### Week 6 — Timed Machine Coding Drills (Jan 25 – Jan 31)
*Spend 60–75 min building under a timer (no AI autocomplete) + 25–35 min reviewing edge cases.*
- [ ] **Day 36 (Mon):** Build **#1 Free Text Search** with debounce, `switchMap`, highlight, URL sync — 90–120 min
- [ ] **Day 37 (Tue):** Build **#2 Dynamic Metadata-Driven Form** ("Mini Manage Attributes") — 90–120 min
- [ ] **Day 38 (Wed):** Build **#3 Editable Data Grid** with sort, inline validation & TSV copy-paste — 90–120 min
- [ ] **Day 39 (Thu):** Build **#4 RBAC Permission Matrix** with bulk toggle, diff & unsaved guard — 90–120 min
- [ ] **Day 40 (Fri):** Build **#5 Multi-Select Chip CVA** integrated with Reactive Forms — 90 min
- [ ] **Day 41 (Sat):** Build **#6 File Upload + Preview Queue** with cancel/retry & Blob cleanup — 90–120 min
- [ ] **Day 42 (Sun):** Build **#7 Toast/Modal Service** (or refactor your weakest build from Days 36–41) — 90 min

### Week 7 — System Design, SSR, MFE, Security, Testing & DevOps (Feb 1 – Feb 7)
- [ ] **Day 43 (Mon):** RADIO framework + System Design #1: **Enterprise MDM Attribute Console** — 90 min
- [ ] **Day 44 (Tue):** System Design #2: **50k-Row Editable Grid** + #3: **Global FTS & Faceted Search** — 90–120 min
- [ ] **Day 45 (Wed):** Angular SSR, Hydration, **Incremental Hydration**, `TransferState`, when CSR wins — 90 min
- [ ] **Day 46 (Thu):** Monorepos (Nx) & **Microfrontends** (Module/Native Federation, trade-offs, pitfalls) — 90 min
- [ ] **Day 47 (Fri):** Security (XSS, CSP, CSRF, `HttpOnly` cookie vs `localStorage`) + a11y & i18n — 90 min
- [ ] **Day 48 (Sat):** Testing: Jasmine/Karma (`TestBed`, `HttpTestingController`, `fakeAsync`), Signal tests, Vitest/Jest & Playwright — 90–120 min
- [ ] **Day 49 (Sun):** Docker multi-stage build + Nginx SPA config + CI pipeline + Node/Express/MongoDB quick refresh — 90 min

### Week 8 — Resume Defense, Lead Stories & Mock Interviews (Feb 8 – Feb 14)
- [ ] **Day 50 (Mon):** Fix resume typos + write crisp 2-min technical pitches for **FTS, RBAC, Manage Attributes, Grid, Media** — 90 min
- [ ] **Day 51 (Tue):** Write & rehearse all **8 Lead-level STAR stories** (table in Section 3) — 90 min
- [ ] **Day 52 (Wed):** **Mock Interview #1:** JS/TS + Core Angular (v14→v22, Signals, Zoneless, RxJS, NgRx) — 90 min
- [ ] **Day 53 (Thu):** Review Day 52 weak spots + re-code any shaky operator/utility — 90 min
- [ ] **Day 54 (Fri):** **Mock Interview #2:** Live Machine Coding (60 min) + 30 min feedback/refactor — 90 min
- [ ] **Day 55 (Sat):** **Mock Interview #3:** Frontend System Design (45 min) + Resume/Lead Behavioral (45 min) — 90–120 min
- [ ] **Day 56 (Sun):** Light final review of Scorecard below + prepare 5 questions to ask interviewers — 60–90 min

> [!IMPORTANT]
> **Missed a day? Don't double up into 4-hour cramming.** Just shift forward by one day — consistency beats intensity. On a 60-minute emergency day, do **only** the core concept + 2 aloud interview answers.

### "Ready to Crack Any Angular Interview" Scorecard
Check these off honestly before your target interviews:
- [ ] Can explain Event Loop, closures, `this`, Promise combinators, and code `debounce`/`throttle`/`Promise.all` cleanly.
- [ ] Can articulate TS generics, discriminated unions, conditional types, and utility types fluently.
- [ ] Can clearly compare **v14 vs v22** (Standalone, `@if`/`@for`/`@defer`, Signals, `linkedSignal`, `resource`/`httpResource`, Signal Forms, default `OnPush`, Zoneless, `@Service`).
- [ ] Can trace Change Detection **with and without `Zone.js`**, and diagnose `ExpressionChangedAfterItHasBeenCheckedError` and real perf bottlenecks in DevTools.
- [ ] Can pick `switchMap` vs `exhaustMap` vs `concatMap` vs `mergeMap` instantly and handle errors without killing outer streams.
- [ ] Can explain full **NgRx** + **SignalStore** + Signals-only service trade-offs clearly.
- [ ] Can build a complete **debounced FTS, dynamic form, CVA, or RBAC matrix** live in 60 min with zero memory leaks and proper error/empty/loading states.
- [ ] Can explain Angular **SSR/Hydration/Incremental Hydration**, **Microfrontends**, **XSS/CSRF/JWT refresh queues**, **Testing pyramid + Karma→Vitest**, and **multi-stage Docker/Nginx**.
- [ ] Have **defensible technical numbers & architecture stories** for every single bullet on your resume.
- [ ] Have **8 crisp Lead-level STAR stories** ready with clear "I" decisions, trade-offs, and measurable outcomes.

---

## 6. Curated Learning Sources (YouTube-First)

Stick to **one channel per topic** so your 1–2 hours go into learning and coding, not searching YouTube.

### Week-by-Week YouTube Map
| Week | Primary YouTube Channels | One-Click Topic Searches (YouTube) | Quick Reference Doc |
| :--- | :--- | :--- | :--- |
| **Wk 1: JS, Browser & TS** | [Akshay Saini](https://www.youtube.com/@akshaymarch7) (*Namaste JavaScript*), [Matt Pocock](https://www.youtube.com/@mattpocockuk) (*Total TypeScript*), [Philip Roberts — Event Loop (JSConf EU)](https://www.youtube.com/watch?v=8aGhZQkoFbQ) | [Namaste JS S1 & S2](https://www.youtube.com/results?search_query=Namaste+JavaScript+Akshay+Saini+playlist) · [JS debounce/throttle polyfill](https://www.youtube.com/results?search_query=JavaScript+debounce+throttle+polyfill) · [TS generics & mapped types](https://www.youtube.com/results?search_query=Matt+Pocock+TypeScript+generics+mapped+types) | [MDN Web Docs](https://developer.mozilla.org/) & [typescriptlang.org](https://www.typescriptlang.org/docs/) |
| **Wk 2: Modern Angular (v14 → v22)** | [Angular (Official)](https://www.youtube.com/@Angular), [Decoded Frontend](https://www.youtube.com/@DecodedFrontend), [Deborah Kurata](https://www.youtube.com/@deborah_kurata), [Rainer Hahnekamp](https://www.youtube.com/@RainerHahnekamp), [Joshua Morony](https://www.youtube.com/@JoshuaMorony) | [Angular Signals & linkedSignal](https://www.youtube.com/results?search_query=Angular+signals+complete+tutorial+computed+linkedSignal) · [httpResource / resource API](https://www.youtube.com/results?search_query=Angular+httpResource+resource+API+tutorial) · [Angular v22 & Signal Forms](https://www.youtube.com/results?search_query=Angular+22+new+features+Signal+Forms) · [Angular DI & inject()](https://www.youtube.com/results?search_query=Decoded+Frontend+Angular+DI+inject) | [angular.dev](https://angular.dev/) |
| **Wk 3: Change Detection, Zoneless & Perf** | [Decoded Frontend](https://www.youtube.com/@DecodedFrontend), [Deborah Kurata](https://www.youtube.com/@deborah_kurata), [Angular (Official)](https://www.youtube.com/@Angular), [Monsterlessons Academy](https://www.youtube.com/@monster_lessons) | [Zoneless Change Detection](https://www.youtube.com/results?search_query=Zoneless+change+detection+Angular+Decoded+Frontend) · [Zone.js → Zoneless migration](https://www.youtube.com/results?search_query=Migrating+Zone.js+to+Zoneless+Deborah+Kurata) · [OnPush & DevTools profiling](https://www.youtube.com/results?search_query=Angular+OnPush+performance+Chrome+DevTools) · [CDK Virtual Scroll](https://www.youtube.com/results?search_query=Angular+CDK+virtual+scroll+tutorial) | [angular.dev/best-practices](https://angular.dev/best-practices/runtime-performance) |
| **Wk 4: RxJS & NgRx / SignalStore** | [Deborah Kurata](https://www.youtube.com/@deborah_kurata), [Angular University](https://www.youtube.com/@AngularUniversity), [Decoded Frontend](https://www.youtube.com/@DecodedFrontend), [Joshua Morony](https://www.youtube.com/@JoshuaMorony) | [switchMap/exhaustMap/concatMap](https://www.youtube.com/results?search_query=RxJS+switchMap+exhaustMap+concatMap+mergeMap) · [toSignal & toObservable](https://www.youtube.com/results?search_query=Angular+toSignal+toObservable+interop) · [NgRx SignalStore crash course](https://www.youtube.com/results?search_query=NgRx+Signal+Store+crash+course+Angular+University) · [NgRx Effects error handling](https://www.youtube.com/results?search_query=NgRx+Effects+error+handling+best+practices) | [rxjs.dev](https://rxjs.dev/) & [ngrx.io](https://ngrx.io/) |
| **Wk 5: Enterprise Patterns (Forms, RBAC, Interceptors, CVA)** | [Decoded Frontend](https://www.youtube.com/@DecodedFrontend), [Academind](https://www.youtube.com/@academind), [Angular University](https://www.youtube.com/@AngularUniversity), [Monsterlessons Academy](https://www.youtube.com/@monster_lessons) | [ControlValueAccessor](https://www.youtube.com/results?search_query=Angular+ControlValueAccessor+Decoded+Frontend) · [Dynamic Reactive Forms](https://www.youtube.com/results?search_query=Angular+dynamic+reactive+forms+metadata) · [Interceptor refresh token](https://www.youtube.com/results?search_query=Angular+functional+HTTP+interceptor+refresh+token) · [CanMatch RBAC guard](https://www.youtube.com/results?search_query=Angular+CanMatch+guard+RBAC+permissions) | [angular.dev/guide/forms](https://angular.dev/guide/forms) |
| **Wk 6: Machine Coding** | [Learner's Bucket](https://www.youtube.com/@Learnersbucket), [JsCafe](https://www.youtube.com/@js_cafe), [RoadsideCoder](https://www.youtube.com/@RoadsideCoder) | [Machine Coding playlist](https://www.youtube.com/results?search_query=Learners+Bucket+machine+coding+playlist) · [Angular typeahead RxJS](https://www.youtube.com/results?search_query=Angular+autocomplete+typeahead+RxJS) · [Editable table validation](https://www.youtube.com/results?search_query=Angular+editable+table+inline+validation) | Your own VS Code / StackBlitz |
| **Wk 7: System Design, SSR, MFE, Security, Testing & Docker** | [JsCafe](https://www.youtube.com/@js_cafe), [Decoded Frontend](https://www.youtube.com/@DecodedFrontend), [Rainer Hahnekamp](https://www.youtube.com/@RainerHahnekamp), [Manfred Steyer](https://www.youtube.com/@ManfredSteyer), [TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana) | [Frontend System Design Yatra](https://www.youtube.com/results?search_query=Frontend+System+Design+Yatra+JsCafe) · [Microfrontends Module Federation](https://www.youtube.com/results?search_query=Angular+microfrontends+Module+Federation+Manfred+Steyer) · [SSR Incremental Hydration](https://www.youtube.com/results?search_query=Angular+SSR+incremental+hydration) · [Angular Testing (Vitest/Jest)](https://www.youtube.com/results?search_query=Angular+testing+TestBed+Vitest+Jest) · [Docker Angular Nginx](https://www.youtube.com/results?search_query=Docker+multi-stage+build+Angular+Nginx) | [web.dev](https://web.dev/explore/learn-core-web-vitals) & [owasp.org](https://owasp.org/) |
| **Wk 8: Resume, Lead & Mock Interviews** | [Angular (Official)](https://www.youtube.com/@Angular), [Decoded Frontend](https://www.youtube.com/@DecodedFrontend) | [Senior Angular mock interview](https://www.youtube.com/results?search_query=Senior+Angular+mock+interview) · [Frontend system design mock](https://www.youtube.com/results?search_query=Frontend+system+design+mock+interview) · [Lead STAR behavioral prep](https://www.youtube.com/results?search_query=Engineering+Lead+behavioral+interview+STAR+method) | Your resume + Section 3 Q&A |

### Best GitHub Repos & Real Interview Q&A Banks
| Category | Repository / Platform | Best Used For |
| :--- | :--- | :--- |
| **Angular Q&A** | [sudheerj/angular-interview-questions](https://github.com/sudheerj/angular-interview-questions) | ~300 core Angular Q&As (architecture, DI, lifecycle, directives, pipes, routing, forms) |
| **Angular Q&A (Modern)** | [greatfrontend/top-angular-interview-questions](https://github.com/greatfrontend/top-angular-interview-questions) & [greatfrontend.com](https://www.greatfrontend.com/) | Modern Angular coding prompts, automated tests, and system design breakdowns (free tier + paid) |
| **JavaScript Q&A (Huge)** | [sudheerj/javascript-interview-questions](https://github.com/sudheerj/javascript-interview-questions) | 1,000+ real JS interview Q&As with concise answers |
| **JS Output / Trick Quizzes** | [lydiahallie/javascript-questions](https://github.com/lydiahallie/javascript-questions) | Snippet output prediction (event loop, hoisting, `this`, closures, coercion) |
| **TypeScript Puzzles** | [type-challenges/type-challenges](https://github.com/type-challenges/type-challenges) | Hands-on generics, mapped/conditional types, and utility-type challenges (Easy → Medium is enough) |
| **Machine Coding** | [sadanandpai/frontend-mini-challenges](https://github.com/sadanandpai/frontend-mini-challenges) | Real UI mini-apps & machine coding prompts across Vanilla JS & frameworks (incl. Angular) |
| **Frontend System Design & Handbook** | [yangshun/front-end-interview-handbook](https://github.com/yangshun/front-end-interview-handbook) | Trivia, JS coding, system design guide, and behavioral prep (by ex-Meta Staff Eng) |
| **General Frontend Checklist** | [h5bp/Front-end-Developer-Interview-Questions](https://github.com/h5bp/Front-end-Developer-Interview-Questions) | HTML, CSS, JS, accessibility, and performance checklist to self-test gaps |
| **Quick Revision** | [InterviewBit Angular Questions](https://www.interviewbit.com/angular-interview-questions/) | Fast scenario-based Q&A skim right before an interview |

> [!WARNING]
> **Watch for outdated answers in older Q&A repos!** Community repos like `sudheerj/angular-interview-questions` are gold for fundamentals (DI, lifecycle, RxJS, forms), **but** may still show `NgModule` / `*ngIf` / `trackBy` / Karma answers. Always mentally translate them to **modern Angular 19–22** (Standalone, `@if`/`@for` with `track`, `inject()`, Signals, `OnPush` default, Zoneless, Signal Forms, Vitest/Jest).

### Anti-Tutorial-Hell Rules (Critical for YouTube Learners)
1. **Hard cap videos at 30–40 min/day.** Watch at **1.25×–1.5× speed** and stop once you grasp the *why*.
2. **Pause and predict.** Whenever the creator is about to fix a bug or choose an RxJS operator, pause for 10 seconds and say your answer out loud first.
3. **Never copy-paste video code passively.** Close the video and rebuild the core mechanic in a tiny repo/StackBlitz during your 40–60 min Practice block.
4. **Stay modern on Angular videos:** For Weeks 2–5, filter YouTube results to **Upload date: This year / Last 2 years** (or look for Standalone + Signals syntax). Only watch older classic videos when learning timeless fundamentals (JS event loop, RxJS operators, CVA concepts).
