# Optimal interval shifts at a quadratic minimum
## An endpoint formula and a conditional Gaussian application

Atsuo Sadahiro · [ORCID 0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426)  
GAUSS-P2 · v1.0.0 · 16 December 2026 · [Hexagon 2612.02626v1](https://hexagonmath.org/2612.02626v1)

How many distinct shifts does a table need to place a common interval inside every member of an ordered family? The paper gives an exact iteration criterion and an endpoint formula for the second term in the optimal width loss. It also examines how the conclusion depends on the smoothness of the endpoints.

Under the Gaussian support and approximation assumptions of Section 4, the reference path requires exactly 132 shifts at a width loss of 10⁻⁶ and 27,503 shifts at 10⁻¹⁰. The archive contains both the constructions and the matching lower bounds.

## Files

- `GAUSS-P2-v1.0.0.pdf` is the 17-page author manuscript.
- `GAUSS-P2-v1.0.0-Hexagon.zip` is the original submission archive. It contains `main.tex`, `width.pdf`, and the ancillary data and programs in `anc/`.
- `SHA256SUMS` gives the SHA-256 checksums for these two files.

## Reproduction

Run the commands below from a directory containing the three files. Use an empty directory for the extracted material.

```sh
sha256sum -c SHA256SUMS
unzip GAUSS-P2-v1.0.0-Hexagon.zip -d gauss-p2
cd gauss-p2
python3 -I anc/replay.py
pdflatex -no-shell-escape -halt-on-error main.tex
pdflatex -no-shell-escape -halt-on-error main.tex
```

The offline replay uses Python 3 with assertions enabled. It checks the supplied inputs, regenerates eleven outputs, compares them byte for byte, and tests whether three deliberately altered inputs are rejected. The check uses the supplied boundary data. It does not recalculate the original Gaussian integrals or the global support comparison. The figure is included, so typesetting requires no figure regeneration. PDF metadata and encoding can vary across builds.

## Authorship and reuse

The work was primarily AI-generated. The author reviewed and understood part of the work. AI assistance included mathematical development, drafting, and code generation. The computational checks provide internal evidence for the stated conditional results. No external peer review or formal proof verification is claimed.

Atsuo Sadahiro licenses the manuscript and accompanying files under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Please cite the author, full title, version, and [Hexagon record](https://hexagonmath.org/2612.02626v1).

