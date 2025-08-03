
# Mall Customers Analysis

This project performs exploratory data analysis (EDA) on the **Mall Customers** dataset. The goal is to understand customer behavior using features like age, gender, income, and spending score — often a first step towards customer segmentation using clustering techniques such as K-Means.

## 📁 Dataset

The dataset used in this project is `Mall_Customers.csv`, which contains the following columns:

- `CustomerID`: Unique ID assigned to the customer.
- `Gender`: Gender of the customer.
- `Age`: Age of the customer.
- `Annual Income (k$)`: Income of the customer in thousands.
- `Spending Score (1-100)`: Score assigned based on customer behavior.

## 🧰 Libraries Used

- `pandas` – for data manipulation
- `numpy` – for numerical operations
- `matplotlib` & `seaborn` – for data visualization

## 📊 Project Workflow

1. **Data Loading**: Import the CSV dataset into a pandas DataFrame.
2. **Exploratory Data Analysis (EDA)**:
   - Distribution of gender, age, and income.
   - Correlation and pair plots.
   - Visualizations for spending patterns.
3. **(Optional) Clustering**:
   - Apply K-Means or another clustering algorithm (if added later).

## 🧠 Future Improvements

- Add clustering models (e.g., K-Means, DBSCAN).
- Build a Streamlit dashboard for interactive customer segmentation.
- Analyze spending trends using advanced statistics.


   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
