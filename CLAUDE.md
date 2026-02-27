# CLAUDE.md — AI Assistant Guide for Tau_Legion

## Project Overview

**Tau_Legion** is an educational machine learning portfolio project built around AWS SageMaker and related AWS ML services. It was developed as coursework for the Udemy course *"AWS Machine Learning: A Complete Guide with Python"* by Chandra Lingam, by developer Jeremy Wood.

The project covers five major ML domains, each in its own top-level directory, with Jupyter notebooks as the primary code format.

---

## Repository Structure

```
Tau_Legion/
├── CLAUDE.md                        # This file
├── README.md                        # Project overview and course info
├── _config.yml                      # Jekyll (GitHub Pages) theme config
├── .gitignore                       # Standard Python patterns
│
├── xgboost/                         # Supervised learning examples
│   ├── BikeSharingRegression/       # Regression: bike rental demand forecasting
│   ├── DiabetesClassification/      # Binary classification: diabetes prediction
│   ├── IrisClassification/          # Multi-class classification: iris species
│   ├── Linear_QuadraticRegression/  # Regression: linear/quadratic demos
│   └── DataFormats/                 # SageMaker data format examples
│
├── DeepAR/                          # Time series forecasting (neural networks)
│   ├── BikeRental/                  # Bike demand with LSTM/DeepAR
│   └── MissingValues/               # Time series with missing data handling
│
├── fm/                              # Factorization Machines (recommender systems)
│   └── ml-latest-small/             # MovieLens dataset
│
├── Comprehend/                      # AWS Comprehend NLP sentiment analysis
│   └── (Twitter sentiment notebooks)
│
└── DataLake/                        # AWS Data Lake (S3 + Glue + Athena + Lambda)
    └── (Amazon product review pipeline)
```

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3 (3.6.x typical) |
| Primary ML Framework | AWS SageMaker |
| Gradient Boosting | XGBoost 0.90 |
| Time Series | DeepAR (SageMaker built-in) |
| Recommender Systems | Factorization Machines (SageMaker built-in) |
| NLP / Sentiment | AWS Comprehend |
| Data Pipeline | AWS Glue, Athena, Lambda, Kinesis |
| Storage | AWS S3 |
| Core Libraries | numpy, pandas, matplotlib, scikit-learn, boto3, sagemaker |
| Development Environment | Jupyter Notebooks (SageMaker notebook instances) |

---

## Module Descriptions

### `xgboost/`
Contains supervised learning projects using both local and cloud-based XGBoost:
- **BikeSharingRegression** — Predicts bike rental demand (regression). Uses RMSE and RMSLE as evaluation metrics. Dataset from Kaggle bike sharing competition.
- **DiabetesClassification** — Binary classification (diabetes yes/no). Dataset from UCI repository.
- **IrisClassification** — Multi-class classification (iris species). Dataset from UCI repository.
- **Linear_QuadraticRegression** — Demonstrates linear and quadratic regression with XGBoost.
- **DataFormats** — Shows how to work with CSV, SVM, and RecordIO data formats for SageMaker.

Each project typically has:
1. A **Data Preparation** notebook → outputs processed CSV/SVM files
2. A **Local Training** notebook → trains and evaluates locally
3. A **Cloud Training Template** → adapts code for SageMaker hosted training

### `DeepAR/`
Time series forecasting using SageMaker's DeepAR algorithm:
- **BikeRental** — Forecasts bike demand using LSTM-style deep learning.
- **MissingValues** — Demonstrates handling of missing values in time series data.

Data is typically in JSON format as required by the DeepAR algorithm.

### `fm/`
Recommender system using SageMaker's Factorization Machines:
- Uses the **MovieLens** dataset (`ml-latest-small/`)
- Data is converted to **RecordIO Protobuf** format for SageMaker training

### `Comprehend/`
Sentiment analysis using AWS Comprehend (managed NLP service):
- Twitter dataset sentiment analysis notebooks
- No model training required — delegates to AWS API

### `DataLake/`
Full serverless data pipeline demonstrating:
- **S3** for raw data storage (Amazon product reviews)
- **AWS Glue** for ETL crawling and cataloging
- **Amazon Athena** for SQL querying
- **AWS Lambda** (`product_review_sentiment.py`) for real-time sentiment tagging
- **Amazon Kinesis** for streaming event data

---

## Notebook Workflow Pattern

Most projects follow this sequence:

```
1. Data Prep Notebook
   - Load raw CSV/dataset
   - Explore and clean data
   - Feature engineering
   - Export: *Train.csv, *Validation.csv, *Test.csv

2. Local Training Notebook
   - Load processed CSVs
   - Train model locally (xgboost, sklearn)
   - Evaluate metrics (RMSE, accuracy, etc.)
   - Visualize results

3. Cloud Training Notebook (optional)
   - Upload data to S3
   - Configure SageMaker Estimator
   - Launch training job
   - Deploy endpoint and run predictions
```

---

## Data Conventions

