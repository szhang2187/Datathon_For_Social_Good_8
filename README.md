# Essential Services vs. Income in the Bay Area

Do lower-income neighborhoods have fewer essential services, or worse-rated ones? This project joins Google Maps places to Census data for 261 Bay Area ZIP codes to find out.

Built by team Mozzie at the 8th Annual Datathon for Social Good, November 14–15, 2026.

## What we found

**Lower-income ZIPs don't have fewer services overall, but their clinics are rated lower.**

- **Clinic ratings:** 37% of rated clinics in the lowest-income ZIPs are low-rated (4.3 stars or below), compared with 17% in the highest-income ZIPs. The average is 4.35 stars vs. 4.65.
- **Groceries and food banks:** both are more common per resident in lower-income ZIPs.
- **Clinics, banks and pharmacies:** no statistically clear link between income and the number of sites per resident.

Sites per 10,000 residents, for the median ZIP in each income group (Q1 = lowest income, Q5 = highest):

| Service | Q1 | Q2 | Q3 | Q4 | Q5 | Trend with income |
| --- | --- | --- | --- | --- | --- | --- |
| Groceries | 3.8 | 3.2 | 2.4 | 2.4 | 1.5 | Clear, falls (ρ = −0.41) |
| Food banks | 0.3 | 0.5 | 0.0 | 0.0 | 0.0 | Clear, falls (ρ = −0.34) |
| Clinics and hospitals | 20.1 | 23.1 | 22.0 | 23.5 | 32.9 | Not clear (ρ = +0.15) |
| Banks | 1.1 | 1.6 | 1.8 | 2.1 | 2.3 | Not clear (ρ = +0.12) |
| Pharmacies | 0.9 | 0.7 | 0.9 | 0.9 | 0.7 | None (ρ = −0.03) |

ρ is the Spearman correlation between a ZIP's median income and its sites per 10,000 residents.

## Data files

| File | Contents |
| --- | --- |
| `places_clean.csv` | 89,455 places in 7 service types, with ZIP, cleaned ratings and chain flags |
| `zip_table.csv` | 261 ZIPs with income, demographics, and site counts and median ratings for each service |
| `category_map.csv` | How Google Maps categories map to service types |

**Sources:** Google Maps Places and Reviews, and US Census income and demographic data.

## Reproduce the numbers

```python
import pandas as pd

zips = pd.read_csv("zip_table.csv", dtype={"zip": str})
places = pd.read_csv("places_clean.csv", dtype={"zip": str}, low_memory=False)

# Grocery sites per 10,000 residents, median ZIP in each income group
print(zips.groupby("income_group")["sites_per_10k_grocery"].median().round(1))

# Share of rated clinics at or below 4.3 stars
clinics = places[(places["service_type"] == "clinic/hospital") & (places["enough_reviews"] == True)]
clinics = clinics.merge(zips[["zip", "income_group"]], on="zip")
print((clinics["rating_clean"] <= 4.3).groupby(clinics["income_group"]).mean().round(2))
```

## Limitations

- **These are associations, not causes.** Lower-income ZIPs also differ in race, language and car access.
- **Ratings are not quality of care.** Reviewers skew toward people with time, smartphones and English.
- **Counts are not access.** Distance, opening hours and transport matter too.
- **The data may miss places,** so gaps should be confirmed on the ground.

## Notes for using the data

- **Clinic counts:** use the `sites_` columns, not `listings_`. Many listings share one address.
- **Ratings:** use `rating_clean` where `enough_reviews` is true (10 or more reviews). Compare ratings only for groceries, pharmacies, banks and clinics.
- **Income:** 12 ZIPs sit at the Census cap of $250,001. Two have no income figure and are left out of the income groups.
- **Reviews:** the review text covers only 112 clinics, so any complaint analysis is exploratory.
