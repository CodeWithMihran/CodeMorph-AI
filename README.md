# CodeMorph AI

CodeMorph AI is an LLM-assisted code analysis and migration workbench. It accepts supported public GitHub repositories and ZIP uploads, audits bounded source snapshots, proposes a reviewable migration plan, generates target projects, and reports which validations actually ran. The project is an active prototype: it has meaningful working workflows, but it is not yet a fully verified production migration service.

## What it currently does

- **Repository intake:** look up and inspect public GitHub repositories, using a pinned revision for reproducible source reads.
- **ZIP intake:** upload a project archive for audit, planning, and migration generation. ZIP handling rejects unsafe paths and applies limits and exclusions. Source inspection is intentionally bounded; it is not a full unbounded repository mirror.
- **Source audit:** run deterministic checks for source patterns, likely exposed secrets, JavaScript/TypeScript syntax and imports, and supported npm lockfile advisories through OSV. Coverage is limited by inspected files, supported lockfile formats, and implemented checks; results are not a complete security review.
- **Feasibility and migration planning:** classify supported input types, estimate feasibility with heuristics, and show a structured plan before generation.
- **AI generation:** with an OpenAI API key configured, generate a target project from selected source and the user's goal. The principal supported path is static HTML or React + Vite to Next.js App Router with TypeScript.
- **Generated-output checks:** validate generated paths, imports, and content. Next.js output can be checked in a separate restricted Docker worker, including a production build and route check, when Docker and the worker image are available. The workflow attempts one repair after a validation/build failure.
- **Procedural rule memory:** store narrowly scoped, fixture-backed rules locally and inject promoted rules into later prompts. Candidate rules are reviewed before promotion. This is reusable procedural memory, not model training or general autonomous learning.
- **CLI and dashboard tools:** pages cover audit, feasibility, benchmarking, migration, and memory. The code inspector also includes local utilities for checkpoints, search/refactor, patch export, architecture views, SEO/API helpers, performance profiling, environment inspection, deployment/cutover helpers, and cross-platform organization.
- **Packaging and reporting:** generated projects can be downloaded as ZIPs with migration information and validation status.

### Feature-by-feature inventory

The table below names the major user-visible capabilities currently present in the application and states what they do in practice. “Implemented” means the feature exists and its deterministic or local workflow is present; it does not mean every generated artifact is production-validated.

