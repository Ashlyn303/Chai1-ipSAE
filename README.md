# Chai1_ipSAE

Efficient protein structure prediction and interface-aware metric calculation using Chai-1 and ipSAE.

## Overview

This repository provides an updated CLI for Chai-1 structure prediction, including a streamlined command for calculating **ipSAE (Interface-aware Predicted Aligned Error)**. 

ipSAE is a key metric for evaluating the quality of protein-protein interfaces, and this implementation uses a default **PAE cutoff of 10.0** and a **Distance cutoff of 10.0** as standard defaults.

## Usage

The project provides a unified CLI via `chai-lab`. This CLI is all the same as the official `chai-lab` but with ipSAE implemented.

### 1. Folding Structures

Running the fold command will naturally generate the ipSAE calculation for you along with the predictions.

```bash
chai-lab fold <input_fasta_file> <output_directory>
```

### 2. Manual ipSAE Recalculation

The `chai-lab ipsae` command is for recalculation purposes with different cutoffs if needed.

```bash
chai-lab ipsae <path_to_scores.npz> <path_to_model.cif>
```

The default cutoffs are set to **10 10**. For recalculation with custom values:

```bash
chai-lab ipsae --pae-cutoff 12.0 --dist-cutoff 8.0 <scores.npz> <model.cif>
```

## Project Structure

- `chai_lab/`: Core implementation files.
- `main.py`: Entry point for the CLI.
- `README.md`: Documentation.

## Citation

If you use Chai-1 or the ipSAE metric in your research, please cite the following:

### Chai-1
```bibtex
@article{Chai-1-Technical-Report,
    title        = {Chai-1: Decoding the molecular interactions of life},
    author       = {{Chai Discovery}},
    year         = 2024,
    journal      = {bioRxiv},
    publisher    = {Cold Spring Harbor Laboratory},
    doi          = {10.1101/2024.10.10.615955}
}
```

### ipSAE
```bibtex
@article{res-ipSAE-loquunt,
    title   = {Rēs ipSAE loquuntur: What's wrong with AlphaFold's ipTM score and how to fix it},
    author  = {Dunbrack Jr., Roland L.},
    year    = 2024,
    journal = {bioRxiv},
    doi     = {10.1101/2025.02.10.637595},
    url     = {https://github.com/dunbracklab/IPSAE}
}
```
