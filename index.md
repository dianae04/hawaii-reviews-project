---
layout: default
title: What Predicts Review Counts for Hawaii Businesses?
---

<style>
.page-header { background-color: #b3261e; background-image: linear-gradient(115deg, #b3261e 0%, #f26b21 55%, #f5b700 100%); }
.main-content h2 { color: #b3261e; border-bottom: 3px solid #f26b21; }
.main-content h3 { color: #b3261e; }
.main-content a { color: #b3261e; }
.main-content table th { background: #b3261e; color: #fff; }
.main-content table tr:nth-child(even) td { background: #fff4e0; }
.main-content blockquote { background: #fff4e0; border-left: 5px solid #f26b21; padding: .9rem 1.2rem; }
.main-content blockquote.caveat { border-left-color: #f5b700; background: #fff9db; }
.main-content iframe.plot { display: block; width: 100%; height: 520px; border: 1px solid #f0d9c4; border-radius: 8px; }
</style>

# What Predicts Review Counts for Hawaii Businesses?

**Author:** Diana Estrada

## Introduction 
Hawaii's economy depends heavily on tourism, and a business's visibility on Google Maps can shape who finds it. The number of reviews is a measurablke proxy for how much consumer attention a business receives. Some drivers are out of an owners hands (location, category), but a complete listing is something an owner can improve for free. Knowing which factor matters most helps owners focus their effort. 

**My Question:** *What best predicts how many reviews a business gets: its category, its location, its price level, or how complete its Google Maps listing is?*

This project uses Google Map data for businesses in Hawaii, Originally scraped by researchers at UC San Diego, I use two files, a file of **1,504,347** reviews and a business-level file of **21,507** businesses. Both are the "10-core" versions, filtered so that the remaining users and businesses each have at least 10 reviews. 

The first dataset, `meta`, contains 21,507 rows, each row representing a business, with 15 columns:

| Column | Description |
|---|---|
| `gmap_id` | Unique ID of the business, links the two files |
| `num_of_reviews` | Number of reviews the business has on Google Maps |
| `category` | List of categories describing the business, I use the first as `main_category` |
| `price` | Price tier ($ to \$\$\$\$), converted to 1 to 4, missing for about 81% of businesses |
| `address` | Business address, I extract the `zip` code from it |
| `latitude`, `longitude` | Coordinates of the business |
| `hours`, `description`, `MISC` | Listing fields (open hours, a text description, and other attributes), about 25%, 73%, and 21% missing |
| `avg_rating` | Average star rating of the business |


The second dataset, `reviews`, contains 504,347 rows, each row representing a a review on a business, with 8 columns: 

| Column | Description |
|---|---|
| `gmap_id` | ID of the business being reviewed; links each review to the business file |
| `rating` | Star rating (1 to 5) given in the review |


I also built these columns from the originals:

| Engineered column | Description |
|---|---|
| `main_category` | First (most general) category in the `category` list |
| `completeness` | How many of `price`, `hours`, `description`, and `MISC` are filled in (0 to 4) |
| `zip` | Five-digit zip code extracted from `address` |
| `log_reviews` | `log(1 + num_of_reviews)`, used because review counts are heavily right-skewed |


**A Note on the Data**

Because of the 10-core filter, the data over-represent businesses and reviewers that are already fairly active, so results describe fairly popular places rather than all businesses in Hawaii. Also, review count measures reviews, not visits, so I treat it as a proxy for customer traffic.

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

The business file came from Google Maps listings, where information is entered by owners, suggested by users, or filled in automatically, so many fields are missing or inconsistent. I cleaned it with the following steps, working at the business level (one row per business).

To conduct the analysis I first cleaned the data

**1. Extract the main category from the category list.**
The `category` column stores a list for each business, ordered from most general to most specific (main category, sub category, sub-sub category). A list can't be grouped or compared directly, so I took the first item as `main_category`. This gives one label per business that I can use in plots and models. Businesses with no category list get a missing value.

**2. Count how many categories each business lists.**
I added `num_categories`, the length of that list. A business that lists several categories may have a more carefully filled-out profile, so this could carry extra information beyond the main category alone.

**3. Convert price tiers to numbers.**
Price appears as `$` symbols (`$` to `$$$$`), and some listings use `₩` symbols instead, probably from Korean-language listings. I mapped both to the numbers 1 to 4 so price can be sorted and used in a model. About 81% of businesses have no price listed. I left those as missing instead of filling them with 0, because "no price listed" doesn't mean cheap or free, and filling it in would invent information.

**4. Flag which listing fields are filled in.**
I created `has_price`, `has_hours`, `has_desc`, and `has_misc`, which are `True` when the original column isn't missing. Missingness is meaningful here, since an owner who fills in hours, a description, and other attributes is putting more effort into the listing. These flags turn missingness into something I can count and compare.

**5. Build a listing completeness score.**
`completeness` is the sum of those four flags (0 to 4) for each business, so a business with price, hours, a description, and other attributes scores 4. This is the main feature for my question, and it's an engineered score, so I can't treat it as a precise measure of listing quality. Note that `has_price` is part of it, so I avoid using price and completeness together when comparing groups.

**6. Flag permanently closed businesses.**
The `state` column mostly holds a snapshot of the hours status when the data was scraped (for example, "Closed ⋅ Opens 10AM"), but it also marks businesses as "Permanently closed". I created `closed`, which is `True` only for that value (about 6.5% of businesses). Everything else counts as not closed, though some of those businesses may have closed after the scrape. I kept closed businesses in the data, because they still have review counts and listing information.

**7. Extract zip codes from addresses.**
Addresses are free text, so I pulled the five-digit zip code with two patterns: `HI` followed by five digits (standard format, like "Honolulu, HI 96815") and the Japanese postal mark `〒` followed by five digits (some listings put the zip first, in Japanese format). The second pattern fills in what the first misses. About 3% of businesses still have no zip, mostly because their address is missing, and I left those as missing. This lets me compare locations such as Waikiki (96815) and the rest of Hawaii.

**8. Log-transform the number of reviews.**
Review counts are heavily right-skewed (skewness of 9.49): most businesses have a few dozen reviews while a few have thousands. I created `log_reviews`, the log of 1 plus the review count, which brings the skewness down to 0.38. I used `log(1 + x)` and not `log(x)` so a business with zero reviews doesn't produce an undefined value. The log scale makes plots readable and suits the linear models I use later.

**What I didn't change.** I didn't fill in missing values or drop businesses. Dropping rows with missing price would remove about 81% of the data, and filling them in would be guessing. Keeping the missingness is also what lets me study it in the missingness section.

#### Result

The cleaned business DataFrame has 21,507 rows and 25 columns (the original 15 plus the 10 columns I created). Here are the first five rows, with only the columns most relevant to my question shown:

| | name | address | gmap_id | description | latitude | longitude | category | avg_rating | num_of_reviews | price | hours | MISC | state | relative_results | url |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **0** | Hale Pops | Hale Pops, 55-370 Kamehameha Hwy, Laie, HI 96762 | 0x7c00456eecad3111:0x8217f9600c51f33 | None | 21.637796 | -157.920714 | [Restaurant] | 4.4 | 18 | None | [[Thursday, 11AM–8PM], ...] | {'Amenities': ['Good for kids'], ...} | Closed ⋅ Opens 11AM | [0x7c00451360f80cf1:0x930291a38bab3132, ...] | https://www.google.com/maps/place//data=!4m2!3... |
| **1** | SMP - Single Marine Program | SMP - Single Marine Program, G St, Kailua, HI ... | 0x7c00159b5b1b1d25:0x8d2d85d4a758290e | None | 21.440345 | -157.754347 | [Recreation center] | 4.1 | 18 | None | [[Thursday, 8AM–9PM], ...] | {'Amenities': None, ...} | Opens soon ⋅ 8AM | [0x7c00155df23846af:0xfbe051d208292028, ...] | https://www.google.com/maps/place//data=!4m2!3... |
| **2** | 2 Cheesy Guys | 2 Cheesy Guys, 1486 HI-30, Wailuku, HI 96793 | 0x7954d376a8b12db3:0xa51dd57e1cc14ca9 | None | 20.853014 | -156.503671 | [Food court] | 5.0 | 6 | None | [[Thursday, Closed], ...] | {'Amenities': None, ...} | Closed ⋅ Opens 11AM Fri | None | https://www.google.com/maps/place//data=!4m2!3... |
| **3** | Kraken Coffee Kahului | Kraken Coffee Kahului, 520 Keolani Pl, Kahului... | 0x7954d370921ff6bd:0x3193ba783e26d032 | None | 20.888238 | -156.450614 | [Coffee shop] | 4.8 | 8 | $ | [[Thursday, 6:30AM–7PM], ...] | {'Amenities': None, ...} | Open ⋅ Closes 7PM | None | https://www.google.com/maps/place//data=!4m2!3... |
| **4** | Akasatana Ramen Kyoto | Akasatana Ramen Kyoto, 1450 Ala Moana Blvd, Ho... | 0x7c006df045b01715:0xe945c308688e1a46 | None | 21.290463 | -157.843730 | [Ramen restaurant] | 5.0 | 1 | None | [[Thursday, 11AM–8:30PM], ...] | {'Amenities': None, ...} | Closed ⋅ Opens 11AM | [0x7c006df018f6177d:0x9beb6db40fadcb2, ...] | https://www.google.com/maps/place//data=!4m2!3... |

### Univariate analysis

<iframe src="assets/log_reviews_hist.html" width="800" height="600" frameborder="0"></iframe>

Raw review counts are extremely right-skewed (skewness 9.49), most businesses have a few dozen reviews, while a handful have thousands. After taking log(1 + reviews), the distribution is far more symmetric (skewness 0.38), which makes patterns easier to see and suits the linear models I use later.

### Bivariate analysis

<iframe src="assets/reviews_by_completeness.html" width="800" height="600" frameborder="0"></iframe>

The box plots reveal a strong upward trend as listing completeness increases from 0 to 4 fields, the median log-transformed review count rises steadily from roughly 1.8 (~5 reviews) to 5.3 (~200 reviews). Not only does the median shift upward at every tier, but the entire interquartile range moves higher, meaning fully detailed listings consistently attract substantially more user reviews than sparse profiles.

### Interesting aggregates

Zip codes with at least 50 businesses, ranked by median reviews


|   zip |   businesses |   median_reviews |   mean_rating |   mean_completeness |
|------:|-------------:|-----------------:|--------------:|--------------------:|
| 96712 |          282 |               48 |          4.5  |                2    |
| 96753 |          786 |               41 |          4.47 |                2.04 |
| 96818 |          345 |               38 |          4.06 |                2    |
| 96756 |          243 |               38 |          4.47 |                1.93 |
| 96782 |          275 |               38 |          4.21 |                2.22 |
| 96734 |          533 |               38 |          4.37 |                2.2  |
| 96815 |         1437 |               38 |          4.18 |                2.17 |
| 96704 |          132 |               38 |          4.55 |                1.65 |

Location barely separates typical businesses. The median review count across the top eight zip codes only ranges from 38 to 48, and 96815 sits in a tie at 38. Compare that with the completeness pivot, where medians went from single digits to the hundreds, completeness looks like a much bigger driver than zip code.

Waikiki is the largest zip in the table by far. It has 1,437 businesses, about double the next largest (786), so it covers a lot of the data.

Waikiki's average rating is lower than most. It has a mean rating of 4.18, versus roughly 4.4 to 4.55 in most other rows (96818 is lower at 4.06). A plausible reason is that high-traffic tourist areas draw a broader mix of reviewers, but you haven't tested that, so say "possible" if you mention it.

Completeness doesn't vary much by zip. Mean completeness is about 2 in every row (range 1.65 to 2.22). That suggests listing completeness isn't simply a stand-in for location, which strengthens your story.

## Assessment of Missingness

### NMAR Analysis
Before running permutation tests, we evaluate whether any missingness is **Not Missing at Random (NMAR)**. In our dataset, the `price` column (`has_price`) is likely **NMAR** because whether a price tier is listed on Google Maps depends on the business model and the missing value itself—for instance, standard restaurants and cafes routinely display `$`–`$$$$` pricing, whereas service-based businesses, parks, or non-commercial landmarks rarely have a traditional price tier to report.

Furthermore, business owners of expensive establishments may avoid claiming or displaying high price tiers ($$$$) to prevent deterring potential customers. Because the missingness is tied to the actual cost/pricing model of the business itself, it is NMAR.   

Additional Data to Make it MAR: If we could obtain average transaction sizes data, that observed data would explain why price is missing—thereby making the missingness MAR (Missing At Random).

---

### Missingness Dependency: Permutation Tests

I analyzed the missingness of `hours`, which is missing for about 24.8% of businesses. I used permutation tests (1,000 shuffles, significance level 0.05) to check whether its missingness depends on other columns. In each test, the null hypothesis is that the missingness of `hours` does not depend on the other column, and the alternative is that it does.

**Test 1: `main_category` (top 10 categories, others grouped).**
The test statistic is the total variation distance (TVD), since category is categorical. The observed TVD was 0.158 with a p-value < 0.001, so I reject the null. The missingness of `hours` depends on the business category.

**Test 2: `log_reviews`.**
The test statistic is the absolute difference in group means. The observed difference was 0.989 with a p-value < 0.001, so I reject the null. Businesses with missing hours have fewer reviews on average (mean log-reviews 2.79 (missing) vs. 3.78 (present)), so the missingness depends on review count.

**Test 3: `avg_rating`.**
The test statistic is again the absolute difference in group means. The observed difference was 0.012 with a p-value of 0.176, so I fail to reject the null. There is no evidence that the missingness of `hours` depends on average rating.

Together, these results suggest `hours` is **MAR**, since its missingness depends on observed columns (category and review count). The data show no dependence on rating, though failing to reject does not prove independence.

<iframe src="assets/missingness_plot.html" width="800" height="500" frameborder="0"></iframe>

The plot above compares the distribution of `log_reviews` for businesses with and without hours listed. The distributions are visibly different, which matches Test 2.

<iframe src="assets/missingness_null.html" width="800" height="500" frameborder="0"></iframe>

The plot above shows the simulated null distribution of the Test 2 statistic. The observed statistic (red line) is far outside it, so the missingness is very unlikely to be unrelated to review count.

**Why this matters for my question.** Dropping businesses with missing listing fields would remove a non-random group, biased toward more reviewed businesses. That is why I kept missing values and turned them into the `has_*` indicators and the `completeness` score instead of dropping or imputing them.

## Hypothesis Testing

**Question.** Is the pattern from my bivariate analysis, that more complete listings get more reviews, still there after I account for random chance?

- **Null hypothesis:** Listings with 3–4 fields filled in and listings with 0–2 fields filled in come from the same distribution of `log_reviews`. Any difference in means is due to random chance.
- **Alternative hypothesis:** Listings with 3–4 fields filled in tend to have higher `log_reviews` than listings with 0–2 fields.
- **Test statistic:** Difference in group means (complete minus incomplete) of `log_reviews`.
- **Significance level:** 0.05.
- **Test:** One-sided permutation test, 5,000 shuffles of the group labels.

**Why these choices.** A permutation test fits because I'm comparing two groups without assuming a specific population distribution. The difference in means is a natural statistic for "do complete listings get more reviews?", and I use `log_reviews` because the raw counts are heavily right-skewed, which would let a few huge businesses dominate the mean. The test is one-sided because my exploratory analysis suggested a higher review count for complete listings. I chose a 0.05 significance level, the conventional default.

**Result.** There were 5,833 complete and 15,674 incomplete listings. The observed difference was 1.68 (mean log-reviews 4.76 for complete listings vs. 3.08 for incomplete), and none of the 5,000 simulated differences were as large, giving a p-value < 0.0002. At the 0.05 level, I reject the null hypothesis. The data are consistent with complete listings having more reviews, and chance alone is an unlikely explanation.

<iframe src="https://dianae04.github.io/hawaii-reviews-project/assets/hypothesis_test.html" width="800" height="500" frameborder="0"></iframe>

**Caveats.** This test does not show that completing a listing causes more reviews. Popular businesses may fill in more fields, or both may reflect something else, like business type. The 3–4 vs. 0–2 cutoff is also a choice, and my data only includes businesses that passed the 10-core filter.

**Comparison with location.** I ran the same test for Waikiki (zip 96815) vs. the rest of Hawaii. The observed difference was 0.43, much smaller than the 1.68 for completeness, which is consistent with completeness being a stronger factor than location in this data.

### Framing a Prediction Problem

**Prediction problem:** Predict the number of Google reviews a Hawaii business has using only information from its listing.

**Type:** Regression.

**Response variable:** I chose review count because it measures how much consumer attention a business gets, which ties back to my question in Steps 1–4. I predict it on the log scale because raw counts are heavily right-skewed.

**Evaluation metric:** RMSE on `log_reviews`, compared against a mean-only baseline, plus R² for context (RMSE is in the same units as the target and penalizes large misses; MAE would treat a huge miss the same as a small one).

**Time of prediction:** I assume we are predicting from a business's listing alone, before seeing its reviews. So I only use listing information (category, location, price, and which fields are filled in) and exclude `avg_rating`, `relative_results`, and `state`/`closed` (scrape-time snapshots).

## Baseline Model

**Model.** My baseline is a linear regression (scikit-learn `LinearRegression`) that predicts `log_reviews` from two features. All preprocessing and the model are in a single `Pipeline`, trained on 80% of the businesses and evaluated on a held-out 20% test set.

**Features.**
- `main_category` (**nominal**): the first category in a business's category list. Missing values are filled with "Unknown", then one-hot encoded. Rare categories are pooled into an "infrequent" group, with at most 16 categories kept, determined from the training data only.
- `completeness` (**ordinal**): how many of price, hours, description, and other attributes are filled in (0 to 4). I left it as-is, since its order is meaningful and the spacing is roughly even.

There are 0 purely quantitative features, 1 ordinal, and 1 nominal. Both are known from a listing before any reviews exist, which matches my time-of-prediction assumption.

**Performance.** On the test set, the baseline has an RMSE of 1.35 and R² of 0.33. A model that always predicts the mean has an RMSE of 1.65 and R² of about 0. The training scores (1.34, 0.34) are close to the test scores, so the model does not appear to be overfitting.

**Is it good?** It's a reasonable start but not a good model yet. It explains about a third of the variation in log review counts and cuts RMSE by about 18% compared with the mean-only model. But an RMSE of 1.35 on the log scale means predictions are typically off by a factor of about 3.9 in actual review counts, which is large. Location (`zip`, latitude/longitude), price, and the individual listing fields are not used yet, so I expect to improve this in the final model.

## Final Model

**Features added and why.**
- **Separate listing flags (`has_price`, `has_hours`, `has_desc`, `has_misc`).** The baseline summed these into one score, which assumes every field matters equally. In my missingness analysis, missing hours was linked to review count, so fields likely carry different signal. Keeping them separate lets the model weight each one.
- **Distance to Waikiki (`dist_waikiki`).** Reviews come from people visiting, and Waikiki is the main tourist hub in Hawaii. Distance captures how close a business is to that traffic as a continuous measure, which zip codes cannot do, since their median reviews were almost identical in my EDA.
- **Description length (`desc_words`) and number of filled-in attribute groups (`misc_count`).** These measure how much effort an owner put into the listing, and established, busy businesses tend to maintain richer listings.
- **`num_categories` and `price`** (0 when missing, alongside `has_price`) add further listing detail, with missingness handled explicitly instead of dropping rows.

All features are known from the listing alone, so they respect the time-of-prediction assumption from Step 5.

**Model and tuning.** I used a `RandomForestRegressor` (200 trees) because the effect of listing richness on reviews likely has thresholds and interactions (for example, category combined with completeness), which a linear model cannot represent. I tuned `max_depth` ([8, 12, 20, None]) and `min_samples_leaf` ([1, 5, 10]) with 3-fold `GridSearchCV` on the training set only, scored by RMSE, then refit on the full training set. `max_depth` controls how complex each tree can get, and `min_samples_leaf` smooths predictions for rare groups. The best combination was `max_depth = [..]` and `min_samples_leaf = [..]`. The model, encoders, and engineered features are all in one `Pipeline`, and I used the same train/test split as the baseline.

**Performance.**

| Model | Train RMSE | Test RMSE | Test R² |
|---|---|---|---|
| Mean-only | [..] | 1.65 | -0.00 |
| Baseline (linear) | 1.34 | 1.35 | 0.33 |
| Final (random forest) | [..] | [..] | [..] |

The final model reduces test RMSE from 1.35 to [..] and raises R² from 0.33 to [..], so it improves on the baseline using the same held-out data. [One sentence on train vs. test: close, or the gap and what it means for overfitting.] The most important features were [top 2–3 from `imp`], consistent with listing richness and location mattering for review counts.

<iframe src="https://dianae04.github.io/hawaii-reviews-project/assets/final_model.html" width="800" height="500" frameborder="0"></iframe>

The points would lie on the red dashed line if predictions were perfect. [One sentence on what you see, such as the model underpredicting the most-reviewed businesses.]

**Fairness analysis.** Groups: sparse listings (0–2 fields filled in) vs. complete listings (3–4 fields). Metric: RMSE of `best` (my final model) on the test set.

- H0: The model is fair. Its RMSE for sparse and complete listings is the same, and any difference is due to random chance.
- H1: The model is unfair. Its RMSE differs between sparse and complete listings.
- Test statistic: absolute difference in RMSE between the two groups. Significance level: 0.05.

## Fairness Analysis

**Groups.** Group X is sparse listings (0–2 of price, hours, description, and other attributes filled in), and Group Y is complete listings (3–4 fields). I chose these groups because an owner's effort on their listing is not something they always control, and smaller or less-resourced businesses may maintain sparser listings. I wanted to check whether the model's predictions are worse for them.

**Evaluation metric.** RMSE on `log_reviews`, since this is a regression problem and classification metrics like precision do not apply. I evaluated my final model on the held-out test set ([n_sparse] sparse and [n_complete] complete listings) without changing it.

- **Null hypothesis:** The model is fair. Its RMSE for sparse and complete listings is the same, and any observed difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its RMSE differs between sparse and complete listings.
- **Test statistic:** The absolute difference in RMSE between the two groups. I used a two-sided test because I had no prior reason to expect which group would have the larger error.
- **Significance level:** 0.05, with 5,000 permutations of the group labels.

**Result.** The RMSE for sparse listings was [..] and for complete listings was [..], an observed gap of [..]. The p-value was [..]. [If p < 0.05: At the 0.05 level I reject the null hypothesis. The data suggest the model performs differently for the two groups, with larger errors for [group].] [If p ≥ 0.05: I fail to reject the null hypothesis. The difference is consistent with random chance, so I found no evidence that the model performs differently for the two groups, though this does not prove it is fair.]

<iframe src="https://dianae04.github.io/hawaii-reviews-project/assets/fairness_test.html" width="800" height="500" frameborder="0"></iframe>

**Limitations.** The groups are defined by a feature the model uses (the listing flags), so differences in error may partly reflect that sparse listings have less information to predict from. I also only checked one grouping, so this analysis does not cover other ways the model could be unfair.