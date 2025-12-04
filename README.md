# Data Analysis Sample Project

A reproducible Python data analysis workflow demonstrating data cleaning, merging, visualization, and documentation using Jupyter notebooks, Quarto reports, and Conda environments.

## Project Structure

```
data-analysis-sample-project/
├── README.md                 # Project documentation
├── analysis_notebook.ipynb   # Jupyter notebook with analysis
├── report.qmd                # Quarto report with embedded Python
├── requirements.txt          # pip dependencies
├── environment.yml           # Conda environment specification
├── data/
│   ├── dataset_part1.csv     # Synthetic customer data
│   └── dataset_part2.csv     # Synthetic order data
└── output/
    └── cleaned_output.csv    # Generated merged dataset
```

## Purpose

This project demonstrates:
- Loading and cleaning CSV data with pandas
- Merging datasets on common keys
- Creating derived columns from existing data
- Visualizing data distributions with matplotlib
- Reproducible environment management with Conda
- Documentation with Quarto reports

## Setup

### Option 1: Using Conda (Recommended)

```bash
# Create and activate the environment
conda env create -f environment.yml
conda activate data-analysis-env

# Launch Jupyter
jupyter notebook analysis_notebook.ipynb
```

### Option 2: Using pip

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook analysis_notebook.ipynb
```

## Workflow

1. **Data Loading**: Load `dataset_part1.csv` (customer info) and `dataset_part2.csv` (order info)
2. **Data Cleaning**: Standardize column names (lowercase, underscores)
3. **Data Merging**: Join datasets on `customer_id`
4. **Feature Engineering**: Calculate `total_with_tax` column (10% tax rate)
5. **Visualization**: Generate histogram of order amounts
6. **Export**: Save cleaned and merged data to `output/cleaned_output.csv`

## Running the Analysis

### Jupyter Notebook

```bash
jupyter notebook analysis_notebook.ipynb
```

Run all cells to execute the complete analysis pipeline.

### Quarto Report

```bash
# Render to HTML
quarto render report.qmd

# Render to PDF (requires LaTeX)
quarto render report.qmd --to pdf
```

## Dataset Description

### dataset_part1.csv (Customer Data)
| Column | Description |
|--------|-------------|
| Customer ID | Unique customer identifier |
| Customer Name | Full name of customer |
| Email Address | Contact email |
| Join Date | Date customer joined |

### dataset_part2.csv (Order Data)
| Column | Description |
|--------|-------------|
| Order ID | Unique order identifier |
| Customer ID | Reference to customer |
| Order Amount | Purchase amount in USD |
| Order Date | Date of purchase |

## Output

The analysis produces:
- `output/cleaned_output.csv`: Merged and cleaned dataset with derived columns
- Histogram visualization of order amount distribution
- Summary statistics of the merged data

## Requirements

- Python 3.9+
- pandas >= 2.0.0
- numpy >= 1.24.0
- matplotlib >= 3.7.0
- jupyter >= 1.0.0

## License

MIT License - feel free to use this as a template for your own projects.
