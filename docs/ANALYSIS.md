# Sentinel — Multi-Camera AI Video Analytics Platform

**What Sentinel is, in plain words.** Sentinel watches security cameras so that people don't have to stare at screens all day. It takes live video from several cameras (here, simulated ones looping recorded footage of a parking lot or logistics yard), and an AI model running on a local computer recognises people and vehicles in every frame, following each one as it moves. Users draw areas and lines on the camera image and set simple rules such as *"warn me if a person stays in the loading bay for more than 30 seconds"* or *"count trucks crossing the gate"*. When a rule is broken, Sentinel raises an alert with a short video clip, explains why it fired, and uses a language model (Claude) to write a short summary and suggest how serious it is. In a web dashboard, an operator sees all cameras live with boxes drawn around detected objects, handles alerts with one click, and searches past events in everyday language (*"white van at the north gate last Tuesday evening"*). The video analysis runs next to the cameras; the dashboard, history and AI features run in the cloud on Google Cloud. Sentinel is a personal learning project, not a product: it exists to learn, hands-on, how AI, video, backend, frontend and cloud infrastructure fit together in a real-world system.

## Technical Analysis & Learning Roadmap

**Author:** Alessandro
**Last revised:** 2026-11-30
**Purpose:** A free-time learning project. Build, step by step, the kind of system described in a job ad for a *Frontend-driven AI Full-Stack Developer* in AI-powered video analytics, and understand every part of it.

**How to read this document.** §1–§2 say what the project is for and how the work is done. §3–§8 describe *what* is being built. §9 covers *where it runs* (Docker, Kubernetes, Google Cloud). §10 is the step-by-step roadmap. If a term is unfamiliar, look it up in **Appendix A** first: most of this vocabulary is new, and that is expected.

---

## 1. Why this project

The job ad's centre of gravity is one sentence:

> *"The role is focused on defining and developing the technical concept and interface between the AI, backend systems, cameras/hardware, and the end user."*

That is not a pure UI job and not a pure ML job. It is a **systems-integration** job, where the hard problems live at the seams between components:

- How do detections produced many times per second on a GPU reach a browser without flooding the network or freezing the page?
- How does an operator express *"warn me if someone loiters near the gate for more than 30 seconds"* without writing code?
- How do you show an operator **why** the AI raised an alert, so they can trust it?
- What happens when a camera drops, a model is slow, or the internet connection goes down?

Sentinel is designed so that each of these has to be answered.

### 1.1 Job requirement → where the project covers it

| Job requirement | Where it is covered |
|---|---|
| React + TypeScript | Live wall, canvas overlays, zone editor, incident inbox, NL search (Parts B and E) |
| Python / Node.js backend | Python vision, rules and AI workers; Node/Fastify API with WebSocket fan-out |
| AI/ML-integrated applications | YOLO11 detection + ByteTrack tracking, CLIP embeddings, Claude triage, RAG search |
| Translating AI into intuitive UI | Zone editor, rule builder with preview, explainability panel, feedback loop |
| Frontend ↔ backend ↔ AI ↔ hardware | The full path: camera → decode → inference → bus → DB → WebSocket → browser |
| APIs, distributed systems | REST + WebSocket + MCP; NATS JetStream, consumer acknowledgement, backpressure, idempotency, edge/cloud split |
| Computer vision, video analytics | Detection, tracking, zones, tripwires, dwell time |
| AI agents, LLMs, RAG, MCP | Part E |
| Docker, Kubernetes, cloud-native | Parts C, D and F: Docker → local Kubernetes → Google Cloud (GKE) |

### 1.2 What "done" means

There is no audience and no deadline. The project is done when Alessandro can **explain and defend any part of it from memory, without the repo open**: what each component does, why it is built that way, and what the alternatives were. A working system is a by-product. The understanding is the goal.

ADRs (short Architecture Decision Records, see Appendix A) are kept because writing a decision down is the best test of having understood it, not to impress a reader.

---

## 2. Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Nature | Learning project, free time, no deadline | Understanding over output |
| Working mode | Claude writes code; every step is explained (§2.1) | Learning comes from understanding each step, not from typing it |
| Backend split | Node/Fastify API + Python AI services (§4.3) | Mirrors how real teams split; covers both languages the ad asks for |
| Video source | MediaMTX + ffmpeg looping sample files as simulated RTSP cameras | Reproducible, multi-camera, offline, behaves like real hardware |
| Event bus | NATS with JetStream (§4.4, ADR-003) | Built for edge-to-cloud links: offline buffering and reconnect come for free |
| Topology | Inference at the **edge** (the Mac), control plane in the **cloud** (§9.1) | How video analytics is really deployed; forces the interesting design questions |
| AI layer | Local YOLO11 + ByteTrack on the Mac GPU; CLIP in the cloud; Claude API for language tasks | Per-frame work stays local and free; language work uses the best model |
| Target hardware | Apple M4 Pro, 24 GB, PyTorch on MPS | Available; no NVIDIA GPU needed |
| Cloud | Google Cloud, GKE Standard (§9.2) | GCP skills have high market value; GKE is the reference managed Kubernetes |
| Infra learning order | Docker → local Kubernetes (kind) → GKE (§9.0) | One new layer at a time |

### 2.1 Working agreement — this is a learning project

**The purpose of this project is skill acquisition, not shipping software.** A phase is not finished when the code runs. It is finished when Alessandro can explain what every part does and why it is built that way.

Claude writes the code, and **every step comes with an explanation**. Most of the technologies here (MPS, CLIP, NATS, Kubernetes, Terraform…) are new to Alessandro, so the explanations carry the learning, and they are not optional.

#### Default mode: Claude writes, explains every step, Alessandro reviews and runs

1. **Concept before code.** The first time a technology or term appears, Claude introduces it in plain language: what it is, what problem it solves, and where it sits in Sentinel. Code comes after. Appendix A is the starting glossary; Claude extends it as new terms come up.
2. **Plan before each step.** Before writing anything, Claude states the problem, the realistic options, which one is chosen and why, and the traps to expect. Short for small steps, thorough for important ones.
3. **Small, reviewable increments.** Code arrives one file or one coherent change at a time, never as a dump of twenty files.
4. **Walkthrough after each step.** Claude explains the non-obvious parts: why this line, what would break without it, and what an alternative would have looked like. Boilerplate (`tsconfig.json`, linter config, generated types) gets a one-line note, not a lecture.
5. **Alessandro runs things.** Commands that deploy, migrate or touch the cloud (`terraform apply`, `helm upgrade`, `kubectl`) are explained and then run by Alessandro, so he sees the output and the failures first-hand. Claude never runs anything that creates cloud resources or costs money without explicit confirmation.
6. **TypeScript analogies** wherever one exists (§11), and an explicit flag where none does. numpy arrays and tensor devices have no TS counterpart, and pretending otherwise is worse than saying so.
7. **Debugging is a walkthrough, not a silent fix.** When something breaks, Claude explains how to read the error, what the cause was and how it was found, then applies the fix.
8. **Checkpoint at the end of each phase.** Every phase in §10 ends with a few self-check questions. One that cannot be answered marks something to revisit before moving on.

**Infrastructure gets the same treatment.** Dockerfiles, compose files, CI workflows, Terraform, Helm charts and Kubernetes manifests are a primary learning objective, not plumbing. Claude explains them line by line the first time each kind of file appears.

**Escape hatches.** "Skip the explanation" can be asked for explicitly for parts that are genuinely uninteresting; it is never the default. And Alessandro can ask to write a piece himself at any time. Claude then switches to guiding: it gives the approach and reviews the code instead of writing it. Good candidates are the tracker tests and the dwell-time state machine (§11.1).

**The real failure mode is a working repo that its author cannot explain.** Pace is irrelevant: if a concept needs explaining twice, that is the project working as intended.

---

## 3. Product concept

### 3.1 Domain: logistics yard / parking perimeter

Picking one specific domain makes design decisions easier than a generic "object detector" would. A **logistics yard or parking perimeter** works well: free footage exists (e.g. the VIRAT dataset), and the scenes produce useful rules such as restricted-zone entry, loading-bay dwell time, vehicle counting and wrong-way driving.

**What the detector can actually see.** Off-the-shelf YOLO models are trained on the COCO dataset, which has 80 everyday classes: *person, car, truck, bus, bicycle, motorcycle*, among others. **Forklifts, pallets and hi-vis vests are not among them**. The plan therefore:
- Core phases: rules use COCO classes only (person, car, truck, bicycle). That is plenty for a yard.
- Optional extension: **YOLO-World**, an *open-vocabulary* detector that finds objects described by words you supply ("forklift", "pallet"). It is a natural follow-on to CLIP, which it is built on. Training a custom model is out of scope.

### 3.2 Personas

| Persona | Needs | Primary surface |
|---|---|---|
| **Operator** (watches live) | Fast situational awareness, few false alarms, one-click triage | Live wall + incident inbox |
| **Supervisor** (investigates afterwards) | Search history, understand what happened | NL search + timeline |
| **Integrator** (configures the system) | Add cameras, draw zones, tune thresholds, see system health | Camera config + zone editor + health |

Design for the Operator first. The other two are where most AI features live.

### 3.3 Core user stories

**Operator**
- See all cameras live, with AI boxes drawn over the video, and know at a glance which cameras are healthy.
- Get a real-time alert for a new incident with a thumbnail and a one-line AI summary.
- Acknowledge, escalate or mark an incident as a false positive in one click (or one key).
- Understand *why* an alert fired: which rule, zone and object, what confidence, what the tracker saw.

**Supervisor**
- Ask "white van at loading bay 3 after 20:00 last Tuesday" and get ranked incidents.
- Scrub a 24-hour timeline per camera, with incident density shown.
- Ask an assistant "summarise last night's activity at the north gate" (over MCP).

**Integrator**
- Add a camera by URL and see it connect.
- Draw a polygon zone or a directional tripwire on a paused frame, and attach a rule.
- Change confidence threshold and sampling rate per camera, and see the effect on detection count and load.
- See bus backlog, worker lag, dropped frames and per-camera fps.

