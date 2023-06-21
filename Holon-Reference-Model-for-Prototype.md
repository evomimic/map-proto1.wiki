This is a placeholder for now. I strongly suspect we will discover a need for some sort of _Holon Reference Model_ in L0. But don't intend to do any detailed design or implementation work until the specific nature of that need surfaces. 

By _Holon Reference Model_ I mean a way for one holon to reference another (analogous to a foreign key in relational databases). Note that this is a more primitive concept than _Holon Relationships_ that support many-to-many cardinalities and additional meta-data.

### Example: Shared Property Descriptors
An example of the need for holon references concerns shared vs. dedicated PropertyDescriptors.

It makes sense for at least some (though not all) property type descriptors to be shared across holon types. Independent descriptors need to be independently identifiable and stored. And there needs to be some way to reference those shared descriptors from the HolonDescriptor's PropertyMap. 

Note how this similar to `$ref` in `OpenAPI` or `JSON Schema`. How should we represent such references?
 
# Design Options
    
### Reference as `ActionHash`:
The simplest way may be with a `HolonReference` type that simply contains an ActionHash as the id of desired HolonDescriptor. 
```
pub struct HolonReference {
     id: ActionHash,
}
```

But `ActionHash` is only intelligible as an identifier within a DHT. So if a reference is simply an `ActionHash`, we can only reference types defined in the same DHT as the referrer. 

### Reference as `Id + NameSpaceId`
```
pub struct HolonReference {
     id: ActionHash,
     namespace: NamespaceId,
}
```
The NamespaceId could, perhaps be the applicationId of the DHT containing the desired property descriptor. But this just pushes the issue one level higher. How are NamespaceId's resolved? In other words, what namespace contains the directory of NamespaceIds?

### Versioned References
ActionHash is the identity that corresponds to a specific version of an entry. What if new versions have been created? Might we want to update the reference to refer to a new version of this entry? Must this decision always be mediated by human intervention, or are there circumstances where we might want to automatically update the reference to a new version. This could specified via a VersionUpdate policy. It may make sense to store the EntryId as part of the HolonReference type and also some sort of PolicyId that specifies the update policy.

```
pub struct HolonReference {
     id: ActionHash,
     namespace: NamespaceId,
     entry_Id: EntryId,
     version_update_policy: VersionUpdatePolicy,
     updates_available: bool, // indicates newer versions exist
}
```

Examples of VersionUpdate policies could included the following:
* _**MarkAsOutOfDate**_ -- this just sets the `updates_available` flag to True as indication that newer versions of the referenced holon exist 
* _**AutoUpdateOnPatch**_ -- this policy compares the Semantic Version of the current referenced Holon with that of the latest update.
     1. If the two versions differ only in the "patch" level, then update the id field in the HolonReference to refer to the ActionHash of the updated version of the referenced Holon.
     2. Otherwise, set the `updates_available` flag to True as indication that newer versions of the referenced holon exist 
* _**AutoUpdateOnWarning**_  -- this policy is also based on comparing the Semantic Version of the current referenced Holon with that of the latest update.
     1. If the two versions differ only in the "patch" level OR in "minor" level, then update the id field in the HolonReference to refer to the ActionHash of the updated version of the referenced Holon.
     2. Otherwise, set the `updates_available` flag to True as indication that newer versions of the referenced holon exist 

When a new version of a referenced object is created, the VersionUpdatePolicy could be evaluated. NOTE: this should be done asynchronously (e.g., via pub/sub event handling pattern) to decouple these updates from the write of the new version of the referenced object. However, this adds substantial complexity -- much of which can be abstracted into a shared publish/subscribe infrastructure. But we don't have that infrastructure currently.
