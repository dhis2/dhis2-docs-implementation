# Cold chain equipment life cycle management / Tracker program

## Introduction

This very simple Tracker program is very similar to the biomedical equipment lifecycle management solution but customized for cold chain equipment and considers the World Health Organization PQS (Program Quality Standards) appliance catalogue as well as the WHO PQS standard for Global asset identification.

The supplementary PQS plugin allows to fetch data on all current PQS pre-qualified cold chain appliances directly from the World Health Organization website when enrolling new equipment. The same PQS plugin can also be used to build a local copy of the WHO PQS catalogue as a refernce.

The supplementary Cold Chain Data Import app allows connecting either a Fridge-tag temperature data logger or any EMS (Equipment Monitoring System) compliant cold chain appliance to a notebook computer with a simple USB-cable and downloading all data directly into the "Cold chain equipment life cycle management" Tracker program.

For purposes of demonstration a few specifications of a few refrigerators and freezers from the WHO PQS catalogue are configured but the same approach can be used for any other type of health care equipment.

## Use cases

The cold chain equipment lifecycle management "Tracker program " allows establishing, updating and maintaining a complete catalogue of cold chain appliances with all their "generic" specifications commonly used in the country with as well as, among others, recording maintenance, temperature, performance data or alarms.

### Registering new cold chain appliances

Whenever a new piece of cold chain appliance is delivered to and installed at a healthcare facility, the user only needs to select the appliance PQS-number from a drop-down menu. The dedicated PQS plugin pulls all specifications and attributes directly from the WHO website and populates the current PQS catalogue data directly into the "Tracker program".
The user than only needs to add the device specific attributes such as the manufacturing date, GTIN and serial number either by scanning the GS1 DataMatrix code attached to the appliance or by manually entering data.

### Maintenance, temperature and performance data
Users open the "Tracker program" at any time for recording details of any appliance transfer, appliance installation, daily inspection, (daily) temperature recordings, appliance alarms, weekly preventive maintenance, monthly preventive maintenance, repair requests, corrective maintenance and final appliance disposal. The presented configuration is a basis for customising the "Tracker program" to national standards and requirements.

### Importing temperature and performance data
Instead of entering temperature data, for example twice a day, it can also be uploaded. A Fridge-tag (electronic temperature data logger) or any EMS (Equipment Monitoring System) compliant refrigerator or freezer can be connected to a notebook computer with a simple USB-cable for importing data directly into the same "Tracker Program" with the dedicated Cold Chain Data Import app.

## DHIS2 configuration

This application is configured as a "Tracker program" which uses only simple, native DHIS2 functionality. The number, description and contents of each of the stages can be very easily customized to national needs without any programming knowledge.

### Metadata overview
>**1 Data elements - "Tracker"**  
>>1.1 Data elements
> 
>**2 Indicators and Predictors**  
>>2.1 Program indicators
>
>**3 Organisation units**  
>>3.1 Organisation units
> 
>**4 Programs**  
>>4.1 Programs  
>>4.2 Tracked entity type  
>>4.3 Tracked entity attribute  
>>4.4 Program rules  
>>4.5 Program rule variables  
> 
>**5 Option sets**  
>>5.1 Option sets  

