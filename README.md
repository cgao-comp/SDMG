# Smooth Diffusion Models

This is the code for the ICML2025 paper "[SDMG: Smoothing Your Diffusion Models for Powerful Graph Representation Learning]".

Junyou Zhu, Langzhou He, Chao Gao, Dongpeng Hou, Zhen Su, Philip S. Yu, Jurgen Kurths, Frank Hellmann, SDMG: Smoothing your diffusion models for powerful graph representation learning, The 42th International Conference on Machine Learning (ICML25), 2025, 267: 79815-79835

The implementation of our SDMG is built based on the previous work [DDM: Directional Diffusion Models](https://github.com/NeXAIS/DDM). We thank them for providing the codes and tools.

**SDMG** bridges the gap between generative and representation learning by aligning low-frequency reconstruction, enhancing performance across graph tasks. We evaluated **SDMG** on 11 public graph datasets.

## Datasets
**These datasets will be downloaded automatically when executing the code.**
### Graph classification datasets
- IMDB-B
- IMDB-M
- COLLAB
- PROTEINS
- MUTAG
### Node classification datasets
- Cora
- Citeseer
- PubMed
- Ogbn-arxiv
- Amazon-Computer
- Amazon-Photo

## Framework
![framework](./framework.png)
## Usage
```shell
conda create -n SDMG python=3.10
conda activate SDMG
pip install -r requirements.txt
```

Change directory to the specific example folder ( `MUTAG` for a graph-level experiment )
```shell
cd GraphExp
python main_graph.py --yaml_dir ./yamls/MUTAG.yaml
```

## Investigation
### Classification accuracy across varying fractions of low-frequency components reconstruction on two datasets.
![Investigation](./Investigation.png)


## Reference
```bibtex
@inproceedings{
zhu2025sdmg,
title={{SDMG}: Smoothing Your Diffusion Models for Powerful Graph Representation Learning},
author={Junyou Zhu and Langzhou He and Chao Gao and Dongpeng Hou and Zhen Su and Philip S. Yu and Jürgen Kurths and Frank Hellmann},
booktitle={Forty-second International Conference on Machine Learning},
year={2025}
}
```
