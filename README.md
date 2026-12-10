# Netflix Content Analytics

A data-driven exploration of Netflix's content library using Python, Pandas, NumPy, Matplotlib and Seaborn. Built as a hands-on revision project to get comfortable with data analysis and visualisation libraries using a real-world dataset.

## Dataset
[Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)

## Tools and Libraries
- Python, Pandas, NumPy, Matplotlib, Seaborn

## Analysis Covered
- [x] Dataset structure and missing value audit (counts and percentages)
- [x] Content added to Netflix per year
- [x] Top content-producing countries (overall and for TV Shows)
- [x] Rating distribution across the catalogue
- [x] Most common genres, and top genres for Movies vs TV Shows
- [x] Movies vs TV Shows trend over time
- [x] Movie duration analysis (average, longest, shortest, histogram, outliers)
- [x] Director and cast insights
- [x] Release year vs duration correlation
- [x] Monthly and weekday addition patterns (heatmap, pivot table)
- [x] Share of Movies vs TV Shows (pie chart)

## Visualisations Used
Bar and horizontal bar charts, line chart, histogram, pie chart, boxplot, scatter plot, heatmap, and side-by-side subplots.

## Key Findings
- US dominates with 3690 titles, India 1046, UK 806
- About 70% of the catalogue is Movies and 30% is TV Shows
- TV-MA is the most common rating
- International Movies and Dramas are the most represented genres
- Biggest content growth was 2016 to 2019, with a drop after 2019
- Average movie length is about 100 minutes, and the distribution is right-skewed
- Longest movie is Black Mirror: Bandersnatch (312 min)
- Rajiv Chilaka is the top director (19 titles), Anupam Kher the most frequent actor (43 titles)
- July is the busiest month overall, and July 2021 is the busiest single month
- Director is the least complete column (about 30% missing)
- Weak negative correlation (-0.21) between release year and movie duration

## What's Next
- Build and train a model on this data
- Deploy it
- Build a dashboard

## How to Run
Open on Kaggle and run cells in order.