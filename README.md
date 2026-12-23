# Customer spending classification in R

Can a retailer identify customers with high spending scores using customer profile data? This project fits logistic and probit regression models to 200 mall customer records. The goal is to identify as many high scorers as possible while accepting some extra promotional outreach.

[Explore the notebook](Classification%20of%20Customers%20for%20Marketing%20Promo%20using%20Logistic%20Regression%20-%20R.ipynb) · [Read the project report](Customer%20Segmentation%20Project%20Report.pdf) · [View the dataset](Mall_Customers.csv)

## What the model predicts

The notebook converts the original spending score into two classes. The counts below come from the included CSV.

| Class | Spending score | Customers |
| --- | --- | ---: |
| High (1) | 50 or above | 102 |
| Low (0) | Below 50 | 98 |

The dataset contains no campaign response field. A high spending score is a proxy for targeting interest. Measuring whether a promotion changes purchasing behavior would require campaign outcomes and a comparison group.

## Analysis and results

1. Inspect age, gender, annual income and spending score distributions.
2. Encode the categorical fields and use rows 1–140 for training and 141–200 for testing.
3. Fit binomial models with logit and probit links. The scoring section uses the logit model with a 0.5 threshold.

The saved notebook reports **70% accuracy** on the 60 test rows. The split follows file order, so the result may depend on how the records are sorted.

**Reproducibility issue.** The scoring cell stores probabilities in `model_eval` but applies the threshold to `predict`. In a fresh R session, that name typically resolves to the prediction function. The saved accuracy needs verification before reuse.

## Local setup

With R and Jupyter installed, run the following in an R console.

```r
install.packages(c("IRkernel", "caret", "e1071"))
IRkernel::installspec(user = TRUE)
```

Open the notebook in Jupyter or VS Code and select the R kernel. Use the repository root as the working directory so `read.csv("Mall_Customers.csv")` can find the data. Run cells in order, keeping the scoring issue above in mind. Package versions are unpinned.

## Attribution and license

The original README also points to [eniola-oladele on GitHub](https://github.com/eniola-oladele). See the repository’s [MIT license](LICENSE).
