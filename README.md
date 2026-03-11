# A/B Testing and Customer Segmentation in Python

![Bank Prediction Homepage](ABTesting.png)

## 📌 Project Overview
This project demonstrates a simple A/B testing approach in Python, using **synthetic e-commerce data** to analyze the effectiveness of a new website design. After conducting A/B testing, we further applied **customer segmentation** using **K-Means clustering** to identify different user behaviors based on time spent on the site and purchase amounts.

---
## 📊 A/B Testing: Website Design Experiment

### **Objective**
To determine if a new website design (Group B) leads to higher user engagement and purchase behavior compared to the old design (Group A).

### **Key Metrics**
1. **Time Spent** on the website
2. **Purchase Amount**
3. **Conversion Rate** (whether a user made a purchase or not)

### **Statistical Tests Used**
✅ **T-test for Time Spent** – To check if Group B users spend significantly more time than Group A.  
✅ **T-test for Purchase Amount** – To compare spending behavior between the groups.  
✅ **Chi-Square Test for Conversion Rate** – To determine if conversion rates differ between the two groups.

### **Results Summary**
📌 **Group B showed significant improvements** in all three metrics:
- Users spent more time on the new website.
- Users spent significantly more money.
- Conversion rates were higher in Group B.

🚀 **Conclusion:** The new website design (Group B) is more effective and should be implemented!

---
## 📊 Customer Segmentation Using Clustering

### **Objective**
To segment users based on behavioral data (**Time Spent** & **Purchase Amount**) and identify different customer groups.

### **Method Used**
✅ **K-Means Clustering** (with 3 clusters)

### **Cluster Analysis**
| **Cluster** | **User Type** | **Behavior** | **Business Strategy** |
|------------|--------------|-------------|------------------------|
| **Cluster 0 (Low Time, Low Purchase)** | Casual Visitors | Short visits, minimal spending | Improve UX, offer first-time discounts |
| **Cluster 1 (High Time, Moderate Purchase)** | Potential Buyers | Interested but hesitant to buy | Optimize checkout, offer personalized recommendations |
| **Cluster 2 (High Time, High Purchase)** | Loyal Customers | Engaged & high spenders | Offer loyalty programs, exclusive deals |

📌 **Key Takeaways**
- **Cluster 2 (Loyal Customers)** should be retained with exclusive benefits.
- **Cluster 1 (Potential Buyers)** needs targeted marketing to increase purchases.
- **Cluster 0 (Casual Visitors)** should be engaged with better UI/UX and promotions.

---
## 🔧 Technologies Used
- **Python**
- **Pandas, NumPy** (Data Processing)
- **Matplotlib, Seaborn** (Visualization)
- **Scipy.stats** (Statistical Tests)
- **Scikit-learn** (Clustering Algorithm: K-Means)

---
## 📌 How to Run the Project
1. Install dependencies:  
   ```sh
   pip install pandas numpy matplotlib seaborn scipy scikit-learn
   ```
2. Run the Python script to generate A/B testing results and customer segmentation.
3. Visualize the results to interpret user behavior.

---
## 🚀 Future Improvements
✅ Apply **advanced ML models** for segmentation.  
✅ Use **real-world e-commerce data** for more precise insights.  
✅ Implement **A/B testing automation** with dashboards for tracking experiments.  

---
## 📢 Conclusion
This project is a great starting point to practice **A/B testing** and **customer segmentation** in Python. These techniques are widely used in real-world industries, especially in **e-commerce and digital marketing**.



