# fastify-playground

[![Application CI](https://img.shields.io/github/actions/workflow/status/janisto/fastify-playground/app-ci.yml?branch=main&label=application%20CI&logo=githubactions&logoColor=white)](https://github.com/janisto/fastify-playground/actions/workflows/app-ci.yml)
[![Code quality](https://img.shields.io/github/actions/workflow/status/janisto/fastify-playground/app-lint.yml?branch=main&label=code%20quality&logo=biome&logoColor=white)](https://github.com/janisto/fastify-playground/actions/workflows/app-lint.yml)
[![Node.js 26.13.0](https://img.shields.io/badge/Node.js-26.13.0-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![pnpm 12.16.1](https://img.shields.io/badge/pnpm-12.16.1-F69220?logo=pnpm&logoColor=white)](https://pnpm.io/)
[![MIT license](https://img.shields.io/github/license/janisto/fastify-playground)](LICENSE)

A reference REST API built with Fastify, TypeScript, and Node.js 26. It demonstrates generated OpenAPI, Firebase Authentication and Firestore-backed current-principal profiles, TypeBox validation, structured logging, strict content negotiation, and deterministic shutdown.

<img src="assets/ts.svg" alt="TypeScript logo" width="200">

<sub>TypeScript logo from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Typescript_logo_2020.svg)</sub>

## Features

- Layered plugin architecture with application security headers, TLS-terminator-owned HSTS, an exact CORS origin allowlist, and [fastify-observability](https://www.npmjs.com/package/fastify-observability)
- Validated request IDs, strict [W3C Trace Context](https://www.w3.org/TR/trace-context/), request-scoped Pino fields, and exactly one structured terminal access record
- Firebase Authentication with revocation-aware ID token verification, a `request.user` decorator, and current-principal profile CRUD backed by Firestore transactions
- TypeBox schema validation with compile-time TypeScript types and runtime JSON Schema validation
- [RFC 9457 Problem Details](https://datatracker.ietf.org/doc/html/rfc9457) for application-owned error responses with optional field-level validation errors
- Content negotiation supporting [JSON (RFC 8259)](https://datatracker.ietf.org/doc/html/rfc8259) and [CBOR (RFC 8949)](https://datatracker.ietf.org/doc/html/rfc8949) formats via `Accept` header
- Cursor-based pagination with [RFC 8288 Link](https://datatracker.ietf.org/doc/html/rfc8288) headers
- [OpenAPI 3.1.0](https://spec.openapis.org/oas/v3.1.0) at `/openapi.json`, with Swagger UI and schemas generated from TypeBox route metadata
- Public RFC 9727 API catalog and same-build [`llms.txt`](llms.txt) / [`llms-full.txt`](llms-full.txt) API usage guides
- Graceful SIGTERM/SIGINT shutdown owned by the executable server boundary; fatal Node.js errors are not treated as recoverable application events
- Health check endpoints (`/health` for process liveness and `/status` for shutdown/load readiness)

## API conventions

Application routes live under `/v1`; process probes, schemas, and documentation remain unversioned. JSON fields use
camelCase. Retrieval routes use GET. `POST /v1/hello` computes and returns a personalized representation with 200 OK;
it does not claim resource-creation semantics.

### Error Responses (RFC 9457)

Application-owned errors, including `/status` and `/openapi.json` failures, use [RFC 9457 Problem Details](https://datatracker.ietf.org/doc/html/rfc9457).

```json
{
  "title": "Unprocessable Content",
  "status": 422,
  "detail": "Request validation failed",
  "code": "validation_failed",
  "errors": [
    { "detail": "Request validation failed", "source": { "pointer": "/name" } }
  ]
}
```

Responses include `Link: </schemas/ErrorModel.json>; rel="describedby"` for schema discovery. Error bodies use
`application/problem+json` by default, or the same fields encoded as registered `application/cbor` when the client
explicitly prefers CBOR.

### Content Negotiation

API responses with a body default to JSON. CBOR is selected only by an explicit, positive-quality
`Accept: application/cbor`; wildcards and equal quality values keep JSON. RFC 9110 quality values and specificity are
honored, including exact `q=0` exclusions. JSON-family ranges may include `charset=utf-8`; unsupported media
parameters remain non-matching whether they appear before or after `q`. If an explicit `Accept` value excludes every
supported success representation, the API returns 406 before parsing the request body or running the handler.
A 204 or 205 response has no representation, so
`Accept` does not gate it.

| Response class | Media types | Policy |
|----------------|-------------|--------|
| `/v1` success | `application/json`, `application/cbor` | Strict negotiation; JSON is the default and tie preference |
| `/health` | `application/json`, `application/cbor` | Strict negotiation; JSON is the default and tie preference |
| `/status` | `application/json` | Strict JSON-only readiness response; unavailable responses use negotiated Problem Details |
| `/openapi.json` | `application/json` | Strict JSON-only generated contract |
| `/.well-known/api-catalog` | `application/linkset+json; profile="https://www.rfc-editor.org/info/rfc9727"` | Public GET and bodyless HEAD |
| `/llms.txt`, `/llms-full.txt` | `text/plain; charset=utf-8` | Exact UTF-8 files from the running build |
| `/schemas/*.json` | `application/schema+json` | Strict JSON Schema representation |
| Problem Details | `application/problem+json`, `application/cbor` | Best effort; explicit CBOR preference wins, otherwise JSON preserves the original error status |
| `/api-docs` assets | Fastify-owned JSON, YAML, HTML, CSS, or JavaScript | Fixed formats outside application negotiation |

Catalog and guide failures always use JSON Problem Details. Other application errors retain JSON/CBOR negotiation.

JSON and CBOR request bodies are selected independently with `Content-Type`. Modeled request bodies accept
`application/json`, optionally with the single parameter `charset=utf-8`, and exact parameterless `application/cbor`.
The parser rejects duplicate keys, trailing data, invalid JSON UTF-8, non-finite numbers, unsupported content codings,
and bodies larger than 1,000,000 octets. Unowned structured suffixes such as
`application/vnd.example+cbor` and the unregistered `application/problem+cbor` are rejected with 415. RFC 9290's
registered `application/concise-problem-details+cbor` uses a different compact data model and is not implemented.
Negotiated responses include `Vary: Accept, Origin`. Successful modeled responses and Problem Details use an RFC 8288
`Link` header for schema discovery. Response instances do not contain the JSON Schema `$schema` keyword; standalone
schema documents include the Draft 2020-12 dialect and local `$defs` for referenced components.

The application has no generic 15-second handler deadline and does not propagate
client disconnects to authentication, persistence, or GitHub work. Fastify's native
`handlerTimeout` and `request.signal` APIs are unused because they cancelled
ordinary completed requests in real HTTP validation. GitHub's independent
10-second operation budget remains enforced. An abandoned profile write can
finish after disconnection; read and reconcile an uncertain outcome before
retrying. Dependencies are installed unpatched.

### Pagination

Collections use cursor-based pagination with [RFC 8288 Link](https://datatracker.ietf.org/doc/html/rfc8288) headers:

```
GET /v1/items?limit=5

Link: </v1/items?limit=5&cursor=OPAQUE_SERVER_VALUE>; rel="next"
```

- `cursor` - Canonical, unpadded Base64URL cursor with a 2,048-character limit (do not decode on client)
- `limit` - Items per page (1-100, default 20)

Malformed, noncanonical, empty, oversized, invalid UTF-8, wrong-resource, stale, or scope-mismatched cursors return a
client error. Cursors bind the collection, filter, and page size, so clients must follow Link targets without changing
those values. A previous-page link returns the exact preceding page; the second page links back to the first page
without an empty `cursor` parameter.

### Request Identification

- Client-provided `X-Request-Id` is accepted only when it starts with an ASCII alphanumeric and contains 1–128 characters from `A-Z`, `a-z`, `0-9`, `.`, `_`, `:`, or `-`
- Missing, empty, duplicate, oversized, or invalid values are replaced with a cryptographically generated 32-character lowercase hexadecimal request ID
- Response includes `X-Request-Id` header
- `request.id`, `request.observability.requestId`, and the Pino `request_id` binding always agree

### Observability

[fastify-observability](https://www.npmjs.com/package/fastify-observability) v2 owns the application Pino logger, request-ID generation, W3C trace parsing, request correlation, and access logging. The app explicitly pins Trace Context Level 1, the W3C Recommendation, rather than opting into the draft Level 2 grammar. It emits one terminal `request completed` record for successful and handled-error responses, unhandled errors, and abnormal outcomes identified as `timeout`, `client_disconnect`, `body_error`, or `response_dropped`.

Native terminal error capture is disabled, so terminal records retain correlation, route, status, timing, and abnormal-outcome metadata without serializing arbitrary error messages, stacks, causes, or properties. Application code can emit controlled domain diagnostic codes when needed. Concrete request paths, direct peer IPs, and User-Agent values also remain disabled; low-cardinality `path_template` and `operation_id` fields are retained. Query strings, request bodies, cookies, authorization, and arbitrary headers are not selected for access records.

The GCP preset maps log levels to Cloud Logging severity and emits the validated bare trace ID in `logging.googleapis.com/trace`. It does not prepend a project resource, copy the incoming parent ID into a fake current-span field, initialize a cloud SDK, create spans, or project Level 2's draft random flag. Without a valid `traceparent`, `correlation_id` falls back to the request ID.

Application code logs through `fastify.log`, `request.log`, or `reply.log`. Request-scoped logs inherit `request_id`, `correlation_id`, and validated trace fields. The immutable context is also available as `request.observability`.

## Project Structure

```
.agents/skills/           Portable coding-agent workflows
llms.txt, llms-full.txt  Curated API usage guides served by the application
firebase.json           Local Auth and Firestore emulator configuration
firestore.rules         Deny direct client database access
app/
  src/
    app.ts              # Pure application factory
    server.ts           # Executable startup and signal boundary
    env.ts              # Environment validation (TypeBox)
    plugins/            # Application-owned Fastify plugins
    routes/             # Discovery, health, schemas, and v1 registration
    modules/            # Feature modules (auth/, github/, hello/, items/, profile/)
      <name>/           # index.ts, routes.ts, schemas.ts, service.ts
    schemas/            # Shared TypeBox schemas (portable scalars, errors, pagination)
    utils/              # Utility functions
  tests/
    unit/               # Unit tests (mirror src/ structure)
    integration/        # Framework, transport, and startup integration tests
    e2e/                # Real Firebase SDK/profile tests with local emulators
    property/           # Bounded fast-check properties
    mocks/              # Test mocks (firebase.ts)
functions/              # Firebase Cloud Functions (placeholder)
```

## Requirements

- Node.js 26.13.0 (pinned in `.node-version`), managed with [fnm](https://github.com/Schniz/fnm): `brew install fnm`
- pnpm 12.16.1 through Corepack 0.36.0
- [just](https://github.com/casey/just) for repository workflows
- [actionlint 1.7.12](https://github.com/rhysd/actionlint) and [zizmor 1.31.1](https://docs.zizmor.sh/) for local workflow checks
- Java suitable for the [Firebase Emulator Suite](https://firebase.google.com/docs/emulator-suite/install_and_configure) when exercising local identity and profiles

Node.js 26 does not bundle Corepack; the quick start installs it explicitly before enabling pnpm.

Local application routes and tests need no Google account, Firebase project, ADC, or cloud access. Local profile development uses the synthetic `demo-test` project and Auth/Firestore emulators. Public GitHub proxy requests need outbound access to GitHub.

## Quick Start

```bash
git clone https://github.com/janisto/fastify-playground.git
cd fastify-playground
fnm use --install-if-missing
npm install --global corepack@0.36.0
corepack enable
cp .env.example .env
just install
just serve
```

Access the API at http://127.0.0.1:3000 and Swagger UI at http://127.0.0.1:3000/api-docs.

`just serve` selects development mode, `demo-test`, Auth at `127.0.0.1:7010`, and Firestore at `127.0.0.1:7030`. Public routes start without running Firebase. To use authenticated identity and profiles, start the emulators in a second terminal:

```bash
just emulators
```

This uses a pinned Firebase CLI and requires no Firebase login. See the [API usage guide](llms-full.txt) for obtaining a local token and performing profile CRUD.

Start discovery from `GET /.well-known/api-catalog`, or retrieve `GET /openapi.json` directly. Resolve catalog links against its retrieval URL. Health responses advertise the catalog and OpenAPI; the catalog, OpenAPI, full guide, and Swagger UI link to the concise index. Existing schema links are preserved.

The root `Justfile` loads `.env` for its recipes. Direct runtime commands such as `pnpm dev` and `pnpm start` consume variables already exported by your shell; they do not load root `.env` or `app/.env` automatically.

## Tech Stack

| Category | Technology |
|----------|------------|
| Runtime | Node.js 26.13.0 (ES2024) |
| Framework | Fastify 5.x with TypeScript 7 |
| Observability | fastify-observability 2 with Pino 10 |
| Package manager | pnpm 12.16.1 |
| Authentication and persistence | Firebase Admin SDK Authentication and Firestore |
| Schema Validation | TypeBox with @fastify/type-provider-typebox |
| Testing | Vitest with V8 coverage (90% minimum) |
| Code Quality | Biome (formatting, linting, imports) |
| Backend Services | Firebase Authentication and Firestore |
| Module System | ESM (`"type": "module"`) |

## Development Commands

Use the root `Justfile` for normal development:

```bash
just lint             # Check Biome formatting and lint rules
just typing           # Type-check source and tests
just test             # Run isolated unit, integration, and property tests
just test-e2e         # Real Firebase SDK/profile test; requires running emulators
just test-all         # Isolated suite followed by real emulator coverage
just cov              # Run the isolated suite with coverage
just qa               # Apply safe fixes, then run just check
just check            # Run workflow, lint, type, and coverage checks
just workflow-check   # Check workflow syntax and security
just fuzz             # Run the property suite with FUZZ_RUNS (default 1000)
just audit            # Report production advisories; fail on unignored high/critical findings
just emulators        # Start Auth and Firestore locally with demo-test
just install          # Install exactly from the lockfile
just fresh            # Reinstall from a clean node_modules and dist
just update           # Update dependencies within declared ranges
```

Direct package scripts run from `app/`:

```bash
corepack pnpm qa            # Auto-fix lint/format, type check, and run tests
corepack pnpm dev           # Start dev server with hot reload
corepack pnpm test          # Run isolated unit, integration, and property tests
corepack pnpm test:coverage # Run tests with coverage report
corepack pnpm check         # Run format, lint, and import checks
corepack pnpm check:fix     # Apply safe formatting, lint, and import fixes
corepack pnpm typecheck     # Type check source and tests
corepack pnpm build         # Compile source to app/dist
corepack pnpm start         # Start the compiled server after building
```

`just qa` and `just check` run the isolated suite; they do not start emulators or run `test-e2e`. `just test-e2e` fails if the local emulators are unavailable.

Run `just audit` separately to check production dependencies against registry
advisories. It reports lower-severity advisories and fails on high or critical
findings. GitHub Actions omits dependency advisory scans.

## Container

```bash
just container-build      # Build image
just container-up         # Run container detached
just container-down       # Stop container
```

Or with Docker/Podman CLI:

```bash
docker build -f app/Dockerfile -t fastify-playground:latest .
docker run --rm -p 8080:8080 fastify-playground:latest
```

The repository root is the build context so the two root usage guides enter the same image as the application. `app/Dockerfile.dockerignore` allows only the build inputs and those guides; local environment files, agent instructions, and tests are excluded. The runtime remains non-root. `just container-up` uses port 8080 and binds all container interfaces even when local `.env` sets another port or host. Loopback emulator endpoints refer to the container itself; use the native local server for the documented emulator workflow.

## Deployment

This application is not currently deployed. Google Cloud Run is a possible future deployment target; the commands below are manual setup examples for your own project.

### Google Cloud Run

```bash
# Authenticate to your own registry, then build and push from the repository root
gcloud auth configure-docker REGION-docker.pkg.dev
docker build -f app/Dockerfile \
  -t REGION-docker.pkg.dev/PROJECT_ID/REPO/fastify-playground:latest .
docker push REGION-docker.pkg.dev/PROJECT_ID/REPO/fastify-playground:latest

# Deploy the checked-in complete container image
gcloud run deploy fastify-playground \
  --image REGION-docker.pkg.dev/PROJECT_ID/REPO/fastify-playground:latest \
  --platform managed \
  --region REGION \
  --allow-unauthenticated
```

This repository builds a complete distroless application image. Cloud Run's [automatic base-image updates](https://docs.cloud.google.com/run/docs/configuring/services/automatic-base-image-updates) apply to services deployed from a scratch application image or compatible source/buildpacks flow, not to this image. Rebuild and redeploy the checked-in image to pick up Node.js or distroless security updates. The runtime remains non-root and does not enable source maps because the image does not ship source files and no source-map-dependent operational workflow is configured.

Trace correlation requires only a valid incoming W3C `traceparent`; no Google Cloud project setting is needed for the package's bare trace-ID contract. HSTS belongs at the TLS-terminating deployment boundary and is deliberately not emitted by the application on its plaintext local origin.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Liveness probe (`{ status: "healthy" }`) |
| GET | `/status` | Readiness probe (`{ status: "ready" }`); returns 503 while shutting down or under excessive process load |
| GET | `/v1/auth/me` | Minimal identity from a verified Firebase ID token |
| GET | `/v1/hello` | Greeting endpoint |
| POST | `/v1/hello` | Personalized greeting (200 OK; no resource is created) |
| GET | `/v1/items` | Items with cursor-based pagination and category filtering |
| POST | `/v1/profile` | Atomically create the authenticated principal's profile |
| GET | `/v1/profile` | Read the authenticated principal's profile |
| PATCH | `/v1/profile` | Atomically update supplied mutable profile fields |
| DELETE | `/v1/profile` | Atomically delete the authenticated principal's profile |
| GET | `/v1/github/owners/:owner` | GitHub user profile |
| GET | `/v1/github/owners/:owner/repos` | User repositories (paginated) |
| GET | `/v1/github/repos/:owner/:repo` | Repository details |
| GET | `/v1/github/repos/:owner/:repo/activity` | Repository activity (paginated) |
| GET | `/v1/github/repos/:owner/:repo/languages` | Repository languages |
| GET | `/v1/github/repos/:owner/:repo/tags` | Repository tags (paginated) |
| GET | `/schemas/:schemaName.json` | Standalone JSON Schema discovery |
| GET | `/openapi.json` | Generated OpenAPI 3.1.0 document |
| GET, HEAD | `/.well-known/api-catalog` | Public RFC 9727 links to schema, usage guides, and health |
| GET | `/llms.txt` | Concise API usage index |
| GET | `/llms-full.txt` | Complete curated API usage guide |
| GET | `/api-docs` | Swagger UI |
| GET | `/api-docs/json` | Swagger plugin's generated OpenAPI JSON |
| GET | `/api-docs/yaml` | Swagger plugin's generated OpenAPI YAML |

## Environment Variables

Copy `.env.example` to `.env` and customize as needed:

```bash
cp .env.example .env
```

| Variable | Default when unset | Description |
|----------|---------|-------------|
| `NODE_ENV` | `development` | Environment mode (`development`, `production`, `test`) |
| `PORT` | `3000` | Server port |
| `HOST` | `0.0.0.0` | Server host |
| `LOG_LEVEL` | `info` | Logging level (`trace`, `debug`, `info`, `warn`, `error`, `fatal`, `silent`) |
| `CORS_ORIGINS` | empty | JSON array or comma-separated exact browser origins; empty permits no cross-origin browser access |

These are application defaults. The local `.env.example` explicitly selects `HOST=127.0.0.1` and `PORT=3000`. The container image selects `HOST=0.0.0.0`, `PORT=8080`, and production mode; `just container-up` passes local `.env` values when present, then overrides its host and port.

Firebase Authentication and Firestore configuration:

| Variable | Description |
|----------|-------------|
| `FIREBASE_PROJECT_ID` | Local emulator project; `.env.example` and `just serve` select `demo-test` |
| `FIREBASE_AUTH_EMULATOR_HOST` | Local Auth endpoint; `127.0.0.1:7010` |
| `FIRESTORE_EMULATOR_HOST` | Local Firestore endpoint; `127.0.0.1:7030` |
| `GOOGLE_APPLICATION_CREDENTIALS` | Optional ADC file for a separately configured future hosted setup; not needed for local emulators |

Emulator use requires both endpoints, loopback hosts with explicit valid ports, a `demo-` project, and non-production mode. Startup rejects incomplete, remote, or production emulator configuration. For future hosted use, unset both emulator variables and configure that project's ADC separately. Firestore stays lazy; public requests do not access it. The local Firestore rules deny direct client access; the authenticated application uses the Admin SDK.

The **API `GITHUB_TOKEN`** in `.env.example` is test-only. It raises the limit for opt-in tests that instantiate `GitHubClient` directly; the running API deliberately does not decode or forward it. Prefer a fine-grained token without private-repository access. It is separate from the **Merge `GITHUB_TOKEN`**, GitHub Actions' automatic token for repository workflows.

## Plugin Architecture

Plugins are registered explicitly in `app/src/app.ts` with layered dependencies:

| Layer | Plugins |
|-------|---------|
| 1. Observability | fastify-observability |
| 2. Core | sensible, error-handler, helmet, cors |
| 3. HTTP Lifecycle | portable request validation, strict JSON/CBOR parsing, content negotiation |
| 4. Infrastructure | Firebase Admin, lifecycle, Swagger, process-pressure protection |
| 5. Application | auth |
| 6. Response Metadata | schema-registry, schema-discovery |
| 7. Routes | API catalog and usage guides, health, schemas, v1 modules |

Observability is registered once at the root before every application hook and route. Application-owned plugins use `fastify-plugin` when decorators or hooks must escape encapsulation.

## Firebase Authentication and profiles

```bash
curl \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer FIREBASE_ID_TOKEN' \
  http://localhost:3000/v1/auth/me
```

The response contains only `{ "userId": "..." }`; claims such as email addresses are not reflected. Missing, malformed,
invalid, or expired credentials return a controlled 401 Problem Details response with the required Bearer
`WWW-Authenticate` challenge, while Firebase configuration or provider failures return 503. Verification always uses
Firebase Admin's revocation check. The same verified `uid` is the sole ownership key for `/v1/profile`; callers cannot
select another profile ID. Firestore creates, updates, and deletes are transactional, duplicate creates preserve the
existing record, no-op patches preserve `updatedAt`, and the Firestore client is initialized lazily so public routes do
not require database access.

## GitHub Proxy Boundary

The `/v1/github` examples proxy public GitHub REST data without a server credential. This is intentional: attaching a
broad deployment token to caller-selected owner and repository paths could expose private resources available to that
token. Each upstream request sends the fixed GitHub media type, API version `2026-03-10`, user agent, and
`Accept-Encoding: identity`; it has a 10-second overall deadline, follows at most three allowlisted same-origin
redirects, and enforces a 4 MiB streamed
response limit, validates strict JSON and the exact public payload shape, and maps failures to controlled Problem
Details. Repository, tag, and activity
routes translate GitHub pagination into the API's opaque cursor and Link contract.

GitHub's [unauthenticated primary rate limit](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) is 60 requests per hour per source IP. The example has no cache or distributed inbound rate limiter. A production public proxy that needs more capacity should define a different authorization boundary and add cache and distributed abuse controls rather than putting a private-capable token behind these caller-selected routes.

## Testing

- **Framework**: Vitest with V8 coverage
- **Coverage threshold**: 90% (lines, functions, branches, statements)
- **Coverage scope**: Isolated unit, integration, and property tests, measured over `app/src/**/*.ts`; the separate emulator suite is excluded
- **Unit tests**: `app/tests/unit/` with mocked external dependencies
- **Integration tests**: `app/tests/integration/`; local transport/startup tests run normally, while direct real-GitHub client tests require the API `GITHUB_TOKEN` and otherwise skip
- **Real emulator tests**: `app/tests/e2e/`, run separately with `just test-e2e`; production Firebase initialization, revocation-aware token verification, and profile CRUD are exercised without ADC
- **Property tests**: `app/tests/property/`; routine runs use 100 successful cases per property

Run a longer property-only campaign with `just fuzz`. Set `FUZZ_RUNS` to change the successful-case budget. Reproduce
an exact fast-check failure with:

```bash
FUZZ_RUNS=1000 FUZZ_SEED=<seed> FUZZ_PATH=<path> just fuzz
```

Keep the generated seed and path in failure reports. Promote stable minimized failures to named regression tests; do
not commit random corpora.

## Troubleshooting

| Symptom | Repository-owned cause | Smallest corrective action |
|---|---|---|
| Startup rejects `CORS_ORIGINS` | An entry is not an exact HTTP(S) origin, contains credentials/path/query/fragment, or the JSON array contains a non-string | Use exact origins such as `https://app.example`; explicit default ports normalize to the origin default |
| A request returns 401 without contacting Firebase | The authorization value is not case-insensitive `Bearer`, one or more ASCII spaces, and one token68 credential, or the field is repeated | Send one `Authorization: Bearer <token>` field with no extra fields or alternate whitespace |
| A response is 406 | `Accept` excludes every representation the route can produce | Choose a success media type from the content-negotiation table, such as `application/linkset+json` for the catalog or `text/plain` for the guides |
| A request body is 415 | `Content-Type` or `Content-Encoding` is malformed or not owned by the route; arbitrary `+cbor` and `application/problem+cbor` are unsupported | Send `application/json` (optionally `charset=utf-8`) or exact parameterless `application/cbor`, with no content coding or `identity` |
| A GitHub proxy route returns 502 or 504 | GitHub returned invalid/upstream data, transport failed, or the 10-second upstream deadline elapsed | Retry after checking GitHub availability, the correlated terminal record, and controlled domain diagnostics; do not add a broad server token |
| `/health` is healthy while `/status` is 503 | Liveness intentionally bypasses process pressure; readiness reports shutdown or excessive load | Keep probing `/health` for process liveness and use `/status` for traffic readiness |
| Requests emit duplicate or uncorrelated terminal records | Fastify was wired outside the canonical `fastify-observability` constructor and root-plugin setup | Restore the package-created logger/genReqId wiring and register the observability plugin once before routes |

## Code Style Requirements

Biome enforces formatting, imports, project and test rules, and type-aware promise and correctness checks. TypeScript separately checks production and test code with exact optional properties and unchecked indexed access. `pnpm check:fix` applies safe fixes; `just check` runs the workflow checks, lint, types, and coverage.

Biome 2.6.4 is pinned in the application and the standalone lint workflow. Its experimental overload inference needs
scoped exceptions for Fastify injection/listening and two async auth fixtures; the remaining promise checks stay
enabled. Biome is maintained separately because patch releases can change diagnostics, configuration, and fixes.
Dependabot excludes Biome from version updates. Other eligible minor/patch dependency updates can auto-merge after
required checks pass.

## CI/CD

GitHub Actions workflows in `.github/workflows/`:

| Workflow | Description |
|----------|-------------|
| `app-ci.yml` | Quality prerequisite, build and coverage, container smoke, independent actionlint/zizmor scans, and required `ci` aggregate |
| `app-lint.yml` | Independent formatting and lint checks with Biome; required `lint` |
| `labeler.yml` | Automatic PR labeling |
| `labeler-manual.yml` | Manual labeling for historical PRs |
| `dependabot-auto-merge.yml` | Auto-merge Dependabot minor/patch updates |

Coverage stays in the test job and its downloadable artifact; no pull-request write token is granted to application code or coverage reporting. Zizmor runs once in enforcing plain mode with read-only permissions on every validation event, including fork and Dependabot PRs. Findings fail the required `ci` check. Both required checks run on every PR, including higher stack layers.

Dependabot checks application and GitHub Actions dependencies quarterly. The auto-merge workflow intentionally
maps the Merge `GITHUB_TOKEN`, exposed as `${{ secrets.GITHUB_TOKEN }}`, to `GH_TOKEN` for GitHub CLI authentication;
contributors do not need to configure that secret. Workflow actions intentionally use explicit full release tags such
as `actions/checkout@v7.0.1`, rather than full commit SHAs or floating major tags, so Dependabot can propose readable
version updates.

## Contributing

Resolve review conversations before merging.

The README is the human-facing project guide. Portable coding-agent workflows live under [`.agents/skills/`](.agents/skills/), and agent execution rules live in [AGENTS.md](AGENTS.md).

## License

MIT
