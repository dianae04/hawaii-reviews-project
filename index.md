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
\n
Because of the 10-core filter, the data over-represent businesses and reviewers that are already fairly active, so results describe fairly popular places rather than all businesses in Hawaii. Also, review count measures reviews, not visits, so I treat it as a proxy for customer traffic.
