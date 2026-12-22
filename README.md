# GateKeeper 🛡️

**API Security Scanner** — a safe, read-only scanner that checks APIs for common
security misconfigurations inspired by the
[OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/).

> Status: **early scaffold.** The repository structure and project plan are in
> place; the scanner implementation is in progress. No features below should be
> read as shipped yet.

GateKeeper is a portfolio project by **Pinaki Choudhuri**, built alongside
[HexSniff](https://github.com/pinaki-bit/hexsniff) (network detection) and
Candiq (candidate screening) to demonstrate SDE + cybersecurity skills:
secure backend design, offensive/defensive thinking, and clear reporting.

## Planned features

- `POST /scan` — submit an API URL (with optional headers / auth token) and
  receive a structured report: findings with severity
  (critical / high / medium / low / info), evidence (masked), remediation
  guidance, and an overall score (0–100) with a letter grade.
- **Safe, read-only checks only** — no destructive or brute-force payloads:
  - Security headers (HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`)
  - CORS misconfiguration (wildcard / reflected origin with credentials)
  - HTTPS/TLS presence
  - Verbose error / stack-trace leakage
  - Rate-limit header presence
  - JWT flaws when a token is provided (`alg: none`, missing/expired `exp`,
    sensitive claims)
  - HTTP methods exposure (`OPTIONS`, e.g. `TRACE` / `PUT` / `DELETE`)
  - Sensitive data patterns in responses (masked in reports)
  - Server / framework version disclosure
- **SSRF guard** — private, loopback, link-local and cloud-metadata addresses
  are blocked by default; only URLs the user explicitly provides are scanned,
  with strict timeouts and rate limiting on GateKeeper's own API.
- **Dashboard UI** — enter a URL, view the score and findings grouped by
  severity, and export the report as JSON.
- **Tests** — pytest suite with mocked HTTP covering scoring, header/CORS/JWT
  checks, and the SSRF guard.

## OWASP API Security Top 10 mapping (planned checks)

| OWASP category | GateKeeper check |
| --- | --- |
| API2:2023 Broken Authentication | JWT `alg: none`, expiry and sensitive-claim checks |
| API3:2023 Broken Object Property Level Authorization | Sensitive data patterns in responses |
| API4:2023 Unrestricted Resource Consumption | Rate-limit header presence |
| API7:2023 Server Side Request Forgery | SSRF guard on scan targets (defensive design) |
| API8:2023 Security Misconfiguration | Security headers, CORS, HTTPS, verbose errors, HTTP methods, version disclosure |

Categories that require authenticated, application-specific testing
(e.g. API1 BOLA, API5 Broken Function Level Authorization) are out of scope
for a safe, unauthenticated scanner and are intentionally not claimed.

## Planned tech stack

- **Backend:** Python + FastAPI
- **Frontend:** React/Vite or a lightweight static UI served by FastAPI
- **Tests:** pytest with mocked HTTP
- **Deployment:** Docker / Docker Compose

## Repository structure

```text
gatekeeper/
├── backend/    # FastAPI scanner service (planned)
├── frontend/   # Dashboard UI (planned)
├── tests/      # pytest suite (planned)
├── README.md
├── LICENSE
└── .gitignore
```

## Roadmap

- [ ] Repository scaffold and project plan
- [ ] FastAPI backend with `POST /scan` and `GET /health`
- [ ] Core checks: headers, CORS, HTTPS, version disclosure
- [ ] JWT, sensitive-data, verbose-error and methods checks
- [ ] SSRF guard, timeouts and API rate limiting
- [ ] Scoring (0–100 + grade) and JSON report export
- [ ] Dashboard UI
- [ ] pytest suite with mocked HTTP
- [ ] Dockerfile + Docker Compose
- [ ] Demo deployment and screenshots

## Safety & ethics

Only scan APIs you own or have **explicit permission** to test. GateKeeper is
designed for defensive use: checks are read-only, non-destructive, and rate
limited, and private/metadata network addresses are blocked by default.
Unauthorized scanning of third-party systems may be illegal.

## Author

**Pinaki Choudhuri** — B.Tech CSE (Cyber Security & Forensics), Adamas
University, Kolkata (2027).
GitHub: [@pinaki-bit](https://github.com/pinaki-bit) ·
LinkedIn: [pinaki-choudhuri](https://www.linkedin.com/in/pinaki-choudhuri-80281423b/)

## License

[MIT](LICENSE) © Pinaki Choudhuri
