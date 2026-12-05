# Fewer Steps, Higher Stars?

by **Tri Huynh** · UC San Diego DSC 80

Recipes with 1–5 steps earned an average of 0.0142 more stars than recipes with 10 or more steps on Food.com.

---

## Introduction

**Do recipes with fewer preparation steps tend to receive higher average ratings?** A recipe author may be deciding how much detail to include, while a home cook may be choosing between quick instructions and a more involved recipe. Food.com ratings give us a way to see how the number of steps relates to users’ experiences.

The [course dataset](https://dsc80.com/proj04/recipes-and-ratings/) covers 83,782 recipes from Food.com submitted since 2008. The recipe file has one row per recipe. The interactions file records individual reviews and ratings. The analysis uses one row per recipe after joining the two sources, with 81,173 recipes having a valid average rating in the notebook’s saved outputs.


| Column                     | What it measures                                                                 |
|----------------------------|----------------------------------------------------------------------------------|
| `id`, `recipe_id`          | Recipe identifiers used to link recipes and interactions.                        |
| `n_steps`, `minutes`       | Number of instructions and reported preparation time in minutes.                 |
| `rating`, `average_rating` | Individual star rating and the mean of valid ratings for each recipe.            |
| `n_ingredients`, `tags`    | Ingredient count and labels such as dessert or easy.                             |
| `nutrition`                | Calories and six nutrition values expressed as percentages of daily value (PDV). |

---

## Data Cleaning and Exploratory Data Analysis

1.  I left-joined interactions to recipes by recipe ID to retain recipes without reviews.
2.  I treated 0 as missing because the valid rating scale runs from 1 to 5. Including zeros would give recipes artificially low averages when an interaction had no valid star rating.
3.  I averaged valid ratings by recipe ID and merged the result back into the recipe table. Recipes without a valid rating kept a missing average, which let me study missingness. Each rated recipe contributed one average to the comparisons, regardless of review count.
4.  I grouped recipes by step count (1–5, 6–9, and 10+) and preparation time (up to 30, 31–60, and over 60 minutes). I split the text-formatted nutrition field into seven numeric columns.

### Cleaned rating preview

The first five nonmissing recipe averages are shown below in notebook order. The saved notebook output includes this rating column only for the preview.


| Rated recipe position | Average rating (stars) |
|-----------------------|------------------------|
| 1                     | 4.00                   |
| 2                     | 5.00                   |
| 3                     | 5.00                   |
| 4                     | 5.00                   |
| 5                     | 5.00                   |


### Distribution of recipe ratings

<iframe title="Distribution of average recipe ratings" src="assets/rating-distribution.html" width="800" height="360" frameBorder="0" loading="lazy" style="display:block;width:100%;max-width:800px"></iframe>

*Average ratings cluster near 5 stars. Lower ratings are much less common, so the distribution has a long tail toward 1 star.*

### Ratings by step count

<iframe title="Average rating by number of recipe steps" src="assets/ratings-by-steps.html" width="800" height="360" frameBorder="0" loading="lazy" style="display:block;width:100%;max-width:800px"></iframe>

*The 1–5 step group has the highest average. All three group means are close, between 4.61 and 4.64 stars.*

### Mean rating by steps and preparation time


| Step group | ≤30 min | 31–60 min | \>60 min |
|------------|---------|-----------|----------|
| 1–5 steps  | 4.66    | 4.59      | 4.57     |
| 6–9 steps  | 4.64    | 4.60      | 4.60     |
| 10+ steps  | 4.63    | 4.62      | 4.63     |


Recipes with 1–5 steps have the highest mean among recipes taking 30 minutes or less. Recipes with 10 or more steps have the highest mean in both slower groups. Looking at step count alone hides how the pattern changes with reported preparation time.

---

## Assessment of Missingness

Average ratings could be **NMAR** (not missing at random) if a cook’s unreported opinion affects whether they leave a rating. For example, someone disappointed by a recipe might move on without rating it. Recipe impressions, saves, and whether a visitor actually cooked it could help explain which recipes get rated. If observed factors fully explained the missingness, it could be MAR (missing at random) conditional on those factors.

For each feature, I shuffled the missing-rating labels 10,000 times and compared the observed absolute difference in group means with the shuffled differences. The null is that the missing-rating label is unrelated to the feature. I used a 0.05 significance level.

<iframe title="Missing-rating permutation tests" src="assets/missingness-tests.html" width="800" height="360" frameBorder="0" loading="lazy" style="display:block;width:100%;max-width:800px"></iframe>

*The dashed line marks the 0.05 threshold. The step-count result is plotted at the notebook’s displayed precision, 0.00. That display rounds the empirical p-value.*


| Feature    | Absolute mean difference | Permutation p-value         |
|------------|--------------------------|-----------------------------|
| Step count | 1.49 steps               | \<0.005 (displayed as 0.00) |
| Sodium PDV | 0.35 percentage points   | ≈0.88                       |


I reject the null for step count and fail to reject it for sodium. Step count is an observed predictor of missingness, which is consistent with MAR. Selection based on unreported opinions remains possible. Because the main ratings comparison uses recipes with observed ratings, its scope is the rated recipes.

---

## Hypothesis Testing

**Null hypothesis.** Rated recipes with 1–5 steps and those with 10+ steps have the same distribution of recipe-level average ratings.

**Alternative hypothesis.** Rated recipes with 1–5 steps have a higher mean of recipe-level average ratings.

I used the difference in group means (1–5 steps minus 10+ steps) to measure the direction and size of the gap in stars. I pooled ratings from the two groups, permuted them 10,000 times while preserving group sizes, and counted the share of differences at least as large as the observed gap. The test is one-sided because the research question asks whether fewer steps are associated with higher ratings.

**Result.** The observed difference was **+0.0142 stars** with **p = 0.0071**. I reject the null at α = 0.05.

Shorter recipes earned slightly higher ratings on average. The gap is small on a five-star scale, and the observational comparison leaves room for other explanations, including preparation time and the type of dish.

---

## Framing a Prediction Problem

**Can we predict a recipe’s eventual average rating from information available when it is submitted?** This is a regression task with `average_rating` as the response variable. It captures how users rate each recipe on a continuous 1–5 scale.

Step count, reported preparation time, ingredients, nutrition, and tags are available at submission. Later ratings and reviews are excluded from the predictors. Training and evaluation use recipes with a valid average rating so the true response is available.

I use root mean squared error (RMSE), measured in stars. Compared with mean absolute error, RMSE gives larger misses more weight, which matters when a prediction is far from the rating users eventually give.

---

## Baseline Model

The baseline is a linear regression with two quantitative features, step count and preparation time. It has zero ordinal and zero nominal features, so categorical encoding was unnecessary. A scikit-learn pipeline standardizes both features before fitting the regression on 80% of rated recipes and evaluating on the held-out 20%.

The saved baseline cell reports **0.6414** training RMSE and **0.6383** test RMSE. The similar values suggest a small train–test gap. A test error of roughly six-tenths of a star makes this a reasonable benchmark with limited precision.

---

## Final Model

I used histogram-based gradient boosting to capture nonlinear relationships and interactions among recipe features. I retained step count and minutes and added ingredient count, calories, and protein, sugar, and sodium PDV. These describe the size and composition of a dish, which may influence how users rate it.

- **Log minutes.** Compresses extreme preparation times while preserving distinctions among shorter recipes.
- **Steps per ingredient.** Measures instruction density, helping distinguish elaborate directions from a long ingredient list.
- **Calories per ingredient.** Captures how reported calories scale with the size of the ingredient list.
- **Dessert and easy tags.** Binary indicators capture dish category and stated ease. Users may rate a dessert or an easy weeknight recipe against different expectations.

Feature creation and fitting run in one pipeline. GridSearchCV used three-fold cross-validation on the training data to minimize RMSE, then refit the winning model on the full training split. I searched maximum leaf nodes (5 or 15), learning rate (0.04 or 0.10), and L2 regularization (1.0 or 10.0). The winning values were **5 leaf nodes, 0.04 learning rate, and 1.0 L2 regularization**.


| Model in the final-cell comparison | Held-out RMSE (stars) |
|------------------------------------|-----------------------|
| Linear regression                  | 0.6396                |
| Histogram gradient boosting        | 0.6374                |


The final model reduced held-out RMSE by about **0.0022 stars** (0.34%) in the paired output. The improvement is modest.

The notebook’s standalone baseline cell and final-model cell show different baseline test scores. The comparison above uses the two scores printed together by the final-model cell. The split has no fixed random seed, so rerunning the notebook can change its scores.

---

## Fairness Analysis

I tested whether the final model is less accurate for long recipes (over 60 minutes) than for quick recipes (30 minutes or less). The comparison uses held-out rated recipes in those two groups.

**Null hypothesis.** The final model has the same RMSE for quick and long recipes, and squared-error group labels are exchangeable under the permutation null.

**Alternative hypothesis.** The model’s RMSE is higher for long recipes.

I computed RMSE(long) − RMSE(quick), then shuffled the time-group labels of the squared errors 10,000 times while preserving group sizes. I used a one-sided test at α = 0.05.


| Group           | Held-out recipes | RMSE (stars) |
|-----------------|------------------|--------------|
| Quick (≤30 min) | 7,232            | 0.6508       |
| Long (\>60 min) | 4,046            | 0.6562       |


<iframe title="Fairness test under shuffled time labels" src="assets/fairness-permutation.html" width="800" height="360" frameBorder="0" loading="lazy" style="display:block;width:100%;max-width:800px"></iframe>

*The dashed line marks the observed gap. The difference of 0.0053 stars is calculated from unrounded RMSE values.*

**Result.** With **p = 0.4021**, I fail to reject the null. This test provides insufficient evidence that the model performs worse on long recipes. Equal accuracy across groups remains unestablished.

