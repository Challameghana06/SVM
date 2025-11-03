# ⚙️ Support Vector Machine (SVM) – Classification Model

## 📄 Project Description
This project demonstrates the implementation of the **Support Vector Machine (SVM)** algorithm — a powerful supervised learning technique used for both classification and regression.  
SVM works by finding the optimal hyperplane that best separates data points of different classes with maximum margin.  
Through this notebook, we explore how SVM performs with different kernels, visualize decision boundaries, and evaluate the model’s accuracy on real-world data.

---

## 🎯 Objectives
- To understand the working principle of **Support Vector Machines**.  
- To implement **linear**, **polynomial**, and **RBF kernels** for different datasets.  
- To evaluate model performance using metrics such as accuracy, precision, recall, and F1-score.  
- To visualize how kernel selection affects decision boundaries.

---

## 🧩 Technologies Used
- **Language:** Python  
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn  
- **Environment:** Jupyter Notebook  

---

## ⚙️ Key Steps
1. **Data Loading & Exploration** – Import and understand the dataset through summary statistics and visualization.  
2. **Data Preprocessing** – Handle missing values, encode categorical data, and perform feature scaling.  
3. **Model Training** – Implement SVM using `sklearn.svm.SVC` with different kernel functions.  
4. **Model Evaluation** – Assess performance using confusion matrix and classification metrics.  
5. **Visualization** – Plot decision boundaries and support vectors for better understanding.  
6. **Hyperparameter Tuning** – Optimize parameters like `C`, `gamma`, and `kernel` for best accuracy.

---

## 📊 Results & Insights
- Achieved high classification accuracy using **RBF kernel**.  
- Identified key hyperparameters influencing model performance.  
- Visualized how different kernels affect the shape of decision boundaries.  
- Demonstrated robustness of SVM for linearly and non-linearly separable data.

---

## 👩‍💻 Author
**Challa Meghana**  
Machine Learning | Data Science Enthusiast  

---

## 🏁 Conclusion
The **Support Vector Machine** algorithm is an effective and versatile model for classification problems, particularly where clear class boundaries exist.  
Its kernel trick and margin maximization make it one of the most reliable techniques for small- to medium-sized datasets.

---

## 🚀 How to Run
1. Clone this repository or download the notebook file.  
2. Install the required dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
