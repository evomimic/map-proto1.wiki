# Introduction

The intent of this document is to specify the design of the **_Metaspace_** component of the MAP architecture to sufficient detail to drive implementation. 

A Metaspace consists of:
* a set of `branches` for managing evolution of `TypeDescriptors`
* a set of `TypeDescriptors` of various kinds
* an **_ontology_** for defining TypeDescriptors (i.e., a meta-ontology)
* a set of _**agents**_, some of whom have a _stewardship role_ with respect to the Metaspace
* a set of _**services**_ for managing and querying the TypeDescriptors in the Metaspace
* a set of _**governance rules**_ that define the protocols, values and norms for managing the Metaspace. Some of these rules may be parameterized by metaspace level `settings`.

# Metaspace Governance

Metaspaces provide the descriptions for the self-describing active holons that comprise the foundation of all MAP objects. It is useful to think of a metaspace as circumscribing an ecosystem of shared services and visualizers. `TypeDescriptors` contain the information _DAHN Visualizers_ require in order to present and allow interaction with MAP Holons and provide a common vocabulary for defining the _Information Access Agreements_ that form a part of service offers and agreements.  Uncontrolled change to existing `TypeDescriptor` definitions could break existing visualizers and/or _Information Access Agreements_. Uncontrolled proliferation of `TypeDescriptors` could result in unnecessary proliferation of nearly identical TypeDescriptors that works against reuse of Visualizers or Agreement templates. For exampe, imagine if 28 different Book Holon Types were defined. Or, their were 17 different bookTitle properties provided for a Book Holon Type. In effect, proliferation of nearly identical TypeDescriptors tends to fragment the MAP community into different siloes.

Thus, the set of `TypeDescriptors` can be thought of as a shared resource that benefits from stewardship. For this reason, the MAP treats metaspaces as an epistemic commons. A commons is:

>"A social system for the long-term stewardship of resources that preserves shared values and community identity.” (excerpt from [Think Like a Commoner](https://www.thinklikeacommoner.com) by David Bollier.

Metaspace governance embodies the protocols, values and norms of the social system via a combination of careful design and both automated and manual governance actions. Specifically, it is intended to support the following goals:
1. Allow concurrent updates to the metaspace by multiple metaspace stewards.
1. Support the controlled evolution of the metaspace in a way that both fosters innovation and protects components that depend on `TypeDescriptors` (e.g., _Information Access Agreements_ and _DAHN Visualizers_) against the disruptive effects of change.
1. Ensure the health of the metaspace (e.g., avoid polluting the metaspace by proliferating nearly identical `TypeDescriptors`)

To address these goals, the design segregates _**updates**_ from _**releases**_. Only _released_ `TypeDescriptor` versions can be used by metaspace clients.

