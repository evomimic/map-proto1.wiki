# Introduction

The intent of this document is to specify the design of the Metaspace component of the MAP architecture to sufficient detail to drive implementation. 

# CUD Operations
This section specifies the _create_, _update_ and _delete_ behaviors offered by the Metaspace. These behaviors are heavily influenced by the adoption and enforcement of the **_version-on-update_** principle. Under this principle, the external view of all TypeDescriptors is of an immutable object. TypeDescriptors are never updated in place. Instead, a new version of the TypeDescriptor is created. Following this principle in concert with the [pull-rather-than-push](https://app.gitbook.com/s/-Mgr-A9gty1QVUBTbFyp/core-principles-of-the-map#pull-rather-than-push) principle, simplifies the orderly evolution of TypeDescriptors without breaking code that depends upon a particular version of a TypeDescriptor. Objects that depend upon a particular version of a TypeDescriptor can choose to upgrade to the new version at a time that works best for them. 

## Semantic Versioning
The Metaspace adapts the [semantic versioning](https://semver.org) approach initially created to manage API evolution to support schema evolution (i.e., TypeDescriptor evolution). Per the _semver_ summary:
> Given a version number MAJOR.MINOR.PATCH, increment the:

> * MAJOR version when you make incompatible API changes  
> * MINOR version when you add functionality in a backwards compatible manner  
> * PATCH version when you make backwards compatible bug fixes  

> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.


Versions are chained in a linear linked list. In the initial design, branching is not supported. This restriction may be relaxed to allow branching and merging in later releases.

create
create ... from
derive ... from
deprecate
deactivate
archive
delete
 



