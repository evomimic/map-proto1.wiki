**Description:** This abstract use case enables a _Metaspace Steward_ to edit the attributes of Scalar Property Type. The Property Type may or may not already exist. At the conclusion of this use case, the _Metaspace Steward_ will have submitted the edited Property Type for persistent storage. Responsibility for actually performing the storage operation is lies with the including use case.

**Actor:** _Metaspace Steward_

**Preconditions:**

* a _Metaspace Steward_ has selected an existing or new Scalar Property Type for editing.

**Post-conditions:**

The _Metaspace Steward_ will have either `canceled` the edits or `submitted` the edited Property Type for storage. Responsibility for actually performing the storage operation is lies with the including use case. 

**Assumptions:**



## Main Flow
1. This use case starts when included by its including use case. 
1. The system responds by presenting the _Scalar Property Type Editor_ showing existing values (if any) for header and type-specific detail attributes. It offers the following actions:
   * Edit Header Attributes
   * Edit Type Details Attributes
   * Submit 
   * Cancel
1. The _Steward_ selects an action. 
1. If the _Steward_ selected `Edit Header Attributes`, follow _Alternate Flow: Edit Header Attributes_. If the _Steward_ selected `Edit Type Details Attributes`, follow _Alternate Flow: Edit Type Details Attributes_. If the _Steward_ selected `Submit`, the flow is continued in the including use case. If the _Steward_ selected `Cancel`, any supplied values are ignored, the dialog is dismissed, and flow is continued in the including use case.


## Alternate Flows

### Alternate Flow: Edit Header Attributes
TBD

### Alternate Flow: Edit Type Details Attributes
TBD

### Alternate Flow: Edit Property
TBD


## Wireframes

### Scalar Property Type Editor
![image](https://github.com/evomimic/map-proto1/assets/17620758/29218109-c265-4730-813e-32b5107e08ca)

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





