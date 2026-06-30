# Celltype prediction from reference data for single cell data: celltype_predict_ACTINN

For single cell celltype annotation. Input reference dataset and dataset to label, output labeled dataset.
This package is entirely based on ACTINN written by Feiyang Ma [original code](https://github.com/mafeiyang/ACTINN.git) and the [publication](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btz592/5540320) should be cited if used. 
# Installation

```
git clone https://github.com/gordian-biotechnology/celltype_predict_ACTINN.git
cd celltype_predict_ACTINN
pip install .
```
## Requirements

1. [JAX](https://docs.jax.dev/en/latest/installation.html) (CPU by default; runs everywhere)
2. [scanpy](https://icb-scanpy.readthedocs-hosted.com/en/latest/index.html)

The model is a small MLP implemented in JAX — no TensorFlow dependency. On Apple
Silicon you can optionally accelerate with the GPU via `pip install .[metal]`
(installs `jax-metal`); the CPU path is used otherwise.

## Usage

`adata` is a raw (not logged or normalized) AnnData object. Gene names in
`adata.var` must overlap with the reference. There is an example human liver
dataset in Training_data.zip.

### One-off: train and predict in a single call

```python
import celltype_predict_ACTINN as ctp

train_adata = 'Training_data/GSE185477_human_liver_all_good.h5ad'
output_path = '/path/to/output_dir'

adata, params = ctp.celltype_predict_actinn(
    adata, train_adata, output_path,
    train_label_name='Manual_Annotation',
    output_label_name='celltype_pred',
    output_h5ad=False,
)
```

### Reference mapping: train once, map many queries (fastest)

Train a reference model a single time, save it, and reuse it to annotate any
number of query datasets without retraining:

```python
import celltype_predict_ACTINN as ctp

# Train once and cache to disk.
model = ctp.train_reference(train_adata, train_label_name='Manual_Annotation')
model.save('/path/to/liver_reference')          # writes .npz + .json

# Later / elsewhere: load and annotate queries (no retraining).
model = ctp.ReferenceModel.load('/path/to/liver_reference')
adata, _ = ctp.predict(adata, model, output_label_name='celltype_pred')
```

Predicted labels are written to `adata.obs['celltype_pred']` and confidences to
`adata.obs['celltype_pred_probability']`.