### 1 Data elements
#### 1.1 Data elements - "Tracker"
>**Name**  
>>"Absolute time in UTC (YYYYMMDDTHHMMSSZ)" / "Text"  
>>"AC current drawn by the appliance (A) - AVG" / "Number"  
>>"AC current drawn by the appliance (A) - MAX" / "Number"  
>>"AC current drawn by the appliance (A) - MIN" / "Number"  
>>"AC supply voltage availability (hrs) - SUM" / "Number"  
>>"AC supply voltage availability (s) - SUM" / "Number"  
>>"AC supply voltage to the appliance (V) - AVG" / "Number"  
>>"AC supply voltage to the appliance (V) - MAX" / "Number"  
>>"AC supply voltage to the appliance (V) - MIN" / "Number"  
>>"Alarm cause" / "Long text"  
>>"Alarm condition - DCNT - CNT" / "Positive or Zero integer"  
>>"Alarm condition - DOOR - CNT" / "Positive or Zero integer"  
>>"Alarm condition - FRZE - CNT" / "Positive or Zero integer"  
>>"Alarm condition - HEAT - CNT" / "Positive or Zero integer"  
>>"Alarm condition - POWR - CNT" / "Positive or Zero integer"  
>>"Alarm condition (text) - DLY" / "Text"  
>>"Alarm condition (text) - DLY" / "Text"  
>>"Alarm corrective action" / "Long text"  
>>"Alarm escalated to supervisor" / "Yes/No"  
>>"Alarm reported - count" / "Positive or Zero integer"  
>>"Alarm resolved" / "Yes/No"  
>>"Alarm type" / "Text"  
>>"Ambient relative humidity (%) - AVG" / "Number"  
>>"Ambient relative humidity (%) - MAX" / "Number"  
>>"Ambient relative humidity (%) - MIN" / "Number"  
>>"Ambient temperature (°C) - AVG" / "Number"  
>>"Ambient temperature (°C) - MAX" / "Number"  
>>"Ambient temperature (°C) - MIN" / "Number"  
>>"Appliance functional 0/1"  
>>"Appliance functional/non-functional" / Option set "Appliance functional / non-functional"  
>>"Assessment of technical fault" / "Long text"  
>>"Audible or visible alarm" / Option set "Audible or visible alarm"  
>>"Clean refrigerator with water and mild detergent" / "Yes/No"  
>>"Clean the grill on the side of the refrigerator" / "Yes/No"  
>>"Cold chain appliance installation report" / "Long text"  
>>"Cold chain technician" / "User name"  
>>"Compartment relative humidity (%) - AVG" / "Number"  
>>"Compartment relative humidity (%) - MAX" / "Number"  
>>"Compartment relative humidity (%) - MIN" / "Number"  
>>"Compressor Electronic Unit temperature (°C) - AVG" / "Number"  
>>"Compressor Electronic Unit temperature (°C) - MAX" / "Number"  
>>"Compressor Electronic Unit temperature (°C) - MIN" / "Number"  
>>"Compressor runtime (hrs) - SUM" / "Number"  
>>"Compressor runtime (s) - SUM" / "Number"  
>>"Compressor speed (rpm) - AVG" / "Number"  
>>"Compressor speed (rpm) - MAX" / "Number"  
>>"Compressor speed (rpm) - MIN" / "Number"  
>>"Condenser temperature (°C) - AVG" / "Number"  
>>"Condenser temperature (°C) - MAX" / "Number"  
>>"Condenser temperature (°C) - MIN" / "Number"  
>>"Corrective action - count" / "Positive or Zero integer"  
>>"Daily inspection completed" / "Yes/No"  
>>"DC current drawn by the appliance (A) - AVG" / "Number"  
>>"DC current drawn by the appliance (A) - MAX" / "Number"  
>>"DC current drawn by the appliance (A) - MIN" / "Number"  
>>"DC supply voltage to the appliance (V) - AVG" / "Number"  
>>"DC supply voltage to the appliance (V) - MAX" / "Number"  
>>"DC supply voltage to the appliance (V) - MIN" / "Number"  
>>"DC voltage (V) - MAX" / "Number"  
>>"DC voltage (V) - MIN" / "Number"  
>>"Defect image" / "Image"  
>>"Door/lid opening (freezer/other compartment) (hrs) - SUM" / "Number"  
>>"Door/lid opening (freezer/other compartment) (s) - SUM" / "Number"  
>>"Door/lid opening (vaccine compartment) (hrs) - SUM" / "Number"  
>>"Door/lid opening (vaccine compartment) (s) - SUM" / "Number"  
>>"EMD battery remaining (d) - AVG" / "Number"  
>>"EMD error codes (text) - DLY" / "Text"  
>>"Equipment removed from cold chain appliance inventory" / "Yes/No"  
>>"Equipment restored to service" / "Yes/No"  
>>"Events" / "Text"  
>>"Fan speed (%) - AVG" / "Number"  
>>"Fan speed (%) - MAX" / "Number"  
>>"Fan speed (%) - MIN" / "Number"  
>>"File integrity check (text)" / "Text"  
>>"Freezer Compartment Temperature (°C) - AVG" / "Number"  
>>"Freezer Compartment Temperature (°C) - MAX" / "Number"  
>>"Freezer Compartment Temperature (°C) - MIN" / "Number"  
>>"Holdover, autonomy, or independence time (d) - AVG" / "Number"  
>>"Instant DC current drawn by the appliance, power module 1 (A) - AVG" / "Number"  
>>"Instant DC current drawn by the appliance, power module 2 (A) - AVG" / "Number"  
>>"Instant DC supply voltage to the appliance, power module 1 (V) - AVG" / "Number"  
>>"Instant DC supply voltage to the appliance, power module 2 (V) - AVG" / "Number"  
>>"Instantaneous door/lid opening (freezer compartment) (hrs) - SUM" / "Number"  
>>"Instantaneous door/lid opening (freezer compartment) (s) - SUM" / "Number"  
>>"Instantaneous door/lid opening (vaccine compartment) (hrs) - SUM" / "Number"  
>>"Instantaneous door/lid opening (vaccine compartment) (s) - SUM" / "Number"  
>>"Interventions" / "Long text"  
>>"Lid gasket checked for sealing when the lid is closed" / "Yes/No"  
>>"Location accuracy (m) - AVG" / "Number"  
>>"Logger battery remaining (d) - AVG" / "Number"  
>>"Logger error codes (text) - DLY" / "Text"  
>>"Main ON/OFF switch (hrs) - OFF - SUM" / "Number"  
>>"Main ON/OFF switch (hrs) - ON - SUM" / "Number"  
>>"Method of disposal" / "Long text"  
>>"Monthly preventive maintenance - count" / "Positive or Zero integer"  
>>"Number of door/lid openings (freezer/other compartment) - CNT" / "Number"  
>>"Number of door/lid openings (vaccine compartment) - CNT" / "Number"  
>>"Reason for disposal" / "Long text"  
>>"Reason for repair request" / "Long text"  
>>"Received at" / "Organisation unit"  
>>"Received from" / "Organisation unit"  
>>"Relative Time (DDDDHHMMSS)" / "Text"  
>>"Repair request - count" / "Positive or Zero integer"  
>>"Repair request completed" / "Date"  
>>"Repair request submitted" / "Yes/No"  
>>"RTC Wakeup (DDDDHHMMSS)" / "Text"  
>>"Secondary Compressor Electronic Unit temperature (°C) - AVG" / "Number"  
>>"Secondary Compressor Electronic Unit temperature (°C) - MAX" / "Number"  
>>"Secondary Compressor Electronic Unit temperature (°C) - MIN" / "Number"  
>>"Secondary Compressor runtime (hrs) - SUM" / "Number"  
>>"Secondary Compressor runtime (s) - SUM" / "Number"  
>>"Secondary Compressor speed (rpm) - AVG" / "Number"  
>>"Secondary Compressor speed (rpm) - MAX" / "Number"  
>>"Secondary Compressor speed (rpm) - MIN" / "Number"  
>>"Secondary Condenser temperature (°C) - AVG" / "Number"  
>>"Secondary Condenser temperature (°C) - MAX" / "Number"  
>>"Secondary Condenser temperature (°C) - MIN" / "Number"  
>>"Sent from" / "Organisation unit"  
>>"Status - Lower alarm limit - Numeric" / "Number"  
>>"Status - Lower alarm limit" / "Text"  
>>"Status - Upper alarm limit - Numeric" / "Number"  
>>"Status - Upper alarm limit" / "Text"  
>>"Status" / "Text"  
>>"Technical fault resolved" / "Yes/No"  
>>"Temperature freezer sensor (°C) - AVG" / "Number"  
>>"Temperature heater sensor (°C) - AVG" / "Number"  
>>"Temperature recording - EMS data file upload" / "File"  
>>"Temperature recording - manual - AVG" / "Number"  
>>"Temperature recording - manual - MAX" / "Number"  
>>"Temperature recording - manual - MIN" / "Number"  
>>"Temperature regulation sensor (°C) - AVG" / "Number"  
>>"Total high alarm time (hh:mm) - Numeric" / "Number"  
>>"Total high alarm time (hh:mm)" / "Time"  
>>"Total low alarm time (hh:mm) - Numeric" / "Number"  
>>"Total low alarm time (hh:mm)" / "Time"  
>>"Total time above 8.0°C (hh:mm)" / "Time"  
>>"Total time above 8°C (hh:mm) - Numeric" / "Number"  
>>"Total time below -0.5°C (hh:mm) - Numeric" / "Number"  
>>"Total time below -0.5°C (hh:mm)" / "Time"  
>>"Transferred to" / "Organisation unit"  
>>"Urgency of repair request" / "Long text"  
>>"Vaccine Compartment Temperature (°C / hrs) - < 0° C - SUM" / "Number"  
>>"Vaccine Compartment Temperature (°C / hrs) - 0 - 2° C - SUM" / "Number"  
>>"Vaccine Compartment Temperature (°C / hrs) - 2 - 8° C - SUM" / "Number"  
>>"Water droplets wiped off from the inside wall" / "Yes/No"  
>>"Water removed at the bottom of the refrigerator" / "Yes/No"  
>>"Weekly preventive maintenance - count" / "Positive or Zero integer"  
>**Short name \(*)**: same as "Name (\*) - CCE"  
>**Domain Type \(*)**: "Tracker"  
>**Value type \(*)**: see above  
>**Aggregation type (*)**: "None"  

