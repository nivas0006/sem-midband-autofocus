# What is "in focus"? A physics-guided controller for SEM autofocus and autostigmation

**Lakshmi Nivas Reddy R · Microscopy Hackathon 3, challenge 3.25 (SEM-FASTGym) · IISc Bengaluru site · Dec 17, 2026**

Challenge 3.25 asks for controllers that bring a scanning electron microscope (SEM) to optimal focus and stigmation (astigmatism correction) in as few images as possible. SEM-FASTGym provides 40 volumes, each one specimen area imaged on a lattice of focus and stigmator settings, with the expert's best setting labelled. I asked what that label physically maximises. In 38 of the 40 volumes it is exactly the setting with the most mid-frequency power in the image spectrum. A controller built on this, with three small classifiers trained on other volumes, was tested on volumes that no model was trained on. Its rate of stopping on the expert's exact setting cannot be told apart from that of PPO (the benchmark's reinforcement-learning agent) retrained without those volumes, and it needs 31% fewer images.

| Held-out volumes, each started from every one of its recorded settings (25,346 runs per method) | Exact success, 50-image budget (95% CI) | Images per run | Exact success within 20 images |
|---|---|---|---|
| My controller | 76.9% (64.0 to 88.5) | 15.8 | 68.7% |
| Retrained PPO, mean of 3 seeds (single seeds 77.1%, 74.3%, 77.0%) | 76.1% (67.3 to 84.1) | 23.0 | 45.8% |
| Paired difference (95% CI, bootstrap over volumes) | +0.7 points (−9.4 to +10.2) | −7.2 (−9.0 to −5.5), i.e. −31% | +22.8 points (+14.3 to +31.3) |

<div class="figs"><img src="../figures/budget.png" style="width:44%"><img src="../figures/physics.png" style="width:55%"></div>

*Left: exact success against image budget on held-out volumes; a run counts only if it stopped on the optimum within the budget. Right: log-ratio of the spectrum at focus +2 steps to the current spectrum, against direction, for stigmator errors of −2, 0 and +2 steps (mean over the 40 volumes).*

### 1. The label is the maximum of mid-frequency power

I split each image's power spectrum into 8 radial bands (numbered 0 to 7). In 38 of 40 volumes the label has the highest mean log power in bands 3 to 5 (periods of 7 to 26 pixels); in the other two it is one step away. A high/low frequency ratio has its maximum at the label in only 18 of 40. The mid bands carry most of the response to blur: across the settings of one volume, bands 2 to 4 change by 3.0 to 3.4 natural-log units, the lowest band by 1.3 and the top band by 0.6 (medians over volumes). Some maxima are narrow: in 4 of the 38 volumes the label leads the next-best setting by less than 0.03, with one image per setting and no noise estimate.

Astigmatism shows up in the log-ratio between a defocused image and the current one as a cos 2θ pattern across direction, whose sign flips with the sign of the stigmator error. The stigY pattern is the stigX pattern rotated by about 45°, as expected for two quadrupole stigmators.

### 2. A fair baseline, and 31% fewer images

The PPO bundle shipped with SEM-FASTGym was trained on all 40 volumes, so on any cross-validation fold it has seen the test volumes. I retrained PPO per fold with the repository's own held-out protocol (three seeds). On a 64-start sample, the retrained seed-0 agent scores 7.7 points below the shipped bundle (95% CI 4.4 to 11.6).

My controller uses no reinforcement learning. It takes two probe images at focus +2 and −2 steps. Three gradient-boosted classifiers estimate the focus, stigX and stigY error from the spectra, and the controller jumps there. This is the defocus-pair idea of MAPFoSt (Binding, Mikula & Denk, 2013) with a classifier in place of its fitted model. It then climbs mid-frequency power in ±1 steps until no neighbour is higher. The classifiers do use the cos 2θ pattern: with direction averaged out of their inputs, held-out stigmator accuracy falls from 41–42% to 14–15% (11.5% for a constant guess).

On success the interval is wide: the data cannot rule out my controller being 9 points worse or 10 points better. On images the saving is clear, though part of it is that my failures end sooner; where both methods succeed it is 20%. PPO was trained for a 50-image budget, and an agent trained for a smaller one might do better.

### 3. Where it fails

My controller is nearly all-or-nothing per volume: 100% on 20 volumes, 25% or less on 7. Of the 5,857 failed runs (23.1%), 60.4% end on a local maximum with lower mid-frequency power than the label, and 30.7% end one step from the label on a setting whose power is higher by 0.004 to 0.03, which may be within frame noise. Without the classifiers the climb alone scores 64.7%.

### Checks and limitations

- **A harder split.** The volumes were acquired on 7 dates. Holding out one whole date at a time leaves the overall rate unchanged (78.7% against 78.1% on the same starts), but for 10 volumes the band choice changes too, which moves results both ways; on the 30 volumes with the same band, success is 2.6 points lower (95% CI 1.0 to 4.5). PPO was not retrained under this split, and the dataset does not say which of its 10 materials each volume shows, so unseen materials could not be tested directly.
- **Probes beyond the lattice.** For 46% of starts one probe is synthesized by the simulator, which a classifier might exploit. On the starts where both probes are recorded images the result is 77.4% against 77.5%.
- **A jump costs one image** in the simulator, whatever its length. A real column needs settling time, and an objective lens has hysteresis; neither is counted.
- **Near misses.** 84.0% of my runs and 88.1% of PPO's end within one step of the label.
- **Choices made with data in view.** The mid-frequency idea came from looking at all 40 volumes, and the jump's design was settled on fold 0. On folds 1 to 4 (64 starts per volume) my controller scores 76.4% against 79.2% for the seed-0 PPO.
- **Reproducibility.** A complete repeat from the raw images on the same machine gave byte-identical episode files (27 of 27).

Code and every run: https://github.com/nivas0006/sem-afas-pd · Run on a laptop CPU. Dataset, simulator and PPO agent: SEM-FASTGym V1.0 (Zhang et al., 2026), CC BY 4.0, DOI 10.5281/zenodo.25042491.
