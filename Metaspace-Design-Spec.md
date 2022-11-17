# Introduction

The intent of this document is to specify the design of the **_Metaspace_** component of the MAP architecture to sufficient detail to drive implementation. 

A Metaspace consists of:
* a set of `branches` for managing evolution of `TypeDescriptors`
* an **_ontology_** for defining `TypeDescriptors` (i.e., a meta-ontology)
* a set of _**agents**_, some of whom have a _stewardship role_ with respect to the Metaspace
* a set of _**services**_ for managing and querying the `TypeDescriptors` in the Metaspace
* a set of _**governance rules**_ that define the protocols, values and norms for managing the Metaspace. Some of these rules may be parameterized by metaspace level `settings`.

# Metaspace Governance

Metaspaces provide the descriptions for the self-describing active holons that comprise the foundation of all MAP objects. It is useful to think of a metaspace as circumscribing an ecosystem of shared services and visualizers. `TypeDescriptors` contain the information _DAHN Visualizers_ require in order to present and allow interaction with MAP Holons and provide a common vocabulary for defining the _Information Access Agreements_ that form a part of service offers and agreements.  Uncontrolled change to existing `TypeDescriptor` definitions could break existing visualizers and/or _Information Access Agreements_. Uncontrolled proliferation of `TypeDescriptors` could result in unnecessary proliferation of nearly identical TypeDescriptors that works against reuse of Visualizers or Agreement templates. For exampe, imagine if 28 different Book Holon Types were defined. Or, their were 17 different bookTitle properties provided for a Book Holon Type. In effect, proliferation of nearly identical TypeDescriptors tends to fragment the MAP community into different siloes.

Thus, the set of `TypeDescriptors` can be thought of as a shared resource that benefits from stewardship. For this reason, the MAP treats metaspaces as an epistemic commons. A commons is:

>"A social system for the long-term stewardship of resources that preserves shared values and community identity.” (excerpt from [Think Like a Commoner](https://www.thinklikeacommoner.com) by David Bollier.

Metaspace governance embodies the protocols, values and norms of the social system via a combination of careful design and both automated and manual governance actions. Specifically, it is intended to support the following goals:
1. Allow concurrent updates to the metaspace by multiple metaspace stewards.
1. Support the controlled evolution of the metaspace in a way that both fosters innovation and protects components that depend on `TypeDescriptors` (e.g., _Information Access Agreements_ and _DAHN Visualizers_) against the disruptive effects of change.
1. Ensure the health of the metaspace (e.g., avoid polluting the metaspace by proliferating nearly identical `TypeDescriptors`)

To address these goals, the design segregates _**updates**_ from _**releases**_. Only _released_ `TypeDescriptor` versions can be used by metaspace clients. _**Semantic versioning**_ of `TypeDescriptors` allows _breaking changes_ to be distinguished from _warning_changes_ and _non-breaking changes_. This helps clients of a `TypeDescriptor` decide when and how to adopt a new released version of a `TypeDescriptor`. Examples of _breaking changes_ include removing a TypeDescriptor, a property from a holon type, or a relationship, or strengthening a constraint (e.g., increasing the minimum length or decreasing the maximum length of a property). Weakening a constraint (e.g., reducing the minimum length or increasing the maximum length) are not considered breaking changes because any existing data that satisfies the prior constraint will also satisfy the weakened state. But it is possible that some code could have been written that assumes the prior constraint. For example, a visualizer may layout a property visualizer under the assumption its max length is 100 bytes. If the max length constraint is increased to 500 bytes, the layout may no longer work. For this reason, weakening a constraint is considered a "warning_change". Existing data will continue to be valid, but some code may exhibit unexpected behavior. 