### 2 Indicators and Predictors
#### 1.1 Program indicator
*Note that the Program Indicators are only given for "Refrigerator 1" but are entirely analogous for "Refrigerator 2" etc. except for the "Refrigerator number" in the "Edit filter".*  
*Note that the various IDs will differ in every DHIS2 instance and the entities are given separately where that is necessary for the configuration.*

>**1. CCE alarme event / count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE alarm event / count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE alarm event / count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'enhyS0nPpI7'"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'enhyS0nPpI7' ["Cold chain appliance alarm"]*
>
>**2. CCE appliance status - Functional count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE appliance status - Functional count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE status - Functional count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "V{program_stage_id}=='YXDjOR3Djyp' && A{dryPiUSHf8c}=='Refrigerator 1' && #{YXDjOR3Djyp.F1Fw6ohltv6}=='1'"  
>>>*Program stage id=='YXDjOR3Djyp' ["Cold chain appliance inspection"] && Refrigerator number=='Refrigerator 1' && Cold chain appliance inspection\.Appliance functional 0/1=='1'*
>
>**3. CCE appliance status - Non-Functional count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE appliance status - Non-functional count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE status - Non-functional count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "V{program_stage_id}=='YXDjOR3Djyp' ["Cold chain appliance inspection"] && A{dryPiUSHf8c}=='Refrigerator 1' && #{YXDjOR3Djyp.F1Fw6ohltv6}=='0'"  
>>>*Program stage id=='YXDjOR3Djyp' && Refrigerator number=='Refrigerator 1' && Cold chain appliance inspection\.Appliance functional 0/1=='0'*
>
>**4. CCE compartment temperature / -2-0° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / -2-0° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / -2-0° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>-2 && #{pIxmuheCjo0.rWEbPyt2Fyc}<=0 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>-2 && Temperature recording\.Temperature recording<=0 && Program stage id== 'pIxmuheCjo0'*
>
>**5. CCE compartment temperature / 0-2° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / 0-2° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / 0-2° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>0 && #{pIxmuheCjo0.rWEbPyt2Fyc}<=2 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>0 && Temperature recording\.Temperature recording<=2 && Program stage id== 'pIxmuheCjo0'*
>
>**6. CCE compartment temperature / 10-12° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / 10-12° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / 10-12° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>10 && #{pIxmuheCjo0.rWEbPyt2Fyc}<12 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>10 && Temperature recording\.Temperature recording<=12 && Program stage id== 'pIxmuheCjo0'*
>
>**7. CCE compartment temperature / 2-4° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / 2-4° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / 2-4° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>2 && #{pIxmuheCjo0.rWEbPyt2Fyc}<=4 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>2 && Temperature recording\.Temperature recording<=4 && Program stage id== 'pIxmuheCjo0'*
>
>**8. CCE compartment temperature / 2-8° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / 2-8° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / 2-8° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>2 && #{pIxmuheCjo0.rWEbPyt2Fyc}<=8 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>2 && Temperature recording\.Temperature recording<=8 && Program stage id== 'pIxmuheCjo0'*
>
>**9. CCE compartment temperature / 4-6° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / 4-6° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / 4-6° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>4 && #{pIxmuheCjo0.rWEbPyt2Fyc}<=6 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>4 && Temperature recording\.Temperature recording<=6 && Program stage id== 'pIxmuheCjo0'*
>
>**10. CCE compartment temperature / 6-8° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / 6-8° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / 6-8° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>6 && #{pIxmuheCjo0.rWEbPyt2Fyc}<=8 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>6 && Temperature recording\.Temperature recording<=8 && Program stage id== 'pIxmuheCjo0'*
>
>**11. CCE compartment temperature / 8-10° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / 8-10° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / 8-10° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}>8 && #{pIxmuheCjo0.rWEbPyt2Fyc}<=10 && V{program_stage_id}== 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording>8 && Temperature recording\.Temperature recording<=10 && Program stage id== 'pIxmuheCjo0'*
>
>**12. CCE compartment temperature / above 8° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / above 8° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / above 8° C - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'pIxmuheCjo0' && #{pIxmuheCjo0.rWEbPyt2Fyc}>8"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'pIxmuheCjo0' && Temperature recording\.Temperature recording>8*
>
>**13. CCE compartment temperature / average - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / average - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment temperature / avg - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Average"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "#{pIxmuheCjo0.rWEbPyt2Fyc}"  
>>*Temperature recording\.Temperature recording*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1'"  
>>>*Refrigerator number == 'Refrigerator 1'*
>
>**14. CCE compartment temperature / below 0° C - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / below 0° C - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment / below 0° C - Ref 1 - PI "  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && #{pIxmuheCjo0.rWEbPyt2Fyc}<=0 && V{program_stage_id}=='pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Temperature recording\.Temperature recording<=0 && Program stage id=='pIxmuheCjo0'*
>
>**15. CCE compartment temperature / maximum - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / maximum - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment temperature / max - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Average"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "#{pIxmuheCjo0.rWEbPyt2Fyc}"  
>>*Temperature recording\.Temperature recording*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1'"  
>>>*Refrigerator number == 'Refrigerator 1'*
>
>**16. CCE compartment temperature / minimum - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature / minimum - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment temperature / min - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Min"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "#{pIxmuheCjo0.rWEbPyt2Fyc}"  
>>*Temperature recording\.Temperature recording*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1'"  
>>>*Refrigerator number == 'Refrigerator 1'*
>
>**17. CCE compartment temperature recording / count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE compartment temperature recording / count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE compartment temp. / count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>*Event count (only for event status ACTIVE and/or COMPLETED, it can interfere with event status filter)*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'pIxmuheCjo0'"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'pIxmuheCjo0'*
>
>**18. CCE corrective maintenance / count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE corrective maintenance / count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE corrective maintenance / count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>*Event count (only for event status ACTIVE and/or COMPLETED, it can interfere with event status filter)*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'KLP2W5dFdmn'"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'KLP2W5dFdmn'*
>
>**19. CCE inspection / count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE inspection / count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE inspection / count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>*Event count (only for event status ACTIVE and/or COMPLETED, it can interfere with event status filter)*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'YXDjOR3Djyp'"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'YXDjOR3Djyp'*
>
>**20. CCE monthly preventive maintenance / count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE monthly preventive maintenance / count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE monthly preventive / count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>*Event count (only for event status ACTIVE and/or COMPLETED, it can interfere with event status filter)*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'mbEAkVCuDDN'"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'mbEAkVCuDDN'*
>
>**21. CCE repair requests / count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE repair requests / count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE repair requests / count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>*Event count (only for event status ACTIVE and/or COMPLETED, it can interfere with event status filter)*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'rAIjSDYkVLS'"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'rAIjSDYkVLS'*
>
>**22. CCE weekly preventive maintenance / count - Refrigerator 1 - PI**  
>>**1 Program indicator details**
>>>**Program \(*)**: "Cold chain appliance lifecycle management"  
>>>**Name \(*)**: "CCE weekly preventive maintenance / count - Refrigerator 1 - PI"  
>>>**Short Name \(*)**: "CCE weekly preventive / count - Ref 1 - PI"  
>>>**Aggregation type \(*)**: "Count"  
>>>**Analytics type**: "Event"  
>>>**Organisation unit field**: "Event organisation unit (default)"  
>>>**Analytics period boundaries**  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "After start of reporting period"  
>>>> **Boundary target**: "Event date"  
>>>> **Analytics period boundary target**: "Before end of reporting period"  
>>>
>>>**Display in form**: tag  
>>
>>**2 Edit expression**
>>>**Expression**: "V{event_count}"  
>>*Event count (only for event status ACTIVE and/or COMPLETED, it can interfere with event status filter)*
>>
>>**3 Edit filter**
>>>**Expression**: "A{dryPiUSHf8c} == 'Refrigerator 1' && V{program_stage_id} == 'dbNugAFrdEc'"  
>>>*Refrigerator number == 'Refrigerator 1' && Program stage id == 'dbNugAFrdEc'*

