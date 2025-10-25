# Volcano Eruptions EDA

This project explores a dataset of global volcanic eruptions using Python. It covers data cleaning, visualization, and statistical analysis to uncover patterns in volcanic activity by country, eruption status, and other features. The analysis is structured as a comprehensive EDA examination with multiple sections addressing different aspects of volcanic activity.

## Key Findings
- Indonesia shows the highest volcanic activity with multiple "Historical" and "Holocene" status volcanoes
- Significant correlations found between geographical and damage-related variables
- Most numerical variables exhibit normal distribution except for damage metrics
- Notable outliers identified in country-wise volcanic activity distribution

## Features

- Cleans and preprocesses the dataset
- Visualizes eruption data with plots and charts
- Analyzes eruption status (Holocene, Historical, etc.) by country
- Identifies trends, risk factors, and key insights
- Drops columns with more than 50% missing values
- Compares volcanic activity across countries and statuses
- Calculates and interprets skewness for numerical variables

## Getting Started
git init
1. Clone the repository.
2. Install required Python packages:
   ```bash
   pip install pandas matplotlib seaborn
   ```
3. Run the Jupyter notebook `VOLCANO_ANALYZE.ipynb`.

## Dataset

- `volcano_data_2010_new.csv`: Contains volcano eruption records and attributes.

## Analysis Steps

- Data cleaning: Handle missing values, drop columns with >50% nulls
- Descriptive statistics: Summarize features like elevation, type, status
- Visualization: Bar plots, scatter plots, pairplots for variable relationships
- Categorical analysis: Compare volcanic activity by country and status
- Skewness: Calculate and interpret skewness for numerical columns
- Correlation Analysis: Examine relationships between numerical variables using heatmaps
- Feature Engineering: Convert categorical variables to numeric using Label Encoding
- Statistical Analysis: Box plots for distribution analysis by country
- Insights: Draw conclusions about volcanic risk and activity patterns

## Technical Details
- Python Version: 3.x
- Key Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn
- Analysis Format: Jupyter Notebook
- Data Processing: Label Encoding for categorical variables
- Visualization Tools: Seaborn for advanced plotting

## Results

- Visualizations and inferences about volcanic activity patterns
- Data-driven insights for understanding eruption risks

## License

This project is for educational and analytical purposes.
