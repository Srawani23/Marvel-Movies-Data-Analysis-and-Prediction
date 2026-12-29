# Marvel Movies – Data Analysis and Prediction

## Project Overview
This project explores Marvel movie ratings, audience reception, and box-office performance using Python. It combines Exploratory Data Analysis (EDA), data visualization, Machine Learning, and Deep Learning to understand movie performance and predict Rotten Tomatoes Audience Scores.

## Objectives
- Analyze ratings and financial performance of Marvel movies.
- Explore relationships between movie budgets and box-office collections.
- Visualize audience ratings and CinemaScore distributions.
- Predict Rotten Tomatoes Audience Scores using regression models.
- Compare Linear Regression and Artificial Neural Network (ANN) performance.

## Technologies Used
- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn, Linear Regression
- **Deep Learning:** TensorFlow, Keras, Artificial Neural Network
- **Environment:** Jupyter Notebook / Google Colab

## Dataset
The project uses a Marvel Movies dataset containing movie information, IMDb ratings, IMDb Metascores, Rotten Tomatoes Audience Scores, CinemaScores, production budgets, domestic gross, and worldwide gross.

**Dataset File:** `Marvel_Movies_Dataset.csv`

## Project Workflow

### 1. Data Analysis and Exploration
- Loaded and examined the dataset.
- Inspected data types and missing values.
- Explored movie ratings and financial performance.

### 2. Data Visualization
Created visualizations to understand:
- IMDb ratings across Marvel movies.
- Top 10 movies by IMDb Metascore.
- Relationship between worldwide gross, domestic gross, and movie budgets.
- CinemaScore distribution.
- Top 10 movies by Rotten Tomatoes Audience Score.

### 3. Machine Learning – Linear Regression
Developed a Linear Regression model to predict Rotten Tomatoes Audience Scores using:
- Worldwide Gross
- Domestic Gross
- Production Budget

Evaluated the model using:
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### 4. Deep Learning – Artificial Neural Network
Built an ANN using TensorFlow and Keras for the same prediction task.

Implemented:
- Feature scaling using StandardScaler.
- Dense layers with ReLU activation.
- Adam optimizer.
- Early stopping to help reduce overfitting.
- Model evaluation and comparison with Linear Regression.

## Model Comparison
Both models were evaluated using the same target variable and train-test split. Their performance was compared using R² Score, MAE, and RMSE.

## Project Structure

```text
Marvel-Movies-Data-Analysis-and-Prediction/
│
├── Marvel_Movies_Project.ipynb
├── Marvel_Movies_Dataset.csv
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the notebook using Jupyter Notebook or Google Colab.
3. Install the required Python libraries.
4. Ensure `Marvel_Movies_Dataset.csv` is available.
5. Execute the notebook cells in sequence.

### Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

## Limitations
The dataset contains a relatively small number of movies. Therefore, model evaluation scores and predictions may be unstable and should be treated as an academic demonstration rather than reliable real-world forecasts. A larger dataset and additional relevant features could improve predictive performance.

## Author
**Srawani Beldar**

MCA – Artificial Intelligence & Machine Learning