### 3 Organisation units
#### 3.1 Organisation units
>In addition to the national health facility register and structure, one OU is configured for the PQS catalogue repository:  
>**Name (*)**: "World Health Organization PQS catalogue"  
>**Short name (*)**: "WHO PQS catalogue"

### 4 Programs
#### 4.1 Program
>**1 Program details**
>>**Name (*)**: "Cold chain appliance lifecycle management"  
>>**Short name (*)**: " Cold chain appliance lifecycle management"  
>>**Color**: "#64B5F6"  
>>**Icon**: "cold chain outline"  
>>**Tracked entity type (*)**: select "Cold chain appliance"  
>>**Category combination (*)**: select "None"  
>>**Display front page list**: tag  
>
>**2 Enrollment details**  
>>**Allow future enrollment dates**: do not tag  
>>**Allow future incident dates**: do not tag  
>>**Only enrol once (per tracked entity instance lifetime)**: do not tag  
>>**Show incident date**: tag  
>>**Description of incident date**: "Cold chain appliance management"  
>>**Description of enrollment date**: leave blank  
>>**Ignore overdue events**: leave untagged  
>>**Feature type**: "Point"  
>>**Related program**: (blank)  
>>
>>*Note that the "Feature type" will prompt the user to enter the geolocation during registration (by entering longitude and latitude on the web or selecting the pin icon on a mobile device).*
>
>**3 Attributes**
>>**1 Assign attributes**
>>>**Program tracked entity attributes**: select and arrange in the following order:
>>>>"Appliance image"  
>>>>"Place of installation"  
>>>>"PQS code category"  
>>>>"PQS code"  
>>>>"Type of appliance"  
>>>>“Company”  
>>>>"Manufactured in"  
>>>>"Manufacturer's reference"  
>>>>"Production date"  
>>>>"Product number"  
>>>>"GTIN"  
>>>>"Serial number"  
>>>>"GS1 GIAI"  
>>>>"Unique identifier"  
>>>
>>>**Display in list**: tag all  
>>>**Mobile render type**: see above 
>>
>>**2 Create registration form**
>>>**Name**: "Cold chain appliance lifecycle management"
>>>**ADD SECTION TO FORM**  
>>>>"Appliance image"  
>>>>"Place of installation"  
>>>>"PQS code category"  
>>>>"PQS code"  
>>>>"Type of appliance"  
>>>>“Company”  
>>>>"Manufactured in"  
>>>>"Manufacturer's reference"  
>>>>"Production date"  
>>>>"Product number"  
>>>>"GTIN"  
>>>>"Serial number"  
>>>"GS1 GIAI"  
>>>>"Unique identifier"  
>
>**4 Program stages**
>>**1 Stage details**
>>>**Name**  
>>>>"Cold chain appliance transfer" / "Repeatable"  
>>>>"Cold chain appliance installation" / "Repeatable"  
>>>>"Cold chain appliance inspection" / "Repeatable"  
>>>>"Cold chain appliance weekly preventive maintenance" / "Repeatable"  
>>>>"Cold chain appliance monthly preventive maintenance" / "Repeatable"  
>>>>"Cold chain appliance alert" / "Repeatable"  
>>>>"Cold chain appliance repair request" / "Repeatable"  
>>>>"Cold chain appliance corrective maintenance" / "Repeatable"  
>>>>"Cold chain appliance disposal" / not repeatable  
>>>
>>>**Repeatable**: see above  
>>
>>**2 Assign data elements**  
>>>**Cold chain appliance transfer**  
>>>"Sent from"  
>>>"Transferred to"  
>>>"Received from"  
>>>"Received at"  
>>>
>>>**Cold chain appliance installation**  
>>>"Cold chain appliance installation report"
>>>
>>>**Cold chain appliance inspection**  
>>>"Daily inspection completed"  
>>>"Functional status"  
>>>
>>>**Cold chain appliance weekly preventive maintenance**
>>>"Water removed at the bottom of the refrigerator"
>>>"Water droplets wiped off from the inside wall"
>>>"Lid gasket checked for sealing when the lid is closed"
>>>
>>>**Cold chain appliance monthly preventive maintenance**
>>>“Clean refrigerator with water and mild detergent”
>>>“Clean the grill on the side of the refrigerator”
>>>
>>>**Cold chain appliance alarm**  
>>>"Alarm type"  
>>>"Alarm cause"  
>>>"Alarm corrective action"  
>>>"Alarm resolved"  
>>>"Alarm escalated to supervisor" 
>>> 
>>>**Cold chain appliance repair request**  
>>>"Reason for repair request"  
>>>"Urgency of repair request"  
>>>“Defect image”  
>>>“Cold chain technician”  
>>>
>>>**Cold chain appliance corrective maintenance**  
>>>"Assessment of technical fault"  
>>>"Interventions"  
>>>"Technical fault resolved"  
>>>"Equipment restored to service"  
>>>
>>>**Cold chain appliance disposal**  
>>>"Reason for disposal"
>>>"Method of disposal"
>>>"Equipment removed from cold chain appliance inventory"
>>
>>**Display in report**: make visible for all items  
>>**Mobile render type**: "Default"  
>>**Desktop render type**: "Default"
>>
>>**3 Create data entry form**
>>>**"BASIC"** is configured by default, no configuration is needed.
>
>**5 Access**
>>**Organisation units**: tag the health care facility for assigning to the DHIS2 Capture.  
>>**Roles and access**: "Biomedical equipment life cycle management" appears by default  
>>**SELECT ALL**
>
>**6 Notifications**
>(not applicable)

