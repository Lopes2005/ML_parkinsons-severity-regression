# Parkinson’s Severity Regression from Voice Measurements

A Python notebook that predicts total UPDRS, a score used to describe
Parkinson’s symptom severity. It compares a random split of voice recordings
with a split that holds out entire patients. The choice of split changes which
model looks best.

## Data

The included [parkinsons.csv](parkinsons.csv) contains 5,875 recordings from
42 patients, with demographic and acoustic variables. The target is
total_UPDRS. Patient identifiers are used both to group recordings and as
inputs in the original comparison.

The CSV is adapted from [Parkinsons Telemonitoring](https://doi.org/10.24432/C5ZS3N)
by Athanasios Tsanas and Max Little, distributed through the UCI Machine
Learning Repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
The shared project uses a reduced selection of columns.

## Run locally

Use Python 3.12 and launch JupyterLab from the repository root.

~~~sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab G045_notebook.ipynb
~~~

Select the Python kernel for this environment and run the
[notebook](G045_notebook.ipynb) from top to bottom. It produces train and
test error tables and a comparison of permutation importances.

## Method

1. Fit linear regression and two small neural networks, using identity and ReLU
   activations. Fit standardization separately on each training split.
2. Compare a random 70/30 recording split with a 70/30 grouped split by patient.
   The grouped split holds out 13 patients and verifies zero patient overlap.
3. Measure mean absolute error in UPDRS points and compare permutation
   importance across the two test sets.

## Results

| Model | Random recording split | Held-out patients |
| --- | ---: | ---: |
| Linear regression | 7.405 | 11.014 |
| MLP with identity activation | 7.399 | 10.955 |
| MLP with ReLU activation | 2.867 | 17.619 |

Numbers are test mean absolute errors in total UPDRS points.

A random recording split shares all 42 patients between training and test.
The ReLU network performs best there but has the highest test error when
patients are held out. The two affine models are much closer to each other.
This difference illustrates how a recording-level split can overestimate
performance when the intended use is prediction for new patients.

## Limitations

The experiment uses one seeded group split and retains patient ID as a model
input. For evaluation on unseen patients, repeat group-aware validation and
compare models with and without that identifier. Permutation scores can be
distorted by correlated acoustic measurements. The experiment has no clinical
validation.

## Credits

Developed by Martim Lopes and Guilherme Esteves (Group G045). This portfolio
version is based on the [shared project](https://github.com/guiesteves05/MachineLearning_HW3/tree/5d3890d3d824192937ade3dffd5b6e5649d45f1d),
where the original contributions are recorded.
