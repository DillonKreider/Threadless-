# Threadless OS — First Prototype

**Version:** 0.1.0  
**Type:** Local-first interactive frontend prototype  
**Status:** Demonstration build; integrations are simulated.

Threadless is an independent AI operating-system/runtime concept centered on continuity, governed cognition, modular agent organization, and user control. This prototype uses original product naming and a distinct interface.

## Run it

1. Unzip the project.
2. Open `index.html` in a modern browser.
3. No build step, package installation, API key, or server is required.

The interface is responsive and includes demo state persisted in browser `localStorage`.

## Included surfaces

- **Command center:** runtime overview, agent/domain cards, activity stream, cognitive status.
- **Organization:** executive layer and four default domains (Strategy, Build, Research, Operations), each with a head and specialist agents.
- **Head reports:** domain summaries, recommendations, filtering, and text export.
- **Continuity:** compact state packet, snapshots, configurable archive inactivity window, pinned-record exemption setting.
- **I AM Engine:** default cognition view with Outer Mind, Inner Mind, Mind Manager, Shadow Self, Belief Revision, and behavior governance concepts.
- **Life Cycle Trajectory:** stage/milestone tracking and explicit human progression checkpoint.
- **IoSi · Institute:** structured consultation request preparation. Requests remain local; nothing is transmitted.
- **SiWare:** demo marketplace for agents, skills, tools, and plugins, with simulated installs.
- **Headset View:** spatial briefing mockup with immersive full-screen mode.

## Important prototype boundaries

This is a UI and interaction prototype, not a production agent runtime.

- No model provider is connected.
- No real agents execute tasks.
- No external Institute service receives consultation requests.
- Marketplace installs are local UI state only; no package is downloaded or executed.
- The headset mode is a spatial presentation concept. WebXR, hand tracking, gaze, voice, and headset hardware are not connected.
- Browser localStorage is not secure durable storage and is not suitable for sensitive data.
- The retention selector records a preference only. It does not implement automatic archive expiry or deletion.
- Reports and activity are illustrative demo content, not results from live agents.

## Product principles represented

1. I AM Engine is the default cognitive system.
2. Organization is the default multi-domain agent swarm.
3. Domain heads produce accountable reports for the operator.
4. Plugins remain modular and separately installable.
5. Lifecycle progression requires evidence and human approval.
6. Institute consultation is explicit and privacy-scoped.
7. SiWare extensions need manifests, versions, dependencies, permissions, review, and rollback before production execution.
8. Headset display is a presentation layer, not a privileged execution channel.

## Suggested next engineering increment

Build the backend contracts before connecting real models:
- Runtime API and event stream
- Agent, domain, and task schemas
- Plugin manifest and permission model
- Model gateway adapter interface
- Durable continuity store and archive lifecycle worker
- Structured decision receipt schema
- Authentication, workspace isolation, audit log, and operator approval gates

See `ARCHITECTURE.md` for the proposed boundary map.
