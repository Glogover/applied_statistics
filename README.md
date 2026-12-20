# Assessment Submission for Applied Statistics

This repository contains my submission for the module **Applied Statistics**.
The project is written in a single Jupyter Notebook, in Python.
Everything needed to run the notebook is included in this repository. The only external resource is the Iris dataset, which the notebook downloads automatically from the [seaborn-data](https://github.com/mwaskom/seaborn-data) repository on GitHub (an internet connection is required).

## Quick Look

- You can click on [problems.ipynb](problems.ipynb) in this repository and GitHub will display it in a static format.
- You can view and run the notebook in [Google Colab](https://colab.research.google.com/).
- You can view the notebook using [nbviewer](https://nbviewer.org/) also.

## Running the Notebook

In order to run `problems.ipynb` you can follow these steps:

1. Clone the repository using [git](https://git-scm.com/):

   ```bash
   git clone https://github.com/Glogover/applied_statistics.git
   cd applied_statistics
   ```

2. Ensure you have [Python](https://www.python.org/) installed (the notebook was developed with Python 3.13). An easy way to get Python is to use [uv](https://docs.astral.sh/uv/) or [Anaconda](https://www.anaconda.com/download).
3. Install the required packages (see [Dependencies](#dependencies)):

   ```bash
   pip install -r requirements.txt
   ```

   Anaconda already includes all of them.
4. Start Jupyter from the repository folder:

   ```bash
   jupyter notebook problems.ipynb
   ```

   or open the file in [VS Code](https://code.visualstudio.com/) with the Jupyter extension.
5. Run all cells from top to bottom (*Run All*). The Iris dataset is loaded from the internet in the first data cell, so make sure you are online.

## Dependencies

The notebook depends on the following packages:

- [numpy](https://numpy.org/install/) – numerical operations and the line of best fit (`np.polyfit`),
- [pandas](https://pandas.pydata.org/docs/getting_started/install.html) – loading and summarising the dataset,
- [matplotlib](https://matplotlib.org/stable/install/index.html) – histograms, scatter plots and Q-Q plots,
- [seaborn](https://seaborn.pydata.org/installing.html) – box plots and strip plots,
- [scipy](https://scipy.org/install/) – `scipy.stats` for the normal distribution, Shapiro-Wilk, Pearson correlation, t-tests, ANOVA, Levene's test and Tukey's HSD,
- [scikit-learn](https://scikit-learn.org/stable/install.html) – `LinearRegression` to confirm R² of the fitted line,
- [Jupyter](https://jupyter.org/install) – to open and run the notebook.

## About the Notebook

The notebook focuses on four assessment problems based on the classic [Iris dataset](https://en.wikipedia.org/wiki/Iris_flower_data_set) (150 flowers, three species: setosa, versicolor and virginica):

1. **Problem 1 – Exploring petal length.** Histograms with fitted normal curves for all flowers and for each species, means and standard deviations, Q-Q plots and the Shapiro-Wilk test. Conclusion: the pooled data are bimodal and not normal, while each species on its own is reasonably well described by a normal distribution.
2. **Problem 2 – Correlation between petal length and petal width.** Pearson correlation overall (r ≈ 0.96) and within each species (r ≈ 0.32–0.79), scatter plots with least-squares lines and a check of R² with scikit-learn. The notebook explains why the overall correlation is much higher than within any single species.
3. **Problem 3 – Comparing species with t-tests.** Six independent-samples t-tests (three pairs × two variables) using Welch's t-test because the variances differ between species. All null hypotheses are rejected: setosa < versicolor < virginica for both variables.
4. **Problem 4 – Comparing species with one-way ANOVA.** F-statistic calculated with `scipy.stats.f_oneway` and checked by hand, Levene's test for equal variances, Tukey's HSD post-hoc test, a simulation of the family-wise type I error rate for multiple t-tests, and a discussion of why ANOVA is preferable when comparing more than two groups.

Each problem contains the code, plots, results tables and a written interpretation. A list of references is included at the end of the notebook.

## About the Author

I am a final year student on the [Higher Diploma in Science in Computing in Data Analytics](https://www.atu.ie/) at Atlantic Technological University (ATU), Galway.
