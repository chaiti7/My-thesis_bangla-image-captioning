# A Framework for Context-Aware Bangla Image Caption Generation

This repository contains the implementation of my undergraduate thesis titled:

**“A Framework for Context-Aware Bangla Image Caption Generation”**

The work focuses on developing and analyzing image caption generation models for Bangla, a low-resource language, using both convolutional and transformer-based architectures.

---

## 📌 Overview
Image caption generation is a challenging vision–language task. While significant progress has been achieved for high-resource languages, Bangla image captioning remains underexplored due to limited datasets and linguistic resources.  
This thesis proposes a context-aware framework that leverages transformer-based modeling to improve Bangla caption generation.

---

## 🧠 Models Implemented
- CNN–LSTM (Baseline)
- Attention-based CNN–LSTM
- FastText + CNN–LSTM
- **Vision Transformer (ViT) + Transformer Decoder (Proposed Model)**

---

## 📊 Dataset
- Total Images: **9,160**
- Language: **Bangla**
- Image Size: **224 × 224**
- Train / Validation Split: **8,244 / 916**

---

## 📈 Evaluation Metrics
- BLEU
- METEOR
- ROUGE-L  

(CIDEr was not used due to its limitations in low-resource Bangla datasets.)

---

- Python
- TensorFlow / Keras
- Hugging Face Transformers
- FastText (Bangla pretrained embeddings)

---

## 📂 Repository Structure

