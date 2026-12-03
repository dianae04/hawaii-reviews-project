---
layout: default
title: What Predicts Review Counts for Hawaii Businesses?
---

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

Google lists each business's categories as a list, from most general to most specific, so I kept the first one as `main_category`. Price tiers appear as `$` symbols and, for some listings, `₩` symbols (likely from Korean-language listings), so I mapped both to 1 to 4. I left missing prices as missing rather than 0, because no price listed does not mean cheap or free. I counted how many of price, hours, description, and MISC each listing has to get a `completeness` score from 0 to 4, and extracted zip codes from addresses in two formats (`HI 96815` and the Japanese `〒96815`), leaving about 3% missing. Review counts are heavily right-skewed, so I added `log_reviews` = log(1 + `num_of_reviews`).

[paste the output of the to_markdown() head here, with a blank line before it]

### Univariate analysis

<iframe src="assets/log_reviews_hist.html" width="800" height="600" frameborder="0"></iframe>

[1 to 2 sentences: raw skewness was X and log skewness is Y; what the typical business looks like.]

### Bivariate analysis

<iframe src="assets/reviews_by_completeness.html" width="800" height="600" frameborder="0"></iframe>

[1 to 2 sentences: how the boxes shift as completeness rises, and that this is an association, not cause.]

### Interesting aggregates

Median reviews by category and number of listing fields filled in:

[paste the pivot.to_markdown() output here]

[1 to 2 sentences: what the table shows about whether completeness still matters within a category, and note any cells with few businesses.]


Univariate Analysis (review counts)

Raw review counts are extremely right-skewed (skewness 9.49): most businesses have a few dozen reviews, while a handful have thousands. After taking log(1 + reviews), the distribution is far more symmetric (skewness 0.38), which makes patterns easier to see and suits the linear models I use later.

Aggregate analysis 
(1) 
Location barely separates typical businesses. The median review count across the top eight zip codes only ranges from 38 to 48, and 96815 sits in a five-way tie at 38. Compare that with the completeness pivot, where medians went from single digits to the hundreds. That gives you a useful point for your question: completeness looks like a much bigger driver than zip code.
Waikiki is the largest zip in the table by far. It has 1,437 businesses, about double the next largest (786), so it covers a lot of the data.
Waikiki's average rating is lower than most. It has a mean rating of 4.18, versus roughly 4.4 to 4.55 in most other rows (96818 is lower at 4.06). A plausible reason is that high-traffic tourist areas draw a broader mix of reviewers, but you haven't tested that, so say "possible" if you mention it.
Completeness doesn't vary much by zip. Mean completeness is about 2 in every row (range 1.65 to 2.22). That suggests listing completeness isn't simply a stand-in for location, which strengthens your story.
(2)
Price is one of the four fields in the score, so any business with a listed price automatically has completeness of at least 1, and comparing it across price groups would be misleading.
Showing "Not listed" as its own row lets you say something about the 81% of businesses with no price. If those rows have much lower median reviews than the priced ones, that fits your listing-completeness story.
