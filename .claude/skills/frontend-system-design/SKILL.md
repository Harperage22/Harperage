---
name: frontend-system-design
description: Checklist and framework for frontend system design. Use when asked to design or architect a large frontend application (e.g. "design the frontend for X"), to prepare for or practice a frontend system design interview, or to review a frontend architecture for gaps. Covers requirements, SPA/MPA/PWA and SSR/SSG/CSR choices, APIs and real-time data, state management, performance, security, accessibility, i18n, testing and governance. Framework-agnostic.
---

# Frontend System Design

A framework-agnostic checklist for architecting large frontend applications and for answering frontend system design interview questions. Adapted from [devkodeio/frontend-system-design](https://github.com/devkodeio/frontend-system-design) (MIT licensed, see `LICENSE`).

## How to use this skill

- **Designing a real system or answering an interview question:** work through the three levels in order: engineering design, then high-level design, then low-level design. Start by clarifying requirements and scope. Don't jump to a tech stack. State your assumptions, then justify each choice against the use case (users, devices, SEO needs, real-time needs, scale).
- **Reviewing an existing design:** use the checklists below to find the areas the design doesn't cover. Report what is missing or weak and rank it by impact.
- **For depth on any topic,** read `reference.md` in this folder. It has the detailed talking points and links.

Breadth comes first: cover every relevant area briefly, then go deeper where the problem needs it (for example, real-time data for a chat app, or canvas rendering for a whiteboard).

## 1. Engineering design (context before architecture)

- Team size and existing knowledge base
- User base and user/client expectations
- Compliance and governance
- Open source vs proprietary
- Documentation / PRD
- Future roadmap

## 2. High-level design

- **Requirements:** scope from the PRD, reviewed with stakeholders; happy, edge and failure cases; single points of failure
- **Business type:** B2B vs B2C, internal vs customer-facing
- **Platform and users:** desktop/mobile/tablet; locations, devices, network speed, technical skill
- **Rendering approach:** SPA vs MPA vs PWA; SSR vs SSG vs CSR (weigh SEO, mobile, offline, frontend- vs backend-heavy, canvas/SVG-heavy, WebRTC-heavy)
- **Design approach:** responsive vs adaptive; desktop-first vs mobile-first
- **APIs:** REST / GraphQL / RPC; JSON vs Protocol Buffers
- **Tech stack** and tool integrations
- **MVP:** problem, then solution, then MVP; milestones and roadmap
- **Volume:** users, QPS, load/stress testing, analytics to guide scaling
- **SEO**
- **Component architecture:** monolith vs micro-frontends, component-wise CI/CD, app-shell/iframe approaches
- **State management**
- **Authentication, authorization and role-based access** (route- and component-level permissions)
- **Security**
- **Internationalization**
- **CI/CD, A/B testing, experiment flags**
- **E2E testing, QA and quality control**
- **Server-side architecture** as it affects the frontend

## 3. Low-level design

- Code/folder architecture
- System breakdown and component design
- Design system
- Form development
- Storage management (cookies, localStorage, IndexedDB, caches)
- API design and data fetching (polling, WebSockets, SSE, batching, caching)
- Routing
- Instrumentation (logging, monitoring, analytics, error tracking)
- CSS optimizations, image optimizations, lazy loading of modules
- Accessibility
- Pagination vs infinite scroll, debouncing, throttling
- Performance: Core Web Vitals (FCP, LCP, TTI, CLS)
- Versioning of artifacts, rollback and backup
- Unit testing

## Interview answer outline

1. Clarify requirements and scope (functional and non-functional); confirm the users, platforms and scale.
2. Sketch the high-level architecture: rendering strategy, main components, data flow, API contracts.
3. Go deep on the parts this problem stresses most (data model and state, real-time updates, rendering performance, offline support).
4. Cover the cross-cutting concerns: performance, security, accessibility, i18n, observability, testing.
5. Close with tradeoffs, the MVP vs later phases, and how you'd measure success.
