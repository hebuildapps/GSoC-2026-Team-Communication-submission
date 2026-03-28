# Team Communication Audio Analysis : humanAI foundation
This repository contains the completed tasks for the humanAI screening assignment. The project focuses on using open-source datasets for team communication, evaluating them, and processing team communication audio using audio enhancement algorithms.

## 📂 Repository Structure
- `Notebook_1_Dataset_Evaluation.ipynb`: Uses the **AMI Meeting Corpus** as an ideal dataset for team communication. Performs EDA - Exploratory Data Analysis including waveform plotting, spectrogram generation, and baseline SNR (Signal to Noise Ratio).
- `Notebook_2_Audio_Enhancement.ipynb`: Implements different ways of audio enhancement pipeline to improve audio clarity and downstream ASR (Automatic Speech Recognition)/diarization performance. 
This includes:
  1. **Noise Reduction** (Spectral Gating using `noisereduce`)
  2. **Bandpass Filtering** (300Hz - 3400Hz speech frequency isolation)
  3. **Voice Activity Detection** (VAD-based silence excision)
- `data/`: Directory where the [Input Sample] `sample_conversation.wav` is stored.

### Environment Setup
You will need to install the following core dependencies (either into your system environment or a virtual environment):

```bash
pip install numpy pandas matplotlib scipy librosa noisereduce soundfile jupyter
```

## 🚀 Usage Guide

1. **Clone the Repository**
   ```bash
   git clone https://github.com/hebuildapps/GSoC-2026-Team-Communication-submission.git
   cd GSoC-2026-Team-Communication-submission
   ```

2. **Explore Notebooks**
   Launch the Jupyter server to evaluate the results:
   ```bash
   jupyter notebook
   ```
   - First, run **`Notebook_1_Dataset_Evaluation.ipynb`** to visualize the raw multi-speaker properties.
   - Next, run **`Notebook_2_Audio_Enhancement.ipynb`** to process the data, generate enhanced audio segments in the new `output/` directory, and compare SNR metrics across pipeline stages.

## 📊 Dataset Details
**AMI Meeting Corpus (EN2002a)**
- **License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Why it fits**: The subset provides an unscripted, chaotic, overlapping real-world meeting scenario consisting of distinct speaker identities traversing different acoustic dynamics. This perfectly models the unique challenges faced in real team communication.
