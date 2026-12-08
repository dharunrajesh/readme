# Hi, I’m Dharun 👋

I like following data all the way through a project, from the first raw record to the question someone can answer with it. Here are a few places to start in my repos.

## Try it in the browser

**[Floorline Ledger](https://dharunrajesh.github.io/floorline-ledger/#underwriting)** · Open the Cobalt Business Park scenario and change the vacancy assumption. Watch how the change flows into net operating income and cap rate, then check the sensitivity table.

[Browse the repo](https://github.com/dharunrajesh/floorline-ledger) · [Read the calculation tests](https://github.com/dharunrajesh/floorline-ledger/blob/main/domain.test.js)

<details>
<summary>How the public demo handles edits</summary>

Each browser keeps a working copy. When someone saves a change, the app queues a submission to Supabase. If the delivery fails, the event can be retried. Supabase uses the submission ID to avoid duplicate rows.

[Browser storage and sync](https://github.com/dharunrajesh/floorline-ledger/blob/main/src/store.js) · [Submission SQL](https://github.com/dharunrajesh/floorline-ledger/blob/main/supabase/visitor-changes.sql)

</details>

## Go straight to the files

- **Python pipeline** · Follow the review data from collection through CSV export. [GetYourGuide crawler](https://github.com/dharunrajesh/getyourguide_review_crawler/blob/main/getyourguide_review_crawler.py)
- **NLP notebook** · See how five classifiers performed on held-out Amazon reviews. [Sentiment notebook](https://github.com/dharunrajesh/sentiment-analysis/blob/main/AMAZONsentimentanalysis.ipynb)
- **Power BI workbook** · Inspect the source CSV alongside the finished report. [EV data](https://github.com/dharunrajesh/vehicle-sales-dashboard-by-power-bi/blob/main/EV-Dashboard-Data.csv) · [Vehicle sales workbook](https://github.com/dharunrajesh/vehicle-sales-dashboard-by-power-bi/blob/main/Vehicle%20sales%20dashboard.pbix)
- **Python notebook** · Explore activity data from a fitness watch. [Fitness activity analysis](https://github.com/dharunrajesh/fitness-watch-analysis-using-python/blob/main/fitness_watch.ipynb)

---

[All repositories](https://github.com/dharunrajesh?tab=repositories) · [Personal site](https://dharunrajesh.github.io/) · [LinkedIn](https://www.linkedin.com/in/dharun-rajesh-m-ba0810240)
