## Prototype Architecture

The prototype architecture is expressed in the following diagram:

![Prototype Architecture Diagram showing tiers and hApps](https://github.com/evomimic/map-proto1/blob/691a19e0a4cede05903668809999e8e6bd1173bd/images/MAPPrototypeArch.png)

The architecture includes the _dahn client_ and three holochain applications (hApp's): _metaspace_, _holonspace_ and _vspace_.  The _dahn client_ is implemented in Typescript and provides the human experience of the MAP prototype for all three hApps. Each hApp can be thought of as a _microservice_ that is implemented in Rust and both executes in and exposes a WASM API to the **[Holochain Conductor](https://developer.holochain.org/concepts/2_application_architecture/#conductor)**. The conductor mediates communication between clients and hApps and also coordinates sharing and replication of persistent data across the holochain _distributed hash table_ (dht) for each hApp.  

The DAHN Client calls services exposed by the _Holochain Conductor_ via websockets rpc (ref?). The Conductor can notify the DAHN Client of state changes and other events via [holochain signals](https://developer.holochain.org/concepts/9_signals/).

The prototype architecture reflects holochain structural conventions. Each hApp's server code is partitioned into `integrity` zomes (that provide data model definition and validation rules) and _coordinator_ zomes that provide functional logic for controllers and data store managers. 

The `integrity` zomes' `model` package contains the Rust definitions for the objects comprising the data model layer for the hApp. For now, these structs are exposed directly. In the future, we may choose to encapsulate these data model elements behind an API layer that exposes internal state only through trait fns. 

`Coordinator` zomes feature a strong separation between _API_ (defined as Rust traits) and _implementation_. Both callers and implementers of coordinator API's depend upon the `api` package. Nothing should ever depend on `impl` packages. This both encapsulates implementation choices and avoids circular package dependencies.

# Presentation Tier Design

Ultimately, the _MAP Presentation Tier_ will be delivered via [DAHN](https://app.gitbook.com/s/-Mgr-A9gty1QVUBTbFyp/dahn-human-experience-of-the-map). But DAHN depends upon robust _Metaspace_ and _HolonSpace_ capabilities that don't yet exist. For now, we need to bootstrap some elements that will eventually be replaced by DAHN. 

Nevertheless, the prototype offers the opportunity to begin to flesh out some DAHN elements:
* _**DAHN Visualizers**_ -- DAHN specifies six types of _visualizers_: _Canvas_, _Action_, _Node_, _Property_, _Graph_ and _Collection_. The wireframes for the Prototype suggest that the first four of these six types of visualizers will be needed. Therefore, initial (basic) implementations of _Canvas_, _Action_, _Node_ and _Property_ visualizers should be developed in the prototype. 

* _**Design System**_. A minimalist _design system_ based on [Material 3](https://m3.material.io) will be used for the prototype. A `DesignSystem` class will be used to store elements of the design system.

* _**Visualizer Object Model**_ -- 

## Presentation Tier Design Tradeoffs

* _**Favor working code over "reach" features.**_ For the prototype, an overarching goal is to get _something_ working as soon as possible. We will learn a ton about both the problem and solution options by just getting stuff working. Subsequent iterations can then incrementally add functionality. Of course, this means that periodic re-factoring of the code will be needed and is to be expected. That's OK. 
* _**Dynamic Visualizer Selection**_. The core of the DAHN design is a _visualizer selector function_ that dynamically selects visualizers at runtime. This is an essential capability that it is important to design carefully. So exploring this design space early will be valuable in guiding on-going design. However, the prototype will initially be built using a static set of visualizers. The intent is to support a very basic selector function (with simplistic, perhaps hard-coded, rules) for choosing visualizers. 
* _**Explicit vs. Continuous Saves.**_
Many commercial apps now support a _continuous save_ feature that protects people against lost work resulting from forgetting to frequently hit the SAVE button. This is really effective at lessening frustration -- especially for apps supporting complex, open-ended work like text editing, graphical design, etc. However, the prototype use cases offer fairly small, discrete units of work (creating/updating a `TypeDescriptor`). Furthermore, supporting _continuous save_ requires a fair amount of mechanism. And the prototype persistence mechanism (holochain) is not well suited to lots of small stores (e.g, after every keystroke). Therefore, the prototype design will adopt an _explicit save_ approach. In other words, `TypeDescriptor` information will only be persisted when the human agent hits the `Submit` button following a series of edits.   
* _**Undoable Commands**_. The ability to support undo/redo is an important usability feature that is relatively straightforward to implement if designed in from the outset. Therefore, the prototype will support undo/redo at a command level. Initially, the commands will be relatively coarse-grained. Finer-grained commands (supporting finer-grained undo) can be adopted later, if desired. 
* _**Internationalization.**_ Designing for internationalization is out of scope for the initial prototype.  
* _**Accessibility**_. Designing for accessibility is out of scope for the initial prototype.  
* _**[Responsive Web Design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design)**_. Responsive design is out of scope for the initial prototype.
* _**[Material 3 Design](https://m3.material.io)**_ is specified for DAHN and its use is preferred for the prototype. However, Material 3 components are not scheduled for release until late 2022, so Material 2 is the fall back.  
* _**[Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components)**_ is specified for DAHN and its use is preferred for the prototype.  
* _**[Design Tokens](https://m3.material.io/foundations/design-tokens/overview)**_ -- are specified for DAHN and their use is preferred for the prototype.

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