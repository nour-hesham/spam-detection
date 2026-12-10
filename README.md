# Spam Detection with XLM-RoBERTa

Classify message text as spam or non-spam with two fine-tuned XLM-RoBERTa models. The notebooks cover data exploration, training, evaluation, and example predictions.

## What is included

- [Base model notebook](notebooks/train_xlm_roberta_base_spam.ipynb): the main workflow, with two training epochs and saved test results.
- [Large model notebook](notebooks/train_xlm_roberta_large_spam.ipynb): a separate one-epoch experiment. It includes saved test results; model export failed because storage was full.
- Class distributions, message-length plots, accuracy, weighted F1, and classification reports.
- Model saving and reloading code, with a separate output folder for each run.

Built with Python, PyTorch, Hugging Face Transformers and Datasets, scikit-learn, pandas, NumPy, Matplotlib, and Seaborn.

## Data and results

The notebooks use [FredZhang7/all-scam-spam](https://huggingface.co/datasets/FredZhang7/all-scam-spam). Saved summaries contain 42,619 messages: 25,187 non-spam and 17,432 spam. Each experiment uses stratified splits of 29,833 training, 4,262 validation, and 8,524 test messages.

| Experiment | Saved test accuracy | Saved weighted F1 |
|---|---:|---:|
| XLM-RoBERTa base | 99.21% | 0.99214 |
| XLM-RoBERTa large | 99.04% | 0.99037 |

These results come from separate runs with unseeded splits. They are not a controlled model comparison. The current notebooks use seed 42 and have not been rerun. Messages are truncated to 512 tokens; performance on new sources or individual languages has not been established.

The pretrained models are [FacebookAI/XLM-RoBERTa base](https://huggingface.co/FacebookAI/xlm-roberta-base) and [large](https://huggingface.co/FacebookAI/xlm-roberta-large). See the linked dataset and model cards for their terms and background.

## Run a notebook

Use Python 3.12 and a Jupyter environment. Training needs internet access, substantial free disk space, and suitable compute; a CUDA GPU is recommended. Model weights and data are downloaded when the relevant cells run. The base notebook's saved training time was about two hours on its recorded environment; your runtime will vary.

From this folder, in PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab
```

The dependency file follows the recorded base environment. Choose a compatible PyTorch CUDA build for your GPU if needed. These setup instructions have not been verified in a fresh environment.

Open the base notebook in `notebooks/` first and run cells in order. The kernel may start in the project root or `notebooks/`; outputs are always saved under the project root. The final cells demonstrate text prediction and model reload. Outputs go to `runs/xlm_roberta_base_spam/<run_id>/` or `runs/xlm_roberta_large_spam/<run_id>/`, with `checkpoints/` and `model/` subfolders. Each run uses a new ID to protect earlier outputs.
