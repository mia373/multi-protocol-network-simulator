# PolyRoute: Multi-Protocol Network Simulator

> **Note:** Due to academic integrity policies, the source code is not published. This README describes the project for portfolio purposes.

## Project Overview

A network-systems course project built on the ns-3 simulator. The private implementation includes custom routing-protocol logic, topology-driven simulation scenarios, and application-layer distributed-system components. This project extends the [ns-3](https://www.nsnam.org/) network simulator to study routing and distributed lookup behavior in simulated IP networks. It focuses on building protocol logic inside a realistic event-driven simulation environment rather than relying on a high-level toy model.

The system supports:

- Custom routing protocol modules integrated with ns-3's IPv4 routing interface
- Topology-driven simulation using external `.topo` files
- Scenario-driven experiments using scripted `.sce` event files
- Dynamic link and node-link failure/recovery events
- Control-plane messages for ping, neighbor discovery, and routing updates
- Routing-table and neighbor-table dumps for validation
- Local result checking against expected simulation output
- A project structure that also supports Chord/PennSearch-style distributed lookup experiments

At a high level, the simulator reads a topology, creates ns-3 nodes and links, installs the selected routing/application modules, executes scenario commands over simulated time, and prints protocol state for grading or debugging.

## My Contribution

This was a group project. I was responsible for the **distance-vector routing module** (`dv-routing-protocol/`), which included:

- designing and implementing the DV protocol message format and serialization over ns-3 UDP sockets
- building neighbor discovery with timer-driven liveness detection and stale-neighbor aging
- implementing the Bellman-Ford distance-vector update logic and routing table management
- integrating the module with ns-3's `Ipv4RoutingProtocol` interface for packet forwarding and local delivery
- supporting ping request/response and routing/neighbor table dump commands used by the autograder
- debugging convergence behavior and timing issues across 10-, 29-, and 40-node topologies under link failure and recovery scenarios

## Why This Project Matters

Routing protocols are usually described with compact textbook algorithms, but real implementations must handle a messier set of concerns:

- asynchronous message delivery
- sequence numbers and stale updates
- neighbor liveness detection
- packet forwarding versus local delivery
- multiple node interfaces
- link failures and topology churn
- route convergence time
- deterministic testing in an event-driven simulator

This project turns those concepts into a working simulator module. The interesting part is not just computing paths; it is making path computation cooperate correctly with packet sockets, timers, serialization, ns-3 callbacks, and scripted network events.

## Technology Stack

- **Language:** C++
- **Simulator:** ns-3 `3.33`
- **Build system:** Waf, with a helper `Makefile`
- **Networking model:** ns-3 IPv4 nodes, sockets, interfaces, packets, and routing callbacks
- **Testing style:** scenario-based simulation tests with expected output files
- **Core concepts:** link-state routing, distance-vector routing, neighbor discovery, Dijkstra shortest path, distributed hash table/search scaffolding

## System Architecture

```text
Scenario File (.sce)
       |
       v
Simulator Driver
       |
       +--------------------+
       |                    |
       v                    v
Topology File (.topo)   Protocol Commands
       |                    |
       v                    v
ns-3 Nodes / Links / Interfaces
       |
       v
Custom Protocol Modules
       |
       +------------------+-------------------+
       |                  |                   |
       v                  v                   v
Link-State Routing   Distance-Vector     Chord / Search
       |                  |                   |
       v                  v                   v
Forwarding Tables    Neighbor Tables      Application Logs
       |
       v
Simulation Output / Result Checks
```

## Repository Structure

The private project is organized around ns-3's module layout:

```text
.
├── contrib/upenn-cis553/
│   ├── common/                 Shared application, routing, logging, and ping helpers
│   ├── dv-routing-protocol/    Distance-vector routing module
│   ├── ls-routing-protocol/    Link-state routing module
│   ├── penn-search/            Chord and search application components
│   ├── test-app/               Test application used by the simulator
│   └── keys/                   Metadata files for search experiments
├── scratch/
│   ├── simulator-main.cc       Main simulator entry point
│   ├── scenarios/              Scripted simulation commands
│   ├── topologies/             Network topology definitions
│   └── results/                Expected outputs for local checks
├── src/                        ns-3 source tree
├── Makefile                    Convenience commands for common runs
├── waf                         ns-3/Waf build entry point
└── VERSION                     ns-3 version marker
```

## Core Components

### 1. Simulation Driver

The simulator entry point is responsible for:

- loading a topology file
- constructing the ns-3 node/link graph
- assigning IP addresses and node identifiers
- installing the selected routing protocol
- reading scenario commands
- advancing simulated time
- invoking protocol-specific commands such as pings, dumps, link changes, and application actions

This allows the same protocol implementation to be tested across multiple topologies and failure patterns.

### 2. Topology Files

Topology files describe the network graph. The included experiments cover multiple network sizes, including:

- **10-node topology**
- **29-node topology**
- **40-node topology**
- smaller Project 2 / Chord-oriented topologies

Each topology encodes node/link relationships that are converted into ns-3 point-to-point network links during setup.

### 3. Scenario Files

Scenario files script events over simulated time. They can:

- enable or disable logging categories
- advance the simulation clock
- bring links down or back up
- bring all links for a node down/up
- issue protocol pings
- request neighbor-table dumps
- request routing-table dumps
- run Project 1 routing experiments
- run Project 2 application/search experiments

Example scenario behavior:

```text
TIME 60000
LINK DOWN 27 28
TIME 60000
21 LS DUMP ROUTES
QUIT
```

This makes the project reproducible: every test is a deterministic script instead of a manual interactive run.

## Link-State Routing Module

The link-state routing module implements a custom routing protocol inside ns-3's IPv4 routing framework.

Major responsibilities include:

- sending periodic neighbor-discovery messages
- recording direct neighbors and the local interface used to reach them
- aging out stale neighbors when liveness messages stop arriving
- creating link-state advertisements that describe the node's current neighbor set
- flooding link-state advertisements through the network
- rejecting stale advertisements using sequence numbers
- maintaining a local link-state database
- building a graph from received advertisements
- computing shortest paths from the local node
- installing next-hop forwarding decisions in the routing table
- supporting protocol-level ping requests and responses
- reacting to link failures and recoveries in scenario tests

The routing workflow is:

```text
HELLO exchange
    -> neighbor table update
    -> link-state advertisement
    -> controlled flooding
    -> link-state database refresh
    -> graph rebuild
    -> Dijkstra shortest-path computation
    -> forwarding table update
```

### Link-State Message Types

The private implementation defines message formats for:

- `PING_REQ`
- `PING_RSP`
- `HELLO_REQ`
- `HELLO_RSP`
- `LSA` link-state advertisements

Each message is serialized into ns-3 packets and deserialized by receiving protocol instances.

### Link-State Tables

The implementation maintains several pieces of local protocol state:

- **Neighbor table:** directly reachable nodes, interface addresses, link costs, and last-seen timestamps
- **Link-state database:** most recent advertisements received from other originators
- **Graph representation:** adjacency information derived from the link-state database
- **Routing table:** destination, next hop, outgoing interface, and path cost
- **Ping tracker:** outstanding ping requests and timeout handling

## Distance-Vector Routing Module

The project also contains a custom distance-vector routing module. It follows the same ns-3 integration pattern as the link-state module:

- protocol-specific message headers
- UDP socket receive callbacks
- neighbor discovery
- ping request/response support
- route input/output integration with ns-3
- table dump commands for debugging and grading
- timer-driven audits for outstanding pings and neighbor liveness

The distance-vector module is useful for comparing protocol styles:

- link-state routing builds a global network view from flooded state
- distance-vector routing exchanges local routing knowledge with neighbors
- both must handle asynchronous updates, failures, stale data, and forwarding decisions

## Chord and PennSearch Components

The codebase also includes modules for a distributed-search layer built around Chord-style lookup concepts.

The Chord/Search area includes:

- a Chord application layer
- Chord message serialization/deserialization
- search message serialization/deserialization
- ping support between application nodes
- metadata key files
- logging helpers for grading ring/search behavior
- search scenarios for scripted testing

Conceptually, this part of the project explores how distributed applications can be layered above routing:

```text
PennSearch Application
        |
        v
Chord Lookup Layer
        |
        v
IPv4 Routing Layer
        |
        v
ns-3 Simulated Network
```

## Testing Strategy

Testing is scenario-based. Instead of unit-testing only isolated functions, the project validates whole protocol behavior in a simulated network.

The local test flow is:

1. Build the simulator.
2. Run a selected topology/scenario pair.
3. Trigger network events such as link failures or recoveries.
4. Allow simulated time for convergence.
5. Dump routing or neighbor state.
6. Compare output against expected result files.

Representative checks include:

- neighbor discovery after startup
- routing-table correctness after convergence
- route recomputation after a link failure
- route recovery after a link is restored
- node isolation and reintegration
- ping request/response success
- stale message suppression
- timeout handling

## Results

All provided test scenarios passed, including correctness checks across 10-, 29-, and 40-node topologies under normal convergence, link failure, and link recovery conditions. The distance-vector module produced correct neighbor tables, routing tables, and ping responses that matched expected output files in every tested scenario.

## Example Experiments

### 10-Node Link-State Scenario

This scenario stresses basic convergence and topology changes:

- allow the network to stabilize
- bring a specific link down
- bring the link back up
- bring all links for a node down
- restore those links
- bring down links between two selected nodes
- dump neighbor and routing tables

### 40-Node Link-State Scenario

This scenario checks behavior at a larger topology size:

- allow initial convergence
- dump neighbor state at selected nodes
- dump routing state at selected nodes
- introduce a link failure
- allow reconvergence
- verify updated routes

## Engineering Challenges

The main implementation challenges were:

- integrating custom protocol logic with ns-3's `Ipv4RoutingProtocol` callbacks
- making serialized protocol messages robust enough for packet transport
- keeping per-node protocol state independent across many simulated nodes
- avoiding stale routing information after topology changes
- recomputing routes at the correct time without excessive flooding
- preserving deterministic behavior for autograder-style tests
- tracing failures through event-driven logs rather than a traditional step debugger
- mapping between topology node IDs, main IP addresses, and interface addresses

## Skills Demonstrated

- C++ systems programming
- event-driven simulation
- network protocol design
- packet serialization
- shortest-path routing
- distributed systems fundamentals
- debugging asynchronous behavior
- test-driven validation using reproducible scenarios
- working inside a large existing codebase
- separating reusable protocol logic from simulator scaffolding
