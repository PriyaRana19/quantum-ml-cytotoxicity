# When Does Quantum Data Encoding Actually Help?

UW-IBM Quantum Hackathon. Binary classification of CAR T-cell constructs using classical one-hot encoding vs quantum projections from IBM Heron R2.

246 of ~2500 possible constructs are measured. 172 train, 74 test. Each construct has 4 motif positions chosen from 15 options. It gives a 60-dimensional one-hot vector. The quantum version runs that vector through a 60-qubit ZZFeatureMap circuit and takes X, Y, Z measurements to get 180 numbers per construct.

## Results

| Model | F1 |
|---|---|
| Classical SVM (60-dim one-hot) | 0.797 |
| Quantum SVM raw (180-dim) | 0.755 |
| Quantum SVM + PCA (60-dim) | 0.811 |

The 0.014 gap is not statistically significant at n=74. The more meaningful difference is recall on high-cytotoxicity constructs: 0.83 for quantum+PCA vs 0.74 for classical.

## Experiments

**Track 0** — baseline comparison of classical vs quantum encoding on an RBF-SVM

**Track 1A** — tested X, Y, Z measurement bases independently. All three are needed. Z is strongest alone but insufficient.

**Track 2A** — learning curves across 10 to 100 percent of training data. Classical leads throughout. Gap narrows with more data.

**Track 2B** — added Gaussian noise at increasing levels. Quantum+PCA degrades 2.5x faster than classical.

**Track 2C** — tested all 24 orderings of the 4 motif positions. No change for either model. Position order does not matter.

**Bonus** — geometric difference g (Huang et al. 2021) and real QPU run on IBM ibm_fez with 8 constructs, circuit depth 594.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab hackathon.ipynb
```

## Structure

```
quantum/
├── hackathon.ipynb
├── data/
│   ├── train_data.csv
│   ├── test_data.csv
│   ├── projections_train.csv
│   └── projections_test.csv
├── figures/
├── requirements.txt
└── .gitignore
```

## References

- Utro et al. (2025)
- Daniels et al., Science (2022)
- Huang et al., Nature Communications (2021) — geometric difference
