# Motivation
We have had several months working with the current structure and have succeeded in getting an very simplistic end-to-end path working. We've also had numerous challenges along the way. As we prepare now to ramp up the functionality of the prototype, a re-packaging seems to be called for.

#Proposal
### Drop the attempt at separating api from implementation.
* too many challenges trying to work around the limitations of Rust traits
In Java, this i, a powerful pattern for managing dependencies and simplifying evolution, has proven very challenging in Rust. 