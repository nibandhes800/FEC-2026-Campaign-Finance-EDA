# FEC 2026 Campaign Finance EDA

Who raised the most money in the 2026 US federal elections, and how do parties, states and incumbents compare?

## Dataset

FEC (Federal Election Commission) bulk data downloads from fec.gov, two files joined on CAND_ID:

- Candidate master (cn.txt): 8,917 rows, 15 columns. One row per candidate registration.
- Candidate summary (weball26.txt): 4,372 rows, 30 columns. One row per candidate with money totals for the 2026 cycle.

## Key findings

- Money is very skewed. Across all 4,372 candidates the median raised was $29,788 but the mean was $969,800, and 22% raised nothing.
- Democrats raised more in total ($2.36 billion vs $1.53 billion), but the typical Republican candidate raised slightly more (median $137,263 vs $125,124).
- Incumbents dominate: median raised was about $1.7 million (Democrats) and $1.9 million (Republicans), vs $58,000 and $44,000 for challengers.
- Senate candidates raised more than House candidates (median $168,550 vs $103,412). All of the top 10 fundraisers are Democrats and 9 of the 10 are Senate candidates.
- Texas, California, Florida, New York and Michigan raised the most in total.
- Individual donors are the biggest source for both parties (74% for Democrats, 46% for Republicans). Republican candidates raised far more through loans from themselves (16% vs 5%).

## Data cleaning decisions

- Filtering to election year 2026 was tried and rejected: the master file's year does not line up with the money data.
- One impossible row (cash on hand of minus $775 million) is flagged, not deleted.
- 157 duplicate rows were removed: the same campaign money appeared under two candidate IDs. The row with the latest election year was kept.
- 73 candidates could not be assigned to one office, so they are flagged office_ambiguous and left out of House vs Senate comparisons.
- Candidates who raised nothing are kept but left out of money comparisons.

## Limitations

- This is money raised, not votes or election results.
- Shares by source are shares of total dollars, so the largest campaigns dominate them.
- Totals reflect what was filed with the FEC at the time the files were downloaded.

## Tools

Python, pandas, matplotlib.

![Median raised by candidate status](figures/median_by_status.png)
![Top 10 states by money raised](figures/top_states.png)
![Where campaign money comes from](figures/money_sources.png)