Welcome to the **tribem** wiki!

**tribem** is a Matlab boundary element method code using triangular dislocation elements (TDEs) written primarily for solving problems associated with faulting. The code is similar to [Poly3D](https://github.com/stgl/poly3d) but is (presently) limited to use of triangular elements.

There are two versions of **tribem**: `tribemx.m` for Cartesian coordinates, and `tribem.m` for geographic coordinates. 

The basis of **tribem** is the set of algorithms relating slip on TDEs to displacement and strain throughout a homogeneous elastic half-space, as described by [Meade (2007)](https://doi.org/10.1016/j.cageo.2006.12.003). These algorithms are implemented in Matlab as the [tridisl](https://github.com/jploveless/tridisl) suite, which uses the Parallel Computing Toolbox to parallelize the calculation of displacement and strain due to unit slip on each triangular dislocation element.

**tribem** can simulate a range of faulting problems. Each fault is discretized using triangular dislocation elements. On every element, traction or slip must be prescribed in 3 component directions: parallel to strike, parallel to dip, and normal to the element. **tribem** will then calculate the slip or traction left unprescribed in each of these directions.

In addition to solving for slip and traction on fault elements, **tribem** can use the slip distribution on all faults to calculate the displacement, strain, and stress at specified coordinates throughout the elastic half-space.
