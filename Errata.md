This page contains error and clarifications for the book.  To create errata please post an Issue on Github and use the errata template.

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

For the SLAM case (6.22) applies using the definition of $`{\bf G}_x`$ from (6.27).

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


### Chapter 13, page 562, (13.3.1)

The equation for $\phi$ should be
```math
\phi = \tan^{-1} \frac{-Y}{X}
```
to match the x- and y-axis conventions shown in Fig. 13.16.  That error has also been fixed in the code (pushed to GH 2025-03-02 commit 7af0aa414b150cd39973e7d18fa25d7868f27cc8).

### Chapter 13, page 564, (13.3.2)

The equation for $\theta$ should be
```math
\theta = \tan^{-1} \frac{Z}{\sqrt{X^2+Y^2}} + \frac{\pi}{2}
```
Unfortunately, the code implementation for $\theta$ within `CatadioptricCamera.project_point()` has a different error.  Correcting that code error (pushed to GH 2025-03-02 commit 7af0aa414b150cd39973e7d18fa25d7868f27cc8) we get an alternative version of Fig 13.20.  This version exhibits much more distortion because the cube is quite close to the camera.

![fig13_20](https://github.com/user-attachments/assets/ed559a77-74ee-4d8c-951a-7b49d954b268)

