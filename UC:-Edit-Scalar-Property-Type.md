**Description:** This abstract use case enables a _Metaspace Steward_ to edit the attributes of Scalar Property Type. The Property Type may or may not already exist. At the conclusion of this use case, the _Metaspace Steward_ will have either Canceled the edit of Submitted the edited Property Type for persistent storage. Responsibility for actually performing the storage operation is lies with the including use case.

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
This flow is followed when the _Steward_ has selected the _**Edit Header Attributes**_ action.
1. The system responds by putting the Header section of the _Scalar Property Type Editor_ into `edit-mode`. This places all header fields the _Steward_ is permitted to edit into an editable representation.
1. The _Steward_ makes any desired edits and selects `Done`.
1. The system restores the Header Section to `read-mode` and flow resumes at Step 2 of the Main Flow. 


### Alternate Flow: Edit Type Details Attributes
This flow is followed when the _Steward_ has selected the _**Edit Type Details Attributes**_ action.
1. The system responds by putting the _Type Details_ section of the _Scalar Property Type Editor_ into `edit-mode`. This places all type-specific property descriptor details the _Steward_ is permitted to edit into an editable mode. Note that the actual fields presented in this editor vary by Property Type. For example, a Boolean property has just a single `is_fuzzy` field. String properties have `min_length`, `max_length`, and `format`.
1. The _Steward_ makes any desired edits and selects `Done`.
1. The system restores the Type Details Section to `read-mode` and flow resumes at Step 2 of the Main Flow. 

## Wireframes

### Scalar Property Type Editor
![image](https://github.com/evomimic/map-proto1/assets/17620758/bd246892-d666-474f-960a-8d69c90f9716)

## Issues


# Implementation Notes

## Commands

The following command object classes (structs that implement the `UndoableCommand` trait) need to be offered via the WASM API for this use case:   
     * `UpdateTypeHeader` -- allows update of one or more meta-properties of a `TypeDescriptor`. 
     * `UpdateTypeDetails` -- allows update of one or more of the type-specific properties of a `PropertyTypeDescriptor`. For example, the type-specific properties of `PropertyDescriptor` of `BaseType String `include `min_length` and `max_length`. The type-specific properties of a `PropertyDescriptor` of `BaseType I8` include `min_value` and `max_value`.
     * `Cancel` -- discard the PropertyDescriptorBuilder and abandon the editing process
     * `Commit` -- request that the accumulated edits for this PropertyDescriptor be persisted  