#### 4.2 Tracked entity type
>**Color**: leave empty  
>**Icon**: leave empty  
>**Description**: leave empty  
>**Enable tracked entity instance audit log**: check (appears as white tick in a blue box)  
>**Minimum number of attributes required to search**: 1  
>**Tracked entity type attributes**: assign the following Tracked entity attributes in this order
>>"Appliance image" / "Image"  
>>"Place of installation" / "Text"  
>>"PQS code category" / "Text"  
>>"PQS code" / "Text"  
>>"Type of appliance" / "Text"  
>>"Company" / "Text"  
>>"Manufactured in" / "Text"  
>>"Manufacturer's reference" / "Text"  
>>"Energy source" / "Text"  
>>"Vaccine storage capacity (litres)" / "Number"  
>>"Vaccine gross volume (litres)" / "Number"  
>>"Freezer gross volume (litres)"  
>>"Production date" / "Date"  
>>"Product number" / "Text"  
>>"GTIN" / "Text"  
>>"Serial number" / "Text"  
>>"GS1 GIAI" / "Text"  
>>"Unique identifier" / "Text"  
>>"Unique identifier scan" / "Text"  
>>"Donated by" / "Text"  
>
>**Display in list**: tag all  
>**Searchable**: tag except for "Appliance image", "Manufactured in" and 
"Production date"

