# BPMN Simulation

Interactive token simulation for any BPMN 2.0 diagram, right in the browser. Load a `.bpmn` file, watch a token travel through your process exactly as you drew it, and decide at every branch which way it goes.

![Live decision at an exclusive gateway](screenshots/02-live-decision.png)

## Features

- **Load any BPMN 2.0 model** by drag and drop or file picker. Works with files from bpmn.io, Camunda Modeler and other tools that save the diagram layout (BPMN DI). Your file stays in the browser and is never uploaded.
- **True to the original layout:** the diagram is drawn straight from the DI coordinates, including pools, lanes, task types, gateway and event markers, data objects and stores, message flows, groups and text annotations.
- **You decide at every branch:** buttons appear right where the flow labels are (`ja` / `nein`, or the name of the next step). Inclusive gateways let you pick several paths, tasks with boundary events ask whether the event fires, and models with several start events let you choose where to begin.
- **Collaboration diagrams:** messages fly between pools as envelopes, a message start event starts the receiving process, and catch events wait until the message actually arrives.
- **Correct synchronization:** parallel joins wait for all branches, inclusive joins wait for every path that can still arrive. Sub-processes, link events and terminate end events are supported too.
- **Built for presenting:** the camera follows the token, completed paths stay highlighted, paths not taken fade out, pool names stay pinned while zoomed in. Pause, three speeds, overview and full screen.
- **Protocol and summary:** every step, decision, message and data access is logged. At the end you see all decisions, loops, the end reached and the path taken.
- **One single HTML file** with no dependencies. It runs offline, so it is safe for presentations without Wi-Fi.
- **Built-in example:** a university canteen (Mensa) process with three pools, a payment loop and a parallel split.

## Getting started

1. Open `index.html` in any modern browser (Chrome, Edge, Safari, Firefox).
2. Drag a `.bpmn` file onto the page, choose one with the file picker, or load the built-in Mensa example.
3. Press **Start** and decide at each branch.

More models to try are in the [`examples`](examples) folder.

## Controls

| Key / button | Action |
|---|---|
| `Space` | Pause / resume |
| `J` / `N` | Choose `ja` / `nein` |
| `1` – `9` | Choose a path by number |
| `Enter` | Confirm a multi-path choice (inclusive gateway) |
| `O` | Toggle overview |
| `F` | Camera follows the token again |
| Mouse wheel / drag | Zoom / pan |
| Slow / Normal / Fast | Simulation speed |

## Supported BPMN elements

| Group | Elements |
|---|---|
| Activities | task, user, service, send, receive, manual, script and business rule tasks, call activity, sub-process (expanded and collapsed), transaction, event sub-process, loop and multi-instance markers |
| Gateways | exclusive, inclusive, parallel, event-based, complex |
| Events | start, intermediate catch / throw, boundary (interrupting and non-interrupting), end; message, timer, error, signal, escalation, conditional, link, terminate, compensation and cancel definitions |
| Flows | sequence flows (incl. default and conditional markers), message flows, associations, data input / output associations |
| Other | pools (expanded and black box), lanes, data objects, data stores, groups, text annotations |

## How the simulation behaves

The goal is to walk through a model and explain it, not to execute it. So a few things are simplified on purpose:

- Conditions are not evaluated. You make every choice yourself.
- Timers do not wait in real time.
- A collapsed sub-process runs like a single task.
- Only the first diagram in the file is shown.

## Screenshots

| | |
|---|---|
| ![Load a model](screenshots/01-load-model.png) | ![Payment loop](screenshots/03-payment-loop.png) |
| ![Inclusive gateway](screenshots/04-inclusive-gateway.png) | ![Summary](screenshots/05-summary.png) |

## Made by

**Nick Aldinger** ([@nicks2d](https://github.com/nicks2d)): idea, direction and the Mensa example model (created with his study group).
Code written together with **Claude** (Anthropic) as an AI pair programmer.

### Tools and connectors used

| Tool | Used for |
|---|---|
| Claude | Writing the code, the prompt and this README |
| Claude Artifacts | Hosting the live version during development |
| Claude Memory | Keeping project context across sessions |
| Obsidian (via the Claude desktop app) | Project notes and documentation |
| GitHub | Hosting the repository |
| Playwright + Chromium | Automated browser tests of the simulation |

## License

© 2026 Nick Aldinger. All rights reserved. See [LICENSE](LICENSE).
