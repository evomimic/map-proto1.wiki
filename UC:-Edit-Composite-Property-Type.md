**Description:** This abstract use case enables a _Metaspace Steward_ to stage edits to a _Composite Property Type_ referred to as the _parent type_. These edits take the form of the changing the values of editable header attributes and/or staging the addition or removal of properties to/from the _parent type_. The _parent type_ may or may not already exist. When staging additions to the _parent type_, the Property Type for a new property may either be _shared_ or _dedicated_. To reference a _shared_ Property Type, the referenced Property Type must already exist before it can be referenced. [UC: Define New Property Type](https://github.com/evomimic/map-proto1/wiki/UC:-Define-New-Property-Type) can be included to meet this requirement. Note that in this case, the referenced Property Type is actually committed to persistent storage, not just staged for creation. At the conclusion of this use case, the _Metaspace Steward_ will have either Canceled the edit or Submitted the edited _parent type_ for persistent storage. Responsibility for actually performing the storage operation lies with the including use case. Note that new (referenced) Property Types may have been persistently created, even if the edits to parent_type have been canceled. 

**Actor:** _Metaspace Steward_

**Preconditions:**

* a _Metaspace Steward_ has selected an existing or new Composite Property Type for editing.

**Post-conditions:**

The _Metaspace Steward_ will have either `canceled` the edits or `submitted` the edited parent type for storage. Responsibility for actually performing the storage operation lies with the including use case. Some referenced (shared) Property Types may have been created, even if edits to the parent_type are canceled. 

**Assumptions:**



## Main Flow
1. This use case starts when included by its including use case. 
1. The system responds by presenting the _Composite Property Type Editor_ showing existing values (if any) for the _parent type's_ header attributes as well as any existing properties. It offers the following actions:
   * Edit Header Attributes
   * Add Property
   * Remove Selected Propert(ies) (only available if the parent_type has at least one property and at least one of them has been selected)
   * Submit 
   * Cancel
1. The _Steward_ selects an action. 
1. If the _Steward_ selected `Edit Header Attributes`, follow _Alternate Flow: Edit Header Attributes_. If the _Steward_ selected `Add Property`, follow _Alternate Flow: Add Property_. If the _Steward_ selected `Remove Selected Property(ies)`, follow _Alternate Flow: Removed Selected Properties. If the _Steward_ selected `Submit`, the flow is continued in the including use case. If the _Steward_ selected `Cancel`, any supplied values are ignored, the dialog is dismissed, and flow is continued in the including use case.


## Alternate Flows

### Alternate Flow: Edit Header Attributes
This flow is followed when the _Steward_ has selected the _**Edit Header Attributes**_ action.
1. The system responds by putting the Header section of the _Scalar Property Type Editor_ into `edit-mode`. This places all header fields the _Steward_ is permitted to edit into an editable representation.
1. The _Steward_ makes any desired edits and selects `Done`.
1. The system restores the Header Section to `read-mode` and flow resumes at Step 2 of the Main Flow. 


### Alternate Flow: Add Property
This flow is followed when the _Steward_ has selected the _**Add Property**_ action.
1. The system responds by putting the _Type Details_ section of the _Scalar Property Type Editor_ into `edit-mode`. This places all type-specific property descriptor details the _Steward_ is permitted to edit into an editable mode.
1. The _Steward_ makes any desired edits and selects `Done`.
1. The system ...` and flow resumes at Step 2 of the Main Flow. 

### Alternate Flow: Remove Selected Properties
This flow is followed when the _Steward_ has selected one or more existing properties and selected the _**Add Property**_ action.
1. The system responds by putting the _Type Details_ section of the _Scalar Property Type Editor_ into `edit-mode`. This places all type-specific property descriptor details the _Steward_ is permitted to edit into an editable mode.
1. The _Steward_ makes any desired edits and selects `Done`.
1. The system ...` and flow resumes at Step 2 of the Main Flow. 

## Wireframes

### Scalar Property Type Editor
![image](https://github.com/evomimic/map-proto1/assets/17620758/29218109-c265-4730-813e-32b5107e08ca)

## Issues


# Implementation Notes

## Commands

The following command object classes (structs that implement the `UndoableCommand` trait) need to be offered via the WASM API for this use case:   
     * `UpdateTypeHeader` -- allows update of one or more meta-properties of a `TypeDescriptor`. 
     * `UpdateTypeDetails` -- allows update of one or more of the type-specific properties of a `PropertyTypeDescriptor`. For example, the type-specific properties of `PropertyDescriptor` of `BaseType String `include `min_length` and `max_length`. The type-specific properties of a `PropertyDescriptor` of `BaseType I8` include `min_value` and `max_value`.
     * `Cancel` -- discard the PropertyDescriptorBuilder and abandon the editing process
     * `Commit` -- request that the accumulated edits for this PropertyDescriptor be persisted  