### 3.4 Deliberately out of scope

Multi-tenancy, roles beyond two, a mobile app, **face recognition or re-identification of people** (a privacy minefield), audio, PTZ camera control, training models, and real camera hardware onboarding (ONVIF discovery is at most an optional extension).

**Privacy stance:** the system detects *object classes*. It does no biometric identification, and clips have a retention window (default 7 days). Being able to state this boundary is part of understanding the domain.

---

## 4. System architecture

### 4.1 Big picture

The system has two halves. The **edge** sits next to the cameras (here, the Mac) and does everything that touches video. The **cloud** (GKE) holds the database, the UI and the AI language features. They are connected by the event bus, and **the edge always dials out to the cloud, never the other way round.**

```mermaid
flowchart LR
  subgraph Edge["EDGE — the Mac"]
    MP4[(Sample videos)] --> SIM[camera-sim<br/>ffmpeg loop]
    SIM --> MTX[MediaMTX<br/>RTSP server + recorder]
    MTX -->|RTSP| VIS[vision<br/>decode + YOLO + tracking<br/>native, MPS GPU]
    VIS -->|detections| NL[(NATS leaf node<br/>JetStream buffer)]
    NL --> RUL[rules<br/>zones / tripwires / dwell]
    RUL -->|incidents| NL
    NL --> CLP[clipper<br/>cuts clips from recordings]
  end

  subgraph Cloud["CLOUD — GKE"]
    HUB[(NATS hub<br/>JetStream)]
    REC[recorder<br/>events → Postgres]
    ENR[enricher<br/>CLIP + Claude triage]
    AIA[ai-api<br/>NL search, summaries]
    API[api — Fastify<br/>REST + WebSocket]
    MCP[mcp-server]
    PG[(Postgres + pgvector)]
    WEB[web — React]
  end

  OBJ[(Object storage<br/>MinIO local / GCS cloud)]

  NL <-->|outbound TLS| HUB
  HUB --> REC --> PG
  HUB --> ENR --> PG
  HUB --> API
  API <--> PG
  API -->|sync, user-initiated| AIA
  AIA <--> PG
  MCP --> API
  CLP -->|signed-URL upload| OBJ
  ENR --> OBJ
  API -->|WebSocket| WEB
  MTX -.->|WebRTC, local only| WEB
```

**Locally, before the cloud phases,** both halves run on the Mac and the NATS leaf node is simply the only NATS server. The services and the contracts are the same; only *where* they run changes (§4.7).

### 4.2 Service inventory

| Service | Lang | Runs at | Responsibility |
|---|---|---|---|
| `camera-sim` | ffmpeg | edge | Loops sample files into RTSP paths, one per virtual camera |
| `mediamtx` | binary | edge | RTSP server; serves WebRTC/HLS to the browser; records segments to disk for the clipper |
| `vision` | Python | edge, **native process** | Connects to RTSP, decodes (PyAV), samples frames, runs YOLO11 (batched across cameras) + ByteTrack, publishes `detection.frame` events |
| `rules` | Python | edge | Stateful rule evaluation (zone entry, line cross, dwell, absence, count); publishes `incident.*` events. Receives its configuration from the cloud |
| `clipper` | Python | edge | On `incident.created`, cuts a clip + thumbnail from the MediaMTX recordings and uploads it straight to object storage |
| `nats` | binary | edge (leaf) + cloud (hub) | Event bus; the leaf node buffers while offline and forwards on reconnect |
| `recorder` | Python | cloud | Consumes events and writes detections and incidents to Postgres. **The only path by which events reach the database** |
| `enricher` | Python | cloud | Consumes `incident.clip_ready`: CLIP-embeds the thumbnail, asks Claude for severity + summary, writes results, publishes `incident.enriched`. **This is the worker that autoscales** (Phase 22) |
| `ai-api` | Python (FastAPI) | cloud | Synchronous AI calls for user actions: NL → filters, search ranking, period summaries |
| `api` | Node (Fastify) | cloud | REST for the UI, WebSocket fan-out, config CRUD, publishes config changes to the edge, issues signed upload URLs |
| `web` | React + TS | cloud (static files) | The operator UI |
| `mcp-server` | Python (FastMCP) | Alessandro's machine (stdio) | Exposes Sentinel as tools to Claude Desktop / Claude Code, by calling `api` |

`recorder`, `enricher` and `ai-api` are **one Python package and one container image with three entry points**, deployed as three separate Kubernetes Deployments. Same code, different scaling needs: a useful Kubernetes lesson in itself.

**Why the services are cut this way:**
- Decode and inference are one service (`vision`), not two. Passing decoded frames between processes is very expensive (a 1080p frame is ~6 MB raw); decode and inference belong in one process.
- Image embedding happens in the cloud, inside `enricher`. The search query text must be CLIP-embedded in the cloud at query time anyway, so image embedding lives there too. CLIP on a CPU is fast enough for a few incidents per minute.
- `recorder` exists so the edge never writes to the database directly: a database connection over the public internet is fragile and a security risk.

### 4.3 Why hybrid Node + Python (ADR-001)

Two languages cost something: two toolchains, two test setups, and a schema to keep in sync across the boundary. The case for paying that cost:

**Python-only would work.** FastAPI handles REST and WebSockets fine at this scale. What you lose is the shared types with the React frontend (OpenAPI codegen recovers most of it). It is a legitimate alternative.

**Node-only would not.** The machine-learning ecosystem does not exist there:

| Capability needed | Python | Node |
|---|---|---|
| Run a detection model | PyTorch, Ultralytics, ONNX Runtime | ONNX Runtime only, from someone else's export |
| Tracking (ByteTrack) | maintained implementations | write it yourself |
| CLIP / embeddings | `open_clip`, `transformers` | effectively nothing |
| Frame array math | numpy | manual typed arrays |
| Video decode | PyAV | shell out to `ffmpeg` |

**Why the ad asks for both.** Read the requirement list as an org chart: AI/ML engineers (they write Python, because that is where models live), backend developers, hardware engineers, UX designers. The role sits on the seam between them. It needs enough Python to read an inference worker and say *"publish the frame timestamp with each detection or I cannot align it in the browser"*, and enough TypeScript to build the side that consumes it.

**The structural reason.** These would be separate services even in a one-language company, because they scale along different axes:

| | Vision / inference | Application tier |
|---|---|---|
| Bound by | GPU/CPU, per-frame compute | I/O, concurrent connections |
| Scales with | number of cameras | number of users |
| Fails by | falling behind, dropping frames | refusing connections |

The language boundary falls on a line the service boundary was going to follow anyway.

### 4.4 The rules of the seams

These are the few rules that keep a multi-language, multi-location system from turning into a tangle:

1. **The edge talks to the cloud only through NATS.** Events flow up; configuration and requests (such as "give me an upload URL") flow down via NATS request/reply. The single exception is bulk file bytes, which go straight to object storage using a signed URL.
2. **The edge never touches the database.** Only cloud services read or write Postgres.
3. **Python services never call the Node API, and Node never calls the vision tier.** They communicate through events and shared tables.
4. **The only synchronous cross-language call is `api → ai-api`**, for user-initiated AI requests, where a human is already waiting for the answer.

In short: *asynchronous via the bus, synchronous only for user-initiated AI.*

**Why NATS JetStream rather than Redis Streams (ADR-003).** Both offer persistent streams, consumer acknowledgement and length limits. The deciding factor is the edge/cloud link. NATS has **leaf nodes**: a small NATS server at the edge connects *out* to the cloud hub, buffers messages in its own JetStream storage while the internet is down, and forwards them on reconnect. With Redis, that forwarder would have to be written by hand. NATS subjects (`detections.cam1`, `detections.*`) also map neatly onto the per-camera WebSocket subscriptions. Redis Streams remains a valid choice for a single-site system, and the ADR should say so.

### 4.5 The critical path and its latency budget

```
camera frame captured
  → RTSP transport            ~150–400 ms  (buffering; tunable)
  → decode (PyAV)             ~3–8 ms/frame
  → YOLO11s @ 640 on MPS      ~12–25 ms/frame  (measure it in Phase 2 — do not trust this number)
  → tracker association       ~1–3 ms
  → publish to NATS           ~1 ms
  → rule evaluation           ~1–5 ms
  → API WebSocket fan-out     ~2–10 ms
  → browser draw              ~16 ms (one frame at 60 Hz)
────────────────────────────────────────────
  camera-to-screen overlay    ~200–500 ms
```

The video itself reaches the browser over WebRTC with ~100–300 ms latency, through a *different* path. **The boxes and the video will not line up by accident.** This is §7.1, the most interesting frontend problem in the project.

### 4.6 Capacity and backpressure

