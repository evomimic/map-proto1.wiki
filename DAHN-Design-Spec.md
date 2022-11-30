This page specifies the design of the Dynamic, Adaptive Holon Navigator (DAHN) for the prototype.

## DAHN Client Tech Stack
This iteration of DAHN will be implemented in TypeScript, using the Angular framework and the following additional components:
_**<Thomas: please supply these>**_

## Iterative Development

DAHN depends upon robust _Metaspace_ and _HolonSpace_ capabilities that don't yet exist. For now, we need to bootstrap some elements that will eventually be replaced by DAHN. 

Nevertheless, the prototype offers the opportunity to begin to flesh out some DAHN elements:
* _**DAHN Visualizers**_ -- DAHN specifies six types of _visualizers_: _Canvas_, _Action_, _Node_, _Property_, _Graph_ and _Collection_. The wireframes for the Prototype suggest that the first four of these six types of visualizers will be needed. Therefore, initial (basic) implementations of _Canvas_, _Action_, _Node_ and _Property_ visualizers should be developed in the prototype. 

* _**Design System**_. A minimalist _design system_ based on [Material 3](https://m3.material.io) will be used for the prototype. A `DesignSystem` class will be used to store elements of the design system.

* _**Visualizer Object Model**_ -- 

## Presentation Tier Design Tradeoffs

* _**Favor working code over "reach" features.**_ For the prototype, an overarching goal is to get _something_ working as soon as possible. We will learn a ton about both the problem and solution options by just getting stuff working. Subsequent iterations can then incrementally add functionality. Of course, this means that periodic re-factoring of the code will be needed and is to be expected. That's OK. 
* _**Dynamic Visualizer Selection**_. The core of the DAHN design is a _visualizer selector function_ that dynamically selects visualizers at runtime. This is an essential capability that it is important to design carefully. So exploring this design space early will be valuable in guiding on-going design. However, the prototype will initially be built using a static set of visualizers. The intent is to support a very basic selector function (with simplistic, perhaps hard-coded, rules) for choosing visualizers. 
* _**Explicit vs. Continuous Saves.**_
Many commercial apps now support a _continuous save_ feature that protects people against lost work resulting from forgetting to frequently hit the SAVE button. This is really effective at lessening frustration -- especially for apps supporting complex, open-ended work like text editing, graphical design, etc. However, the prototype use cases offer fairly small, discrete units of work (creating/updating a `TypeDescriptor`). Furthermore, supporting _continuous save_ requires a fair amount of mechanism. And the prototype persistence mechanism (holochain) is not well suited to lots of small stores (e.g, after every keystroke). Therefore, the prototype design will adopt an _explicit save_ approach. In other words, `TypeDescriptor` information will only be persisted when the human agent hits the `Submit` button following a series of edits.   
* _**Undoable Commands**_. The ability to support undo/redo is an important usability feature that is relatively straightforward to implement if designed in from the outset. Therefore, the prototype will support undo/redo at a command level. Initially, the commands will be relatively coarse-grained. Finer-grained commands (supporting finer-grained undo) can be adopted later, if desired. 
* _**Internationalization.**_ Designing for internationalization is out of scope for the initial prototype.  
* _**Accessibility**_. Designing for accessibility is out of scope for the initial prototype.  
* _**[Responsive Web Design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design)**_. Responsive design is out of scope for the initial prototype.
* _**[Material 3 Design](https://m3.material.io)**_ is specified for DAHN and its use is preferred for the prototype. However, Material 3 components are not scheduled for release until late 2022, so Material 2 is the fall back.  
* _**[Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components)**_ is specified for DAHN and its use is preferred for the prototype.  
* _**[Design Tokens](https://m3.material.io/foundations/design-tokens/overview)**_ -- are specified for DAHN and their use is preferred for the prototype.
