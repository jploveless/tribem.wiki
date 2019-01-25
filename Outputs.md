### Required outputs

`[slip, trac] = tribemx(p, d, bc);`

will produce matrices of slip on every element and traction on every element. Depending on the specification of boundary conditions, some entries of `slip` and `trac` are simply the prescribed input values, while those not prescribed represent the calculated values. `slip` and `trac` are output with the same size as the input arguments `d` and `bc`. That is, if `d` specifies boundary conditions in the 3-column format, `slip` and `trac` will also be specified with columns [strike-parallel, dip-parallel, element-normal].

#### Visualizing fault results

To plot values of slip or traction on fault elements, use the utility `meshview`. For example, to plot strike-slip on all elements, call:

`meshview(p.c, p.v, slip(:, 1));`

if the inputs/outputs follow the 3-column format, or:

`meshview(p.c, p.v, slip(1:3:end));`

if the inputs/outputs follow the stacked format.

### Optional outputs

Optional output arguments include the matrices of partial derivatives used to relate fault slip to displacement, strain, stress, and traction, as well as displacement and/or stress calculated at specified observation coordinates. Calling:

`[slip, trac, o] = tribemx(p, d, bc, obs);`

will return structure `o`, containing fields

- `u`: Vector of calculated displacements at specified observation coordinates
- `s`: Vector of calculated stress tensor components at specified observation coordinates

Calling:

`[slip, trac, G] = tribemx(p, d, bc);`

will return structure `G`, containing fields

`u`: Matrix of partial derivatives relating fault slip to displacement (3\*nObs-by-3\*nEl)
