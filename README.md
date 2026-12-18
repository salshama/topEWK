# topEWK

Scripts for the electroweak couplings of the top quark in \(e^+e^- \to t\bar{t}\) at the FCC-ee, written with the FCC-ee group at KIT.

The collision energy in the samples is 365 GeV. The events are Whizard+Pythia6 \(t\bar{t}\) in the fully leptonic, semileptonic, and fully hadronic channels, for the Standard Model and for three modified couplings: `ta_ttA`, `tv_ttA`, and `vr_ttZ`, each with an up and a down variation. `sample_norm.py` records the size of each shift and the factor it applies to the \(t\bar{t}\) cross section. The detector card is IDEA, from the winter 2023 production.

The event samples are on the KIT storage. This repository has the analysis scripts. The input and output paths inside them are absolute `/ceph` paths and have to be edited before the scripts are run anywhere else.

## Analysis chain

The files in `analysis/` are [FCCAnalyses](https://github.com/HEP-FCC/FCCAnalyses) configurations. On a machine where that environment is set up they are run with `fccanalysis run <file>.py`.

- `analysis_stage1.py` builds flat ntuples from the centrally produced EDM4hep samples. It stores generator-level tops, W bosons, and leptons, and reconstructed muons, electrons, photons, jets, jet b-tagging, and missing energy. The process list here is the winter 2023 set, split by Z and photon initial states.
- `analysis_stage2.py` reads the private Standard Model and coupling-variation ntuples. It keeps leptons with energy above 13 GeV, requires one such muon or one such electron, and requires missing energy above 23 GeV.
- `analysis_final.py` fills histograms of the selected muon and electron energy, \(p_T\), and \(\eta\), and of the missing energy. Yields are scaled to \(2.5~\mathrm{ab}^{-1}\). A comment in that file says this luminosity should be checked before the same number is used at 240 GeV. The cross sections and sums of weights used for that scaling are in `procDictAdd`.

## Plots and datacards

The files in `python/` compare the modified-coupling histograms with the Standard Model.

- `hist_plots_2025jan.py` makes the stacked plots. `hist_plots.py` is an earlier copy.
- `deviation_2025feb.py` rescales each histogram to the expected yield, subtracts the Standard Model, and writes the difference. Earlier copies are `deviation.py`, `deviation_2024nov.py`, `deviation_2025jan.py`, `mod_deviation.py`, and `mod_hist_plots.py`.
- `create_datacard.py` writes CMS Combine datacards for the muon energy, the electron energy, and the missing energy. The modified-coupling samples are the signal and the Standard Model channels are the background.
- `sample_norm.py` computes the number of \(t\bar{t}\) events expected in each channel and variation. It takes \(1.9 \times 10^6\) Standard Model events and the branching fractions 0.106 (dilepton), 0.220 (each semileptonic charge assignment), and 0.454 (fully hadronic).
