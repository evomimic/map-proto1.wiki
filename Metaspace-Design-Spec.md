# Introduction

The intent of this document is to specify the design of the **_Metaspace_** component of the MAP architecture to sufficient detail to drive implementation. 

# Metaspace Governance 

Governance of the evolution of a Metaspace involves three related challenges:
1. Allowing concurrent updates to a Metaspace by multiple cell agents, with [Strong Eventual Consistency (SEC)](https://en.wikipedia.org/wiki/Eventual_consistency)
1. Allowing orderly uptake of new versions of `TypeDescriptors` by components that depend upon those `TypeDescriptors` (e.g, Visualizers and IAA)
1. Enabling Metaspace stewards to manage the _health_ of the Metaspace (avoiding epistemic pollution of the commons)

## Concurrent Updates

The first challenge (_concurrent updates_) is addressed by designing `TypeDescriptors` as [Conflict-free Replicated Datatypes (CRDTs)](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type#References). This allows concurrent, decentralized, independent updates to a Metaspace to achieve SEC without the need for a replica coordination function (like, Paxos, 2-Phase Commit, or Counter-Signing).

## Orderly Uptake of New Versions

`TypeDescriptors` contain the information DAHN Visualizers require in order to present and allow interaction with MAP Holons and provide a common vocabulary for defining the _Information Access Agreements_ (IAA) that form a part of _Service Offers_ and _Agreements_. Thus, changing the definition of a `TypeDescriptor` could break existing visualizers and/or _Information Access Agreements_.

This challenge is addressed by adopting the combination of a _**Version-on-Update principle**_ and _**semantic versioning**_. 

Under the _version-on-update_ principle, the external view of all `TypeDescriptors` is of an immutable object. `TypeDescriptors` are never updated in place. Instead, a new version of the `TypeDescriptor` is created. Objects that depend upon a particular version of a `TypeDescriptor` continue to refer to the prior version, thus **_Metaspace updates should never break existing code_**. Components that depend upon one or more TypeDescriptors and are free to decide the best time to upgrade to the new version (within certain constraints related to deprecation and tombstoning as described below).

The [semantic versioning](https://semver.org) approach was initially created to manage API evolution. The Metaspace design adapts this approach to support schema evolution (i.e., TypeDescriptor evolution). Per the _semver_ summary:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> * MAJOR version when you make incompatible API changes  
> * MINOR version when you add functionality in a backwards compatible manner  
> * PATCH version when you make backwards compatible bug fixes  

The use of semantic versioning makes it easier for components that depend upon a TypeDescriptor version to decide when to update to a newer version. If the newer version shares the same MAJOR version is the current version, then it should be possible to update to the newer version without anything breaking. 

## Metaspace Stewardship

It is useful to think of a Metaspace as circumscribing an ecosystem of shared services and visualizers. Uncontrolled evolution of `TypeDescriptors` could result in unnecessary proliferation of nearly identical `TypeDescriptors`. This works  against reuse of Visualizers or Agreement templates. For example, suppose a developer created a great visualizer for a _Book_ Holon Type. Then imagine if new _Book_ Holon Types were independently defined (i.e., not as new _versions_ of the existing _Book_ Holon Type but as independent Holon Types). The Book Visualizer wouldn't work with the new Book Holon Type. Or, suppose were multiple properties provided for a Book Holon Type that all basically stored the book's title? 
 
In effect, the set of `TypeDescriptors` can be thought of as a shared resource that benefits from stewardship. For this reason, the MAP treats Metaspaces as a _**commons**_. This means that Type Descriptors are seen as resources that are stewarded by a set of agents following a set of both formal and informal governance practices.

The third challenge is addressed by offering a [git](https://en.wikipedia.org/wiki/Git)-like approach to staging updates for release. Metaspace stewards can initially make updates within a private metaspace. Stewards can pull these updates into a pre-release branch in the shared Metaspace. On this branch, stewards can ensure conformance to governance policies (e.g., by merging duplicate _TypeDescriptors_) before pulling updates to a release branch. 

In the initial design, branching is not supported. This restriction may be relaxed to allow branching and merging in later releases (e.g., by following something like the [semantic branching model](https://dev-cafe.github.io/branching-model/)).

# CUD Operations
This section specifies the _create_, _update_ and _delete_ behaviors offered by the Metaspace. These behaviors are heavily influenced by the need to support the _version-on-update principle_ and `TypeDescriptors` as _CRDTs_. 

## TypeDescriptor Lifecycle

Each TypeDescriptor version goes through the following lifecycle process:

_**new**_ -> **built** -> **committed** -> **pre-release** -> **released** -> **deprecated** -> **tombstoned** -> **deleted**

_new_: TypeDescriptors are initially constructed using TypeDescriptorBuilders. So, technically, the _new_ state is never assigned to a TypeDescriptor itself.

_built_: When a TypeDescriptor is created from its associated Builder, it acquires the _built_ state. 

_committed_:

_pre-release_:

_released_:

_deprecated_: This signals intent to no longer support this (and earlier) versions of the `TypeDescriptor`. The descriptor can still be accessed, so components that reference this descriptor will continue to work. A `DeprecationPolicy` specifies the minimum timeframe until the descriptor is _tombstoned_ (at which point, attempts to access the descriptor will fail). 

_tombstoned_ 

_deleted_

_deprecated_ 


TODO: add descriptions for each state and the triggers for each transition

## Object Identity
There are (at least) two ways that each version of a TypeDescriptor can be identified. 
1. `uuid`. This identifier is assigned at the time the TypeDescriptor version is committed.
1. `tid` + `version`. Where `tid` is a unique identifier that is assigned when the first version of a `TypeDescriptor` is created and `version` is the semantic version assigned to that `TypeDescriptor` version. Within the version history of a `TypeDescriptor`, the `tid` remains the same -- that's how you know they are all versions of the same `TypeDescriptor`. For reasons clarified below, the correct semantic version to assign to a version cannot, in general, be known at the time the `TypeDescriptor` is committed. Since TypeDescriptors are immutable they cannot be updated later when their correct semantic version is determined. This means that `version` cannot be a property of the `TypeDescriptor` itself. Instead, each `TypeDescriptor` has an associated `SemanticVersionTree` that associates semantic versions to stored `TypeDescriptor` versions (identified by their `uuid`).

## Builder Pattern
The [Builder Pattern](https://rust-unofficial.github.io/patterns/patterns/creational/builder.html) is leveraged to allow the components of a `TypeDescriptor` to be incrementally added and modified during the creation process using a separate `TypeDescriptorBuilder` type. The `TypeDescriptorBuilder` can be thought of as a staging object that allows incremental definition of the various aspects of a `TypeDescriptor`. Once the `TypeDescriptorBuilder` has been updated to reflect the desired state, it can be used to create a new version of a `TypeDescriptor`. This approach enables creation flexibility while also allowing the attributes of `TypeDescriptor` to be specified as immutable to enforce the _version-on-update _principle. 

## Semantic Version Propagation
As specified in the [Metaspace Ontology](https://github.com/evomimic/map-proto1/tree/main/ontology), some descriptors may contain other descriptors. For example, `HolonDescriptors` contain `CompositeDescriptors` which contain `DependentTypeDescriptors`. These relationships can be thought of as a forming a hierarchy. To update a leaf descriptor (e.g., changing the attributes of a `PropertyDescriptor`), a new version of that leaf descriptor must be created. A new version of its parent must also be created that references the new leaf. This process is followed transitively to the root of the hierarchy. To avoid version proliferation, sets of changes can be grouped together into a `CommitBundle`. All of the changes within a single `CommitBundle` are applied atomically -- i.e., either all changes are committed or none are.

## Semantic Version Determination

As updates are made to a `TypeDescriptorBuilder`, each change is marked as `breaking`, `non-breaking` or `bug-fix`. The exact rules for doing so are specified below.  At the point of committing the changes for a `TypeDescriptorBuilder`, if any breaking changes have been made to an object or any of its descendants, we know the MAJOR release number needs to incremented (and the MINOR number reset to zero). If only non-breaking changes are made, only the MINOR version needs to be incremented. However, the PATCH number is essentially a monotonically increasing counter. Given the possibility that multiple independent updates (i.e., version creates) can be happening in parallel, we don't know in which order those updates may eventually be applied. In other words, the PATCH number cannot, in general, be determined until AFTER the TypeDescriptor version has reached an eventually consistent state. 


## Functions

`create`  -- creates a new `TypeDescriptorBuilder` of a specified type. When committed, a new `tid` is generated for the new TypeDescriptor and its initial version number is assigned.

`clone ... from`  -- creates a new `TypeDescriptorBuilder` from an existing `TypeDescriptor`. The new `TypeDescriptor` created as a result of committing this `TypeDescriptorBuilder` will have its own `tid` and version history. It retains no relationship to the `TypeDescriptor` from which it was cloned.

`derive ... from` -- creates a new `TypeDescriptorBuilder` from an existing `TypeDescriptor`. The new `TypeDescriptor` created as a result of committing this `TypeDescriptorBuilder` is considered to be a new version of the `TypeDescriptor` from which it was derived. It retains  the same `tid` as its predecessor. 

    NOTES: 

    * If derive...from is invoked on a TypeDescriptor that has a parent, derive_from is first invoked on its parent. This process continues transitively until a TypeDescriptor is reached that does not have a parent (see [Semantic Version Propagation](#semantic-version-propagation)).

`commit` -- commits the changes staged in a TypeDescriptorBuilder (sub-)hierarchy. Commit can be applied at any level of the TypeBuilderHierarchy. If commit is applied to a non-leaf TypeDescriptorBuilder, commits are applied bottoms-up.

`cancel` -- abandons the changes for a version. 

### Deleting Type Descriptor Versions
TypeDescriptor versions cannot be deleted directly. 

Versions must first be deprecated, signaling the intent to no longer support this version. An associated DeprecationPolicy spells out the exact semantics. Typically, this would include:
* a timeframe for when 

To preserve CRDT semantics, this requires some additional data structures.
* DeprecatedVersionList -- 
`deprecate` -- To preserve CRDT semantics, a separate monotonically growing list of deprecation tags is maintained for each descriptor. Thus, invoking deprecate 
`tombstone`  
`archive`  
`delete`  
 


## Rules for Classifying Changes as Breaking, Non-Breaking, or Bug-Fix


 


