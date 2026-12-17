# Implementing data quality functionality and procedures

As outlined in the sections on data quality features related to [data entry](data-quality-02-data-entry.md) and [analysis](data-quality-03-analysis.md), DHIS2 has a wide range of functionality for ensuring data quality. However, the existence of functionality does not automatically lead to it being used. This section discusses approaches to increase uptake of this functionality. It covers four topics related to this:

1. [Automating data quality analysis through dashboards and validation notifications](#automated-data-quality-analysis)
2. ["Minimum requirements" for implementation of data quality functionality in DHIS2](#minimum-standards-for-data-quality)
3. [Standard operating procedures (SOPs) on data quality for use at different levels of the health system](#sop-for-data-quality)
4. [Key maintenance operations](#key-maintenance-operations) that the data quality functionality depends on: scheduling, and email/SMS notification settings

## Automated data quality analysis

To encourage users to review data quality on a routine basis, data quality functionality must be easily available and "pushed" to users as much as possible. DHIS2 has two main ways of doing this:

-   Configuring and sharing dashboards with users that provide ready-made data quality analytics.
-   Using the validation rule notifications functionality to notify users of severe validation rule notifications.

### Data quality dashboards

Dashboards with data quality metrics are the main way to provide automated data quality analysis to users. As discussed in the section on [minimum standards](#minimum-standards-for-data-quality), different groups of users should each have access to automated data quality analysis through dashboards designed specifically for their needs. When you plan and design dashboards for different user groups, consider the issues in the following sections.

Two limitations apply to what can be put on data quality dashboards through DHIS2 configuration alone: the more in-depth metrics must be configured per variable (and are thus limited to core variables), and validation rule violations cannot be visualized at all. The [Data Quality Workbench](https://github.com/dhis2-utils/tool-dq-workbench) fills these gaps by routinely counting outliers and validation rule violations by period and organisation unit and storing the counts as data values. You can then include these values in dashboards like any other data (see the [analysis section](data-quality-03-analysis.md)). The same tool can also record the results of DHIS2's metadata integrity checks over time (see [Metadata integrity and quality](https://docs.dhis2.org/en/implement/maintenance-and-use/metadata-maintenance/metadata-integrity-and-quality.html)).

#### Selecting core indicators

The more in-depth data quality metrics in DHIS2 require additional metadata for every core variable that you want to assess. The amount of metadata per variable is modest (five indicators, four or five predictors, and four or five data elements; see the [configured data quality metrics](data-quality-03-analysis.md#configured-data-quality-metrics)), and the [Data Quality Configuration Tool](data-quality-03-analysis.md#data-quality-configuration-tool) automates its creation. Nonetheless, each assessed variable adds objects that must be maintained, and dashboards built on the metrics must be kept reviewable. Such metrics should therefore be configured for a deliberately selected set of core indicators. The [WHO DQA toolkit](https://www.who.int/data/data-collection-tools/health-service-data/data-quality-assurance-dqa) provides a list of core indicators for certain health programs. Together with the core indicators defined in national M&E plans, this list is a good starting point for which variables to prioritize. This also means that dashboards can give an overview of data quality issues and more in-depth information for certain key variables, but users must still be [trained](#minimum-standards-for-data-quality) in how to use other data quality functionality. There should also be [SOPs](#sop-for-data-quality) outlining what data quality-related activities they should perform routinely.

#### Operational or analytical focus

The second element to consider is to what extent the automated dashboards should be designed to be operational or analytical tools, or a combination. At the district and facility level, where users are directly responsible for entering accurate data in a timely fashion, dashboards can be designed to be more operational. For example, highlighting specific data values flagged as potential outliers, or individual facilities that have not yet reported for the current period. For analysts at national level, needs are more likely to be around assessing whether the data is of an acceptable quality to make informed decisions based on it. So seeing individual outlier values is less relevant, but a measure of what proportion of the reported data values are potential outliers is relevant for the analysis. Analytics can also have an operational focus at higher levels, such as being able to monitor trends or make geographical comparisons of data quality issues so that interventions can be made.

#### Customizing for groups of users

Dashboards should be tailored to and shared with groups of users with similar information needs and roles in relation to data quality. Technically, you can give all users access to a large number of dashboards by using the [sharing](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/configuring-the-system/about-sharing-of-objects.html?h=sharing+master+use) functionality to make them *public* (to all users). However, even if a set of public dashboards covers all key aspects of data quality, users are less likely to find and review the information in a set of dashboards if only a small subset of this information is relevant to them. Key groups of users should therefore be identified for which tailored, automated analytics can be developed in the form of dashboards.

Two dimensions are key in defining these groups of users: the level of the health system at which users are based (national, district, facility, and so on), and the health area(s) for which they work. The two are closely related, because users at higher levels are typically more specialized in terms of health area or program, while users at lower levels have broader responsibilities. For example, in a small facility, one or two people might be responsible for data and reporting for all health services. In the district, there could be people responsible for the cross-cutting HMIS reporting as well as more specialized focal points for specific programs. At national level, each health program might have a team of data analysts.

When considering what user groups to target in terms of DHIS2 data quality dashboard requirements, keep in mind that individual users can be part of multiple groups of users, both in their actual work and technically in terms of user groups in DHIS2. For example, if two data quality dashboards have been developed specifically for monitoring malaria data quality and to provide key data quality metrics for districts, users working in a district that are also responsible for malaria should have access to both dashboards (that is, be part of both "district users" and "malaria programme users" groups). Assuming *relative* organisation units and [*relative* periods](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/understanding-the-data-model/about-data-dimensions.html?h=relative+master+use#relative-periods) are used according to best practice for visualization and dashboard design, the same dashboards can often be re-used both at national and sub-national level. The exception is at the facility level, because any analysis involving comparisons across multiple organisation units will not work well for facility users.

#### Data quality dashboard examples

As references to how DHIS2 data quality functionality can be implemented, example data quality dashboards are available in the integrated HMIS demo database environment maintained by the HISP Centre. \[PLACEHOLDER: link to demo instance with updated DQ configuration\] These dashboards generally follow the data quality principles outlined in the [data quality principles](data-quality-01-principles.md) section and the [WHO DQA framework](https://www.who.int/data/data-collection-tools/health-service-data/data-quality-assurance-dqa). However, because the focus is on *routine* (monthly) monitoring, they do not include the data quality checks around denominator consistency and external consistency (for example with household surveys). These change at most annually under normal circumstances. The configured data quality metrics add up correctly in months, quarters and years (see the [analysis section](data-quality-03-analysis.md)).

Apart from external consistency checks, the dashboard examples provide metrics on each of the key data quality dimensions:

-   completeness and timeliness of data, at the data set and data element level

-   consistency between related data

-   consistency over time (outlier detection)

Four indicators are used in the example dashboards, based on the core indicators recommended in the [WHO DQA framework](https://www.who.int/data/data-collection-tools/health-service-data/data-quality-assurance-dqa) (the fifth core indicator, TB notifications, is not included in the initial version of the dashboards because of limitations of the data available in the HMIS demo database).

##### National to district level

The dashboard **DQ - Data Quality Core** is available in the HMIS demo database. \[PLACEHOLDER: link and login details for updated demo instance\]

The dashboard is best reviewed by logging in to DHIS2. This section gives a summary of its key components.

**Completeness**

*Line charts* showing the 12-month trend for the core indicators:

-   Reporting completeness (per data set)

-   Facilities reporting consistently the previous 12 months

*Single value charts* for each core indicator, for the last month:

-   Data element completeness

-   Facilities reporting consistently the previous 12 months

*Tables* with key completeness/timeliness metrics for the last month, comparing organisation units (at the user's level and below). One table is included for each core indicator. The tables use a customized legend set to color cells according to completeness.

![Malaria completeness by province](resources/images/dqimp_image7.png){ .center width=75% }

**Consistency of related data**

*Scatterplots* showing the core variables against a related variable, across multiple organisation units (one level below the user). Outlier detection is enabled and highlights organisation units flagged by the modified z-score method with a threshold of 3.

![Malaria cases confirmed and treated](resources/images/dqimp_image13.png){ .center width=65% }

*Dropout rates* (for variables where applicable) over the last 12 months, presented with a column chart sorted from low to high with negative values highlighted and a corresponding table listing the organisation units with negative values.

**Consistency over time**

*Year-over-year charts* for each variable, showing the monthly values for the current year and the preceding 5 years.

![Year-over-year chart of ANC 1st visits](resources/images/dqimp_image11.png){ .center width=65% }

*Value excluding outliers* for each of the four variables:

-   Single value charts for the last month

-   Table with values for the last 12 months, with legend set applied

![Core indicators excluding outliers](resources/images/dqimp_image8.png)

*Outlier tables* listing the largest outlier values for each of the variables in the last 3 months, for organisation units below the user's level.

![Largest outliers by facility](resources/images/dqimp_image4.png)

##### Facility level

A facility-level version of the **DQ - Data Quality Core** dashboard is also available in the HMIS demo database. \[PLACEHOLDER: link and login details for updated demo instance\]

The dashboard is best reviewed by logging in to DHIS2. This section gives a summary of its key components.

**Completeness**

*Tables* with key completeness/timeliness metrics for the last 12 months (one table for each core indicator), showing:

-   Data set expected reports: 1 if the facility is supposed to report, 0 otherwise

-   Data set actual reports: 1 if the facility has marked the data set as complete, 0 otherwise

-   Data set actual reports on time: 1 if the facility has marked the data set as complete before the reporting deadline, 0 otherwise

-   Variable value (for example ANC 1st visits): the actual data value, to directly assess the data element completeness

The tables use a customized legend set to highlight values of 0, but in a neutral color, because some facilities are not expected to report on all key variables.

![Facility reporting completeness](resources/images/dqimp_image5.png)

**Consistency of related data**

*Dropout rates* (for variables where applicable) over the last 12 months, presented as a single column chart with negative values highlighted and a corresponding table listing the organisation units with negative values.

![DPT 1 to DPT 3 dropout rate](resources/images/dqimp_image12.png){ .center width=55% }

**Consistency over time**

*Year-over-year charts* for each variable, showing the monthly values for the current year and the preceding 5 years.

![Year-over-year chart of DPT 3](resources/images/dqimp_image9.png){ .center width=55% }

*Outlier tables* listing the largest outlier values for each of the variables in the last 12 months, for the user's organisation unit.

![Facility outliers for core variables](resources/images/dqimp_image10.png)

*Charts comparing reported values with the calculated outlier threshold* for each of the variables in the last 12 months for the user's organisation unit.

![ANC 1st visits and outlier threshold](resources/images/dqimp_image14.png){ .center width=80% }

#### Dashboards from WHO toolkits

As part of the health data toolkits, data quality dashboards are being included for specific health programs. These are valuable resources that should be reviewed when implementing data quality dashboards for each respective area. For example, the [Malaria data quality dashboard](https://docs.dhis2.org/en/topics/metadata/malaria/malaria-hmis/design.html#malaria-data-quality-dashboard) has been published and is available in the HMIS demo database, and data quality dashboards for other health programs are being added to the respective toolkits over time.

### Validation rule notifications

Dashboards are the main way of providing automated data quality analysis to users. However, validation rule notifications can also be used for this purpose, and can be a useful complement if configured correctly. Depending on how DHIS2 is configured, you can configure validation rule notifications so that users receive messages within DHIS2, by email, or by SMS if a certain logical test is true. For data quality, this means that a value is above a certain threshold so that it is flagged as a potential outlier.

Implementation of this functionality needs to be managed carefully, because sending too many messages can make people stop paying attention. This is particularly true if notifications:

-   are sent to people for whom the message is not relevant (that is, they have no responsibility for checking/correcting the potential error)

-   include too many false positives (that is, values that turn out not to be data quality errors)

-   are not significant enough to warrant sending out a dedicated message

Validation rule notifications should therefore be used with caution for data quality monitoring, and are best suited for very high priority variables for which there have been consistent problems with data quality.

### Reference: data quality metrics

The data quality metrics and analytics that can be provided as automated analysis through dashboards or push notifications are described in detail in the [analysis section](data-quality-03-analysis.md). In summary, for a single variable: data set completeness and timeliness, data element completeness, facilities consistently reporting, scatterplots and dropout rates against related variables, year-over-year charts, outlier tables, the configured outlier metrics (values that are outliers (%), excluding outliers (%), and the outlier threshold itself), counts of outliers and validation rule violations over time (using the Data Quality Workbench), and notifications (DHIS2 message, email or SMS) if values are over the outlier threshold.

## Minimum standards for data quality

DHIS2 has a wide range of functionality for ensuring and assessing data quality. However, much of this requires configuration by the national DHIS2 core team, and it must be made available for end users. Training provided to end users of DHIS2 must include data quality functionality. There must also be SOPs for staff at all levels that clearly state their role in ensuring that data is of good quality. This section outlines what the HISP Centre considers a minimum of configuration and implementation standards for ensuring data quality.

### Data entry configuration

-   Validation rules configured for all data sets currently in use, covering all data elements where logical comparisons can be defined according to validation rule best practices.

    -   Health data toolkits provide a reference with recommended validation rules for several health programs.

-   Data sets that have been used routinely for at least one year with reasonable reporting completeness should be considered for generation of min-max values.

    -   Methods other than the built-in **min-max value generation** feature should be used.

### Dashboards and indicators

-   Data quality indicators should be configured for (at least) high-priority MoH/health program indicators, using the [Data Quality Configuration Tool](data-quality-03-analysis.md#data-quality-configuration-tool) or manual configuration:

    -   Data element completeness

    -   Facilities consistently reporting

    -   Values that are outliers / data excluding outliers

-   Data quality dashboards should be developed and made available to all users, according to their data quality analysis needs

    -   Data quality dashboards from health data toolkits should be reviewed as reference

### User roles and access

-   Users should have access to the core **Data quality** app, and other data quality apps that are installed or configured (for example the Data Quality Annual Report app). This includes:

    -   All users responsible for entering and validating data

    -   All users with data analysis access, unless when there are clear arguments otherwise

### Other configuration

-   [Data Quality Annual Report app](https://apps.dhis2.org/app/73f87a14-d71c-40b8-8363-0d956745ba06) installed and configured to support annual data quality reviews

-   Validation rule notification considered (implementing this is *not* considered part of a minimum data quality standard, but should be considered on a case-by-case basis)

    -   Notification options (email and/or SMS) configured if using validation rule notifications

### Training and job aids

-   Training curriculum and material for staff using DHIS2 should cover use of data quality functionality

-   Job aids, user manuals and other resources available to users should cover data quality functionality

### Standard operating procedures

-   SOPs for data quality should be defined and available to users

    -   This could be a dedicated SOP for data quality, or data quality could be embedded in SOPs for data collection and/or data analysis

## SOP for data quality

SOPs covering data quality should be available for users working with data at all levels of the health systems. The SOPs should outline *who* would do *what*, *when*, and *how* it should be done. This means that the key roles related to data quality must be defined, and the responsibilities of each role. Examples of data quality-related activities that should be described include:

-   What actions should be taken if validation rule or min/max violations occur during data entry?

-   When should data be reported by, and when should it be reviewed by?

-   What are the steps that should be taken by different levels of the health system to review the data?

-   What should be done when an incorrect value or outlier is identified at different levels?

Data quality SOPs have to be developed according to the context and established procedures in each implementation. However, you can use [this data quality SOP template](https://docs.google.com/document/d/1w9bhvCEgewrKLSNsizfpPBoAv2WCd3aM9wzbt3x4yHE/edit?usp=sharing) as a starting point for a country-specific version.


## Key maintenance operations

For the data quality functionality described here to work as intended, certain underlying functionality must also be configured.

### Scheduling

The [configured data quality metrics](data-quality-03-analysis.md#configured-data-quality-metrics) use predictors that store an outlier threshold and per-facility flags (outliers, consistency, and "reported"). The outlier predictor reads the threshold of the same period, so the thresholds must be calculated first. Three scheduled jobs are therefore involved:

> **Warning**
>
> On DHIS2 v43 (2.43.0 to at least 2.43.3), a predictor job or a predictor group run with several predictors stops after the first predictor that writes values, and the job still ends as completed ([DHIS2-22657](https://dhis2.atlassian.net/browse/DHIS2-22657)). On v43, run the predictors one at a time: create one job for each predictor, give each job a different schedule, and put the jobs in a job queue. Check the progress of each job for errors. DHIS2 v41 and v42 are not affected.

1. The *threshold job*, a predictor job for the threshold predictors. The Data Quality Configuration Tool adds them to the predictor group **DQ - Data quality predictors (thresholds)**. Set the relative start of the job to -365 days. Each run then recalculates the thresholds of the last 11 to 12 complete months.
2. The *flags job*, a predictor job for the flag predictors (outliers, reported in all, reported in any, and reported), which must run *after* the threshold job. The tool adds these predictors to the predictor group **DQ - Data quality predictors (flags)**. Set the relative start so that the window covers the periods where data are still being entered or edited. For example, with -122 days each run recalculates the last three to four complete months, depending on the day of the month: a run on 16 December recalculates September, October and November, and a run on 1 December recalculates August to November. All the flag predictors are in this one group, whatever the period type of their data set. If any of the configured data sets is quarterly, the window must include the last complete quarter: use -183 days.
3. The *analytics table job*, which must run *after* the threshold job and the flags job, so that the new thresholds and flags are in analytics (and the indicator values that depend on them are updated).

```mermaid
flowchart LR
    subgraph queue["Nightly job queue"]
        direction LR
        T["Threshold job<br/>Predictor group: DQ - Data quality predictors (thresholds)<br/>Relative start: -365 days"]
        F["Flags job<br/>Predictor group: DQ - Data quality predictors (flags)<br/>Relative start: for example -122 days"]
        A["Analytics table job"]
        T -- "The outlier flags read the thresholds" --> F
        F -- "The indicators read the flags" --> A
    end
```

A predictor job calculates only the periods that start on or after its start date (today plus the relative start) and end on or before today. A longer window recalculates more past periods each night, so the job takes longer. Values for periods outside the window are not recalculated, even if the data change (see the [practical considerations](data-quality-03-analysis.md#practical-considerations)). The run time was measured with two configurations at about 8,800 facilities. Scaled up from that measurement, the nightly predictor run for about 20 configurations at 13,000 facilities takes roughly 30 to 40 minutes. This estimate has not been confirmed at that scale.

You schedule predictors in the [Scheduler app](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/maintaining-the-system/scheduling.html#scheduling). To make sure that each job starts only after the previous job is finished, put the jobs in a *job queue*. A job queue runs its jobs in a fixed order: it starts the first job at the scheduled time, and starts each of the next jobs when the previous one has finished without failing. A typical queue runs at night and contains the threshold job first, the flags job second and the analytics table job last, so that the thresholds and flags for the new month are in place in analytics the next morning. To create a queue, click **New queue** in the Scheduler app, and add the jobs to **Jobs in this queue** in the order they must run.

DHIS2 does not accept two jobs of the same type with the same schedule (error E7000). This applies to all versions. Give each predictor job its own schedule before you add it to the queue. In a queue, only the first job keeps its schedule: DHIS2 removes the schedule of the other jobs.

If a job in the queue fails, DHIS2 does not run the jobs after it, including the analytics table job. With one job for each predictor (v43), one failing predictor therefore stops all the predictors after it. Check the progress of the jobs in the Scheduler app, especially when analytics has not been updated.

Scheduled predictor jobs write values for all organisation units. When you run predictors yourself, for example to calculate values for past periods, they write values only within your data capture organisation units and the units below them. Use a user that is assigned to the top of the organisation unit hierarchy.

![Job queue in the Scheduler app](resources/images/dq_scheduler_queue_form.png){ .center width=65% }

If you use validation rule notifications, add the *monitoring* job that evaluates validation rules to the end of the queue.

The analytics table job also has an outlier step. By default, after it updates the aggregate analytics tables, the job also generates the outlier data that the [outlier tables](data-quality-03-analysis.md#outlier-tables) in Data Visualizer use. (Outlier detection in the Data Quality app reads the raw data values and does not depend on this step.) On large databases, this step can take roughly as long as the update of the aggregate analytics tables. Include it in the nightly job only when the aggregate analytics update is fast enough that the job still finishes before users start work. Otherwise, skip outliers in the nightly job (with the **Skip outliers** parameter of the analytics table job) and run a separate analytics job with outliers less often, for example once a week.

If the [Data Quality Workbench](https://github.com/dhis2-utils/tool-dq-workbench) is used for monitoring, it is scheduled *outside* DHIS2 (typically as a nightly cron job on the server where it is installed, running its `dq-monitor` command). Like the predictor jobs, its output consists of data values that only become visible in analytics after the next analytics table update, so its runs should also be timed to finish before the analytics job.

> **Note**
>
> Legacy predictor-based configurations (see the note in the [analysis section](data-quality-03-analysis.md#practical-considerations)) need the same order: the threshold predictors first, the other predictors after them, and the analytics job last. Put all the jobs in one job queue.

#### Calculate values for past periods

A new configuration has no stored flags for past periods. This is also true for a configuration that the Data Quality Configuration Tool has updated with **Update configuration**. Until you run the predictors for past periods, the outlier and consistency metrics show no value or a partial value for past months, quarters and years. Completeness based on a "reported" flag (any disaggregation) shows 0% for these periods where reports were expected. The nightly jobs fill only their own window.

When you run predictors yourself, they write values only within your data capture organisation units and the units below them. Use a user that is assigned to the top of the organisation unit hierarchy, or some facilities get no values.

> **Warning**
>
> A long one-off predictor run can overload a national server. Do not run several years in one run.
>
> On DHIS2 v43 (2.43.0 to at least 2.43.3), a predictor group run with several predictors stops after the first predictor that writes values, and still reports success ([DHIS2-22657](https://dhis2.atlassian.net/browse/DHIS2-22657)). On v43, run each predictor of the group on its own, for example with `POST /api/predictors/{id}/run?startDate=...&endDate=...`, or with one job for each predictor. DHIS2 v41 and v42 are not affected.

1. Run the threshold predictor group for one year, at a time when few users work on the server (for example at night or at the weekend).
2. Check the number of predictions that the run reports. If it is 0 or much lower than expected, find the cause before you continue.
3. Run the flags predictor group for the same year, and check the number of predictions again.
4. Do steps 1 to 3 again for each earlier year, as far back as you need annual figures.
5. Run the analytics table job.

You can run a predictor group for a date range in the Data Administration app, or with the API: `POST /api/predictorGroups/{id}/run?startDate=...&endDate=...`.

### Email and SMS notifications settings

By default, DHIS2 sends all messages as internal DHIS2 messages, whether they are direct messages sent by users, validation notifications, or system notifications. To also forward these messages by email or SMS, DHIS2 must be configured for this, and each user must enable email or SMS notifications.

#### Email configuration

For DHIS2 to send email notifications, you must configure an SMTP server in the [system settings](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/configuring-the-system/system-settings.html#system_email_settings). Any mail provider offering an SMTP service can in principle be used for this. The [tutorial on setting up email on a server](https://docs.dhis2.org/en/topics/tutorials/setting-up-email.html?h=smtp+tutorials#setting-up-email-on-a-server) explains how to configure an email service on the DHIS2 host server.

#### SMS configuration

For DHIS2 to send (and receive) SMS messages, you must configure an [SMS gateway](https://en.wikipedia.org/wiki/SMS_gateway). The guide on [using gateways for SMS reporting](https://docs.dhis2.org/en/manage/performing-system-administration/dhis-core-version-master/using-gateways-for-sms-reporting.html#sms_report_android_gateway) discusses alternative options for SMS gateways for DHIS2. [Using an Android device as a gateway](https://docs.dhis2.org/en/manage/performing-system-administration/dhis-core-version-master/using-gateways-for-sms-reporting.html#sms_report_android_gateway) is technically possible, but only recommended for testing and small-scale pilots. [Dedicated SMS gateways](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/maintaining-the-system/configure-sms.html#sms-configuration-gateways) are typically offered by commercial providers or mobile operators (for a fee), and these service providers give you the parameters needed to configure the gateway.



#### Enabling and disabling notifications

Each user chooses whether to forward DHIS2 messages to SMS or email (if these have been configured as described in the previous sections). To do this, open **User settings** from the DHIS2 menu bar, and turn each option for SMS and email on or off. Set an option to **Yes** to enable it.

![Profile menu](resources/images/dqimp_image6.png){ .center width=55% }

![Notification settings](resources/images/dqimp_image3.png){ .center width=50% }