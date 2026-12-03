---
layout: default
title: What Predicts Review Counts for Hawaii Businesses?
---

# What Predicts Review Counts for Hawaii Businesses?

**Name:** Diana Estrada

## Introduction 

This project uses Google Map data for businesses in Hawaii, Originally scraped by researchers at UC San Diego, I use two files, a file of **1,504,347** reviews and a business-level file of **21,507** businesses. Both are the "10-core" versions, filtered so that the remaining users and businesses each have at least 10 reviews. 

**My Question:** *What best predicts how many reviews a business gets: its category, its location, its price level, or how complete its Google Maps listing is?*

## Why this matters 

Hawaii's economy depends heavily on tourism, and a business's visibility on Google Maps can shape who finds it. The number of reviews is a measurablke proxy for how much consumer attention a business receives. Some drivers are out of an owners hands (location, category), but a complete listing is something an owner can improve for free. Knowing which factor matters most helps owners focus their effort. 

# #Revevant Columns 

My analysis is at the business level (21,507 rows). 

My analysis is at the business level (21,507 rows).

| Column | Description |
|---|---|
| `num_of_reviews` | Number of reviews the business has on Google Maps (the outcome I study) |
| `category` | List of categories describing the business; I use the first as `main_category` |
| `price` | Price tier ($ to $$$$), converted to 1 to 4; missing for about 81% of businesses |
| `address` | Business address; I extract the `zip` code |
| `latitude`, `longitude` | Coordinates of the business |
| `hours`, `description`, `MISC` | Listing fields; I count how many of these and `price` are filled in as `completeness` (0 to 4) |

## A Note on the Data

Because of the 10-core filter, the data over-represent businesses and reviewers that are already fairly active, so results describe fairly popular places rather than all businesses in Hawaii. Also, review count measures reviews, not visits, so I treat it as a proxy for customer traffic.
