# Student Depression Project

Final project for the course **Introduction to Data Analysis**.
This project analyzes the **Student Depression Dataset** and examines academic, financial, lifestyle, and personal-background indicators associated with student depression.

## Team

Team 13: Guy, Alon, Iman, Jascala

## Research Question

What are the strongest indicators of depression among university students in this dataset?

Specifically, the project examines relationships between depression and variables such as academic pressure, financial stress, sleep duration, study satisfaction, work/study hours, dietary habits, and personal-background factors.

## Repository Contents

* `Final_Report_Team13.Rmd` — the main R Markdown file used to generate the final report.
* `README.md` — instructions for reproducing the analysis.
* `data/` — folder where the dataset should be placed locally. The dataset itself is not included in this repository.

## Data

The dataset is publicly available on Kaggle:

[Student Depression Dataset](https://www.kaggle.com/datasets/hopesb/student-depression-dataset)

## Main Variables

The main variables used in the analysis are:

- `Depression` — target variable indicating whether the student is classified as depressed.
- `Academic Pressure` — ordinal variable measuring academic pressure.
- `Financial Stress` — ordinal variable measuring financial stress.
- `Sleep Duration` — categorical variable describing sleep duration.
- `Dietary Habits` — categorical variable describing dietary habits.
- `Study Satisfaction` — ordinal variable measuring satisfaction with studies.
- `Work/Study Hours` — numeric variable describing daily work or study hours.
- `CGPA` — numeric academic performance variable.
- `Age`, `Gender`, and `Family History of Mental Illness` — personal-background variables.

## How to Reproduce the Analysis

1. Download the dataset from the shared data folder:

   [Google Drive Data Folder](https://drive.google.com/drive/folders/1vY36i0BEcHXSpG9RSFSpsQ1FxrMsUrNM?usp=drive_link)

   The original dataset is also available on Kaggle:

   [Student Depression Dataset](https://www.kaggle.com/datasets/hopesb/student-depression-dataset)

2. Create a folder named `data` inside the project folder.

3. Place the CSV file inside the `data` folder.

4. Make sure the file path is exactly:

   `data/Student Depression Dataset.csv`

5. Open `Final_Report_Team13.Rmd` in RStudio.

6. Install the required R packages if needed:

   ```r
   install.packages(c(
     "tidyverse",
     "randomForest",
     "caret",
     "knitr",
     "scales",
     "broom",
     "gridExtra",
     "ggplot2"
   ))
   ```

7. Run the file or click **Knit** in RStudio to generate the HTML report.

8. To create a PDF version, open the generated HTML file in a browser and use:

   `Ctrl + P` → `Save as PDF`

   When saving as PDF, make sure to disable **Headers and footers**.


## Notes on Reproducibility

The analysis uses a fixed random seed before splitting the data into training and test sets, so the results should be reproducible when the same dataset and package versions are used.

Any part that is not reproducible depends only on the user manually downloading the dataset from Kaggle and placing it in the correct local folder.