Updates to metaspaces (e.g., adding new `TypeDescriptors` or adding new versions of existing `TypeDescriptors`) are considered to be relatively rare operations performed by a relatively small number of stewards working collaboratively. The design allows these updates to happen in parallel. This leads to the potential for two (or more) stewards to make updates to the same `TypeDescriptors`. There are different strategies for dealing with this possibility:
1. Pessimistic Concurrency Control (e.g., via [2-Phase Commit](https://martinfowler.com/articles/patterns-of-distributed-systems/two-phase-commit.html) or [Paxos](https://martinfowler.com/articles/patterns-of-distributed-systems/paxos.html))
1. [Optimistic](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) or [Multi-Version](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) Concurrency Control with rollbacks when a conflicting update is discovered
1. Conflict-Free Replicating Data Type ([CRDT's](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type#G-Set_(Grow-only_Set))) with automatic resolution of potential conflicts, e.g., via Last-Write-Wins (LWW) 

The approach proposed here is a variant of CRDT/LWW. Potentially conflicting updates are automatically-resolved via LWW, but non-accepted updates are retained so that they can be manually merged by stewards later. Each update a steward makes is treated as a proposal and all proposals are provisionally accepted. Instead of algorithmically picking a winner, the stewards hhow to resolve potentially conflicting proposals. 

On the other hand, _**usage**_ of `TypeDescriptors` (e.g., by _Information Access Agreements_ and/or _DAHN Visualizers_) is considered to be widespread. The cost of adopting a new version of a `TypeDescriptor` can be expensive, especially if the new version includes a **_breaking change_** (BR). Therefore, `TypeDescriptors` are assumed to go through a lifecycle process that includes reviewing proposed updates before releasing them.

# Private and Shared Metaspaces

MAP will support (eventually) private (to a person) and shared (across multiple people) metaspaces. This allows sets of changes to be tried out privately before committing them to the shared metaspace. This concept is similar to local and remote repositories in git. 
Each metaspace has its own DHT and associated agents. Agents have one of the following roles:

* steward -- can read existing versions, create new versions, and resolve conflicts between versions of TypeDescriptors
* reader -- can only read, but not create or update, metaspace information

# CUD Operations
This section specifies the _create_, _update_ and _delete_ behaviors offered by the Metaspace. These behaviors are heavily influenced by the adoption and enforcement of the **_version-on-update_** principle. Under this principle, the external view of all `TypeDescriptors` is of an immutable object. `TypeDescriptors` are never updated in place. Instead, a new version of the `TypeDescriptor` is created. Following this principle in concert with the [pull-rather-than-push](https://app.gitbook.com/s/-Mgr-A9gty1QVUBTbFyp/core-principles-of-the-map#pull-rather-than-push) principle, simplifies the orderly evolution of `TypeDescriptors` without breaking existing code that depends upon a `TypeDescriptor`. Objects that depend upon a particular version of a `TypeDescriptor` continue to refer to the prior version and are free to decide the best time to upgrade to the new version (within certain constraints as described below). 

## Object Identity
Every `TypeDescriptor` is identified by an immutable type identifier (`tid`) that is assigned when the (first version) of the TypeDescriptor is created. Each version of a TypeDescriptor is identified an immutable version identifier (`version_id`). Additionally, each version of a TypeDescriptor can be tagged with a unique _semantic version number_. This tag is assigned as part of the synchronization process (described below). Within the version history of a `TypeDescriptor`, the `tid` remains the same.

## Builder Pattern
The [Builder Pattern](https://rust-unofficial.github.io/patterns/patterns/creational/builder.html) is leveraged to allow the components of a `TypeDescriptor` to be incrementally added and modified during the creation process using a separate `TypeDescriptorBuilder` type. The `TypeDescriptorBuilder` can be thought of as a staging object that allows incremental definition of the various aspects of a `TypeDescriptor`. Once the `TypeDescriptorBuilder` has been updated to reflect the desired state, it can be used to create a new version of a `TypeDescriptor`. This approach enables creation flexibility while also allowing the attributes of `TypeDescriptor` to be specified as immutable to enforce the _version-on-update _principle. 

The builder object also tracks the changes made to the object under construction and summarizes them into a _breaking_ (BR) or _non-breaking_ (NB) state variable (as described in the next section). At commit, this variable is used to determine the semantic version number to assign to the immutable built version.

## Rules for Classifying Changes as Breaking, Non-Breaking, or Bug-Fix
1. Adding a new `TypeDescriptor`
Adding a `TypeDescriptor` to the `DeprecatedTypeDescriptor` list.

## Semantic Versioning
The Metaspace adapts the [semantic versioning](https://semver.org) approach initially created to manage API evolution to support schema evolution (i.e., `TypeDescriptor` evolution). Per the _semver_ summary:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> * MAJOR version when you make incompatible API changes  
> * MINOR version when you add functionality in a backwards compatible manner  
> * PATCH version when you make backwards compatible bug fixes  

> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

Each `TypeDescriptor` is assigned a _semantic version number_. Within each Metaspace branch, versions are chained in a linear linked list and each component of the semantic version number is incremented monotonically. Because stewards are allowed to operate concurrently, more than one agent could attempt to contribute the next version. The method for handling these conflicts is described below. 

### Semantic Version Propagation
As specified in the [Metaspace Ontology](https://github.com/evomimic/map-proto1/tree/main/ontology), some descriptors may contain other descriptors. For example, `HolonDescriptors` contain `CompositeDescriptors` which contain `DependentTypeDescriptors`. These relationships can be thought of as a forming a hierarchy. To update a leaf descriptor (e.g., changing the attributes of a `PropertyDescriptor`, a new version of that descriptor must be created. A new version of its parent must also be created that references the new leaf. This process is followed transitively to the root of the hierarchy. To avoid version proliferation, sets of changes can be grouped together into a `CommitBundle`. All of the changes within a single `CommitBundle` are applied atomically -- i.e., either all changes are committed or none are.

### Conflict Resolution

As updates are made to a `TypeDescriptorBuilder`, each change is marked as `breaking`, `non-breaking` or `bug-fix`. The exact rules for doing so are specified below.  At the point of committing the changes for a `TypeDescriptorBuilder`, it calculates the semantic version. If any breaking changes have been made to an object or any of its descendants, the MAJOR release number is incremented. If only non-breaking changes are made, the MINOR version is incremented. Otherwise, the PATCH number is incremented.

Initially, the MAP Metaspace will support a FIRST-COMMIT-WINS (FCW) policy. This means thaThe MAJOR+MINOR version numbers identify a Branch.  In the initial design, branching is not supported. This restriction may be relaxed to allow branching and merging in later releases (e.g., by following something like the [semantic branching model](https://dev-cafe.github.io/branching-model/)).  
Because stewards are allowed to operate concurrently, more than one agent could attempt to contribute the next version. The method for handling these conflicts is described below. 



## Functions

`create`  -- creates a new `TypeDescriptorBuilder` of a specified type. When committed, a new `tid` is generated for the new TypeDescriptor and its initial version number is assigned.

`clone ... from`  -- creates a new `TypeDescriptorBuilder` from an existing `TypeDescriptor`. The new `TypeDescriptor` created as a result of committing this `TypeDescriptorBuilder` will have its own `tid` and version history. It retains no relationship to the `TypeDescriptor` from which it was cloned.

`derive ... from` -- creates a new `TypeDescriptorBuilder` from an existing version of a `TypeDescriptor`. The TypeDescriptorBuilder retains a reference to the version it was derived from (referred to as its _predecessor_). It retains  the same `tid` as its predecessor but is assigned a new `version_id`.  

    NOTES: 

    * If derive...from is invoked on a TypeDescriptor that has a parent, derive_from is first invoked on its parent. This process continues transitively until a TypeDescriptor is reached that does not have a parent (see [Semantic Version Propagation](#semantic-version-propagation)).

`commit` -- commits the changes staged in a TypeDescriptorBuilder (sub-)hierarchy. `Commit` can be invoked at any level of the TypeBuilderHierarchy. It is during the commit process that semantic version numbers are derived based on the set of changes accumulated prior to the commit. For this reason, if commit is applied to a non-leaf TypeDescriptorBuilder, commits are applied bottoms-up.

`cancel` -- abandons the changes for a version. 

`deprecate` -- a version of a TypeDescriptor can be marked as deprecated. This signals intent to no longer support this (and earlier) versions of the TypeDescriptor. A DeprecationPolicy  
`deactivate`  
`archive`  
`delete`  
 




 