| Feature | Status | What it does and current boundary |
|---|---|---|
| Public GitHub lookup and source inspection | Implemented | Locates public repositories and reads a bounded, revision-pinned source manifest. Not a complete clone or inspection of every repository file. |
| ZIP upload and safe extraction | Implemented | Parses uploaded archives with traversal and archive safety checks and applies source limits/exclusions. |
| Repository and ZIP audit | Implemented, bounded | Reports supported source, import, secret-pattern, and dependency advisory findings. Not a full security audit; advisory coverage depends on supported npm lockfile data. |
| Feasibility and portability scoring | Implemented, heuristic | Scores route, component, dependency, and structure portability to help prioritize work. Not a measured probability of successful migration. |
| Reviewable migration plan | Implemented | Creates a rules-based proposal from source analysis before AI generation. |
| Goal-guided AI migration generation | Implemented | Sends selected source and the user's goal to the configured OpenAI model. Main supported path: static HTML or React + Vite to Next.js App Router/TypeScript. |
| ZIP-based migration planning and generation | Implemented | ZIP source can enter planning/generation routes as well as audit. Output still obeys bounded source and generated-file constraints. |
| Expo/React Native target generation | Partial/unverified | Expo scaffolding and target generation exist, but no Expo-enabled sandbox build/export currently verifies the result. |
| Generated-file safety checks | Implemented | Checks generated paths, imports, content, and size-related constraints before packaging. |
| Sandboxed Next.js build and route check | Implemented, not verified in this audit | Uses a restricted Docker worker when available. Docker worker cases did not run in the audited environment. |
| Automatic repair attempt | Implemented, limited | Makes one repair attempt after a qualifying validation/build failure. It is not an unbounded autonomous repair loop. |
| Procedural rule memory | Implemented, narrow | Persists fixture-backed candidates locally; promoted rules can be retrieved for later prompts. Human review and fixture replay gate promotion. It does not train model weights or learn arbitrary fixes. |
| Audit dashboard | Implemented | Presents source audit findings and summary information for supported inputs. Finding coverage is limited to implemented checks. |
| Feasibility dashboard | Implemented | Displays the heuristic portability assessment and its dimensions. |
| Multi-repository benchmark studio | Implemented, heuristic | Compares sample/project profiles and estimated effort. It is not a benchmark based on a large corpus of successful live migrations. |
| Migration studio | Implemented | Provides the plan/generation flow and generated artifact handling. |
| Memory dashboard | Implemented | Supports inspection and review of stored procedural-rule state. |
| Migration history | Implemented locally | Keeps user-side activity/history data in browser storage; it is not a server-side durable job history. |
| Checkpoint timeline / time machine | Implemented locally | Tracks and restores project snapshots in the in-browser workbench flow; not a distributed version-control service. |
| Architecture graph | Implemented, static analysis | Derives route/component/hook/utility/style/package nodes and import relationships from available files. It cannot infer all runtime relationships. |
| Dependency compatibility matrix and shims | Implemented, curated | Shows known compatibility mappings and examples for selected dependencies/framework targets. Coverage is not universal. |
| Code search, symbol lookup, and replace | Implemented locally | Searches and edits the in-memory project entries. Changes need to be exported to persist outside the session. |
| Git patch and PR text export | Implemented as export | Produces patch/description artifacts for review; it does not push commits or open a remote pull request. |
| Migration Doctor | Implemented, deterministic | Diagnoses selected migration/build patterns and offers bounded local fixes. It is not a replacement for running the real project toolchain. |
| Component catalog / Storybook-style catalog | Implemented as a local catalog | Organizes/displays components from inspected entries. It is not a full Storybook server or browser-rendered component test environment. |
| Simulated dev terminal and build diagnostics | Simulated | Uses deterministic checks and generated diagnostic/log presentation; it does not launch the user's project build process. |
| Simulated web and mobile previews | Simulated | Converts selected JSX-like content into a preview representation. It is not a real browser or native-device runtime. |
| Simulated test runner | Simulated | Performs static route/link/metadata/directive checks. It does not execute Jest, Vitest, Playwright, or a real app runtime. |
| Cross-platform twin synchronizer | Implemented as deterministic transforms | Applies selected web/Expo code mappings and can organize paired outputs. It is not a complete general-purpose compiler or equivalence checker. |
| Performance profiler and optimization helper | Implemented, static heuristic | Estimates bundle/performance concerns and suggests or applies selected transformations. It does not measure runtime performance in a browser/device. |
| API studio / handler and server-action synthesis | Implemented, template-based | Inspects API call patterns and generates example route handlers, actions, types, and mock data. It does not connect to or migrate a real backend automatically. |
| SEO metadata studio | Implemented, static synthesis | Infers route metadata and can generate metadata, sitemap, robots, manifest, and JSON-LD code. It does not verify search indexing or rendered SEO behavior. |
| Strangler cutover configurator | Implemented, config synthesis | Produces route cutover and proxy configuration examples for selected platforms. It does not deploy traffic routing or operate a live proxy. |
| Secrets and environment studio | Implemented, static/local | Identifies environment variable patterns, classifies likely confidential names, and generates example configuration. It does not provision or rotate secrets in a cloud provider. |
| Deployment launch templates | Implemented as templates | Generates configuration examples for supported hosting/deployment targets. It does not deploy the project. |
| Executive dossier / migration report | Implemented as report generation | Produces a human-readable summary/report from available analysis. Claims should retain the distinction between generated, checked, and unverified. |
| Keyboard shortcuts and workbench navigation | Implemented | Exposes navigation and common UI actions across the dashboard. |

## Support and limitations

The main migration path is static HTML and React + Vite to Next.js App Router. Expo/React Native generation and related cross-platform helpers are present, but Expo output does not currently receive a real sandboxed Expo build/export check. Treat it as unverified. Binary source assets are not copied by the bounded migration input path.

