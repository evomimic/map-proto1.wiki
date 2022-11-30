## Prototype Architecture

The prototype architecture is expressed in the following diagram:

![Prototype Architecture Diagram showing tiers and hApps](https://github.com/evomimic/map-proto1/blob/691a19e0a4cede05903668809999e8e6bd1173bd/images/MAPPrototypeArch.png)

The architecture includes the _dahn client_ and three holochain applications (hApp's): _metaspace_, _holonspace_ and _vspace_.  The _dahn client_ is implemented in Typescript and provides the human experience of the MAP prototype for all three hApps. Each hApp can be thought of as a _microservice_ that is implemented in Rust and both executes in and exposes a WASM API to the **[Holochain Conductor](https://developer.holochain.org/concepts/2_application_architecture/#conductor)**. The conductor mediates communication between clients and hApps and also coordinates sharing and replication of persistent data across the holochain _distributed hash table_ (dht) for each hApp.  

The DAHN Client calls services exposed by the _Holochain Conductor_ via websockets rpc (ref?). The Conductor can notify the DAHN Client of state changes and other events via [holochain signals](https://developer.holochain.org/concepts/9_signals/).

The prototype architecture reflects holochain structural conventions. Each hApp's server code is partitioned into `integrity` zomes (that provide data model definition and validation rules) and _coordinator_ zomes that provide functional logic for controllers and data store managers. 

The `integrity` zomes' `model` package contains the Rust definitions for the objects comprising the data model layer for the hApp. For now, these structs are exposed directly. In the future, we may choose to encapsulate these data model elements behind an API layer that exposes internal state only through trait fns. 

`Coordinator` zomes feature a strong separation between _API_ (defined as Rust traits) and _implementation_. Both callers and implementers of coordinator API's depend upon the `api` package. Nothing should ever depend on `impl` packages. This both encapsulates implementation choices and avoids circular package dependencies.


# Mid-Tier Design

## WASM API

The WASM API derives some inspiration from [RESTful design constraints](https://en.wikipedia.org/wiki/Representational_state_transfer). A key difference from REST is that the WASM API executes in the same address space as its client. Thus, instead of communicating to a REST server via the http(s) protocol, invocations on the WASM API are local typescript/javascript calls. Nevertheless, the REST constraints of _Statelessness_, _Cacheability_, _Layered System_, _Code on Demand_, and _Uniform Interface_ are well-suited (with some adaptations) to the MAP's open-ended extensibility and DAHN's dynamic visualization goals. HATEOS (<u>H</u>ypermedia <u>A</u>s <u>t</u>he <u>E</u>ngine <u>o</u>f <u>s</u>tate)

The Mid-Tier will leverage the _**Command Pattern**_ to support undo/redo operations (see [Command Pattern Wiki](https://en.wikipedia.org/wiki/Command_pattern) or [Implementing Undo/Redo with the Command Pattern video](https://m.youtube.com/watch?v=FM71_a3txTo)). This means that each offered agent action will be implemented with its own **Command object**. These Command objects will implement the `UndoableCommand` Trait. This trait defines: `execute`, `undo` and `redo` functions. Additionally, an `ActionsController` is responsible for executing commands, maintaining the undo and redo stacks, and orchestrating undo and redo operations. 
* **Asynch vs Synch Commands** -- Commands will support either or both _Asynchronous execution_ (non-blocking), _Synchronous execution_ (blocking).
* Command Response and Results objects -- 

## Commands


## Prototype Repository Code Structure

The folders hierarchy within the map-proto1 github repository reflects the prototype architecture and holochain repository conventions. 



Design for the metaspace hApp is specified in the [Metaspace Design Spec](https://github.com/evomimic/map-proto1/wiki/Metaspace-Design-Spec)