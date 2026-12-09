# 🎓 Student Performance Exploratory Data Analysis (EDA)

An Exploratory Data Analysis (EDA) project built with Python to analyze student exam performance across Math, Reading, and Writing—uncovering how demographics, parental education, lunch types, and test preparation courses impact academic outcomes across 1,000 student records.

## 📊 Key Metrics & Insights

From the analysis of **1,000 student records**, the project highlights several key academic patterns:

* **Subject Averages:**
  * **Reading:** `69.17` (Highest average score)
  * **Writing:** `68.05`
  * **Math:** `66.09`
* **Impact of Test Preparation:** Students who completed the test preparation course achieved a significantly higher median average score (`73.50`) compared to those who did not (`65.33`).
* **Parental Education Influence:** Student performance positively correlates with parental education levels—students whose parents hold a **Master's degree** achieved the highest median average score (`73.33`), while those with **High School** education had the lowest (`65.00`).
* **Socioeconomic / Lunch Factor:** Students receiving a **standard lunch** scored noticeably higher across all three subjects than those receiving a **free/reduced lunch**.
* **Subject Correlations:** Strong positive correlations exist between all three subjects, particularly between **Reading and Writing** scores.
* **Consistent High Achievers:** `110` students scored above `80` in all three subjects simultaneously.

## 🚀 Features & Workflow

1. **Data Cleaning & Quality Checks:**
   * Verified zero missing/null values and zero duplicate rows across all 8 original features.
   * Inspected unique categorical values (`gender`, `race/ethnicity`, `parental level of education`, `lunch`, `test preparation course`).

2. **Feature Engineering:**
   * Standardized subject column names (`math`, `reading`, `writing`).
   * Created `total_score` and `avg_score` metrics for each student.
   * Categorized students into performance tiers (`Excellent`, `Good`, `Average`, `Needs Improvement`) based on average scores.

3. **Data Visualizations (`images/`):**
   * Score distribution histograms across Math, Reading, and Writing.
   * Bar charts comparing average scores by subject, gender, test preparation, parental education, lunch type, and ethnicity.
   * Pairwise scatter plots and a correlation matrix heatmap illustrating relationships between subject scores.

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

## 📁 Project Structure

```text
├── Student_Performance_Analysis.ipynb   # Jupyter Notebook containing full EDA & visualizations
├── StudentsPerformance.csv              # Dataset containing 1,000 student records
├── images/                              # Generated plots and visual charts
│   ├── average_scores_by_subject.png
│   ├── correlation_analysis.png
│   ├── gender_comparison.png
│   ├── parental_level_education.png
│   ├── score_distribution.png
│   └── test_prep_impact.png
└── README.md                            # Project documentation
```

## ⚙️ Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Install the required dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. **Verify the dataset path:**
   Ensure `StudentsPerformance.csv` is in the root directory and update the file path in the notebook to a relative path:
   ```python
   df = pd.read_csv("StudentsPerformance.csv")
   ```

4. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook Student_Performance_Analysis.ipynb
   ```

## 💡 Recommendations

* **Encourage Test Prep Enrollment:** Since completing the test preparation course boosts median average scores by over 8 points, schools should actively promote and expand access to prep programs.
* **Targeted Academic Support:** Provide additional tutoring and resource support for students in the `Needs Improvement` tier and those qualifying for free/reduced lunch programs.
* **Focus on Math Fundamentals:** Because Math has the lowest overall average (`66.09`) and minimum scores (`0`), targeted math workshops could help raise overall student averages.