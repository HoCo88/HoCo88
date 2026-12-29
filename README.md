# Jan Piskač

AI Product & Systems Engineer – Prague, Czechia.
Native iOS (Swift 6 / SwiftUI), TypeScript / Node.js, Python & Cloudflare Workers.

[janpiskac.cz/en/](https://janpiskac.cz/en/) · [LinkedIn](https://www.linkedin.com/in/janpiskac) · `jan@kilowatka.cz`

### Shipped, verifiable work

- **[Datovka by Freelax](https://apps.apple.com/cz/app/datovka-by-freelax/id6775908743)** ([freelax.cz](https://freelax.cz)) – native iPhone & iPad client for Czech government data mailboxes (ISDS). Encrypted pre-login push alerts via Cloudflare Workers & D1 (aligned-DKIM, P-256 ECDH + AES-256-GCM, Apple App Attest), deterministic PDF deadline extraction, explainable Semafor priority rules, verified QR Platba, and on-device CZ–EN neural translation (CTranslate2 / SentencePiece, zero cloud AI).
- **[Kilowatka](https://apps.apple.com/cz/app/kilowatka-ev-charging-prices/id6817321605)** ([kilowatka.cz](https://kilowatka.cz)) – native iOS EV charging price comparator covering 3,777 Czech stations, 57 operators, 251 tariffs, and 501 EV variants (Swift 6 / SwiftUI / MapKit, zero third-party Swift packages). Interactive 3D car stage, StoreKit 2, two Live Activities, 2-minute live charger availability via Cloudflare Workers, and an automated signed Python + Cloudflare Workers + GitHub Actions pricing pipeline (`v1.1.0` with connected-car telemetry and automatic logbook in final verification).
- **[Apartmány Míla](https://www.apartmanymila.cz)** ([case study, CZ](https://janpiskac.cz/rezervacni-system)) – production booking site and operations admin (React, Fastify, PostgreSQL) with a database-level double-booking constraint and bidirectional Booking.com / Airbnb iCal sync; GoPay payments and refunds built and tested, awaiting activation.
- **Personal Cross-Tool AI Engineering Harness (R&D)** – cross-model independent verification pipelines, deterministic Python safety hooks (secret scanning, push and worktree guards), modular cost/context observability extensions, and evidence-driven skills across Claude Code, Gemini, and Codex.

Most product and B2B work lives in private repositories – the contribution graph reflects active development. Every public claim stays bound to shipped releases, commits, and verification checks.
