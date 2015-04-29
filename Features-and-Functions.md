# Features in the Grand Plan

Here is the start of a laundry list of TODOs.

## Mathematical Features
* Lazy symbolic evaluation
* Algebraic transforms and substitutions for expression and equation evolution
* Dimensional analysis and validation across all levels of each expression
* Integer, Real, Complex, Vector, Matrix, Tensor and Logic type system plugins
* Operators with rules of replacement and inference (assoc, comm, dist, elimination, etc.)
* Plugins for SI and US Customary unit systems
* Implicit unit conversions to common base dimensions (including affine transforms)
* Constants expression evaluations retain symbolic products
* Numeric evaluations retain rational forms (symbols * numerator/denominator)

## Operational Features
* LaTex and mMeddle format symbolic expression entry
* MathML and LaTex math format outputs for document ready math
* Workspace composition that incorporates other live math documents
* 100% undo/redo for every document, section, expression change

## Program Design Features
* Follows [semantic versioning](http://semver.org/) for releases
* Hosted from day 1 on cloud servers supporting high availability
* Persistent storage based on scalable technologies (MongoDB)
