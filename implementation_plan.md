# TrafficControl — Implementation Plan & Subtasks

Reference: three-level multi-agent urban traffic control (Kheyruri, Zand Jahangiri, Pardakhtchi, 2007) reimplemented with .NET / Orleans, running entirely on local infrastructure.

Goal beyond the repo itself: build a Microsoft MVP nomination case. Code quality alone doesn't get a nomination — sustained community visibility (blog cadence, talks, upstream engagement) does. This plan interleaves that work directly into the phases instead of bolting it on at the end.

Check items off as you go. Each phase should leave you with something runnable.

---

## Phase 0 — Repo Scaffolding

- [x] Create GitHub repo (public, MIT license) => https://github.com/arashzjahangiri/Independent-Agents-Simulator
- [x] `dotnet new sln -n TrafficControl`
- [x] `dotnet new classlib -n TrafficControl.Abstractions`
- [x] `dotnet new classlib -n TrafficControl.Simulation`
- [x] `dotnet new classlib -n TrafficControl.Grains`
- [x] `dotnet new console -n TrafficControl.Silo`
- [x] `dotnet new blazorserver -n TrafficControl.Web`
- [x] `dotnet new xunit -n TrafficControl.Tests`
- [x] Add all projects to `.slnx` (dotnet 10 SDK defaults to the new XML solution format instead of `.sln`)
- [x] Wire up project references (Grains → Abstractions + Simulation; Silo → Grains; Web → Abstractions; Tests → Grains + Simulation)
- [x] Add `.gitignore` (Visual Studio/.NET template)
- [x] Write `README.md` stub (title, one-paragraph description, "status: early development")
- [x] Confirm `dotnet build` succeeds on the whole solution (0 warnings, 0 errors, all 6 projects on net8.0)
- [ ] First commit + push
- [ ] "Building in public" post (LinkedIn/X/r/dotnet): one paragraph — paper citation, why reimplementing a 2007 multi-agent paper in Orleans is interesting, link to repo at commit 1

---

## Phase 1 — Pure Domain Model (no Orleans)

- [ ] Define `Vehicle` (or lightweight queue-slot representation — decide now: individual vehicles vs. aggregate queue count)
- [ ] Define `Road` (source intersection, target intersection, capacity/length)
- [ ] Define `Intersection` (id, incoming roads, outgoing roads, current queue lengths per approach)
- [ ] Define `TrafficNetwork` (collection of intersections + roads, adjacency lookup)
- [ ] Implement basic arrival process (random or fixed-rate vehicle generation per tick)
- [ ] Implement `IntersectionController` — local rule: "empty intersection ASAP" (simplest version: serve the longest queue each tick)
- [ ] Implement tick/step loop: `Simulation.Step()` advances all intersections by one time unit
- [ ] Implement basic metrics: average queue length, total waiting time, throughput
- [ ] Build console runner: run N ticks on a fixed small network, print metrics per tick
- [ ] Write xUnit tests: single intersection under constant load reaches expected steady state
- [ ] Write xUnit tests: queue never goes negative, conservation of vehicles holds
- [ ] Manually tune parameters until output looks sane (no runaway queues, no oscillation) on a toy network
- [ ] Commit: "Phase 1 — standalone simulation engine"
- [ ] Blog post #1: "Reimplementing a 2007 multi-agent traffic paper — Part 1: the domain model" (paper summary, Level-1 local-rule logic, no Orleans yet). Publish to Medium or personal blog, cross-post to dev.to with canonical URL

---

## Phase 2 — Single Grain, Localhost Clustering

