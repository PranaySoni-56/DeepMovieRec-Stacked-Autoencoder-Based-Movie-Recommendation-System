# 🎬 DeepMovieRec: Stacked Autoencoder-Based Movie Recommendation System

## 📘 Overview
DeepMovieRec is an intelligent recommendation system built using **Stacked Autoencoders**, a deep learning architecture that learns hidden user–movie relationships from historical data. This project predicts unseen ratings and personalizes movie recommendations efficiently.


## 🚀 Features
- Learns user–movie interaction patterns using stacked autoencoders  
- Predicts missing movie ratings for users  
- Handles sparse rating datasets effectively  
- Evaluates model performance with Root Mean Square Error (RMSE)


## 🧩 Model Architecture
- **Algorithm:** Stacked Autoencoders  
- **Layers:** Input → Encoding → Bottleneck → Decoding  
- **Activation:** Sigmoid  
- **Loss Function:** Mean Squared Error (MSE)  
- **Optimizer:** Adam  


## 📊 Workflow
1. **Data Preprocessing:** Convert rating data into user–movie matrices  
2. **Model Construction:** Build stacked autoencoder layers using Keras/TensorFlow  
3. **Training:** Reconstruct user preferences with unsupervised learning  
4. **Prediction:** Estimate unseen ratings  
5. **Evaluation:** Measure performance using RMSE


## 🛠️ Technologies Used
- **Python**
- **NumPy**, **Pandas**
- **TensorFlow / Keras**
- **Matplotlib**

## 📈 Results
Model successfully reconstructs user preferences
Achieved low RMSE, indicating high prediction accuracy
Provides personalized movie recommendations

## 👨‍💻 Author
**Pranay Soni**
**Data Science | Machine Learning | Deep Learning Enthusiast**
