# Introduction
This document specifies the design for the _**HolonSpace**_ component of the MAP. _HolonSpaces_ are _AgentSpaces_ that store and provide access to information about _Holons_ and _HolonRelationships_ within the membrane of that _AgentSpace_. 

# Foundational Concepts

_HolonSpaces_ are based on the _Holons_ Holochain Zome that consists of the `Holon` `EntryType` and the `SmartLink` `LinkType`. Effectively, these can be thought of as the _nodes_ and _links_ of a graph database. `Holons` and `SmartLinks` reference and rely on _MAP Descriptors_ that are managed in shared _Metaspaces_. MAP _Metaspaces_ allow the set MAP Descriptors to be extended in real-time without having to recompile or redeploy a HolonSpace. Thus, a HolonSpace can store **any** information that can be described by MAP Descriptors.

## Holon EntryType

MAP Holons are self-describing, active subjects. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances can participate in, and the set of _**affordances**_ that Holons of that type afford. To conserve space, Holon's only _reference_ (rather than store) their `HolonDescriptors`. 

```
pub struct Holon {
    descriptor: HolonReference, // a reference to (a specific version of) the HolonDescriptor that describes this Holon and its properties, relationships, and actions   
    properties: PropertyMap, // values for the scalar properties of this holon
    relationships: RelationshipMap // a map of all of the relationships originating from this Holon  
}
```
_NOTE: the actions offered by a Holon type are the same for all instances, so there is no need for an actions field with Holon._

### Holon Properties

Property values are stored in a `PropertyMap` within the `Holon` EntryType. 

```
pub struct PropertyMap {
    properties: BTreeMap<String,PropertyValue> // where the key is the `name` of that property
}
```

Values for each of Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a BaseValueType that determines how values of that property type will be represented in a given language binding. A small set of BaseValueTypes is supported in the prototype. The number of supported BaseValueTypes will grow as the MAP evolves. 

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

Holons are related to each other via _holon relationships_. The `RelationshipDescriptor` specifies a _source_ HolonType and a _target_ HolonType for the relationship. 

Holon relationships support a variety of _cardinalities_ (e.g., _1-to-many_, _0-to-many_, _many-to-many_, etc.) and _association semantics_ (e.g., _Composite_, _Aggregate_, _Association_). Since, in general, the target of a relationship might have many values, the result of navigating a relationship is represented as a collection of `HolonReferences`. For a 1-to-1 relationship, that collection will just contain a single reference. 

# Holon Zome Functions


Relationships between Holons are realized via `SmartLinks.` A SmartLink is a holochain `LinkType` structured to facilitate associative query resolution of a relationship without requiring linked entries to be retrieved. The concept and design of SmartLinks was inspired by the _**TrustAtom**_ concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). SmartLinks allow the MAP to support bi-directional navigation of any relationship. They also lay the foundation for supporting filtered and (eventually) ordered and paginated result sets.

See the [SmartLinks Design Spec](https://github.com/evomimic/map-proto1/wiki/SmartLinks-Design-Spec) for more info.

# HolonSpace


It is assumed that `HolonDescriptors` (and the `PropertyDescriptors`, `ActionDescriptors`, and `RelationshipDescriptors` they rely on) will be cached, using their `HolonId` as their key. The caching design is described here: (TODO: add wiki for caching design). 

### SmartLinks


. A `SmartLink` is  structured to facilitate associative query resolution of a relationship without (as much as possible) requiring linked entries to be retreived. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship with _**filtered**_, _**ordered**_ and _**paginated**_ result sets. The design that supports these capabilities is elaborated below.

**Each `SmartLink` represents a linkage between _one source holon_ and _one target holon_ for _one ordering_ of _one role_name_**. 

```
pub struct SmartLink {			
	source_address: ActionHash, // the id of the Holon that is 
	target_address: ActionHash, //	
	direction: LinkDirection, // 	
	order_spec: HolonReference, // HolonReference Reference to OrderSpec Holon
	relationship_descriptor: HolonReference, // Reference to RelationshipDescriptor
	content: LinkTagContent, // String of no more than MAX_LINK_CONTENT_LENGTH
	value: SmartLinkValue, // ( "-0.999999999" to "0.999999999") -- 12 bytes (for compatibility with TrustAtoms)
	extra: Option<HolonReference>, // Reference to an `EntryHolon` that can contain extra content about this relationship
}			

pub enum SmartLinkDirection {
    SourceToTarget, 
    TargetToSource
}		

```






The set of HolonRelationships a Holon can participate in, is described by the set of RelationshipDescriptors that include that Holon's HolonType as the source type or target type of the relationship.
 

Relationships between Holons are represented using `RelationshipMaps`. 

```
pub struct RelationshipMap {
   related_holons: BTreeMap<RoleName, BTreeMap<OrderSpec,RelationshipNavigation>>, 
}

pub type RoleName:String; // Relationship role_name
pub type OrderSpecId: HolonReference<OrderSpec>;

```

Each entry in the outer BTreeMap corresponds to a RelationshipMap corresponds to a specific _retrieval order_ of the holons related to the Holon containing this map via a role_name for a relationship.

```
pub struct RelationshipNavigation {
   descriptor: HolonReference, // Reference to the RelationshipDescriptor for this relationship
   filter_spec: HolonReference, // Reference to the FilterSpec for this relationship
   order_spec: HolonReference, // Reference to the OrderSpec for this flavor of this relationship
   related_holons: Vec<SmartLink> // A place to store the retreived results of a fetch on this relationship

}

```





Because the `actions` are determined by the HolonType (they don't have "values"), they needn't be included in the Holon EntryType itself. Invoking an action involves instantiating an Action objecthe actions available at any point in time are returned in Response objects





### Supporting Data Structures

```
pub struct PropertyMap {
   properties: BTreeMap<String, PropertyValue>, // where the key is the property_name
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


## HolonRelationships



