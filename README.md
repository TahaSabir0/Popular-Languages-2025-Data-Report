# Popular Languages 2025: Stack Overflow Survey Report

A data analysis of the [2025 Stack Overflow Developer Survey](https://survey.stackoverflow.co/2025/) that asks which programming languages are most in demand for two career paths: **data science** and **software engineering**.

For each path, the analysis compares the languages respondents *want to work with* against the languages they *currently use*. A language that many people want to learn but fewer currently use counts as rising demand. The notebook plots the top five and bottom five languages by that gap for each path.

## Files

- `finalProject.ipynb`: the full analysis (thesis, data, analysis, visualizations)
- `survey_small.csv`: a sample of the survey responses
- `ai_sentiment_by_*.png`: charts of developer sentiment toward AI by age, education and income
- `2025 Developer Survey Tool.pdf`: survey reference

## Run it

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook finalProject.ipynb
```

Point `file_path` in the first code cell at the full `survey_results_public.csv`, which you can download from the survey site.

Built with Python, pandas and matplotlib as a final project for a data science course at Gettysburg College (Fall 2025).
