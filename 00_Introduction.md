---
title: Introduction
---

Relaxor and morphotropic materials are known for their exceptional dielectric and piezoelectric properties, which are highly valuable for applications in sensors, actuators, and other electromechanical systems. Relaxor materials exhibit a broad, frequency-dependent dielectric response, which is linked to their diffuse phase transitions and the presence of disordered polar nanoregions. Morphotropic materials, on the other hand, exhibit enhanced electromechanical properties near morphotropic phase boundaries, where changes in crystal symmetry contribute to high piezoelectric performance. Traditionally, these materials have been studied using techniques like [@wiki:X-ray_diffraction]() (XRD), which provides insights into average crystal structures, phase transitions, and lattice parameter changes. However, traditional XRD does have limitations when it comes to resolving local, nanoscale structural variations, especially in systems with complex local disorder or heterogeneities [@10.1103/PhysRevB.104.224105].

To overcome these limitations, [@wiki:Scanning_transmission_electron_microscopy]() (STEM) has provided a novel and powerful approach for studying relaxor and morphotropic materials by enabling direct imaging of atomic coordinates at the nanoscale. For [@wiki:perovskites](), STEM allows visualization of A and B cation columns and, in some cases, even oxygen atoms, offering an unprecedented level of detail for understanding atomic arrangements [@10.1038/nmat1191]. Despite these advances, the key challenge remains to derive meaningful information about phases and ferroic structures from this atomic-level data. Traditionally, this has involved mapping physical fields such as polarization and octahedral tilts, inferred from the atomic positions. While this approach is effective, it is limited by the need to apply predefined physical models, which can introduce bias and limit the discovery of new structural insights [@10.1007/978-1-4419-7167-8_17].

In this work, we have developed a notebook that demonstrates the use of a [@wiki:Variational_autoencoder]() (VAE) approach for analyzing the structure of disordered crystalline solids. This method provides a data-driven means to extract latent structural features without the bias of physical model assumptions, making it a powerful tool for understanding complex materials [@10.1021/acsnano.1c02104]. The VAE framework is designed to learn intrinsic representations from atomic-scale imaging data, which can then be used to identify patterns and correlations that may not be evident using traditional analysis methods. Our approach is universally applicable to similar material systems, and the developed notebook can be directly utilized by researchers with their own data, offering a versatile tool to explore and gain insights into the structures of disordered crystalline materials [@10.1038/s41524-024-01250-5].

## Material system

The experimental dataset used throughout this tutorial consists of atomic-resolution high-angle annular dark-field scanning transmission electron microscopy (HAADF-STEM) images of Sm-doped BiFeO$_3$ (Sm$_x$Bi$_{1-x}$FeO$_3$), a multiferroic material with an ABO$_3$ perovskite structure. In this system, Bi and Sm occupy the A-sites, while Fe occupies the B-sites of the perovskite lattice. Substitution of Bi by Sm modifies the local lattice geometry and ferroelectric ordering, leading to composition-dependent structural transformations between ferroelectric, antiferroelectric, and nonpolar phases [@10.1038/s41524-020-00396-2].

From a conventional microscopy perspective, several physically meaningful descriptors can be extracted from these images. The atomic-column intensities provide information about local chemistry owing to the atomic-number dependence of HAADF contrast. In particular, variations in the A-site column intensities can reflect local variations in Bi and Sm occupancy. The atomic-column positions, on the other hand, allow determination of the local projected lattice parameters $a$ and $b$ along two crystallographic directions. Additional structural descriptors, including the lattice parameter ratio $a/b$, the interaxial angle $\theta$, and the projected unit-cell area, characterize local lattice distortions.

Of particular interest in this material is the local ferroelectric polarization, which is associated with the relative displacement of the cation sublattices from their centrosymmetric configuration. For each projected unit cell, the polar displacement can be characterized by the position of the central Fe column relative to the geometric center of its four neighboring A-site columns:

$$
\mathbf{d} = \mathbf{r}_{\mathrm{Fe}} -
\frac{1}{4}\sum_{i=1}^{4}\mathbf{r}_{A_i}.
$$

This relative displacement serves as a structural proxy for the projected ferroelectric polarization [@10.1038/s41524-021-00613-6]. The two components, $d_x$ and $d_y$, describe the polar displacements along the horizontal and vertical directions of the STEM image, respectively. The magnitude and orientation of the polar displacement are given by

$$
|\mathbf{d}| = \sqrt{d_x^2 + d_y^2},
$$

and

$$
\phi = \operatorname{atan2}(d_y,d_x).
$$

Spatial variations in these quantities provide information about local polar ordering, polarization orientations, and the spatial organization of ferroic domains and their boundaries. 

In addition to these intrinsic material characteristics, the intensities, shapes, and apparent positions of atomic columns can be influenced by imaging conditions, particularly specimen thickness and local mistilt. Consequently, the experimental images contain overlapping contributions from local chemistry, lattice geometry, polar distortions, and imaging effects. Distinguishing these contributions provides a physically meaningful benchmark for evaluating the latent representations learned by the different VAE architectures discussed in this tutorial.
