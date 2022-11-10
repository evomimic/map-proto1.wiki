**Description:** This use case enables a Human Agent to select and view a desired Holon Type from the list of defined Holon Types within a MAP meta-space. Optionally, they can create a new Holon Type. 

**Actor:** Human Agent

**Preconditions:**

* Human Agent is viewing the MAP Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
1. This use case starts when a Human Agent selects _Select a Type_ from the MAP Home Page.
1. The system responds by presenting a drop menu that includes a list of the names of existing Holon Types as well as the option to _DEFINE A NEW HOLON TYPE_. 
1. The agent selects their desired option.
1. If the agent selected _DEFINE A NEW HOLON TYPE_, the system stages a new Holon Type for editing and then includes [UC: Edit Holon Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Holon-Type).  Otherwise, the system responds by displaying the selected holon type within the _Canvas Viewing Area_ of the MAP Home Page. The following options are presented:
     * The **Select a Holon** menu is displayed in the _Canvas Tool Bar_ and populated with the list of holons of the selected Holon Type. The options to _Select a Holon_ or _Create New Holon_ are enabled.
     * **Edit** -- offers the option to edit this Holon Type (i.e., begin working on a new version of this Holon Type).
     * **Clone** -- offers the option to clone this Holon Type start working on the first version of a new Holon Type
     * **Close** -- offers the option to stop viewing the selected Holon Type
1. The agent selects one of the available options.
1. If the agent selects:
     * _Select a Holon_, include [UC: View and Update Holon](https://github.com/evomimic/map-proto1/wiki/UC:-View-and-Update-Holon)
     * _Create New Holon_, include [UC: Create Holon](https://github.com/evomimic/map-proto1/wiki/UC:-Create-Holon)
     * _Edit_, then stage a new version of this Holon Type for editing by deriving it from the selected Holon Type and include [UC: Edit Holon Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Holon-Type) for the newly staged Holon Type.
     * _Clone_, then stage a new Holon Type by doing a deep copy of the selected Holon Type and then include [UC: Edit Holon Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Holon-Type) for the newly staged Holon Type.
     * _Close_, then both the Canvas Viewing Area and the Select a Holon drop list is cleared and this use case ends.

## Alternate Flows

## Wireframes

## Issues

* [Issue #6 :  Code & Test Select and View Holon Type](https://github.com/evomimic/map-proto1/issues/6)

* [Issue #10: Code & Test Code & Test CreateNewHolonType Command object](https://github.com/evomimic/map-proto1/issues/10)

# Implementation Notes:

* The _Holon Type Drop List_ is an instance of a _Single-Select Drop List Action Visualizer_. See [Property Visualizers](https://app.gitbook.com/s/-Mgr-A9gty1QVUBTbFyp/dahn-human-experience-of-the-map/dahn-visualizers/property-visualizers) in the MAP Gitbook for more details. To use this visualizer, the list string values to display can be retrieved from the type_name attributes of the HolonTypes returned by the `GetAllHolonTypes` fn.

* For the _DEFINE A NEW HOLON TYPE_ flow, the `CreateNewHolonType` `Command` object (delivered via [Issue #10](https://github.com/evomimic/map-proto1/issues/10)), can be passed to the `ActionsController` to get the `HolonTypeBuilder` used to stage updates for the new _HolonType_ 



