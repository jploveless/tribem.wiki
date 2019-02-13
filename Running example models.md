Two similar example models are included within **tribem**; this tutorial will describe `example.mat`.

To begin, load the example variables:

`load example.mat`

The workspace is populated with variables `bc`, `d`, `obs`, and `patch`, which represent the boundary condition types, boundary condition values, observation coordinates, and triangular elements, respectively (see [Inputs](Inputs)).

Examining the fields of `patch` shows:

     patch =
       struct with fields:

         c: [243×3 double]
         v: [386×3 double]
       nEl: [288 48 50]
        nc: [170 36 37]
        ...

Note that `nEl` and `nc` are both 3-by-1 arrays, containing the number of elements and nodes, respectively, in each of 3 faults. The length of these fields corresponds to the number of distinct faults. For this example, one fault represents a large, shallowly dipping fault, and the other two are smaller, more steeply dipping faults. To investigate further properties of each fault, it helps to define some index arrays:

    ends = cumsum(patch.nEl); % Define cumulative number of elements
    begs = [1, ends(1:end-1)+1]; % Define starting indices of each fault
With these indices, we could now, for example, plot an individual fault:

    meshview(patch.c, patch.v(begs(2):ends(2), :)) % Plot second fault
We can also look at the boundary conditions for individual faults. For example, let's look at the boundary conditions for the first 3 elements of the 3rd fault:

    d(begs(3)+(0:2), :)
    ans =
       0     0     0
       0     0     0
       0     0     0

All zero values are prescribed in the strike, dip, and element-normal directions. Let's now see what type of boundary conditions these are:

    bc(begs(3)+(0:2), :)
    ans =
      1     1     0
      1     1     0
      1     1     0

So, zero shear traction is prescribed in the strike and dip directions, and zero slip is prescribed in the element-normal direction.

The boundary conditions can be summarized for all three faults as:
- Fault 1: Zero strike-slip, unit dip-slip, and zero element-normal slip on all elements
- Fault 2: Zero shear traction in the strike and dip directions, zero element-normal slip
- Fault 3: Zero shear traction in the strike and dip directions, zero element-normal slip

Therefore, what **tribem** will do is:
1. Calculate tractions induced on Faults 2 and 3 by slip on Fault 1
2. Solve for strike-slip and dip-slip on Faults 2 and 3 necessary to relieve the shear tractions imposed by slip on Fault 1 (i.e., satisfy the shear traction-free boundary conditions)
3. Return full set of slip and traction values for all elements as `slip` and `trac` (see [Outputs](Outputs))

Outputs can be plotted by passing a third variable to `meshview`:

    meshview(patch.c, patch.v, slip(:, 2)); % Plot all dip slip
    meshview(patch.c, patch.v(begs(2):ends(3), :), slip(begs(2):ends(3), 2)); % Plot dip slip on Faults 2 and 3 only

In addition to these element-based calculations, passing the input argument `obs` will ask **tribem** to calculate displacement and stress (because `obs.v = 3`; see [Optional inputs](Inputs#optional-inputs)) at coordinates along a cross-section through the center of the faults. We can convert the discrete observation coordinates to a grid using:

    gridsize = [length(unique(obs.x)), length(unique(obs.z))];
    x = reshape(obs.x, gridsize);
    y = reshape(obs.y, gridsize);
    z = reshape(obs.z, gridsize);

Then, using these grids and reshaped displacement and/or stress quantities, we can make a `surf` plot:

    ux = reshape(out.u(1:3:end), gridsize); % Reshape displacement in x direction
    surf(x, y, z, ux)
    figure
    sxy = reshape(out.s(4:6:end), gridsize); % Reshape x-y shear stress
    surf(x, y, z, sxy)
