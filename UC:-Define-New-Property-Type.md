**Description:** This use case enables a Metaspace Steward to define and persistently store a new Property Type. 

**Actor:** Metaspace Steward

**Preconditions:**

* a Metaspace Steward has navigated to the MAP Home Page

**Post-conditions:**

The Property Type will either have been discarded or committed to persistent storage. 

**Assumptions:**

## Main Flow
1. This use case starts when a Metaspace Steward selects _Define a New Property Type_ from the _MAP Home Page_.
1. The system responds by presenting a _Define New Property Type Dialog_ that prompts the Steward to provide the type name and description for the new Property Type and offers Continue and Cancel actions. :

     * _Cancel_ the editing operation
     * _Submit_ the Holon Type to create / update in the persistent store
     * _Update meta-property Values_ (e.g., to set or change the Holon Type Name and Description). 
     * _Add Property_ -- consists of the following group of actions:
     * _Edit Property_ -- this action is only available if the Holon Type has exactly one existing property selected. 
     * _Remove Selected Properties_ -- this action is only available if the Holon Type has one or more existing properties selected.
1. The _Steward_ (possibly) edits one or more of the meta-properties and selects one of the offered actions. If the _Steward_ selects:
     * _Cancel_, the edits/create are abandoned, the Edit Holon Type visualizer is dismissed, and this use case ends.
     * _Submit_, follow _Alternate Flow: Submit Holon Type_. 
     * _Add Property_, then follow _Alternate Flow: Add Property_. 
     * _Edit Property_, follow _Alternate Flow: Edit Steward-Defined Property_
     * _Remove Selected Properties_, follow _Alternate Flow: Remove Selected Properties_.
1. If the _Steward_:
     * supplies a value for a meta-property, the system stages that value and the _Main Flow_ resumes at Step 3. 
     * selects _Add Property_, follow _Alternate Flow: Add Steward-Defined Property_. 
     * selects _Remove Property_, follow _Alternate Flow: Remove Steward-Defined Property_.
     * selects _Edit Property_, follow _Alternate Flow: Edit Steward-Defined Property_.
     * selects _Cancel_, follow _Alternate Flow: Cancel Edit_
     * selects _Submit_, the system requests that the staged Holon Type version be committed to the persistent store and responds to the Steward with the message that their request has been submitted.   
1. The Steward acknowledge the confirmation and this use case ends.

## Alternate Flows

### Alternate Flow: Add Property 
This flow is followed when the _Steward_ selects the _Add Property_ action from within an _Edit Holon Node Visualizer_ page or an _Edit Composite Visualizer_ page. 
1. The system presents the _Add Property Dialog_ that prompts the steward to provide the property_name and then indicate whether they want to define a *new* _Property Type_ or select an **existing** _Property Type_ for this property.
1. The _Steward_ enters a property_name and selects either _Define New Property Type_ or _Select Existing Property Type_ option.
1. If the Steward selected the _Define New Property Type_, follow _Alternate Flow: Define New Property Type_
5. The system presents a _Composite Property Visualizer_ for the specified _Property Type_ that prompts the _Steward_ to provide values for the header and details properties for the selected BaseType.
6. The _Steward_ supplies values that characterize that Property and hits `Submit`.
7. The system adds the property to the definition of the Holon Type or Composite Property Type being staged, and displays it in the Properties area of the Holon Type Visualizer. 
8. Resume the _Main Flow_ at Step 2. 

### Alternate Flow: Remove Selected Properties
This flow is followed when the _Steward_ selects one or more existing properties and then selects the _Remove Selected Properties_ action. 

### Alternate Flow: Edit Steward-Defined Property [Issue #9](https://github.com/evomimic/map-proto1/issues/9) 
TBD

### Alternate Flow: Submit Holon Type
TBD

### Alternate Flow: Edit Property
TBD


## Wireframes

### Edit Holon Type with Add Property Selection
![image](https://github.com/evomimic/map-proto1/assets/17620758/a2ad36a0-ba26-40df-b19e-a73a7406ca00)


### Holon Type Descriptor Node Visualizer [Issue #8](https://github.com/evomimic/map-proto1/issues/8)
Initial Holon Type Descriptor Node Visualizer -- no support for steward-defined properties:
![](https://github.com/evomimic/map-proto1/blob/135004df6dc431009f9256cbd76485890f36c331/images/HolonTypeDescriptorNodeVisualizer-simple.png)

## Issues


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







![image](https://github.com/evomimic/map-proto1/assets/17620758/ebce7fbf-a644-41a1-9feb-28a7167e02cc)
