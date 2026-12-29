# fastai book notebooks

My work through the first chapters of *Deep Learning for Coders with fastai and
PyTorch* by Jeremy Howard and Sylvain Gugger
([fastbook](https://github.com/fastai/fastbook)), covering an introduction to
deep learning, fastai and PyTorch.

| Notebook | Book chapter | Contents |
| --- | --- | --- |
| `intro_models.ipynb` | 1, Your deep learning journey | Cat-vs-dog classifier (Oxford-IIIT Pets), CamVid segmentation, tabular (Adult), collaborative filtering (MovieLens sample) |
| `bear_classifier.ipynb` | 2, From model to production | Bear-type classifier from web image search, data cleaning, export and a small widget app |

## Install

Tested with Python 3.12 on Linux.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The notebooks were written for Google Colab with a GPU; the first cell installs
`fastbook` there. They also run locally on CPU, but image-model training is slow.

## Run

```bash
jupyter nbconvert --to notebook --execute --allow-errors --output executed.ipynb intro_models.ipynb
```

Datasets are downloaded automatically by `untar_data` into `~/.fastai/data`
(Oxford-IIIT Pets is about 800 MB). Pretrained ResNet weights are downloaded
from download.pytorch.org on first use.

What was verified on a CPU-only machine (Python 3.12, versions in
`requirements.txt`):

- `intro_models.ipynb`: the setup, data-loading, tabular and collaborative
  filtering cells run. The tabular model reaches 0.835 accuracy after 3 epochs
  (the committed output shows 0.832; no seed is set for that cell).
- Not verified: the Pets and CamVid training cells, because the pretrained
  weights host was not reachable from the test machine.

Known issues in `intro_models.ipynb`:

- The cat-photo cell reads `../images/chapter1_cat_example.jpg`, which is in
  the fastbook repository, not this one. Copy it from fastbook or point the
  path at your own image.
- `learn.predict("I really liked that movie!")` comes from the book's IMDB
  sentiment example, but the cell that trains the text model is not in this
  notebook, so it fails.

`bear_classifier.ipynb` needs an image-search API key in the `AZURE_SEARCH_KEY`
environment variable. Microsoft has retired the Bing Image Search API that this
notebook calls; current fastbook versions use `search_images_ddg` instead
(not tested here).

## Layout

```text
intro_models.ipynb        Chapter 1 examples
bear_classifier.ipynb     Chapter 2 bear classifier
examples/tutorials/       ManiSkill quick-start notebook (unrelated to this repo; see below)
requirements.txt          Pinned dependencies
```

`examples/tutorials/1_quickstart.ipynb` is a 17 MB ManiSkill tutorial added by
a Colab save; it is not part of the fastai work.
