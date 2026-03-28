# Hugging_face_models
# 🤗 Hugging Face NLP & Generative AI Models

## 🚀 Overview
This project demonstrates the implementation of multiple Natural Language Processing (NLP) and Generative AI tasks using Hugging Face Transformers and Diffusers.

It covers end-to-end usage of pretrained models for real-world applications like sentiment analysis, spam detection, summarization, translation, question answering, and image generation.

---

## 🧠 Tasks Implemented

### ✅ 1. Dataset Loading
- Loaded IMDB dataset using Hugging Face Datasets

### ✅ 2. Transformer Basics
- Loaded BERT model (`bert-base-uncased`)
- Tokenization and embedding generation

---

### ✅ 3. Sentiment Analysis
- Model: `distilbert-base-uncased-finetuned-sst-2-english`
- Classifies text into Positive / Negative

---

### ✅ 4. Text Classification (Spam Detection)
- Classifies messages into:
  - Spam
  - Not Spam
- Custom label mapping implemented

---

### ✅ 5. Text Summarization
- Model: `facebook/bart-large-cnn`
- Converts long text into concise summaries

---

### ✅ 6. Text-to-Text Generation (Translation)
- Model: `t5-small`
- Example: English → Spanish translation

---

### ✅ 7. Question Answering (QA System)
- Model: `bert-large-uncased-whole-word-masking-finetuned-squad`
- Extracts answers from context using questions

---

### ✅ 8. Text-to-Image Generation
- Model: Stable Diffusion (`runwayml/stable-diffusion-v1-5`)
- Generates images from text prompts

---

## 🛠️ Tech Stack
- Python
- Hugging Face Transformers
- Hugging Face Datasets
- Diffusers
- PyTorch

---

## ⚙️ Installation

```bash
pip install transformers datasets torch diffusers accelerate
