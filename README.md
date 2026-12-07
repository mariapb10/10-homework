Homework 10: Merging and Matching Messy Data

1. Police killings per capita

How many people were killed by police in each state, considering population?

- Counted fatal police shootings per state with `.groupby()` and `.agg()`
- A direct merge with population matched zero states, because the shootings use abbreviations and the population uses full names 
- Used a state abbreviations table to connect them, and checked for missing states with `indicator=True`
- Calculated killings per million residents, then redid it for 2024 only so the killings and population cover the same year

Finding: Police killed people at a higher rate in Wyoming than in any other state in 2024, with New Mexico a close second.

2. Finding and fixing names

Part 1: Victory Mitsubishi

- Searched NYC consumer complaints for a Bronx car dealership three ways: `.str.contains()`, fuzzy matching with rapidfuzz, and the dealership's address
- Compared how many complaints each method missed

Finding: A Bronx car dealership has drawn 165 consumer complaints to city regulators since 2023, but a third of them are hidden in the city's records under misspellings and alternate names.

Part 2: Restaurant chains

- Made a table with one row per restaurant using `CAMIS`
- Wrote a `clean_chain()` function so names like `DUNKIN`, `DUNKIN'` and `DUNKIN DONUTS` all count as Dunkin'
- Checked for wrong matches and combined stores 
- Merged the chains back onto the inspections to compare critical violations per location

Finding: Health inspectors found more critical violations at New York City's Subway restaurants than at any other big chain, more than twice as many per location as Starbucks.

