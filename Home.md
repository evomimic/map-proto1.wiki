# MAP Prototype Design

This is the home page for the design of the initial MAP prototype. The intent is to start with a small prototype that represents a _vertical slice_ of MAP functionality and can serve as a base for expansion. The initial slice will include the ability:
* to create, select and view holon types and holons
* to persistently store them in holochain zomes
* to interact with holon types and holons via a DAHN 2D Canvas Visualizer, DAHN Node Visualizer, DAHN String Property Visualizer.

The prototype use cases are specified in: [Use Case Model](https://github.com/evomimic/map-proto1/wiki/MAP-Prototype-Use-Case-Model)

## Prototype Architecture

The prototype architecture is expressed in the following diagram:

![Prototype Architecture Diagram showing tiers and hApps](https://github.com/evomimic/map-proto1/blob/2df2a26388cf4ef28d9a9f6dcf53d8b6b0c1f0fe/images/MAPPrototypeArch.png)

The architecture includes the _dahn client_ and three holochain applications (hApp's): _metaspace_, _holonspace_ and _dahn_. Each hApp can be thought of as a _microservice_. The _dahn client_ provides the human experience of the MAP prototype for all three hApps. All three   hApps are executed within the **Holochain Conductor**. The conductor also coordinates sharing and replication of persistent data across the holochain _distributed hash table_ (dht) for each hApp.

Note that unlike conventional client-server, SOA or REST application architectures, where the services execute in a different address space (and typically on a different computing node) from the client, in the holochain architecture, the client and services execute in the same address space. This means all service invocations are local calls on the WASM API, not http(s) network calls.  

## Prototype Repository Code Structure

The folders hierarchy within the map-proto1 github repository reflects the prototype architecture. 



Design for the metaspace hApp is specified in the [Metaspace Design Spec](https://github.com/evomimic/map-proto1/wiki/Metaspace-Design-Spec)

