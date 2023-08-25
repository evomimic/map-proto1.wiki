**Description:** This use case enables a Human Agent to create a new Holon of a specified holon type, supplying values for its various properties. In the future, the agent will also be able add _relationships_ for this holon and invoke _actions_ this Holon Type offers.

**Actor:** Human Agent

**Preconditions:**

* Human Agent has selected Create Holon from the MAP Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
1. This use case starts when a Human Agent selects _Create Holon_ from the MAP Home Page.
2. The system responds by presenting a Holon Type Node Visualizer that displays the various (meta-)properties of MAP Holon Type Descriptors. It also provides the capability for the Human Agent to create one or more Property Types for this new Holon Type. 
3. The agent supplies values for the specified meta-properties and selects Add Property.
4. The system presents an Add Property dialog that prompts the agent to select a Property Type for the new property. (For the initial prototype slice the only property type available is <string>.)
4. The agent selects the desired property type.
5. The system presents a Property Visualizer for the specified property type and prompts the agent to provide values for that property.
6. The agent supplies values that characterize that Property and hits Submit.
7. The system adds the property to the definition of the Holon Type being created, displays it in the Properties area of the Holon Type Visualizer. 
8. The agent can continue to add properties (return to step 4). When all desired properties have been added, the agent selects Submit
9. The system saves the definition of the Holon Type, confirms the save. This use


## Alternate Flows

### Alternate Flow: Add Property
This alternate flow is followed when the Human Agent has selected the 'Add Property' option for either a HolonDescriptor or one of the Composite properties it contains.

## Wireframes

### Holon Type Node Visualizer

<TBD>

## Issues
