Welcome to the tribem wiki!

**tribem** is a Matlab boundary element method code using triangular dislocation elements (TDEs) written primarily for solving problems associated with faulting. The code is similar to [Poly3D](https://github.com/stgl/poly3d) but is limited to use of triangular elements.

The basis of **tribem** is the set of algorithms relating slip on TDEs to displacement and strain throughout a homogeneous elastic half-space, as described by [Meade (2007)](https://doi.org/10.1016/j.cageo.2006.12.003). These algorithms are implemented in Matlab as the [tridisl](https://github.com/jploveless/tridisl) suite, which uses the Parallel Computing Toolbox to parallelize the calculation of displacement and strain due to unit slip on each triangular dislocation element.  