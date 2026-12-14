# PitchLab AI

**Exploring the biomechanics of pitching velocity with machine learning.**

I'm a computer science student and baseball pitcher working towards 150 km/h. PitchLab AI combines my interest in machine learning with a practical question: which pitching mechanics and combinations are associated with faster pitches, and how can those findings inform training?

The project has two modelling tracks: a laboratory-data research model using all eligible biomechanical measurements, and a restricted model for measurements that may eventually be estimated from personal pitching footage. Training implications will be evaluated separately against sports science and personal experiments rather than inferred directly from predictions.

## Project status

**EDA complete — model development next.** No prediction accuracy, causal training effect or video extraction capability has been established yet.

## Dataset

The project uses [Driveline OpenBiomechanics baseball pitching data](https://github.com/drivelineresearch/openbiomechanics/tree/main/baseball_pitching). The merged dataset contains 411 four-seam fastballs from 100 athletes and 79 numerical candidate inputs. A fixed athlete-disjoint split reserves 75 pitches from 20 athletes for final evaluation; the training set contains 336 pitches from 80 athletes. Initial full-sample descriptive exploration is disclosed; subsequent feature analysis uses training data.

## Key exploratory findings

| Measurement | Training Pearson r |
|---|---:|
| Elbow energy transfer* | 0.674 |
| Shoulder energy transfer* | 0.641 |
| Thorax distal energy transfer* | 0.637 |
| Lead-leg resultant force | 0.441 |
| Shoulder horizontal abduction at foot plant | 0.376 |
| Torso rotational velocity | 0.334 |
| Stride angle | −0.285 |

\* Energy-flow and joint-loading measurements remain provisional until their calculation methods are verified for target leakage.

Selected heatmaps revealed potential interactions between stride length and direction, forward momentum and front-knee extension, and shoulder positioning and layback. These are descriptive findings, not established optimal mechanics. Redundancy analysis found 27 strongly correlated pairs out of 3,081. Fifteen feature configurations were defined, including six personal-video configurations and two provisional laboratory configurations.

See the [complete EDA research report](docs/eda_findings.md) for methodology, interaction results, limitations, hypotheses and the modelling plan.

## Repository structure

```text
PitchLab-AI/
├── README.md
├── 01_data_exploration.ipynb
├── docs/
│   └── eda_findings.md
├── data/                         # Source CSVs (obtain separately)
│   ├── poi_metrics.csv
│   └── metadata.csv
└── 02_model_development.ipynb    # Planned
```

## Reproduce the EDA

Use the original OpenBiomechanics CSVs corresponding to this analysis and place them under `data/`. From the repository root, install dependencies in your Python environment and start Jupyter:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open `01_data_exploration.ipynb` and run the cells in order. The notebook includes saved exploratory outputs and the final research summary. It does not train a model. All 21 executable cells were checked in order in a fresh Python process with the supplied CSVs and a non-interactive plotting backend. The original saved notebook outputs were retained; a separate fresh-Jupyter-kernel rerun could not be completed in the review environment. Do not commit source data unless redistribution is permitted; consult the upstream project's terms.

## Next milestones

- Establish dummy, linear and ridge regression baselines with athlete-grouped cross-validation.
- Evaluate individual features, pairs, larger combinations and the existing feature configurations; verify measurement provenance before including provisional features.
- Investigate nonlinear relationships, interactions, feature ablation and within-pitcher associations.
- Compare research and video-compatible models and evaluate the final selected model on the reserved athletes.
- Translate robust findings into literature-supported training hypotheses; develop and validate video-based measurement extraction separately.

## Limitations

The dataset is observational and relatively small at the athlete level. Correlation and predictive importance do not demonstrate causal relationships. Many exploratory comparisons can produce chance patterns, and laboratory measurements may differ from video estimates. PitchLab AI is a learning and research project, not a validated coaching or injury-risk tool.

## Acknowledgements

Data: Driveline Baseball's OpenBiomechanics project. Analysis: Python, pandas, NumPy, Matplotlib, seaborn and scikit-learn.