Updates to metaspaces (e.g., adding new `TypeDescriptors` or adding new versions of existing `TypeDescriptors`) are likely to be relatively rare operations performed by a relatively small number of stewards working collaboratively. The design allows these updates to happen in parallel. This leads to the potential for two (or more) stewards to make updates to the same `TypeDescriptors`. There are different strategies for dealing with this possibility:
1. Pessimistic Concurrency Control (e.g., via [2-Phase Commit](https://martinfowler.com/articles/patterns-of-distributed-systems/two-phase-commit.html) or [Paxos](https://martinfowler.com/articles/patterns-of-distributed-systems/paxos.html))
1. [Optimistic](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) or [Multi-Version](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) Concurrency Control with rollbacks when a conflicting update is discovered
1. Conflict-Free Replicating Data Type ([CRDT's](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type#G-Set_(Grow-only_Set))) with automatic resolution of potential conflicts, e.g., via Last-Write-Wins (LWW) 

The approach proposed here is a variant of CRDT/LWW. Potentially conflicting updates are automatically-resolved via LWW, but non-accepted updates are retained so that they can be manually merged by stewards later. Each update a steward makes is treated as a proposal and all proposals are provisionally accepted. Instead of algorithmically picking a winner, the stewards hhow to resolve potentially conflicting proposals. 

On the other hand, _**usage**_ of `TypeDescriptors` (e.g., by _Information Access Agreements_ and/or _DAHN Visualizers_) is considered to be widespread. The cost of adopting a new version of a `TypeDescriptor` can be expensive, especially if the new version includes a **_breaking change_** (BR). Therefore, `TypeDescriptors` are assumed to go through a lifecycle process that includes reviewing proposed updates before releasing them.

# Private and Shared Metaspaces

MAP will support (eventually) _private_ (to a person) and _shared_ (across multiple people) metaspaces. This allows sets of changes to be tried out privately before committing them to the shared metaspace. This concept is similar to local and remote repositories in git. 
Each metaspace has its own DHT and associated agents. Agents have one of the following roles:

* steward -- can read existing versions, create new versions, and resolve conflicts between versions of `TypeDescriptors`
* reader -- can only read, but not create or update, metaspace information


# Prototype Architecture
<img width="612" alt="image" src="https://user-images.githubusercontent.com/17620758/200671505-9c94e13c-e515-4b48-8f3b-ccd9432e2b15.png">


The MAP Prototype is based on a three-tiered architecture:
* The **Presentation Tier** is responsible for presenting and directly interacting with human agents. It is implemented in Typescript.
* The **Mid-Tier** is responsible for managing use case flows, providing requested information to the _Presentation Tier_, staging of updates, controlling command execution (including maintaining the undo/redo stacks), and submitting requests to the _Persistence Tier_ to create, retrieve, and update persistent data. It is implemented in Rust and provides a WASM API to the _Presentation Tier_. It depends on the _Persistence API_ provided by the _Persistence Tier_.
* The **Persistence Tier** is responsible for permanently storing information within a holochain DHT. It is implemented in Rust and offers a _Persistence API_ to the _Mid-Tier_.

Design considerations and patterns for each tier are described in the following sections.

# Presentation Tier Design

Ultimately, the _MAP Presentation Tier_ will be delivered via [DAHN](https://app.gitbook.com/s/-Mgr-A9gty1QVUBTbFyp/dahn-human-experience-of-the-map). But DAHN depends upon robust _Metaspace_ and _HolonSpace_ capabilities that don't yet exist. For now, we need to bootstrap some elements that will eventually be replaced by DAHN. 

Nevertheless, the prototype offers the opportunity to begin to flesh out some DAHN elements:
* _**DAHN Visualizers**_ -- DAHN specifies six types of _visualizers_: _Canvas_, _Action_, _Node_, _Property_, _Graph_ and _Collection_. The wireframes for the Prototype suggest that the first four of these six types of visualizers will be needed. Therefore, initial (basic) implementations of _Canvas_, _Action_, _Node_ and _Property_ visualizers should be developed in the prototype. 

* _**Design System**_. A minimalist _design system_ based on [Material 3](https://m3.material.io) will be used for the prototype. A `DesignSystem` class will be used to store elements of the design system.

* _**Visualizer Object Model**_ -- 

## Presentation Tier Design Tradeoffs

* _**Favor working code over reach features.**_ For the prototype, an overarching goal is to get _something_ working as soon as possible. We will learn a ton about both the problem and solution options by just getting stuff working. Subsequent iterations can then incrementally add functionality. Of course, this means that periodic re-factoring of the code will be needed and is to be expected. That's OK. 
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

## CUD Operations
This section specifies the _create_, _update_ and _delete_ behaviors offered by the Metaspace. These behaviors are heavily influenced by the adoption and enforcement of the **_version-on-update_** principle. Under this principle, the external view of all `TypeDescriptors` is of an immutable object. `TypeDescriptors` are never updated in place. Instead, a new version of the `TypeDescriptor` is created. Following this principle in concert with the [pull-rather-than-push](https://app.gitbook.com/s/-Mgr-A9gty1QVUBTbFyp/core-principles-of-the-map#pull-rather-than-push) principle, simplifies the orderly evolution of `TypeDescriptors` without breaking existing code that depends upon a `TypeDescriptor`. Objects that depend upon a particular version of a `TypeDescriptor` continue to refer to the prior version and are free to decide the best time to upgrade to the new version (within certain constraints as described below). 

## Object Identity
Every `TypeDescriptor` is identified by an immutable type identifier (`tid`) that is assigned when the (first version) of the TypeDescriptor is created. Each version of a `TypeDescriptor` is identified an immutable object identifier (`_id`). Additionally, each version of a `TypeDescriptor` can be tagged with a unique _semantic version number_. This tag is assigned as part of the synchronization process (described below). Within the version history of a `TypeDescriptor`, the `tid` remains the same.

## Builder Pattern
The [Builder Pattern](https://rust-unofficial.github.io/patterns/patterns/creational/builder.html) is leveraged to allow the components of a `TypeDescriptor` to be incrementally added and modified during the creation process using a separate `TypeDescriptorBuilder` type. The `TypeDescriptorBuilder` can be thought of as a staging object that allows incremental definition of the various aspects of a `TypeDescriptor`. Once the `TypeDescriptorBuilder` has been updated to reflect the desired state, it can be used to create a new version of a `TypeDescriptor`. This approach enables creation flexibility while also allowing the attributes of `TypeDescriptor` to be specified as immutable to enforce the _version-on-update _principle. 

The builder object also tracks the changes made to the object under construction and summarizes them into a _breaking_ _warning_ or _non-breaking_ state variable (as described in the next section). At commit, this variable is used to determine the semantic version number to assign to the immutable built version.

## Rules for Classifying Changes as _Breaking_, _Warning_, or _NonBreaking_

As updates are made to a `TypeDescriptorBuilder`, each change is marked as `breaking`, `non-breaking` or `bug-fix`. The exact rules for doing so are specified below.  At the point of committing the changes for a `TypeDescriptorBuilder`, it calculates the semantic version. If any breaking changes have been made to an object or any of its descendants, the MAJOR release number is incremented. If only non-breaking changes are made, the MINOR version is incremented. Otherwise, the PATCH number is incremented.

### Breaking Changes
* Deleting a `TypeDescriptor` (i.e., adding a `TypeDescriptor` to the `DeletedTypeDescriptor` list)  (NOTE: `Released` `TypeDescriptors` must be first be `Deprecated` before they may be `Deleted`)
* Adding a property to `identifying_properties`
* Removing a property from `identifying_properties`
* Strengthening a Property constraint (e.g., decreasing max_length or max_items) because this my cause existing data to become invalid.
### Warning Changes
* Weakening a Property constraint (e.g., increasing max_length or max_items). Such changes shouldn't break existing data, but they may change assumptions on which existing code is based. For example, a Visualizer may make assumptions about the maximum length of a property value in the overall layout of a node. If that maximum length is increased, this doesn't change the length of any existing data. But it allows new values to be assigned to that property that violate the Visualizer's assumption about length.
### Non-Breaking Changes
* Adding a new `TypeDescriptor`
* Adding a `TypeDescriptor` to the `DeprecatedTypeDescriptor` list.
* Adding a new Property to a TypeDescriptor



## Semantic Versioning
The Metaspace adapts the [semantic versioning](https://semver.org) approach initially created to manage API evolution to support schema evolution (i.e., `TypeDescriptor` evolution). Per the _semver_ summary:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> * MAJOR version when you make incompatible API changes  
> * MINOR version when you add functionality in a backwards compatible manner  
> * PATCH version when you make backwards compatible bug fixes  

> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

Each `TypeDescriptor` is assigned a _semantic version number_. Within each Metaspace branch, versions are chained in a linear linked list and each component of the semantic version number is incremented monotonically. Because stewards are allowed to operate concurrently, more than one agent could attempt to contribute the next version. The method for handling these conflicts is described below. 

### Build Top Down
As specified in the [Metaspace Ontology](https://github.com/evomimic/map-proto1/tree/main/ontology), some descriptors may contain other descriptors. For example, `HolonDescriptors` contain `CompositeDescriptors` which contain `DependentTypeDescriptors`. These relationships can be thought of as a forming a hierarchy. Updates are applied from the root down (HolonTypeDescriptor) down. 
To edit a HolonTypeDescriptor, first derive a new HolonTypeDescriptorBuilder To update a leaf descriptor (e.g., changing the attributes of a `PropertyDescriptor`, a new version of that descriptor must be created. A new version of its parent must also be created that references the new leaf. This process is followed transitively to the root of the hierarchy. To avoid version proliferation, sets of changes can be grouped together into a `CommitBundle`. All of the changes within a single `CommitBundle` are applied atomically -- i.e., either all changes are committed or none are.

## Conflict Resolution



## Functions provided by `DescriptorBuilder` trait.   

`create(metaspace_id, branch_id, type): TypeDescriptorBuilder`  -- creates a new `TypeDescriptorBuilder` of a specified type, on the specified branch within the specified metaspace. When committed, a new `tid` is generated for the new TypeDescriptor and its initial version number is assigned.

`clone(metaspace_id, branch_id, descriptor)`  -- creates a new `TypeDescriptorBuilder` specified branch within the specified metaspace from an existing version of `descriptor`. The new `TypeDescriptorBuilder` will have its own `tid` and version history. It retains no relationship to the `TypeDescriptor` from which it was cloned. Note that cloning does a deep copy.

`derive(metaspace_id, branch_id, descriptor) ...creates a new `TypeDescriptorBuilder` on the specified branch within the specified metaspace from an existing `TypeDescriptor`. The TypeDescriptorBuilder retains a reference to the version it was derived from (referred to as its _predecessor_). It retains  the same `tid` as its predecessor but is assigned a new semantic version. Note that derive does not create Builders for its children. So, for example, a upon derive or a HolonTypeDescriptor version, the HolonTypeBuilder will still reference the child `properties` CompositeTypeDescriptor and `identifing_properties` list.

`build` -- applies the changes staged in a `TypeDescriptorBuilder` (sub-)hierarchy. `build` should be invoked at he root level of the TypeBuilder Hierarchy. It is during the build process that semantic version numbers are derived based on the set of changes accumulated prior to the build. For this reason, builds are applied bottoms-up.

`cancel` -- abandons the changes for a version. 

`deprecate` -- a version of a TypeDescriptor can be marked as deprecated. This signals intent to no longer support this (and earlier) versions of the TypeDescriptor. A DeprecationPolicy  

`deactivate`  

`archive`  

`delete`  
  

### Functions provided by HolonDescriptorBuilder trait  
`addProperty` -- adds a new property to the properties list for a HolonDescriptorBuilder -- first deriving the properties composite if this is the first property being added to this HolonDescriptorBuilder

`removeProperty` -- marks a property as removed

`makeIdentifying` -- adds an existing property to the list of identfying_properties -- returns Some/Error enum.

`makeNotIdentifying` -- removes a property from the list of identifying properties  -- returns Some/Error enum.


## Usage of the Persistence Tier



# Persistence Tier Design

The prototype will use **_holochain_** as its persistent storage mechanism. In the future, we may abstract the choice of storage technology away by leveraging the [AD4M API's](https://ad4m.dev). 



TODO (the following will be removed once they have been reflected in github issues/stories) 
1. Define `MetaspaceState` struct (containing `branches` and _policies_)
1. Define `Metaspace` Trait with operations for adding (and merging?) branches and editing Metaspace policies
1. Define `BranchState` struct (containing branch metadata and `TypeDescriptors`)
1. Define 'Branch' Trait (supporting create of new `TypeDescriptors`, adding a versions of a `TypeDescriptor`, ...)
1. Update `TypeDescriptorHeader` to set `_id` as the unique id for each specific version of a type and `tid` to refer to the shared type id.
1. Update definition of 'HolonTypeDescriptor' so that all properties are defined in the single Composite. The `identifying_properties` attribute should just reference the subset of those properties that are considered identifying. Note the definition of ALL properties (whether identifying or not) are specified in the `properties` attribute.
1. Add struct definitions for the SemanticVersion link
1. Add struct definitions for the Conflict link
1. Add struct definitions for the Predecessor link 
1. Add trait functions for relationships
1. Define Builder structs for each of the base TypeDescriptor types defined in the ontology
1. Define TypeBuilder trait with 








 


