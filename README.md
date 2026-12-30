# TiffinTrail – Business Data Analytics Project

A multi-domain business analytics project that explores the performance of **TiffinTrail** using six related datasets: sales, customers, marketing, operations, human resources (HR), and finance. The project uses Python and pandas to inspect, clean, validate, and analyse business data, then communicates findings and potential business actions through a presentation.

> **Project status:** Analytical project / portfolio work. The supplied notebook and presentation contain figures that should be reconciled before being treated as final business results. See [Data quality and limitations](#data-quality-and-limitations).

## Project objectives

- Assess the quality and consistency of business datasets.
- Prepare datasets for analysis by addressing duplicates, formatting issues, inconsistent categories, dates, and numeric values.
- Explore sales and profitability patterns.
- Examine marketing-channel efficiency.
- Investigate customer churn patterns across customer segments and complaint levels.
- Review delivery performance and carrier on-time rates.
- Explore HR indicators, including salary patterns and employee attrition.
- Translate analytical observations into practical business recommendations.

## Datasets

The project contains six CSV datasets:

| Dataset | Business area | Example analysis |
|---|---|---|
| `sales.csv` | Sales | Orders, quantities, net sales, profit, product categories and order status |
| `customers.csv` | Customer analytics | Customer segments, purchase behaviour, complaints and churn |
| `marketing.csv` | Marketing | Campaign channels, spend, revenue and campaign performance |
| `operations.csv` | Operations | Orders, shipments, delivery status, carriers and on-time performance |
| `hr.csv` | Human resources | Department, job title, salary, overtime and attrition |
| `finance.csv` | Finance | Financial amounts, expenses, budgets and payment-related fields |

The source archive contains the six original CSV files. The supplied cleaned exports contain the six processed datasets and an `error_log.csv` file.

## Repository contents

A suggested GitHub repository layout is:

```text
TiffinTrail/
├── data/
│   ├── raw/                  # Original CSV datasets (if permitted to publish)
│   └── processed/            # Cleaned CSV datasets (if permitted to publish)
├── notebooks/
│   └── tiffintrail_analysis.ipynb
├── reports/
│   └── TiffinTrail_Analysis.pptx
├── README.md
└── requirements.txt
```

The uploaded project bundle includes:

- `TIFFIN - TEAM 12 .ipynb.ipynb` – data-cleaning and analysis notebook.
- `TiffinTrail_Analysis (1).pptx` – project presentation.
- `16_TiffinTrail-20261230T052202Z-1-001.zip` – archive of the original datasets.
- `cleaned_tiffin_trail_export.zip` and `TiffinTrail_clean.zip` – cleaned dataset exports. These contain substantially the same cleaned data, with slightly different file naming conventions.

You can rename the notebook and presentation to the cleaner names shown in the suggested layout when adding them to GitHub.

## Tools and technologies

- **Python** – programming language
- **pandas** – data loading, cleaning, transformation and aggregation
- **NumPy** – numerical operations and missing-value handling
- **Matplotlib** – charts and visualisations
- **Seaborn** – statistical visualisations
- **Jupyter Notebook / Google Colab** – interactive analysis environment

## Workflow

1. **Load the source data** – extract the source archive and load the six CSV files into pandas DataFrames.
2. **Profile data quality** – inspect dataset dimensions, duplicate rows, blank values and inconsistent entries.
3. **Clean text fields** – trim whitespace, normalise repeated spaces and standardise selected categorical values.
4. **Convert data types** – parse date fields and convert numeric fields, including values containing currency symbols or separators.
5. **Handle missing and suspicious values** – apply the notebook's documented matching and correction rules, and record issues for review.
6. **Flag outliers** – use an interquartile-range-based rule for selected fields and retain a review flag for potentially unusual records.
7. **Analyse business performance** – calculate and visualise selected sales, profit, marketing, delivery, customer and HR indicators.
8. **Export results** – save cleaned CSV files and an error log for further analysis.
9. **Communicate findings** – present observations and recommendations in the PowerPoint report.

## Running the notebook

### Option 1: Google Colab

1. Upload the notebook and the original dataset ZIP archive to Google Colab.
2. Update the `zip_path` variable in the first notebook cell to match the uploaded archive location.
3. Run the notebook cells in order.
4. Review the cleaning logs, validation outputs, charts and exported CSV files.

The supplied notebook uses Google Colab paths such as `/content/...` and imports `google.colab.files` in its export cells. It is therefore configured for Colab rather than being fully portable as-is.

### Option 2: Run locally

1. Clone or download this repository.
2. Create and activate a Python virtual environment.
3. Install the required packages (see below).
4. Update the notebook's input and output paths to local paths.
5. If running outside Colab, replace or remove the `google.colab.files` download calls in the export cells.
6. Open the notebook in Jupyter and execute the cells in order.

Example setup:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

## Key analytical areas

The notebook includes analysis of:

- Annual salary patterns by gender and job level.
- Delivered net sales and profit over time.
- Profit by product category.
- On-time delivery performance by carrier.
- Revenue per rupee spent by marketing channel.
- Customer churn percentage by segment.
- HR overtime and attrition patterns, and customer complaints and churn relationships in the exploratory analysis.

These are exploratory and descriptive analyses. Association between two variables does not, by itself, establish causation.

## Data quality and limitations

Please review these points before relying on the results or publishing them as business facts:

- The notebook and presentation contain figures that do not fully reconcile. In particular, sales totals and profit-margin figures reported in the presentation differ from calculations in the executed notebook. Recalculate the figures from the final processed data and update the presentation before treating either set as authoritative.
- The notebook's data-quality output indicates that some fields remain entirely missing, including `AgeGroupTarget` in marketing, `ShipDate` in operations, and `Currency` in sales and finance.
- Some categorical values appear in inconsistent or truncated forms. Standardise categories before comparing channels, carriers, products or customer segments; otherwise, one real category may be split across multiple labels.
- Outlier and `review_flag` records should be investigated. A flagged record is not automatically an error and should not be removed without a documented reason.
- The presentation includes customer-risk group and sales-forecast statements, but the supplied notebook does not document a corresponding trained predictive model, evaluation metrics or forecasting procedure. Treat those predictions as unverified until the methodology and reproducible model outputs are added.
- The results depend on the supplied data and cleaning assumptions. Document any changes to cleaning rules and rerun the full notebook after modifying the data.

## Recommended next steps

- Reconcile all presentation figures with reproducible notebook outputs.
- Complete category standardisation and missing-value review.
- Document the treatment of outliers and every imputation or correction rule.
- Add automated validation checks for row counts, key uniqueness, date ranges and numeric constraints.
- If predictive claims are required, build a reproducible model pipeline and report suitable evaluation metrics using a clearly defined validation strategy.
- Add a data dictionary describing each column, its meaning, units and allowed values.

## Reproducibility

For reproducible results, retain the original input files unchanged, record the Python and package versions, document the cleaning rules, and run the notebook from top to bottom. Keep raw and processed data in separate folders.

## Data and licensing

The dataset and project files are included for this project. Confirm that you have permission to publish the datasets and presentation before committing them to a public GitHub repository. If the data is not licensed for public distribution, exclude the CSV files and ZIP archives, add them to `.gitignore`, and provide instructions for obtaining authorised copies. Add a `LICENSE` file only after choosing a licence that you have the right to apply to the project materials.

## Contributors

**Team 12 – TiffinTrail Analysis**

Add the team members' names, roles and contribution details here before publishing, if appropriate.
