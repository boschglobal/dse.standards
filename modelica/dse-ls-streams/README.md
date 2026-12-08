<!--
SPDX-FileCopyrightText: 2026 Robert Bosch GmbH

SPDX-License-Identifier: Apache-2.0
-->

# Dynamic Simulation Environment - DSE Layered Standard for Streams

> **Status: Draft.** The standard is under development and is not yet implementable.

## Introduction

The DSE Layered Standard for Streams describes how models exchange stream data in FMI simulations.
It provides a general foundation for applications such as virtual networks and PDU-based RESTBus
models, consolidating existing DSE layered standards.

## Concepts

The standard is organised around four concepts:

* **Streams** - the data models exchange.
  * Network streams: frames, PDUs, and diagnostics.
  * Binary codec selection.
  * Structured data, such as tensors (proposed).
* **Topology** - how streams are connected.
  * Connections: point-to-point, bus, network bus.
  * Embedded simulation.
  * Point of presence.
* **Binding** - how a stream is mapped to a representation or system resource.
  * Binary-to-text encoding.
  * Proposed bindings: network buffer, shared memory, GPU, and FMI API bypass.
* **Model** - a component that produces, consumes, or transforms data.
  * Network models: PDU Net RESTBus.
  * Bus models: FlexRay (high fidelity); CAN with arbitration (proposed).

## Applications

Applications combine these concepts for specific uses. The initial inventory includes:

* **Virtual networks** - connect FMUs to exchange frame, PDU, or diagnostic streams.
* **PDU Net RESTBus** - map signals to network frames and exchange them over a virtual bus.
* **FMI 2 network exchange** - use binary-to-text binding to exchange network streams via String variables.

Future candidates include network frame buffers, shared memory, GPU tensor access, and FMI API bypass.

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the concepts, application inventory, and technical
foundation.

## Contribute

Please refer to [CONTRIBUTING.md](../../CONTRIBUTING.md).

## License

This project is open-sourced under the Apache-2.0 license.
See the [LICENSE](./LICENSE) and [NOTICE](../../NOTICE) files for details.
