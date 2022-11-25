# MAP Prototype Design

This is the home page for the design of the initial MAP prototype. The intent is to start with a small prototype that represents a _vertical slice_ of MAP functionality and can serve as a base for expansion. The initial slice will include the ability:
* to create, select and view holon types and holons
* to persistently store them in holochain zomes
* to interact with holon types and holons via a DAHN 2D Canvas Visualizer, DAHN Node Visualizer, DAHN String Property Visualizer.

The prototype use cases are specified in: [Use Case Model](https://github.com/evomimic/map-proto1/wiki/MAP-Prototype-Use-Case-Model)

## Prototype Architecture

The prototype architecture is expressed in the following diagram:

![Prototype Architecture Diagram showing tiers and hApps](https://github.com/evomimic/map-proto1/blob/691a19e0a4cede05903668809999e8e6bd1173bd/images/MAPPrototypeArch.png)

The architecture includes the _dahn client_ and three holochain applications (hApp's): _metaspace_, _holonspace_ and _vspace_.  The _dahn client_ is implemented in Typescript and provides the human experience of the MAP prototype for all three hApps. Each hApp can be thought of as a _microservice_ that is implemented in Rust and both executes in and exposes a WASM API to the **[Holochain Conductor](https://developer.holochain.org/concepts/2_application_architecture/#conductor)**. The conductor mediates communication between clients and hApps and also coordinates sharing and replication of persistent data across the holochain _distributed hash table_ (dht) for each hApp.  

The DAHN Client calls services exposed by the _Holochain Conductor_ via websockets rpc (ref?). The Conductor can notify the DAHN Client of state changes and other events via [holochain signals](https://developer.holochain.org/concepts/9_signals/).

The prototype architecture reflects holochain structural conventions. Each hApp's server code is partitioned into `integrity` zomes (that provide data model definition and validation rules) and _coordinator_ zomes that provide functional logic for controllers and data store managers. 

The `integrity` zomes' `model` package contains the Rust definitions for the objects comprising the data model layer for the hApp. For now, these structs are exposed directly. In the future, we may choose to encapsulate these data model elements behind an API layer that exposes internal state only through trait fns. 

`Coordinator` zomes feature a strong separation between _API_ (defined as Rust traits) and _implementation_. Both callers and implementers of coordinator API's depend upon the `api` package. Nothing should ever depend on `impl` packages. This both encapsulates implementation choices and avoids circular package dependencies.

## Prototype Repository Code Structure

The folders hierarchy within the map-proto1 github repository reflects the prototype architecture and holochain repository conventions. 



Design for the metaspace hApp is specified in the [Metaspace Design Spec](https://github.com/evomimic/map-proto1/wiki/Metaspace-Design-Spec)

