# Fuzzy Glade — IAB @ NeurIPS 2026 poster

- `poster.tex`: poster layout and text. A1 portrait (59.4 × 84.1 cm), within the IAB limit of 61 × 85 cm.
- `workflow.tex`: the "How it works" diagram, drawn in TikZ so it prints sharp.
- `figures/`: figures cropped from the paper PDF (raster; replace with originals for best print quality).

Compile with pdfLaTeX (Overleaf default).

Thumbnail for the NeurIPS upload page:

    gs -q -dNOPAUSE -dBATCH -sDEVICE=png16m -r51 -sOutputFile=poster_thumbnail.png poster.pdf
