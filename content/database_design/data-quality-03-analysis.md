# Assessing data quality

DHIS2 has a wide range of functions for assessing data quality, available across different apps and functions, and this section gives an overview of this functionality. It is structured according to three types of data quality metrics:

* Completeness and timeliness of data
* Consistency of data across related variables
* Consistency of data over time

Some of this functionality works without any configuration beyond the data sets and data elements themselves (for example reporting rates, scatter plots, and outlier tables), while other metrics require dedicated metadata to be configured for each variable that is assessed. The guidance in this section assumes DHIS2 v41 or later.

## Configured data quality metrics

Three important data quality metrics require dedicated metadata to be configured for each variable (data element) you want to assess:

* *Data element completeness (%)*: the proportion of expected values for a data element that have actually been reported.
* *Facilities consistently reporting (%)*: the proportion of facilities reporting a data element every month over a defined set of periods (such as 12 months), out of those reporting in any month of the same periods.
* *Outlier metrics*: the proportion of reported values that are statistical outliers, the value excluding outliers as a percentage of the total value, and the outlier values themselves.

Several of these metrics depend on a condition per facility and period: did this facility report this month, did it report in all of the last 12 months, is its value above its outlier threshold? Analytics cannot evaluate such a condition for each facility and then add up the results correctly in quarters and years. For this reason, [predictors](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/configuring-the-system/metadata-metadata-management-app.html#mm_manage_predictor) evaluate the condition for each facility and period, and store the result as a data value (a *flag*). The indicators then count or sum the stored flags in analytics, like any other data. Because each flag belongs to one facility and one period, the metrics add up correctly in any longer period.

For an aggregate data element collected in DHIS2, you can therefore define these data quality metrics and use them for analysis of data quality:

| Metric | What it measures | Metadata needed |
|---|---|---|
| Data element completeness (%) | 100 × (values reported) / (expected reports) | 1 indicator |
| Facilities consistently reporting (%) | 100 × (facilities reporting in *all* of the last 12 months) / (facilities reporting in *any* of them) | 1 indicator, 2 predictors, 2 data elements |
| Values that are outliers (%) | 100 × (values above the outlier threshold) / (values reported) | 3 indicators, 2 predictors, 2 data elements (shared) |
| Excluding outliers (%) | 100 × (sum of non-outlier values) / (sum of values reported) | (shared with the previous row) |
| Outlier values | The reported value when it is above the outlier threshold, blank otherwise | (shared with the previous rows) |

This adds up to 5 indicators, 4 predictors and 4 data elements per assessed data element. If "reported" means that the facility reported *any* disaggregation of the data element, or if one disaggregation is used as a proxy for completeness, one more predictor and data element store a "reported" flag (see [disaggregations](#configuring-the-numerator-values-received)).

The following placeholders are used in the expressions in this guide:

| Placeholder | Object | Predictor generator (stored value) |
|---|---|---|
| `DE` | The assessed data element. To assess one disaggregation, use `DE.COC` (data element and category option combination). | (reported data) |
| `THR` | Outlier threshold | Median/MAD or mean/SD of the previous 12 months (see [configuring the threshold predictor](#configuring-the-threshold-predictor)) |
| `OUTLIERS` | Outlier values | `if(isNotNull(#{THR}) && #{DE} > #{THR}, #{DE}, 0)` |
| `CONS_ALL` | Reported in all of the last 12 months | `if(sum(if(isNotNull(#{DE}), 1, 0)) == 12, 1, 0)` |
| `CONS_ANY` | Reported in any of the last 12 months | `if(isNotNull(sum(#{DE})), 1, 0)` |
| `REPORTED` | Facility reported a value (any disaggregation) | `if(isNotNull(#{DE}), 1, 0)` |

Each object except `DE` is a data element with a predictor that writes to it. In expressions, write `#{THR}` and so on, with the UID of the data element.

All the predictors use these settings:

* *Period type*: the period type of the data set (Monthly or Quarterly).
* *Organisation unit levels*: the level at which data is collected (typically Facility). *Organisation units providing data*: include the level's descendants (`DESCENDANTS`). At the data collection level, this gives the same result as "at selected level(s) only" (`SELECTED`), but `SELECTED` writes no values in DHIS2 2.43.0 to 2.43.2.1 ([DHIS2-21966](https://dhis2.atlassian.net/browse/DHIS2-21966)).
* *Annual sample count* and *sequential skip count*: 0. The *sequential sample count* is 12 for the threshold and the two consistency predictors (previous 12 months), and 0 for the outlier and "reported" predictors (the current month only).
* *Missing value strategy*: **Skip if all values are missing**. The modified Z-score threshold is the exception (see [configuring the threshold predictor](#configuring-the-threshold-predictor)).
* *Output category option combination*: default.

The output data elements are aggregate data elements with value type Number (the threshold: Positive or zero integer), aggregation type Sum, and the default category combination. Do not store zero values (**Store zero data values** off): a predictor result of 0 is then not stored, so a flag exists only where the condition is true. Predictors can write to data elements that are in no data set. However, we recommend adding the output data elements to a data set of their own, one for each period type, for example "DQ - flags (monthly)", that is not used for data entry. Do not add them to the data set of the source data element, because they then appear in its data entry form. The Data Quality Configuration Tool does not create this data set yet, so add the output data elements to it yourself.

The indicators in this guide have a common approach for presenting missing data:

* Blank when the metric has no denominator (for example, no expected reports or no reported values)
* 0 when the denominator has a value and nothing is stored for the numerator. The numerators use `firstNonNull(..., 0)` for this. The exception is *Outlier values*: it has no real denominator, and it is blank where nothing is stored.

For example, a facility that did not report shows no value for the outlier metrics rather than a misleading 0% or 100%. A facility that reported, but has no threshold yet (its first months of reporting), counts as reported with no outlier. A facility that reported in some of the last 12 months, but not in all, counts as not consistent. This includes facilities in their first year of reporting.

### Data Quality Configuration Tool

The following sections document the expressions for each metric in full, and you can configure them by hand in the Maintenance app or, in v43, the Metadata Management app. However, the recommended way to set up these metrics is the [Data Quality Configuration Tool](https://github.com/dhis2-utils/tool-dq-helper), a DHIS2 app. As with any tool that creates metadata in bulk, try it on a development instance before you use it in production. From a single form, the tool generates, previews, and imports the complete set of metadata for a chosen data element (or one of its disaggregations), with consistent naming, descriptions, and metadata groups. It checks for naming conflicts before it creates anything. It also tracks what it has created, so that you can later review, edit (outlier threshold), or remove configurations cleanly.

![Add new configuration](resources/images/dq_tool_addnew.png)

![Existing configurations](resources/images/dq_tool_configuration.png)

For installation and step-by-step instructions, see the [user documentation of the Data Quality Configuration Tool](https://github.com/dhis2-utils/tool-dq-helper/blob/main/docs/user/tool-dq-helper.md). This guide focuses on the *principles and expressions* behind the metrics, which apply whether the tool generates the metadata or you configure it manually.

### Practical considerations

* Scheduling: the predictors must run before the analytics job, and the threshold predictors must run before the other predictors, because the outlier predictor reads the threshold of the same period. Use two predictor groups (thresholds, then flags) in a nightly job queue before the analytics job. On DHIS2 v43, use one job for each predictor instead. See the [scheduling section](data-quality-04-implementation.md#scheduling) for details, and for how to calculate the flags for past periods.
* Period types: the expressions in this guide are for *monthly* data. The [Data Quality Configuration Tool](#data-quality-configuration-tool) also supports quarterly data sets: the threshold then uses the previous 8 quarters, and consistency uses the last 4 quarters. Weekly and other period types are not supported.
* Longer periods: in a quarter, a year or another period that is longer than the period type of the data, completeness, values that are outliers (%) and consistency show the pooled share of facility-periods. For example, the consistency of a year is the share of facility-months, among the facilities that reported in any of the previous 12 months, where the facility had reported in all 12. *Outlier values* shows the sum of the outlier values in the period.
* Shorter periods: in a period that is shorter than the period type of the data, all the metrics are blank. For example, weeks of monthly data, or months of quarterly data, show no value.
* Zero values: the metrics do not need stored zeros. By default, a data element does not store zero values, so a facility that reports 0 counts as not reported in all the metrics. A country can choose to store zeros for a data element (**Store zero data values**). Stored zeros count as reported in the predictor flags (the consistency flags and the `REPORTED` flag), because the predictors read the stored data values directly. The expressions that count values in analytics (`.aggregationType(COUNT)`) count them only when the data element stores zeros (**Store zero data values**) and the system setting **Include zero data values in analytics tables** is on. For most variables this makes no difference, because facilities either report a positive number or report nothing. But for variables where reporting zero is normal and meaningful (stock-outs, notifiable diseases, HIV cascade variables), the configured metrics shrink to the non-zero-reporting population without any visible sign. See the zero value discussion under [data element completeness](#calculating-data-element-completeness) for the options for such variables.
* Stored values outside the job window: late or edited data change the thresholds and the consistency flags of the following 12 months. The nightly flags job recalculates only the periods within its window. Set the window to cover the periods where data are still being entered or edited (see [scheduling](data-quality-04-implementation.md#scheduling)). Stored outlier and consistency flags for older periods can therefore disagree with the current data and thresholds. If figures for older periods matter, for example in an annual review, run the predictors again for those periods. After you correct data of one year, run that year and the next year, because the thresholds and consistency flags read the previous 12 months. When a run gives 0 or no value where a value was stored before, DHIS2 deletes the stored value, and analytics no longer counts it.
* Storage: each configuration stores 3 to 4 values on average per facility-month with reported data, thresholds included. The "reported in any" flag continues for 12 months after the last report of a facility.
* Attribute option combinations: if the data set has an attribute combination (for example implementing partner), the predictors run for each attribute option combination, and the stored values keep it. The flags are therefore calculated for each option, and the outlier threshold of each option comes from the data of that option only. The total across options is the pooled share of facility-option-periods. Expected reports also count each organisation unit once for each attribute option assigned to it, so completeness stays consistent. DHIS2 counts expected reports for an option only at the organisation units that its category options are assigned to directly. If data are reported for an option at an organisation unit without expected reports for it, completeness can be above 100%.
* Analytics backend: the indicators use no `subExpression()`, so they also work with the Doris analytics backend.
* Breakdown by category: the stored flags use the default category combination. Do not break the metrics down by the categories of the source data element, for example by age group. A query that combines completeness or expected reports with such a category fails with error E7154 ("Invalid reference. Analytics tables may be outdated"), so a pivot table with all the metrics fails as a whole. The other indicators return values that have no meaning for each category option: no value, 0%, or 100% for excluding outliers (%). To monitor one disaggregation, configure the metrics for that category option combination. A breakdown by attribute option combination works.
* Aggregation levels: the metrics do not support data elements with aggregation levels. The predictors add up the values of all organisation units below the configured level, but analytics shows the data element at each level from the values stored at that level only. The indicators then mix two different aggregations, and are blank above the configured level.
* Moved or closed facilities: the predictors write and delete values only for organisation units at the configured level. If a facility moves to another level, its stored thresholds and flags stay and keep counting in the totals above it. Delete them, or run the predictors before the move.
* Choose variables deliberately: even though the configuration burden is modest if using the configuration tool, each assessed variable still adds metadata and stored values to the system. Configure the metrics for core indicators, as discussed in the [implementation section](data-quality-04-implementation.md).

> **Note**
>
> This note is about configurations made with earlier guidance or earlier versions of the Data Quality Configuration Tool. There are two kinds.
>
> *Chains of predictors.* Earlier versions of this guide (and of the configuration tool) implemented these metrics with chains of up to 8 predictors and 8 intermediate data elements per variable. The method in this guide is close to these configurations: the "outliers", "reported in all", "reported in any" and (for disaggregated totals) "any disaggregation" predictors match the `OUTLIERS`, `CONS_ALL`, `CONS_ANY` and `REPORTED` predictors. Old configurations often have two defects:
>
> * Predictors with organisation units providing data set to "at selected level(s) only" (`SELECTED`) stop producing values in DHIS2 2.43.0 to 2.43.2.1 ([DHIS2-21966](https://dhis2.atlassian.net/browse/DHIS2-21966)). After an upgrade, the outlier thresholds continue, but consistency, the outlier counts and disaggregated completeness stop for new periods. Values written before the upgrade remain. Change the predictors to include descendants (`DESCENDANTS`).
> * The outlier generator `if(#{DE} > #{THR}, #{DE}, 0)` has no `isNotNull(#{THR})` check. In a predictor, a missing threshold counts as 0, so every value in the first months of a facility, before it has a threshold, is stored as an outlier. Add the check as in the `OUTLIERS` generator.
>
> You can adopt the existing objects by hand, which keeps their stored history: correct the two defects, point the indicators at the predictors with the expressions in this guide, and then remove the intermediate objects that nothing uses any more. Stored outliers from before the change still follow the old threshold method, until you run the predictors again for those periods. The Data Quality Configuration Tool does not convert these configurations. For the steps, see the [user documentation of the Data Quality Configuration Tool](https://github.com/dhis2-utils/tool-dq-helper/blob/main/docs/user/tool-dq-helper.md).
>
> *Indicators calculated at query time.* Some configurations calculate the metrics in the indicators, with `subExpression()` and `periodOffset()`, often with a `[days]` period guard. In quarters and years, most of these metrics show wrong values or no value. To convert them, use **Update configuration** in the Data Quality Configuration Tool, which marks these configurations **Outdated configuration**, or change them by hand. The update adds the flag predictors and data elements, and rewrites the indicators with the expressions in this guide. The indicators keep their names and UIDs. Then [calculate the flags for past periods](data-quality-04-implementation.md#calculate-values-for-past-periods). The monthly values also change a little:
>
> * Consistency counts facilities in their first year of reporting as not consistent. Before, they had no value.
> * Values that are outliers (%) and excluding outliers (%) include the values of facilities that have no threshold yet. This makes the share of outliers a little lower where facilities are new.
> * The indicators show 0% instead of no value where the denominator has a value and nothing is stored for the numerator.

## Completeness and timeliness

*Completeness* of reporting gives an indication of how much of the expected data has actually been reported. In DHIS2, most of the completeness checks are based on assessing the _data set_ completeness, that is, how many data sets (forms) have been submitted by organisation unit and period. The timeliness calculation is based on a per-data-set setting, **Number of days after period to qualify for on time submission** (see [configuring data set timeliness](#configuring-data-set-timeliness)).

The built-in functionality for completeness and timeliness in DHIS2, for example in the Data Visualizer, Reports, and Maps apps, refers to *data set reporting rates*. However, you can also configure DHIS2 to assess the proportion of facilities that are _consistently reporting_, as well as the *completeness of individual data elements*.

### Data set completeness and timeliness

You can review data set completeness and timeliness in the Reports app as well as in the core visualization apps (Data Visualizer and Maps). In the core visualization apps, you can review completeness and timeliness in more detail across multiple organisation units and periods.


#### Using Data Visualizer

In Data Visualizer you can review the same data set completeness and timeliness measures. You can combine multiple data sets, periods, and organisation units, and combine completeness metrics with other data (such as health service delivery data) in the same chart or table. Ideally, such visualizations are pre-made and placed on dashboards for users to review routinely, but it is useful for a subset of users to know how to create them.

In Data Visualizer, open the **Data** dimension and choose **Data sets** as the **Data Type**. You can then choose the data set and metric (reporting rate, reporting rate on time, actual reports, actual reports on time, expected reports) to use in the visualization.

![Data sets data type in Data Visualizer](resources/images/dq_image94.png){ .center width=70% }

To compare service data with completeness, create a combination chart with the service data as columns and the reporting rate as a line on a second axis (set under **Options** > **Series**). The following chart compares BCG doses given with the reporting rate of the immunization data set:

![BCG doses given with immunisation reporting rate](resources/images/dq_image52.png)

Several districts have reporting rates below 80%, so the service data shown might not represent the actual situation. Verify this with a more detailed analysis of the facilities that affect the value, or with data element completeness.

You can also create a pivot table that compares completeness and timeliness over several data sets, periods, and organisation units as follows:

* Choose **Pivot table** as the visualization type.
* In the **Data** dimension, set the data type to **Data sets** and choose the metrics you want to compare.

![Reporting rate metrics in Data Visualizer](resources/images/dq_image14.png)

* Choose your periods and organisation units.
* Modify the layout, for example with data and periods as columns and organisation units as rows, and click **Update**.

![Pivot table layout](resources/images/dq_image107.png){ .center width=70% }

![Reporting rates by district](resources/images/dq_image57.png)

You can use the same selections with other visualization types. For example, use a line chart of reporting rates over the last 12 months to monitor trends.


#### Using the Reports app

To review completeness and timeliness in the **Reports** app, open the app and click **Get Report** under **Reporting Rate Summary**.

![Reporting Rate Summary in the Reports app](resources/images/dq_image42.png)

Choose your inputs:

1. The organisation unit you want to review. Choose the parent organisation unit. The report includes all of its children, along with the overall result for the chosen organisation unit.
2. The data set you want to review.
3. The reporting period type, followed by the period itself.

![Reporting Rate Summary options](resources/images/dq_image96.png)

Under **Show more options**, you can filter the report using an organisation unit group set. Click **Get report** to produce the report.

![Reporting Rate Summary output](resources/images/dq_image13.png){ .center width=70% }

The report has the following columns:

1. Name: the name of the organisation unit
2. Actual reports: the number of reports within the selected period that were marked as complete
3. Expected reports: the number of expected reports within the period, calculated from the data set's organisation unit assignment
4. Reporting rate: actual reports / expected reports × 100%
5. Actual reports on time: the number of reports marked as complete within the timeframe defined as "on time" for the selected data set
6. Reporting rate on time: actual reports on time / expected reports × 100%


#### Configuring data set completeness

Data set completeness is based on the organisation unit assignment of your data set, which determines the value for expected reports based on the periodicity of the data set. You configure this in the **Metadata Management** app (in v41 and v42, the **Maintenance** app). In the menu, go to **Data sets** > **Data set**, and choose the data set. Then go to the **Organisation units** section of the form.

![Data set organisation units in Metadata Management](resources/images/dq_mm_dataset_orgunits.png){ .center width=95% }

You can assign your data set to organisation units by choosing them one by one, or by using levels or groups.

Make sure that the data set is *not* assigned to any organisation units that are not expected to report on it. Otherwise, the number of expected reports is consistently incorrect. For example, if a monthly data set is assigned to 185 organisation units but only 160 of them actually provide the service and report, completeness can never exceed 160/185 = 86% in any given month. Conversely, de-assigning organisation units because they never report even though they should have will give completeness figure that is too high. Correct and up-to-date data set assignment is a prerequisite for meaningful completeness data.

#### Configuring data set timeliness

You also configure the threshold for timely reporting in the data set form in the Metadata Management app. The **Number of days after period to qualify for on time submission** field is in the **Validation and limitations** section.

![Data set timeliness setting](resources/images/dq_mm_dataset_timely_days.png){ .center width=60% }

In this example, the data set is collected monthly and the timeliness is set to 15. This means that the data set must be completed within 15 days after the end of the month to qualify as a timely submission.

### Data element completeness

Data set completeness and timeliness are useful measures to monitor the overall reporting performance of the system. However, several conditions need to be met for the data set completeness to give a representative indication of completeness of the data within the data set:

* Users must remember to mark the data set as complete when data has been entered
* Users must actually enter data in the form before marking it as complete
* Assignment of the data set to organisation units (facilities) must be correct

Often, one or more of these conditions are _not_ met, which means that it is necessary to also do additional analysis of the reporting completeness. This section shows:

* How to analyze the proportion of facilities that _consistently report_ data element values over a time period
* How to analyze completeness of an individual data element

Both are among the [configured data quality metrics](#configured-data-quality-metrics). You can generate the metadata with the Data Quality Configuration Tool or configure it manually as described here.

#### Orgunits consistently reporting

Assessing the proportion of facilities that _consistently report_ over a time period adds another dimension to the understanding of data completeness. When a subset of facilities report intermittently, overall completeness figures can remain stable while the underlying data varies substantially. For example, if in one month a dispensary reports and a district hospital does not, and the next month it is the opposite, the completeness numbers are constant but the reported service data is likely quite different.

This guide defines facilities consistently reporting as: 100 × (facilities reporting *every* period within a time period) / (facilities reporting in *any* period within that time period).

In principle, you can do this check based on the overall data set reporting or on a data element within the data set. This guide shows the latter, because you can assess this at the data set level by looking at the annual data set reporting rate for individual facilities without any configuration.

The metric uses two stored flags, `CONS_ALL` and `CONS_ANY`, and one indicator. Using ANC 1 (first antenatal care visit), collected monthly, as an example:

* Create the two output data elements and predictors, with the [common predictor settings](#configured-data-quality-metrics) and a sequential sample count of 12:

  ```
  CONS_ALL (reported in all of the last 12 months):  if(sum(if(isNotNull(#{DE}), 1, 0)) == 12, 1, 0)
  CONS_ANY (reported in any of the last 12 months):  if(isNotNull(sum(#{DE})), 1, 0)
  ```

* Name, short name, code and description of the indicator according to local naming conventions, for example "ANC 1 - facilities consistently reporting last 12 months (%)"
* The indicator should not be annualized, and the indicator type should be Percentage (factor = 100)
* Numerator and denominator:

```
Numerator:   firstNonNull(#{CONS_ALL}, 0)
Denominator: #{CONS_ANY}
```

The predictors read the 12 months before the period they write to, for each facility. `CONS_ALL` stores 1 if the facility has a value in all 12 months, and `CONS_ANY` stores 1 if it has a value in at least one of them. A facility that has `CONS_ALL` also has `CONS_ANY`, so the numerator can never exceed the denominator. If `DE` has disaggregations, `#{DE}` in a predictor is the total of the facility across all disaggregations, so the same generators work for disaggregated and non-disaggregated data elements. For quarterly data, use `== 4` and a sequential sample count of 4.

How to interpret the values:

* A facility that reported in all of the last 12 months counts 100%; one that reported in only some of them counts 0% towards the aggregated percentage.
* A facility in its first year of reporting (for example, newly opened or newly reporting) counts as not consistent, because it has not reported in all of the last 12 months.
* A facility with no reports at all in the last 12 months is not counted (it is no longer an active reporter, which is better assessed with the completeness metrics).
* In a quarter or a year, the value is the share of facility-months that are consistent, among the facility-months with `CONS_ANY`.

#### Calculating data element completeness

In some DHIS2 implementations, reporting is inconsistent for individual data elements within a data set even when the data set itself is submitted. By default, DHIS2 assesses only the reporting rates of data sets, not of individual data elements. The goal of a data element reporting rate is to assess the reporting consistency of a single variable. This applies to aggregate data elements only.

A reporting rate is: 100 × (number of received values / number of expected values)

To calculate the reporting rate for a data element, you define an indicator with a numerator (values received) and a denominator (expected values), with indicator type Percentage (factor 100). The numerator is always a count of reported values. The recommended denominator is the expected reports of the data set. Alternatives are described under [configuring the denominator](#configuring-the-denominator-expected-values).

#### Configuring the numerator: values received

The numerator is the count of values reported for the data element (or a specific disaggregation of it). There are a few things to consider.

**Zero value storage**

In general, do _not_ store zero values for data elements unless there is a clear reason to do so. This has implications for data element completeness: where zeros are not stored, you cannot tell apart facilities that have 0 to report and facilities that have not reported. One option is to enable zero value storage for the specific data elements being assessed. This is difficult in practice, because data entry users must then know for which fields a 0 is expected. A more practical option is to focus data element completeness on data elements where all or almost all facilities are expected to have a value > 0 to report. Be explicit in the descriptions of the indicator and visualizations that 100% completeness is not necessarily expected.

For data elements where zero values *are* stored (**Store zero data values** enabled) and the aggregation type is **Sum**, there is an additional factor that is often missed. Stored zeros do not reach the *analytics tables* unless the system setting **Include zero data values in analytics tables** (**System Settings** > **Analytics**) is also enabled. This setting is off by default, to limit analytics table size. The configured indicators read analytics, so the expressions that count values (`.aggregationType(COUNT)`) then count *non-zero* values only. A facility that reports 0 then looks the same as a facility that did not report. Completeness can drop dramatically. The outlier metrics change without any visible sign: values that are outliers (%) skips the months with 0. Their values still look plausible, which makes the problem hard to spot. (Data elements with an average aggregation type are not affected; their zeros are always included in analytics. The predictors are also not affected, because they read the stored data values directly. The consistency metric therefore counts a facility that reports 0.)

If you store zeros for such data elements, you can choose between two options:

1. Include zero values in analytics. Turn on the **Include zero data values in analytics tables** system setting, in addition to **Store zero data values** on the data element. All the configured metrics then count zero-reporting facilities correctly, with no additional metadata. The setting is *global*: it applies to every data element that stores zeros, it increases the size of the analytics tables (assess the volume of stored zeros before enabling it on a large instance), it requires an analytics table rebuild to take effect, and it can change the value of any other indicator that distinguishes zero from blank. Because the cost for analytics generation, queries and storage size can increase dramatically if doing this for quite limited benefit, it is generally not recommended.

2. Use the stored `REPORTED` flag instead of `COUNT`, as for [any disaggregation](#configuring-the-numerator-values-received). Predictors read stored data values directly, so zeros are counted. Create the output data element and the predictor with the generator `if(isNotNull(#{DE}), 1, 0)` and the [common predictor settings](#configured-data-quality-metrics). Use `#{REPORTED}` as the completeness numerator and as the denominator of values that are outliers (%). This is local to the variable (two extra objects, in the flags predictor group). It still requires data entry staff to enter the zeros.

A quick way to check whether a variable is affected: compare the completeness numerator's value for a recent month against the number of facilities with a stored value for that month (for example from a stored `REPORTED` flag, or a count of data values through the API). Any material gap means stored zeros are being excluded.

**Disaggregations**

For data elements with disaggregations, you must decide what "reported" means. For example, if a child vaccination data element such as BCG is disaggregated by "< 1 year" and "1+ year", should completeness be based on:

* One specific category option combination (used as a proxy). For example, "reported" means having a value for "BCG doses < 1 year". This makes sense when one disaggregation is clearly the primary one: for BCG, the target group is < 1 year, and many facilities might have nothing to report for 1+ year.
* Any category option combination. For example, "reported" means having a value for either age group. This makes sense when it is the data element as a whole that matters.
* All (or each) category option combinations. For example, "Confirmed malaria cases" disaggregated into < 5 and 5+ years, where facilities can be expected to report both values.

The same consideration applies when data sets are disaggregated with an [attribute option combination](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/understanding-the-data-model/additional-data-dimensions.html), though this is less common.

The following table shows the numerator expressions for each approach. Where there is at most one value per facility and period (no disaggregation, or one category option combination), `.aggregationType(COUNT)` counts the values directly. This is correct in any period: in a quarter, it counts the facility-months with a value. The other approaches need a stored flag, because a facility has more than one value per period and `COUNT` would count each of them. In a predictor, a data element without a category option combination is the total of the facility across all disaggregations. As a result, the `REPORTED` generator `if(isNotNull(#{DE}), 1, 0)` stores 1 for each facility and period with a value in *any* disaggregation.

| Approach | Numerator expression (example UIDs) |
|---|---|
| No disaggregation | `#{TWWbtMMWD51}.aggregationType(COUNT)` |
| Disaggregated: one category option combo as proxy | `#{TWWbtMMWD51.JKuWbG5bWAu}.aggregationType(COUNT)` |
| Disaggregated: any category option combo counts as reported | `#{REPORTED}`, where the `REPORTED` predictor has the generator `if(isNotNull(#{TWWbtMMWD51}), 1, 0)` |
| Disaggregated: all category option combos must have a value | The output data element of a predictor with a generator such as `if(isNotNull(#{TWWbtMMWD51.JKuWbG5bWAu}) && isNotNull(#{TWWbtMMWD51.UIQxmxgioxH}), 1, 0)` |

In the indicator, put the numerator inside `firstNonNull(..., 0)`, for example `firstNonNull(#{TWWbtMMWD51}.aggregationType(COUNT), 0)`. A facility that was expected to report but reported nothing then shows 0%. Without it, the facility shows no value, and pivot tables and maps hide exactly the facilities that did not report.

With the "any category option combo" approach, and with the stored `REPORTED` flag for zero values (option 2 above), the numerator is the stored `REPORTED` flag. Completeness then shows 0% (not blank) for every period with expected reports where the flags have not been calculated. Examples are past periods before you [calculate values for past periods](data-quality-04-implementation.md#calculate-values-for-past-periods), and older periods that are outside the window of the nightly flags job and were never calculated. The `COUNT` numerators count the reported data directly, and are not affected.

`COUNT` counts stored values, not facilities. If a data element without disaggregation also has values in other category option combinations (for example from an earlier category combination), or has values stored above the facility level, these values count too, and completeness can be above 100%. For a disaggregated data element, the `REPORTED` flag counts each facility once.

For a data set with an attribute combination, expected reports count each organisation unit once for each attribute option assigned to it. The `.aggregationType(COUNT)` numerators count values in the same way, and the predictors store one flag for each attribute option combination, so all the numerators match the denominator.

The proxy approach is useful when one disaggregation shows that the form was really filled in, for example a cell that must always have a value. The Data Quality Configuration Tool has a separate option for it ("one disaggregation as proxy"): completeness counts the proxy category option combination, while the outlier and consistency metrics assess the total of the data element. The values that are outliers (%) denominator is then `#{REPORTED}`, the facility-periods where the total was reported. The `COUNT` of the proxy cell would leave out facility-periods where only other cells have a value.

The Data Quality Configuration Tool supports the first three approaches. It does not support "all category option combos must have a value". That approach is seldom right: when zeros are not stored, one empty disaggregation (for example no cases in one age group in a month) makes the whole report count as missing. The generator also has to list every category option combination, so it must be changed when the category combination changes. If you need it, configure the predictor manually like `REPORTED`, with the [common predictor settings](#configured-data-quality-metrics), and use its output data element as the numerator.

#### Configuring the denominator: expected values

Use the *expected reports* of the data set that the data element is part of. This is the same denominator that data set completeness (reporting rates) uses, and it is the denominator that the Data Quality Configuration Tool uses. Expected reports are available in indicator expressions:

```
R{tQc4Gv2Jwco.EXPECTED_REPORTS}
```

The main limitation is that it assumes the data set assignment is correct and kept up to date. Take special care if the same data element is reported through multiple data sets. If the data sets are used in different organisation units, adding up the expected reports of each data set gives a correct denominator. If the same organisation unit might have both data sets assigned, this denominator is not reliable. If you use the expected reports of only one data set, values reported through the other data sets are still counted, and completeness can be far above 100%. The same happens when the data element has values at organisation units that the data set is not assigned to: the values count, but these organisation units have no expected reports.

Two alternatives are possible when you configure the indicator manually:

* *Actual reports* (`R{tQc4Gv2Jwco.ACTUAL_REPORTS}`) instead of expected reports. This assesses the completeness of the data element *among the organisation units that indicated that they reported*, that is, how often a particular data element is filled in within the forms that are actually submitted. The same caution about multiple data sets applies.
* *Organisation units that reported the data element in any of the last 12 months.* This can be a good estimate of expected reports where data set assignment is not accurate: if a facility has reported on a data element previously, it typically provides the service and can be expected to report routinely. Facilities that are _supposed_ to report but have not done so in the last year are not included, so analyze the results together with data set completeness. Use the stored `CONS_ANY` flag of [orgunits consistently reporting](#orgunits-consistently-reporting) as the denominator:

  ```
  #{CONS_ANY}
  ```

#### Ad-hoc analysis of completeness for multiple data elements

The approaches in the previous sections produce indicators that you can use in charts, maps, and tables on dashboards. However, they require new metadata for every variable assessed, so they are best suited for a subset of key data elements.

To get an overview of data element completeness for a large number of data elements within a data set, you can create a pivot table or chart in Data Visualizer:

1. Open **Data Visualizer** and choose **Pivot table** as the visualization type.
2. In the **Data** dimension, choose:
   1. The expected or actual reports for a particular data set
   2. All or some data elements within the same data set, using the **Details only** option for disaggregation
3. Modify the layout, placing periods as columns (for example, last 12 months) and data as rows.

![Pivot table layout](resources/images/dq_image56.png){ .center width=30% }

4. Open **Options** and:
   1. Enable **Row totals**.
   2. In the **Advanced** section, change **Aggregation type** to **Count**.
5. Update the visualization, and optionally sort the total column from high to low (the total for expected reports shows NaN, but stays at the top).

![Reported values by data element](resources/images/dq_image113.png)

The top row now shows the completeness "denominator" (expected or actual reports), and the other rows show the count of reported values for each data element (with disaggregation). This lets you quickly review the completeness of many data elements at once. With the same approach, a bar chart of a single period sorted from high to low gives a quick visual overview.

![Reported values by data element, sorted](resources/images/dq_image50.png){ .center width=65% }

## Consistency of related data

### Scatter plots in Data Visualizer

![Scatter plot of ANC 1 and ANC 4 visits](resources/images/dq_image25.png){ .center width=90% }

This scatter plot compares two related variables (ANC 1 and ANC 4) across facilities for a period. Because the variables are related, most facilities cluster along a common pattern (green). Facilities that deviate substantially from the expected relationship are highlighted as outliers (red). The further a point is from the outlier lines, the more likely there is an underlying issue with one of the two values.

The outlier detection methods available for scatter plots are:

* Interquartile range (IQR)
* Z-score
* Modified z-score

Z-score is included as a well-understood method, but is the least sensitive of the three.

To create a scatter plot in Data Visualizer:

1. Choose the **Scatter** chart type. The layout is partly locked: points are always organisation units, and you must choose one data item for each of the vertical (Y) and horizontal (X) axes.
2. Choose two *related* data items for the two axes, in this example ANC 1 (Y) and ANC 4 (X). Unrelated data items do not produce a useful output.
3. Choose the organisation units (for example, all facilities) and period, and click **Update**.

![Scatter visualization type](resources/images/dq_image26.png){ .center width=80% }

To add outlier detection, open **Options** and go to the **Outliers** tab. Enable **Outlier analysis** and choose the detection method (IQR in this example). Optionally, enable **Extreme lines**, which highlight the most extreme percentiles of the values.

![Outlier options for the scatter plot](resources/images/dq_image41.png){ .center width=75% }

After you update the chart, the outliers are highlighted in red. You can zoom into the cluster by dragging the mouse over the area of interest (**Reset zoom** restores the full view).

![Zooming in on the scatter plot](resources/images/dq_image33.png){ .center width=65% }

When you interpret the chart, review the relationship between the two variables and compare flagged points to the cluster that falls within the model boundaries:

![Outlier in the scatter plot](resources/images/dq_image112.png)

In this example, neither of the two values in the highlighted pairing is extreme on its own (there are higher ANC 1 and higher ANC 4 values elsewhere). However, the *combination* deviates strongly from the pattern of the other facilities: a typical facility with this ANC 4 value has a much lower ANC 1 value. Either value could be incorrect (or the values might be genuinely anomalous), but the deviation is large enough to warrant investigation with the facility.

### Validation rule analysis

Validation rules are integrated into the data entry apps of DHIS2, and you can review them there during data entry as described in the [data entry section](data-quality-02-data-entry.md). You can also review validation rule violations in bulk in the Data Quality app. Rather than checking one organisation unit, period, and data set at a time, you can review violations for many organisation units over any period. Users who do not do data entry can then also analyze and monitor validation rule violations.

When you review validation rules this way, it is best to organize the rules into validation rule groups (see the [data entry section](data-quality-02-data-entry.md)).

To run validation rule analysis, open the **Data Quality** app and click **Run validation** under **Validation Rule Analysis**. Choose your inputs:

* The organisation unit
* Start and end date. The analysis includes the periods that start on or after the start date and end on or before the end date. For example, to review monthly data for June to August 2023, choose 1 June 2023 as the start date and 31 August 2023 as the end date.
* The validation rule group containing the rules to review
* **Send Notifications**: whether to send out any configured validation notifications for the violations found
* **Persist new results**

![Validation rule analysis in the Data Quality app](resources/images/dq_image88.png){ .center width=85% }

Click **Validate** to run the analysis. Reviewing large amounts of data (many organisation units, periods, and rules) takes longer to run. If there are no violations, DHIS2 shows the message "Validation passed successfully". Otherwise, DHIS2 shows the violations in a list:

![Validation rule analysis results](resources/images/dq_image66.png)

Click the info icon in the **Details** column to see the name and description of the violated rule, together with all the data elements in the rule and their values. This usually lets you identify exactly which value is incorrect and requires follow-up.

![Validation violation details](resources/images/dq_image85.png){ .center width=55% }

You can also download the violations (file icons in the top right corner) as a reference list for following up on values over time.

Validation rule analysis provides a *snapshot* of the current issues. To monitor validation rule violations over time (how many there are, whether some geographical areas have more than others, and whether the situation is improving), you can use the [Data Quality Workbench](https://github.com/dhis2-utils/tool-dq-workbench). Its `dq-monitor` command, scheduled on a server, routinely counts violations (and outliers, see [statistical outliers in time series](#statistical-outliers-in-time-series)) by period and organisation unit through the DHIS2 API, and stores the counts in designated data elements. This makes violation trends available for visualizations and data quality dashboards, which is not otherwise possible with validation rules. The tool counts violations per *validation rule group*, and stores the counts against the period of each violation. For this reason, the groups used for monitoring should not mix data elements collected with different period types.

By default, the tool stores each count at the organisation unit where the violation occurred. On DHIS2 v43 and later, DHIS2 rejects the whole import if any of these organisation units is not assigned to the data set of the count data elements, or is closed for the period. Assign that data set to all the organisation units that are monitored, or set an *aggregation level* for the validation rule stage, so that the counts are stored at a higher level, for example the district.

## Consistency over time

### Year-over-year charts

![Year-over-year chart of ANC 1 visits](resources/images/dq_image12.png){ .center width=90% }

A year-over-year (line) chart is used to evaluate consistency over time of a single data item, plotting each year as a separate line over the months of the year. This helps you spot values that break the historical pattern: in this example, January 2023, May 2022, and September 2023 stand out against the trends of their own and previous years. The next step is to drill down in the hierarchy for these periods to find the source of the discrepancies. Year-over-year charts for key variables are well suited for dashboards reviewed routinely.

To create the chart in Data Visualizer:

1. Choose **Year over year (line)** as the visualization type.
2. The layout is fixed: the *category* and *series* are period selections, and data and organisation units are placed in the filter. Because data is filtered, this chart works best with a single data item selected.
3. The **Category** determines the x-axis periods (for example, **Months per year** for January-December, or **Quarters per year** for quarterly). You can use only relative periods.
4. The **Series** determines which years are shown, either as relative periods (this year, last year) or specific years (for example, 2021, 2022, and 2023).
5. Choose the data item and organisation unit in the filter, and click **Update**.

![Year-over-year layout](resources/images/dq_image64.png)

### Statistical outliers in time series

*Outliers* are values that are suspicious and need to be double checked for accuracy, because they differ substantially from the values normally reported by a facility. If extreme outliers are found to be actual incorrect values, edit them following local procedures for editing data values. Outliers *in the time dimension* (a facility reporting a value far from its own history) complement the [scatter plots](#scatter-plots-in-data-visualizer), which identify organisation units that are outliers relative to other organisation units in a single period.

DHIS2 offers several complementary ways of working with outliers in time series:

* Configured outlier metrics (indicators and a threshold, described in the following section) that can be placed on dashboards, used in visualizations alongside other data, and combined with other DHIS2 functionality such as validation rule notifications. These require configuration per variable, and are part of the [configured data quality metrics](#configured-data-quality-metrics).
* The outlier table visualization type in Data Visualizer (from DHIS2 v41), which lists outlier values on a dashboard without any prior configuration.
* Outlier detection in the Data Quality app, for ad-hoc bulk analysis of whole data sets with a choice of statistical methods.
* The [Data Quality Workbench](https://github.com/dhis2-utils/tool-dq-workbench), an external tool that routinely *counts* outliers (and validation rule violations) by period and organisation unit and stores the counts in designated data elements. It counts outliers per data set using a choice of methods (modified z-score, z-score, or min-max violations, plus detection of invalid numeric values). This makes trends in the *number* of outliers available on dashboards for whole data sets. It complements the configured metrics, which give proportions and impact for selected core variables. Outlier counts are stored at the facility where each outlier occurs; there is no aggregation level for outlier stages. On DHIS2 v43 and later, assign the data set of the count data elements to every facility that is monitored. Otherwise DHIS2 rejects the whole import, including counts from other stages that use the same data set.

The configured outlier metrics flag values *above* the threshold (the typical data entry error for count data), while the outlier table and the Data Quality app flag deviation in either direction.

#### Configured outlier metrics

The configured outlier metrics are based on a stored, per-facility *outlier threshold*: a data element computed monthly by a predictor from the facility's previous reported data (in this guide, data from the previous 12 months). Values above the threshold are considered outliers. A second predictor compares each reported value with the threshold of the same facility and month, and stores the value if it is an outlier (`OUTLIERS`). Three indicators then use the stored outlier values:

*Values that are outliers (%)*: of the values reported, how many are outliers. A metric of data quality that can be used for geographical comparisons or trends over time.

*Excluding outliers (%)*: the sum of non-outlier values as a percentage of the sum of all reported values. A metric of the *significance* of the outliers: how much of the total reported value comes from suspect values. A value of 100% means outliers have no impact on the total.

*Outlier values*: the reported value itself when it is above the threshold, and blank otherwise. In a pivot table by facility and month, it lists only the outlying values. Aggregated, it gives the sum of the outlying values.

The threshold data element itself is also directly useful in visualizations, for example to chart a facility's reported values against its threshold, and you can use it in validation rules or notifications.

The following example shows a facility's monthly ANC 1 values, the calculated threshold, and the resulting indicator values:

| | Jan | Feb | Mar | Apr | May | Jun | Jul |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| ANC 1 | 165 | 196 | 214 | 204 | 219 | 4243 | 195 |
| ANC 1 outlier threshold | 253 | 265 | 253 | 244 | 242 | 246 | 251 |
| Values that are outliers (%) | 0 | 0 | 0 | 0 | 0 | 100 | 0 |
| Excluding outliers (%) | 100 | 100 | 100 | 100 | 100 | 0 | 100 |

At a single facility the indicators are all-or-nothing per month. Aggregated across facilities, they give the proportion of values that are outliers and the proportion of the total value that is unaffected, per district, region, and so on.

##### Choosing the outlier method

Two statistical methods for calculating the threshold are supported (by the configuration tool, and equally when configuring manually):

* Modified Z-score (recommended, default k = 3.5): threshold = median + k × MAD / 0.6745, where MAD is the median absolute deviation over the previous 12 months. Because both the median and the MAD are robust against extreme values, the threshold is barely affected by the very outliers it is trying to detect. This is the method generally recommended for health data, and corresponds to the "modified Z-score" method in the built-in outlier tools.
* Mean + k standard deviations (k typically 2.0-4.0): threshold = mean + k × SD (population standard deviation, matching DHIS2's built-in outlier statistics). Simpler to explain, but sensitive to contamination. In the previous example, when the June outlier of 4243 enters the 12-month window, a mean+3SD threshold for July lands at almost 3,900 (close to the outlier value itself), so any smaller repeat outlier would be masked. The modified-Z threshold stays at ~250.

One caveat with the modified Z-score: a facility whose 12 window values are all *identical* has MAD = 0, so the threshold collapses to the median and any increase is flagged as an outlier. This is inherent to the method (DHIS2's built-in outlier tools share it); for such very flat series, the mean + SD method is the fallback.

##### Configuring the threshold predictor

One data element and one predictor are needed per assessed variable. The data element stores the threshold:

* Name: for example, "DQ - ANC 1st visit outlier threshold (modified-Z 3.5)"
* Domain type: Aggregate; value type: Positive or zero integer
* A description explaining that the value is auto-generated and what it means

The predictor writes to this data element:

1. Set the *output data element* to the threshold data element.
2. Set *period type* to match the data collection frequency (Monthly).
3. Set *organisation unit levels* to the level at which data is collected (typically Facility), and *organisation units providing data* to include the level's descendants (`DESCENDANTS`). At the data collection level this is equivalent to "at selected level(s) only", but unlike that option it also works on DHIS2 v43 (see the [common predictor settings](#configured-data-quality-metrics)).
4. Set the *generator* according to the chosen method:

   For modified Z-score (k = 3.5), use the missing value strategy **Skip if any value is missing**. This strategy is required for a correct MAD calculation when months are missing. With this strategy, months without data are excluded from the median/MAD calculation, so facilities with reporting gaps still get a threshold based on the months they did report:

   ```
   if(count(#{DE}) >= 6,
      median(#{DE}) + 3.5 * (median(greatest(#{DE} - median(#{DE}), median(#{DE}) - #{DE})) / 0.6745),
      0)
   ```

   For mean + SD (k = 3.0), use the missing value strategy **Skip if all values are missing**:

   ```
   if(count(#{DE}) >= 6, avg(#{DE}) + (3.0 * stddevPop(#{DE})), 0)
   ```

   The `if(count(#{DE}) >= 6, ..., 0)` wrapper writes a threshold only when at least 6 of the previous 12 months have a value. A threshold from fewer months rests on a handful of reports and flags many normal values: in one test, 22 % of the values were flagged with fewer than 6 months of history, against 4 % with 6 or more. The 0 is not stored, because the threshold data element does not store zero values. Until the facility has enough history, none of its values is an outlier.

   The threshold data element stores whole numbers, also for decimal data, so DHIS2 rounds the threshold to the nearest whole number. A threshold below 0.5 is not stored, and the values of that facility and period are not assessed. The stored outlier values keep 4 significant digits, so for decimal data, such as rainfall, the outlier metrics are approximate.

5. Set the *sequential sample count* to 12 (the previous 12 months are used to calculate the threshold), and annual sample count and sequential skip count to 0.

The predictor must be [scheduled](data-quality-04-implementation.md#scheduling) to run, typically nightly, before the outlier predictor and the analytics job. Threshold values appear in analytics after the first predictor run followed by an analytics run.

##### Configuring the outlier predictor

One more data element and predictor store the outlier values (`OUTLIERS`). Use the [common predictor settings](#configured-data-quality-metrics), with a sequential sample count of 0 (the current month only), and this generator:

```
if(isNotNull(#{THR}) && #{DE} > #{THR}, #{DE}, 0)
```

The predictor stores the reported value if it is above the threshold of the same facility and month. Otherwise the result is 0, which is not stored. The `isNotNull(#{THR})` check is required. In a predictor, a missing threshold counts as 0, so without the check every value in the first months of a facility, before it has a threshold, is stored as an outlier.

##### Configuring the outlier indicators

The two percentage indicators have indicator type Percentage (factor 100). The *Outlier values* indicator needs an indicator type with factor 1 (for example "Number"). None of the indicators should be annualized. The expressions use the placeholders `DE`, `THR` and `OUTLIERS` [defined in the overview](#configured-data-quality-metrics):

**Values that are outliers (%)**

```
Numerator:   firstNonNull(#{OUTLIERS}.aggregationType(COUNT), 0)
Denominator: #{DE}.aggregationType(COUNT)
```

If `DE` is one disaggregation, use `#{DE.COC}.aggregationType(COUNT)` as the denominator. If the outlier metrics assess the total of a disaggregated data element (the "any disaggregation" and "proxy" options), use `#{REPORTED}` as the denominator. `COUNT` of a disaggregated total counts each disaggregation with a value, not each facility-month.

**Excluding outliers (%)**

```
Numerator:   #{DE} - firstNonNull(#{OUTLIERS}, 0)
Denominator: #{DE}
```

**Outlier values**

```
Numerator:   #{OUTLIERS}
Denominator: 1
```

The numerator counts or sums the stored outlier values, and the denominator counts or sums the reported values. A facility-month with a value but no threshold (the first months of a facility) counts as reported, but cannot be an outlier. A facility that did not report is not in the denominator. *Outlier values* is blank where nothing is stored, so in a pivot table by facility and month it lists only the outlying values. In a district or a year, it shows the sum of the outlier values.

As with the other configured metrics, the Data Quality Configuration Tool generates the threshold and outlier data elements and predictors, and all three indicators (for the data element total or one specific disaggregation), and lets you edit the threshold factor *k* later.

#### DHIS2 outlier analysis

It is not realistic to configure outlier metrics for every data element. With outlier analysis in the Data Quality app, you can analyze whole data sets for outliers without prior configuration (but not put the results on a dashboard). This makes it a useful complement to the configured metrics.

To run outlier analysis, open the **Data Quality** app and click **Analyze** under **Outlier detection**. Start by choosing the key parameters for the analysis:

* **Data set**: one or more data sets to include
* **Organisation units**: all organisation units below the chosen units are included
* **Start date** and **End date**: the periods to analyze for outliers. Data from *all* periods for an organisation unit and data element is included when the average/median and standard deviation are calculated, unless limited under the advanced options.

![Outlier detection in the Data Quality app](resources/images/dq_outlier_image5.png){ .center width=90% }

Next, set the statistical method and parameters:

* **Algorithm**:
  * Z-score: outliers based on standard deviations from the mean ([about z-scores](https://en.wikipedia.org/wiki/Standard_score))
  * Modified z-score: outliers based on deviation from the median (more robust, recommended)
  * Min-max: based on stored [min-max values](data-quality-02-data-entry.md#min-max-values) (see [the next section](#review-min-max-values-in-the-data-quality-app))
* **Threshold**: the number of (modified) standard deviations from the mean/median a value must be before it is considered an outlier. The default of 3 is a common definition of an "extreme" outlier.
* **Max results**: the maximum number of outliers included in the results table.

![Outlier detection algorithm and threshold](resources/images/dq_outlier_image2.png){ .center width=35% }

Optionally, change the advanced options:

* Data start and end date: limits what data is used for calculating the mean/median and standard deviations. The statistics need a certain number of periods to be meaningful, but including data that is many years old might make the statistics less relevant to the current situation and also slows down the analysis.
* Sort by:
  * Absolute deviation from median/mean (default): the outliers with the biggest impact on the aggregated result are shown first.
  * Z-score / modified z-score: "how extreme" the outlier is. A small value from a small facility can rank above a much larger value from a big facility if it is further from its own mean/median.

Click **Start** to run the analysis. The resulting table lists the detected outliers with the data element, period, organisation unit, value, z-score, deviation, standard deviation, median/mean, and min/max. Use the **Follow-up** checkbox to mark values for follow-up. You can then list them later with the **Follow-up analysis** function of the Data Quality app.

![Outlier detection results](resources/images/dq_outlier_image1.png)

##### Review min-max values in the Data Quality app

You can review min-max values in bulk with **Outlier detection** in the Data Quality app. **Min-max values** is one of the options in the **Algorithm** menu.

![Min-max outlier detection in the Data Quality app](resources/images/dq_image110.png)

To list values outside the [min-max thresholds](data-quality-02-data-entry.md#min-max-values), run outlier analysis as described in the previous section, and choose **Min-max values** as the **Algorithm**.

The result is a list that shows the data element, period, and organisation unit where a value outside the min and max thresholds was reported.

![Outlier detection results](resources/images/dq_image87.png)

The **Value** column is the reported data value. **Deviation** is how far the number is above the max threshold or below the min threshold, and the **Min** and **Max** columns show the min-max thresholds for the data element and organisation unit. The table is sorted by deviation, because the violations with the highest deviation have the biggest impact on the overall data. **Follow-up** lets you mark data values for follow-up, so that you can review them later with the [Follow-up analysis](https://docs.dhis2.org/en/use/user-guides/dhis-core-version-master/collecting-data/data-quality.html?h=follow-up+anal+master+use#about-follow-up-analysis) function.

#### Outlier tables

The outlier table is a visualization type available from DHIS2 v41. It serves many of the same functions as the outlier analysis of the Data Quality app. It analyzes the selected data for outliers at query time, without any configuration, and you can save it on dashboards like any other visualization. 

> Note: this feature requires the "outlier data" analytics process to be run, which is currently disabled by default as it can almost double aggregate analytics processing times. 

To create an outlier table in Data Visualizer:

1. Choose the outlier table visualization type.
2. Choose inputs for the three fixed (and required) dimensions: Data, Period, and Organisation units. You can choose multiple data items.
3. Click **Update**.

![Outlier table in Data Visualizer](resources/images/dq_outliertable_output.png){ .center width=90% }

The columns of the table:

1. Data: the data item
2. Category option combination: the specific disaggregation, if any, that the outlier value belongs to
3. Period: the period of the outlier value
4. Organisation unit: the *source* organisation unit of the value (if you choose an organisation unit in the hierarchy, the table looks for outliers in all its children)
5. Value: the value recorded in DHIS2
6. Median: the middle value for the data element, category option combination, and organisation unit combination
7. Modified z-score: a standardized measure of outlier strength, that is, how much the value differs from the typical (median) value
8. Median absolute deviation: the average distance of values from the median, describing how spread out the series is
9. Min / Max: the stored min-max thresholds for the combination, where set

Under the table options, you can adjust the maximum number of results and the display style. In the **Outliers** tab, you can adjust the detection method and threshold factor. By default, the table uses the *modified z-score* with a threshold factor of 3. The z-score (standard score) method uses the mean rather than the median and is less robust as discussed previously.

![Outlier table options](resources/images/dq_outlier_outliers.png){ .center width=80% }

## WHO Data Quality Tool

The WHO Data Quality Tool is an application that has been available in the [DHIS2 App Hub](https://apps.dhis2.org/) since 2016, supporting a range of data quality analysis based on the WHO Data Quality Review framework. At the time of its release, most of this functionality was not available in core DHIS2 applications. That is no longer the case, and the WHO Data Quality Tool is not being updated for new DHIS2 versions. It should not be part of new DHIS2 implementations, and existing implementations should plan to transition to the equivalent core functionality:

| WHO Data Quality Tool function | Equivalent in DHIS2 |
|---|---|
| Completeness, timeliness, and data element completeness | Core visualization apps and the [configured data quality metrics](#configured-data-quality-metrics) |
| Outlier analysis | The [outlier table](#outlier-tables) visualization, the [Data Quality app](#dhis2-outlier-analysis), and the [configured outlier metrics](#configured-outlier-metrics) |
| Consistency of related data (scatter plots, dropout rates) | Data Visualizer |
| Year-over-year comparisons | Data Visualizer |
| Annual data quality reports | The [Data Quality Annual Report app](https://apps.dhis2.org/app/73f87a14-d71c-40b8-8363-0d956745ba06), which fills the remaining gap |

For implementations still using the tool, the [WHO Data Quality Tool user manual](https://docs.dhis2.org/en/use/optional-apps/who-data-quality-tool/installation-and-configuration.html) remains available.
