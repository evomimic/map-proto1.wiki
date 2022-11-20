# MAP Prototype Design

This is the home page for the design of the initial MAP prototype. The intent is to start with a small prototype that represents a _vertical slice_ of MAP functionality and can serve as a base for expansion. The initial slice will include the ability:
* to create, select and view holon types and holons
* to persistently store them in holochain zomes
* to interact with holon types and holons via a DAHN 2D Canvas Visualizer, DAHN Node Visualizer, DAHN String Property Visualizer.

The prototype use cases are specified in: [Use Case Model](https://github.com/evomimic/map-proto1/wiki/MAP-Prototype-Use-Case-Model)

## Prototype Architecture

The prototype architecture is expressed in the following diagram:

![Prototype Architecture Diagram showing tiers and hApps](https://github.com/evomimic/map-proto1/blob/4e06a8f579ba67d50b49a948a833a3e160bb4bbf/images/MAPPrototypeArch.png)

The architecture includes the _dahn client_ and three holochain applications (hApp's): _metaspace_, _holonspace_ and _vspace_. Each hApp can be thought of as a _microservice_. The _dahn client_ provides the human experience of the MAP prototype for all three hApps. All three   hApps are executed within the **Holochain Conductor**. The conductor also coordinates sharing and replication of persistent data across the holochain _distributed hash table_ (dht) for each hApp.

## Prototype Repository Code Structure

The folders hierarchy within the map-proto1 github repository reflects the prototype architecture. 



Design for the metaspace hApp is specified in the [Metaspace Design Spec](https://github.com/evomimic/map-proto1/wiki/Metaspace-Design-Spec)

