# UnfoldRho

OmniFold (MultiFold) unfolding of coherent ρ⁰ → π⁺π⁻ (with continuum) in
ultra-peripheral Pb–Pb collisions, ALICE central barrel. Everything is in
`UnfoldRho.ipynb`; this file describes what the notebook does and what it
writes.

## Inputs

| File | Tree | Content |
|---|---|---|
| `KubaTree.MC.kCohRhoToPiWithCont.LHC26k8.root` | `O2resolutiontree` | MC: matched gen + reco, one entry per event |
| `KubaTree.Data.PbPb25.lowB.pass3.root` | `O2recotree` | Data: reco only |

Both trees are split in `DF_*` directories, which the notebook merges. Every
entry holds exactly two pions (leading, subleading) as scalar branches. The
OmniFold package is the local one in `../pip/omnifold`.

Only the notebook and this README are tracked by git (`.gitignore`); data,
weights, logs, the unfolded output and figures stay local.

## Running

Run the cells in order. All switches are in the constants cell (cell 2):

| Setting | Meaning |
|---|---|
| `TRAIN_SETS` | network inputs: any of `"pair"` (M, pT, y), `"track"` (both tracks, `TRACK_REPR`), `"vertex"` (x, y, z), `"vz"` (z only) |
| `TRACK_REPR` | track inputs: `"phi"` (pT, η, φ), `"trig"` (pT, η, sin φ, cos φ), `"xyz"` (px, py, pz) |
| `NITER`, `EPOCHS`, `LR`, `BATCH_SIZE` | OmniFold iterations and network training |
| `STANDARDIZE` | scale every input to zero mean, unit width |
| `RETRAIN` | `False`: load the stored weights of a run if they exist; `True`: train again |
| `COMPARE_FLAG` | `True`: extra closure runs for every track representation in `COMPARE_REPRS` |
| `GEN_*`, `RECO_*` | gen- and reco-level cuts (`None` = cut off) |
| `FIG_DIR` | folder for the figures (`figs`) |

The run tag is built from the settings, e.g. `pair3D_trktrig8D_vtxz1D_e50_std`
(pair + trig tracks + vertex z, 50 epochs, standardized). It names the weights,
logs and the output file, so runs with different settings do not overwrite each
other. A changed cut changes the number of MC events: stored weights then no
longer fit and the notebook stops with an assert; set `RETRAIN = True`.

## Pipeline (cell by cell)

1. **Header, imports.**
2. **Constants**: files, cuts, binning, training sets and settings, run tag.
3. **Load** MC and data with uproot.
4. **Cuts**, gen and reco separate.
   - Gen (MC gen): vertex |z| < 10 cm, both tracks pT ≥ 0.2 GeV/c, |η| ≤ 0.8 → `pass_gen`.
   - Reco (MC reco and data): the same, plus opposite sign, pair pT < 0.15 GeV/c,
     0.6 ≤ M ≤ 1.0 GeV/c² → `pass_reco`.
   - MC keeps events passing gen OR reco; both flags go to OmniFold, which
     corrects for the efficiency. Data keeps the events passing reco.
   - MC is split 80% training / 20% closure test.
   - Track-quality cuts are applied upstream in the tree producer; the cell
     lists them with suggested changes.
5. **Variables** per sample and level (see below).
6. **Closure test**: train on MC training, unfold the MC test reco as
   pseudodata. One run per track representation if `COMPARE_FLAG`.
7. **Data unfolding** with the same MC training sample.
8. **Store the unfolded result**: MC training gen events passing gen with the
   push weights (`fWeight`, normalized to the number of data events), in a TTree
   laid out like `O2recotree`.
9. **Closure plots**: MC test truth vs unfolded MC training gen, with the MC
   test reco and the prior, ratio to truth.
10. **Track-representation comparison** of the closure runs (only if
    `COMPARE_FLAG` and `"track"` in `TRAIN_SETS`).
11. **Step-1 weights per iteration**, rebuilt from the stored networks
    (MultiFold keeps only the last iteration); checked against the stored last one.
