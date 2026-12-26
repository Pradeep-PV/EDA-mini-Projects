# Python Data Analysis Mini Projects

[![Python](https://img.shields.io/badge/Python-3-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange.svg)](https://jupyter.org/)
[![NumPy](https://img.shields.io/badge/NumPy-arrays-013243.svg)](https://numpy.org/)
[![Pandas](https://img.shields.io/badge/Pandas-data%20analysis-150458.svg)](https://pandas.pydata.org/)

This repository contains small, hands-on projects developed while learning Python and data analysis. The notebooks explore housing, Netflix, performance, and sales data. Each project focuses on practising core concepts rather than providing a production-ready application.

## Projects

| Notebook | Overview | Data and scope |
| --- | --- | --- |
| [Housing Data Analysis](./Housing%20Data%20Analysis.ipynb) | Cleans and explores Bengaluru housing data, engineers features, handles location categories, and filters several types of outliers. | Uses the included [`Bengaluru_House_Data.csv`](./Bengaluru_House_Data.csv) dataset. |
| [Netflix Data Analysis](./Netflix%20Data%20Analysis.ipynb) | Cleans and explores Netflix titles, including trends over time, genres, and countries. | Uses the Netflix titles dataset. |
| [Performance Analysis](./Performance%20Analysis.ipynb) | Explores student performance data. | Uses the student performance dataset. |
| [Sales Analysis](./Sales%20Analysis.ipynb) | Explores sales data. | Uses the Superstore dataset. |

## Getting started

You will need Python 3 and Jupyter Notebook (or an editor that supports `.ipynb` files, such as Visual Studio Code).

1. Clone the repository and move into its directory:

   ```bash
   git clone https://github.com/Pradeep-PV/EDA-mini-Projects.git
   cd EDA-mini-Projects
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   On Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the libraries used by the notebooks:

   ```bash
   python -m pip install numpy pandas matplotlib jupyter
   ```

4. Start Jupyter from the repository directory and open a notebook:

   ```bash
   jupyter notebook
   ```

The notebooks use the datasets included in the repository. Run them from the repository directory so relative file paths resolve.

## Repository structure

The repository contains the notebooks, their CSV datasets, and this README.
