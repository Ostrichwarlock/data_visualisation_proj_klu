# COVID-19 Data Visualization & Analysis Project

A comprehensive data analysis project examining COVID-19 pandemic trends, healthcare capacity impacts, vaccination effectiveness, policy interventions, and regional comparisons.

## 📋 Project Overview

This project provides end-to-end analysis of COVID-19 data, including:
- Exploratory data analysis and schema profiling
- Feature engineering (CFR, peaks, lags, rolling averages, clustering)
- Statistical analysis and visualization
- Tableau-ready datasets for interactive dashboards
- Comprehensive documentation

### Research Questions Addressed

1. **Epidemic Trends & Peaks**: How did cases/deaths evolve? When did countries hit peaks?
2. **Capacity vs Outcomes**: Relationship between hospital capacity and mortality
3. **Vaccination Impact**: Correlation between vaccination rollout and outcome improvements
4. **Policy Interventions**: Effect of stringency measures on case trends
5. **Regional Clusters**: Grouping countries by pandemic characteristics
6. **Lag/Lead Analysis**: Do early signals predict surges?

## 🚀 Quick Start

### Prerequisites

- Python 3.12+ (specified in `.python-version`)
- `uv` package manager (for dependency management)

### Installation & Setup

```bash
# 1. Clone or navigate to project directory
cd data_visualisation_proj_klu

# 2. Install uv (if not already installed)
py -m pip install uv

# 3. Install project dependencies
py -m uv sync

# Optional: Install prophet for forecasting (may fail on some systems)
py -m uv sync --extra forecast
```

### Running the Analysis

#### Step 1: Schema Profiling (EDA)

Open and run the exploratory data analysis notebook:

```bash
# Activate the virtual environment
.venv\Scripts\activate

# Start Jupyter
jupyter notebook notebooks/01_eda.ipynb
```

Or use VS Code's Jupyter extension to run the notebook.

**What it does**:
- Loads and inspects `COVID_Monthly_AllCols.xlsx`
- Profiles data types, missing values, date ranges
- Detects data grain (daily vs monthly)
- Creates data dictionary
- Outputs: `reports/data_dictionary.csv`

#### Step 2: Data Preparation

Run the data preparation script to clean and engineer features:

```bash
python src/prepare_data.py
```

**What it does**:
- Standardizes column names
- Calculates CFR, rolling averages, lag features
- Detects peaks in cases and deaths
- Identifies vaccination milestones
- Classifies countries by policy timing
- Performs k-means clustering
- Outputs:
  - `data/processed/cleaned_covid.csv` (tidy format)
  - `data/processed/tableau_facts.csv` (all features)

**Expected runtime**: 30-120 seconds depending on data size

#### Step 3: Analysis & Visualizations

Open and run the analysis notebook:

```bash
jupyter notebook notebooks/02_analysis.ipynb
```

**What it does**:
- Generates visualizations for all research questions
- Creates interactive Plotly charts (HTML)
- Performs correlation and statistical analyses
- Outputs: `figures/*.html` (interactive visualizations)

## 📁 Project Structure

```
data_visualisation_proj_klu/
├── data/
│   ├── raw/                    # Placeholder for raw data
│   └── processed/             # Generated processed datasets
│       ├── cleaned_covid.csv      # Tidy format for analysis
│       └── tableau_facts.csv      # Complete features for Tableau
├── src/
│   ├── prepare_data.py        # Main data preparation script
│   └── helpers.py             # Utility functions
├── notebooks/
│   ├── 01_eda.ipynb          # Exploratory data analysis
│   └── 02_analysis.ipynb     # Visualizations & findings
├── figures/                   # Generated visualizations (HTML/PNG)
├── docs/
│   ├── star_schema.md        # Data model documentation
│   └── methods.md            # Statistical methods & formulas
├── reports/
│   ├── summary.md            # Executive summary template
│   └── data_dictionary.csv   # Generated column definitions
├── env/                      # Requirements placeholder
├── COVID 19 compact.xlsx      # Source data file
├── pyproject.toml            # Python dependencies (uv)
├── .python-version           # Python version (3.12)
├── .gitignore               # Git ignore rules
└── README.md                # This file
```

