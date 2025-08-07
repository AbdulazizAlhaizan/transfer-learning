[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/41vhtOvu)
## 🧠 Task Overview

You will apply **Transfer Learning** using **EfficientNet** models with two approaches:  
1. **Feature Extraction**  
2. **Fine-tuning**

⚠️ This task **must be completed in Google Colab or a cloud-based environment**. Training deep models like EfficientNet on local machines without GPU/TPU is highly inefficient and may lead to failed or incomplete experiments.



## 📁 Dataset

Dataset is already downloaded and loaded in the notebook. Preprocess as needed for training.



## 🧪 Experiments

### 1️⃣ Feature Extraction  
- freeze all base layers  
- train only the classification head  
Here’s the **README.md** version, clean and straight to the point:

---

## Model Information
- **Base Model**: `EfficientNetB0` (pretrained on ImageNet, frozen)
- **Trainable Layers**: Last dense classification layer only
- **Epochs**: 7

## Training and Validation Metrics
![alt text](image.png)
![alt text](image-1.png)

## Analysis
- Training and validation accuracy remained around 15%.
- Loss stabilized around 2.29.
- Model did not overfit but also did not learn meaningful representations.
- Performance is close to random guessing.

### 2️⃣ Fine-tuning  
- unfreeze last layers  
- retrain full or partial base  

- **Base Model**: `EfficientNetB0` (pretrained on ImageNet, frozen)
- **Trainable Layers**: Last 20  layers 
- **Epochs**: 5
- **Learning Rate**: 1e-5

## Training and Validation Metrics
![alt text](image-2.png)
![alt text](image-3.png)

## Analysis
- Training and validation accuracy remained around 15%.
- Loss stabilized around 2.29.
- Model performance remains close to random chance, indicating more aggressive fine-tuning.
# transfer-learning
