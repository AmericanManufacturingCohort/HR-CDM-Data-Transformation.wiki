[PERSON](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/PERSON)
[EMPLOYEE](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/EMPLOYEE)
[HR_EVENT](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/HR_EVENT)
[EMPLOYMENT_RECORD](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/EMPLOYMENT_RECORD)
[WORK_SITE](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/WORK_SITE)
[LOCATION](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/LOCATION)
[SITE_EVENT](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/SITE_EVENT)
[SITE_HISTORY](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/SITE_HISTORY)

A number of assumptions were made for deciding these mappings:

* The unique employee number (`eessno`) is not used to connect the data between the HR-CDM tables, but instead the newly generated `employee_id` or `person_id` is used as the primary key to make the interconnection.
* The variables `person_id` and `employee_id` are in parallel, meaning, both are sharing the same unique identifier that can refer to a same subject human (either as a person or an employee).
* Each row in the EMPLOYMENT_RECORD table has one corresponding event data in the HR_EVENT table.
* Each row in the EMPLOYMENT_RECORD table depicts a snapshot of one's employment in a given date (e.g., job title, work location, amount salary, etc.), and the event data in the HR_EVENT table tells the cause that makes the transition from one employment record to the next.
* Mappings for the variable `work_state` in the EMPLOYMENT_RECORD table involves reading multiple variables in the source data set and getting the output from our pre-defined [decision rules](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/Work-State-Resolution).
* Records in the LOCATION table define the physical location or address information of work sites.
* Records in the WORK_SITE table map the physical locations to names that usually people will associate to a certain function (e.g., factory, warehouse, headquarter).
* Each row in the SITE_HISTORY table depicts a snapshot of a work site in a given date (e.g., name, ownership, function, etc.), and the event data in the SITE_EVENT table tells the cause that makes the transition from one site history record to the next.

We used these data mappings above to create [data transformation scripts](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/tree/master/Data%20Mapping) written in the [R language](https://www.r-project.org/) and produce a collection of CSV files as the output.

Proceed to [Step 3: Data Loading](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/Data-Loading)