# Introduction

The intent of this document is to specify the design of the **_Metaspace_** component of the MAP architecture to sufficient detail to drive implementation. 

# CUD Operations
This section specifies the _create_, _update_ and _delete_ behaviors offered by the Metaspace. These behaviors are heavily influenced by the adoption and enforcement of the **_version-on-update_** principle. Under this principle, the external view of all `TypeDescriptors` is of an immutable object. `TypeDescriptors` are never updated in place. Instead, a new version of the `TypeDescriptor` is created. Following this principle in concert with the [pull-rather-than-push](https://app.gitbook.com/s/-Mgr-A9gty1QVUBTbFyp/core-principles-of-the-map#pull-rather-than-push) principle, simplifies the orderly evolution of `TypeDescriptors` without breaking existing code that depends upon a `TypeDescriptor`. Objects that depend upon a particular version of a `TypeDescriptor` continue to refer to the prior version and are free to decide the best time to upgrade to the new version (within certain constraints as described below). 

## Object Identity
Every `TypeDescriptor` is identified by the combination of `uid` and `version`. Within the version history of a `TypeDescriptor`, the `uid` remains the same.

## Builder Pattern
The [Builder Pattern](https://rust-unofficial.github.io/patterns/patterns/creational/builder.html) is leveraged to allow the components of a `TypeDescriptor` to be incrementally added and modified during the creation process using a separate `TypeDescriptorBuilder` type. The `TypeDescriptorBuilder` can be thought of as a staging object that allows incremental definition of the various aspects of a `TypeDescriptor`. Once the `TypeDescriptorBuilder` has been updated to reflect the desired state, it can be used to create a new version of a `TypeDescriptor`. This approach enables creation flexibility while also allowing the attributes of `TypeDescriptor` to be specified as immutable to enforce the _version-on-update _principle. 

## Semantic Versioning
The Metaspace adapts the [semantic versioning](https://semver.org) approach initially created to manage API evolution to support schema evolution (i.e., TypeDescriptor evolution). Per the _semver_ summary:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> * MAJOR version when you make incompatible API changes  
> * MINOR version when you add functionality in a backwards compatible manner  
> * PATCH version when you make backwards compatible bug fixes  

> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

Versions are chained in a linear linked list. In the initial design, branching is not supported. This restriction may be relaxed to allow branching and merging in later releases (e.g., by following something like the [semantic branching model](https://dev-cafe.github.io/branching-model/)).

### Semantic Version Propagation
As specified in the [Metaspace Ontology](https://github.com/evomimic/map-proto1/tree/main/ontology), some descriptors may contain other descriptors. For example, `HolonDescriptors` contain `CompositeDescriptors` which contain `DependentTypeDescriptors`. These relationships can be thought of as a forming a hierarchy. To update a leaf descriptor (e.g., changing the attributes of a `PropertyDescriptor`, a new version of that descriptor must be created. A new version of its parent must also be created that references the new leaf. This process is followed transitively to the root of the hierarchy. To avoid version proliferation, sets of changes can be grouped together into a `CommitBundle`. All of the changes within a single `CommitBundle` are applied atomically -- i.e., either all changes are committed or none are.

### Semantic Version Determination

As updates are made to a `TypeDescriptorBuilder`, each change is marked as `breaking`, `non-breaking` or `bug-fix`. The exact rules for doing so are specified below.  At the point of committing the changes for a `TypeDescriptorBuilder`, it calculates the semantic version. If any breaking changes have been made to an object or any of its descendants, the MAJOR release number is incremented. If only non-breaking changes are made, the MINOR version is incremented.  




## Functions

`create`  -- creates a new `TypeDescriptorBuilder` of a specified type. When committed, a new `uid` is generated for the new TypeDescriptor and its initial version number is assigned.

`clone ... from`  -- creates a new `TypeDescriptorBuilder` from an existing `TypeDescriptor`. The new `TypeDescriptor` created as a result of committing this `TypeDescriptorBuilder` will have its own `uid` and version history. It retains no relationship to the `TypeDescriptor` from which it was cloned.

`derive ... from` -- creates a new `TypeDescriptorBuilder` from an existing `TypeDescriptor`. The new `TypeDescriptor` created as a result of committing this `TypeDescriptorBuilder` is considered to be a new version of the `TypeDescriptor` from which it was derived. It retains  the same `uid` as its predecessor. The builder determines the appropriate semantic version based on the set of changes tracked by that builder. 

    NOTES: 

    * If derive...from is invoked on a TypeDescriptor that has a parent, derive_from is first invoked on its parent. This process continues transitively until a TypeDescriptor is reached that does not have a parent (see [Semantic Version Propagation](#semantic-version-propagation)).

`commit` -- commits the changes staged in a TypeDescriptorBuilder (sub-)hierarchy. Commit can be applied at any level of the TypeBuilderHierarchy. It is during the commit process that semantic version numbers are derived based on the set of changes accumulated prior to the commit. For this reason, if commit is applied to a non-leaf TypeDescriptorBuilder, commits are applied bottoms-up.

`cancel` -- abandons the changes for a version. 

`deprecate` -- a version of a TypeDescriptor can be marked as deprecated. This signals intent to no longer support this (and earlier) versions of the TypeDescriptor. A DeprecationPolicy  
`deactivate`  
`archive`  
`delete`  
 
## Managing Concurrency
There are various ways of dealing with the fact than more than one person may want to edit a `TypeDescriptor` at the same time:
1. Pessimistic Concurrency Control (locking)
1. Checkout/Checkin (with or without merge resolution)
1. Optimistic Concurrency Control
1. Conflict-Free Replicated Data Types (CRDT's) 

To keep things simple for the prototype (where concurrent access is expected to be rare), the pessimistic approach will be used. When a person attempts to update a `TypeDescriptor` via `derive...from`, the system attempts to get a `write-lock` on the `TypeDescriptor`. If someone else has already holds the `write-lock`, the request fails and the editor gets a message to "Try Again Later". Otherwise, the the lock request is granted and held until the person either `commits` their changes (creating a new version) or `cancels` their update. 

### Locking Granularity

Note that modifying a non-leaf `TypeDescriptor` causes version propagation up its containment hierarchy. Thus, to avoid conflicts, locking should be done at the root level of the hierarchy.

### Implicit Lock Acquisition  

## Rules for Classifying Changes as Breaking, Non-Breaking, or Bug-Fix


 


