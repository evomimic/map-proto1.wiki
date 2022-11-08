**Description:** This abstract use case enables a Metaspace Steward to add or remove steward-defined properties for a Holon Type that has been staged for editing. At the conclusion of this use case the desired steward-defined properties will be staged (but not yet committed) for persistent storage. 

**Actor:** Metaspace Steward

**Preconditions:**

* A _Holon Type_ has been staged for editing, either by selecting an existing _Holon Type_ and selecting it for edit, creating a new _Holon Type_, cloning an existing _Holon Type_, or deriving a new version of a _Holon Type_.
* The _Holon Type_ is being presented for editing within the viewing area of a Canvas.
* The _Metaspace Steward_ has selected `Add Property` for that Holon Type. 

**Post-conditions:**
The specified property definitions will be added to or removed from the staged Holon Type. 
**Assumptions:**

## Main Flow
1. This use case starts when included by its including use case. 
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