## 📊 Output Files

### Processed Data

1. **`data/processed/cleaned_covid.csv`**
   - Tidy format: one row per country-date
   - Core metrics: cases, deaths, CFR, vaccination, stringency
   - ~20 columns of key indicators

2. **`data/processed/tableau_facts.csv`**
   - Complete feature set including:
   - Engineered features (lags, rolling averages, peaks)
   - Cluster assignments
   - Vaccination milestones
   - Policy classifications
   - Ready for Tableau import

### Visualizations

Generated in `figures/` directory:

- `trends_new_cases_top6.html` - Time series of cases
- `trends_new_deaths_top6.html` - Time series of deaths
- `peak_timing_cases.html` - Peak date comparison
- `capacity_beds_vs_cfr.html` - Hospital capacity analysis
- `vaccination_impact_[country].html` - Vaccination effectiveness
- `vaccination_lag_correlation.html` - Lag analysis
- `stringency_cases_[country].html` - Policy stringency overlay
- `stringency_comparison_cases.html` - Early vs delayed policies
- `clustering_countries.html` - K-means clustering
- `correlation_heatmap.html` - Metric correlations
- `lag_cases_deaths.html` - Lead-lag analysis

## 📖 Documentation

### Key Documents

- **`docs/star_schema.md`**: Data model, grain definition, table schemas
- **`docs/methods.md`**: Statistical formulas, algorithms, implementation details
- **`reports/summary.md`**: Executive summary template with findings
- **`reports/data_dictionary.csv`**: Column definitions and metadata

### Methodologies

- **CFR Calculation**: `total_deaths / total_cases` with null handling
- **Peak Detection**: scipy.signal.find_peaks with prominence filtering
- **Lag Features**: Shifted values for temporal analysis (1-3 periods)
- **Rolling Averages**: 7/14-day (daily) or 3-month (monthly) windows
- **Clustering**: K-means (k=4) on standardized outcome features
- **Stringency Classification**: Percentile-based (33rd/67th) on early periods

See `docs/methods.md` for complete formulas and implementations.

## 🔧 Using with Tableau

### Import Data

1. Open Tableau Desktop
2. Connect to Text File
3. Navigate to `data/processed/tableau_facts.csv`
4. Tableau will auto-detect data types

### Recommended Calculated Fields

```tableau
# CFR as percentage
CFR % = [cfr] * 100

# Deaths per 100k population
Deaths per 100k = [total_deaths] / ([population] / 100000)

# Days since first case
Days Since Start = DATEDIFF('day', {FIXED: MIN([date])}, [date])

# Moving average (if not pre-computed)
7-Day Avg Cases = WINDOW_AVG(SUM([new_cases]), -6, 0)
```

### Suggested Visualizations

1. **Geo Map**: Cases/deaths by location with color scale
2. **Time Series**: Dual-axis for cases and stringency
3. **Scatter Plot**: Hospital beds vs CFR with trend line
4. **Heat Map**: Date × Location with cases intensity
5. **Dashboard**: Combine multiple views with filters

## 🔬 Research Findings

After running the analysis, key findings will be documented in `reports/summary.md`. The template includes sections for:

- Epidemic trends and peak timing
- Healthcare capacity correlations
- Vaccination impact and lag effects
- Policy intervention effectiveness
- Clustering patterns
- Data limitations and assumptions

## ⚙️ Configuration

### Python Dependencies

Managed via `pyproject.toml` with `uv`:

**Core dependencies**:
- pandas, numpy: Data manipulation
- matplotlib, plotly, seaborn: Visualization
- scikit-learn: Machine learning (clustering)
- statsmodels: Statistical analysis
- scipy: Signal processing (peak detection)
- openpyxl: Excel file reading
- pycountry, pyjanitor: Data cleaning utilities

