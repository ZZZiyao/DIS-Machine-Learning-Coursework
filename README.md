# M1 Coursework Submission

This repository contains the full submission for the M1 coursework.  
All code, analysis, and written explanations are provided in a single Jupyter notebook, as required.

---

## Main Notebook

### `coursework.ipynb`

- This notebook contains **all code and markdown cells** for the coursework.
- Sections are clearly labelled to correspond to the respective questions.
- All functions and classes are documented with appropriate docstrings.
- The notebook can be executed top-to-bottom to reproduce all results.

---

## Trained Model (Question 2)

For **Question 2**, the best-performing neural network obtained during training is provided separately, as required:

- **Model architecture**:  
  `best_model_handwritten.keras`

- **Model weights**:  
  `best_model_handwritten.weights.h5`

These files correspond to the best validation performance reported in the notebook.

---

## Question 5: Embedding Training Outputs

The following directories contain outputs generated during the training of embedding models for **Question 5**:

- `runs_q5_grid_coarse/`
- `runs_q5_grid_finetune/`

These folders store intermediate and final results (e.g. embeddings and logs) produced during training.  
They are committed to the repository so that all figures and visualisations in the notebook can be reproduced **without re-running the full training procedure**, which is computationally expensive.

If only reviewing the notebook and results, these directories can be safely ignored.

---

## Deployment / Environment Setup

Clone the repository and navigate to the project root directory:

```bash
git clone <repository-url>
cd <repository-name>
```

All required Python dependencies are listed in `requirements.txt`.

To install the dependencies, run the following command from the project root directory:


```bash
pip install -r requirements.txt
```

All results, figures, and plots reported in the coursework have already been generated and are included in this repository. The notebook can therefore be opened and reviewed directly without re-running the full training pipeline.

The trained model files and embedding outputs are loaded automatically where required. In particular, the directories runs_q5_grid_coarse/ and runs_q5_grid_finetune/ contain saved outputs produced during the embedding training for Question 5. These files are committed so that all visualisations can be reproduced without re-running training.

Re-running the training code is not recommended, as the training process is computationally expensive and may take a significant amount of time. 

---

## Statement of Use of AI

AI tools (including ChatGPT) were used to assist with writing and refining code documentation, including docstrings, to improve clarity and consistency. All code logic, algorithms, modelling choices, and results were developed independently by the author. The use of AI was strictly limited to documentation and debugging and did not contribute to the design or implementation of the methods.

---

## Author

Ziyao Xiong  
zx342@cam.ac.uk



