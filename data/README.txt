SPHEREx Near-Infrared SED Decompositions of Swift-BAT AGN
=========================================================

Reference: Oh et al. (submitted), SPHEREx Near-Infrared Spectrophotometry of Hot Dust in Swift-BAT AGN

Contents
--------
index.html, figures/
    Interactive list of the 852 sources with the fit of each source
    shown as a figure (rest frame, SPHEREx range with residuals, and
    the extension to WISE W3 and W4). Beyond the SPHEREx range the
    stellar curve is drawn as a Rayleigh-Jeans tail. A WISE band
    is used in the fit and drawn only when its magnitude has a
    cataloged uncertainty and is fainter than 0 mag.

data/SPHEREx_BAT<NNNN>_decomposition.txt
    One ASCII file per source: the total model and the stellar,
    accretion-disk power-law, hot dust, and warm plus cold dust
    components at the wavelengths of the SPHEREx channels (observed
    frame, F_lambda). The masked column marks the channels excluded
    from the fit and mask_id gives the reason (emission line, ice
    band, or spike). The header of each file lists the fitted
    parameters and the column definitions.

data/composite_sed_by_type.csv
    Median composite SEDs by Seyfert type for the sources at z < 0.1
    (Figure 3 of the paper). For each type the columns give the
    number of sources (N), the median (med), and the 16th and 84th
    percentiles (p16, p84) of F_lambda normalized over 1.15-1.25 um.
    The prefix "all" marks the full sample and "matched" the
    subsample in which Sy1 and Sy2 are matched in stellar mass.

data/composite_sed_by_column.csv
    Median composite SEDs in bins of the line-of-sight column density
    N_H (Ricci et al. 2017, ApJS, 233, 17) for the sources at z < 0.1
    (Figure 4b of the paper shows the groups S1c and S2ab). For each
    group the columns give the number of sources (n), the median
    (med), and the 16th and 84th percentiles (lo, hi). R_<A>_<B> is
    log10 of the ratio of the medians of groups A and B, with its
    bootstrap 68% interval.
    Groups, with (lo, hi] in log N_H:
        Sy2    S2a 22-23, S2b 23-24, S2c > 24, S2u <= 22,
               S2ab 22-24, S2all
        Sy1    S1a <= 21, S1b 21-22, S1c 22-24, S1m 22-23, S1all
        Sy1.9  S19all

The full catalog of fitted parameters (Table 1 of the paper)
is published with the paper as a machine-readable table.

Conventions
-----------
Fluxes are F_lambda in erg s^-1 cm^-2 Angstrom^-1. Wavelengths are in
microns. The spectra were corrected for Galactic extinction before
the fit, with E(B-V) = 0.86 times the value of the Schlegel et al.
(1998) map and the Fitzpatrick (1999) curve for R_V = 3.1. The models
describe the corrected spectra. E(B-V) is given in the header of each
file. The temperatures are rest-frame values. At the observed
wavelengths of the files a dust component of temperature T has the
shape of a (modified) blackbody of temperature T/(1+z). Temperatures
at a grid bound (T_hot = 800 or >= 1800 K, T_warm = 200 or 800 K,
T_cold = 190 K) are limits rather than measurements. The T_hot flag
in the header of each file is C (constrained, 800 < T_hot < 1800 K),
U (upper bound), or L (lower bound). For U, T_hot and f_hot are lower
limits. For L, T_hot is an upper limit. alpha is the index of the
accretion-disk power law, F_nu ~ nu^-alpha, and is n/a for a fit
without that component. beta is the emissivity index of the warm and
cold dust.

The class in the header of each file is the optical type as grouped in
the paper. Sy1 comprises types 1 to 1.8. BZQ, BZB, and BZG are
flat-spectrum radio quasars, BL Lac objects, and galaxy-dominated
blazars. Sy1/lens and BZQ/lens mark lensed quasars. The quality grade
is GOOD for an rms of the fractional residual up to 5%, FAIR up to
15%, and POOR above 15%. The paper excludes the 55 POOR fits from its
analysis.

Eight sources (BAT 9, 276, 387, 412, 847, 896, 929, and 1110) have no
acceptable solution and are graded POOR.

Please cite the paper when using these data.
Contact: Kyuseok Oh (oh@kasi.re.kr)
Generated: 2026-12-31
