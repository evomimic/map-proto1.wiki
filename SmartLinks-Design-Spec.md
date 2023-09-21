# SmartLinks

Relationships between Holons are realized via `SmartLinks`. A `SmartLink` is a holochain `LinkType` structured to facilitate associative query resolution of a relationship without (as much as possible) requiring linked entries to be retreived. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship with _**filtered**_, _**ordered**_ and _**paginated**_ result sets. The design that supports these capabilities is elaborated below.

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


## HolonRelationships

## Grammar for encoding SmartLink tags	
```		
| Field				| Field Type		| Length(bytes)	| Comments
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| header_bytes			| Unicode character	|      2	| ₷ [0xE2][0x82][0xB7] identifies this as a SmartLink tag
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| direction			| Unicode character	|      2	| ↦ or ↤ indicates the direction of this link
|				| 			|		| ↦ [0xE2] [0x86] [0xA6] = base-to-target
|				| 			|		| ↤ [0xE2] [0x86] [0xA4] = target-to-base
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| role_name			| String		|     90	| the role_name of the relationship in this direction
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| order_spec			| ActionHash		|     53	| identifier for (a specific version) of the OrderSpec that
|				| 			|		| specifies the sort ordering for this SmartLink. Including 
|				| 			|		| this in the tag allows multiple sort orders to be navigable 
|				| 			|		| for the same relationship type.
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| content			| String		|    675	| searchable data (encoded in a canonical form that varies 
|				| 			|		| by relationship type and order_spec
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| value				| String		|     12	| ( "-0.999999999" to "0.999999999") included for 
|				| 			|		| compatibility with TrustAtoms - exact use is TBD
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| bucket			| String		|      9	| random 9 characters for bucketing purposes (per TrustAtom)
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| relationship_descriptor	| ActionHash		|     53	| identifier for (a specific version) of the 
|				| 			|		| RelationshipDescriptor that provides metadata about this
|				| 			|		| relationship. Use EntryHash instead?
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| extra				| Option<EntryHash>	|     53	| Holochain LinkTags are limited to 1K in length, if it is
|				| 			|		| desired to store additional metadata about this link than
|				| 			|		| can fit in the LinkTag, an LinkProperties entry can be 
|				| 			|		| created in the DHT to store additional properties of this 
|				| 			|		| link. NOTE: these properties are not searchable without
|				| 			|		| retrieving the extra entry
| role_name			| String		|     90	| the role_name of the relationship in this direction
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| unused			| n/a			|     69	| reserved for future use
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|


```	