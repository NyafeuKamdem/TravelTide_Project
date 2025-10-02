## 📚 README.md: TravelTide Rewards Experience

### 🎯 Project Goal

The primary business goal for this project is to **boost engagement in the TravelTide rewards program** by identifying distinct customer segments and using a Machine Learning model to recommend the most personalized reward perk to each user based on their value and behavior.

---

### 💡 Research Question & Core Hypothesis

This analysis focuses on validating whether personalized perks can drive engagement.

**Research Question:** Can we effectively segment TravelTide users into distinct, statistically different tiers (Bronze, Silver, Gold) based on historical behavior and spending, and use this segmentation to predict the appropriate tier for new users, enabling highly personalized perk recommendations?

**Core Hypothesis (H1):** Customers segmented into statistically distinct tiers of value (Bronze, Silver, Gold) will respond best to unique, personalized perks aligned with their demonstrated travel behavior, leading to higher rewards sign-up rates.

* **Gold Tier (High Value):** Will be most engaged by the **Free Hotel Night** perk.
* **Silver Tier (Medium Value):** Will be motivated by the **No Cancellation Fees** perk.
* **Bronze Tier (Lower Value):** Will be encouraged by the **Free Hotel Meal** perk.

---

### 🛠️ Setup and Requirements

To run this project, you need access to the data and the required Python libraries.

#### 1. Data Source (PostgreSQL)

The notebook connects to a PostgreSQL database using the following connection string. **This connection must be active and accessible for the notebook to run.**

```python
traveltide_url = 'postgresql://Test:bQNxVzJL4g6u@ep-noisy-flower-846766.us-east-2.aws.neon.tech/TravelTide?sslmode=require'

#### 2. Python Environment

The following libraries are required. They can be installed using pip:

```bash
pip install sqlalchemy numpy pandas matplotlib seaborn scikit-learn scipy

---

### 🏃 How to Run the Analysis

The core analysis is contained within the Jupyter Notebook (`TravelTide_Rewards_Experience.ipynb`) located in the `/ipynb` folder.

1.  **Clone or Download** the project repository.
2.  **Ensure Connectivity:** Verify your environment has access to the PostgreSQL database URL provided above.
3.  **Open the Notebook:** Launch Jupyter (or JupyterLab) and open the notebook file.
4.  **Run All Cells:** Execute all cells in sequential order. The notebook is fully self-contained.

---

### 📤 Output Artifacts

Running the notebook will produce the following files (or regenerate the ones already saved):

| Filename | Description |
| :--- | :--- |
| `df_finale.csv` | **Final deliverable.** A CSV containing one row per active user, the assigned `customer_class`, and the personalized perk recommendation. (Validated for one row per user). |
| Files in `/img` | All key charts (Histograms, Boxplots, Correlation Heatmaps, and the Classification Report heatmaps) generated during the EDA and Model evaluation phases. |

---

