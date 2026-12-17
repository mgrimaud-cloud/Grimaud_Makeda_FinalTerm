# Cancer Data Analysis

Project Description: This project analyzes gene expression data from five cancer types: BRCA, COAD, KIRC, LUAD, and PRAD. It uses exploratory data analysis, principal component analysis (PCA), gene expression categorization, and k-nearest neighbors (kNN) classification.

Required Software Packages:
- R
- RStudio
- Pandoc (included with RStudio)
- ggplot2
- class
- caret
- patchwork
- rmarkdown
- knitr

**note - Please run the command below in the RStudio console to install the required packages:

install.packages(c("ggplot2", "class", "caret", "patchwork", "rmarkdown", "knitr"))


Data Requirements:
The project requires two files:
- `data.csv`: Gene expression data.
- `labels.csv`: Cancer type labels for each sample.

Place both files inside the `data/` folder. The large `data.csv` file is required to run the analysis locally but is not included in here GitHub.

How to Run the Analysis
1. Download or obtain the required `data.csv` dataset and place it in the `data/` folder alongside `labels.csv`.
2. Open `Cancer_Final_Project.Rproj` in RStudio.
3. Open `analysis.Rmd`.
4. Click the Knit button to generate the HTML report.

Expected Outputs
The analysis generates:
- `analysis.html`: Final HTML report.
- CSV files containing sample counts, expression categories, high-expression samples, kNN accuracy metrics, and confusion matrices.
- PDF figures showing gene expression patterns, PCA results, and kNN classification comparisons.
- `results/sessionInfo.txt`: R session and package information.

Acknowledgements: ChatGPT was used throughout this project to help troubleshoot R code and interpret error messages. Additionally, lecture materials, past assignments, and Software Carpentry R for Reproducible Scientific Analysis (R for Reproducible Scientific Analysis) were used as resources to work through challenges. Examples from Machine Learning with R (Chapter 7 - KNN) on Git Hub were used as a reference while completing through Part 4. All code was written by me.
