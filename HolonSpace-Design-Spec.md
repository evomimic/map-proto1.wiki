# Introduction
This document specifies the design for the HolonSpace component of the MAP. HolonSpaces are AgentSpaces that store information about Holons and HolonRelationships within the membrane of that AgentSpace. 

# Foundational Concepts

The core idea is to leverage a very small number of concepts that can be composed to handle a wide range of complex scenarios. 

 

## Holon EntryType
MAP Holons are self-describing, active subjects that have _**properties**_, participate in _**relationships**_ and offer _**actions**_. Because the `actions` are determined by the HolonType (they don't have "values"), they needn't be included in the Holon EntryType itself.

```
pub struct Holon {
   descriptor: HolonReference, // a reference to the HolonDescriptor that describes this Holon and its properties, relationships, and actions   
   properties: PropertyMap, // scalar properties and their values for this holon
   relationships: RelationshipMap // a map of all of the relationships originating from this Holon  
}
```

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
Relationships between Holons are represented using RelationshipMaps. 


