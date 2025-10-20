# 🍽️ Restaurant Tips Analysis

## 📖 Project Description
This project explores the restaurant tips dataset to understand how different factors (such as gender, smoking status, day of the week, and time of day) influence the amount of tips given.  
The analysis uses descriptive statistics and visualizations to uncover patterns in tipping behavior.

---

## 📊 Data Description

- **Source of the data:**  
  The dataset comes from the `tips.csv` file, available on this GitHub repository (https://raw.githubusercontent.com/RusAbk/sca_datasets/main/tips.csv).

- **Description of the dataset:**  
  The dataset contains 244 restaurant bills collected in the US in 1987. Each row represents a customer’s bill and includes:  
  - `total_bill`: Total amount of the bill  
  - `tip`: Tip amount given  
  - `sex`: Gender of the person paying  
  - `smoker`: Whether the person is a smoker  
  - `day`: Day of the week  
  - `time`: Lunch or Dinner  
  - `size`: Size of the dining party  

- **How to access the data:**  
  You can load it directly into a pandas DataFrame with:  
  ```python
  import pandas as pd
  df = pd.read_csv("https://raw.githubusercontent.com/RusAbk/sca_datasets/main/tips.csv")

## 🎯 Main Goals
Explore the dataset and clean column types.

Calculate measures of central tendency (min, max, mean, median) for tips.

Compare tipping behavior across groups:

- Smokers vs Non-smokers

- Male vs Female

- Weekends vs Weekdays

- Dinner vs Non-dinner

Visualize distributions with histograms.

Draw insights and general conclusions about tipping behavior.

## 📈 Results
**Key Findings**
- **Smokers vs Non-smokers**: Smokers give slightly higher tips on average, and their range of tips is wider.

- **Male vs Female**: Males tend to give more tips than females, with a wider range. Both usually tip small amounts (2–4), but males peak at 2, while females peak at 3.

- **Weekends vs Weekdays**: Weekend tips are generally higher and more spread out, while weekday tips are smaller and less varied.

- **Dinner vs Non-dinner**: Dinner tips are higher and more frequent in the 2–4 range, while non-dinner tips peak lower, around 1–2.

## ✅ General Conclusion
**Most people give small tips (around 2–4)**, but tipping behavior varies slightly depending on gender, smoking status, day of the week, and meal time. Dinner and weekend occasions tend to bring higher tips, while smokers and males show a tendency to give larger tips compared to non-smokers and females.
