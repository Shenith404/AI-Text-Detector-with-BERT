# AI-Text-Detector-with-BERT

This repository provides a **step-by-step guide** to fine-tuning **BERT** for text classification using the [Hugging Face Transformers](https://huggingface.co/transformers/) library.  
We demonstrate this with a **Human vs AI text classification** example, but you can easily adapt the code for any binary or multi-class classification task. 🚀

---

## 📖 Table of Contents

- [Introduction](#-introduction)
- [Features](#-features)
- [Setup](#-setup)
- [Dataset](#-dataset)
- [Training Pipeline](#-training-pipeline)
- [Evaluation](#-evaluation)
- [Results](#-results)
- [Conclusion](#-conclusion)
- [References](#-references)

---

## 🔍 Introduction

With the rise of generative AI models, distinguishing between **AI-generated** and **human-written** text has become an important challenge.  
In this guide, we show how to **fine-tune BERT** to solve such a classification problem using Hugging Face tools.

---

## ✨ Features

- Fine-tunes **BERT (`bert-base-uncased`)** for text classification
- Uses Hugging Face `datasets`, `transformers`, and `evaluate`
- Supports GPU training (`cuda` if available)
- Implements **F1-score evaluation** (better for binary/imbalanced tasks)
- Ready-to-adapt for **any text classification dataset**

---

## ⚙️ Setup

Clone this repo and install the dependencies:

```powershell
git clone <repo-url>
cd "AI Text Detector with BERT"
pip install -U datasets huggingface_hub fsspec transformers evaluate
```

## 📚 Dataset

We use the [AI-human-text](https://huggingface.co/datasets/andythetechnerd03/AI-human-text) dataset, which contains over 463,000 records of human and AI-generated text. For faster training, we select 200,000 samples with a fixed random seed for reproducibility.

---

## 🏗️ Training Pipeline

- **Check GPU availability**
- **Load and preprocess dataset**
- **Visualize class distribution**
- **Split data into train/validation**
- **Load BERT model and tokenizer**
- **Freeze base layers, unfreeze pooler**
- **Tokenize and prepare data**
- **Define metrics and training arguments**
- **Train with Hugging Face Trainer (EarlyStoppingCallback)**
- **Evaluate model performance**
- **Test model on custom sentences**
- **(Optional) Push model to Hugging Face Hub**

---

## 📊 Evaluation

We use the following metrics for evaluation:

- **Accuracy**
- **F1 Score**
- **ROC AUC**

Metrics are computed using the `evaluate` library and logged during training. Results can be visualized with TensorBoard:

```python
%load_ext tensorboard
%tensorboard --logdir ./results
```

---

## 🏆 Results

The model achieves strong performance on the validation set. You can test the model with custom sentences:

```python
text = "he is going to kill a man who killed his only son in new york"
input_encoded = tokenizer(text, return_tensors='pt').to(device)
with torch.no_grad():
	output = model(**input_encoded)
logits = output.logits
preds = torch.argmax(logits, -1)
print(classes[preds])
```

---

## 📤 Push to Hugging Face Hub

Login and push your trained model:

```python
from huggingface_hub import notebook_login
notebook_login()
trainer.push_to_hub("final_ai_human_classifier")
```

---

## 🔗 References

- [BERT Model](https://huggingface.co/google-bert/bert-base-uncased)
- [AI-human-text Dataset](https://huggingface.co/datasets/andythetechnerd03/AI-human-text)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/index)

---

For a full step-by-step guide, see the notebook: `Ai_text_detector_2_0.ipynb`
