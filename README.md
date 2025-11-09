Food Image-Based Calorie and Nutrition Estimation Using Deep Learning
Overview

This project estimates the nutritional values (calories, protein, carbohydrates, and fats) of food items directly from uploaded images.
It uses EfficientNetV2-S for food classification and maps each food class to its nutritional profile.
A Streamlit-based GUI allows users to upload one or multiple images and view results conveniently.

Key Features

Classifies food images from 101 food categories (Food-101 dataset)

Uses EfficientNetV2-S (transfer learning)

Portion-based nutrition estimation (per-100g → scaled by user input)

Supports multiple image uploads at once

User-friendly Streamlit GUI

Option to download results as CSV

Project Workflow
User Uploads Food Image(s)
           ↓
Model Classifies Food Item (EfficientNetV2-S)
           ↓
Nutrition Data Retrieved from CSV
           ↓
User Inputs Portion Size (in grams)
           ↓
Calories, Protein, Carbs & Fats are Calculated
           ↓
Results Displayed + Option to Download CSV

Dataset Used
Dataset	Purpose	Source
Food-101	Training the classifier	Kaggle dataset
Nutrition CSV	Mapping nutrition values	Provided/custom dataset
Model
Attribute	Value
Architecture	EfficientNetV2-S
Training Method	Transfer Learning
Number of Classes	101
Accuracy Achieved	~94–97% (Train), ~88–92% (Real use)
Requirements

Install required dependencies:

pip install torch torchvision timm streamlit pandas numpy pillow

How to Run the App (Local Machine)
streamlit run app.py

How to Run in Kaggle Notebook
!pip install streamlit timm
!pkill streamlit
!streamlit run app.py --server.port 8501 & npx localtunnel --port 8501


Copy the URL shown in output → open in browser.

Project Structure
├── app.py                 # Streamlit application
├── food_model.pth         # Trained model weights
├── nutrition.csv          # Nutrition dataset
├── README.md              # Project documentation
└── /images                # Optional sample food images

Output Screens

Food image display

Predicted class label with confidence

Calories, proteins, carbs, fats based on portion size

Results table + CSV download

Future Enhancements

Automatic portion size detection using depth estimation

Support for regional / homemade food datasets

Deployment as Android/iOS mobile application

