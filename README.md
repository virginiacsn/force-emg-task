## force-emg-task

MATLAB code for a pilot study on how task requirements affect coordination between arm muscles. Participants moved a cursor to targets by applying force to a handle (force control) or by activating pairs of muscles, measured with surface electromyography (EMG control). The code runs the experiment and compares intermuscular coherence between the two tasks.

The pilot study is described in [this report](https://repository.tudelft.nl/record/uuid:f614c737-56e7-48e1-9ad6-739a68ab933e) [1].

### Methods

- **Task:** participants move the cursor from the center to a target on a circle and hold it there.
- **Signal processing:** EMG is filtered and rectified, and force is low-pass filtered (`procEMG.m`, `procForce.m`).
- **Coherence:** shared neural input to each muscle pair is estimated from rectified EMG during the hold phase, in the alpha (8–12 Hz), beta (15–30 Hz) and gamma (30–80 Hz) bands (`cohStruct.m`, `coherence.m`).

### Getting started

**Requirements:** MATLAB with the Signal Processing, Statistics and Machine Learning, DSP System and Mapping toolboxes. The experiment also needs 64-bit Windows, the Data Acquisition Toolbox, a TMSi Saga amplifier with Delsys electrodes (EMG), and an ATI Mini45 sensor with an NI USB-6361 device (force).

Set the data path, date and subject at the top of a script, then run it from the repository root:

```matlab
addpath(genpath('utils'))
analysis_task
```

The results stay in the workspace, where `analysis_coherence` and `figs_single_subject` can plot them.

### Project structure

| File / folder             | Description                             |
| ------------------------- | --------------------------------------- |
| `run_experiment.m`        | Data collection                         |
| `analysis_task.m`         | Main analysis of one participant        |
| `analysis_all_subjects.m` | Analysis across participants            |
| `analysis_*.m`            | Coherence and single-trial analyses     |
| `figs_*.m`, `table_CV.m`  | Figures and summary table               |
| `utils/`                  | Experiment and analysis functions       |
| `+TMSi/`                  | MATLAB package wrapping the TMSi SDK    |
| `EMG_examples/`           | Standalone scripts for hardware testing |

### Data

The data cannot be shared.

### References

1. Casasnovas (2018). [Comparing Upper Limb Intermuscular Coherence between Force- and Myoelectric-Control Tasks](https://repository.tudelft.nl/record/uuid:f614c737-56e7-48e1-9ad6-739a68ab933e). MSc thesis, _Delft University of Technology_.
