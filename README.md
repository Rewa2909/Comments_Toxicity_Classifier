# Toxic Comment Classifier (Deep Learning Project)

This project implements a deep learning model to detect toxic language in user comments.  
It performs **multi-label classification** across six categories of toxicity:

- toxic  
- severe_toxic  
- obscene  
- threat  
- insult  
- identity_hate  

The model was trained on the Kaggle **Toxic Comment Classification Challenge dataset** using a deep learning architecture.  
Text preprocessing is handled by a fitted vectorizer (`vectorizer.pkl`), which converts raw comments into numerical features.  
The trained model (`toxicity.h5`) then predicts probabilities for each of the six categories.

An interactive **Gradio interface** is provided, allowing users to input any comment and instantly see which toxicity labels are triggered.

---

## Live Demo

You can try the interactive dashboard here:  
[View on Hugging Face Spaces](https://huggingface.co/spaces/Rewa29/Comment_Toxicity_Identifier)

---

## Purpose

- Demonstrates **multi-label text classification** with deep learning.  
- Provides a practical tool for **content moderation** in forums, social media, and chat platforms.  
- Showcases deployment of a deep learning model on **Hugging Face Spaces**.  

---

## Highlights

- End-to-end **Deep Learning pipeline**: preprocessing → training → deployment.  
- Real-time inference with **Gradio**.  
- Multi-label classification across six toxicity categories.  

---

## Running Locally

```bash
pip install -r requirements.txt
python app.py
