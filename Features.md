Flow123d is a solver for simulation of saturated water flow and transport of dissolved substances in fractured porous media. Principal language C++. Its key features are:

** Complex geometries consisting of elements of different dimensions **
[[Image(mesh_small.2.gif, 120px, align=right, link=wiki:Features/Flow)]]
* Convenient for modelling 2D and 1D fractures
* Native support of [GMSH](http://www.geuz.org/gmsh) meshes
* Compatible interconnection of geometries
* Non-compatible interconnections (under development)
* [wiki:Features/Geometries Read more...]

** Darcian flow in fractured porous media **
* Coupling on interfaces between adjacent dimensions
* Mixed-hybrid formulation providing accurate velocity approximation
* Efficient implementation using Schur complement
* Unsteady model for non-zero storativity
* [wiki:Features/Flow Read more...]

** Advection-diffusion equation for solute transport ** [[Image(test2-transport.jpg, 120px, align=right, link=wiki:Features/Transport)]]
* Simple finite volumes with explicit timestepping for pure transport (without diffusion)
* Robust Discontinuous Galerkin + implicit timestepping for transport with hydrodynamic diffusion
* Support for arbitrary number of substances
* [wiki:Features/Transport Read more...]

** Reactions, adsorption, dual porosity **
* adsorption and reaction models are coupled with transport models using the operator splitting method
* efficient implementation of linear and non-linear adsorption using interpolation tables
* decays
* dual porosity model

** Parallel computing **
* parallel assembly, Schur complements, solver for Darcy flow model
* parallel finite volume explicit transport
* currently scalable up to 100 processors

** Input and Output interface **
* structured input using JSON file format
* almost all parameters can be arbitrary space-time field
* output to VTK and GMSH formats
* [wiki:Features/IO Read more...]

** Active development **
* XFEM method for modelling wells (1D-3D coupling)
* Methods for coupling of equations (Darcy flow) on non-compatible 2D-3D and 1D-2D meshes modeling preferential paths. [paper](http://www.iam.fmph.uniba.sk/algoritmy2012/zbornik/21Brezina.pdf)
* [Balancing domain decomposition](http://www.math.cas.cz/~sistek/software/bddcml.html) parallel solver [preprint](http://bacula.nti.tul.cz/~jan.brezina/flow123d_publications/bddc_hybrid.pdf)
* [wiki:Features/Developement Read more...]