- [ ] Add Orleans NuGet packages (`Microsoft.Orleans.Server`, `Microsoft.Orleans.Client`, `Microsoft.Orleans.Sdk`) to relevant projects
- [ ] Define `IIntersectionAgentGrain : IGrainWithStringKey` in `Abstractions` (methods: `GetState()`, `Tick()`, maybe `ReceiveVehicleArrival()`)
- [ ] Define shared DTOs (`IntersectionState`, etc.) — make sure they're serializable (Orleans requires `[GenerateSerializer]`/`[Id]` attributes or equivalent)
- [ ] Implement `IntersectionAgentGrain` in `Grains`, internally wrapping the Phase 1 `IntersectionController`
- [ ] Configure `TrafficControl.Silo` as an Orleans host using **localhost clustering** (`UseLocalhostClustering()`)
- [ ] Start the silo, confirm it boots without errors
- [ ] Write a small console/test client: get a grain reference, call `Tick()` a few times, print state
- [ ] Confirm grain state updates as expected across calls
- [ ] Commit: "Phase 2 — first Orleans grain wrapping simulation engine"
- [ ] If anything about Orleans docs/behavior was unclear or buggy while wiring this up, note it — candidate for a small upstream issue/PR later (see Working Notes)

---

## Phase 3 — Multiple Intersections, Level 2 Messaging

- [ ] Decide on a fixed test topology (e.g., 3x3 grid) and encode it as config (JSON or code-based)
- [ ] Extend `IIntersectionAgentGrain` with a method for neighbor communication, e.g. `ReceiveNeighborUpdate(NeighborTrafficInfo info)`
- [ ] Add neighbor-lookup logic to grain activation (grain knows its neighbor grain keys from topology config)
- [ ] Implement the "tell neighbors my queue volume" behavior after each local tick
- [ ] Implement the "adjust local decision using neighbor info" behavior (weak prediction per the paper)
- [ ] Build an orchestrator (console app or test harness) that ticks all 9 grains in the grid each cycle, in order
- [ ] Log/print per-intersection state each tick across the whole grid
- [ ] Write a test: an intersection with a jammed neighbor should visibly change behavior (e.g., reduce inflow) vs. baseline
- [ ] Commit: "Phase 3 — neighbor messaging (Level 2)"

---

## Phase 4 — Mobile Agent, Level 3

