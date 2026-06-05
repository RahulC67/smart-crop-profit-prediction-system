# 🌱 AI-Based Smart Crop Advisory System

An intelligent web-based agricultural support platform developed using **Machine Learning**, **Deep Learning**, and **Web Technologies** to assist farmers in crop recommendation, disease detection, profit prediction, and weather monitoring for precision agriculture.

---

# 📌 Project Overview

The AI-Based Smart Crop Advisory System is designed to help farmers make better cultivation decisions using data-driven analysis. The system integrates multiple agricultural services into a single platform, including:

- Crop Recommendation
- Profit Prediction
- Plant Disease Detection
- Weather Monitoring
- Agricultural Record Management

The application analyzes soil nutrients, environmental conditions, and crop leaf images to provide intelligent agricultural guidance.

---

# 🚀 Features

## 🌾 Crop Recommendation
- Recommends suitable crops based on:
  - Nitrogen (N)
  - Phosphorus (P)
  - Potassium (K)
  - pH value
  - Rainfall
  - Temperature
  - Humidity
- Uses **Random Forest Algorithm**

---

## 💰 Profit Prediction
- Predicts:
  - Expected Crop Yield
  - Estimated Profit
- Uses:
  - Environmental conditions
  - Agricultural parameters
  - Historical crop data
- Implemented using **Gradient Boosting Regressor**

---

## 🍃 Disease Detection
- Detects plant diseases from uploaded crop leaf images
- Provides:
  - Disease Name
  - Confidence Score
  - Basic Treatment Suggestion
- Implemented using:
  - **CNN (Convolutional Neural Network)**
  - **MobileNetV2 Architecture**

---

## 🌦️ Weather Monitoring
- Fetches real-time weather information using APIs
- Improves environmental analysis and prediction quality

---

## 🗄️ Database Management
- Stores:
  - User details
  - Prediction history
  - Disease reports
  - Agricultural records
- Implemented using **MySQL**

---

# 🛠️ Technologies Used

## Frontend
- HTML
- CSS
- JavaScript
- Bootstrap

## Backend
- Flask (Python)

## Database
- MySQL

## Machine Learning
- Random Forest
- Gradient Boosting Regressor

## Deep Learning
- TensorFlow
- Keras
- MobileNetV2

## Other Tools
- OpenCV
- NumPy
- Pandas
- Scikit-learn
- Weather API

---

# 🧠 Machine Learning Models

| Module | Algorithm Used |
|---|---|
| Crop Recommendation | Random Forest |
| Profit Prediction | Gradient Boosting Regressor |
| Disease Detection | MobileNetV2 CNN |

---

# 📂 Project Modules

## 1. User Management
- User Registration
- Login Authentication
- Profile Management

## 2. Crop Recommendation Module
- Soil & climate analysis
- Suitable crop prediction

## 3. Profit Prediction Module
- Yield estimation
- Profit forecasting

## 4. Disease Detection Module
- Image upload
- Disease classification

## 5. Weather Monitoring Module
- Real-time weather updates

## 6. Database Management Module
- Prediction history
- Disease reports
- User records

---

# 📊 Input Parameters

## Crop Recommendation Inputs
- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- pH Value
- Temperature
- Humidity
- Rainfall

## Profit Prediction Inputs
- Soil nutrients
- Environmental conditions
- Land details

## Disease Detection Input
- Crop leaf image

---

# 📈 Output Generated

- Recommended Crop
- Predicted Yield
- Estimated Profit
- Disease Name
- Confidence Score
- Treatment Suggestion
- Weather Information

---

# 🏗️ System Architecture

The system architecture consists of four major layers:

1. Input Layer
2. Processing Layer
3. Database Layer
4. Output Layer

The application collects agricultural information from users, processes the data using Machine Learning and Deep Learning models, stores records in MySQL, and displays predictions through a web interface.

---

# 🔄 Workflow

1. User enters agricultural parameters
2. Weather data is fetched using APIs
3. Data preprocessing is performed
4. ML/DL models process input data
5. Results are generated
6. Output is displayed to user
7. Prediction history is stored in database

---

# 🧪 Data Preprocessing

- Missing value handling
- Feature scaling
- Data normalization
- Label encoding
- Image resizing
- Image normalization

---

# 📸 Disease Detection Process

1. Upload crop leaf image
2. Resize image to 224×224
3. Normalize image pixels
4. Pass image to MobileNetV2 model
5. Predict disease class
6. Generate confidence score
7. Display disease result

---

# 📊 Results

The system produced:
- Accurate crop recommendations
- Stable profit estimation
- Reliable disease classification
- Improved environmental analysis using weather integration

---

# 🔐 Security Features

- User authentication
- Database security
- Input validation
- Secure API handling

---

# 🌍 Future Scope

- IoT sensor integration
- Cloud deployment
- Voice assistant support
- Multilingual chatbot
- Real-time monitoring
- Mobile application development

---

# 💻 Installation Guide

## Step 1: Clone Repository
```bash
git clone https://github.com/your-username/smart-crop-advisory-system.git
```

## Step 2: Navigate to Project Folder
```bash
cd smart-crop-advisory-system
```

## Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

## Step 4: Configure MySQL Database
- Create database
- Import SQL file
- Update database credentials in Flask configuration

## Step 5: Run Application
```bash
python app.py
```

---

# 📋 Requirements

- Python 3.10+
- MySQL
- Flask
- TensorFlow
- OpenCV
- Scikit-learn

---

# 👨‍💻 Team Members

| Name | USN |
|---|---|
| Rahul Chavhan | 1RN23CS161 |
| Rajshekar A G | 1RN23CS164 |
| Sameer M | 1RN23CS184 |
| Bharath Y K | 1RN24CS402 |

---

# 🏫 Institution

Department of Computer Science and Engineering  
RNS Institute of Technology, Bengaluru

---

# 📚 Research Area

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Precision Agriculture
- Smart Farming

---

# 📜 License

This project is developed for academic and research purposes.

---

# ⭐ Conclusion

The AI-Based Smart Crop Advisory System combines crop recommendation, disease detection, weather monitoring, and profit prediction into a single intelligent agricultural platform. The system helps farmers make informed decisions, improve productivity, and reduce crop-related losses using AI-driven analysis and automation.
