This is a placeholder for now. I strongly suspect we will discover a need for some sort of _Holon Reference Model_ in L0. But don't intend to do any detailed design or implementation work until the specific nature of that need surfaces. 

By _Holon Reference Model_ I mean a way for one holon to reference another (analogous to a foreign key in relational databases). Note that this is a more primitive concept than _Holon Relationships_ that support many-to-many cardinalities and additional meta-data.

# Example: Shared Property Descriptors
An example of the need for holon references concerns shared vs. dedicated PropertyDescriptors.

It makes sense for at least some, but certainly not all, property type descriptors to be shared across holon types. Independent descriptors need to be independently identifiable and stored. However, to avoid the need for client to make multiple requests to build a complete set of `descriptors` for a HolonDescriptor, the server should always return complete descriptors.

### Proposed solution (Long Term):

1. Support both _**dedicated**_ (i.e., owned by a single HolonDescriptor) and **_shared_** (i.e., separately stored and referenced from multiple HolonDescriptor properties). 
2. The HolonDescriptor returned to the client (i.e., the HolonDescriptor DTO) should always contain fully populated property type descriptors -- even if some are shared (and therefore stored independently). 

This means that retrieval of shared property type descriptors needs to be performed on the server side. There is design freedom with respect to when this retrieval happens. Since retrieval of property type descriptors is expected to be far more frequent than updates, it makes sense to cache shared descriptors in the HolonDescriptors that reference them. Propagation of updates can then happen as a background process when/if descriptors are changed. However, this adds substantial complexity -- much of which can be abstracted into a shared publish/subscribe infrastructure. But we don't have that infrastructure currently.

For now, the simplest path forward is to just support _dedicated property descriptors_ and add _independent (shared) property descriptors_ as a future enhancement.

### Proposed Solution (Near Term)
* All property descriptors will be _**dedicated**_ (i.e., owned by a single HolonDescriptor).

vated via an example. Issue #2 discusses independent property type descriptors that can be used in multiple HolonDescriptor properties. If they are to be shared, they need to be separately stored and _**referenced**_ from multiple HolonDescriptor properties. 

How should we represent such references?

### Reference as `ActionHash`:
The simplest way may be with a `HolonReference` type that simply contains an ActionHash as the id of desired HolonDescriptor. 
```
pub struct HolonReference {
     id: ActionHash,
}
```

But `ActionHash` is only intelligible as an identifier within a DHT. So if a reference is simply an `ActionHash`, we can only reference types defined in the same DHT as the referrer. 

### Reference as Id + NameSpaceId
```
pub struct HolonReference {
     id: ActionHash,
     namespace: NamespaceId,
}
```
The NamespaceId could, perhaps by the applicationId of the DHT containing the desired property descriptor. But this just pushes the issue one level higher. How are NamespaceId's resolved? In other words, what namespace contains the directory of NamespaceIds?

### Versioned References
ActionHash is the identity that corresponds to a specific version of an entry. What if new versions have been created? Might we want to update the reference to refer to a new version of this entry? Must this decision always be mediated by human intervention, or are there circumstances where we might want to automatically update the reference to a new version. This could specified via a VersionUpdate policy.

It may make sense to store the EntryId as part of the HolonReference type and also some sort of PolicyId that specifies the update policy.

```
pub struct HolonReference {
     id: ActionHash,
     namespace: NamespaceId,
     entry_Id: EntryId,
     version_update_policy: VersionUpdatePolicy,
}
```
