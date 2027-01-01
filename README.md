# Degree Requirements Checker

An academic prototype that explores how rules and student course records can be used to check degree completion requirements.

## What the notebooks cover

* Reading course records and prerequisite definitions from CSV files
* Checking prerequisite chains
* Calculating completed credit hours against a configured threshold
* Visualizing course and semester credit totals with Matplotlib and Seaborn
* Displaying results through a basic Tkinter interface

## Repository contents

The two notebooks ([1.ipynb](1.ipynb) and [2.ipynb](2.ipynb)) contain variations of the checker. The repository also includes example CSV files and a project report.

## Setup notes

Use Jupyter with Python, pandas, Matplotlib and Seaborn. Tkinter may require a separate system package. The notebooks currently refer to absolute paths from the original development machine. Update the CSV paths to point to your local files before running them.

The rules in this academic prototype are hardcoded examples. It is not an official HEC verification service and should not be used to determine real degree eligibility. Use synthetic course records when experimenting.

## Source

This is a fork of [CallMeFahad/HEC_degree_verification](https://github.com/CallMeFahad/HEC_degree_verification). It is retained as a reference and does not represent an independently authored project.
