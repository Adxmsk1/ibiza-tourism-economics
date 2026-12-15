# Ibiza's hotel season, prices and visitors

### How much of Ibiza's hotel business happens in summer, and whether recent growth comes from more visitors or higher prices

Ibiza's hotels are often described as some of the most profitable in Spain, usually as if that simply comes with the
island's reputation. I wanted to see what is behind it using only the hotel surveys published by INE, Spain's
national statistics office.

## The season

Between 2000 and 2026 Ibiza averaged 1,826 foreign hotel guests in January and 244,181 in August, so the busiest
month has 134 times as many as the quietest. Plenty of Spanish resorts have a summer season, but Ibiza's lasts only a
few weeks either side of August, and November and December are hardly busier than January.

The hotels themselves show the same pattern. San Antonio has 77 hotels open in August and 15 in April, because most
of them close for the winter instead of running at a lower level.

## COVID and the recovery

Foreign guests in August fell from 320,705 in 2019 to 62,189 in 2020, a drop of 81% in the most important month of
the year. The recovery was uneven. August 2021 reached 191,000 (about 60% of 2019), and August 2022 jumped to
370,000, which is still the record for that month. August 2026 had 364,200.

Over the whole year, foreign guests were back to the 2019 total by 2022 (0.4% below it) and have kept growing since,
by 4.2% in 2023, 10.3% in 2024 and 12.8% in 2025. The 2026 data only runs to August, but January to August already
totals 1.37m, against 1.34m in 2025 and 1.20m in 2019.

## San Antonio and Playa d'en Bossa

The two main party resorts have almost the same season and the same peak occupancy, averaged over 2024-26: 83.0% in
San Antonio and 83.2% in Sant Josep de sa Talaia, which covers Playa d'en Bossa. They differ in who stays there.
88.6% of Sant Josep's guests are from abroad, the highest of the three, against 84.5% in San Antonio. Ibiza Town is
lower at 77.7%, with more Spanish and business visitors, which fits its role as the port and the island's capital.

## Whether Ibiza is fuller than other Spanish resorts

It isn't. Bed occupancy in Ibiza's three resorts in peak season (June to September) is between 81.7% and 83.2%,
while three Mallorca resorts in the same survey (Muro, Pollença and Alcúdia) are all higher, at 86.6% to 89.0%. Ibiza
is well ahead of the two resorts near Barcelona (Sitges and Castelldefels, both around 66%), but it is not the
fullest hotel market in Spain. If its hotels are the most profitable, that has to come from higher prices, which is
the question in the next section.

## More visitors or higher prices

I split the year-on-year change in hotel income into a price effect and a volume effect. INE doesn't publish hotel
revenue, so I used foreign guest nights multiplied by the Balearic average daily rate (ADR) in its place, and the two
effects add up exactly to the total change.

| Period | What was happening | Price effect | Volume effect |
|---|---|---|---|
| 2021-2022 | recovery from COVID | small | large (+€311m, +€421m) |
| 2023-2025 | normal growth | large (+€53-71m) | smaller (+€14-45m) |

The 2021-22 recovery came mostly from visitors returning, while the growth since 2023 has come mostly from what they
pay. Balearic ADR has roughly doubled since 2014 (from €69.94 to €142.11 in 2026), and RevPAR rose from €67.06 in 2019
to €109.34 in 2026.

INE only publishes ADR and RevPAR for the Balearics as a whole (Mallorca, Menorca, Ibiza and Formentera), so the
price side of this analysis is not specific to Ibiza. Everything else here, including occupancy, guest numbers and
length of stay, is at island or resort level.

## Data

The data comes from INE's Encuesta de Ocupación Hotelera and Indicadores de Rentabilidad del Sector Hotelero, through
the Tempus3 API (`servicios.ine.es/wstempus`). I used island-level data (Ibiza-Formentera, 2000-2026) for the season
and COVID, resort-level data (Eivissa, Sant Antoni de Portmany and Sant Josep de sa Talaia, from March 2024) for the
resort comparisons and province-level data (Illes Balears, 2008-2026) for prices. Gaps and column details are in
`data/processed/data_dictionary.md`.
