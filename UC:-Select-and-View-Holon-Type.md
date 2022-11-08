**Description:** This use case enables a Human Agent to select and view a desired Holon Type from the list of defined Holon Types within a MAP meta-space. Optionally, they can create a new Holon Type. 

**Actor:** Human Agent

**Preconditions:**

* Human Agent is viewing the MAP Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
1. This use case starts when a Human Agent selects _Select a Type_ from the MAP Home Page.
1. The system responds by presenting a drop menu that includes the option to _DEFINE A NEW HOLON TYPE_ as well as a list of the names of existing holon types.
1. The agent selects their desired option.
1. If the agent selected _DEFINE A NEW HOLON TYPE_, include [UC: Define Holon Type](https://github.com/evomimic/map-proto1/wiki/UC:-Define-Holon-Type). Otherwise, the system responds by displaying the selected holon type within the _Canvas Viewing Area_ of the MAP Home Page. The following options are presented:
* The **Select a Holon** menu is displayed in the _Canvas Tool Bar_ and populated with the list of holons of the selected Holon Type. The options to _Select a Holon_ or _Create New Holon_ are enabled.
* **Edit** -- offers the option to edit this Holon Type (i.e., begin working on a new version of this Holon Type).
* **Clone** -- offers the option to clone this Holon Type start working on the first version of a new Holon Type
* **Close** -- offers the option to stop viewing the selected Holon Type
1. The agent selects one of the available options.
1. If the agent selects _Edit_, include [UC: Edit Holon Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Holon-Type) for the selected Holon Type.
1. If the agent selects _Clone_, that stage a new Holon Type by doing a deep copy of the selected Holon Type and then include [UC: Edit Holon Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Holon-Type) for the newly staged Holon Type. 
1. If the agent selects Close, both the Canvas Viewing Area and the Select a Holon drop list is cleared and this use case ends.

## Alternate Flows

## Wireframes

## Issues

