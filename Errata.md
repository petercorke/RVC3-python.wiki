This page contains errors and clarifications for the book.  To report an erratum please post an Issue on GitHub and use the errata template.

**Jump to:** [Chapter 2](#chapter-2) · [Chapter 6](#chapter-6) · [Chapter 7](#chapter-7) · [Chapter 11](#chapter-11) · [Chapter 12](#chapter-12) · [Chapter 13](#chapter-13) · [Chapter 14](#chapter-14) · [Chapter 15](#chapter-15) · [Appendix B](#appendix-b) · [Appendix C](#appendix-c)

Most entries are errors in the book itself.  Entries marked *Code change since publication* are not mistakes: the book's code was correct when it was written, but the Toolboxes it depends on (or NumPy) have since changed, so the printed code needs a small edit to run today.  The code in the [notebooks](https://github.com/petercorke/RVC3-python) already has these edits.  Printed code that still runs, perhaps with a `DeprecationWarning`, is not listed.

## Chapter 2

### page 52, §2.3.1.2

*Code change since publication.* `tripleangledemo` is now an installed command rather than a module, so `%run -m tripleangledemo` as printed gives `'tripleangledemo' is not a valid modulename`.  Use
```
>>> !tripleangledemo
```
in a notebook, or run it directly from the shell
```
$ tripleangledemo
```
Notebook fix [RVC3-python#45](https://github.com/petercorke/RVC3-python/pull/45); cause: RTB [PR #600](https://github.com/petercorke/robotics-toolbox-python/pull/600).

### page 77, §2.4.8

*Code change since publication.* Same change for `twistdemo`: use `!twistdemo` in a notebook instead of `%run -m twistdemo`, or run it directly from the shell as `$ twistdemo`.  Notebook fix [RVC3-python#45](https://github.com/petercorke/RVC3-python/pull/45); cause: RTB [PR #600](https://github.com/petercorke/robotics-toolbox-python/pull/600).

## Chapter 6

### page 222, Fig 6.10

There is an error in computing the confidence bounds (the pink regions), they are overestimated (more generous) in the figure. This has been fixed in RTB v1.4.5.  For 95% confidence interval `plot_error` mistakenly used the 2-D chi-squared radius, 2.448σ, rather than the correct 1-D 95% bound which is 1.960σ;


### page 225, (6.22) [Issue #15](https://github.com/petercorke/RVC3-python/issues/15)

This is the insertion Jacobian for the SLAM case, not the landmark-only case as it should be.  For the landmark-only case the Jacobian is
```math
{\bf Y}_z = \frac{\partial {\bf y}}{\partial {\bf z}} = \left( \begin{array}{c|c}
{\bf 1}_{M \times M} & {\bf 0}_{M \times 2} \\
{\bf 0}_{2 \times M} & {\bf G}_z
\end{array} \right)
```

For the SLAM case (6.22) applies using the definition of $\mathbf{G}_x$ from (6.27).

### page 238 [Issue #13](https://github.com/petercorke/RVC3-python/issues/13)

Incorrect variable, the line
```
>>> Q = np.diag([0.1, 0.1, np.deg2rad(1)]) ** 2;
```
should be
```
>>> R = np.diag([0.1, 0.1, np.deg2rad(1)]) ** 2;
```
which is passed to the `ParticleFilter` class a few lines later.

## Chapter 7

### pages 265, 273, 277, §7.1.2.2, §7.1.4, §7.1.5

*Code change since publication.* `models.list()` was replaced by `models.catalog()`, and the `type` argument became `mtype`.  The printed
```
>>> models.list(type="ETS")
>>> models.list(type="URDF")
>>> models.list(type="DH")
```
should be
```
>>> models.catalog(mtype="ETS")
>>> models.catalog(mtype="URDF")
>>> models.catalog(mtype="DH")
```
Notebook fix [RVC3-python#29](https://github.com/petercorke/RVC3-python/pull/29); cause: RTB [PR #558](https://github.com/petercorke/robotics-toolbox-python/pull/558).

### page 270, §7.1.4

*Code change since publication.* `ERobot.URDF_read()` was removed and the xacro files named in the book are no longer bundled.  Instead of
```
>>> urdf, *_ = ERobot.URDF_read("ur_description/urdf/ur5_joint_limited_robot.urdf.xacro")
```
use the module-level function with a robot name
```
>>> from roboticstoolbox.models.URDF.URDFRobot import URDF_read
>>> urdf, *_ = URDF_read("ur5")
```
Notebook fix [RVC3-python#35](https://github.com/petercorke/RVC3-python/pull/35).

### page 275, Table 7.2 [Issue#24](https://github.com/petercorke/RVC3-python/issues/24)

The entry for $\theta_j$ is incorrect, it should be "The angle between the $x_j$ and $x_{j+1}$ axes about the $z_j$ axis".

In most textbooks using **standard** Denavit-Hartenberg notation (eg. Siciliano, other editions of RVC) the joints are numbered 1 to N, and the links from 0 to N – oddly joint $j$ rotates around $z_{j-1}$.  **Modified** Denavit-Hartenberg notation is perhaps more logical
and has joint $j$ rotating around $z_{j}$.

For the Python toolbox the joints are numbered 0 to N-1 (Python indexing) and the description of **standard** Denavit-Hartenberg notation differs from *all other reference sources* – joint $j$ rotates around $z_{j}$.  TBH this seemed like a good idea at the time but I think just adds confusion – and further exacerbated by the error in the table.

Bottom line, avoid Denavit-Hartenberg parameters as much as you can and embrace ETS notation!  

## Chapter 11

### pages 422, 430, §11.1, §11.2

*Code change since publication.* `Image.stats()` is no longer callable.  `.stats` is now a property returning a dict, and the method that prints the summary is `.printstats()`, so `street.stats()` becomes
```
>>> street.printstats()
```
Notebook fix [RVC3-python#35](https://github.com/petercorke/RVC3-python/pull/35); cause: MVTB [v2.0.0 release](https://github.com/petercorke/machinevision-toolbox-python/releases/tag/v2.0.0).

### pages 430, 442, §11.1.7, §11.5 (also page 647, §14.8.2)

*Code change since publication.* The `Image.Zeros()`, `Image.Constant()` etc. class methods now take the image size as a keyword-only `size=` tuple.  The printed
```
>>> canvas = Image.Zeros(1000, 1000, dtype="uint8")
>>> K = Image.Constant(21, 21, value=1/21**2)
```
should be
```
>>> canvas = Image.Zeros(size=(1000, 1000), dtype="uint8")
>>> K = Image.Constant(value=1/21**2, size=(21, 21))
```
Notebook fix [RVC3-python#29](https://github.com/petercorke/RVC3-python/pull/29); cause: MVTB [v2.0.0 release](https://github.com/petercorke/machinevision-toolbox-python/releases/tag/v2.0.0).

## Chapter 12

### page 498, §12.1.3.3

*Code change since publication.* With NumPy 2.0 or later `np.linalg.eig()` always returns complex arrays, even when the eigenvalues are real.  For the symmetric matrix `J` use `eigh`, which returns real values
```
>>> lmbda, x = np.linalg.eigh(J)
```
Notebook fix [RVC3-python#35](https://github.com/petercorke/RVC3-python/pull/35); cause: [NumPy 2.0 release notes](https://numpy.org/doc/stable/release/2.0.0-notes.html).

## Chapter 13

### Chapter 13, page 562, (13.3.1)

The equation for $\phi$ should be
```math
\phi = \tan^{-1} \frac{-Y}{X}
```
to match the x- and y-axis conventions shown in Fig. 13.16.  That error has also been fixed in the code (pushed to GH 2025-03-02 MVTB [commit 7af0aa4](https://github.com/petercorke/machinevision-toolbox-python/commit/7af0aa414b150cd39973e7d18fa25d7868f27cc8)).

### Chapter 13, page 564, (13.3.2)

The equation for $\theta$ should be
```math
\theta = \tan^{-1} \frac{Z}{\sqrt{X^2+Y^2}} + \frac{\pi}{2}
```
Unfortunately, the code implementation for $\theta$ within `CatadioptricCamera.project_point()` has a different error.  Correcting that code error (pushed to GH 2025-03-02 MVTB [commit 7af0aa4](https://github.com/petercorke/machinevision-toolbox-python/commit/7af0aa414b150cd39973e7d18fa25d7868f27cc8)) we get an alternative version of Fig 13.20.  This version exhibits much more distortion because the cube is quite close to the camera.

![fig13_20](https://github.com/user-attachments/assets/ed559a77-74ee-4d8c-951a-7b49d954b268)

### page 571, §13.4.1

The Greek letters in the axis labels need raw strings, otherwise Python 3.12 reports `SyntaxWarning: invalid escape sequence '\p'`
```
>>> spherical.disp(axes=(r"$\phi$", r"$\theta$"));
```
Notebook fix [RVC3-python#35](https://github.com/petercorke/RVC3-python/pull/35).

### page 577, §13.6.1

The focal length is a typo, `f=3045` should be `f=4.25e-3` metres (it is in the same units as `rho=1.4e-6`).  With the printed value every call to `scene.fiducial()` silently fails to estimate a pose
```
>>> camera = CentralCamera(f=4.25e-3, imagesize=scene.shape,
...                        pp=(2016, 1512), rho=1.4e-6);
```
Notebook fix [RVC3-python#35](https://github.com/petercorke/RVC3-python/pull/35).

## Chapter 14

### page 648, §14.8.2

*Code change since publication.* `Image.paste()` no longer modifies the image in place, it returns a new image.  The printed calls
```
>>> composite.paste(images[0], (0, 0));
>>> composite.paste(tile, topleft, method="blend");
```
must assign the result
```
>>> composite = composite.paste(images[0], (0, 0));
>>> composite = composite.paste(tile, topleft, method="blend");
```
Notebook fix [RVC3-python#35](https://github.com/petercorke/RVC3-python/pull/35); cause: MVTB [commit 9afa287](https://github.com/petercorke/machinevision-toolbox-python/commit/9afa287a7) "Image immutability".

### page 651, §14.8.3

The visual odometry example processes all 251 stereo pairs, which takes several minutes.  The notebook runs
```
>>> %run -m visodom 50
```
to process only the first 50 frames; omit the argument for the full sequence.  Notebook change [RVC3-python#45](https://github.com/petercorke/RVC3-python/pull/45).

## Chapter 15

### page 683, §15.2.2

*Code change since publication.* The logged state of a clock is now the attribute `.X`, not `.x`, so
```
>>> plt.plot(out.clock0.t, out.clock0.X)
```
Notebook fix [RVC3-python#45](https://github.com/petercorke/RVC3-python/pull/45); cause: bdsim [commit f7ba8b4](https://github.com/petercorke/bdsim/commit/f7ba8b4), a refactor with no separate PR.

## Appendix B

### page 721, §B.2.1

*Code change since publication.* `eigdemo` is now an installed command, use `!eigdemo 1 2 3 4` in a notebook instead of `%run -m eigdemo 1 2 3 4`, or run it directly from the shell as `$ eigdemo 1 2 3 4`.  Notebook fix [RVC3-python#45](https://github.com/petercorke/RVC3-python/pull/45); cause: RTB [PR #600](https://github.com/petercorke/robotics-toolbox-python/pull/600).

## Appendix C

### page 730, §C.1.4

*Code change since publication.* Same NumPy 2.0 change as for page 498: for the symmetric matrix `E` use `e, v = np.linalg.eigh(E)`, otherwise the complex result breaks the following `plot_arrow()` call.  Notebook fix [RVC3-python#35](https://github.com/petercorke/RVC3-python/pull/35); cause: [NumPy 2.0 release notes](https://numpy.org/doc/stable/release/2.0.0-notes.html).
