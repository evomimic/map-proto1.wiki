# **THIS USE CASE HAS BEEN REPLACED BY [UC: Edit Holon Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Holon-Type)**


**Description:** This use case enables a Metaspace Steward to create a new Holon Type, specifying its meta-data and defining its various _properties_. In the future, the steward will also be able to add _relationships_ this holon type can participate in and _actions_ this Holon Type offers.

**Actor:** Metaspace Steward

**Preconditions:**

* _Metaspace Steward_ has selected _Define New Type_ from the MAP Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
1. This use case starts when a _Metaspace Steward_ selects _Define New Type_ from the MAP Home Page.
2. The system responds by presenting a _Holon Type Node Visualizer_ that displays the various (meta-)properties of MAP Holon Type Descriptors. It also provides the capability for the Human Agent to create one or more steward-defined Property Types for this new Holon Type. 
3. The _Steward_ supplies values for one or more meta-properties. If the  and selects Add Property.
4. The system presents an Add Property dialog that prompts the agent to select a Property Type for the new property. (For the initial prototype slice the only property type available is <string>.)
4. The _Steward_ selects the desired property type.
5. The system presents a Property Visualizer for the specified property type and prompts the _Steward_ to provide values for that property.
6. The _Steward_ supplies values that characterize that Property and hits Submit.
7. The system adds the property to the definition of the Holon Type being created, displays it in the Properties area of the Holon Type Visualizer. 
8. The _Steward_ can continue to add properties (return to step 4). When all desired properties have been added, the _Steward_ selects Submit
9. The system saves the definition of the Holon Type, confirms the save. This use


## Alternate Flows

### Add Steward-Defined Property

### Remove Steward-Defined Property

###

## Wireframes

### Holon Type Node Visualizer

<TBD>

## Issues
