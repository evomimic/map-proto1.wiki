The need to express references to another object arises in multiple guises within the MAP. Holon Relationships are one obvious example. But because they can vary in cardinality (e.g., 1:1, 1:n, n:m), they are more general than what I mean by Object References.

A better example might be shared _property type descriptors_ (see [Shared vs. Dedicated Property Type Descriptors](https://github.com/evomimic/map-proto1/wiki/Shared-or-Dedicated-Property-Descriptors). If they are to be shared, they need to be separately stored (i.e., as Holons) and referenced from multiple HolonDescriptor properties.

How should we represent such references?

**_Reference as ActionHash:_**

The simplest way may be with a `HolonReference` type that simply contains the `ActionHash` for the latest action performed on the desired `PropertyDescriptor` holon.

```
pub struct HolonReference {
     id: ActionHash,
}
```
But ActionHash is only intelligible as an identifier within a DHT. So if a reference is simply an ActionHash, we can only reference types defined in the same DHT as the referrer.

**_Reference as Id + NameSpaceId_**

```
pub struct HolonReference {
     id: ActionHash,
     namespace: NamespaceId,
}
```
The NamespaceId could, perhaps by the applicationId of the DHT containing the desired property descriptor. But this just pushes the issue one level higher. How are NamespaceId's resolved? In other words, what namespace contains the directory of NamespaceIds? _TODO: need to resolve this._

**_Versioned References_**

ActionHash is the identity that corresponds to a specific version of an entry. What if new versions have been created? Might we want to update the reference to refer to a new version of this entry? Must this decision always be mediated by human intervention, or are there circumstances where we might want to automatically update the reference to a new version. This could specified via a VersionUpdate policy.

It may make sense to store the EntryId as part of the HolonReference type and also some sort of PolicyId that specifies the update policy.

```
pub struct HolonReference {
     id: ActionHash,
     namespace: NamespaceId,
     entry_Id: EntryId,
     version_update_policy: VersionUpdatePolicy,
}

pub enum VersionUpdatePolicy {
     Manual,
     AutoUpdate_Non_Breaking,
}
```