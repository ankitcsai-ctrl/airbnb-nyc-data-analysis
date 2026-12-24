# airbnb-nyc-data-analysis
omain: Travel & Hospitality — Revenue Management / Market Analytics
Level: INTERMEDIATE
1. The Real-World Problem Statement
Company: Airbnb, Inc. (NASDAQ: ABNB) — the world's largest short-term-rental marketplace.

Your role in the story: You are an analyst on the NYC Market Operations team. New York is Airbnb's most valuable, most competitive and most politically contested market in the world. Three separate problems have landed on your desk in the same week:

Problem 1 — Hosts say our pricing guidance is wrong. Airbnb's "Smart Pricing" suggestions are generating complaints. Hosts in the Bronx say the suggested prices are laughably high; hosts in Tribeca say they are leaving money on the table. The Revenue Management lead suspects the guidance engine is anchored on a market-wide average that is being dragged upwards by a handful of luxury listings.

Problem 2 — Nobody trusts our supply numbers. The market dashboard says "48,895 active listings in NYC". Finance uses that number to forecast. Operations suspects a large share of those listings are not actually bookable — dormant, blocked, or abandoned. If true, every forecast built on the headline supply number is overstated.

Problem 3 — Regulatory exposure. New York City law restricts short-term rentals: renting an entire home for fewer than 30 nights without the host present is generally illegal in NYC. Legal and Public Policy need to know how much of our NYC inventory sits in that at-risk category, and where it is concentrated, before the next regulatory hearing.

Your brief: produce one diagnostic that answers all three, with defensible numbers and a clear statement of what we do not know.

2. Why this is a statistics problem, not just a counting problem
Problem 1 is the heart of this notebook. It is a question about which average to use.

The mean uses every value, so a single $10,000/night penthouse pulls it upward.
The median only depends on the middle of the sorted data, so extreme values barely move it.
Choosing the wrong one does not produce a slightly-off number — it produces systematically bad pricing advice for thousands of hosts. So we will measure both, plus robust dispersion estimators (MAD, IQR), and let the data tell us which to trust.

3. Deliverables
A data-quality verdict, including a diagnosis of why data is missing.
A robust statistical profile of NYC pricing (mean vs median, std vs MAD, percentiles, IQR).
An outlier policy with a documented cleaning log.
Pricing benchmark tables by borough × room type, and by neighbourhood.
A supply-health classification — how much inventory is genuinely bookable.
An honest revenue estimate (including the version we reject, and why).
A host-professionalisation segmentation.
A regulatory-exposure quantification.
Insights + Recommendations after every block.
4. Dataset
Source (real, public, no login): the New York City Airbnb Open Data extract (2019 snapshot), derived from Inside Airbnb and mirrored on GitHub.

https://raw.githubusercontent.com/ManarOmar/New-York-Airbnb-2019/master/AB_NYC_2019.csv

Column	Meaning
id, name	Listing identifier and title
host_id, host_name	Host identifier and name
neighbourhood_group	Borough (Manhattan, Brooklyn, Queens, Bronx, Staten Island)
neighbourhood	Neighbourhood (221 values)
latitude, longitude	Coordinates
room_type	Entire home/apt / Private room / Shared room
price	Nightly price in USD
minimum_nights	Minimum stay the host requires
number_of_reviews	Lifetime review count
last_review	Date of most recent review
reviews_per_month	Average reviews per month
calculated_host_listings_count	How many listings this host operates
availability_365	Nights available for booking in the next 365 days
5. Scope discipline — functions used
Everything from Projects 1–2, plus the descriptive-statistics toolkit from Pandas-06:

mean() · median() · std() · quantile() · np.percentile() · scipy.stats.iqr() · scipy.stats.median_abs_deviation() · describe() · apply() with a custom function · groupby().aggregate({}) · agg([]) · pivot_table() · reset_index() · fillna() · dropna() · np.where() · isin() · sort_values() · hist() · to_csv()
