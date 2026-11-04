# 🌐 Autonomous Home Commissioning & Multi-Node Federation (Phase 10)

The **Autonomous Home Commissioning & Multi-Node Federation** subsystem gives Otis AI Companion two capabilities:
1. **Zero-Config Spatial Room Assignment**: Intelligently identifies and commissions unassigned or orphaned Home Assistant entities and devices into their physical rooms.
2. **Multi-Instance Edge Federation**: Seamlessly synchronizes satellite Home Assistant instances (e.g. Guest House, Workshop, RV / Marine edge node, Remote Outbuilding) into a unified whole-home control and telemetry mesh.

---

## 🏛️ Architecture & Functional Blocks

<p align="center">
  <img alt="Autonomous Commissioning & Federation Architecture" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/autonomous-commissioning-federation.png" width="850" />
</p>

---

## 1. Zero-Config Autonomous Home Commissioning

When adding new integrations, smart bulbs, or Z-Wave/Zigbee switches, devices often land in Home Assistant unassigned to any area. Otis AI automatically resolves this:

### Multi-Tier Matching Heuristics
* **Tier 1: Parent Device Inheritance**: If an entity's parent device (`device_registry`) is already assigned to a room, the entity inherits the parent area with **1.0 (100%) confidence**.
* **Tier 2: Exact Key & Token Match**: Exact match of room slugs (e.g., `living_room`, `study`) in entity IDs or friendly names (**0.95 confidence**).
* **Tier 3: Compound Multi-Word Match**: Matches compound phrases like `master_bath` $\to$ `Master Bathroom` (**0.90 confidence**).
* **Tier 4: Spatial Synonyms & Stems**: Maps common room variations using the built-in `SPATIAL_SYNONYM_MAP`:
  * `powder_room`, `half_bath`, `restroom`, `wc` $\to$ `Bathroom`
  * `den`, `family_room`, `lounge`, `sitting_room` $\to$ `Living Room`
  * `study`, `workstation`, `desk` $\to$ `Office`
  * `carport`, `workshop`, `shed` $\to$ `Garage`
  * `terrace`, `balcony`, `veranda`, `lanai`, `deck` $\to$ `Patio / Backyard`
  * Confidence: **0.85**.
* **Tier 5: Spatial Graph Adjacency Deduction**: Cross-references physical room adjacency from the in-memory spatial graph to disambiguate perimeter devices (**0.75 confidence**).

### 1-Click Batch Commissioning
Execute `otis_ai.auto_commission_entities` with an optional minimum confidence threshold (default: `0.85`). All qualifying entities and devices are assigned directly in Home Assistant's registries with zero manual UI dragging.

```yaml
action: otis_ai.auto_commission_entities
data:
  min_confidence: 0.85
```

---

## 2. Multi-Node Edge Federation

Homes with outbuildings (detached garages, workshops, guest cottages) or mobile extensions (campers, boats) often run independent Home Assistant instances. Federation connects them into a unified experience without complex MQTT bridging or fragile webhooks.

### Features
* **Persistent Node Storage**: Configured nodes and credentials are saved in `.storage/otis_ai_federation_nodes`.
* **Clustering & Architecture Roles**: Flexible topology support (`primary`, `satellite`, `outbuilding`, `mobile_marine`) to categorize edge nodes across detached workshops, guest houses, RVs, and marine vessels.
* **Domain Filtering & Selective Exposure**: Restrict synchronization via `allowed_domains` or `excluded_domains` (e.g. exclude high-bandwidth camera streams or media players).
* **Asynchronous REST State Sync**: Queries remote instances concurrently (`/api/states`), caching satellite entities namespaced locally as `federated.<node_id>.<entity_id>`.
* **Automated Cluster Health Scoring (0–100%)**: Continuously monitors round-trip latency, node availability, and failure rates, classifying cluster health as `healthy`, `degraded`, `offline`, or `idle`.
* **Real-Time Telemetry Publication**: Automatically sets `sensor.otis_federation_cluster` and `sensor.otis_federated_nodes` with full diagnostic attributes.
* **Transparent Remote Service Routing**: Route actions directly using namespaced entity identifiers via `otis_ai.forward_remote_command`.
* **Emergency & Cluster Event Broadcasting**: Broadcast alerts or persistent notifications across all active cluster nodes concurrently using `otis_ai.broadcast_cluster_message`.
* **Non-Blocking Background Sync Engine**: Automated background synchronization loop with configurable intervals and non-blocking asyncio task scheduling.

### Registering a Remote Satellite Node

```yaml
action: otis_ai.register_federated_node
data:
  node_id: "guest_house"
  name: "Guest House Suite"
  host: "10.0.12.247"
  port: 8123
  token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  ssl: false
  enabled: true
  role: "outbuilding"
  allowed_domains:
    - light
    - switch
    - climate
    - binary_sensor
  excluded_domains:
    - camera
```

### Transparent Remote Service Execution

Turn off lights in the guest house using either explicit node parameters or namespaced entity routing:

```yaml
action: otis_ai.forward_remote_command
data:
  entity_id: "federated.guest_house.light.all_guest_lights"
  service: "turn_off"
```

### Cluster Alert Broadcasting

Broadcast an urgent storm or intruder warning across all active cluster edge nodes:

```yaml
action: otis_ai.broadcast_cluster_message
data:
  title: "Severe Weather Warning"
  message: "Tornado warning issued for immediate area. Secure perimeter."
```

---

## 🎛️ Lovelace Card Capabilities Studio

The **Capabilities** tab of `custom:otis-companion-card` renders interactive commissioning and federation cards:
* **Autonomous Room Commissioning Hub**: Shows total unassigned entities, high-confidence ready items, room distribution chips, and a 1-click **"Auto-Commission Rooms"** action button.
* **Multi-Node Federation Hub**: Lists all satellite nodes with live online/offline pills, latency badges (e.g. `14.2 ms`), synchronized entity counts, and a **"Resync Edge Nodes"** button.