**Start with 4 virtual cameras** and grow to 8 only if the Phase 2 measurements allow it. Detection runs on a *sample* of frames (e.g. 5–8 fps, not the camera's 25), and the UI interpolates box positions in between.

- **Sampling rate is the biggest cost lever.** Exposing it per camera in the UI is a good example of turning an AI parameter into a product control.
- **Batching:** frames from several cameras go through the model together, which uses the GPU much better than one at a time.
- **Measure, don't guess:** benchmark YOLO11 n / s / m sizes in Phase 2 and record the numbers in `docs/benchmarks.md`.

**Backpressure policy (ADR-004): when the vision worker falls behind, it drops frames instead of queueing them.** A stale detection is worse than none. Count `frames_dropped_total` and show it as a per-camera health indicator. Bus streams have size/age limits, so they can never grow without bound.

### 4.7 Where things run, stage by stage

The same services move through three environments as the roadmap progresses. Seeing this table early explains *why* the code is shaped the way it is (configuration via environment variables, no hard-coded hosts, storage behind an interface).

| | Parts A–B: local dev | Part C: local containers + Kubernetes | Part D onwards: edge + cloud |
|---|---|---|---|
| `camera-sim`, `mediamtx` | Docker Compose | Docker Compose | Docker Compose on the Mac |
| `vision` | native (`uv run`) | native | native, on the Mac |
| `rules`, `clipper` | native | containers (Compose) | containers on the Mac |
| NATS | Compose | Compose (edge) + kind (cloud side) | leaf on the Mac ↔ hub on GKE |
| Postgres, object storage | Compose (Postgres, MinIO) | kind | GKE (in-cluster Postgres or Cloud SQL; GCS) |
| `api`, `web`, Python cloud workers | native (`pnpm dev`, `uv run`) | kind | GKE |

**Why `vision` is always a native process:** a Docker container on macOS runs inside a Linux virtual machine that cannot reach the Mac's GPU (MPS). Containerised, the detector would fall back to the CPU and be several times slower. This is not a workaround: real edge devices often run inference outside containers, or in containers with special GPU access. Building a CPU-only `vision` image anyway, to see the difference, is an optional exercise in Phase 12.

---

## 5. Data model

Postgres 16 + `pgvector`. High-volume tables are partitioned by day (old days are dropped instantly). TimescaleDB is skipped: one less extension to understand.

```sql
-- Configuration (owned by the api; pushed to the edge as config events)
cameras(
  id uuid pk, name text, location text,
  rtsp_url text, stream_path text,
  enabled bool, sample_fps int, model_name text, confidence_threshold real,
  status text,              -- connecting | online | degraded | offline
  last_frame_at timestamptz, created_at, updated_at
)

zones(
  id uuid pk, camera_id fk, name text,
  kind text,                -- polygon | line
  geometry jsonb,           -- normalised 0..1 coords, resolution-independent
  color text, created_at
)

rules(
  id uuid pk, camera_id fk, zone_id fk null, name text, enabled bool,
  kind text,                -- zone_entry | line_cross | dwell | absence | count_threshold
  params jsonb,             -- {classes:["person"], min_dwell_s:30, direction:"in", min_confidence:0.5}
  severity text,            -- info | warning | critical
  cooldown_s int,           -- alert de-duplication window
  version int               -- bumped on every change; the edge reports which version it runs
)

-- Hot data (partitioned by day, short retention)
detections(
  id bigserial, camera_id fk, ts timestamptz, frame_pts double precision,
  track_id int, class_name text, confidence real,
  bbox jsonb,               -- normalised [x, y, w, h]
  PRIMARY KEY (id, ts)
) PARTITION BY RANGE (ts);

-- Incidents (long retention — this is the product)
incidents(
  id uuid pk, camera_id fk, rule_id fk, zone_id fk null,
  started_at timestamptz, ended_at timestamptz,
  status text,              -- new | acknowledged | escalated | false_positive | resolved
  severity text,            -- from the rule; may be overridden by triage
  triage_severity text, triage_reason text, summary text,   -- LLM output, nullable
  object_classes text[], track_ids int[], peak_confidence real,
  thumbnail_key text, clip_key text,
  embedding vector(512),    -- CLIP embedding of the key frame
  summary_tsv tsvector generated,   -- for keyword search
  created_at, updated_at
)

incident_events(id, incident_id fk, ts, kind, actor, payload jsonb)  -- audit trail: what the AI or a user did
feedback(id, incident_id fk, user_email, verdict, note, created_at)  -- the learning loop
```

There is no `users` table: in the cloud, identity comes from Google's Identity-Aware Proxy (§9.4), which passes the signed-in user's email to the API. Two roles (operator, admin) come from a small allow-list in configuration.

**Indexes that matter:** `detections(camera_id, ts DESC)`, `incidents(status, started_at DESC)`, an HNSW index on `incidents.embedding`, and a GIN index on `summary_tsv`.

**Retention:** detections 48 h (drop old partitions), incidents 90 days, clips 7 days (object-storage lifecycle rule). Implemented as a scheduled job, which becomes a Kubernetes `CronJob` later.

### 5.1 Who owns the schema (ADR-002)

Both TypeScript and Python services read and write the same tables. If a TypeScript tool (such as Drizzle) owned the migrations, the truth would be split across two languages. Instead:

- **Migrations are plain SQL files** in `db/migrations/`, applied by a small language-neutral tool (`dbmate`). SQL is the one language both sides share, and writing it directly is good learning.
- **TypeScript** uses **Kysely**, a typed SQL query builder. Its types are *generated from the live database* (`kysely-codegen`), so they cannot drift.
- **Python** uses `asyncpg` with pydantic models, or SQLAlchemy Core if the queries grow.
- In the cloud, migrations run as a Kubernetes `Job` that must succeed before new pods roll out (§9.3).

---

## 6. Contracts

Contracts are designed **before** implementations and live in `contracts/`:
- `events.schema.json` (JSON Schema) is the single source for bus events. Python pydantic models and TypeScript types are generated from it.
- `openapi.yaml` describes the REST API, generated from the Fastify route schemas.
- `asyncapi.yaml` documents the NATS subjects.

### 6.1 Bus subjects and events

| Subject | Producer → consumers | Notes |
|---|---|---|
| `detections.<camera_id>` | vision → rules, recorder, api | High volume; stream limited by size and age |
| `incidents.<camera_id>` | rules, clipper, enricher → recorder, api, clipper, enricher | `incident.created / updated / clip_ready / enriched` |
| `health.<service>` | all → api | Heartbeats + per-camera fps, drops, lag |
| `config.<kind>.<id>` | api → edge services | Camera, zone and rule changes |
| `req.upload_url`, `req.config_snapshot` | edge → api (request/reply) | The edge asks; the cloud answers |

```jsonc
// subject: detections.cam-north-gate
{
  "type": "detection.frame", "v": 1,
  "camera_id": "cam-north-gate", "ts": "2026-08-17T20:14:02.180Z",
  "frame_pts": 12345.678,           // stream clock — the key to overlay sync (§7.1)
  "seq": 90210,                     // per-camera sequence number — used for de-duplication
  "inference_ms": 18.4, "model": "yolo11s",
  "objects": [
    { "track_id": 42, "class": "person", "conf": 0.91, "bbox": [0.31, 0.44, 0.08, 0.22] }
  ]
}

// subject: incidents.cam-north-gate
{ "type": "incident.created", "v": 1, "incident_id": "…", "camera_id": "…",
  "rule_id": "…", "rule_version": 3, "severity": "warning", "started_at": "…",
  "evidence": { "track_ids": [42], "classes": ["person"], "peak_conf": 0.91 } }

{ "type": "incident.clip_ready", "v": 1, "incident_id": "…", "clip_key": "…", "thumbnail_key": "…" }

{ "type": "incident.enriched", "v": 1, "incident_id": "…",
  "summary": "…", "triage_severity": "critical", "triage_reason": "…" }
```

**Rules:** every event carries `v` (schema version). Consumers are JetStream *durable consumers* with explicit acknowledgement. Delivery is **at least once**, so every handler is **idempotent**: processing the same event twice changes nothing, keyed on `(type, incident_id)` or `(camera_id, seq)`. ADR-005 explains why idempotency is cheaper than chasing exactly-once delivery.

### 6.2 WebSocket protocol (browser ↔ api)

The browser subscribes only to what is visible on screen.

```jsonc
→ { "op": "subscribe",   "topics": ["camera:cam1/detections", "incidents"] }
→ { "op": "unsubscribe", "topics": ["camera:cam1/detections"] }
← { "op": "det", "c": "cam1", "t": 12345.678, "o": [[42, 0, 0.91, 0.31, 0.44, 0.08, 0.22]] }
← { "op": "incident", "action": "created", "data": { … } }
← { "op": "health", "cameras": [{ "id": "cam1", "fps": 7.8, "dropped": 3, "status": "online" }] }
```

Detections use a compact positional array: at 8 fps × 8 cameras × 20 objects, verbose JSON adds up. Measure both formats; MessagePack is an optional extension.

**Fan-out:** the api holds **one** NATS subscription per camera that someone is watching and copies each message to all interested browser sockets. It never opens one bus subscription per browser. When the last viewer of a camera leaves, it unsubscribes.

### 6.3 REST surface (Fastify, schema-validated)

```
GET    /api/cameras                     POST /api/cameras
PATCH  /api/cameras/:id                 (sample_fps, threshold, model, enabled)
GET    /api/cameras/:id/zones           POST /api/cameras/:id/zones
GET/POST/PATCH/DELETE /api/rules
POST   /api/rules/preview               (replay recent detections through a draft rule, §7.2)
GET    /api/incidents?status&camera&from&to&severity&cursor
GET    /api/incidents/:id               (+ evidence, clip URL, event history)
POST   /api/incidents/:id/ack | /escalate | /false-positive
POST   /api/search                      { "q": "white van at loading bay after 20:00 last Tuesday" }
GET    /api/timeline?camera&from&to     (incident density buckets for the scrubber)
GET    /api/health/system
```

Object storage is never exposed directly: the browser gets short-lived **signed URLs**. Pagination uses cursors, not offsets.

---

## 7. The interesting problems

These are the parts of the project with real depth. The rest is necessary plumbing.

### 7.1 Lining up boxes with video (ADR-006)

Video arrives via WebRTC (from MediaMTX); detections arrive via WebSocket (from the api). The two paths have different and drifting latencies, so drawing the newest boxes over the newest frame makes the boxes visibly trail moving objects.

The intended approach:
1. Stamp every detection with the frame's **presentation timestamp** (`frame_pts`), read from PyAV at decode time, not with the wall clock.
2. In the browser, use `requestVideoFrameCallback()`, which reports the `mediaTime` of each frame as it is displayed.
3. Keep incoming detections in a small ring buffer keyed by `frame_pts`. On each displayed frame, find the two detection sets that bracket the current time and **interpolate** box positions between them, so 8 fps detections move smoothly at 60 Hz.
4. Continuously estimate the offset between the two clocks (a slowly moving median) and show it in a debug readout.

**The catch:** it is *not guaranteed* that the timestamp PyAV reads from RTSP and the `mediaTime` the browser reports from WebRTC share the same origin. MediaMTX may re-timestamp the stream when converting it. That is why **Phase 4 is a dedicated spike**: a small experiment to measure whether and how the two clocks relate, before anything is built on top.

**Fallback:** "delayed mode". Delay the video deliberately (e.g. 500 ms buffer) so detections always arrive first, then align on the wall clock using the measured offset. Less precise, but honest, and a legitimate engineering trade-off.

### 7.2 Making rules authorable by a human (ADR-007)

The zone editor is where "translate AI capabilities into intuitive UI" is literally the task.

- Draw on a **paused frame**, not live video. Pausing is what makes drawing precise.
- Store geometry in **normalised 0–1 coordinates**, so zones survive resolution changes.
- Polygons (areas) and directed lines (tripwires with an arrow for the counted direction).
- Rules are composed as a sentence from dropdowns: *"When a **person** stays inside **Loading Bay 3** for more than **30 s**, raise a **warning**."* The UI writes the sentence; underneath it sits the `rules.params` JSON that the engine reads.
- **Rule preview:** replay the last few minutes of stored detections through the draft rule and show how many times it *would* have fired. Invisible AI configuration becomes immediate feedback. The same rule-evaluation code must run both live (at the edge) and in the preview (in the cloud), which is a good reason to keep it a pure, side-effect-free Python module shared by `rules` and `ai-api`.
- Optional extension: "describe your rule in English" → Claude returns a draft rule as JSON for the user to confirm. It is **never auto-applied**, and that confirm step is a deliberate design principle.

### 7.3 Explainability and the trust loop (ADR-008)

False alarms destroy operator trust faster than misses. Every incident detail view shows:

- The clip, with the triggering track highlighted and the zone drawn.
- A plain-language chain: *rule → zone → object class → confidence → duration → cooldown*.
- The track's confidence over time as a small sparkline (0.51 for 40 frames is very different from 0.94).
- The AI summary, **clearly labelled as AI-generated**, with the raw evidence it was given one click away. An LLM summary is never presented as ground truth.
- Feedback buttons writing to `feedback`, plus a per-rule false-positive rate over the last 7 days, with a suggested threshold change when it crosses a line.

User feedback measurably changing configuration is what separates "called an API" from "built an AI product".

### 7.4 Natural-language search over incidents (ADR-009)

*"white van at loading bay 3 after 20:00 last Tuesday"* contains structured filters **and** a fuzzy, semantic part:

1. **NL → filters.** Claude, using structured output, receives the list of valid filter values (camera names, zone names, classes, the user's timezone) and returns `{cameras, zones, classes, time_from, time_to, semantic_query}`. The parsed filters are shown to the user as editable chips, so nothing is a black box.
2. **Semantic ranking.** CLIP turns `semantic_query` ("white van") into a vector, which is compared against `incidents.embedding` within the structured filters.
3. **Hybrid fusion.** Vector ranking is merged with Postgres full-text ranking over `summary_tsv` using Reciprocal Rank Fusion. Pure vector search is weak on exact terms.
4. **Guardrail.** The LLM only *proposes* values from an enumerated set; the code applies the filters in SQL. **The LLM never writes SQL.**

**Evaluation:** a small fixed set of ~20 query → expected-incident pairs, with recall@5 measured before and after adding the hybrid step. Measuring retrieval quality is how you learn what actually helps.

### 7.5 The MCP server (ADR-010)

Exposes Sentinel to Claude Desktop / Claude Code as tools:

| Tool | Signature |
|---|---|
| `list_cameras` | `() → [{id, name, status, fps}]` |
| `search_incidents` | `(query, from?, to?, camera?, limit?) → [incident]` |
| `get_incident` | `(id) → incident + evidence + clip_url` |
| `camera_health` | `() → per-camera metrics` |
| `summarise_period` | `(camera?, from, to) → narrative` |
| `list_rules` / `propose_rule` | read, and *propose only*, never apply |

**Read-only.** Anything that would change state is out of scope for the MCP tools. The server runs locally over stdio and calls the `api`. Running it as a remote, authenticated MCP server in the cloud is an optional extension.

### 7.6 The triage agent

Not a chatbot: a background worker (`enricher`) triggered by `incident.clip_ready`:

1. Gathers evidence: the track, the rule, the zone, recent incidents on this camera, the time of day.
2. Asks Claude for a severity, a one-line summary, a short narrative, and likely false-positive causes (e.g. "confidence never exceeded 0.55 and the path is consistent with foliage movement").
3. Uses prompt caching for the static part of the prompt (system instructions, schema); the per-incident part is small.
4. Rate-limits calls and degrades gracefully to rule-only severity if the API is unavailable.

**The system must be fully functional with the LLM switched off** (`LLM_ENABLED=false`). AI enrichment is additive, never load-bearing. Cross-camera correlation (linking incidents on neighbouring cameras into one "situation") is an optional extension.

---

## 8. Frontend architecture

```
web/src/
  app/            routing, providers, error boundaries
  features/
    live-wall/    VideoTile, DetectionOverlay, LayoutPicker, useStreamSync
    zones/        ZoneCanvas, RuleBuilder, RulePreview
    incidents/    IncidentInbox, IncidentDetail, EvidencePanel, FeedbackControls
    search/       NlSearchBar, ParsedFilterChips, ResultGrid
    timeline/     TimelineScrubber, DensityBar
    system/       CameraHealth, ModelConfig, BusMetrics
  shared/         ws client, typed api client, UI primitives, hooks
  types/          generated from contracts/
```

**Stack:** React 19, TypeScript strict, Vite, Tailwind, TanStack Query (server data), Zustand (UI state: selected camera, layout), React Router, Zod for validating API responses at runtime.

**Performance rules:**
- Detections **never** go through React state. They go into a ring buffer held in a `ref`, and the overlay is drawn on a `<canvas>` inside a `requestVideoFrameCallback` loop. Re-rendering React 60 times a second per tile would destroy performance, and it is the classic mistake here.
- One canvas per tile, sized to CSS pixels × device pixel ratio, redrawn each frame. No SVG or DOM nodes for boxes.
- Subscribe only to visible cameras; unsubscribe on layout change and when the browser tab is hidden.
- Virtualise the incident list (`@tanstack/react-virtual`).
- A per-tile debug overlay: rendering fps, dropped frames, clock offset.

**Video playback:** WebRTC via MediaMTX's WHEP endpoint for live video (lowest latency), and HLS via `hls.js` for recorded clips. Both sit behind one `useVideoStream(cameraId, mode)` hook so tiles don't care which is used. In the cloud deployment, live video is not available by default (§9.1), so the cloud UI shows incidents, clips and thumbnails.

**No component library.** Tailwind plus a few custom primitives. The aim is a dense, dark, keyboard-driven control-room UI, not a polished marketing page. Keyboard triage (`j`/`k` to move, `a` to acknowledge, `f` for false positive) is cheap and reflects how operators really work.

---

## 9. Infrastructure: Docker, Kubernetes, Google Cloud

> Cloud and deployment are the weakest area in the current skill set and a primary learning objective, with the same weight as §7.

### 9.0 The principle: one new layer at a time

A common recommendation is "deploy to a real cloud cluster on day one", so that every deployment failure has one obvious cause. Here that would mean learning Docker, Kubernetes, Terraform, Google Cloud IAM, CI and streaming video **all in the first phase**. For someone new to all of them, that is too many unknowns at once.

This plan keeps the underlying idea, *never more than one new thing failing at a time*, and applies it to the learning order instead:

1. **Docker, as a user (Phase 1):** run ready-made images (MediaMTX, NATS, Postgres) with Docker Compose. Learn images, containers, ports, volumes and networks without writing a Dockerfile.
2. **Docker, as an author (Phase 12):** write Dockerfiles for your own services once there is real code worth packaging. Multi-stage builds, layer caching, non-root users, image size.
3. **Kubernetes, locally (Phase 13):** run the cloud half in **kind** (Kubernetes inside Docker, on the Mac). Learn Pods, Deployments, Services, probes and Helm with fast feedback, no cloud account, and no bill.
4. **CI (Phase 14):** GitHub Actions lint, test and build every push, including multi-architecture images.
5. **Google Cloud (Phases 15–17):** the same Helm chart deploys to GKE. By then the only new things are the cloud-specific parts: IAM, Terraform, networking, managed services.

Each layer builds on one that already works. When something breaks on GKE, the question is "what is different about GKE?", because the application and the chart are already known to work.

### 9.1 Target topology: edge inference, cloud control plane

**The detector does not go to the cloud.** That is not a cost dodge: it is how video analytics is really deployed, and it matches the "AI accelerators" wording in the job ad. Video is expensive to move and cheap to process where it already is. A real deployment puts inference next to the cameras (an on-site box, an NVIDIA Jetson, a Hailo accelerator) and sends *events* of a few hundred bytes to the cloud, not *video* at several Mbit/s per camera. Eight 1080p cameras would need ~40 Mbit/s of upload for nothing.

Design consequences, each worth an ADR:

- **Connection direction.** The edge dials out to the cloud (the NATS leaf node opens an outbound TLS connection); the cloud never dials in. No inbound firewall rules and no public IP are needed at the edge, which is the norm for on-site equipment.
- **Rules run at the edge; configuration lives in the cloud.** An operator draws a zone in the browser; the api saves it and publishes a `config.*` event; the edge `rules` service applies it. On startup, `rules` requests a full snapshot (`req.config_snapshot`). Alerts therefore keep firing during an internet outage, which is a real requirement in this domain.
- **Offline buffering.** The leaf node stores events locally while disconnected, and the cloud side catches up on reconnect. Phase 17 tests this by pulling the network cable (figuratively).
- **Live video stays local by default.** The cloud UI shows incidents, clips and thumbnails, which are the evidence. Streaming live video *up* to the cloud on demand (one camera, only while a tile is open) is an optional extension. It involves WebRTC through cloud load balancers, which is a deep topic of its own. Understanding *why* it is on-demand matters more than building it.
- **GPU as a deployment concern.** `vision` takes `DEVICE=mps|cuda|cpu`. On the Mac it is a native process. In a cluster with NVIDIA GPU nodes it would be a Deployment scheduled onto those nodes. Same code, different scheduling.

### 9.2 Google Cloud (GKE)

**Why GCP:** high market value, and GKE is the reference managed Kubernetes (Kubernetes came out of Google). The extra complexity compared with simpler providers, mainly IAM and networking, is part of what is being learned.

| Need | GCP service | Notes |
|---|---|---|
| Kubernetes cluster | **GKE Standard**, zonal, one small node pool | Standard rather than Autopilot: Autopilot hides the nodes, and node pools, resources and scheduling are things to learn. Revisit in an ADR later |
| Container images | **Artifact Registry** | Private registry next to the cluster, access controlled by IAM |
| Object storage | **Cloud Storage (GCS)** | MinIO locally. Both sit behind a small storage interface; uploads from the edge use **V4 signed URLs** |
| Postgres + pgvector | In-cluster StatefulSet first; **Cloud SQL** as a comparison | Cloud SQL supports `pgvector`. Running it yourself first teaches stateful workloads; the ADR compares the two |
| NATS hub | In-cluster | |
| DNS | **Cloud DNS** | One zone for `sentinel.<domain>` |
| HTTPS entry | **Gateway API** (GKE's built-in controller) + **Certificate Manager** (Google-managed TLS) | Gateway API is the successor to Ingress. The community `ingress-nginx` controller has been retired, so it is not a good starting point |
| Login | **Identity-Aware Proxy (IAP)** | Google sign-in in front of the whole app, with no auth code to write. Only allow-listed accounts get through |
| Secrets | **Secret Manager** + External Secrets Operator | From Phase 18 (Claude API key) |
| Terraform state | A GCS bucket with versioning | Created once by a small bootstrap step and never destroyed |

**GCP concepts this adds:**
- **Projects, billing accounts and APIs.** Everything lives in a project; each service's API must be enabled before use.
- **IAM and service accounts.** Who (principal) can do what (role) on which resource. Least privilege: one service account per workload, never the default account with `Editor`.
- **Workload Identity Federation for GitHub Actions.** CI gets short-lived credentials tied to the repository. **No JSON key file is ever downloaded or stored.**
- **Workload Identity for GKE.** Pods act as a Google service account (e.g. to write to GCS) without any key mounted.
- **VPC-native networking.** The cluster lives in a private network; Cloud SQL, if used, is reached on a private IP.

**Cost.** New accounts get **$300 of free credit for 90 days**, and the GKE free tier covers the management fee of one zonal cluster. If left running 24/7, expect roughly $40–60/month: Spot nodes, the load balancer behind the Gateway (~$18), plus storage, DNS and egress. *Estimates; verify before Phase 15.* Three disciplines, all also good practice:
1. **Budget alert before creating anything.** A budget *alerts*; it does not *stop* spending.
2. **`terraform destroy` at the end of each work session**, `terraform apply` at the start. If the environment cannot be rebuilt from nothing reliably, it is not really infrastructure-as-code. The rebuild is also excellent repetition.
3. **Spot VMs for nodes.** 60–90% cheaper, but Google can reclaim them at any time, which forces the workloads to tolerate restarts: a free resilience lesson.

### 9.3 CI/CD

**Continuous integration** (Phase 14)
- Separate jobs for lint (`ruff`, `eslint`), typecheck (`mypy`, `tsc`) and tests (`pytest`, `vitest`), so a failure is obvious at a glance.
- Caching (uv cache, pnpm store, Docker layer cache).
- One integration test that starts the stack with Compose (vision on CPU), replays a short video, and asserts that an incident row appears. This is the test that catches real breakage.

**Container builds** (Phase 14)
- **Multi-architecture images (`linux/amd64` + `linux/arm64`) with buildx.** The Mac is arm64; most cloud nodes are amd64. An arm64-only image crashes in the cluster with `exec format error`. Phase 16 does this once on purpose, so the error is recognisable.
- Multi-stage Dockerfiles, non-root user, pinned base images, Trivy vulnerability scan.
- **Images tagged by git commit SHA, never `:latest`.** Immutable tags are what make rollback a real operation.

**Continuous deployment**
- *Phase 16, push-based:* CI builds, pushes to Artifact Registry, then runs `helm upgrade` against GKE, authenticated through Workload Identity Federation. Simple, and the whole flow is readable in one file.
- *Phase 22, pull-based (GitOps):* **Argo CD** runs inside the cluster and syncs it from git; CI only updates an image tag. Doing this *after* push-based deployment works makes the problem it solves visible: drift, audit trail, no cluster credentials in CI.
- **Migrations as a deployment step:** a Kubernetes `Job` (Helm pre-upgrade hook) runs `dbmate` before new pods start. Then the **expand/contract pattern** (add column → backfill → deploy code → drop old column), because a migration that breaks the still-running old pods causes downtime during a rolling update.

### 9.4 Kubernetes: what gets built

Introduced in Phase 13 (kind) and carried to GKE:

- Deployments with **probes that mean something**: readiness = "connected to NATS and Postgres", liveness = "made progress recently". A probe that only checks the process is alive tells you nothing.
- Resource requests and limits based on measured usage, and what happens at each limit: CPU gets *throttled*, memory gets *OOM-killed*. Different failures, often confused.
- ConfigMaps and Secrets; a StatefulSet + PersistentVolume for Postgres; a CronJob for retention.
- **One Helm chart** with `values-kind.yaml` and `values-gke.yaml`. Helm, not Kustomize, so only one templating approach is learned. Record the choice in an ADR.
- On GKE: Gateway + managed certificate + Cloud DNS, IAP in front of the backends, Workload Identity for pods. WebSockets work through the Gateway, but need a longer backend timeout.
- **Autoscaling on the right signal (Phase 22):** the `enricher` scales on *how many incidents are waiting in its NATS consumer*, not on CPU. The tool is **KEDA**, a Kubernetes add-on that scales Deployments from event-source metrics and has a built-in NATS JetStream scaler. A synthetic load test (replaying a burst of incidents) shows the pods scaling up and back down. The `api` could scale on connections, but one replica is plenty here.
- PodDisruptionBudgets, so maintenance never takes down every replica at once.

### 9.5 Observability

- Prometheus metrics from every service: `frames_ingested_total`, `frames_dropped_total`, `inference_duration_seconds` (histogram), `bus_pending_messages`, `incidents_created_total`, `llm_tokens_total`, `llm_cost_usd_total`. Basic metrics are added to each service as it is built; dashboards come in Phase 21.
- Grafana with two dashboards: pipeline health, and cost (LLM spend).
- Structured JSON logs with a `trace_id` that follows one frame → detection → incident → LLM call across the edge/cloud boundary.
- At least one alert that actually reaches you (Alertmanager → email): "camera offline > 2 min" or "enricher backlog > N". An alert that has never fired is untested.
- On GKE, **Google Cloud Managed Service for Prometheus** is an option; running Prometheus yourself in-cluster teaches more. Pick one in an ADR.

---

## 10. Learning roadmap

There are no durations. A phase takes what it takes. Phases are small on purpose: each introduces **one main group of new concepts** and ends with self-check questions (§2.1, rule 8). Optional extensions are listed separately at the end. They are fun, not required.

**The common thread:** Parts A–B build the whole system locally. Part C packages it. Part D moves its cloud half to Google Cloud. Parts E–F add the AI language layer and the operational side.

### Part A — Local foundations

**Phase 0 — Repository, tooling and contracts skeleton**
- *Concepts:* monorepo layout, `pnpm` workspaces, `uv` (Python projects), linters/formatters, JSON Schema, ADRs.
- *Build:* repo structure (§13), the first version of `contracts/events.schema.json` with type generation for Python and TS, an ADR template, ADR-001 (hybrid Node + Python), and `git init` (no git history exists yet).
- *Self-check:* How does one JSON Schema become both a pydantic model and a TS type? What is a lockfile for, in both ecosystems?

**Phase 1 — Simulated cameras and streaming video (first contact with Docker)**
- *Concepts:* RTSP, codecs, GOP, WebRTC/WHEP, HLS; Docker images vs containers, Compose, ports, volumes.
- *Build:* `infra/compose.edge.yml` with MediaMTX and `camera-sim` looping 4 sample videos (download script, no videos in git). Watch them in VLC (RTSP) and in the browser via MediaMTX's built-in WebRTC page.
- *Self-check:* Why can't a browser play RTSP directly? What does MediaMTX do between the camera and the browser? What is the difference between `docker run` and `docker compose up`?

**Phase 2 — First detections in Python**
- *Concepts:* Python basics for a TS developer, numpy arrays, PyTorch, devices (`cpu` vs `mps`), object detection, YOLO, confidence, NMS.
- *Build:* a script that reads one RTSP stream with PyAV, runs YOLO11 on MPS and shows boxes in a window. Then a benchmark table: model sizes n/s/m × input size × device → ms per frame. Committed to `docs/benchmarks.md`.
- *Self-check:* What shape is a decoded frame as a numpy array? Why is the first inference slow? How many frames per second can this Mac really analyse?

**Phase 3 — The vision worker: many cameras, tracking, resilience**
- *Concepts:* tracking and ByteTrack, frame sampling, batching across cameras, threads vs processes and the GIL, backpressure (drop vs queue), reconnection with exponential backoff, Prometheus metrics.
- *Build:* the `vision` service: N cameras, sampling, batched inference, tracking, a drop-newest/drop-oldest policy, metrics, and reconnection that doesn't leak threads. Unit tests for track-ID continuity. Output still goes to the console.
- *Self-check:* Why drop frames instead of queueing them? What happens to track IDs when a camera reconnects? Why doesn't Python's GIL ruin this design?

**Phase 4 — Spike: timestamps end to end**
- *Concepts:* presentation timestamps, RTP timestamps, how MediaMTX converts RTSP → WebRTC, `requestVideoFrameCallback`.
- *Build:* a throwaway experiment, not product code: print `frame_pts` in Python and `mediaTime` in a bare HTML page for the same stream, and work out whether and how they relate. Write the result into ADR-006 and choose between exact sync and delayed mode (§7.1).
- *Self-check:* Can a browser frame be matched to a Python frame exactly? If not, what is the best available approximation, and how wrong can it be?

**Phase 5 — The event bus**
- *Concepts:* publish/subscribe, subjects and wildcards, persistent streams, durable consumers, acknowledgement, redelivery, at-least-once delivery, idempotency, stream limits.
- *Build:* NATS with JetStream in Compose; `vision` publishes `detection.frame`; a tiny consumer reads it. Then a backpressure experiment: slow the consumer on purpose and watch the stream limits and the pending count. ADR-003 (why NATS) and ADR-005 (at-least-once + idempotency).
- *Self-check:* What happens to a message if the consumer crashes before acknowledging it? Why is processing a message twice harmless here?

**Phase 6 — The database and the recorder**
- *Concepts:* Postgres basics, SQL migrations (`dbmate`), partitioning, indexes, `asyncpg`, batching inserts.
- *Build:* Postgres + pgvector in Compose; migrations for §5; the Python `recorder` consuming detections and writing them in batches; a retention script that drops old partitions. ADR-002 (schema ownership).
- *Self-check:* Why partition `detections` by day? What makes the recorder idempotent? What does each index speed up?

### Part B — The product, locally

**Phase 7 — The API and WebSocket fan-out**
- *Concepts:* Fastify, schema-validated routes, OpenAPI generation, Kysely + generated types, WebSockets, subscription multiplexing.
- *Build:* `api` with camera CRUD, health endpoint, and the WebSocket protocol of §6.2 (one NATS subscription per watched camera, fanned out to many sockets). Test with a CLI WebSocket client before any UI exists.
- *Self-check:* Why doesn't every browser get its own NATS subscription? What happens to subscriptions when a browser disconnects without saying goodbye?

**Phase 8 — The live wall and the overlay**
- *Concepts:* React data layering (TanStack Query vs Zustand vs refs), canvas drawing, `requestVideoFrameCallback`, WHEP client, interpolation, device pixel ratio.
- *Build:* the live wall: video tiles, the canvas overlay fed from a ring buffer, the sync strategy chosen in Phase 4, health indicators, and the debug overlay (fps, drops, clock offset).
- *Self-check:* Why must detections stay out of React state? How does a box move smoothly at 60 Hz with 8 detections per second?

**Phase 9 — The rule engine**
- *Concepts:* stateful stream processing, state machines (dwell, absence), point-in-polygon and line-crossing geometry, cooldowns, persisting state across restarts.
- *Build:* the pure rule-evaluation module (no I/O, fully unit-tested) and the `rules` service around it: it consumes detections, emits `incident.*`, loads config from the database for now (it moves to config events in Phase 17), and the recorder stores incidents.
- *Self-check:* What happens to a half-finished dwell timer when the service restarts? Why keep the evaluation logic free of I/O?

**Phase 10 — Zone editor, rule builder, rule preview**
- *Concepts:* canvas interaction (drawing and editing polygons), normalised coordinates, translating JSON config into human sentences, replaying history through logic.
- *Build:* the zone editor on a paused frame, the sentence-style rule builder, and `POST /api/rules/preview`. The api forwards preview requests to `ai-api`, which runs the shared rule module over stored detections.
- *Self-check:* Why normalised coordinates? Why does the preview reuse the exact same evaluation code as the live engine?

**Phase 11 — Clips, inbox and explainability**
- *Concepts:* MediaMTX recording, cutting clips with ffmpeg (keyframes!), object storage and S3 semantics, signed URLs, list virtualisation, keyboard UX.
- *Build:* MinIO in Compose; the `clipper` (requests an upload URL via NATS request/reply, uploads, emits `incident.clip_ready`); the incident inbox with keyboard triage; the incident detail view with evidence chain, confidence sparkline and feedback buttons.
- *Self-check:* Why can't a clip start at an arbitrary frame without re-encoding? Why does the clipper get a signed URL instead of storage credentials?

### Part C — Containers and Kubernetes, locally

**Phase 12 — Dockerizing your own services**
- *Concepts:* Dockerfile instructions, layers and caching, multi-stage builds, non-root users, image size, `.dockerignore`, healthchecks.
- *Build:* Dockerfiles for `api`, `web` (static build served by a tiny web server), the Python cloud package, `rules` and `clipper`. The whole stack except `vision` now runs with Compose. Optional: a CPU-only `vision` image, to *measure* the GPU loss.
- *Self-check:* Why does the order of lines in a Dockerfile affect build speed? Why does the Python image get smaller with a multi-stage build?

**Phase 13 — Kubernetes on your laptop (kind) + Helm**
- *Concepts:* the reconciliation loop (§11.2), Pods, Deployments, Services, ConfigMaps, Secrets, probes, StatefulSets, PersistentVolumes, Jobs, CronJobs, Helm charts and values.
- *Build:* a kind cluster running the cloud half (api, web, Python workers, Postgres, NATS, MinIO), described by one Helm chart. The edge stays in Compose and connects to NATS in kind. Then break things on purpose: kill pods, set a memory limit too low, point a readiness probe at a wrong path. Read the events each time.
- *Self-check:* What happens between `helm upgrade` and a running pod? What does a failing readiness probe do to a rollout? Why is a database a different problem from an API in Kubernetes?

**Phase 14 — Continuous integration**
- *Concepts:* GitHub Actions workflows, jobs and caching, buildx and multi-architecture images, image tagging, vulnerability scanning.
- *Build:* `ci.yml` (lint, typecheck, test, integration test) and `build-images.yml` (multi-arch build + scan). Images are not pushed anywhere yet; the registry comes with GCP.
- *Self-check:* Why build for amd64 when the Mac is arm64? Why is `:latest` a bad deployment tag?

### Part D — Google Cloud

**Phase 15 — GCP foundations and Terraform**
- *Concepts:* GCP projects, billing, budgets, APIs; IAM, roles, service accounts; Terraform providers, state, plan/apply, drift; Workload Identity Federation.
- *Build:* (by hand, once) a budget alert and a bootstrap bucket for Terraform state. Then with Terraform: the project's APIs, Artifact Registry, service accounts, and Workload Identity Federation for GitHub. CI now pushes images to Artifact Registry with no stored keys. No cluster yet.
- *Self-check:* What breaks if the Terraform state file is lost? How does a GitHub workflow prove its identity to Google without a key?

**Phase 16 — GKE: the first cloud deployment**
- *Concepts:* GKE Standard, node pools, Spot VMs, VPC-native networking, Gateway API, Certificate Manager, Cloud DNS, IAP, push-based CD, rollback.
- *Build:* Terraform for VPC + GKE + DNS + certificate; the same Helm chart with `values-gke.yaml`; a `deploy.yml` workflow running `helm upgrade`; IAP in front of the app. Once, deliberately: deploy an arm64-only image and recognise `exec format error`. Once, deliberately: `helm rollback`. End the session with `terraform destroy`, start the next with `terraform apply`.
- *Self-check:* Follow a request from typing `https://sentinel.<domain>` to a pod: what does it pass through? Why does one Gateway cost less than five LoadBalancer Services?

**Phase 17 — Splitting edge and cloud**
- *Concepts:* NATS leaf nodes and JetStream domains, config distribution, offline buffering, Workload Identity for pods, GCS signed URLs, migrations as a deployment Job.
- *Build:* the Mac's NATS becomes a leaf node of the hub on GKE; `rules` switches to config events + snapshot; MinIO is swapped for GCS behind the storage interface; `dbmate` runs as a pre-upgrade Job. Test: disconnect the Mac, generate incidents, reconnect, and watch them arrive. ADR on Postgres in-cluster vs Cloud SQL.
- *Self-check:* Why does the edge dial out and not the other way round? Where are incidents stored while the internet is down? Who can read the GCS bucket, and how is that granted?

### Part E — The AI layer

**Phase 18 — LLM triage (`enricher`)**
- *Concepts:* the Claude API, structured output, prompt design, prompt caching, rate limiting, cost tracking, graceful degradation; Secret Manager + External Secrets Operator.
- *Build:* `enricher` consuming `incident.clip_ready`, the summary and severity in the UI (labelled as AI, with the evidence one click away), the `LLM_ENABLED` switch, token and cost metrics. The Claude API key lives in Secret Manager.
- *Self-check:* What happens to an incident if the Claude API is down? Why is base64 in a Kubernetes Secret not encryption? Can a malformed model response crash the worker?

**Phase 19 — Embeddings and natural-language search**
- *Concepts:* embeddings, CLIP, vector similarity, HNSW indexes, full-text search, Reciprocal Rank Fusion, retrieval evaluation (recall@k).
- *Build:* `enricher` adds CLIP embeddings; `ai-api` implements NL → filters → hybrid search; the UI gets a search bar with editable filter chips. The 20-query evaluation set and recall@5 go in `docs/evaluation.md`.
- *Self-check:* How can the *text* "white van" be compared with an *image*? Why does pure vector search miss some queries? Why does the LLM never write SQL?

**Phase 20 — MCP server**
- *Concepts:* the Model Context Protocol, tool design (names, descriptions, inputs), read-only boundaries.
- *Build:* `mcp-server` exposing the §7.5 tools over stdio, calling the api; connected to Claude Desktop or Claude Code.
- *Self-check:* How does the model decide which tool to call? Why are the tools read-only, and how is that enforced?

### Part F — Operating it

**Phase 21 — Observability**
- *Concepts:* Prometheus scraping, histograms, Grafana dashboards as code, structured logs, trace IDs, Alertmanager.
- *Build:* Prometheus + Grafana (pipeline and cost dashboards); trace IDs across edge and cloud; one alert that really reaches you.
- *Self-check:* Using only dashboards and logs, find out why a given incident took 4 seconds to appear.

**Phase 22 — Autoscaling and GitOps**
- *Concepts:* scaling signals, KEDA, load testing, PodDisruptionBudgets, requests/limits tuning, GitOps, Argo CD.
- *Build:* KEDA scaling `enricher` on its NATS backlog, demonstrated with a replayed burst of incidents; resource values tuned from measurements; PDBs; Argo CD replacing the `helm upgrade` step.
- *Self-check:* Why is CPU the wrong signal for this worker? What does Argo CD do that the CI deploy step didn't?

**Phase 23 — Rebuild from nothing and consolidate**
- *Build:* `terraform destroy`, then rebuild everything from an empty project, following only the repo's own docs. Review every ADR, update the ones reality has contradicted, and write `docs/architecture.md` in your own words.
- *Self-check:* Section 14 of this document, answered from memory.

### Optional extensions

Live video from edge to cloud on demand · YOLO-World for "forklift" and other open-vocabulary classes · cross-camera correlation into "situations" · "describe your rule in English" · MessagePack WebSocket frames · face blurring in exported clips · remote MCP server behind auth · Cloud SQL migration · ONVIF camera discovery · a real USB/IP camera.

---

## 11. Learning paths

### 11.1 Python (for a TypeScript developer)

**Modern tooling from day one:**
- `uv` for environments and dependencies (≈ pnpm + nvm).
- `ruff` for lint + format (≈ eslint + prettier).
- **Type hints everywhere** + `mypy` or `pyright` (≈ `tsc --strict`).
- `pydantic` v2 for every event and config object (≈ Zod).
- `pytest` with fixtures, `pytest-asyncio` (≈ vitest).
- `structlog` for JSON logs.

| Python concept | TS analogue | Where you meet it |
|---|---|---|
| `asyncio`, `async with`, task groups | Promises, `Promise.all` | NATS consumers, FastAPI |
| GIL, threads vs processes | worker threads / cluster | why `vision` is structured as it is |
| `dataclass` / pydantic | interface / Zod | every event contract |
| context managers (`with`) | `using` / try-finally | video capture, DB connections |
| generators & `yield` | generators | frame pipelines |
| numpy arrays (views, dtypes, broadcasting) | **none — genuinely new** | every frame |
| tensor shapes and devices (`.to(device)`) | **none — genuinely new** | inference, CLIP |

**Good pieces to write yourself** (optional, see §2.1): the tracker-continuity tests and the dwell-time state machine. These are where the language is learned rather than the libraries.

### 11.2 Cloud, CI/CD and Kubernetes

Python gets learned naturally, because the detector can't be written without it. Cloud is different: it is entirely possible to end up with a working deployment you don't understand, because generated manifests work. That has to be guarded against deliberately.

**The one mental model that unlocks Kubernetes**, already familiar from React:

> Kubernetes is a reconciliation loop. You declare the desired state; controllers continuously compare it with the actual state and converge. You never mutate the cluster imperatively, just as you never mutate the DOM directly.

`kubectl apply` is `setState`. A Deployment is a component declaring what should exist. The controller is the reconciler. *Drift* is what happens when something changes the DOM behind React's back, which is exactly the problem GitOps solves.

| # | Concept | Phase | The question to be able to answer |
|---|---|---|---|
| 1 | Images vs containers; ports, volumes | 1 | What actually runs when I `docker compose up`? |
| 2 | Layers, cache, multi-stage, architecture | 12 | Why did my image work locally and crash in the cluster? |
| 3 | Pod / Deployment / Service; the reconciliation loop | 13 | What happens between `kubectl apply` and a running pod? |
| 4 | ConfigMaps, Secrets | 13 | Where does configuration come from, and who can read secrets? |
| 5 | Probes, rolling updates, rollback | 13 | What does a bad readiness probe do to a deploy? |
| 6 | Requests, limits, QoS | 13 | CPU throttling vs OOMKilled: what's the difference? |
| 7 | StatefulSets, persistent volumes | 13 | Why is a database in Kubernetes a different question from an API? |
| 8 | Helm, values per environment | 13 | Why not keep two copies of the YAML? |
| 9 | Terraform: state, plan/apply, drift | 15 | What breaks if I lose the state file? |
| 10 | GCP IAM, service accounts, Workload Identity | 15–17 | How does CI deploy without a stored key? How does a pod reach GCS without one? |
| 11 | Networking: ClusterIP / LoadBalancer / Gateway, DNS, TLS | 16 | What does a request pass through on its way to a pod? |
| 12 | Migrations in CD; expand/contract | 17 | How do I change a column without downtime during a rolling update? |
| 13 | Autoscaling signals, KEDA | 22 | Why is CPU the wrong metric for a stream processor? |
| 14 | Push CD vs GitOps | 22 | What does Argo CD solve that a deploy step does not? |

**How to learn it rather than just complete it:**
- **Rebuild, don't accumulate.** `terraform destroy` / `apply` every session. The second and third rebuild are where understanding lands.
- **Declarative only.** Every change goes through a file in git. Use `kubectl` to *inspect* (`describe`, `logs`, `get -o yaml`, `get events`), not to change things.
- **Break things on purpose.** Each deliberate failure is ten minutes and worth an hour of reading.
- **Read the events first.** `kubectl describe pod` and `kubectl get events --sort-by=.lastTimestamp` explain nearly every failure.

The CKA (Certified Kubernetes Administrator) syllabus is a good structured checklist, even if the exam is never taken.

**Anti-patterns to avoid:** `:latest` tags, secrets in git, containers running as root, `kubectl apply` from the laptop as the deployment method, downloaded JSON service-account keys, and a Helm chart you cannot read line by line.

---

## 12. Risks and mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| Overlay sync turns into a rabbit hole | High | Phase 4 spike decides it early; delayed mode (§7.1) is an accepted outcome |
| MPS performance is lower than hoped | Medium | Measured in Phase 2 before anything depends on it: fewer cameras, smaller model or lower fps |
| Scope creep (re-ID, PTZ, multi-tenant…) | High | §3.4 is a contract with yourself; ideas go into `BACKLOG.md` or the optional list |
| Too many new concepts at once | High | One concept group per phase (§10); split a phase further whenever it feels crowded |
| Kubernetes yak-shaving | High | Scope guard: no service mesh, no multi-region, no custom operators, no self-hosted CI |
| Cloud bill surprise | Medium | Budget alert before the first resource; destroy between sessions; Spot nodes; check billing weekly; watch for forgotten load balancers and disks |
| arm64/amd64 image mismatch | Certain | Multi-arch builds from Phase 14; triggered deliberately once in Phase 16 |
| A working system that isn't understood | High | §2.1: every step explained; self-check questions at every phase |
| LLM cost | Low | Rate cap, prompt caching, cost per call logged, `LLM_ENABLED` switch |
| Ultralytics AGPL licence | Low | Fine for a personal open repo; RT-DETR / YOLOX are permissive alternatives, worth knowing about |

---

## 13. Repository layout

```
sentinel.com/
  README.md                 what it is, how to run it locally
  BACKLOG.md                where scope creep waits
  docs/
    ANALYSIS.md             this document
    adr/0001-…md            decision records
    architecture.md         diagrams, written in your own words (Phase 23)
    benchmarks.md           measured numbers on the Mac
    evaluation.md           search recall@5, false-positive rates
  contracts/
    events.schema.json      single source for bus events
    openapi.yaml  asyncapi.yaml
  db/
    migrations/             plain SQL, applied by dbmate
  services/
    vision/  rules/  clipper/          # Python, edge
    cloud-workers/                     # Python: recorder, enricher, ai-api entry points
    mcp-server/                        # Python
    shared-rules/                      # Python: pure rule evaluation, used by rules + ai-api
    api/                               # Node: Fastify + Kysely
  web/                                 # React + TS
  .github/workflows/
    ci.yml  build-images.yml  deploy.yml
  infra/
    compose.edge.yml  compose.dev.yml  mediamtx.yml  nats/
    helm/sentinel/        one chart; values-kind.yaml, values-gke.yaml
    terraform/
      bootstrap/          state bucket (applied once, never destroyed)
      main/               project APIs, IAM, WIF, Artifact Registry, VPC, GKE, DNS, GCS
    argocd/               Phase 22
    grafana/              dashboards as code
  scripts/
    fetch-sample-videos.sh  bench.py  seed.py  replay-incidents.py
```

Sample footage: VIRAT (ground-level parking/yard scenes), MOT17/MOT20, or CC-licensed traffic footage. Downloaded by script; videos never go into git.

---

## 14. Self-check: what you should be able to explain

These are the final test of the project (Phase 23). Each should be a confident two-minute explanation, from memory:

1. How detections and video, arriving by different paths with different delays, are lined up on screen, and what was learned in the Phase 4 spike. (§7.1)
2. Why the vision worker drops frames instead of queueing them. (§4.6)
3. Why the LLM never writes SQL, and how the user can see and correct what it understood. (§7.4)
4. Why the system still works with the AI switched off. (§7.6)
5. How the rule preview works, and why it reuses the live engine's code. (§7.2)
6. Why inference runs at the edge and only events go to the cloud. (§9.1)
7. What happens during an internet outage, step by step. (§9.1, Phase 17)
8. Why the enricher scales on backlog and not on CPU. (§9.4)
9. How CI deploys to GKE, and how pods reach GCS, without any stored key. (§9.2)
10. Following a request from the browser to a pod and back. (Phase 16)
11. Why delivery is at-least-once and how idempotency makes that safe. (§6.1)
12. Where the privacy boundary is, and why. (§3.4)

---

## 15. Next steps

1. Read Appendix A once, end to end, without trying to memorise it. It is a map of what is coming.
2. Start Phase 0: create the repository, `git init`, and set up the tooling. Claude explains each tool as it is introduced.
3. Phases 0–14 need no cloud account and cost nothing. The Google Cloud account (and its $300 trial, which lasts 90 days) should be created **only when Phase 15 starts**, so that the credit isn't spent or expired before it is useful. A domain (~$10/year) is needed from Phase 16.

---

## Appendix A. Glossary — the terms this document uses

A starting point, in plain language. Claude extends this list as the project goes on (§2.1, rule 1).

### Video and cameras

| Term | What it is |
|---|---|
| **RTSP** | Real-Time Streaming Protocol. How IP security cameras publish live video on the network: you open `rtsp://camera/stream` and get a continuous video feed |
| **MediaMTX** | A free, single-binary media server. It receives RTSP streams and re-publishes them in formats a browser can play (WebRTC, HLS). It can also record them to disk |
| **ffmpeg** | The standard command-line tool for video: convert, cut, re-encode, stream. Here it plays sample MP4 files in a loop as if they were live cameras |
| **WebRTC / WHEP** | WebRTC is the browser technology behind video calls, with very low latency (~0.1–0.3 s). WHEP is a simple HTTP handshake for *watching* a WebRTC stream; MediaMTX supports it directly |
| **HLS** | HTTP Live Streaming. Video split into small files downloaded one after another. Higher latency (seconds), very robust, and good for recorded playback |
| **Codec / decode** | Video is compressed (H.264, H.265). Decoding turns it back into raw images (frames) that a model can analyse |
| **PTS** | Presentation timestamp. The time stamped on each frame saying when it should be shown. Key to lining up AI boxes with video (§7.1) |
| **GOP** | Group of pictures. Compressed video stores a full image every N frames and only differences in between. It affects startup latency |
| **PyAV** | A Python library wrapping ffmpeg's internals, used to decode frames in Python code |
| **fps** | Frames per second. Cameras send ~25; we only *analyse* ~8 to save compute (§4.5) |

### AI and machine learning

| Term | What it is |
|---|---|
| **Object detection** | A model that looks at an image and returns boxes around objects with a class ("person", "truck") and a confidence (0–1) |
| **COCO classes** | The 80 everyday object types standard YOLO models know (person, car, truck…). Forklifts are not among them |
| **YOLO-World** | An open-vocabulary YOLO variant: it detects objects described by words you give it, using CLIP-style text understanding |
| **YOLO / YOLO11** | "You Only Look Once". A family of fast object-detection models; YOLO11 is a recent version from the company Ultralytics. Sizes n/s/m trade speed for accuracy |
| **Inference** | Running a trained model on new input to get a prediction, as opposed to *training* it. We only do inference |
| **Tracking / ByteTrack** | Detection works frame by frame. A tracker links detections across frames so "person #42" keeps the same ID while moving. ByteTrack is a popular tracking algorithm |
| **PyTorch** | The dominant Python library for running neural networks |
| **MPS** | Metal Performance Shaders. Apple's way of running PyTorch on the Mac's GPU, the Apple equivalent of NVIDIA's **CUDA**. Selecting device `mps` makes inference much faster than `cpu` |
| **GPU / AI accelerator** | Hardware built for parallel math, which is what neural networks need. The job ad's "AI accelerators" covers GPUs, NVIDIA Jetson boards, Hailo chips, etc. |
| **NMS** | Non-maximum suppression. A post-processing step that removes duplicate overlapping boxes for the same object |
| **Embedding** | A list of numbers (a vector) representing the *meaning* of an image or text. Similar things get nearby vectors, which makes "search by meaning" possible |
| **CLIP** | A model by OpenAI that puts images *and* text into the same embedding space, so the text "white van" can be compared directly with images of vans |
| **Vector search / pgvector / HNSW** | Finding the stored embeddings nearest to a query embedding. pgvector adds this to Postgres; HNSW is the index type that makes it fast |
| **RAG** | Retrieval-Augmented Generation. Fetch relevant data first (search), then give it to an LLM to answer or summarise |
| **RRF** | Reciprocal Rank Fusion. A simple formula to merge two ranked result lists (vector search + keyword search) into one |
| **LLM / Claude API** | Large language model; we call Anthropic's Claude over HTTP for summaries, triage and turning natural language into filters |
| **Structured output / tool use** | Asking the LLM to answer in a strict JSON shape instead of free text, so code can rely on it |
| **Prompt caching** | Reusing the unchanging part of a prompt across calls to cut cost and latency |
| **MCP** | Model Context Protocol. A standard way to expose your system's functions as "tools" that AI assistants (Claude Desktop, Claude Code) can call |
| **Agent** | An LLM-driven process that gathers information and takes steps toward a goal, rather than answering a single question |

### Backend and data

| Term | What it is |
|---|---|
| **BFF** | Backend-for-frontend. An API server shaped around what the UI needs (here: Node + Fastify) |
| **Event bus / NATS / JetStream** | A message system services publish to and read from, so they don't call each other directly. NATS is the server; JetStream is its persistence layer (stored streams, durable consumers). Redis Streams is the main alternative (ADR-003) |
| **Subject** | The address a NATS message is published to, e.g. `detections.cam1`; `detections.*` matches all cameras |
| **Leaf node** | A NATS server (here, at the edge) that connects *out* to a central hub, buffers while offline and forwards on reconnect |
| **Request/reply** | A NATS pattern where one service sends a message and waits for a single answer, like an HTTP call over the bus |
| **Consumer group / XACK** | Several workers sharing one stream; each message goes to one worker, which *acknowledges* it once processed |
| **Backpressure** | What a system does when input arrives faster than it can be processed: queue, slow the producer, or drop. We drop (§4.5) |
| **Idempotency** | Processing the same message twice has the same effect as once. Needed because a bus may redeliver |
| **dbmate** | A small, language-neutral tool that applies plain SQL migration files in order |
| **Kysely** | A TypeScript SQL query builder; its types are generated from the real database schema |
| **asyncpg** | A fast async Postgres driver for Python |
| **Migration** | A versioned script that changes the database schema |
| **Partitioning** | Splitting a large table into per-day chunks so old data can be dropped instantly |
| **MinIO** | An S3-compatible object store that runs locally. A stand-in for Cloud Storage in development |
| **Signed URL** | A temporary link granting access to one private file for a few minutes |
| **OpenAPI / AsyncAPI** | Machine-readable descriptions of an HTTP API (OpenAPI) and of message/event APIs (AsyncAPI), used to generate types and docs |
| **FastAPI / pydantic / uv / ruff** | Python's web framework, its Zod equivalent, its package manager (like pnpm), and its linter/formatter (like eslint + prettier) |

### Cloud, Kubernetes and delivery

| Term | What it is |
|---|---|
| **Container / Docker image** | A packaged app with everything it needs to run, identical on every machine. An image is the package; a container is a running instance |
| **Multi-arch (amd64 / arm64)** | CPU architectures. Your Mac is arm64; most cloud machines are amd64. An image must be built for the CPU it runs on |
| **Kubernetes (k8s)** | A system that runs containers across many machines and keeps them in the state you declared (restarts crashes, rolls out updates) |
| **Pod / Deployment / Service** | Pod = one or more running containers. Deployment = "keep N copies of this pod running". Service = a stable network name for a set of pods |
| **Gateway API / Ingress** | The front door: routes external HTTPS traffic to the right Service. Gateway API is the modern replacement for Ingress |
| **GKE** | Google Kubernetes Engine. Google runs the Kubernetes control plane for you; you manage workloads (and nodes, in Standard mode) |
| **Node / node pool / Spot VM** | Node = a virtual machine in the cluster. A node pool is a group of identical nodes. Spot VMs are much cheaper but can be taken back by Google at any time |
| **Terraform / IaC** | Infrastructure as Code. You describe cloud resources in files, and Terraform creates, changes or destroys them to match. The *state file* is its record of what exists |
| **IAM / service account** | Identity and Access Management: who can do what. A service account is an identity for software rather than a person |
| **Workload Identity (Federation)** | Lets GitHub Actions (Federation) or pods in GKE act as a Google service account with short-lived tokens, so no secret keys are stored |
| **Artifact Registry** | Google's private storage for container images |
| **TLS / managed certificate** | TLS is the "S" in HTTPS. A managed certificate is issued and renewed automatically by Google (Certificate Manager) |
| **IAP** | Identity-Aware Proxy. Google sign-in placed in front of an app by the load balancer; only allowed accounts get through, with no login code in the app |
| **Cloud Storage (GCS)** | Google's object storage for files (here: clips and thumbnails) |
| **Cloud DNS** | Google's managed DNS: maps `sentinel.<domain>` to the load balancer's IP |
| **CI/CD / GitHub Actions** | Continuous Integration (automatically lint, test and build on every push) and Continuous Delivery (automatically deploy). GitHub Actions is the runner |
| **kind** | "Kubernetes in Docker": a full Kubernetes cluster running in containers on your laptop, for learning and testing |
| **Helm / Kustomize** | Tools to template Kubernetes YAML so one definition serves several environments |
| **Probes (readiness / liveness)** | Health checks Kubernetes runs on each pod: "ready for traffic?" and "still working, or should I restart it?" |
| **Rolling update / rollback** | Replacing pods gradually with a new version, and going back to the previous one if it misbehaves |
| **Requests / limits** | How much CPU/memory a container is guaranteed (request) and the maximum it may use (limit) |
| **StatefulSet / persistent volume** | How Kubernetes runs things with durable data (like a database): stable identity plus attached disk |
| **Cloud SQL** | Google's managed Postgres (and MySQL) |
| **Secret Manager / External Secrets Operator** | Google's encrypted store for secrets, and a k8s add-on that copies them into the cluster |
| **KEDA** | A Kubernetes add-on that scales Deployments based on external event metrics, such as messages waiting in a NATS stream |
| **HPA** | Horizontal Pod Autoscaler. Automatically adds or removes pod copies based on a metric (CPU, or here, how many messages are waiting in the bus) |
| **GitOps / Argo CD** | Instead of CI pushing deployments, the cluster continuously pulls its desired state from a git repo. Argo CD is the tool that does this |
| **Prometheus / Grafana / Alertmanager** | Metrics collection, dashboards, and alert routing (email/Slack) |
| **Edge** | Computing done near the cameras (here: your Mac) instead of in the cloud |
| **ADR** | Architecture Decision Record. A one-page note: context, options, decision, consequences |

