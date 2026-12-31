# Computational and Statistical Tools II

Welcome! This is the repository where you will find all lecture notebooks,
datasets, and assignments for the second semester of our Applied Economics
course. It is also where you will submit your assignments via Git branches and
automated GitHub Actions checks.

## Syllabus

1. Predictive Modeling & Cross-Validation (`sklearn`)
2. Causal Inference in Experimental Settings (A/B Testing)
3. Matching (Propensity Score Matching)
4. Instrumental Variables (2SLS)
5. Regression Discontinuity Design (RDD)
6. Difference-in-Differences (Panel Data, Fixed Effects & Event Studies)

## About This Repo

This repository is structured to resemble a typical industry-grade data science
project. Assignments are graded automatically through GitHub Actions CI, so
your code must run cleanly and meet style checks (`flake8`) to pass builds.

## Why This Workflow?

In this class, you submit your work by branching off `develop`, pushing your
changes, and passing automated checks. The goal is to build habits used by
modern data science and engineering teams.

By the end of this course, you will be able to:
- Write clean, consistent, and reproducible econometric and ML code;
- Work confidently with Git branches and pull/push workflows; and
- Verify your work against automated test and lint builds.

## Structure of This Repo

```text
.
├── .github                  # GitHub Actions autograder configuration (ignore this)
├── assignments              # Course assignments (published throughout the semester)
├── lectures                 # Self-contained lecture notebooks
│   ├── 01-predictive-modeling.ipynb
│   ├── 02-ab-testing.ipynb
│   ├── 03-matching.ipynb
│   ├── 04-ivs.ipynb
│   ├── 05-rdd.ipynb
│   ├── 06-did.ipynb
│   └── data                 # Local raw CSV datasets used in lectures
├── .flake8                  # Linting configuration (ignore this)
├── .gitignore               # Files ignored by git (ignore this)
├── environment.yml          # Use this to create your conda environment
├── grader-requirements.txt  # CI autograder dependencies (ignore this)
├── LICENSE
└── README.md                # Intro to this repo
```

## Virtual Environment

To guarantee that your code produces the exact same results locally as it does
on the autograder, everyone must use the same Python and package versions. This
semester builds directly on your Semester 1 `comp` environment (Python 3.13.15)
with a few additional econometrics and linting libraries (`linearmodels`,
`differences`, and `flake8`).

Follow these steps to update your environment:

1. Open [VS Code](https://code.visualstudio.com/).

2. Open a terminal (`Terminal > New Terminal`).
   - Select **Git Bash** (Windows) or **bash / zsh** (macOS).
   - **Avoid using PowerShell or Command Prompt.**

3. Confirm `conda` is installed by running `conda --version`.
   - If you get `command not found`, install [Miniconda](https://docs.anaconda.com/miniconda/)
     and restart VS Code.

4. Navigate to your cloned repository:
   ```bash
   cd Documents/comp-2627-s2
   ```

5. Remove last semester's `comp` environment so you start from a clean slate:
   ```bash
   conda env remove --name=comp
   ```
   *(If it reports `EnvironmentLocationNotFound`, that is fine—it simply means
   you are starting fresh.)*

6. Create the updated environment from `environment.yml`:
   ```bash
   conda env create -f environment.yml
   ```
   Let it finish completely until your terminal prompt returns.

7. Select the kernel for Jupyter notebooks:
   - Open any `.ipynb` file under `lectures/`.
   - In the top-right corner, click **Select Kernel > Python Environments** and
     choose `comp (Python 3.13.15)`.
   - VS Code will automatically install `ipykernel` if prompted on first run.

Whenever you run Python scripts (`.py`) from the terminal, activate the
environment first:
```bash
conda activate comp
```

## Contributing (Submitting Your Homework)

1. Clone this repository locally (if you have not done so already).
2. Switch to `develop` and pull the latest updates:
   ```bash
   git checkout develop
   git pull origin develop
   ```
3. Create a branch named `assignment-XX/{student-id}`:
   ```bash
   git checkout -b assignment-01/659402
   ```
4. Place your solution file inside the corresponding assignment's `code/`
   directory (e.g., `assignments/assignment-01/code/`), following that
   assignment's `instructions.md`.
5. Check code formatting with `flake8`, then add, commit, and push your branch:
   ```bash
   git add .
   git commit -m "Submit assignment 01"
   git push -u origin assignment-01/659402
   ```
6. Pushing a properly named branch automatically triggers GitHub Actions to
   grade your submission.

## Resources

- [Mostly Harmless Econometrics](https://www.mostlyharmlesseconometrics.com/) — Angrist & Pischke
- [An Introduction to Statistical Learning](https://www.statlearning.com/) — James, Witten, Hastie & Tibshirani
- [Causal Inference: The Mixtape](https://mixtape.scunning.com/) — Scott Cunningham
- [The Effect](https://theeffectbook.net/) — Nick Huntington-Klein