12. **Step-1 plots**: MC training reco reweighted with the step-1 weights of
    every iteration vs the target (data reco, or MC test reco for the closure).
    Run names are set by hand in the cell (default: current run tag).
13. **Control plots, data**: 2 × 3 panels (track pT, η, φ leading vs
    subleading; M vs pT; vertex x vs y; vertex z).
14. **Control plots, MC**: the same at gen and reco for training and test,
    vertex z reco / gen.
15. **Data vs MC reco**: every reco variable in 1D, common binning that keeps
    both samples in range, log scale, data / MC ratio, and the overlap
    OVL = Σ min(p_data, p_MC) Δx (1 = same shape, 0 = disjoint). A summary
    table lists the variables from the lowest overlap.

## Variables

Per sample and level (`make_vars`):

| Key | Content |
|---|---|
| `trk_pt`, `trk_eta`, `trk_phi`, `trk_sign` | tracks, index 0 leading, 1 subleading (tree order) |
| `m`, `pt`, `eta`, `phi`, `y` | ππ pair, pion mass hypothesis |
| `cos_dphi`, `cos_dphi_q` | cos Δφ = A·B / (\|A\|\|B\|), A = pT sum, B = pT difference (2D) |
| `dphi_signed`, `dphi_q_signed` | Δφ from A to B, atan2(A×B, A·B), in [0, 2π) |
| `dphi`, `dphi_q` | Δφ in [0, π] (the signed one folded) |
| `vx`, `vy`, `vz` | primary vertex [cm] |

The `_q` versions are charge-ordered (B = π⁺ − π⁻); the others use leading −
subleading. Δφ is the angle of the cos 2φ observable (ALICE, PLB 858 (2024)
139017). The cos Δφ and signed Δφ variables are for evaluation only, never
network inputs. The two halves of the signed Δφ should agree (no preferred
handedness in the transverse plane); a difference in `dphi_q_signed` would
point to a charge-dependent detector effect.

## Outputs

| Path | Content |
|---|---|
| `weights/OmniFold_<name>_iter<i>_step<1,2>.weights.h5` | networks of every iteration (best validation loss) |
| `weights/push_<name>.npy`, `weights/pull_<name>.npy` | push (step-2) and pull (step-1) weights of the last iteration |
| `weights/pull_<name>_iter<i>.npy` | pull weights of every iteration (cell 11) |
| `log_<name>.txt` | MultiFold training log |
| `UnfoldedRho_<run tag>.root` | unfolded data, tree `O2unfoldedtree` |
| `figs/<cell>/` | figures of each plotting cell: one png per figure and `<cell>.pdf` with all of them, one per page; recreated when the cell runs |

`<name>` is `RhoClosure_<run tag>` or `RhoData_<run tag>`. The figure folders
are `closure`, `compare_repr`, `step1`, `control_data`, `control_mc`, `datamc`.

## Known issues

- **Beam spot not matched in MC.** Vertex x: data −140 µm, MC −472 µm; vertex y:
  data −1760 µm, MC +65 µm; widths ~10 µm, overlap 0. With `"vertex"` in
  `TRAIN_SETS` the classifier separates data and MC on x, y alone and step 1
  pushes MC away from data. Use `"vz"` (overlap 0.98) instead.
- **Leading / subleading swap** between gen and reco in ~7.8% of MC events.
  Affects `dphi`, `dphi_signed`, `cos_dphi` and the per-track inputs; the
  charge-ordered versions are not affected.
- **MC reco outliers not in data**: ~373 leading tracks with reco pT > 2 GeV/c
  (up to 380), and a band at M ≈ 0.28 GeV/c² reaching high pair pT. The reco
  mass window removes the band at reco level.
- **No gen-level mass cut**: the unfolded result outside 0.6–1.0 GeV/c² is
  driven by the MC prior.
- **`expit` overflow warning** (`omnifold.py:33`): the network output is
  below about −88, i.e. the classifier is extremely sure an event is MC-like;
  the weight becomes 0. Harmless numerically, but a sign of a data/MC
  difference the network can see.
