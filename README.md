# PoI‑OCR: Geometric Character Recognition based on Physical Resonance

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19689520.svg)](https://doi.org/10.5281/zenodo.19689520)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

**PoI‑OCR** (Physics‑of‑Intelligence Optical Character Recognition) is a novel, learning-free character recognition framework based on the **PoI Theory** (Miyata, 2026). Instead of statistical inference using deep neural networks, this approach identifies characters by measuring the **physical resonance** between a character's structural field ($K$) and an input field ($\Omega$).

## 核心 (Core Concept): Intelligence as Physical Field Resonance

Traditional OCR relies on massive datasets and statistical patterns. PoI‑OCR treats character recognition as a problem of **geometric alignment and field consistency**. By extracting the topological skeleton of a character and representing it as a structural kernel, we can compute physical quantities such as:
- **Commutator Lock**: Measures how well two structural fields commute (simultaneous observability).
- **Three-Body Interaction**: Evaluates the consistency between local features, global structure, and input fields.
- **Rank Quantization**: Captures the effective dimension of the character's topological phase.

## Features

- **Zero-Learning**: No training required. Recognition is performed through pure physical computation.
- **Rotation Invariance**: Achieved through PCA-based canonicalization and geodesic distance metrics.
- **High Sensitivity to Micro-structures**: Distinctively separates complex characters with subtle differences (e.g., Japanese Kanji "邉", "辺", and "邊") through high-dynamic-range resonance scores.
- **Lightweight**: $O(N^2)$ complexity where $N$ is the number of skeleton nodes, making it significantly faster and smaller than Transformer-based models.

## Algorithm Pipeline

1.  **Topology Extraction**: Binarization and thinning (skeletonization) of the input image.
2.  **Graph Construction**: Classifying nodes (END, LINE, BRANCH, CROSS) and building a skeleton graph.
3.  **Canonicalization**: PCA-based alignment to ensure complete rotation and scale invariance.
4.  **Field Construction**:
    - **Structure Field ($K$)**: Exponential kernel based on geodesic distances.
    - **Input Field ($\Omega$)**: Gram matrix derived from local feature vectors ($A$-field).
5.  **Resonance Calculation**: Computing the PoI score using Trace Alignment, Commutator Lock, Rank/Spectrum Quantization, and Three-body interaction.

## Installation

```bash
git clone https://github.com/aikenkyu001/PoI_OCR.git
cd PoI_OCR
pip install numpy opencv-python scikit-image Pillow
```

## Usage

You can run the demonstration script to see how PoI‑OCR identifies characters from a candidate set:

```bash
python poi_ocr.py
```

### Example Code

```python
from poi_ocr import build_state, poi_resonance

# Build PoI states for two characters
state1 = build_state("邉")
state2 = build_state("辺")

# Calculate physical resonance score
score = poi_resonance(state1, state2)
print(f"Resonance Score: {score}")
```

## Experimental Results

In our experiments with over 40 Japanese characters rotated at 45 degrees:
- **Self-match accuracy: 100%**.
- **Dynamic Range**: Resonance scores show a $10^4$ to $10^{12}$ difference between identical structures and unrelated ones.
- **Robustness**: Successfully distinguishes fine structural variations that often confuse statistical models.

## Citation

If you use this research or implementation, please cite the following monograph:

```bibtex
@monograph{Miyata2026PoI,
  author    = {Fumio Miyata},
  title     = {Physics of Intelligence: A Geometric Approach to Information Processing},
  year      = {2026},
  publisher = {Internal Research Monograph},
}
```

## Repository

The full experimental resources, logs, and analyzed literature are available at:
[https://github.com/aikenkyu001/PoI_OCR](https://github.com/aikenkyu001/PoI_OCR)

## License

This project is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE) file for details.
