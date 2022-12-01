There are a number of packaging considerations:
* _**Git structuring elements**_: repositories, branches, directories 
**_Rust packaging elements_**: workspaces, packages, crates (library and binary), modules, and sub-modules
* _**Holochain packaging elements**_: DNAs, Zomes (Integrity and Coordination), hApps
* _**Architectural principles**_: separation of concerns, modularity, avoiding circular dependencies, evolvability, independent releasability
* _**Understandability**_: how intuitive is the overall repo structure? Does it follow common conventions and idioms?
* _**Fast refactoring vs. Modularity**_ : Prematurely imposing a highly modular structure (though beneficial in the long haul) can make re-factoring the structure difficult and time-consuming. While in early prototyping phases, the architecture is very fluid.  On the other hand, the viability of a modular structure is only understood when we actually try it out. It's hard to make micro services out of a monolith. Experimenting with architectural alternatives for the MAP is one of the goals of the prototype

The folders hierarchy within the map-proto1 github repository reflects the prototype architecture and holochain repository conventions.

Some guiding principles:
1. Each _**holochain zome**_ is realized as a Rust _**Library Crate**_.
1. All code must (ultimately) live in a zome, but independent library crates can be pulled into zomes.
1. A single zome may be included in more than one DNA -- i.e., DNA's are associated with zomes, but they don't aggregate them. So zomes, probably shouldn't be placed hierarchically under a particular DNA folder.
1. _Integrity zome_ code (and the library crates they include) must not be mixed with _coordinator zome_ code.
1. _Coordinator zomes_ depend upon _integrity zomes_, but not the other way around. So _path expressions_ in coordinator zome code are more sensitive to their place in the Rust packaging hierarchy.
1. Each _coordinator zome_ is typically fairly strongly coupled with a particular _integrity zome_, so the path to that _integrity zome_ should be fairly stable.
1. Clean separation of interfaces from implementation is an essential aspect of multiple design patterns (e.g., Strategy, Decorator, Chain of Responsibility)

