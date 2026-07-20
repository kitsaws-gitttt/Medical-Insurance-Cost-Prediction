# Medical Insurance Cost Prediction using Multiple Linear Regression

**Name :**  Swastik Sharma

**Registration Number :** 23BCY10012

**Application Number :** IN26011866

**Batch Code :** 1A

**Registered Email ID :** swastiksharma9000@gmail.com

**College Email ID :** swastik.23bcy10012@vitbhopal.ac.in

## Objective

The main objective of this project is to build a **Multiple Linear Regression** model that can predict medical insurance charges using customer details such as **age, gender, BMI, number of children, smoking status, and region**. This project also demonstrates the complete machine learning process, from understanding the data to evaluating the model's performance.

---

## Dataset

This project uses the **Medical Cost Personal Insurance Dataset**, which is publicly available on Kaggle.

**Dataset Link:**
https://www.kaggle.com/datasets/mirichoi0218/insurance

> **Note:** The dataset is not included in this repository. Please download the `insurance.csv` file from the Kaggle link before running the notebook.

---

## Libraries Used

The following Python libraries were used to complete this project:

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Methodology

The project was completed by following these steps:

1. Loaded the dataset using Pandas.
2. Explored the dataset to understand its structure and features.
3. Identified the numerical, categorical, and target variables.
4. Checked the dataset for missing values.
5. Converted the categorical columns into numerical values using `LabelEncoder`.
6. Split the data into **80% training** and **20% testing** sets.
7. Trained a Multiple Linear Regression model using the training data.
8. Predicted insurance charges for the test dataset.
9. Evaluated the model using the following performance metrics:
   * Mean Absolute Error (MAE)
   * Mean Squared Error (MSE)
   * R² Score
10. Created an **Actual vs Predicted** scatter plot to visualize the model's predictions.

---

## Results

The Multiple Linear Regression model was able to predict insurance charges with a good level of accuracy. The R² score indicates that the model explains a large portion of the variation in the dataset. The evaluation metrics and scatter plot show that the predicted values are generally close to the actual values, although some high-cost cases are more difficult to predict accurately.

---

## Conclusion

This project shows that customer characteristics such as **smoking status, age, and BMI** have a strong influence on medical insurance charges. Overall, the Multiple Linear Regression model performs well for this dataset and provides reasonably accurate predictions. However, since Linear Regression assumes a linear relationship between the input features and the target variable, it may not perform as well for more complex or non-linear patterns in the data.

---