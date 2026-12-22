# Stack Overflow Developer Survey 2025: analysis

I used the 2025 Stack Overflow Developer Survey (about 49,000 responses) to answer five questions about developers: what languages they use, how much they earn, how pay grows with experience, whether remote work makes people happier, and how they feel about AI tools.

Everything is in one notebook, [`analysis.ipynb`](analysis.ipynb), written with pandas and matplotlib. Each section starts with the question and ends with a short result. The charts are at the end.

## Findings

### 1. Most used languages

JavaScript, HTML/CSS, SQL and Python are each used by more than half of the people who answered. Percentages add up to more than 100 because people could pick several languages.

![Top 10 most used programming languages](images/languages.png)

### 2. Salary by country

Median yearly salary, only for countries with at least 100 answers. The USA is first at about $150k, followed by Switzerland and Israel.

![Median yearly salary by country](images/salary_by_country.png)

### 3. Salary and experience

Pay grows fastest in the first ten years. Developers with 6-10 years of experience earn about three times as much as those with 0-2 years. After about 20 years the curve flattens out. The gap between the USA and the rest of the world is large at every stage.

![Median yearly salary by experience](images/salary_by_experience.png)

### 4. Work arrangement and job satisfaction

I counted anyone who rated their job satisfaction 7 or higher (out of 10) as satisfied. People who can choose where they work are the most satisfied (76%), and people who work fully in the office are the least satisfied (67%). The difference isn't huge, but it moves in the same direction across all five groups.

![Share of satisfied developers by work arrangement](images/remote_satisfaction.png)

### 5. Attitude towards AI by age

About 60% of developers view AI tools positively. Developers aged 25-54 are the most positive. The youngest group (18-24) has the most negative views, and people over 65 are the most likely to be neutral.

![Attitude towards AI tools by age](images/ai_by_age.png)

## A few notes on the method

- Salary is `ConvertedCompYearly`, which Stack Overflow already converted to USD. I dropped values under $1,000 and over $1,000,000, because the raw data includes obviously wrong entries (the maximum is $50 million).
- I used medians instead of means so a handful of very high salaries don't skew the results.
- Many questions were optional, so I dropped missing values separately for each question. Each result is based on everyone who answered that particular question, not only people who answered all of them.
- The survey isn't a random sample of all developers. It reflects people who use Stack Overflow and chose to take the survey.

## Running it yourself

The data is not included in this repo because `results.csv` is about 135 MB, which is over GitHub's file size limit.

1. Download the 2025 survey results from [survey.stackoverflow.co](https://survey.stackoverflow.co/).
2. Unzip it and put `results.csv` and `schema.csv` in the `data/` folder.
3. Install the dependencies and open the notebook:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter lab analysis.ipynb
```

I ran it with Python 3.14, pandas 3.1 and matplotlib 3.11.

## Project structure

```
├── analysis.ipynb     # the full analysis
├── data/              # survey files go here (not tracked by git)
├── images/            # charts used in this README
├── requirements.txt
└── README.md
```

## Data license

The survey data is published by Stack Overflow under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/).
