**Description:** This use case enables a Human Agent to create a new Holon of a specified holon type, supplying values for its various properties. In the future, the agent will also be able add _relationships_ for this holon and invoke _actions_ this Holon Type offers.

**Actor:** Human Agent

**Preconditions:**

* Human Agent has selected Create Holon from the MAP Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
1. This use case starts when a Human Agent selects _Create Holon_ from the MAP Home Page.
2. The system responds by presenting a Holon Type Node Visualizer that displays the various (meta-)properties of MAP Holon Type Descriptors. It also provides the capability for the Human Agent to select from one of the following actions:
   1. **_Commit_** the HolonDescriptor. This will persist the HolonDescriptor, in its current form, as the initial version of this HolonDescriptor. 
   2. **_Cancel_** will discard any changes made to date and stop the process of defining a new HolonDescriptor.
   1. **_Edit Meta-properties_**
   1. **_Add a Property_** for this Holon Type.
   1. **_Edit a Property_** for this Holon Type (this action is only offered if the Holon Type has at least 1 property).
   1. **_Remove a Property_** for this Holon Type (this action is only offered if the Holon Type has at least 1 property).
3. The agent selects one of the above actions.
4. The system's response depends on the action selected:
 * On _Commit_, the system will attempt to persist the HolonDescriptor, in its current form, as the initial version of this HolonDescriptor. If successful,a **Confirmation Message** will be displayed. Otherwise, follow **_**Alternate Flow: Could Not Commit**_**.
 * On _Cancel_, the editing page is dismissed, the ??? page is presented, and this use case ends.
 * On _Edit Meta-properties_, follow _Alternate Flow: Edit Meta-properties_.
 * On _Add a Property_, follow _Alternate Flow: _Add a Property_.
 * On _Edit a Property_, follow _Alternate Flow: _Edit a Property_.
 * On _Remove a Property_, follow _Alternate Flow: _Remove a Property_.

8. The agent can continue to add properties (return to step 4). When all desired properties have been added, the agent selects Submit
9. The system saves the definition of the Holon Type, confirms the save. This use


## Alternate Flows

### Alternate Flow: Add Property
This alternate flow is followed when the Human Agent has selected the 'Add Property' option for either a HolonDescriptor or one of the Composite properties it contains.

4. The system presents an Add Property dialog that prompts the agent to select a Property Type for the new property. (For the initial prototype slice the only property type available is <string>.)
4. The agent selects the desired property type.
5. The system presents a Property Visualizer for the specified property type and prompts the agent to provide values for that property.
6. The agent supplies values that characterize that Property and hits Submit.
7. The system adds the property to the definition of the Holon Type being created, displays it in the Properties area of the Holon Type Visualizer. 

## Wireframes

### Holon Type Node Visualizer

<TBD>

## Issues
