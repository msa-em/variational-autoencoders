
---
title: Conditional VAE
---

The previous analysis employed a shared latent representation for A-site and B-site cations, despite their distinct physical and chemical roles in the perovskite structure. To account for these differences, we introduce a conditional variational autoencoder (cVAE), using the crystallographic site identity as a categorical conditioning variable.

The conditioning labels are obtained by applying a two-component Gaussian mixture model (GMM) directly to the pixel intensities of image patches centered on atomic columns. In HAADF-STEM images of Sm-doped BiFeO$_3$, the A-site (Bi/Sm) and B-site (Fe) columns exhibit distinct contrast distributions owing to differences in their atomic numbers and local atomic environments. The resulting clusters are assigned to the two crystallographic sites, and their class labels are used as conditioning variables during cVAE training. This procedure requires neither elemental mapping nor predefined atomic templates and does not distinguish between individual Bi and Sm occupancies.

:::{figure} #app:CVAE_manifold_1
:name: CVAE_manifold_1
:placeholder: ./figures/CVAE_manifolds_placeholder.png
(a) Reconstructed latent manifolds conditioned on A-site- and B-site-centered atomic environments. (b) Latent space distributions with KDE highlighting clusters.
:::

The conditional latent manifolds reveal distinct patterns of structural variability for the two crystallographic sites. The A-site manifold exhibits smooth variations across the latent space, whereas the B-site manifold displays a different organization of local atomic configurations. These differences are interpreted in the context of atomic-column contrast, lattice distortions, and polar displacements associated with the two cation sublattices.

The presence of neighboring atomic columns in the reconstructed manifolds arises from the finite spatial extent of the extracted image patches. Conditioning identifies the crystallographic site of the central column but does not restrict the reconstruction to that column. Including neighboring columns is physically relevant because lattice distortions and polar displacements are defined through their relative positions. Their presence is therefore consistent with the reconstruction objective and does not inherently compromise the conditional representation. However, the latent variables describe site-centered atomic environments rather than the isolated properties of individual columns, and conditioning does not guarantee complete separation of contributions from the two sublattices.

:::{figure} #app:CVAE_latent_1
:name: CVAE_latent_1
:placeholder: ./figures/CVAE_latent_placeholder.png
Spatial maps of the latent variables obtained from the conditional VAE.
:::

The resulting latent maps exhibit anomalous variations in $z_1$ at the diffuse domain walls. To further investigate the structural origin of these variations, we subsequently incorporate translational and rotational invariances into the conditional VAE framework.
