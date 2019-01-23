The AMC Human Resources (AMC-HR) data set is originated from two database sources, namely, *PeopleSoft* and *Oracle*. The two sources are not overlapped to each other and both cover a different time period, that is, the PeopleSoft database contains records from 1996 to 2008 and the Oracle database contains records from 2008 to 2013. However, after the system migration, not all variables from PeopleSoft were migrated to Oracle using the same names or used at all causing some data are misaligned.

Our data transformation pipeline involved a data preparation step to fix the misalignment issue, which is called the data harmonization step. The goal is to have a consistent data schema across the two sources before deciding on the data mappings. We identified 29 _key variables_ for the new data schema and for each key variable we looked for a matching column in the PeopleSoft and Oracle data schemas. The table below shows the list of the key variables along with the matching columns found in PeopleSoft and Oracle.

Key Variable Description|Key Variable Name|Matching Column from PeopleSoft|Matching Column from Oracle
:---------------------------|:--------:|:--------:|:--------:
|1. Primary employee identifier|eessno|eessno|eessno|
|2. Employee’s ethnicity|ethnicde|ethnicde|ethnicde|
|3. Employee’s sex|sex|sex|sex|
|4. Date of birth|dobdt|dobdt|dobdt|
|5. Date of job hiring|hiredt|hiredt|hiredt|
|6. Date of job termination|termdt|termdt|termdt|
|7. Date of death|deathdt|date_of_death|date_of_death|
|8. Date of HR event|effdtdt|effdtdt|effdtdt|
|9. HR action code|actioncd|actioncd|--|
|10. HR action name|action|actionde|action|
|11. HR action description|actionde|actionde|action|
|12. HR action reason code|reasoncd|reasoncd|--|
|13. Job location code|locatcd|locatcd|locatcd|
|14. Job location name|locatdes|locatdes|locatdes|
|15. Employment status|empstats|empstats|--|
|16. Employment type|emptype|emptype|compfreq|
|17. Job code|jobcode|jobcode|hourly_pv_jobcode|
|18. Job category|jobfamily|--|oracle_jobfamily|
|19. Job title|jobtitle|jobtitle|hourly_pv_jobtitle|
|20. Department code|deptcode|deptabr|deptcode_cd|
|21. Department name|deptname|deptname|deptname|
|22. Business unit code|bucode|busunit|--|
|23. Business unit name|buname|bundesc|bundesc|
|24. Pay group|paygroup|paygroup|paygrades|
|25. Compensation rate|comprate|comprate|comprate|
|26. Annual salary|annual|annual|annual|
|27. First risk score|first_risk_score|first_risk_score|frist_risk_score|
|28. Risk score by year|risk_score_year|risk_score_year|risk_score_year|
|29. Dataset source name|source|“PV”|“OR”|

We created [a script](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/blob/master/Data%20Harmonization/__main__.R) to extract values from those columns in their corresponding data source, transform them using the key variables and load them into a new table that we called the "combined" data set. In step 2, we will use this combined data set to produce the main data mappings that will transform its structure to the HR-CDM data schema.

Proceed to [Step 2: Data Mapping](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/Data-Mapping)