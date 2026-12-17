
---
title: Translationally and Rotationally Invariant VAE
---

In this section, we incorporate both translational and rotational invariances within the VAE framework. Explicit parameterization of translational ($t_x$, $t_y$) and rotational ($\theta$) degrees of freedom enables the separation of positional and orientational variations from the remaining structural and contrast variations encoded in the latent variables ($z_1$, $z_2$).

:::{figure} #app:trVAE_manifold_1
:name: trVAE_manifold_1
:placeholder: ./figures/trVAE_manifold_placeholder.png
(a) The latent manifold generated from the trVAE demonstrates the reconstructed structure across the latent space. (b) The latent space distribution with KDE highlights clusters.
:::

The formation of distinct clusters in the latent space reflects the presence of recurring atomic environments within the experimental dataset. In Sm-doped BiFeO$_3$, the diversity of these environments originates from variations in local chemistry, lattice geometry, polar distortions, and imaging conditions. Explicit treatment of translations and rotations facilitates the encoding of atomic-column intensity, morphology, and structural variations within the remaining latent dimensions.

:::{figure} #app:trVAE_latent_1
:name: trVAE_latent_1
:placeholder: ./figures/trVAE_latent_placeholder.png
Spatial maps of the latent variables ($z_1$, $z_2$), translational components ($t_x$, $t_y$), and rotational component ($\theta$) obtained from the trVAE.
:::

The interpretation of the latent representations is closely related to the physical characteristics of Sm-doped BiFeO$_3$ described in the Introduction. Variations along $z_2$ are interpreted in terms of atomic-column intensity and morphology. The difference in atomic number between Bi and Sm gives rise to chemical contrast at the A-site columns, while specimen mistilt modifies the intensity distribution and apparent symmetry of atomic columns. The $z_2$ representation therefore reflects overlapping contributions from chemical contrast and imaging-induced distortions, without explicitly separating their individual effects.

The translational components, $t_x$ and $t_y$, quantify the displacement of atomic features along the horizontal and vertical directions of the image patches. In Sm-doped BiFeO$_3$, ferroelectric ordering manifests as relative displacements between the A-site and B-site cation sublattices. This provides a physical basis for interpreting the spatial distributions of $t_x$ and $t_y$ in relation to the two projected components of local polar displacement.

The rotational component, $\theta$, characterizes the orientation of local atomic features. Polar distortions introduce directional asymmetry into the projected atomic structure, establishing a physical connection between the learned rotational degree of freedom and the orientation of local polar distortions.

The distinction between these representations is particularly important: $z_2$ describes contrast and morphological variations, $t_x$ and $t_y$ describe positional variations, and $\theta$ describes orientational variations. Although these learned quantities are not direct measurements of chemistry or polarization, their interpretation in terms of the underlying material physics illustrates the utility of incorporating explicit geometric degrees of freedom within the VAE framework.
