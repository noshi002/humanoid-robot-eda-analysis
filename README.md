# Humanoid Robot–Mediated Activities Reduce Stress and Depression Symptoms
### Electrodermal Activity (EDA) Analysis – Delayed Control Study

This repository contains the data-processing and analysis pipeline for the study  
Humanoid Robot–Mediated Activities Reduce Stress and Depression Symptoms: An Electrodermal Activity Study with a Delayed Control Design
 
EDA data were collected using the **Empatica EmbracePlus** sensor during baseline, control, and robot-led sessions with participants.  
The analysis focuses on **tonic mean EDA** to quantify arousal changes across conditions.


## Methods Overview
1. **Data Acquisition**  
   - Raw data downloaded from the Empatica Cloud through Amazon S3 Data Bucket.  
   - `.avro` files converted to `.csv` using a custom Python script.

2. **Pre-Processing**  
   - Signal normalization and segmentation (baseline, control, session).  
   - Feature extraction: tonic mean and standard deviation of EDA.

3. **Statistical Analysis**  
   - Repeated-measures ANOVA and paired t-tests conducted on tonic means.  
   - Effect sizes (Cohen’s *dz*) computed.  
   - All analyses performed using the **FLIRT** library.

4. **Visualization**  
   - Plots generated with Matplotlib (boxplots, per-participant trajectories).  
   - Statistical summaries exported to CSV.

---

## Tools & Libraries
- Python 3.x  
- `flirt` – Feature Learning and Interpretable Representations for Time Series  
- `pandas`, `numpy`, `scipy`, `matplotlib`  
- `avro-python3` for file conversion  


