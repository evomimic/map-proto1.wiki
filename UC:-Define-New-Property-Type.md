**Description:** This use case enables a _Metaspace Steward_ to define and persistently store a new Property Type. 

**Actor:** _Metaspace Steward_

**Preconditions:**

* a _Metaspace Steward_ has navigated to the MAP Home Page

**Post-conditions:**

The Property Type will either have been discarded or committed to persistent storage. 

**Assumptions:**

![image](https://github.com/evomimic/map-proto1/assets/17620758/7ddadbc0-fde0-434c-8e9d-47b85385fbaa)


## Main Flow
1. This use case starts when a _Metaspace Steward_ selects _Define a New Property Type_ from the _MAP Home Page_.
1. The system responds by presenting a _Define New Property Type Dialog_ that prompts the Steward to provide values for _type_name_ and _description_, and to select a _base type_ from the list of available Base Types. The dialog offers `Continue` and `Cancel` actions.
1. The _Steward_ supplies the requested values and selects an action. 
1. If the _Steward_ selected `Cancel`, any supplied values are ignored, the dialog is dismissed, and this use case ends. If the _Steward_ selected `Continue` and a base type of _Composite_, include UC: Edit Composite Property Type. Otherwise, include UC: Edit Scalar Property Type
1. This flow resumes when the _Steward_ has selected _Submit_ from the Property Type editor.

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
