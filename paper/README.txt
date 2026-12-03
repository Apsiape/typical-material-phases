What the phases of a typical material can hide
For a typical finite-range interaction, every phase coexistence that heat or
the interaction's own observables can detect carries a latent heat, at a
temperature computable from the interaction; spatially varying materials are
not protected
Seth Douglas and Nidhal Mghirbi
Version 1.0.0, December 2026

Build from this directory with an existing pdfLaTeX installation:
python build.py
The script runs pdflatex three times in a new temporary directory, fails on any
LaTeX warning, undefined reference or overfull or underfull box, and copies the
result to main.pdf. Without Python, run three times:
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
No bibliography processor, shell escape, or package installation is required.

main.pdf is the built paper; main.tex and the section files it includes form
the complete source. abstract-text.tex is the LaTeX abstract and abstract.txt
its plain-text form.
