
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=25&pause=1000&color=006D77&center=true&vCenter=true&width=700&lines=Customer+Spending+%26+Tip+Analysis;Exploring+Restaurant+Spending+Patterns;Turning+Data+into+Visual+Stories" />

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C9A8A?style=for-the-badge)

**A Data Visualization Project using Python, Matplotlib and Seaborn**

</div>

---

## 📌 About the Project

This project explores customer spending and tipping behaviour using the Seaborn Tips dataset.

Python visualization libraries are used to understand bill distributions, tipping patterns across days, relationships between total bills and tips, and correlations among numerical variables.

## 📈 Dashboard Visualization

<div align="center">

<img src="tips_overview.png" width="100%" alt="Customer Spending and Tip Analysis"/>

</div>

## 🎯 Questions Explored

- How are customer total bills distributed?
- How does tip distribution vary by day?
- Is there a relationship between total bill and tip?
- Which numerical variables are correlated?
- Which day has the highest average total bill?

## 📊 Visualizations & Insights

| Visualization | Key Insight |
|---|---|
| Histogram | Most bills are concentrated in the lower-to-middle range |
| Box Plot | Tip distributions vary across days |
| Scatter Plot | Higher bills generally tend to have higher tips |
| Correlation Heatmap | Total bill and tip have a correlation of 0.68 |
| Bar Chart | Sunday has the highest average bill |

## 🔍 Correlation Highlights

| Variable Pair | Correlation |
|---|---:|
| Total Bill & Tip | 0.68 |
| Total Bill & Size | 0.60 |
| Tip & Size | 0.49 |

## 📂 Dataset Information

- **Dataset:** Seaborn Tips Dataset
- **Source:** `sns.load_dataset("tips")`
- **Rows:** 244
- **Columns:** 7

**Features:**
- total_bill
- tip
- sex
- smoker
- day
- time
- size

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

## ⚙️ How to Run

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/<your-repository-name>.git
```

**2. Install dependencies**

```bash
pip install pandas matplotlib seaborn jupyter
```

**3. Open the notebook**

Open `Data_Visualization.ipynb` using Jupyter Notebook or Google Colab.

**4. Run the cells**

Execute the notebook cells to reproduce the analysis and visualizations.

## 📁 Project Structure

```text
Customer-Spending-and-Tip-Analysis/
│
├── assets/
│   ├── tips_overview.png
│   └── tips_analysis_animation.gif
│
├── Data_Visualization.ipynb
└── README.md
```

## 🎓 Learning Outcomes

- Understanding data visualization techniques
- Creating histograms, box plots and scatter plots
- Generating correlation heatmaps
- Customizing chart colors and formatting
- Identifying patterns and relationships in data
- Communicating insights through visual storytelling

---

<div align="center">

### ✨ Turning Data into Visual Stories ✨

**Built with Python | Matplotlib | Seaborn**

</div>
