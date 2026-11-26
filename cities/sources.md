# Sources: largest cities in history

Raw downloads are cached in `raw/`; `cities_fetch.py` merges them into `population.csv` and `series.csv`.

## Historic city populations
- Reba, M., Reitsma, F. & Seto, K. C. (2016): Spatializing 6,000 years of global urbanization from 3700 BC to AD 2000.
  Scientific Data 3, 160034. https://doi.org/10.1038/sdata.2016.34. Data on figshare, CC BY 4.0:
  - Chandler population data (digitised from Tertius Chandler, *Four Thousand Years of Urban Growth*, 1987):
    https://figshare.com/articles/dataset/Chandler_Population_Data/2059494
  - Modelski ancient and modern period data (from George Modelski, *World Cities: −3000 to 2000*, 2003):
    https://figshare.com/articles/dataset/Modelski_Ancient_Period_Data/2059497,
    https://figshare.com/articles/dataset/Modelski_Modern_Period_Data/2059500
- Buringh, E. (2021): European urban population, 700–2000. DANS, CC0. https://doi.org/10.17026/dans-xzy-u62q
  (builds on Bairoch, Batou & Chèvre, *La population des villes européennes 800–1850*, 1988)
- Bosker, M., Buringh, E. & van Zanden, J. L. (2013): From Baghdad to London: unraveling urban development in Europe,
  the Middle East, and North Africa, 800–1800. Review of Economics and Statistics 95(4). Data:
  https://druid.datalegend.net/dataLegend/Baghdad-to-London (no licence stated)
- de Vries, J. (1984): *European Urbanization 1500–1800*. Via the R package europop (M. Lincoln), CC0:
  https://github.com/mdlincoln/europop
- Morris, I. (2010): *Why the West Rules – For Now* (via Wikipedia, below)

## Modern city populations
- United Nations, Department of Economic and Social Affairs, Population Division (2025): World Urbanization Prospects
  2025, File 21 (population of cities, 1975–2050, degree-of-urbanisation definition).
  https://population.un.org/wup/downloads
- United Nations, DESA, Population Division (2018): World Urbanization Prospects: The 2018 Revision, File 12 (urban
  agglomerations with 300,000 inhabitants or more, 1950–2035). https://population.un.org/wup/archive
- European Commission, Joint Research Centre (2024): GHS Urban Centre Database R2024A (GHS-UCDB), population of every
  urban centre 1975–2030 from the GHSL population grid. https://human-settlement.emergentcity.jrc.ec.europa.eu/ ,
  download https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/GHSL/GHS_UCDB_GLOBE_R2024A/ (only the population table is
  kept, `raw/ghs_ucdb2024.csv`)
- Demographia World Urban Areas (Wendell Cox, Center for Demographics and Policy, Chapman University), built-up urban
  areas: editions 2005, 2010 (6.1), 2015 (11th), 2020 (16th), 2022 (18th, via Wikipedia "List of largest cities") and
  2025 (20th). http://www.demographia.com/db-worldua.pdf; older editions via the Internet Archive. All editions count
  as one source (one curve over time).
- citypopulation.de (Thomas Brinkhoff): Major Agglomerations of the World, reference date 2026-01-01.
  https://www.citypopulation.de/en/world/agglomerations/
- Metropolitan-area populations (national statistics, around 2023) from Wikipedia "List of largest cities"

## Wikipedia (CC BY-SA 4.0; revisions used)
- List of largest cities throughout history (rev. 1377890085):
  https://en.wikipedia.org/wiki/List_of_largest_cities_throughout_history
- Historical urban community sizes (rev. 1377301063): https://en.wikipedia.org/wiki/Historical_urban_community_sizes
- List of largest European cities in history (rev. 1380337515):
  https://en.wikipedia.org/wiki/List_of_largest_European_cities_in_history
- List of largest cities (rev. 1378652449): https://en.wikipedia.org/wiki/List_of_largest_cities
- Events (`events.csv`): the Wikipedia articles named in its `ref` column.

## Map
- Natural Earth, Admin 0 – Countries, 1:50m (public domain): https://www.naturalearthdata.com/,
  via https://github.com/nvkelso/natural-earth-vector

## For the video description
City populations: Chandler (1987) and Modelski (2003) as digitised by Reba, Reitsma & Seto (2016, CC BY 4.0); Buringh
(2021); Bosker, Buringh & van Zanden (2013); de Vries (1984); Morris (2010); UN World Urbanization Prospects 2018 and
2025; EU JRC GHS Urban Centre Database (2024); Demographia World Urban Areas (2005–2025); citypopulation.de (2026);
Wikipedia (CC BY-SA). Every number is the average of all sources that give one (outliers more than 2–3x off the
median left out); after 1950 each source is carried along the common growth trend so all sources count every year.
Early figures are rough estimates. Map: Natural Earth.
