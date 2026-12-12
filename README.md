# Investigating Bias in SprayDays Notification System

In 2025, the California Department of Pesticide Regulation (DPR) released a new bilingual tool: SprayDays. Anyone with an internet connection can sign-up to receive 24-48 hour advanced notice of pesticide sprays around a particular area in English or Spanish, and they can explore an up-to-date map of immediately upcoming sprays around the state. However, users do not receive notice of all pesticide sprays. Due to current regulation and reporting standards, only pesticides classified as 'Restricted Materials' are reported in advance of sprays to enable notifications through SprayDays. Users are not notified of sprays of any pesticides other than those designated as 'Restricted Materials'.  

This project seeks to investigate if the design of SprayDays is likely to equitably alert communities to spray events. This analysis explores whether the probability of non-alerted spray events in an area differ by income, proportion of the community that is Latine, or crop type to identify potential flaws in the equitable design of SprayDays. 

## Repository layout

| Path | Contents |
|------|----------|
|`README.md` | README for this repository| 
|`reports/` | Folder housing analysis blog post markdown|
|`output/` | Folder with exportable rendered blog post and figures|
|`.quarto/` | Folder housing supporting documents for the HTML version of the blog post |
|`.docs/` | Folder housing the HTML version of the blog post |
|`.gitignore` | Untracked files |
|`LICENSE` | Use license |

## Data Access

- **Pesticide Use Reporting Data** Downloaded from the [California Pesticide Information Portal (CALPIP)](https://calpip.cdpr.ca.gov/myselections.cfm), this dataset from the Pesticide Use Report (PUR) gnenerated by the Department of Pesticide Regulation (DPR) contains all reported pesticide spray events in California in 2024 at the PLSS section level, including the pesticide, PLSS section, and crop type.  Pesticide use is self-reported.

- **COMTRS Location Grid**: Obtained from the [California State Geoportal](https://gis.data.ca.gov/maps/2230fc8527f5440e8221d69080d1d687/about), it includes a feature layer of 1 mile by 1mile sections defining the PLSS sections used in pesticide use reporting.  Sections are defined as part of the DPR's Public Land Survey Network. 

- **EJIndex:**: Produced by the Centers for Disease Control and Prevention (CDC) and the Agency for Toxic Substances and Disease Registry (ATSDR), this dataset includes 2024 census demographic information mapped to census tracts and measurements of cumulative impacts of environmental factors on health and health equity. Information on the proportion of census tracks who are Latine or who are below 200% of the federal poverty line are used for this analysis.

## References

- California Department of Pesticide Regulation, "Department of Pesticide Regulation DPR Public Land Survey PLSNET Feature Layers." Dataset, 2025. Available: https://gis.data.ca.gov/maps/2230fc8527f5440e8221d69080d1d687/about 

- California Department of Pesticide Regulation, "Pesticide Use Reporting". Dataset, 2024. Available: https://calpip.cdpr.ca.gov/main.cfm 

- Centers for Disease Control and Prevention and Agency for Toxic Substances and Disease Registry, “2024 Environmental Justice Index.” Dataset, 2024. Available: https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html


## Authors

The included code and markdown documents were created by Olivia Knapp.


## License

The code in this repository is licensed under the [MIT License](LICENSE).


