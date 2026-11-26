# Exploring-London-s-Travel-Network
Used SQL to analyze a database containing information about Transport for London journeys over 12 years

## London Transport Journeys: Popular Modes, Cable Car Peaks & Tube Slumps | SQL, Snowflake

Wrote three SQL queries in Snowflake on Transport for London journey data (2010 to 2022) to find the most-used transport types, the busiest months for the Emirates Airline cable car and the quietest years for the Underground.

# CONTEXT
TfL runs over 1.5 million journeys a day across buses, the tube, the Overground, trams and river services. The brief was to summarise the network and pick out unusual periods in a single table of monthly journey volumes.

# MY ROLE
I wrote and checked the three queries.

# WHAT I DID
• Summed journeys per transport type with GROUP BY and ranked them in descending order
• Filtered to the cable car, rounded journeys to two decimals, excluded nulls and returned the top five months
• Used LIKE to select Underground and DLR rows, summed journeys per year and returned the five lowest years

# RESULTS
• Buses lead with about 24.9 billion journeys, then the Underground and DLR with about 15.0 billion; the Emirates Airline cable car is the smallest at about 14.6 million
• Cable car peak: May 2012 at 0.53 million journeys, with the top three months all in spring and summer 2012
• Lowest Underground and DLR years: 2020 (310 million), followed by 2021 (748 million), 2022 (1,065 million), 2010 and 2011

# TECH STACK
SQL, Snowflake, aggregation (SUM, ROUND), GROUP BY, ORDER BY, LIMIT, LIKE filtering
