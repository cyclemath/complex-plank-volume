# A Volumetric Form of the Complex Plank Theorem and Gaussian Upper Orthant Dependence · Version 0.1

This repository contains the PDF and LaTeX source of *A Volumetric Form of the Complex Plank Theorem and Gaussian Upper Orthant Dependence*, edited and released by cyclemath. The paper records the role of generative AI in the research. Its mathematical arguments have not undergone independent subject-matter expert verification or peer review. No Lean formalization is included. [Paper (PDF)](paper/complex_plank_volume.pdf) · [Canonical TeX](paper/complex_plank_volume.tex)

## Main results

Let $v_1,\dots,v_n$ be unit vectors in $\mathbb C^d$, let $t_1,\dots,t_n>0$, and put $T=\sum_i t_i$. Let $U$ be uniform on the unit sphere of $\mathbb C^d$. If $T<1$, then

$$
\mathbb P\bigl(|\langle v_i,U\rangle|^2\ge t_i\ \text{for every}\ i\bigr)\ \ge\ (1-T)^{d-1}.
$$

Ball's complex plank theorem gives one such point. The bound says how large the set of all such points must be. There is no restriction on the number of vectors or on their directions, and orthogonal vectors attain the bound when $n\le d$.

- **Polynomial form.** The linear forms may be replaced by nonconstant homogeneous polynomials $P_i$, with the angular distance to the zero set of $P_i$ and with $T=\sum_i t_i\deg P_i$.
- **Balls and Gaussian measure.** For arbitrary nonconstant polynomials $p_i$ of degree $a_i$, let $A=\sum_i a_i\delta_i^2$. The points at distance at least $\delta_i$ from the zero set of $p_i$ for every $i$ fill at least the fraction $(1-A/R^2)^d$ of the ball of radius $R$ when $A\le R^2$, and they have standard complex Gaussian measure at least $e^{-A}$.
- **Complex Gaussian vectors.** The squared moduli of every centered circular complex Gaussian vector are positively upper orthant dependent, for every covariance matrix.

The proof compares dimensions of spaces of homogeneous polynomials and uses the maximum modulus principle.

## What is not proved

The paper does not classify the equality cases, and it does not determine the exact minimum when $n>d$. The spherical bound does not extend to all nonhomogeneous polynomials. For shifted hyperplanes it remains open when $d\ge3$. The comparison with earlier work is not an exhaustive priority assessment.

The bound has the same form as the one predicted for real spheres by the weighted volumetric zone conjecture. No implication between the two is known. A proof of the real statement in rank at most four is in a [separate repository](https://github.com/cyclemath/weighted-volumetric-zone-conjecture).

## Files and reproduction

- `paper/complex_plank_volume.pdf` is the paper, and `paper/complex_plank_volume.tex` is its source.
- `SHA256SUMS.txt` contains checksums of the distributed files.

To rebuild the paper, use pdfLaTeX with the TeX packages listed in the manuscript. Build into a separate directory to retain the distributed PDF for checksum verification.

```sh
sha256sum -c SHA256SUMS.txt # GNU coreutils; on macOS use shasum -a 256 -c SHA256SUMS.txt
mkdir -p paper-build
pdflatex -halt-on-error -interaction=nonstopmode -output-directory=paper-build paper/complex_plank_volume.tex
pdflatex -halt-on-error -interaction=nonstopmode -output-directory=paper-build paper/complex_plank_volume.tex
```

Compilation is not mathematical verification.

## License

The paper's TeX and PDF are under CC BY 4.0. [License](LICENSE)
