# Data dictionary

One section per table. Update it whenever you add, rename or change a column.

## Gas consumption (DESNZ subnational gas statistics)

- Source: link, date downloaded
- Licence: Open Government Licence v3.0
- One row per: local authority per year

### Subnational gas consumption, Great Britain, 2005 - 2025

This workbook presents Accredited Official Statistics on gas consumption by country, region and local authority in Great Britain. These estimates are weather-corrected. This means that the effect of differences in weather conditions between years has been removed to provide more like for like comparisons over time.

The gas years from 2018 onwards are mid-May to mid-May. For example, the gas year 2025 refers to the period mid-May 2025 to mid-May 2026. 
The earlier gas years are as follows:
  - Prior to 2014: same October – September period as 2014 and 2015
  - 2014: October 2013 – September 2014
  - 2015: October 2014 – September 2015
  - 2016: mid-July 2016 – mid-July 2017
  - 2017: mid-June 2017 – mid-June 2018
  
  
#### Contents
Following this Cover sheet there is a Notes sheet containing a table of notes which accompany the data tables. This is followed by the gas consumption estimates which are presented in the form of one sheet for each of the years 2005 - 2025.
- Publication dates
Publication date: 17 December 2026
Next update: December 2027
- Revisions
The statistics for the years 2015 onwards are revised each year to reflect additional/new information acquired. This includes:  
  - Updates to the National Statistics Postcodes Lookup (NSPL), which is used to match postcodes to local authorities. These updates reflect changes to postcodes and local authorities. The latest version of the NSPL is used for each year for 2015 onwards for consistency across the time series.
  - Updates to the meter address information resulting in corrections and updates to postcodes. The most recent valid postcode information for each meter is used across all years for 2015 onwards for consistency across the time series.
  - Additional information gathered about earlier years, from investigating anomalous year-on-year changes in consumption  

#### Methodology
These figures are based on meter level gas consumption data provided by Xoserve (who compile meter level data from gas shippers, who in turn receive the data from gas suppliers). Xoserve provide annualised estimates of consumption (AQs) for all gas meters. Xoserve provide the AQs on a weather corrected basis by a process which accounts for regional temperatures and wind speed and incorporates trends.
The gas meters are classified as being domestic or non-domestic according to their (weather-corrected) gas consumption. Those with an annual consumption less than the industry cut-off of 73,200 kWh are classified as domestic and the rest are classified as non-domestic. This means that some small industrial and commercial consumers will be classified as domestic.
The Number of meters columns only includes consuming meters (meters which have consumed gas in the given year), with non-consuming meters reported in a separate column from 2015 onwards. Both mean and median consumption statistics are based on consuming meters only. 

#### Units
The figures for average (mean and median) gas consumption per meter point are presented in kilowatt hours (kWh).
The figures for total gas consumption are presented in gigawatt hours (GWh). 1GWh = 1 million kWh.
Elsewhere, energy statistics are often presented in kilotonnes of oil equivalent (ktoe). 1 ktoe = 11.63 GWh.
Where no value is provided for mean/median consumption this is because there are no gas meters of the given type for the local authority in question.

## Electricity consumption (DESNZ subnational electricity statistics)

- Source: link, date downloaded
- Licence: Open Government Licence v3.0
- One row per: local authority per year

This workbook presents Accredited Official Statistics on electricity consumption by country, region and local authority in Great Britain.
The electricity consumption years used in these statistics cover two slightly different periods. Half-hourly data (generally higher-consuming non-domestic meters) covers consumption over the calendar year (January to December). For non-half hourly data (almost all domestic and the vast majority of non-domestic meters) the electricity years cover the months February to January (for example the 2025 electricity year was February 2025 to January 2026).

#### Contents
Following this Cover sheet this workbook contains the electricity consumption estimates which are presented in the form of one sheet for each of the years 2005 - 2025.

#### Publication dates
Publication date: 17 December 2026
Next update: December 2027

#### Revisions
The statistics for the years 2015 onwards are revised each year to reflect additional/new information acquired. This includes:
- Updates to the National Statistics Postcodes Lookup (NSPL), which is used to match postcodes to local authorities. These updates reflect changes to postcodes and local authorities. The latest version of the NSPL is used for each year for 2015 onwards for consistency across the time series.
- Updates to the meter address information resulting in corrections and updates to postcodes. The most recent valid postcode information for each meter is used across all years for 2015 onwards for consistency across the time series.
- Additional information gathered about earlier years, from investigating anomalous year-on-year changes in consumption.
Methodology

These figures are based on meter level electricity consumption data provided by data aggregators (who compile this data behalf of electricity suppliers).
Electricity data is divided between domestic and non-domestic categories according to the meter’s profile class. Domestic consumption is based on Non-Half Hourly (NHH) meters with profiles 1 and 2 (these are the standard domestic and economy 7 tariffs respectively). Non-domestic consumption is based on NHH meters with profiles 3 to 8 and all Half Hourly meters. Additionally, profile 1 and 2 meters are re-allocated to the non-domestic sector if their annual consumption is greater than 100,000 kWh; or if their annual consumption is greater than 50,000 kWh and the address information for the meter suggests that it is non-domestic.

The figures on the numbers of households, used to calculate average domestic consumption per household for the years 2015 -2025, are based on the following data sources:
England: Household projections for England (2022-based migrant category variant projections)
Wales: Households by local authority and household type
Scotland: Households and Dwellings in Scotland
Household estimates were not available for Wales for 2025 at the time of publication. Therefore, for each local authority in Wales, the 2025 figures were derived by applying growth factors to the estimates for 2024. The growth factors used were the average growth rates in the number of households for each local authority between 2021 and 2024. 
For more information about these electricity consumption statistics, see Section 3 of:
Subnational energy statistics methodology note

#### Units
The figures for average (mean and median) electricity consumption per meter point are presented in kilowatt hours (kWh).
The figures for total electricity consumption are presented in gigawatt hours (GWh). 1GWh = 1 million kWh.
Elsewhere, energy statistics are often presented in kilotonnes of oil equivalent (ktoe). 1 ktoe = 11.63 GWh.

----
---

## Data glossary

| col name | dtype | description | known issues |
| --- | --- | --- | --- |
| lad_code         | text      | local authority code (starts E06. E07 or E08)            | none found yet             |
|  |  |  |  |
|  |  |  |  |