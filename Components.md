# Components of ProvingGround

The code is divided into _projects_ and _packages_. The division into projects is partly based on what can run in the browser (via _scala-js_) and what needs to run locally (on a _jvm_). In terms of functions, our code consists of the following components.

* __Foundations__ : this is essentially an implementation of _Homotopy Type Theory_.
* __Learning__ : based on an abstract framework for _generative models_ and associated costs, flows etc., evolution of finite distributions and generation of equations from generative models, and special rules encapsulating various heuristics (such as backward reasoning).
* __Translation__ : a general recursive translation framework is implemented, with some special rules for using the output of parsers, as well as a target language. This is meant to be a major component but is only slightly developed so far.

## Projects

The following are the active projects:

* __core__ : most of the code is in this project; it consists of all the stuff that is important and can run both locally and in a browser (essentially no _java dependency_ or _filesystem access_).
* __leanlib__ : this is code that is generated from the lean library into our format.
* __mantle__ : this mainly consists of the interfaces, including a web server that allows access to some features. There is also some stuff that uses java dependencies.
* __nlp__ : the natural language processing components. Note that some core parts of this (such as the target language) are in the core.
* __client__ : this is the scala-js interface to run in the browser.

## Packages

The more meaningful division is into packages, which span across projects. We describe these below.

* __provingground__ : this has
  * the implementation of our foundations - _Homotopy Type Theory_ - _except_ inductive types and induction/recursion (which are complex enough to get their own package) and representations using scala objects (which are formally not part of HoTT).
  * probability distributions including finite ones.
  * a few utilities.
* __provingground.induction__ : inductive types, induction and recursion.
* __provingground.scalahott__ : representations of objects in Homotopy Type Theory by scala objects.
* __provingground.learning__ : the other large component besides foundations, with learning using generative models.
* __provingground.translation__ : an abstract translation framework, natural language processing and other translation tasks such as formatted printing and translation to and from storage formats.
* __provingground.library__ : mathematics in our format, including created by code generation from Lean Theorem Prover.
* __provingground.interface__ : interfaces.
* other packages - these are not active.
