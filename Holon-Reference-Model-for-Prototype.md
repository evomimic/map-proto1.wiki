This is a placeholder for now. I strongly suspect we will discover a need for some sort of _Holon Reference Model_ in L0. But don't intend to do any detailed design or implementation work until the specific nature of that need surfaces. 

By _Holon Reference Model_ I mean a way for one holon to reference another (analogous to a foreign key in relational databases). Note that this is a more primitive concept than _Holon Relationships_ that support many-to-many cardinalities and additional meta-data.

# Example: Shared Property Descriptors
An example of the need for holon references concerns shared vs. dedicated PropertyDescriptors.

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