#### 4.3 Tracked entity attribute
>**Name (*)**:
>>"Appliance image" / "Image"  
>>"Company" / "Text"  
>>"Energy source" / "Text"  
>>"Freezer gross volume (litres)" / "Number"  
>>"GS1 GIAI" / "Text"  
>>"GTIN" / "Text"  
>>"Manufactured in" / "Text"  
>>"Manufacturer's reference" / "Text"  
>>"Place of installation" / "Text"  
>>"PQS code" / "Text"  
>>"PQS code category" / "Text"  
>>"Product number" / "Text"  
>>"Production date" / "Date"  
>>"Product number" / "Text"  
>>"Serial number" / "Text"  
>>"Type of appliance" / "Text"  
>>"Unique identifier" / "Text"  
>>"Vaccine gross volume (litres)" / "Number"  
>>"Vaccine storage capacity (litres)" / "Number" 
> 
>**Name (*)**: (see above)  
>**Short name (*)**: same as "Name \(*)"  
>**Value type**: "Text"  
>**Aggregation type**: "None"  
>**Inherit**: check (appears as a blue tag with a white tick)

#### 4.4 Program rules
>**1 Enter program rule details**  
>>**Program (*)**: "Cold chain appliance lifecycle management"  
>>**Name (*)**: "GS1 GIAI specifications"  
>>**Description**: "Parses the GS1 GIAI, "extracts" GTIN, serialized number and production date and writes them to the respective attribute fields".  
>
>**2 Enter program rule expression**  
>>**Condition**: "d2:hasValue(A{GS1 GIAI})"  
>
>**3 Define program rule actions**  
>>**Action details**   
>>>**GTIN**  
>>>>**Action (*)**: "Assign to"  
>>>>**Tracked entity attribute to assign to**: "GTIN"  
>>>>**Expression to evaluate and assign**: "d2:extractDataMatrixValue( 'gtin', A{GS1 GIAI})"
>>>
>>>**Production date**  
>>>>**Action (*)**: "Assign to"   
>>>>Tracked entity attribute to assign to: "Production date"  
>>>>Expression to evaluate and assign: "d2:extractDataMatrixValue( 'production date', A{GS1 GIAI})"
>>>
>>>**Serial number**
>>>>**Action (*)**: "Assign to"  
>>>>**Tracked entity attribute to assign to**: "Serial number"  
>>>>**Expression to evaluate and assign**: "d2:extractDataMatrixValue( 'serial number', A{GS1 GIAI})"

#### 4.5 Program rule variables
>**Name \(*)**: "GS1 GIAI"  
>**Source type (*)**: "Tracked entity attribute"  
>**Tracked entity attribute**: "Cold chain appliance lifecycle management GS1 GIAI"