Several Inspector utilities and the preview/test-runner experience are deterministic or simulated helpers. They do not imply that a real browser suite, deployment, or generated application runtime was executed. Benchmark and feasibility scores are heuristic estimates, not guarantees of migration success or measured production performance.

There is no complete authentication or multi-tenant service layer. Rate limits and concurrency controls are process-local, and procedural memory is a local JSON store intended for a single instance. Keep the prototype private/local until these operational controls are designed and deployed.

Documentation can lag implementation. In particular, ZIP migration, Expo support, and newer Inspector utilities have existed in code while some product-scope/status documents still describe earlier boundaries. Use the actual route behavior and validation result as the source of truth, and report unsupported or unverified work explicitly.

## Current verification

The audit run recorded these results:

- `npm test`: 67 tests passed.
- `npm run lint`: passed.
- `npx tsc --noEmit`: passed.
- `npm run evaluate:migrations:static`: all five deterministic fixtures passed.
- `npm run evaluate:migrations`: deterministic checks passed, but Docker worker cases were `not-run`; the complete evaluation is therefore unverified and exits nonzero when Docker is unavailable.
- `npm run build`: compilation, type checking, and static page generation completed, but Next.js stopped the command with a security fatal error recommending an upgrade. Resolve that finding and rerun the production build before treating it as passing.

These checks cover code contracts and deterministic fixtures. They do not establish broad real-world migration quality, successful Expo builds, or production readiness. The Docker path still needs a successful worker evaluation, and representative live migrations should be recorded separately.

## Development

Requirements: Node.js 20.9 or newer and npm.

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Isolated validation worker

Install Docker Desktop with Linux containers enabled, then build the worker image:

```bash
docker build -f docker/validator/Dockerfile -t stackshift-validator:16.4.3-1 .
npm run validate:fixtures
npm run evaluate:migrations
```

The worker is configured to run non-root, without network access or host mounts, with resource limits and a time limit. It does not install packages from generated projects. If Docker or the image is unavailable, results are marked unverified rather than successful. The deterministic-only migration checks are available with `npm run evaluate:migrations:static`. Reports are written under `.codemorph/evaluations/`.

### AI generation

Create `.env.local` in the project root:

```env
OPENAI_API_KEY=your-api-key
CODEMORPH_OPENAI_MODEL=gpt-5-mini
```

The model setting is optional; the current default is `gpt-4o-mini`. Restart the dev server after adding the key. Generation sends selected source snippets and the requested goal to OpenAI and may incur API charges. Never commit `.env.local`.

Verified procedural-rule data is kept in the git-ignored `.codemorph/procedural-rules.json` by default. Set `CODEMORPH_RULES_PATH` before startup to choose another file path. Current curated coverage is narrow (including a React Router Link to Next.js Link mapping); fixture replay verifies defined cases and boundaries, not universal correctness. Multi-instance deployments need shared durable storage and access controls.

### Useful commands

```bash
npm run lint
npm test
npm run build
npm run start
```

See [product scope](docs/product-scope.md) and the [remaining implementation roadmap](docs/remaining-roadmap.md) for earlier scope decisions and planned work; review them alongside the implementation because some statements may be outdated.

## Recommended next work

1. Resolve the Next.js security upgrade finding and confirm a clean production build.
2. Run the Docker worker evaluation end to end and fix failures it exposes.
3. Add a real Expo-capable validator or clearly keep Expo results labeled experimental/unverified.
4. Align documentation and UI claims with actual route behavior and simulated versus executed checks.
5. Expand repeatable evaluations with representative projects, recording build success, repair outcomes, and known limitations.
6. Before public multi-user deployment, add authentication, shared quotas, durable jobs, and operational monitoring.

## Final-year project potential

CodeMorph AI is a capable final-year project when presented as an LLM-assisted migration platform combining static analysis, constrained generation, sandbox validation, repair, and human-reviewed procedural memory. Its breadth provides strong material for a capstone across full-stack engineering, AI integration, developer tooling, and secure execution.

It should not be described as fully functionally complete against the whole vision until the production build security finding is resolved, Docker validation is demonstrated, Expo validation is real, simulated tools are clearly labeled, and migration outcomes are evaluated on representative projects. A rigorous demonstration with honest metrics and limitations will make the project much more defensible than feature breadth alone.
