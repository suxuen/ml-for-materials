# Uncertainty Analysis on B-site Alloy Halide Perovskite dataset


## Motivation

Here we perform uncertainty analyses using regression model(s) on my halide perovskite dataset ([DOI: 10.1021/acs.chemmater.6c00830](https://doi.org/10.1021/acs.chemmater.6c00830)). The purpose is to evaluate model performance on data that differs significantly from the training data, i.e. to test the models' ability to extrapolate accurately (model generalizability).

## Results so far
1. We replicated our random and grouped CV MAE and stdev from our starting point. The resulting MAE and stdev for grouped CV differed slightly likely due to different grouped fold assignments but within one standard deviation of each other.

| HGB        | Starting Point     | This work          |
| ---------- | ------------------ | ------------------ |
| random CV  | 0.074 +/- 0.002 eV | 0.074 +/- 0.004 eV |
| grouped CV | 0.144 +/- 0.023 eV | 0.154 +/- 0.020 eV |

2. We compared Histogram Gradient Boosted (HGB) and Extreme Gradient Boosted (XGB) tree models and found that HGB and XGB resulted in MAEs within one standard deviation from each other. XGB is about 2x faster than HGB, which could be useful for ensemble modeling and larger dataset sizes. We use XGB moving forward.

|            | HGB                | HGB time | XGB                | XGB time |
| ---------- | ------------------ | -------- | ------------------ | -------- |
| random CV  | 0.074 +/- 0.004 eV | ~4 s     | 0.070 +/- 0.003 eV | ~2 s     |
| grouped CV | 0.154 +/- 0.020 eV | ~4 s     | 0.162 +/- 0.023 eV | ~2 s     |

3. We found that changing the seed did not affect XGB's predictions. Because the model cannot be varied by assigning different seeds, ensemble members must be diversified another way. We use bootstrap aggregating (bagging).

| XGB        | seed=5             | seed=105           |
| ---------- | ------------------ | ------------------ |
| random CV  | 0.070 +/- 0.003 eV | 0.070 +/- 0.003 eV |
| grouped CV | 0.162 +/- 0.023 eV | 0.162 +/- 0.023 eV |

4. We performed ensemble modeling via bagging. Four experiments were performed: grouped CV with grouped bagging, random CV with grouped bagging, grouped CV with random bagging, random CV with random bagging.

- Random bagging: bootstrapping resamples the training data by rows
- Group bagging: bootstrapping resamples on whole B-pairs

We did 5 ensemble members per CV (n_bootstrap = 5).


| XGB MAE    | random bagging     | grouped bagging    |
| ---------- | ------------------ | ------------------ |
| random CV  | 0.069 +/- 0.004 eV | 0.092 +/- 0.005 eV |
| grouped CV | 0.157 +/- 0.019 eV | 0.184 +/- 0.022 eV |

| XGB spread | random bagging | grouped bagging |
| ---------- | -------------- | --------------- |
| random CV  | 0.052 eV       | 0.100 eV        |
| grouped CV | 0.073 eV       | 0.160 eV        |

**Grouped CV raises the model's error (MAE) and uncertainty (spread)**. In this experiment, we see that grouped CV increases model spread less than MAE. With grouped bagging, moving from random to grouped CV increased MAE by ~100% but spread by only ~60%. With random bagging, MAE increased by ~128% and spread by ~40%. (so what?)

**Grouped bagging gives a stronger uncertainty signal** at a moderate MAE cost. Moving from random to grouped bagging roughly doubles ensemble spread (~92% under random CV, ~119% under grouped CV), while increasing MAE moderately (~33% under random CV, ~17% under grouped CV).

**Grouped bagging raises MAE systematically while preserving fold standard deviation**. Moving from random to grouped bagging, for random CV, the MAE increased from 0.069 eV to 0.092 eV while the stdev between folds only increased from 0.004 eV to 0.005 eV; for grouped CV, the MAE increased from 0.157 eV to 0.184 eV while the stdev between folds only increased from 0.019 eV to 0.022 eV.

5. Calibration: we evaluated the calibration of our ensemble model from **4.** Here's a summary of the 2x2 models.

| ensemble name | random bagging | grouped bagging |
| ------------- | -------------- | --------------- |
| random CV     | rcv_rbag       | rcv_gbag        |
| grouped CV    | gcv_rbag       | gcv_gbag        |

In a model that ranks predictions well, the error (RMSE) should increase with uncertainty (spread) monotonically. In a perfectly calibrated model, RMSE and spread should follow a y=x parity.

We compared RMSE and spread from our four ensemble models using Spearman ρ. Spearman ρ indicates that all four models have RMSEs and spreads that are moderately correlated. Grouped bagging ranks errors better under both CV splits, improving ρ from ~0.5 to ~0.6 

| Spearman ρ (RMSE vs spread, per composition) | random bagging | grouped bagging |
| -------------------------------------------- | -------------- | --------------- |
| random CV                                    | 0.54           | 0.65            |
| grouped CV                                   | 0.51           | 0.61            |

We plotted RMSE v.s. spread, binned by spread values (Binning: 65 bins of about 100 points each). We found that random bagging tends to make models overconfident; the resulting spreads are compressed and have small values wrt RMSE.
Grouped bagging results in a better calibrated model, but the model is still a overconfident in some places, such as the region of 0.05-0.10 eV error even at near 0 eV spread for gcv_gbag (Figures/2_calibration_spread_bin_gcv_gbag.png).

Evaluating prediction distribution, for all four models, 1σ spread contains the target band gap less often than the 68% expected for well-calibrated, normally distributed (gaussian) errors. This result agrees with the visual inspection above that our models' spread is likely too small. An aside: 68%/95.45% reference assumes normal errors, which may not hold, so treat this evaluation as an approximation. rcv_gbag (Figures/2_calibration_spread_bin_rcv_gbag.png) produces the closest match; grouped CVs result in reduced coverage for both random and grouped ensemble, but grouped ensemble increases coverage for both random and grouped CV.
| prediction distribution | 1σ      | 2σ      |
| ----------------------- | ------- | ------- |
| gaussian (ideal)        | 68.27 % | 95.45 % |
| gcv_gbag                | 47.83 % | 77.40 % |
| rcv_gbag                | 59.36 % | 85.01 % |
| gcv_rbag                | 34.02 % | 58.55 % |
| rcv_rbag                | 48.14 % | 76.41 % |


We also compared RMSE vs spread, binned by B-pair. A quick Spearman ρ shows that the ranking improved overall compared to the individual ρ above. This is likely due to the reduced scatter in data associated with grouping cation pairs into their average errors/spreads.

| Spearman ρ (RMSE vs spread, per cation pair) | random bagging | grouped bagging |
| -------------------------------------------- | -------------- | --------------- |
| random CV                                    | 0.87           | 0.91            |
| grouped CV                                   | 0.75           | 0.76            |

Plotting the cation-pair grouped RMSE v.s. spread shows that, similar to above, random bagging results in overconfident models, where the spread turns out smaller than their respective RMSEs. This indicates the model does not fully recognizing test/validation data could follow different chemistries compared to the training data. Grouped bagging does improve calibration and produces RMSE v.s. spread that is more equally distributed above and below the perfect calibration line. While the prediction and spread from grouped bagging are more well distributed around perfect calibration, many points still lie far from the line, indicating significant disparity in RMSE and spread values in specific cation-pair groups that would need a closer look.

Overall, grouped bagging is the better uncertainty model. It results in better calibrated spread vs RMSE, and ensemble spread ranks errors more usefully. Note, model calibration varies with spread size, so a single scale factor won't fully correct model calibration.

Ranking B-site cation pair groups from largest to smallest RMSE/spread deviation, we see a variety of B-site species pop up. Both the top (high to low deviation) and bottom (low to high deviation) of the list are rich in transition metals. V, Mn, Fe, Ni from the top and Cu, Pt, Pd from the bottom (recall +2 oxidation state on halide perovskite B-site may result in open shell noble metals). Additionally, closed shell cations such as Cd, Zn, Sn, Pb appear in both the top and bottom of the list. As such, no single class or combination of B-site cation(s) explain(s) the miscalibration from the ratio ranking alone. A closer look, using additional features, descriptors, or methods, is needed to determine whether specific elements or combination of elements lead to poorly calibrated predictions.

6. Descriptor analysis

We generated some B-pair descriptors to check for any underlying correlations.

| Descriptor                | Property                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------- |
| delta_r_ionic             | abs(r(B1) − r(B2)), Shannon radii for +2 ions using pymatgen (Sn2+ from [ML_Shannon_radii_dict.json]) |
| delta_electronegativity   | abs(χ(B1) − χ(B2)), Pauling scale using pymatgen                                      |
| avg_r_ionic               | average ionic radius between B1 and B2                                                |
| avg_electronegativity     | average electronegativity between B1 and B2                                           |
| n_TM                      | number of distinct open-shell transition metal species on B1 and B2                   |
| mean_Eg                   | average band gap of the B-pair                                                        |
| element_coverage          | number of other B-pairs that share at least one B-site element.                       |
| nn_distance               | Mean distance, in standardized Magpie feature space, from each composition in the pair to its nearest composition in any other pair |
| n                         | Number of compositions in the B-pair. Used to check if a descriptor tracks pair size. |



| All mean_Eg, Spearman rho |   RMSE |   LOGO MAE |   RMSE/spread ratio |     n |
|:--------------------------|-------:|-----------:|--------------------:|------:|
| delta_r_ionic             |   0.08 |       0.01 |               -0.02 |  0.17 |
| delta_electronegativity   |   0.1  |       0.03 |                0.01 |  0.14 |
| avg_r_ionic               |   0.13 |       0.09 |               -0.01 | -0.11 |
| avg_electronegativity     |  -0.13 |      -0.03 |                0.08 | -0.05 |
| n_TM                      |  -0.44 |      -0.47 |                0.04 |  0.11 |
| mean_Eg                   |   0.55 |       0.64 |                0.13 |  0.11 |
| element_coverage          |   0.24 |       0.3  |               -0.01 |  0.54 |
| nn_distance               |   0.1  |       0.17 |                0.1  |  0.05 |
| n                         |   0.17 |       0.1  |                0.15 |  1    |

| mean_Eg > 0.1, Spearman rho |   RMSE |   LOGO MAE |   RMSE/spread ratio |     n |
|:----------------------------|-------:|-----------:|--------------------:|------:|
| delta_r_ionic               |  -0.27 |      -0.26 |               -0.11 |  0.13 |
| delta_electronegativity     |  -0.23 |      -0.24 |               -0.01 |  0.13 |
| avg_r_ionic                 |  -0.23 |      -0.28 |               -0.16 | -0.22 |
| avg_electronegativity       |   0.18 |       0.25 |                0.22 |  0    |
| n_TM                        |  -0.25 |      -0.24 |                0.24 |  0.27 |
| mean_Eg                     |   0.36 |       0.27 |               -0.23 | -0.16 |
| element_coverage            |   0.03 |       0.07 |               -0.25 |  0.48 |
| nn_distance                 |   0.36 |       0.52 |                0.33 |  0.1  |
| n                           |  -0    |      -0.07 |                0.02 |  1    |

| mean_Eg <= 0.1, Spearman rho  |   RMSE |   LOGO MAE |   RMSE/spread ratio |     n |
|:------------------------------|-------:|-----------:|--------------------:|------:|
| delta_r_ionic                 |   0.25 |      -0.01 |                0.04 |  0.17 |
| delta_electronegativity       |   0.2  |      -0.04 |               -0.08 | -0.01 |
| avg_r_ionic                   |   0.2  |       0.03 |                0.03 | -0.2  |
| avg_electronegativity         |  -0.23 |       0.04 |                0.01 |  0    |
| n_TM                          |  -0.25 |      -0.06 |                0.08 |  0.15 |
| mean_Eg                       |   0.39 |       0.29 |                0.3  |  0.26 |
| element_coverage              |   0.23 |       0.17 |                0.28 |  0.58 |
| nn_distance                   |   0.06 |       0.25 |               -0.05 |  0.13 |
| n                             |   0.36 |       0.22 |                0.26 |  1    |

Across all pairs, RMSE and LOGO MAE appear to mainly track band gap size (mean_Eg), with ρ of 0.55 and 0.64 respectively.
Restricting the analysis to semiconductor pairs (mean gap > 0.1 eV, n = 81) significantly reduced correlation with mean_Eg, down to 0.36 and 0.27 respectively. 

**Figure 3a.** Pair RMSE and LOGO MAE vs mean band gap, all pairs. 
![All pairs](Figures/3_cation_pair_all_mean_Eg.png)

**Figure 3b.** Pair RMSE and LOGO MAE vs mean band gap, semiconductors (mean_Eg>0.1eV). 
![Semiconductors](Figures/3_cation_pair_semicond_mean_Eg.png)

**Figure 3b.** Pair RMSE and LOGO MAE vs mean band gap, metals (mean_Eg<=0.1eV). 
![Metals](Figures/3_cation_pair_metal_mean_Eg.png)

Within metallic pairs (mean_Eg ≤ 0.1 eV, 54 pairs), no descriptor shows a consistent correlation across the three error measures. In this set, errors range up to about 0.5 eV RMSE, but most pairs cluster near zero error. In the semiconducting subset (mean_Eg > 0.1 eV, 81 pairs), points are more dispersed with a loose positive trend. Within each subset, ρ between RMSE and mean_Eg is moderate (0.39 metallic, 0.36 semiconducting), but combining them gives 0.55. This points to a clustering effect. Metallic pairs have both the lowest band gaps and mostly the lowest errors, so combining the two groups adds a between-group trend that could explain the inflated ρ beyond either group alone. Analyzing semiconductors and metals separately avoids this.

Simple B-site descriptors (radius and electronegativity differences and averages, transition-metal count) show weak and inconsistent correlations with error. n_TM correlates negatively with error across all pairs (ρ ≈ −0.45), but it also correlates with mean_Eg (ρ = X), so this likely reflects the band-gap effect.

spearman rho between n_TM and mean_Eg: -0.808

The most consistent signal is distance from the training data in Magpie feature space: among semiconducting pairs (mean_Eg>0.1), chemistries farther from the training data have larger errors (ρ = 0.36 RMSE, 0.52 LOGO MAE), and the ensemble increasingly underestimates those errors (ρ = 0.33). (This correlation becomes stronger above 0.5–1 eV; see the cutoff analysis below) Note though, nn_distance is measured in Magpie feature space, which may not reflect chemical similarity. With 8 descriptors and 3 error measures, moderate correlations (|ρ| ≈ 0.2–0.3) can occur by pure chance, so only the distance result is treated as significant.

Taking a step back, visual inspection of the scatter plots for **all pairs** shows a dense low-error group below about 0.5–1 eV. We examine how the correlations change with the cutoff, compared to the 0.1 eV used above.

### Cutoff analysis.

Splitting pairs at several mean band gap cutoffs shows that the relation between band gap and error is not monotonic. Below the cutoff, error increases with band gap (ρ ≈ 0.4–0.6). Above 0.5–1 eV, it decreases (ρ ≈ −0.3 to −0.5). The largest pair errors occur at mean band gaps of about 1–2 eV, a range relevant for photovoltaic screening.

#### Spearman rho between mean_Eg and RMSE/LOGO MAE
Spearman for lower than threshold value
|   threshold (eV) |   n_points |   rho (RMSE) |   rho (LOGO MAE) |
|-----------------:|-----------:|-------------:|-----------------:|
|              0.1 |         54 |         0.39 |             0.29 |
|              0.5 |         82 |         0.39 |             0.52 |
|              1   |         91 |         0.48 |             0.55 |
|              1.5 |         93 |         0.51 |             0.57 |
---
Spearman for higher than threshold value
|   threshold (eV) |   n_points |   rho (RMSE) |   rho (LOGO MAE) |
|-----------------:|-----------:|-------------:|-----------------:|
|              0.1 |         81 |         0.36 |             0.27 |
|              0.5 |         53 |        -0.25 |            -0.14 |
|              1   |         44 |        -0.34 |            -0.5  |
|              1.5 |         42 |        -0.32 |            -0.44 |
---

Above the cutoff, error also increases with distance from the training data in Magpie feature space (ρ ≈ 0.56–0.66). Below it, the correlation is weak.
#### Spearman rho between nn_distance and RMSE/LOGO MAE
Spearman for lower than threshold value
|   threshold (eV) |   n_points |   rho (RMSE) |   rho (LOGO MAE) |
|-----------------:|-----------:|-------------:|-----------------:|
|              0.1 |         54 |         0.06 |             0.25 |
|              0.5 |         82 |         0.21 |             0.35 |
|              1   |         91 |         0.13 |             0.3  |
|              1.5 |         93 |         0.13 |             0.3  |
---
Spearman for higher than threshold value
|   threshold (eV) |   n_points |   rho (RMSE) |   rho (LOGO MAE) |
|-----------------:|-----------:|-------------:|-----------------:|
|              0.1 |         81 |         0.36 |             0.52 |
|              0.5 |         53 |         0.58 |             0.64 |
|              1   |         44 |         0.56 |             0.66 |
|              1.5 |         42 |         0.56 |             0.66 |
---

### Typical error per group. Using a 1 eV cutoff:
|                  |   n_pairs |   median RMSE (eV) |   median LOGO MAE (eV) |
|:-----------------|----------:|-------------------:|-----------------------:|
| mean_Eg ≤ 1.0 eV |        91 |              0.131 |                  0.079 |
| mean_Eg > 1.0 eV |        44 |              0.298 |                  0.179 |


#### Spearman rho between mean_Eg and nn_distance
Spearman rho between mean_Eg and nn_distance shows that **the two effects are linked.** Above 1 eV, nn_distance and mean_Eg are strongly anti-correlated (ρ = −0.70, 44 pairs; −0.48 above 0.5 eV, 53 pairs). The widest-gap pairs lie closest to the training data, and pairs at about 1–2 eV lie farthest. The decrease of error with band gap and its increase with distance are therefore not independent, and this analysis cannot determine which is the cause. The cutoffs were chosen by visual inspection, so this analysis is exploratory. All errors are relative to DFT band gaps.
| cutoff (eV) | n_pairs |     ρ |
|:------------|--------:|------:|
|         0.5 |      53 | -0.48 |
|         1.0 |      44 | -0.7  |



These results agree with the grouped-CV result: errors are larger for chemistries farther from the training data. Above about 1 eV, this effect cannot be separated from band gap size, because the two are strongly linked. Objective 2 will test if structure-based models reduce these errors.



## To-do
Apply below sequence:
1. All pairs: Spearman ρ (starting observation)                                             [done, written]
2. Split at 0.1 eV: Spearman ρ for each side                                                [done, written]
3. Scatter plots: visual inspection shows the low-error group continues to about 0.5–1 eV   [done, needs rewrite]
4. Spearman ρ at several cutoffs (0.1, 0.5, 1 eV)                                           [done, not written]
5. Medians at the chosen cutoff: the typical error of each group                            [redo at 1eV cutoff]
6. Check: ρ between nn_distance and mean_Eg above the cutoff                                [not done]