### 5 Option sets
#### 5.1 Option sets
>**1 Alarm type**  
>>**Basic Information**  
>>>**Name**: "Alarm type"  
>>>**Value type \(*)**: "Text" 
>> 
>>**OPTIONS**  
>>>**1 Audible alarm**
>>>>**Name \(*)**: "Audible alarm"  
>>>>**Code \(*)**: "Audible alarm"  
>>>
>>>**2 Visual alarm**
>>>>**Name \(*)**: "Visual alarm"  
>>>>**Code \(*)**: "Visual alarm"  
>>>
>>>**3 Mobile app notification**
>>>>**Name \(*)**: "Mobile app notification"  
>>>>**Code \(*)**: "Mobile app notification"  
>
>**2 Appliance functional / non-functional**  
>>**Basic Information**  
>>>**Name**: "Appliance functional / non-functional"  
>>>**Value type \(*)**: "Text" 
>> 
>>**OPTIONS**  
>>>**1 Functional**
>>>>**Name \(*)**: "Functional"  
>>>>**Code \(*)**: "Functional"  
>>>
>>>**2 Non-functional**
>>>>**Name \(*)**: "Non-functional"  
>>>>**Code \(*)**: "Non-functional"  

### 6 Other
#### 6.1 Legends
>**1 Alarm count**
>**Name \(*)**: "Alarm count"  
>>**1 No alarms**  
>>>**Name**: "No alarms"  
>>>**Start value**: "0"  
>>>**End value**: "1"  
>>>**Color code**: "#06FF00" (green)  
>>
>>**2 1-5 alarms**   
>>>**Name**: "1-5 alarms"  
>>>**Start value**: "1"  
>>>**End value**: "5"  
>>>**Color code**: "#FFA500" (orange)  
>>
>>**3 6-10 alarms**   
>>>**Name**: "6-10 alarms"  
>>>**Start value**: "5"  
>>>**End value**: "10"  
>>>**Color code**: "#FF1300" (red)  
>>
>>**4 More than 10 alarms**  
>>>**Name**: "More than 10 alarms"  
>>>**Start value**: "10"  
>>>**End value**: "100"  
>>>**Color code**: "#9904A5" (purple)  
>
>**2 Cold chain appliance - temperature ranges**
>**Name \(*)**: "Cold chain appliance - temperature ranges"  
>>**1 At or below 0° Celsius**  
>>>**Name**: "At or below 0° Celsius"  
>>>**Start value**: "-273.15"  
>>>**End value**: "0"  
>>>**Color code**: "#0A0909" (black)  
>>
>>**2 0° to +2° Celsisus**   
>>>**Name**: "2 0° to +2° Celsisus"  
>>>**Start value**: "0"  
>>>**End value**: "2"  
>>>**Color code**: "#FB023D" (red)  
>>
>>**3 +2° to +8° Celsius**   
>>>**Name**: "+2° to +8° Celsius"  
>>>**Start value**: "2"  
>>>**End value**: "8"  
>>>**Color code**: "#19F00" (green)  
>>
>>**4 Above +8° Celsius**  
>>>**Name**: "Above +8° Celsius"  
>>>**Start value**: "8"  
>>>**End value**: "100"  
>>>**Color code**: "#FFA500" (orange)  
>
>**3 Functional / non-functional**
>**Name \(*)**: "Functional / non-functional"  
>>**1 Non-functional alarms**  
>>>**Name**: "Non-functional"  
>>>**Start value**: "0"  
>>>**End value**: "1"  
>>>**Color code**: "#FF2100" (red)  
>>
>>**2 Functional**   
>>>**Name**: "Functional"  
>>>**Start value**: "1"  
>>>**End value**: "2"  
>>>**Color code**: "#00FF37" (greeen)  

## WHO PQS catalogue Plugin
Xx

## Cold Chain Data import app
Xx

## DHIS2 ANALYTICS
Xx

### Analytics overview
>**1. Android Capture app - offline analytics**  
>>OA 1 - [Title]  
>>OA 2 - [Title]  
>>OA 3 - [Title]  
>>**TO BE DEVELOPED**
>>
>**2. Working list**  
>>WL 1 - [Title]  
>>WL 2 - [Title]    
>>WL 3 - [Title]    
>>
>**3. Line Listing**
>>LL 1 - [Title]  
>>LL 2 - [Title]    
>>LL 3 - [Title]    
>>
>**4. Data visualizer**  
>>DV 1 - [Title]  
>>DV 2 - [Title]    
>>DV 3 - [Title]    
>>
>**5. Event Report**  
>>ER 1 - [Title]  
>>ER 2 - [Title]    
>>ER 3 - [Title]    
>>
>**6. Maps**  
>>Map 1 - [Title]  
>>Map 2 - [Title]  
>>Map 3 - [Title]
>>
>**7. Dashboard**  
>>DB 1 - [Title]  
>>DB 2 - [Title]  
>>DB 3 - [Title]

### 1 Android Capture app - offline analytics
>**Name**: XXX  
>>XXX  
>>**TO BE DEVELOPED**

### 2 Working lists
WL 1 **Catalogue WHO PQS**  
>Columns to show in table
>>"Appliance image" (not that currently only a hyperlink for opening an image is available)  
>>"PQS category"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufactured in"  
>>"Manufacturer's reference"  
>>"Energy source"  
>>"Vaccine storage capacity (litres)"  
>>"Vaccine gross volume (litres)"  
>>"Freezer gross volume (litres)"  
>
>More filters
>>"Place of installation": select "Catalogue WHO PQS"  
>>"PQS category"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufactured in"  
>>"Manufacturer's reference"  
>>"Energy source"  
>>"Vaccine storage capacity (litres)"  
>>"Vaccine gross volume (litres)"  
>>"Freezer gross volume (litres)"  

