# Frontend System Design: detailed talking points

Adapted from [devkodeio/frontend-system-design](https://github.com/devkodeio/frontend-system-design) (MIT licensed, see `LICENSE`).

## Requirements and design discussion

**PRD / design document**
- Identify scope and requirements
- Review your understanding with stakeholders

**Design / wireframe discussion**
- Think like an architect; don't limit the design by team bandwidth, capacity or time
- Discuss edge cases
- Robustness: handle single points of failure (monitoring, logging)

**Identify the business**
- B2B, B2C, internal product, or customer-facing product?

**Identify the platform:** desktop, mobile, tablet

**Identify the users (know your audience)**
- Surveys
- Locations and devices
- Internet speed
- Users' technical knowledge
- A pilot product, sometimes, to understand the audience

**Design approach**
- Responsive vs adaptive design
- Desktop-first vs mobile-first

**APIs**
- REST / GraphQL / RPC
- JSON / Protocol Buffers

**Role-based management**
- Large systems need role-based access and permissions
- Authentication and authorization
- Read / write / view permissions
- Route- and component-level access

## Choosing the right platform

- **Single-page applications:** no page reload on navigation; weak SEO (unsuitable for blogs and news products)
- **Multi-page applications:** a page reload on every navigation
- **Progressive web apps:** offline support and native-like features
- **Server-side rendering:** better SEO

Questions to discuss:
- Are users on mobile?
- Is SEO needed?
- Is an SPA enough? Is a PWA enough (service worker, web worker)?
- How do SSR, SSG and CSR compare for this use case?
- Is there a pricing model (subscriptions, paid APIs)?
- Is the app frontend-heavy or backend-heavy?
- Does the team have the skills?
- Is it canvas- or SVG-heavy (like Figma or draw.io)?
- Is it WebRTC-heavy (video streaming)?

## User flow

- The product vision
- Build from scratch, or reuse existing functionality?
- Authentication and authorization (Google auth / OAuth)
- Work with the product manager to understand scope before designing
- Happy paths, edge cases and failure cases

## MVP

- Problem, then solution, then build the MVP, then ship it to customers
- Agree on the MVP phase with the product manager
- Discuss the roadmap and split the product into milestones
- Expect design and approach to change after the MVP ships

## Volume of operations

- Who the end users are
- QPS (queries per second)
- Load and stress testing
- Analytics in the app (Google Analytics, Sentry, New Relic); the data helps you scale

## SEO

- Crawling
- Heading tags and semantic tags
- Site ranking, sitemap, meta keywords
- Organic vs inorganic approaches
- Alt attributes
- 301 redirects (bad for SEO)
- robots.txt
- Open Graph protocol for social sharing

## Component-based design

- A deployment cycle (CI/CD) per component
- Monolith vs microservice architecture
- Micro-frontends (independent development and deployment for scale)
- Static vs dynamic components
- Iframe / app-shell approach

## State management

- How state is maintained across the application
- How user data is managed
- Libraries (Redux, Flux, NgRx, and similar)

## Handling APIs

- Short and long polling
- WebSockets for real-time features (chat, shared editors)
- Batched requests
- GraphQL
- Caching GET responses (caching middleware)
- Server-sent events (SSE)

## Optimizing images

- Descriptive alt attributes (also helps SEO)
- Load images by screen size (`srcset`)
- Compression (e.g. JPEG 2000)
- Image sitemaps
- SVGs for images that must scale without stretching
- Sprites for icons
- Progressive images and placeholders (e.g. BlurHash)

## Instrumentation

- Measurement and tracking keep a system stable
- Monitoring, error logging for tracing, debugging
- Log and track application events
- Analytics (GA); Sentry for error capture; New Relic for failure detection

## Versioning of artifacts

- Artifact tracking
- Rollback and backup mechanisms

## Performance optimization

- Bundling and compression: code splitting, Brotli, Gzip
- Web Vitals (FP, LCP, CLS, and others)
- Lighthouse / PageSpeed Insights
- A fast initial load
- Smooth interactions: loading indicators, light and meaningful animations, splash screens
- Consistent animation direction (a dialog that enters from the bottom exits at the bottom)
- Loading states while data is fetched: skeleton loaders, BlurHash
- Caching: API and resource caches (browser, memory, CDN, disk)
- Pagination vs infinite scroll
- Micro-interactions

## Internationalization and localization

- Localization
- Number, date and time formats
- Singular and plural forms
- Currency
- Keyboard usage
- Symbols, icons and colors
- Text and graphics can be misread or seen as insensitive in other languages and cultures
- Differing legal requirements

## Accessibility

- Alt attributes and ARIA labels
- Multi-device support and slow networks (adaptive loading)
- Color contrast and semantic tags

## Security

- Man-in-the-middle (MITM)
- Cross-site scripting (XSS)
- Cross-site request forgery (CSRF)
- Clickjacking
- Content Security Policy (CSP)
- CORS
- Security headers
- Useful references: the OWASP HTML5 Security Cheat Sheet, SSL server tests, HTTP header checkers, Express production security best practices

## Quality assurance and control

- Stable products succeed
- Standards at the code, artifact and asset levels
- Git hooks (pre-commit, Husky)
- Linters and static analyzers
- Unit tests
- Workflow / user-flow tests (e.g. Cypress)
- Integration tests
- An automation suite
- Cross-browser and cross-platform testing

## Governance

- Control workflows and protect assets
- Flow: UX design, then developers, then product managers, then UX design again, then QA
- Code-level governance, such as PR approvals (e.g. Gitflow)
- Artifact- and asset-level governance before go-live, such as product manager and stakeholder approval

## Release and non-functional requirements

- Experiment flags in the release cycle
- CI/CD (Docker, pipelines)
