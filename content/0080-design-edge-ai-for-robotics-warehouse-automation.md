---
title: Design Edge AI for Robotics / Warehouse Automation
group: AI System Design
order: 80
---

# Design Edge AI for Robotics / Warehouse Automation

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

Warehouse robots (AMRs, robotic arms) need edge AI for perception and task planning: low-latency inference on device, fleet coordination in cloud, safety stops independent of ML, and OTA model updates across sites.

**Objective.** North-star: pick/place success 98.5% and fleet throughput up 25% vs rule-based baseline (hypothetical). Guardrails: safety-stop latency under 50 ms via non-ML path, zero collisions attributable to perception misses in validation, OTA rollback within one shift.

## Clarifying questions (with the answers assumed)

- **What runs on device vs cloud?** Perception and motion safety on device; fleet optimisation, training and analytics in cloud.
- **Connectivity assumptions?** Wi-Fi dead zones exist; robots must complete current task and park safely offline for 30 min.
- **Safety certification scope?** ISO 3691-4 / machinery directives as applicable; ML never in the hard safety loop.

## Capacity exhibit

Capacity first for “Design Edge AI for Robotics / Warehouse Automation”: the numbers in this exhibit are hypothetical teaching values, but the arithmetic — peak factors, handling time, headroom — is the part to defend.

| Quantity | Value | Derivation |
|---|---|---|
| Fleet | 640 robots across 6 sites (hypothetical) | Peak 520 active per shift |
| On-device inference | Object detection 30 fps, p99 latency 38 ms | Jetson-class module per robot |
| Telemetry | 2.4 GB/robot/day compressed | Events + sampled frames, not raw video |
| OTA update | Model bundle 1.8 GB, staged 5% to 100% over 2 weeks | Delta updates where possible |

## Diagram

```text
Robot: sensors -> edge perception (INT8 detection, sensor fusion)
  -> grasp/task execution locally (cached maps, uncertainty gates)
Safety layer (independent of ML): lidar zones, bumpers, e-stop
Fleet manager (site/cloud): task assignment, routes, charging
Failure/low-confidence frames -> labelled -> training -> OTA bundle
OTA: signed, staged 5%->100% with health gates + rollback
```

## Architecture

Read the “Design Edge AI for Robotics / Warehouse Automation” design as a flow: intake, decision, action, audit. Anything that cannot be audited does not ship.

- Edge perception stack: detection/segmentation models quantised (INT8) with TensorRT-style optimisation, sensor fusion (camera, depth, lidar) and tracking; uncertainty estimates gate grasp attempts.
- Safety layer independent of ML: lidar safety zones, bumper switches, speed limits by zone, hardwired e-stop — certified path stops robot regardless of model output.
- Fleet manager (cloud/site server) assigns tasks, optimises routes/traffic, and balances charging; robots execute locally with cached maps.
- Data flywheel: failure cases and low-confidence frames uploaded (privacy-screened), labelled, added to training; site-specific adaptation via fine-tuning packs.
- OTA service: signed bundles, staged rollout with health gates (success rate, stop rate), automatic rollback on regression.

## Data and model design

Training data covers site variation: lighting, packaging, reflective surfaces, human traffic patterns; simulation augments rare/dangerous cases with domain randomisation, validated against real failure logs. Model versions tied to robot hardware revisions; calibration (camera intrinsics, sensor alignment) checked at boot and after impacts. Human-presence detection tuned for recall at the cost of false stops, with stop-rate budgeted in throughput maths.

## Evals, safety and observability

Validation: scenario test suite (occluded pedestrian, fallen box, reflective wrap) in simulation plus physical test cell; gates on detection recall for humans >=99.9% in test conditions and pick success by SKU class. Shadow mode on live fleet before actuation changes. Online: success rate, intervention rate, near-miss reports, model confidence drift per site.

## Cost exhibit

Edge module + sensors ~$1,450/robot capex; cloud fleet/training ~$38k/month for 640 robots. Throughput gain 25% on 520 active robots defers ~$2.1M expansion capex (hypothetical). Intervention labour is the swing cost: each 1% pick-failure rate at 1.9M picks/day = 19k interventions — reliability beats raw speed.

## Recommendation and phased rollout

**Recommendation.** Deploy edge perception with an independent certified safety layer and staged OTA. Phase 1: single-site shadow mode, scenario suite in simulation and test cell, human-detection recall gate. Phase 2: supervised live operation with intervention console; gate on pick success, stop rate and near-miss reports. Phase 3: multi-site rollout with site-adaptation packs and failure-case data flywheel. OTA bundles roll 5% to 100% with health gates and automatic rollback. Throughput claims wait for intervention-rate data.

## Alternates — and when each wins

- Cloud-only inference: wins on model size and update simplicity; loses on latency, dead zones and safety case — non-starter for motion-adjacent perception.
- Rule-based automation (fixed conveyors/gantries): wins for stable high-volume flows; loses flexibility when SKU mix and layout change quarterly.

## Scaling and failure handling

Site server keeps fleet running during cloud outage; cloud trains and distributes. New sites onboard with site-adaptation pack and shadow period. Model size constrained by edge memory/thermal envelope; distillation pipeline keeps frontier improvements deployable. Fleet telemetry sampled adaptively during incidents.

## Cloud deployment (AWS / GCP / Azure)

AWS: IoT Greengrass edge, SageMaker training, S3 data lake. GCP: Agent Platform (formerly Vertex AI), Google Distributed Cloud edge, BigQuery fleet analytics. Azure: IoT Edge, Azure ML, Digital Twins for site models. Site networking and safety certification dominate; cloud choice follows enterprise estate.

## Traps that fail this case

- Putting ML in the hard safety loop to save sensor cost.
- Training on one site's lighting/packaging and deploying fleet-wide.
- Raw video upload saturating site bandwidth and privacy review.
- OTA to 100% fleet without staged health gates.

## Interview follow-ups

**Perception misses a person in testing — response?** Stop rollout, reproduce, add scenario class to suite and training, re-validate recall gate; safety layer review confirms independent stop worked.

**Site Wi-Fi fails mid-shift?** Robots finish tasks, park safely, site server continues local coordination; cloud sync resumes with store-and-forward.

**Model update improves picks but raises false stops?** Joint gate on success and stop rate; throughput maths decides, not single-metric wins.

**How are humans in the loop?** Remote intervention console for stuck robots, with intervention reasons labelled into training data.

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Scope | Clarifying answers converted into hard constraints |
| Numbers | Volumes, latency budgets and staffing computed step by step |
| System | Components separated by trust and latency; audit everywhere |
| Assurance | Offline/online evals with thresholds and slice checks |
| Value | Dominant cost named; savings measured, not claimed |
| Defence | Follow-ups answered with mechanisms, not slogans |

## 60–90 second closing

Edge AI here is a safety and reliability system: certified non-ML safety path, quantised on-device perception, cloud fleet learning, staged OTA. Intervention rate and validated human-detection recall are the numbers that earn deployment.