- [ ] Define `IMobileAgentGrain : IGrainWithStringKey` in `Abstractions` (methods: `AssignRegion(List<string> intersectionIds)`, `Observe()`, `AdjustStrategy()`)
- [ ] Implement `MobileAgentGrain`: holds a list of assigned intersection grain references
- [ ] Implement observation loop: periodically (timer or manual tick) query each assigned intersection's state
- [ ] Define a simple strategy model: e.g., "important street" flag per intersection + priority threshold that the mobile agent can raise/lower
- [ ] Implement `AdjustStrategy()`: mobile agent pushes new threshold values down to intersection grains
- [ ] Extend `IntersectionAgentGrain` to accept and apply strategy overrides from its mobile agent
- [ ] Assign 2–3 mobile agents across the 3x3 grid (manual assignment for now, per the paper's "can be done manually" note)
- [ ] Run full simulation: all three levels active, log output showing mobile-agent-driven behavior changes
- [ ] Write a test: designating an intersection as "important" and jamming its neighbors should trigger the mobile agent to throttle inflow to protect it
- [ ] Commit: "Phase 4 — mobile agent layer (Level 3), full three-level model complete"
- [ ] **Checkpoint: full three-level logic is now real.** This is the milestone worth a talk. Submit a CFP now to a local .NET meetup or a mid-size conference ("Three-level multi-agent traffic control with Orleans" or similar) — lead time for CFPs is usually 2–4 months, so submit here rather than waiting for the repo to be "finished"
- [ ] Blog post #2: "...Part 2: neighbor messaging and the mobile agent — the full three-level model" (covers Phases 2–4)

---

## Phase 5 — Postgres for Clustering & State

- [ ] Add `Microsoft.Orleans.Clustering.AdoNet` and `Microsoft.Orleans.Persistence.AdoNet` (or current equivalent) packages
- [ ] Write a minimal `docker-compose.yml` with just a `postgres` service for local dev
- [ ] Run Orleans' ADO.NET schema setup scripts against the Postgres instance
- [ ] Reconfigure `TrafficControl.Silo` to use ADO.NET clustering instead of localhost clustering
- [ ] Configure grain state persistence (`IntersectionAgentGrain` and `MobileAgentGrain` state) against Postgres
- [ ] Restart silo, confirm clustering tables populate correctly (`SELECT * FROM OrleansMembershipTable` or equivalent)
- [ ] Re-run Phase 4's full simulation, confirm identical behavior with Postgres backing
- [ ] Kill and restart the silo process — confirm grain state survives (persistence working)
- [ ] Commit: "Phase 5 — Postgres-backed clustering and persistence"

---

## Phase 6 — Multi-Silo Docker Compose

- [ ] Write `Dockerfile` for `TrafficControl.Silo`
- [ ] Extend `docker-compose.yml`: postgres + 3 silo services (parameterize silo identity via env vars)
- [ ] Confirm all 3 silos join the same cluster (check membership table shows 3 active entries)
- [ ] Confirm grains distribute across silos (not all pinned to one)
- [ ] Run full 3x3 + mobile agent simulation across the multi-silo cluster
- [ ] Resilience test: `docker stop` one silo mid-run, confirm remaining silos + grains keep functioning (with reduced capacity)
- [ ] Resilience test: restart the stopped silo, confirm it rejoins cleanly
- [ ] Record a terminal session or short screen capture of the stop/restart resilience test (this becomes your README GIF)
- [ ] Commit: "Phase 6 — multi-silo Docker Compose cluster"
- [ ] Blog post #3: "...Part 3: Postgres clustering, multi-silo Docker Compose, and killing a node on purpose" (covers Phases 5–6, include the resilience GIF). This is the most shareable post — also post to r/dotnet and dotnet Discord, not just LinkedIn/dev.to

---

## Phase 7 — Testing Pass

Moved up here (rather than at the very end) so integration coverage lands while the clustering/persistence/resilience behavior from Phases 5–6 is still fresh, instead of being reconstructed from memory later.

- [ ] Add `Microsoft.Orleans.TestingHost` to `Tests` project
- [ ] Write `TestCluster`-based integration tests: spin up an in-memory multi-silo cluster, verify neighbor messaging (Level 2) end-to-end
- [ ] Write `TestCluster`-based tests for mobile agent strategy adjustment (Level 3) end-to-end
- [ ] Add TestContainers package, write a test fixture that spins up a real Postgres container
- [ ] Write integration test: silo using ADO.NET clustering against the TestContainers Postgres instance, confirm membership works
- [ ] Write integration test: grain state persists and reloads correctly against the TestContainers Postgres instance
- [ ] Review Phase 1 unit tests, backfill any gaps found while building later phases
- [ ] Set up a GitHub Actions workflow: build + run all tests on push/PR, add build-status badge to README
- [ ] Commit: "Phase 7 — integration test coverage + CI"
- [ ] If Orleans' `TestingHost` or `TestContainers` integration had rough edges, that's upstream-contribution material — file an issue or draft a docs/small-fix PR against the Orleans repo now while the pain is fresh (don't defer to "someday")

---

## Phase 8 — Blazor + SignalR Dashboard

- [ ] Add Orleans client configuration to `TrafficControl.Web` (connects to the silo cluster via the same clustering provider)
- [ ] Build a background service in `Web` that polls/subscribes to grain state on an interval
- [ ] Set up a SignalR hub broadcasting intersection state updates to connected browsers
- [ ] Build a simple Blazor page: grid layout matching the 3x3 topology
- [ ] Render each intersection as a box, color-coded by queue length (green/yellow/red)
- [ ] Render mobile agents as an overlay/badge on their currently-assigned intersections
- [ ] Wire up live updates so the dashboard refreshes without manual reload
- [ ] Add a basic "kill a silo" or "jam an intersection" button for live demo purposes (great for a recorded demo and for the conference talk from Phase 4)
- [ ] Add the dashboard service to `docker-compose.yml`
- [ ] Commit: "Phase 8 — live Blazor/SignalR dashboard"
- [ ] Blog post #4: "...Part 4: a live dashboard over the whole cluster" (covers Phase 8, short — this one's mostly visual, lead with a recording/GIF)

---

## Phase 9 — Polish for Open Source

- [ ] Rewrite `README.md`: paper citation, narrative framing (2007 research → modern Orleans implementation), architecture diagram embedded (the mermaid diagram)
- [ ] Add "Quickstart" section: `docker compose up`, open dashboard URL
- [ ] Add "Architecture" section mapping the three paper levels to the three grain types explicitly
- [ ] Add `CONTRIBUTING.md`
- [ ] Add issue templates (bug report, feature request)
- [ ] Add badges (build status, license)
- [ ] Tag a `v0.1.0` release
- [ ] Blog post #5 (wrap-up): "...Part 5: what a 19-year-old traffic-control paper teaches you about actor-model design" — retrospective/lessons-learned framing, this is the one most likely to get picked up outside your own network
- [ ] Give (or deliver, if virtual) the conference/meetup talk submitted back in Phase 4; publish slides + recording link in the README and as its own short post
- [ ] LinkedIn/X post announcing v0.1.0 + linking the full blog series

---

## Optional Phase 10 — kind/minikube

- [ ] Install kind or minikube locally
- [ ] Write k8s manifests: postgres StatefulSet/Deployment, silo Deployment (3 replicas), web Deployment, Services for each
- [ ] Deploy to local cluster, confirm silos cluster correctly inside k8s networking
- [ ] Confirm dashboard reachable via port-forward or NodePort
- [ ] Repeat the resilience test (delete a silo pod, confirm recovery)
- [ ] Add a `k8s/README.md` documenting the local-cluster deployment steps
- [ ] Commit: "Phase 10 (optional) — local Kubernetes deployment"

---

## Optional Phase 11 — Azure Deployment

MVP nomination panels skew Azure-heavy even for .NET/OSS nominees. This phase is optional for the simulation itself but strengthens the nomination package — do it as a short-lived demo (deploy, screenshot/record, tear down) rather than an always-on cluster.

- [ ] Push `TrafficControl.Silo` and `TrafficControl.Web` images to Azure Container Registry
- [ ] Deploy postgres + silo(s) + web to Azure Container Apps (or AKS if you did Phase 10 and want to reuse the manifests)
- [ ] Confirm clustering and dashboard work identically against the cloud deployment
- [ ] Record a short demo (dashboard running live on an Azure URL)
- [ ] Tear down resources after capturing the demo (avoid ongoing cost)
- [ ] Blog post #6 (short): "...Part 6: same cluster, running on Azure Container Apps"
- [ ] Commit: "Phase 11 (optional) — Azure Container Apps deployment"

---

## MVP Nomination Tracking

This is the parallel track the code phases feed into. Review it at every phase checkpoint — don't let it silently fall behind the code.

- [ ] Blog posts published: target 6 over the project's life (see Phases 1, 4, 6, 8, 9, 11), not 2 lumped at the end
- [ ] Conference/meetup talk: CFP submitted (Phase 4 checkpoint) → accepted → delivered (Phase 9)
- [ ] Upstream Orleans engagement: at least 1–2 issues filed or small PRs (docs/bug fix) submitted during Phases 2, 5, 7 — track friction points as they happen, don't reconstruct them later
- [ ] Community answers: ongoing habit, not a checklist item with an end date — answer Orleans/.NET questions on Stack Overflow or the dotnet Discord as they come up while building (reviewers check activity history, not just repo stars)
- [ ] GitHub repo activity: commits spread across months, not one push. If a phase stalls for weeks, that's fine — a sparse-but-real history beats a backdated-looking burst
- [ ] After ~9–12 months of the above: draft the actual MVP nomination (self-nomination or ask a current MVP to nominate you), linking the repo, blog series, talk recording, and upstream contributions as evidence

---

## Working Notes

- Don't start a phase's subtasks until the previous phase's subtask commit is made — each phase and subtask should be a clean, revertable unit of work.
- If a subtask reveals the plan was wrong (e.g., Phase 3's topology config doesn't fit Phase 4's mobile agent assignment), stop and adjust the plan rather than working around it — small-step control only works if the plan stays honest.
- Good checkpoints to pause and reassess: end of Phase 1 (is the domain model right?), end of Phase 4 (is the full three-level logic right?), end of Phase 6 (is the resilience story actually convincing?).
- The MVP Nomination Tracking section is not busywork bolted onto the "real" plan — for the stated goal (an MVP-worthy portfolio piece), it's equally load-bearing. A finished repo with zero blog posts, zero talks, and zero upstream engagement is a nice repo, not a nomination case.
