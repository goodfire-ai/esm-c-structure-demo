# How does ESM-C represent protein structure?

**<https://goodfire-ai.github.io/esm-c-structure-demo/>**

ESM-C is a protein language model. Its entire training task was filling in amino
acids masked out of a sequence — no structures, no coordinates, nothing
three-dimensional. This interactive page shows what it nonetheless represents
about the folded molecule, which of its layers a downstream folding model
actually reads, and what happens when you take those layers away.

## What you can do

- **Drag a slider through all 81 layers** and watch a contact map resolve out of
  noise beside the experimental contact map for the same chain. Point at any cell
  to name the two residues and light the pair up on a rotatable backbone; three
  chains of different fold composition are selectable.
- **Rotate a beta-propeller in ESM-C's representation space**, where each
  residue's nearest neighbour sits at the equivalent position in a different
  blade — then watch that structure stop being visible in a three-component
  projection while it is still there in the full representation.
- **Scramble any four-layer band and refold the protein**, with impossible
  backbone bonds marked, to see which layers a folding model cannot do without.

## Model and method

The model is **ESM-C 6B** (81 hidden states, 2560 dimensions), frozen throughout.
The folding model is **ESMFold2-Fast**, which takes the language model's states as
its only evolutionary input.

Contact maps come from a categorical Jacobian — mutate one position through all
twenty amino acids and see which other positions respond — read off each layer's
hidden state rather than the output logits, which is what gives a map at every
depth. Scored as precision at L over pairs at least 24 residues apart: on the
chain the page opens with, the top-ranked pairs are right 0.7159 of the time at
layer 79 against 0.0177 for guessing. The intervention replaces one four-layer
band with the same layers from a shuffled copy of the sequence and refolds:
unmodified accuracy is 0.9145 LDDT, scrambling layers 77–80 costs 0.5813 of that,
and no other band costs more than 0.0012.

Every number on the page is read from a recorded measurement rather than typed.

## Opening it

Visit the link above, or download `index.html` and open it in a browser. It is a
single self-contained file — data, figures, styles and the structure viewer are
all inlined, nothing is fetched from the network — so it works offline and can be
archived or emailed as one file. It is about 2.8 MB and wants a browser with
WebGL for the 3D views; the panels degrade to flat drawings without it.

## Files

| Path | What |
|---|---|
| `index.html` | the demo |
| `preview.png` | 1200×630 social preview image |
| `layer-sweep.gif` | the coupling map animating through layers 1–80 beside the experimental map |
| `.nojekyll` | serves the files as-is on GitHub Pages |
