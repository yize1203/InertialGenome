# A Resolution-Agnostic Geometric Transformer for Chromosome Modeling Using Inertial Frame

**ICLR 2026**

**Authors**: Yize Zhou, Haorui Li, Shengchao Liu

[[Paper](https://openreview.net/forum?id=OwLl8Xi6JG)] [[bioRxiv](https://www.biorxiv.org/content/10.64898/2026.03.02.709187v1)]
![InertiaGenome Pipeline](./figure/pipeline.png)
## Environment
```bash
# Create and activate the environment
conda create -n InertiaGenome python=3.9 -y
conda activate InertiaGenome

pip install torch==2.0.0+cu118 torchvision==0.15.1+cu118

conda install -y numpy pandas scikit-learn scipy networkx
pip install tqdm matplotlib seaborn
```
## Data Preparation

### 1. Data Sources
The 3D chromosome structures and Hi-C contact maps used in our study can be obtained from the following sources:
* **GSDB Database**: Users can download chromosome Hi-C data and corresponding 3D coordinate PDB files (reconstructed by numerical methods such as 3DMAX) from the [Genomic Structure Database (GSDB)](https://gsdb.mu.hekademeia.org/index.php).
* **Custom Data**: You may also prepare your own datasets by providing paired 3D coordinates and Hi-C interaction matrices for specific chromosomes.

### 2. Example Dataset (Human Frontal Cortex Cell)
To facilitate reproduction, we provide a case study using the **human frontal cortex cell** dataset at **320kb resolution**. 

* **Source**: This dataset is sourced from the paper: [HiCDiff: single-cell Hi-C data denoising with diffusion models (Briefings in Bioinformatics, 2024)](https://academic.oup.com/bib/article/25/4/bbae279/7690294).
* **Organization**: The data is pre-organized in this repository as follows:
    * `./human_cell_1_data/`: Contains the Hi-C contact matrices and genomic interaction features.
    * `./3DMAX_human_cell_1_coordinate/`: Contains the 3D coordinates reconstructed by 3DMAX for evaluation.
## Usage

The core implementation is provided in `InertialTransformer_Genome.py`.

### 1. Training
The training process is managed by the `run_training` function. By default, the script is configured for the **human frontal cortex cell** dataset at **320kb resolution**.

* **Data Directories**: Set `coords_dir` to your 3D coordinates and `contact_dir` to your Hi-C matrices.
* **Train Chromosomes**: `1, 3, 5, 7, 8, 9, 11, 13, 15, 16, 17, 19, 21, 22`.
* **Validation Chromosomes**: `2, 6, 10, 12`.
* **Configuration**: Batch size 4, Learning rate 5e-4 (Adam with weight decay 1e-2), 50 epochs.

To start training:
```bash
python InertialTransformer_Genome.py
```
### 2. Testing and Evaluation
To evaluate a trained model, use the test_model function. This step assesses the model's generalization performance on independent test chromosomes.

* **Test Chromosomes**: `4, 14, 18, 20`.
* **Evaluation Metrics**: The script calculates the average dRMSE (distance Root Mean Square Error) and dSCC (distance Spearman Correlation Coefficient).

To run the evaluation:

Ensure the model_path in the if __name__ == "__main__": block points to your saved .pth file and execute the script:
```bash
python InertialTransformer_Genome.py
```

---

## Cite Us

Feel free to cite this work if you find it useful to you!

```bibtex
@inproceedings{zhouresolution,
  title={A Resolution-Agnostic Geometric Transformer for Chromosome Modeling Using Inertial Frame},
  author={Zhou, Yize and Li, Haorui and Liu, Shengchao},
  booktitle={The Fourteenth International Conference on Learning Representations}
}
```
