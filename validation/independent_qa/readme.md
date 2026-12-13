# Independent QA: synthetic calcite known-answer set

Six synthetic Cu Kα calcite patterns with a known crystallite size, used to test the
app's Scherrer size against a true value (Van Phong Dong, Dec 2026). Full results:
[QA report](../../docs/Testing_QA_Report_XRD_Size_Strain_Detective_VPDong.pdf).

| File | True size | Kα₂ included | Step |
|---|---|---|---|
| `calcite_synth_A_20nm_Ka12_step0.01.xy` | 20 nm | yes | 0.01° |
| `calcite_synth_B_50nm_Ka12_step0.01.xy` | 50 nm | yes | 0.01° |
| `calcite_synth_C_100nm_Ka12_step0.01.xy` | 100 nm | yes | 0.01° |
| `calcite_synth_D_50nm_Ka1only_step0.01.xy` | 50 nm | no | 0.01° |
| `calcite_synth_E_50nm_Ka12_step0.02.xy` | 50 nm | yes | 0.02° |
| `calcite_synth_F_100nm_Ka1only_step0.01.xy` | 100 nm | no | 0.01° |

How they were made: 17 calcite reflections (positions and relative intensities from a
measured scan); Gaussian peaks with Scherrer width (K = 0.9, λ = 1.540598 Å) plus a
0.06° instrument width in quadrature; Kα₂ copy at half intensity (λ = 1.544426 Å) where
included; sloping background and Poisson noise (seed 534); 15–80° 2θ.

- `TRUTH_calcite_synthetic_set.csv`: true sizes and widths.
- `EXPECTED_app_results.csv`: sizes from the app's code at commit b767cd0.
- `fig_known_answer.png`: summary figure.

To reproduce in the app: upload a file, choose Powder θ–2θ scan, Gaussian profile,
"Declared simplified constant width" = 0.06°, and tick "size is the main cause".
Expected result for file C: Scherrer 65.84 nm (true 100 nm). Files without Kα₂ come
out within 1% of the true size.
