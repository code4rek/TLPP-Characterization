# SEM TLPP-Characterization

Measures the size ratio **sz** and the compression ratio **cr** of tetrahedral patchy particles (TLPPs) from SEM images.

**Use it:** open the page at https://code4rek.github.io/TLPP-Characterization/ or download `index.html` and open it in a browser. Nothing to install; images are processed in your browser and never uploaded.

1. Open an SEM image (TIFF, PNG or JPEG). The scale is read from the TIFF metadata when present; otherwise use *Find scale bar* or type nm per pixel.
2. Choose the pose of a particle (apex up, two up, three up; keys 1–3) and click the particle near its centre. Correct the fitted lobe circles or patch tips by dragging if needed, and click a value on the figure to include or exclude it.
   For the best accuracy, image at a magnification that gives at least 90 px per lobe radius; below that, cr reads about 0.02 low and sz up to about 0.01 low, and the page flags those particles.
3. Save the table (CSV), the figure of a particle, or an overlay of all particles (PNG).

## How to cite

If you use this tool in academic work (papers, theses, presentations), please cite it as:

> A. Ghosh, *SEM TLPP-Characterization* (2026). https://code4rek.github.io/TLPP-Characterization/

BibTeX:

```bibtex
@misc{Ghosh2026TLPP,
  author       = {Ghosh, Akash},
  title        = {{SEM TLPP-Characterization}: measuring size and compression ratios of tetrahedral patchy particles from SEM images},
  year         = {2026},
  howpublished = {\url{https://code4rek.github.io/TLPP-Characterization/}}
}
```

© 2026 Akash Ghosh. All rights reserved. The code of this tool may not be copied, modified or reused without permission.
