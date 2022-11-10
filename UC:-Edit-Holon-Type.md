**Description:** This abstract use case enables a Metaspace Steward to edit a Holon Type that has been staged for editing. This includes updating its meta-properties, and adding or removing steward-defined properties. In the future, capabilities will be added that allow steward-defined actions to be added or removed from this Holon Type. At the conclusion of this use case the staged Holon Type will either be discarded or committed to persistent storage. 

**Actor:** Metaspace Steward

**Preconditions:**

* A _Holon Type_ has been staged for editing, either by selecting an existing _Holon Type_ and selecting it for edit, creating a new _Holon Type_, or cloning an existing _Holon Type_. 

**Post-conditions:**
The staged Holon Type will either have been discarded or committed to persistent storage. 

**Assumptions:**

## Main Flow
1. This use case starts when included by its including use case. 
1. The system responds by presenting a _Holon Type Node Visualizer_ that displays the various (meta-)properties of MAP Holon Type Descriptors in an editable representation. It also provides the capability for the Human Agent to create one or more steward-defined Property Types for this Holon Type. 
1. The _Steward_ takes one of the following actions:
     * supply a value for a meta-property. [Issue #8](https://github.com/evomimic/map-proto1/issues/8)
     * select _Add Property_ [Issue #9](https://github.com/evomimic/map-proto1/issues/9)
     * select _Remove Property_ for an existing steward-defined property [Issue #9](https://github.com/evomimic/map-proto1/issues/9)
     * select _Edit Property_ for an existing steward-defined property [Issue #9](https://github.com/evomimic/map-proto1/issues/9)
     * select _Cancel_ [Issue #8](https://github.com/evomimic/map-proto1/issues/8)
     * select _Submit_ [Issue #8](https://github.com/evomimic/map-proto1/issues/8)
1. If the _Steward_:
     * supplies a value for a meta-property, the system stages that value and the _Main Flow_ resumes at Step 3. 
     * selects _Add Property_, follow _Alternate Flow: Add Steward-Defined Property_. 
     * selects _Remove Property_, follow _Alternate Flow: Remove Steward-Defined Property_.
     * selects _Edit Property_, follow _Alternate Flow: Edit Steward-Defined Property_.
     * selects _Cancel_, follow _Alternate Flow: Cancel Edit_
     * selects _Submit_, the system requests that the staged Holon Type version be committed to the persistent store and responds to the Steward with the message that their request has been submitted.   
1. The Steward acknowledge the confirmation and this use case ends.

## Alternate Flows

### Alternate Flow: Add Steward-Defined Property [Issue #9](https://github.com/evomimic/map-proto1/issues/9)
This flow is followed when the _Steward_ selects the _Add Property_ option.

1. The system presents an _Add Property dialog_ that prompts the agent to select a _Property Type_ for the new property. (For the initial prototype slice the only property type available is <string>.)
1. The _Steward_ selects the desired property type.
5. The system presents a Composite Property Visualizer for the specified _Property Type_ that prompts the _Steward_ to provide values for the meta-properties associated with the selected Property Type.
6. The _Steward_ supplies values that characterize that Property and hits `Submit`.
7. The system adds the property to the definition of the Holon Type being staged, and displays it in the Properties area of the Holon Type Visualizer. 
8. Resume the _Main Flow_ at Step 3. 

### Alternate Flow: Remove Steward-Defined Property [Issue #9](https://github.com/evomimic/map-proto1/issues/9)
This flow is followed when the _Steward_ selects _Remove Property_ for an existing steward-defined property.

### Alternate Flow: Edit Steward-Defined Property [Issue #9](https://github.com/evomimic/map-proto1/issues/9) 

### Alternate Flow: Cancel Edit [Issue #8](https://github.com/evomimic/map-proto1/issues/8)

## Wireframes

### Holon Type Descriptor Node Visualizer [Issue #8](https://github.com/evomimic/map-proto1/issues/8)
Initial Holon Type Descriptor Node Visualizer -- no support for steward-defined properties:
![](https://github.com/evomimic/map-proto1/blob/135004df6dc431009f9256cbd76485890f36c331/images/HolonTypeDescriptorNodeVisualizer-simple.png)

## Issues

* [Issue #8: Code & Test Use Case: Edit Holon Type - w/o steward-defined properties](https://github.com/evomimic/map-proto1/issues/8) -- covers the initial implementation of this use case (without any support for steward-defined properties.

* [Issue #9: Code & Test: add steward-defined properties to UC: Edit Holon Type](https://github.com/evomimic/map-proto1/issues/9) -- extends the initial implementation to include support for adding, removing and editing steward defined properties

# Implementation Notes

## Commands

The following command object classes (structs that implement the `UndoableCommand` trait) need to offered via the WASM API for this use case:   
     * `UpdateMetaPropertyValue` -- allows update of a single meta-property of a `HolonTypeDescriptor`.   
     * `Cancel`   
     * `Commit`   

_**Commands added by [Issue #9](https://github.com/evomimic/map-proto1/issues/9):**_   
     * `AddProperty`   
     * `UpdatePropertyAttributes`   
     * `RemoveProperty`   

_**Future Commands:**_   
     * AddAction
     * RemoveAction
     * UpdateAction