### File Naming
- Training data: `*Train.csv` or `*_train.csv`
- Validation data: `*Validation.csv` or `*_validation.csv`
- Test data: `*Test.csv` or `*_test.csv`
- Column name files: `*_column_list*.txt` (for headerless CSVs)
- Versioned iterations: `v1`, `v2` suffixes

### Data Formats by Algorithm
| Format | Used For |
|--------|---------|
| CSV | XGBoost local training, general data |
| SVM/LibSVM | SageMaker linear models |
| RecordIO Protobuf | Factorization Machines (SageMaker) |
| JSON Lines | DeepAR time series |
| GZipped CSV | Large datasets for S3 upload |

### Common Transformations
- **Log transform** counts: `np.log1p(y)` for training, `np.expm1(pred)` for inference
- **Clipping negative predictions**: custom `adjust_count()` function pattern
- **Headerless CSVs**: target variable is always the first column (SageMaker convention)

---

## Key Code Patterns

### SageMaker Estimator Setup
```python
import sagemaker
from sagemaker import get_execution_role

role = get_execution_role()
sess = sagemaker.Session()
bucket = sess.default_bucket()

container = sagemaker.image_uris.retrieve('xgboost', boto3.Session().region_name, '1.0-1')

estimator = sagemaker.estimator.Estimator(
    container,
    role,
    instance_count=1,
    instance_type='ml.m4.xlarge',
    output_path=f's3://{bucket}/output',
    sagemaker_session=sess
)
```

### S3 Data Upload
```python
import boto3
s3 = boto3.client('s3')
s3.upload_file('local_file.csv', bucket, 'prefix/remote_file.csv')
```

### Lambda Sentiment Handler (DataLake)
The Lambda function in `DataLake/product_review_sentiment.py` follows this pattern:
1. Decode base64-encoded Kinesis record payload
2. Parse JSON
3. Call `boto3` Comprehend client for sentiment detection
4. Append sentiment field to record
5. Return base64-encoded output

---

## Development Environment

### Running Notebooks
These notebooks are designed for **AWS SageMaker notebook instances**, not local Jupyter installations. To run locally you would need:
- Python 3.6+
- All packages installed (`pip install xgboost sagemaker boto3 numpy pandas matplotlib scikit-learn`)
- AWS credentials configured (`~/.aws/credentials` or environment variables)
- An S3 bucket for cloud training examples

### Conda Kernels Used
- `conda_python3` — Standard Python 3 kernel
- `conda_amazonei_tensorflow_p36` — TensorFlow variant for some DeepAR notebooks

### No Build System
There is no `Makefile`, `requirements.txt`, `setup.py`, or `pyproject.toml`. Dependencies are managed within each notebook's environment (SageMaker handles this automatically).

---

## Testing and Evaluation

There is no automated test suite. Validation is performed inline within notebooks:

- **Regression**: RMSE, RMSLE, residual plots
- **Classification**: Accuracy, confusion matrix, precision/recall
- **Time Series**: Visual comparison of predicted vs actual demand curves
- **Recommender**: Prediction output spot-checks

When modifying notebooks, verify correctness by re-running affected cells and checking evaluation metric output.

---

## CI/CD and Version Control

- **No CI/CD pipelines** (no GitHub Actions, no `.github/workflows/`)
- **Git history**: ~40+ commits from 2020 development period
- **Remote**: GitHub repository (`jeremywood-ai/Tau_Legion`)
- **Branches**: `master` (main), feature branches prefixed with `claude/`

---

## AI Assistant Guidelines

When working in this repository:

1. **Notebook-first**: The primary deliverable is Jupyter `.ipynb` files. Prefer editing notebooks over adding standalone Python scripts.

2. **Preserve data files**: CSV, JSON, and other dataset files under version control are inputs to the notebooks — do not modify or delete them without understanding their provenance.

3. **SageMaker context**: Many cells reference `get_execution_role()`, S3 bucket variables, and SageMaker SDK calls that only work inside AWS. When adding cloud code, follow the existing SageMaker estimator and session patterns.

4. **No requirements.txt**: Do not create a top-level `requirements.txt` unless the user explicitly requests one. Environment management is delegated to SageMaker.

5. **Log transforms**: In regression notebooks that predict count data, always apply `np.log1p()` to targets before training and `np.expm1()` to predictions after inference.

6. **Data format conventions**: Match the existing naming patterns (`*Train.csv`, `*Validation.csv`) when adding new datasets. Keep target variable as the first column in headerless CSV files for SageMaker compatibility.

7. **Module isolation**: Each subdirectory (xgboost, DeepAR, fm, Comprehend, DataLake) is self-contained. Avoid creating shared utilities across modules unless refactoring is explicitly requested.

8. **Commit style**: The project uses short, descriptive commit messages (e.g., `"Glue Crawler Lab with Athena"`, `"Adding DeepAR, fm, Comprehend working files"`). Follow this style.

9. **Jekyll/GitHub Pages**: The `_config.yml` enables GitHub Pages with the `dinky` theme. Do not modify it unless updating the site configuration intentionally.

10. **Educational context**: This is a learning portfolio. Prefer clarity and explanation over optimization when adding code or comments.
