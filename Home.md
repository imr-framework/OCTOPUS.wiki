# Welcome to the OCTOPUS wiki!

Here you can learn more about the results accomplished using `OCTOPUS`.

## Numerical Simulations
1. Forward model:
* Original image: Shepp-Logan phantom (192x192)
* Trajectories: Cartesian (192 lines) and spiral (310 points, 54 shots)
* Field map: smooth 'realistic' 
  * Ranges for cartesian case: -/+ 1600, -/+3200 and -/+4800 Hz
  * Ranges for spiral case: -/+250, -/+500 and -/+750

2. Correction with CPR, fs-CPR and MFI (Lx2). *Note: For the spiral trajectory the image is sampled twice along the spiral trajectory which induces other reconstruction errors (spiral artifact + gridding artifact)

![](https://github.com/imr-framework/OCTOPUS/blob/master/JOSS_figs/Imagen7.png)
<p align="center">Figure 1 - Numerical simulation inputs and results.</p>

## In vitro experiments
1. Study design:
* ACR phantom 
* Off-resonance corrupted image: spiral sequence (310 points, 54 shots)
* GRE field map of the same slice (same FOV and matrix size) --> Phase unwrapping using FSL
  * 'Shimmed': Normal shimming conditions (X-shim: -181.29)
  * 'Mid-shimmed' (X shim: -90)
  * 'Not shimmed' (X-shim: 0)
* Gold standard: GRE sequence (same FOV and matrix size)

2. Correction of the spiral images with fs-CPR, MFI (Lx2) and CPR
![](https://github.com/imr-framework/OCTOPUS/blob/master/JOSS_figs/Imagen3.png)
<p align="center">Figure 2 - In vitro experiments phase unwrapped field maps, gold standard, spiral and correction images.</p>