WL 2 **National Cold Chain Appliance Registry - Detailed**  
>Columns to show in table
>>"Appliance image" (not that currently only a hyperlink for opening an image is available)  
>>"Refrigerator number"  
>>"Place of installation"  
>>"PQS category"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufactured in"  
>>"Manufacturer's reference"  
>>"Energy source"  
>>"Vaccine storage capacity (litres)"  
>>"Vaccine gross volume (litres)"  
>>"Freezer gross volume (litres)"  
>>"Production date"  
>>"Product number"  
>>"GTIN"  
>>"Serial number"  
>>"GS1 GIAI"  
>>"Unique identifier"  
>>"Donor name"  
>>"Date of donation"  
>>
>More filters
>>"Place of installation": exclude "Catalogue WHO PQS"  
>>"PQS code"  
>>"Energy source"  
>>"Serial number"  

WL 3 **National Cold Chain Appliance Registry - Compact**  
>Columns to show in table
>>"Appliance image" (not that currently only a hyperlink for opening an image is available)  
>>"Refrigerator number"  
>>"Place of installation"  
>>"PQS category"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufactured in"  
>>"Manufacturer's reference"  
>>"Energy source"  
>>"Vaccine storage capacity (litres)"  
>>"Vaccine gross volume (litres)"  
>>"Freezer gross volume (litres)"  
>>"Production date"  
>>"Product number"  
>>"GTIN"  
>>"Serial number"  
>>"GS1 GIAI"  
>>"Unique identifier"  
>>"Donor name"  
>>"Date of donation"  
>>
>More filters
>>"Place of installation": exclude "Catalogue WHO PQS"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>"Serial number"  
>>"Donor name"  

### 3 Line Listing
LL 1 - **Name**: "Cold chain equipment alarm report"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>"Serial number"  
>>"Alarm type"  
>>"Alarm cause": "Condition": "is not empty / not null"
>>"Alarm corrective action"  
>>"Alarm resolved"  
>>"Alarm escalated and supervisor informed"  

LL 2 - **Name**: "CCE Cold chain appliance corrective maintenance"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>"Assessment of technical fault"  
>>"Interventions"  
>>"Technical fault resolved"
>>"Equipment restored to service"  

LL 3 - **Name**: "CCE Cold chain appliance disposal report"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>"Serial number"  
>>"Reason for disposal"  
>>"Method of disposal"
>>"Equipment removed from cold chain appliance inventory"  
>

LL 4 - **Name**: "CCE Cold chain appliance inspection report"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>"Serial number"  
>>"Daily inspection completed"  
>>"Appliance functional/non-functional": select "functional" and "non-functional"
>>"Appliance functional 0/1"  
>
>**Options > Legend**  
>>Use a legend for table cell colours": tag
>>Legend style: "Legend changes background colour"
>>Legend type: "Choose a single legend for the entire visualization"
>>Legend: "Functional / non-functional"
>>Show legend key: tag

LL 5 - **Name**: "CCE Cold chain appliance installation report"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>"Serial number"  
>>"Cold chain appliance report"  

LL 6 - **Name**: "CCE Cold chain appliance life cycle report"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>""  
>>""  
>>""
>>""  
>

LL 7 - **Name**: "CCE Cold chain appliance corrective maintenance"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>""  
>>""  
>>""
>>""  
>

LL 8 - **Name**: "CCE Cold chain appliance corrective maintenance"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>""  
>>""  
>>""
>>""  
>

LL 9 - **Name**: "CCE Cold chain appliance corrective maintenance"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>""  
>>""  
>>""
>>""  
>

LL 10 - **Name**: "CCE Cold chain appliance corrective maintenance"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>""  
>>""  
>>""
>>""  
>

LL 11 - **Name**: "CCE Cold chain appliance corrective maintenance"  
>**Columns**  
>>"Last updated on": select "Today" and "Last 30 days" 
>>"Organisation unit" select the country or lower level as required
>>"Place of installation"  
>>"PQS code"  
>>"Type of appliance"  
>>"Company"  
>>"Manufacturer's reference"  
>>""  
>>""  
>>""
>>""  
>

### 4 Data Visualizer
>**Name**: XXX  
>>XXX
>

### 5 Individual Data Visualizer
>**Name**: XXX  
>>XXX
>

### 6 Maps
>**Name**: XXX  
>>XXX
>

### 7 Dashboard
>**Name**: XXX  
>>XXX
>

### Android Settings app
>Appearance > Program > Specific settings > Add a Program Setting  
>Select "Cold chain appliance lifecycle management"  
>Allow the user to create a TEI without searching: check (appears as a white tick in a green box)

![](media/image63.png) |

<br>

## DHIS2 user interfaces

**Web portal / Tracker program**

![](media/image92.png)

**Web portal / Line listing**

![](media/image66.png)

![](media/image4.png)

![](media/image27.png)

![](media/image28.png)

**Capture Android app**

![](media/image84.png)
