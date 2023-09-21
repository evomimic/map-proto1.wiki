# Introduction
This document specifies the design for the HolonSpace component of the MAP. HolonSpaces are AgentSpaces that store information about Holons and HolonRelationships within the membrane of that AgentSpace. 

# Foundational Concepts

The core idea is to leverage a very small number of concepts that can be composed to handle a wide range of complex scenarios. HolonSpaces offer just one Holochain `EntryType`: `Holon` and one Holochain `LinkType`: `SmartLink`. Effectively, these can be thought of as the nodes and links of a graph database. The set of node types and link types is open-ended and can be extended in real-time without having to recompile or redeploy a HolonSpace. Thus, a HolonSpace can store **any** information that can be described by MAP Descriptors.

## Holon EntryType

MAP Holons are self-describing, active subjects that have _**properties**_, participate in _**relationships**_ and offer _**actions**_. 

```
pub struct Holon {
   descriptor: HolonReference, // a reference to (a specific version of) the HolonDescriptor that describes this Holon and its properties, relationships, and actions   
   properties: PropertyMap, // scalar properties and their values for this holon
   relationships: RelationshipMap // a map of all of the relationships originating from this Holon  
}
```

To conserve space, Holon's only _reference_ (rather than store) their `HolonDescriptors`. It is assumed that `HolonDescriptors` (and the `PropertyDescriptors`, `ActionDescriptors`, and `RelationshipDescriptors` they rely on) will be cached, using their HolonId as their key. The caching design is described here: (TODO: add wiki for caching design). 

### Holon Properties

Property values are stored in a `PropertyMap` within the `Holon` EntryType. 

```
pub struct PropertyMap {
   properties: BTreeMap<String,PropertyValue> // where the key is the `name` of that property

```

Values for each of the PropertyTypes are represented via the `PropertyValue` enum. It is expected that the number of supported BaseTypes will grow as the MAP evolves. 

```
pub enum PropertyValue {
   StringValue(StringValue),
   BooleanValue(bool),
   IntegerValue(i64),
   AnyLinkableHash(AnyLinkableHash),
   ActionHash(ActionHash),
   EntryHash(EntryHash),
}
```

### HolonRelationships

MAP relationships are bi-directional. Each direction of the relationship is identified by a `role_name`. For example, consider the authoring relationship between `Book` and `Person`. 
* Book->_authored_by_->Person, 
* Person->_authors_->Book.

The `role_name` for this relationship is _authored_by_ when navigating from `Book` to `Person`, and `authors` when navigating from `Person` to `Book`.

Relationships between Holons are represented using `RelationshipMaps`. 

```
pub struct RelationshipMap {
   related_holons: BTreeMap<RoleName, BTreeMap<OrderSpec,RelationshipNavigation>>, 
}

pub type RoleName:String; // Relationship role_name
pub type OrderSpecId: HolonReference<OrderSpec>;

```

Each entry in the RelationshipMap corresponds to a specific _retrieval order_ of the holons related to the Holon containing this map via a role_name for a relationship.

pub struct RelationshipNavigation {
   descriptor: HolonReference, // Reference to the RelationshipDescriptor for this relationship
   filter_spec: HolonReference, // Reference to the FilterSpec for this relationship
   order_spec: HolonReference, // Reference to the OrderSpec for this flavor of this relationship
   related_holons: Vec<SmartLink> // A place to store the retreived results of a fetch on this relationship

}

```






descriptor	HolonReference	Reference to the RelationshipDescriptor, the descriptor contains the role_name for this relationhopa
filter_spec	HolonReference	Reference to the FilterSpec for this relationship
order_spec	HolonReference	Reference to the OrderSpec for this flavor of this relationship
related_holons	Vec<SmartLink>	A place to store the retreived results of a fetch on this relationship

HolonRelationships support a variety of cardinalities (e.g., 1-to-many, 0-to-many, many-to-many, etc.) and association semantics (e.g., Composite, Aggregate, Association). Since, in general, the target of a relationship might have many values, the result of navigating a relationship is represented as a `Vec<SmartLink>`. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). 

A `SmartLink` is a holochain `LinkType` structured to facilitate associative query resolution of a relationship without (as much as possible) requiring linked entries to be read. `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship with _**filtered**_, _**ordered**_ and _**paginated**_ result sets.  


Each `SmartLink` represents a linkage between **one** source holon and **one** target holon corresponding to one direction of one relationship constrained by one OrderSpec. and allows navigation in either direction. SmartLinks support via one relationship type and ordered via one `OrderSpec`. Multipl




Because the `actions` are determined by the HolonType (they don't have "values"), they needn't be included in the Holon EntryType itself. Invoking an action involves instantiating an Action objecthe actions available at any point in time are returned in Response objects





### Supporting Data Structures

```
pub struct PropertyMap {
   properties: BTreeMap<String, PropertyValue>, // where the key is the property_name
}
```

The PropertyType enum specifies the list of supported base types for Properties. 
```
pub enum PropertyType {
   String,
   Boolean,
   Integer,
   ValueCollection,
   HolonId,
}
```

Values for each of the PropertyTypes are represented via the `PropertyValue` enum.
```
pub enum PropertyValue {
   StringValue(StringValue),
   BooleanValue(bool),
   IntegerValue(i64),
   ValueCollection<PropertyType>
   HolonId(
}
```

Since the 

The description for a Holon, its properties, relationships and actions is defined by the HolonDescriptor that is referenced from the Holon instance. 

## HolonRelationships