**Optional dependencies**:
- prophet: Time series forecasting (may fail on some systems)

### Python Version

Project requires Python 3.12+ as specified in `.python-version`.

## 🐛 Troubleshooting

### Common Issues

**1. `uv` not found**
```bash
py -m pip install uv
```

**2. Excel file not found**
- Ensure `COVID_Monthly_AllCols.xlsx` is in project root
- Check file permissions

**3. Dependencies fail to install**
```bash
# Try without optional dependencies
py -m uv sync
# Then manually install problematic packages
py -m pip install <package>
```

**4. Jupyter kernel not found**
```bash
# Install ipykernel
py -m pip install ipykernel
# Register kernel
py -m ipykernel install --user --name=data_viz
```

**5. Memory errors with large datasets**
- Process data in chunks
- Increase available RAM
- Use data subsets for testing

### Getting Help

- Check `docs/methods.md` for implementation details
- Review error messages in `src/prepare_data.py` output
- Ensure all required columns exist in source data
- Verify data format matches expectations (dates, numeric values)

## 📝 Data Requirements

### Expected Columns (flexibility built-in)

The pipeline attempts to find these columns (case-insensitive, flexible naming):

**Required**:
- Date column (e.g., 'date', 'Date')
- Location/Country (e.g., 'location', 'country')
- New cases (e.g., 'new_cases', 'new cases')
- New deaths (e.g., 'new_deaths', 'new deaths')
- Total cases (e.g., 'total_cases')
- Total deaths (e.g., 'total_deaths')

**Optional** (skips related analysis if missing):
- Region/Continent
- Population
- Hospital beds per 1000
- Health expenditure % GDP
- Vaccination percentages
- Stringency index
- Test positivity rate

### Data Grain

The pipeline auto-detects:
- **Monthly**: ~28-31 days between observations
- **Daily**: 1-2 days between observations
- **Weekly**: 6-8 days between observations

Rolling windows and lag periods adjust automatically based on detected grain.

## 🎯 Best Practices

### Workflow

1. **Always start with EDA notebook** (`01_eda.ipynb`) to understand your data
2. **Run data preparation** (`src/prepare_data.py`) before analysis
3. **Review outputs** in `data/processed/` before visualization
4. **Check data dictionary** (`reports/data_dictionary.csv`) for column meanings
5. **Update summary** (`reports/summary.md`) with your findings

### Code Quality

- All functions include docstrings
- Type hints provided for clarity
- Error handling for missing data
- Graceful degradation if columns absent
- Reproducible with fixed random seeds

### Version Control

Recommended `.gitignore` already includes:
- Virtual environments (`.venv/`, `env/`)
- Python cache (`__pycache__/`, `*.pyc`)
- Jupyter checkpoints (`.ipynb_checkpoints/`)
- Data files (optional: `data/raw/*`)

## 📚 References

### Data Sources

- COVID-19 data: `COVID_Monthly_AllCols.xlsx` (source to be cited by user)
- Stringency Index: Oxford COVID-19 Government Response Tracker (OxCGRT)

### Statistical Methods

- Peak detection: scipy.signal.find_peaks
- Clustering: scikit-learn K-means
- Correlation: Pearson's r (scipy.stats)

### Software

- Python: Van Rossum, G. (1995)
- pandas: McKinney, W. (2010)
- plotly: Plotly Technologies Inc.
- scikit-learn: Pedregosa et al. (2011)

## 🤝 Contributing

This is an academic project. For improvements:

1. Document changes in methods.md if modifying algorithms
2. Update data dictionary if adding columns
3. Maintain reproducibility with fixed seeds
4. Add tests for new utility functions

## 📄 License

[Specify your license]

## 👤 Authors

[Your name/team]  
[Institution]  
[Date]

---

## 🔗 Related Resources

- [Tableau Public](https://public.tableau.com/) - For dashboard publishing
- [Our World in Data](https://ourworldindata.org/coronavirus) - COVID-19 data source
- [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) - Reference guide

---

**Last Updated**: 2025-01-13
