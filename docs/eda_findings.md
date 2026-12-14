# EDA 7.5 — Final research summary

**PitchLab AI | Exploratory analysis checkpoint | 14 December 2026**

## 7.5.1 Research objectives

PitchLab AI investigates the relationship between pitching biomechanics and measured four-seam fastball velocity. The project is motivated by three complementary objectives:

1. **Biomechanical discovery:** identify individual measurements, combinations, nonlinear relationships and potential interactions associated with velocity, regardless of whether they can be measured outside a laboratory.
2. **Training development:** translate robust associations into biomechanical hypotheses and evaluate them against sports science literature and personal pitching experiments. The long-term personal goal is 150 km/h (approximately 93.2 mph).
3. **Personal analysis:** evaluate how much predictive information remains when inputs are restricted to measurements that could eventually be estimated from pitching footage and direct physical measurements.

The first model will estimate velocity from a completed pitching motion using existing laboratory measurements. A smartphone-based feature extraction pipeline is a future extension, not a validated capability of the current project. Predictive accuracy and actionable training knowledge are distinct outcomes.

## 7.5.2 Dataset and methodology

Source: [Driveline OpenBiomechanics — baseball pitching](https://github.com/drivelineresearch/openbiomechanics/tree/main/baseball_pitching). The analysis merges `poi_metrics.csv` (411 × 81) and selected columns from `metadata.csv` (411 × 10) by `session_pitch`, with a one-to-one merge validation.

| Dataset property | Result |
|---|---:|
| Merged observations / columns | 411 / 86 |
| Unique pitchers | 100 |
| Pitch type | Four-seam fastball (FF) only |
| Mean velocity (full sample) | 84.70 mph |
| Standard deviation (full sample) | 4.72 mph |
| Median velocity (full sample) | 85.30 mph |
| Velocity range (full sample) | 69.5–94.4 mph |
| Duplicate rows | 0 |
| Incomplete rows (full sample) | 8 |
| Numerical feature candidates | 79 |

An athlete-disjoint split was created using `GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)` with `user` as the grouping variable. Training contains 336 pitches from 80 athletes; testing contains 75 pitches from 20 athletes; there is no overlap. The training mean is 84.38 mph (SD 4.72 mph). All observations were retained. Initial descriptive exploration preceded the split, so the holdout is not entirely untouched historically; subsequent relationship screening and feature configuration used training observations only.

Methods included Pearson and Spearman correlations, athlete-level mean correlations, scatter plots, quantile-based pairwise and triple heatmaps, pairwise feature redundancy analysis, and classification of measurement accessibility. The analysis expanded from seven initial features to seventeen, then to 79 numerical candidates and three categorical variables. Pitch-level analyses weight individual pitches, whereas pitcher-level correlations weight each athlete's mean equally (using observations available for both variables). Neither method measures within-pitcher changes directly.

Missingness is concentrated: 25 numerical features have seven missing values each in the training data (175 cells, seven pitches). The other 54 candidates are complete. The corresponding full dataset has eight incomplete pitches. No constant numerical features were identified. No outlier rows were automatically deleted. No model has been trained yet.

## 7.5.3 Individual feature findings

Selected training-set Pearson correlations with `pitch_speed_mph` are shown below. These describe marginal linear associations, not adjusted effects or established predictive performance.

| Measurement | Pearson r | Interpretation / status |
|---|---:|---|
| Elbow energy transfer | +0.674 | Strongest marginal correlate; provisional |
| Shoulder energy transfer | +0.641 | Provisional |
| Thorax distal energy transfer | +0.637 | Provisional |
| Shoulder internal rotation moment | +0.529 | Joint loading; provisional |
| Elbow varus moment | +0.479 | Joint loading; provisional |
| Lead-leg resultant force | +0.441 | Ground reaction force |
| Age | +0.423 | Physical characteristic; potential confounding |
| Lead-leg vertical force | +0.418 | Ground reaction force |
| Shoulder horizontal abduction at foot plant | +0.376 | Strongest individual kinematic correlate |
| Rear-leg push-off force | +0.350 | Ground reaction force |
| Lead-leg braking force | +0.347 | Ground reaction force |
| Shoulder internal rotation velocity | +0.345 | Arm acceleration |
| Torso rotational velocity | +0.334 | Trunk rotation |
| Rear-leg resultant force | +0.329 | Ground reaction force |
| Maximum shoulder horizontal abduction | +0.310 | Shoulder positioning |
| Maximum shoulder external rotation (layback) | +0.303 | Shoulder positioning |
| Stride angle | −0.285 | Stride direction |
| Arm slot | −0.267 | Release geometry |
| Body mass | +0.267 | Physical characteristic |
| Lead knee extension | +0.227 | Front-leg mechanics |
| Hip-shoulder separation at foot plant | +0.227 | Rotational positioning |
| Maximum COG forward velocity | +0.221 | Forward movement |
| Glove shoulder external rotation at foot plant | −0.220 | Glove-side mechanics |
| Elbow extension velocity | +0.196 | Arm acceleration |
| Maximum hip-shoulder separation | +0.195 | Rotational positioning |
| Height | +0.176 | Physical characteristic |
| Stride length | +0.130 | Potential interaction candidate |
| Pelvis rotational velocity | +0.018 | Near-zero marginal linear association |
| Pelvis–torso peak rotation timing | +0.017 | Near-zero marginal linear association |

Sixteen of the 79 candidates have absolute Pearson correlations of at least 0.30; four reach 0.50. The strongest energy-transfer correlations persist at pitcher level (elbow 0.680, shoulder 0.643, thorax 0.632). The broader screening revealed much stronger associations than the original seven-feature analysis, but the three energy-transfer measures overlap considerably and are not yet cleared for prediction.

**Nonlinear candidates:** Rear-leg RFD has Pearson 0.068 and Spearman 0.258; lead-leg RFD has Pearson 0.077 and Spearman 0.255. This discrepancy could reflect nonlinear monotonic associations, skew or influential observations. It motivates further model-based evaluation, not a conclusion that RFD has a nonlinear effect. Weak marginal correlations do not justify automatic feature removal.

**Categorical context:** The 18 left-handed training pitchers (72 pitches) average 82.49 mph versus 84.90 mph for 62 right-handed pitchers (264 pitches). Mean velocities by competition level are high school 79.52 (7 athletes), college 84.32 (60), independent 87.15 (10), and minor league 89.81 mph (3). Age and competition level may confound mechanical associations. Handedness and competition level are optional categorical experiments, not part of the current 79 numerical inputs. Pitch type is constant and excluded. These sample differences do not establish effects of handedness or competition level.

## 7.5.4 Multivariable findings

EDA 6.2 generated all 21 pairs among the original seven features. EDA 6.3 examined four selected triples; 75 of 108 possible cells passed the minimum-five-unique-athlete rule. EDA 7.4.1 examined twelve additional pairs; 107 of 108 cells were displayed. Low, medium and high refer to training-set tertiles, not biomechanical targets. Cell means are pitch-weighted; counts represent unique pitchers and an athlete may contribute to several cells.

### Original interaction analysis

| Combination | Observed pattern (mph) |
|---|---|
| Stride length × pelvis rotation | Low to high pelvis speed: 82.4 → 86.4 for short stride, 85.6 → 84.1 for long stride. |
| Stride length × maximum separation | Low to high separation: 81.3 → 85.5 for short stride, 85.9 → 83.8 for long stride. |
| Torso speed × maximum separation | Low to high torso speed: 83.0 → 83.4 at low separation, 82.7 → 86.2 at high separation. |
| Mass × torso speed | Low to high torso speed: 80.1 → 85.1 for light athletes, 85.0 → 85.5 for heavy athletes. |
| Pelvis × torso speed × maximum separation | At high pelvis and torso speeds, means rise from 82.6 to 85.5 to 87.3 across separation tertiles (9, 8, 8 athletes). |

The other triples suggested possible relationships among stride, rotation and separation, but the mass-based triple was sparse (14 of 27 cells displayed). Age-related differences persisted within several mechanical subgroups, reinforcing the need to consider confounding.

### Extended interaction analysis

| Combination | Observed pattern (mph) |
|---|---|
| Stride length × stride angle | Low-angle groups are faster at all stride lengths; long stride + low angle = 88.5 (9 athletes). |
| Stride angle × pelvis speed | Low numerical stride-angle groups have higher means at all pelvis speed levels. |
| COG speed × lead knee extension | Low to high COG speed: +4.3 at low extension, +3.4 at medium extension, −0.9 at high extension. |
| Rotation timing × pelvis speed | Medium timing groups have slightly higher means, with modest differences. |
| Rotation timing × torso speed | Inconsistent subgroup patterns; no clear timing relationship. |
| Shoulder horizontal abduction × layback | Low to high abduction: +5.2 at low layback, +5.3 at medium layback, −1.3 at high layback. |
| Layback × shoulder rotation speed | At high rotation speed, medium layback = 87.2 versus low 82.7 and high 86.3. |
| Arm slot × lateral torso tilt | Lower numerical arm slot generally associated with higher means; one subgroup has fewer than five athletes. |
| Lead braking × rear propulsion | At low rear propulsion, low to high braking: 81.0 → 87.8 (high-braking cell: 8 athletes); pattern not consistent across propulsion groups. |
| Knee extension × braking force | Low-low = 81.4, high-high = 86.8; relatively consistent positive pattern. |
| Elbow energy transfer × shoulder speed | Low-low = 78.9, high-high = 88.8; provisional energetic input. |
| Elbow energy transfer × torso speed | Low-low = 78.7, high-high = 88.8; provisional energetic input. |

Apparent crossover patterns justify testing continuous interaction terms and nonlinear models. They do not prove statistically significant interactions; additive relationships, differences in group composition, body size and chance may explain some patterns. The fastest observed cell is not necessarily an optimal technique.

## 7.5.5 Feature redundancy and leakage

All 3,081 unique numerical pairs were screened for Pearson redundancy. There are 27 pairs with |r| ≥ 0.70, 16 ≥ 0.80, 10 ≥ 0.90 and 5 ≥ 0.95; 38 features participate in at least one flagged pair.

| Redundant group | Inter-feature r |
|---|---:|
| Shoulder and elbow moments | 0.980 |
| Shoulder and thorax energy transfer | 0.977 |
| Rear-leg vertical and resultant force | 0.975 |
| Lead-leg vertical and resultant force | 0.972 |
| Shoulder and elbow energy transfer | 0.959 |
| Elbow and thorax energy transfer | 0.934 |
| Torso anterior tilt at MER and release | 0.931 |
| Torso lateral tilt at MER and release | 0.919 |
| Rear- and lead-leg RFD | 0.916 |
| Maximum separation and separation at foot plant | 0.907 |

Elbow energy transfer correlates with body mass (0.716), suggesting a useful comparison of absolute and mass-normalised energy. It correlates only 0.016 with shoulder rotational speed, motivating a complementary-information hypothesis. Neither low inter-feature correlation nor high marginal correlation guarantees additional predictive value. Compact sets retain representative measurements while comprehensive sets allow testing whether other correlated measurements add information. Do not permanently discard these measurements; joint loads at different anatomical locations are not interchangeable.

**Eligibility:** the target and athlete/session identifiers are excluded from inputs. Twenty energetic and two joint-loading measurements are provisional because their complete computational provenance has not been established. High correlation is not evidence of leakage; verify the calculation methods and whether measured ball speed or target-derived information enters the features. Until cleared, train primary models only on the 57 development-eligible numerical candidates. Force and kinematic inputs are provisionally eligible, not independently certified leakage-free. Laboratory data collected at release are appropriate only for a retrospective completed-motion estimation task, not a pre-pitch forecast. Fit imputation, scaling, feature selection and other learned transformations within training folds.

## 7.5.6 Measurement accessibility and personal model

| Accessibility tier | Features | Mean absolute r | Maximum absolute r |
|---|---:|---:|---:|
| A — Direct physical measurements | 3 | 0.289 | 0.423 |
| B — Basic video candidates | 10 | 0.158 | 0.285 |
| C — Advanced video candidates | 32 | 0.159 | 0.376 |
| D — Laboratory measurements | 34 | 0.229 | 0.674 |

Tier A includes height, mass and age. Tier B includes stride angle and length, arm slot, lead knee extension, forward and lateral torso tilt at foot plant and release, elbow flexion and shoulder abduction at foot plant. Tier C includes axial rotations, rotational velocities, shoulder layback, separation, COG velocity and timing. Tier D includes ground reaction forces, RFD, energy flow and joint moments. The 34 laboratory candidates include the 22 unverified derived measurements.

The six compact-video candidates are stride angle, arm slot, lead knee extension, lateral torso tilt at release, stride length and forward torso tilt at release. These are provisional engineering choices rather than an optimal subset. The nearly identical average absolute marginal correlations of basic and advanced video variables do not imply equal combined predictive accuracy.

Single-camera projection, foreshortening, occlusion, frame rate, scale calibration, coordinate definitions and event detection can all affect estimated values. A video-derived quantity may not match the lab definition, especially for foot plant, arm slot or anatomical rotation. Before applying a model to personal footage, verify measurement definitions, collect paired video and reference measurements and assess error and distribution shift. All legitimate lab measurements remain relevant to training research even if unavailable from video.

## 7.5.7 Training implications (hypotheses, not prescriptions)

| Mechanical function | Evidence from EDA | Candidate training investigation | Required verification |
|---|---|---|---|
| Rear-leg propulsion and lower-body power | Rear push-off force r=0.350; RFD correlations differ by method | Explosive unilateral force production and forward movement | Does training change pitching-specific propulsion and velocity? |
| Lead-leg mechanics | Resultant force r=0.441; knee extension and braking show combined association | Unilateral strength, controlled force absorption and front-leg coordination | Does improving these qualities transfer to pitching without adverse loading? |
| Stride and momentum | Stride angle r=−0.285; stride × angle and COG × knee extension patterns | Individual landing direction and forward movement drills | Verify within-pitcher changes; no universal stride angle target. |
| Rotational mechanics | Torso speed r=0.334; pelvis speed weak alone but conditional patterns | Rotational power and sequencing drills | Test whether gym or throwing interventions improve relevant mechanics and velocity. |
| Shoulder positioning and acceleration | Horizontal abduction r=0.376; layback × abduction pattern | Review throwing-specific coordination and arm positioning | Avoid forcing layback or joint loading; establish safe, individual changes. |
| Kinetic chain energy transfer | Elbow transfer r=0.674; strong association with rotation speed combinations | Whole-body coordination and energy transmission | Verify measurement eligibility and distinguish energy transfer from efficiency or causation. |

Joint moments are loading measures, not desirable training targets. Larger energy transfer is not synonymous with higher efficiency. These results do not justify changing a lifting or throwing programme on their own. After model interpretation, compare findings with sports science literature and design conservative personal experiments with repeated velocity measurements, comparable effort, warm-up and fatigue conditions. Record independently measured speed where possible. Do not infer a specific velocity gain from a heatmap cell.

## 7.5.8 Limitations

- The 336 training pitches represent only 80 athletes, not 336 independent people. Small subgroup counts and repeated observations limit generalisation.
- The data are observational; differences across people may reflect age, body size, playing level, effort, skill or other unmeasured factors. The model cannot establish causal training effects.
- Within-pitcher and between-pitcher associations may differ. There are only about four pitches per athlete, limiting within-athlete precision and longitudinal inference.
- Quantile binning discards continuous variation; counts do not make a subgroup mean statistically significant. Many exploratory comparisons increase chance findings.
- Feature selection was informed by the full training set before cross-validation; ordinary CV of selected configurations may be optimistic. Use nested grouped evaluation for adaptive searches when feasible; reserve the 20 test athletes for a single final assessment. Earlier full-sample descriptive exploration is disclosed.
- Strong correlated feature groups complicate interpretation, coefficient stability and individual importance. Prediction and biological mechanism are different claims.
- Twenty-two derived measurements require provenance verification. Missingness may be nonrandom; compare median imputation with complete-case sensitivity analysis on comparable samples.
- Only four-seam fastballs are represented. Results may not generalise to other pitch types, populations or individual training changes.
- Accessibility tiers are engineering hypotheses; no video feature extraction or validation has been performed.

## 7.5.9 Machine learning strategy and hypothesis register

### Final feature configurations

| ID / configuration | Original numerical inputs | Complete training pitches | Status |
|---|---:|---:|---|
| A Physical | 3 | 336 | Development |
| B Compact kinematic | 13 | 336 | Development |
| C Comprehensive kinematic | 42 | 336 | Development |
| D Force | 12 | 329 | Development |
| E Compact combined | 19 | 329 | Development |
| F Comprehensive combined | 57 | 329 | Development |
| G Interaction base | 19 | 329 | Development; terms to be engineered |
| I1 Basic video | 10 | 336 | Development |
| I2 Basic video + physical | 13 | 336 | Development |
| I3 Advanced video | 32 | 336 | Development |
| I4 All video + physical | 45 | 336 | Development |
| I5 Compact video | 6 | 336 | Development |
| I6 Compact video + physical | 9 | 336 | Development |
| H1 Compact laboratory | 21 | 329 | Provisional |
| H2 Comprehensive laboratory | 79 | 329 | Provisional |

Thirteen development configurations and two provisional configurations are defined. The notebook records sixteen eligible pairwise hypotheses and one triple, plus two provisional energy-transfer pairs. Two of the sixteen use only basic video measurements and fourteen use only direct or potentially video-accessible measurements. These are not the limits of the feature search. Use `development_feature_sets` rather than `final_feature_sets` until measurement eligibility is confirmed. G is an interaction base only; adding terms requires all constituent main effects and appropriate lower-order terms.

### Hypotheses to evaluate

| ID | Hypothesis | Proposed experiment |
|---|---|---|
| H01 | Energy transfer adds predictive information | After provenance review, compare F vs H2 and E vs H1; ablate energetic groups. |
| H02 | Kinematics and energetics are complementary | Compare additive and combined models; conditional/grouped importance. |
| H03 | Stride angle is more informative than stride length alone | Single-feature CV and pairwise comparison. |
| H04 | Forward momentum interacts with front-leg extension | Compare continuous main-effects and interaction models. |
| H05 | Shoulder horizontal abduction and layback interact | Regularised interactions and nonlinear interpretation. |
| H06 | Pelvis speed is useful despite weak marginal correlation | Pairwise and multivariable evaluation with ablation. |
| H07 | Relative forces may add information beyond absolute forces | Compare force/body weight and raw force models, controlling for mass. |
| H08 | RFD relationships are nonlinear or sensitive to outliers | Inspect distributions; compare linear and nonlinear models. |
| H09 | Peak-to-peak rotational timing adds limited information | Drop-column evaluation and comparison of interaction models. |
| H10 | Basic video features retain useful predictive information | A vs I2; I5 vs I1; I2 vs I4; later validate actual video inputs. |
| H11 | Within-pitcher associations differ from between-pitcher associations | Within-athlete centering and grouped uncertainty estimates; descriptive, not causal. |
| H12 | Compact feature sets can generalise as well as comprehensive sets | B vs C, E vs F; regularised and nonlinear comparisons. |
| H13 | Larger combinations contain information missed by marginal or pairwise analysis | Controlled multivariable selection and nested grouped validation. |

### Planned modelling workflow

1. Recreate the fixed group-disjoint split in `02_model_development.ipynb`. Store reusable feature definitions in a small module or JSON file later if helpful. Keep the 20 holdout athletes reserved.
2. Establish a training-only dummy baseline (median for MAE) and simple linear/ridge regression; use the same athlete-grouped cross-validation folds for fair comparison. Report MAE in mph, RMSE and fold variability; consider athlete-weighted metrics alongside pitch-weighted metrics.
3. Evaluate each eligible individual feature and all eligible pairs (1,596 pairs for the current 57 inputs; up to 3,081 if all 79 are cleared). Use simple prespecified models and grouped inner selection; record improvement over the stronger single-feature model and separate explicit interactions from additive models. Avoid interpreting the best among thousands of validation scores as unbiased.
4. Compare selected larger combinations and the category/accessibility sets using regularisation and grouped validation. Engineer selected continuous interactions with training-fold preprocessing, and compare raw versus body-weight-normalised forces. Compare G against the same base with added interaction terms to isolate their effect.
5. Evaluate decision trees and random forests for nonlinear structure; tune conservatively within grouped training folds. Use nested grouped CV for adaptive feature/hyperparameter selection where feasible.
6. Interpret selected models using held-out-fold permutation importance, grouped importance for correlated measurements, drop-column ablation, and selected SHAP/ALE or other response plots if suitable. Do not interpret extrapolated combinations as training prescriptions.
7. Conduct separate within-pitcher descriptive analysis by centering features and target within each athlete. This is an association analysis, not an input that assumes knowledge of an unseen athlete's mean velocity; use only available history for any predictive extension.
8. Compare research and video-compatible models; freeze the model and assess once on the 20 held-out pitchers. Record subgroup sample sizes and uncertainty, including handedness if feasible. If subsequent tuning is driven by holdout results, a new external test is needed.
9. Translate robust findings into literature-supported training hypotheses and design personal validation experiments. Actual video extraction and calibration are a later milestone.

**Conclusion:** EDA has identified strong laboratory associations, promising conditional mechanical patterns and a realistic starting point for personal video analysis. The next phase will determine which measurements and combinations truly improve predictions for unseen pitchers, which findings are stable enough to motivate training research, and how much information is lost when measurement access is restricted. No predictive accuracy or causal training effect is established at this checkpoint.
