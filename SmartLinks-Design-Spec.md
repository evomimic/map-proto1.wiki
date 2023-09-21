# SmartLinks

Relationships between Holons are realized via `SmartLinks`. A `SmartLink` is a holochain `LinkType` structured to facilitate associative query resolution of a relationship without (as much as possible) requiring linked entries to be retreived. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship with _**filtered**_, _**ordered**_ and _**paginated**_ result sets. The design that supports these capabilities is elaborated below.


## Relationships and Role Names

MAP relationships are uni-directional. But each relationship has an inverse that supports navigation in the opposite direction. Each direction of the relationship is identified by a `role_name`. For example, consider the authoring relationship between `Book` and `Person`. 
* Book -> _authored_by_ -> Person 
* Person -> _author_of_ -> Book

The collection of Persons that are authors of a book can be retrieved by navigating the _authored\_by_ `role_name` for that book.
The collection of Books that a person has authored, can be retrieved by navigating the `authored\_by_ `role_name` for that person.

## The SmartLink Structure

Each SmartLink is a uni-directional link between two holons via a relationship.

```
pub struct SmartLink {			
	relationship_descriptor: HolonReference, // Reference to the RelationshipDescriptor associated with this SmartLink
	source_address: ActionHash, // the id of the Holon that is the source for this role_name
	target_address: ActionHash, //the id of the Holon that is the target for this role_name
	direction: LinkDirection, // determines which address is used as the base address in the Link 	
	content: LinkTagContent, // String of no more than MAX_LINK_CONTENT_LENGTH, see below for the encoding of this content
	value: SmartLinkValue, // ( "-0.999999999" to "0.999999999") -- 12 bytes (for compatibility with TrustAtoms)
	extra: Option<HolonReference>, // Reference to an `LinkProperties` holon that can contain extra content about this relationship
	sorted_per: HolonReference, // reference to the SortSpec for this SmartLink
}			

pub enum SmartLinkDirection {
    SourceToTarget, // 
    TargetToSource,
}		

```



## Filtering and Sorting Relationship Collections

HolonRelationships support a variety of _cardinalities_ (e.g., _1-to-many_, _0-to-many_, _many-to-many_, etc.) and _association semantics_ (e.g., _Composite_, _Aggregate_, _Association_). Since, in general, the target of a relationship might have many values, the result of navigating a relationship is represented as a collection of holons (that may contain _1..n_ holons, constrained by the cardinality for that relationship). 

A `RelationshipDescriptor` can specify one or more candidate sort orderings for the collection of holons returned through a `role_name` by including a vector of `SortSpec`.

```
pub struct SortSpec {
   sort_items:Vec<SortField>, // An ordered list of one or more SortFields specifying how to sort the HolonCollection when retrieving Holons via this Relationship role_name. 
}

pub SortField {
    property_name: String, // the property name within a PropertyMap whose values are to be sorted on
    sort_direction: AscOrDesc, // indicates ascending or descending sort order
}

pub enum AscOrDesc {
    Ascending, // A to Z
    Descending, // Z to A
}
```

## Adding a Holon to a Relationship

SmartLink creation is triggered when a _target holon_ is added to a relationship for a _source holon_. 

For example, suppose we wanted to add Fritjof Capra as an author of the book, _The Systems View of Life_. In order to support navigation in either direction, two SmartLinks are created.

* Book -> _authored_by_ -> Person 
* Person -> _author_of_ -> Book

For the _author_of role, 
For the _authored_by role, 

In this example, the _source holon_ is the Person holon for Fritjof Capra and the _target holon_ is the Book holon for _The Systems View of Life_. In this case, two SmartLinks are created to allow navigation of this relationship in either direction.

For the _

Each `SmartLink` represents a linkage between _one source holon_ and _one target holon_ for _one ordering_ of _one role_name_ of a relationship. 



The ordering of the Holons returned via this vector is determined by an OrderSpec. 



```
pub struct OrderSpec {
    sort_sequence: Vector<OrderElement>, //

}

pub struct OrderElement {
    property_name: String,
    direction: SortDirection, // an enum specifying Ascending or Descending
}

```

For example, suppose a Book holon type had `title`, `publication_date`, and `rating` property types. The authors role_name from Person to Book may offer different sort orders for retrieving the Books a given Person has authored:
1. by `publication_date`, `Ascending` (oldest to newest)
1. by `publication_date`, `Descending` (newest to oldest)
1. by _rating_, _Descending_, then by _title_, _Ascending_.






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

Holochain Link tags [Link tags](https://github.com/holochain/holochain/blob/develop/crates/holochain_zome_types/src/link.rs#L110) are limited to 1K bytes in length. 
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
|				| or EntryHash?		|		| specifies the sort ordering for this SmartLink. Including 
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
|				| or EntryHash?		|		| RelationshipDescriptor that provides metadata about this
|				| 			|		| relationship. Use EntryHash instead?
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| extra				| Option<EntryHash>	|     53	| If it is desired to store additional metadata about this 
|				| 			|		| link than can fit in a holochain LinkTag, then a
|				| 			|		| LinkProperties entry can be created in the DHT to store				|				| 			|		| additional properties of this link. 
|				| 			|		| NOTE: these properties are not searchable without
|				| 			|		| retrieving the extra entry
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| unused			| n/a			|     69	| reserved for future use
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|


```	