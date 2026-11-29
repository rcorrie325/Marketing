# What Sells at the CWRU Bookstore

A marketing-research survey analysis of apparel at the Case Western Reserve University (CWRU) bookstore: who says they will buy bookstore clothing, what they want, what they will pay, and which promotions move them.

Group project for a CWRU marketing research course; Ravi led the data analysis (the cleaning, modeling and analysis notebooks in this repo).

## The question

The bookstore wants to sell more apparel. The survey was designed around its management decision problems (MDPs): which products and designs to stock, in-store vs. online, how to advertise, and how to price. The analysis asks:

1. What do students want, and how much do they spend?
2. Can we predict who is likely to buy bookstore clothing next semester?
3. Are there distinct customer segments?
4. Do men and women differ in ways that matter for merchandising?

## Data

- A Qualtrics survey of CWRU students: 51 responses, **49 after cleaning**. The 2 removed responses chose "Other" for CWRU affiliation and were screened out after the first question, so they answered nothing else.
- `BookstoreSurvey.csv`: the raw Qualtrics export. Personal metadata (IP address, location latitude/longitude, recipient name/email, external reference) has been removed from this file and from the repository history; the survey answers are unchanged.
- `Cleaned_BookstoreSurvey.csv`: the 49 cleaned responses, survey questions only (two header rows: question ID and question text).
- Sample: 28 men, 19 women, 2 non-binary; 47 undergraduates and 2 graduate students. This is a small convenience sample, so all results are directional.

## Notebooks

| Notebook | What it does |
|---|---|
| `Cleaning.ipynb` | Drops Qualtrics metadata and screened-out responses, fills skipped answers, writes the cleaned CSV, prints descriptive statistics and draws 6 charts (including a 4-panel gender breakdown). |
| `Modeling.ipynb` | Logistic regression for purchase intent (likely vs. unlikely next semester), evaluated with nested cross-validation, and K-means segmentation (k = 3, chosen by silhouette score). |
| `Analysis.ipynb` | Male vs. female comparisons: percentage tables, Welch's t-tests and 7 figures. |

## Methods

- **Cleaning**: Qualtrics metadata columns dropped; screened-out responses removed by condition (no answers after Q1); skipped follow-up questions filled with "No response".
- **Encoding**: Likert answers mapped to 1–4, spending brackets to 1–6, yes/no to 0/1.
- **Logistic regression**: target is "likely or very likely to buy next semester" (15 of 49). The regularization strength is tuned with an inner 5-fold CV, and accuracy is measured on outer folds the tuning never saw (5-fold × 20 repeats). A reduced 5-feature model does its feature selection inside a scikit-learn `Pipeline`, so selection is also redone within each training split. Both are compared with the majority-class baseline.
- **K-means**: five standardized inputs (purchase likelihood, online and in-person ad likelihood, max and typical spend); k = 2–7 compared by silhouette score.
- **Gender comparisons**: within-gender percentages and Welch's t-tests on the ordinal scores (non-binary respondents, n = 2, excluded from the tests).

## Key findings

- **Purchase intent is low.** Only 31% (15 of 49) say they are likely or very likely to buy bookstore clothing next semester, even though 76% have browsed the bookstore and 67% have bought from it before.
- **Seniors are the hardest sell.** None of the 11 seniors is likely to buy, against 40% of freshmen, 45% of sophomores and 35% of juniors.
- **Hoodies first.** Hoodies are the most wanted item (38 of 49 respondents), followed by T-shirts (21) and crewneck sweatshirts (20).
- **Price matters most, with a gender split.** 57% name price as their top purchase factor. 71% of men put price first, while women split between style (47%) and price (42%). (Descriptive; not tested for significance.)
- **Promotions that work are money-saving.** 73% say discounts/sales would be the most persuasive online ad, and 69% say free giveaways would get them to engage with an in-person promotion. Instagram reaches 90% of respondents.
- **Design**: medium logos (63%), some detail (69%), school colors (51%); women lean toward neutral colors (53%), men toward school colors (57%).
- **No significant gender differences** in purchase likelihood, ad responsiveness or spending (Welch's t-tests, all p > 0.19).
- **The purchase-intent model does not beat a simple baseline.** With honest nested cross-validation the full 9-feature model scores **0.663 ± 0.087** and the reduced 5-feature model **0.691 ± 0.095**, against a majority-class baseline of **0.694** (always predict "unlikely"). An earlier version reported 0.688 and 0.750, but it had dropped one real respondent and chose features and hyperparameters on the same folds it scored. The features kept most consistently (online-ad responsiveness, year in school, price as top factor) are useful hypotheses, not a targeting model.
- **Three segments** (silhouette 0.249): *Higher-Spend, Low-Intent* (24 students who spend the most on clothing but don't plan to buy here), *High-Intent, Ad-Responsive* (16) and *Low-Intent, Price-Sensitive* (9).

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace Cleaning.ipynb Modeling.ipynb Analysis.ipynb
```

Run `Cleaning.ipynb` first: it writes `Cleaned_BookstoreSurvey.csv`, which the other two notebooks read. Or open them in Jupyter (`jupyter lab`) and run top to bottom.
