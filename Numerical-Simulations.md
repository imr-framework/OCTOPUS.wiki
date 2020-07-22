
1. Forward model:
* Original image: Shepp-Logan phantom (192x192)
* Trajectories: Cartesian (192 lines) and spiral (310 points, 54 shots)
* Field map: smooth 'realistic' 
  * Ranges for cartesian case: -/+ 1600, -/+3200 and -/+4800 Hz
  * Ranges for spiral case: -/+250, -/+500 and -/+750

2. Correction with CPR, fs-CPR and MFI (Lx2). *Note: For the spiral trajectory the image is sampled twice along the spiral trajectory which induces other reconstruction errors (spiral artifact + gridding artifact)

![](https://github.com/imr-framework/OCTOPUS/blob/master/JOSS_figs/Imagen7.png)
<p align="center">Figure 1 - Numerical simulation inputs and results.</p>