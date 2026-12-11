# Predicting and Segmenting Airbnb Prices in London

> What actually sets the nightly price of a London Airbnb: the flat, the postcode, or the badge on the host's profile? We analysed 46,204 listings in Orange Data Mining to find out.

**Module:** COMP11122 Data Mining and Business Intelligence, University of the West of Scotland (2026/27, Term 1)
**Tools:** Orange Data Mining, Python Script widgets
**Data:** [Inside Airbnb](https://insideairbnb.com/), London listings, September 2026

---

## Project Objective

Imagine you are a consultancy advising London hosts, landlords and small operators on what to charge. The rules are tight: a single residential unit in Greater London can only be let for **90 nights a year** without planning permission (Deregulation Act 2015, s. 44). With so few nights to sell, every night has to be priced well.

This project builds the evidence for that advice. We set out to answer three questions:

1. **How are prices distributed across London, and how should we handle that?** (visual analysis)
2. **What drives the nightly price, and how well can we predict it?** (regression)
3. **Is the market made of distinct segments, or one continuous spectrum?** (clustering)

---

## Dataset

| | |
|---|---|
| **Source** | [Inside Airbnb London listings](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data/listings.csv.gz) (file dated 17 Sep 2026, downloaded 18 to 23 Sep 2026) |
| **Raw size** | 91,954 listings, 76 columns (47 numeric, 12 categorical, 17 text/meta) |
| **After cleaning** | 46,204 listings with a valid nightly price |
| **Target** | `price_quote_price_per_night` (and its natural log, `log_nightly_price`) |
| **Coverage** | All 33 London boroughs, 4 room types |

The raw file is messy in the way real data usually is: 35% of listings have no price, one field contains a 32-bit integer overflow (`maximum_nights = 2,147,483,647`), and the most expensive "nightly rate" is £75,000.

---

## KPIs and Metrics

**Business KPIs (shown on the dashboards)**
- Median and mean nightly price, and the mean-to-median ratio as a skew check
- Entire-home to private-room price ratio
- Superhost price premium and Superhost share
- Correlation of price with guest capacity and of log price with review rating
- Highest vs lowest borough median price

**Model metrics**
- R², RMSE, MAE, MAPE and sMAPE under 10-fold cross-validation
- Silhouette score for clustering quality
- Random Forest feature importance and RReliefF scores for explainability

---

## Process

### 1. Choosing and justifying the data
We picked Inside Airbnb because it supports all three parts of the brief at once: rich geography and distributions for visualisation, a continuous target for regression, and a mix of casual and commercial hosts (1 to 501 listings per host) for segmentation. We also read up on the provenance, UK GDPR, sampling bias and ethics before touching a single row.

### 2. Cleaning and feature engineering
Everything was done in an Orange workflow so it can be re-run end to end.

![Pre-processing pipeline](images/preprocessing-pipeline.png)

- **Stopped data leakage.** `price_quote_total_price` and `estimated_revenue_l365d` are built from the very price we want to predict, so both were excluded. Leaving them in would make every model look brilliant for the wrong reason.
- **Handled the missing target honestly.** The 32,193 listings with no price were dropped rather than filled in. Inventing a target for a third of the data would have bent every regression.
- **Capped the extremes.** Price £15 to £2,000, `maximum_nights` up to 1,125, bedrooms up to 10, beds up to 16.
- **Imputed with logic, not habit.** A listing with no reviews gets `reviews_per_month = 0`, not the market average. Remaining gaps use the mean (numeric) or most frequent value (categorical).
- **Engineered two features.** `price_per_guest` (price divided by capacity) and `log_nightly_price` (to tame a heavy right skew).

| | Raw | Cleaned |
|---|---|---|
| Rows | 91,954 | 46,204 |
| Missing data | 6.0% overall (35% on the target) | 0.0% in active fields |
| `maximum_nights` max | 2,147,483,647 | 1,125 |

### 3. Visual analysis and dashboards
Three interactive Orange dashboards, one per question, each topped with a KPI strip. Selecting a bar, box or point in one widget filters the linked tables and maps.

![Dashboard workflow](images/orange-workflow-dashboards.png)

### 4. Modelling
Three regressors (Linear Regression, Decision Tree, Random Forest) compared with 10-fold cross-validation, plus k-means clustering on standardised features with k tested from 2 to 8. We chose not to use association rules, because they would have forced us to chop continuous fields like price and capacity into arbitrary bins.

![Modelling workflow](images/orange-workflow-modelling.png)

### 5. Interpretation
Every finding is split into *what the evidence shows*, *what we infer* and *how confident we are*, so a reader can judge it before trusting us.

---

## Dashboards

### Prices: what does the market look like?
![Prices dashboard](images/dashboard-prices.png)

### Drivers: what moves the price?
![Drivers dashboard](images/dashboard-drivers.png)

### Borough: how much does location matter?
![Borough dashboard](images/dashboard-borough.png)

---

## Project Insights

### Price and its shape
- Nightly price is **heavily right-skewed**. Across the dashboard listings the mean is £210.58 against a median of £170.40, about 24% higher.
- The **log of price is close to a bell curve**, which is why it is the right scale for analysis and the better target for modelling.

### Room type and size set the price level
- Median nightly price is about **£220 for an entire home, £165 for a hotel room, £80 for a private room and £30 for a shared room**.
- Entire homes cost around **2.9 times** as much as private rooms on average, and they make up 68.5% of listings.
- Capacity pushes price up (r = 0.59 overall, 0.49 for entire homes), but pricing for shared and private rooms follows the room itself, not the size of the property.
- Hotel rooms are the least predictable group, spanning almost the whole price range.

### Ratings and Superhost status barely move the price
- Rating against log price: **r = 0.06**. Most ratings sit between 4.5 and 5.0, so they cannot separate cheap from expensive stays.
- Superhosts charge about **12% more** on average (log price 5.18 vs 5.07), but the spread inside each group is so wide that the premium gets lost.

### Location shifts the centre, not the whole story
- Kensington and Chelsea, Westminster and the City of London sit around **£255 to £270** a night. The cheapest outer boroughs (Sutton, Barking and Dagenham, Croydon) sit around **£90 to £110**.
- The priciest borough is roughly **3.2 times** the cheapest by median.
- Boroughs overlap heavily. Knowing the borough tells you roughly where a price will land, not what it will be.

![Borough price distributions](images/borough-boxplots.png)

### Supply is concentrated
Listings per host average 18.3, but the median is 3 and the most common value is 1. A small number of commercial operators (the largest holds 501 listings) run a big slice of the market.

---

## Model Results

![Cross-validation results](images/model-comparison.png)

| Model | RMSE (£) | MAE (£) | R² | Verdict |
|---|---|---|---|---|
| **Random Forest** | **118.45** | **66.19** | **0.565** | Best on every metric |
| Linear Regression | 125.40 | 73.26 | 0.512 | Strong, transparent baseline |
| Decision Tree | 145.35 | 80.86 | 0.345 | Overfits (depth up to 100) |

**What the Random Forest relies on.** Bedroom count dominates (importance 0.353), well ahead of `availability_365` (0.096), review score (0.068), host listing count (0.067), borough (0.058), capacity (0.057) and room type (0.053). Superhost status (0.005) and identity verification (0.001) barely register.

![Feature importance](images/feature-importance.png)

**Clustering.** k-means found two broad tiers, a premium group with higher prices and larger capacity, and a budget group of studios, small flats and private rooms. The best silhouette score was only **0.102**, so the boundary is blurry. London listings sit on a spectrum rather than in tidy boxes, and we treat the two tiers as a rough map, not a customer segmentation.

![Cluster scatter](images/cluster-scatter.png)

---

## Conclusions

What a listing **is** matters far more than how it **looks**. Size, room type and location explain a little over half of the variation in nightly prices (R² = 0.565). Reviews and badges explain almost none of it.

That makes the model a good **starting benchmark for choosing a price**, and an honest one: on average it lands about £66 away from the listed rate. It is not an automatic pricing engine, and we would not recommend using it as one yet.

---

## Recommendations

**For hosts and property managers**
1. Start from the model's estimate using bedrooms, room type, borough and capacity, then sanity-check it against similar nearby listings. Be extra careful with hotel rooms.
2. Don't expect a higher score or a Superhost badge to unlock a higher rate. Capacity and layout (where appropriate and permitted) matter more. Good service still earns bookings and reviews.

**For investors and consultants**
3. Look at bedrooms and borough first. Remember that these are asking prices only. Acquisition costs, running costs and real occupancy are not in the data, and the 90-night rule applies.
4. Use the two market tiers to describe the market, not to build a targeting strategy.

**For whoever runs the pricing model**
5. Retrain on fresh scrapes and break the error down by borough and room type.
6. Check how much the model leans on borough before automating anything. Boroughs mirror socio-economic patterns, and a model can quietly lock those in.

---

## Limitations and Ethics

- **One snapshot.** September 2026 shows early-autumn asking prices, not peak season and not what guests actually paid.
- **Blocked is not booked.** Inside Airbnb cannot tell a booked date from one a host blocked, so we did not treat availability as occupancy.
- **Survivorship.** Dropping the 35% of listings with no price leaves a sample tilted towards active hosts.
- **Association, not causation.** A pricey borough may simply have bigger homes.
- **About 43.5% of price variation is unexplained.** The data has no Tube distance, property condition, amenities or seasonality.
- **Privacy.** Inside Airbnb randomises coordinates within roughly 150 m. IDs and URLs were kept as metadata, out of the models, and no host or address is named anywhere.
- **Housing impact.** Short lets compete with long-term homes. Any advice here should stay inside the 90-night limit.

---

## What We'd Do Differently

- **Refit on log price.** Our exploratory work showed log price is the right target, but the models were fitted on raw pounds, so errors are dominated by the expensive tail.
- **Tune the models.** The forest uses only 10 trees and the single tree can grow to depth 100. Tuning should narrow the gap.
- **Segment hosts, not just listings.** We planned to cluster on availability, booking speed and portfolio size. The clusters we ran used listing traits (price, capacity), so host-level archetypes remain open.

## Future Scope

- Add Tube distance and amenity counts as predictors
- Build the host-level clusters and validate them with silhouette analysis
- Test the model on a scrape from a different season
- Compare error by borough to check for fairness gaps
- Add a global room-type filter to the dashboards for non-technical readers

---

## Repository Contents

```
.
├── README.md
├── images/                   # Dashboard and model screenshots
├── workflow/                 # Orange workflow (.ows) -- add yours here
└── report/                   # Full coursework report -- add yours here
```

> Add your `.ows` Orange file and the report PDF to the folders above, and update this tree to match.

## Team

Group 11, University of the West of Scotland

| Member | Focus |
|---|---|
| **Anmol Gursukh Singh Sodhi** | Data analysis and visualisation (charts, maps, interactive dashboards), interpretation, recommendations and next steps |
| **Chirag Darshan Banglore Anand Kumar** | Orange regression and clustering workflow, model evaluation and written analysis |
| **Kwame Mensah Achaempong** | Dataset selection and justification, pre-processing and exploratory data analysis |

## References

- Inside Airbnb (2026) *Inside Airbnb: adding data to the debate.* https://insideairbnb.com/
- Demšar, J. et al. (2013) 'Orange: data mining toolbox in Python', *Journal of Machine Learning Research*, 14, pp. 2349 to 2353.
- Breiman, L. (2001) 'Random forests', *Machine Learning*, 45(1), pp. 5 to 32.
- Rousseeuw, P.J. (1987) 'Silhouettes: a graphical aid to the interpretation and validation of cluster analysis', *Journal of Computational and Applied Mathematics*, 20, pp. 53 to 65.
- Hintze, J.L. and Nelson, R.D. (1998) 'Violin plots: a box plot-density trace synergism', *The American Statistician*, 52(2), pp. 181 to 184.
- Deregulation Act 2015, c. 20, s. 44. London: The Stationery Office.
