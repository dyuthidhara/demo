#  Psychological and Physiological Pipelines

 
1. **Event-Related Potential (ERP) Gain/Loss Feedback Pipeline**

File: eeg.ipynb

• **Objective**: Demonstrates an end-to-end, reproducible EEG preprocessing and statistical analysis pipeline for evaluating neural responses to reward (Gain) versus error/loss (Loss) feedback in outcome-evaluation and action-control paradigms.

• **Analytical Workflow**:

	1. Signal Simulation & Montage Setup: Generates 60s of 4-channel continuous EEG (Fz, Cz, Pz, Oz at 250 Hz) mapped to a standard 10-20 electrode montage (colin27_1020).
	2. Filtering & Re-referencing: Applies a zero-phase FIR bandpass filter (1.0–40.0 Hz) and common average re-referencing.
	3. Epoching & Baseline Correction: Segments continuous data into -200 ms to +500 ms epochs time-locked to Gain (code = 1) and Loss (code = 2) feedback events with pre-stimulus baseline correction (-200 to 0 ms).
	
	4. **FRN Extraction & Statistical Inference**: Isolates the 240–320 ms Feedback-Related Negativity (FRN) window at Fz, computes single-trial mean amplitudes, and runs a paired-samples t-test (scipy.stats.ttest_rel) alongside condition and difference-wave (Gain − Loss) visualization.

2. **Multimodal Psychophysical Threshold Modelling**

File: Multimodal_psychophysics_consumer_threshold.ipynb

• **Objective**: Models discrete behavioural decision thresholds by synchronizing continuous peripheral physiological metrics with self-reported cognitive states.

• **Analytical Workflow**:

	1. Time-Series Alignment: Aligns continuous peripheral signals (ECG, EDA/GSR, HR) with discrete evaluation windows.
	2. Non-Linear Threshold Estimation: Fits non-linear sigmoidal functions to mathematically identify behavioural inflexion boundaries and cognitive fatigue thresholds.

3. **Reproducible Behavioural Simulation**

File: Reproducible_simulation.ipynb
• Objective: Provides a modular simulation script for testing parameter distributions and response thresholds under controlled experimental assumptions.


