## Widget learning

We have a learning system that can be though of as a system for learning to make and identify useful _widgets_, where widgets have certain _properties_ which we desire. Thus, the set up is as follows.

* We have a (finite) probability distribution on widgets to start with.
* Widgets can be transformed and combined to make new ones.
* Widgets map to property, on which we have a (typically infinite) probability distribution given by weights.
* Each widget has a property (for the moment unique), but there are properties corresponding to which there are no widgets.
* Our goal is to find widgets, if they exists, with desired properties.

### What we learn

* Given a property as a goal and an initial set of widgets, we can generate new widgets and look for one with the given property.
* It is better to make transformations with given weights, and starting from an initial set of widgets containing many useful ones.
* We try to learn what are useful widgets and good weights.

## The learning process.

* The evolution function gives a finite distribution on widget (element of FD[W]) given
    - an initial finite distribution
    - a finite distribution on transformations and combinations.
    - number of steps.
* These give a function f from FD[W] to itself, which has a gradient (given in the code).
* There is also a function g from FD[W] to FD[P], the space of finite distributions on properties, induced by mapping widgets to their properties. This also has a gradient.
* The composition h of f and g gives a function FD[W] to FD[P]
* We have a feedback flow on FD[P], namely we move a finite distribution towards a given distribution on properties.
* The feedback flow on FD[P] conjugated by h gives a feedback flow on FD[W]
* We evolve FD[W] by such a flow, along with some pruning etc.