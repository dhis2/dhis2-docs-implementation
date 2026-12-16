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
>**2 Organisation units**
>>2.1 Organisation units
> 
>**3 Programs**
>>3.1 Programs  
>>3.2 Tracked entity type  
>>3.3 Tracked entity attributes  
>>3.4 Program rules  
>>3.5 Program rule variables  
> 
>**4 Option sets**
>>4.1 Option sets  
>
>**5 Other**
>>5.1 Legends  


### 1 Data elements
#### 1.1 Data elements - "Tracker"
>**Basic information**
>>**Name \*:**
>>>"Absolute time in UTC (YYYYMMDDTHHMMSSZ)" / "Text"  
>>>"AC current drawn by the appliance (A) - AVG" / "Number"  
>>>"AC current drawn by the appliance (A) - MAX" / "Number"  
>>>"AC current drawn by the appliance (A) - MIN" / "Number"  
>>>"AC supply voltage availability (hrs) - SUM" / "Number"  
>>>"AC supply voltage availability (s) - SUM" / "Number"  
>>>"AC supply voltage to the appliance (V) - AVG" / "Number"  
>>>"AC supply voltage to the appliance (V) - MAX" / "Number"  
>>>"AC supply voltage to the appliance (V) - MIN" / "Number"  
>>>"Alarm cause" / "Long text"  
>>>"Alarm condition - DCNT - CNT" / "Positive or Zero integer"  
>>>"Alarm condition - DOOR - CNT" / "Positive or Zero integer"  
>>>"Alarm condition - FRZE - CNT" / "Positive or Zero integer"  
>>>"Alarm condition - HEAT - CNT" / "Positive or Zero integer"  
>>>"Alarm condition - POWR - CNT" / "Positive or Zero integer"  
>>>"Alarm condition (text) - DLY" / "Text"  
>>>"Alarm condition (text) - DLY" / "Text"  
>>>"Alarm corrective action" / "Long text"  
>>>"Alarm escalated to supervisor" / "Yes/No"  
>>>"Alarm reported - count" / "Positive or Zero integer"  
>>>"Alarm resolved" / "Yes/No"  
>>>"Alarm type" / "Text"  
>>>"Ambient relative humidity (%) - AVG" / "Number"  
>>>"Ambient relative humidity (%) - MAX" / "Number"  
>>>"Ambient relative humidity (%) - MIN" / "Number"  
>>>"Ambient temperature (°C) - AVG" / "Number"  
>>>"Ambient temperature (°C) - MAX" / "Number"  
>>>"Ambient temperature (°C) - MIN" / "Number"  
>>>"Appliance functional 0/1"  
>>>"Appliance functional/non-functional" / Option set "Appliance functional / non-functional"  
>>>"Assessment of technical fault" / "Long text"  
>>>"Audible or visible alarm" / Option set "Audible or visible alarm"  
>>>"Clean refrigerator with water and mild detergent" / "Yes/No"  
>>>"Clean the grill on the side of the refrigerator" / "Yes/No"  
>>>"Cold chain appliance installation report" / "Long text"  
>>>"Cold chain technician" / "User name"  
>>>"Compartment relative humidity (%) - AVG" / "Number"  
>>>"Compartment relative humidity (%) - MAX" / "Number"  
>>>"Compartment relative humidity (%) - MIN" / "Number"  
>>>"Compressor Electronic Unit temperature (°C) - AVG" / "Number"  
>>>"Compressor Electronic Unit temperature (°C) - MAX" / "Number"  
>>>"Compressor Electronic Unit temperature (°C) - MIN" / "Number"  
>>>"Compressor runtime (hrs) - SUM" / "Number"  
>>>"Compressor runtime (s) - SUM" / "Number"  
>>>"Compressor speed (rpm) - AVG" / "Number"  
>>>"Compressor speed (rpm) - MAX" / "Number"  
>>>"Compressor speed (rpm) - MIN" / "Number"  
>>>"Condenser temperature (°C) - AVG" / "Number"  
>>>"Condenser temperature (°C) - MAX" / "Number"  
>>>"Condenser temperature (°C) - MIN" / "Number"  
>>>"Corrective action - count" / "Positive or Zero integer"  
>>>"Daily inspection completed" / "Yes/No"  
>>>"DC current drawn by the appliance (A) - AVG" / "Number"  
>>>"DC current drawn by the appliance (A) - MAX" / "Number"  
>>>"DC current drawn by the appliance (A) - MIN" / "Number"  
>>>"DC supply voltage to the appliance (V) - AVG" / "Number"  
>>>"DC supply voltage to the appliance (V) - MAX" / "Number"  
>>>"DC supply voltage to the appliance (V) - MIN" / "Number"  
>>>"Defect image" / "Image"  
>>>"Door/lid opening (freezer/other compartment) (hrs) - SUM" / "Number"  
>>>"Door/lid opening (freezer/other compartment) (s) - SUM" / "Number"  
>>>"Door/lid opening (vaccine compartment) (hrs) - SUM" / "Number"  
>>>"Door/lid opening (vaccine compartment) (s) - SUM" / "Number"  
>>>"EMD battery remaining (d) - AVG" / "Number"  
>>>"EMD error codes (text) - DLY" / "Text"  
>>>"Equipment removed from cold chain appliance inventory" / "Yes/No"  
>>>"Equipment restored to service" / "Yes/No"  
>>>"Events" / "Text"  
>>>"Fan speed (%) - AVG" / "Number"  
>>>"Fan speed (%) - MAX" / "Number"  
>>>"Fan speed (%) - MIN" / "Number"  
>>>"File integrity check (text)" / "Text"  
>>>"Freezer Compartment Temperature (°C) - AVG" / "Number"  
>>>"Freezer Compartment Temperature (°C) - MAX" / "Number"  
>>>"Freezer Compartment Temperature (°C) - MIN" / "Number"  
>>>"Holdover, autonomy, or independence time (d) - AVG" / "Number"  
>>>"Instant DC current drawn by the appliance, power module 1 (A) - AVG" / "Number"  
>>>"Instant DC current drawn by the appliance, power module 2 (A) - AVG" / "Number"  
>>>"Instant DC supply voltage to the appliance, power module 1 (V) - AVG" / "Number"  
>>>"Instant DC supply voltage to the appliance, power module 2 (V) - AVG" / "Number"  
>>>"Instantaneous door/lid opening (freezer compartment) (hrs) - SUM" / "Number"  
>>>"Instantaneous door/lid opening (freezer compartment) (s) - SUM" / "Number"  
>>>"Instantaneous door/lid opening (vaccine compartment) (hrs) - SUM" / "Number"  
>>>"Instantaneous door/lid opening (vaccine compartment) (s) - SUM" / "Number"  
>>>"Interventions" / "Long text"  
>>>"Lid gasket checked for sealing when the lid is closed" / "Yes/No"  
>>>"Location accuracy (m) - AVG" / "Number"  
>>>"Logger battery remaining (d) - AVG" / "Number"  
>>>"Logger error codes (text) - DLY" / "Text"  
>>>"Main ON/OFF switch (hrs) - OFF - SUM" / "Number"  
>>>"Main ON/OFF switch (hrs) - ON - SUM" / "Number"  
>>>"Method of disposal" / "Long text"  
>>>"Monthly preventive maintenance - count" / "Positive or Zero integer"  
>>>"Number of door/lid openings (freezer/other compartment) - CNT" / "Number"  
>>>"Number of door/lid openings (vaccine compartment) - CNT" / "Number"  
>>>"Reason for disposal" / "Long text"  
>>>"Reason for repair request" / "Long text"  
>>>"Received at" / "Organisation unit"  
>>>"Received from" / "Organisation unit"  
>>>"Relative Time (DDDDHHMMSS)" / "Text"  
>>>"Repair request - count" / "Positive or Zero integer"  
>>>"Repair request completed" / "Date"  
>>>"Repair request submitted" / "Yes/No"  
>>>"Secondary Compressor Electronic Unit temperature (°C) - AVG" / "Number"  
>>>"Secondary Compressor Electronic Unit temperature (°C) - MAX" / "Number"  
>>>"Secondary Compressor Electronic Unit temperature (°C) - MIN" / "Number"  
>>>"Secondary Compressor runtime (hrs) - SUM" / "Number"  
>>>"Secondary Compressor runtime (s) - SUM" / "Number"  
>>>"Secondary Compressor speed (rpm) - AVG" / "Number"  
>>>"Secondary Compressor speed (rpm) - MAX" / "Number"  
>>>"Secondary Compressor speed (rpm) - MIN" / "Number"  
>>>"Secondary Condenser temperature (°C) - AVG" / "Number"  
>>>"Secondary Condenser temperature (°C) - MAX" / "Number"  
>>>"Secondary Condenser temperature (°C) - MIN" / "Number"  
>>>"Sent from" / "Organisation unit"  
>>>"Status - Lower alarm limit - Numeric" / "Number"  
>>>"Status - Lower alarm limit" / "Text"  
>>>"Status - Upper alarm limit - Numeric" / "Number"  
>>>"Status - Upper alarm limit" / "Text"  
>>>"Status" / "Text"  
>>>"Technical fault resolved" / "Yes/No"  
>>>"Temperature freezer sensor (°C) - AVG" / "Number"  
>>>"Temperature heater sensor (°C) - AVG" / "Number"  
>>>"Temperature recording - EMS data file upload" / "File"  
>>>"Temperature recording - manual - AVG" / "Number"  
>>>"Temperature recording - manual - MAX" / "Number"  
>>>"Temperature recording - manual - MIN" / "Number"  
>>>"Temperature regulation sensor (°C) - AVG" / "Number"  
>>>"Total high alarm time (hh:mm) - Numeric" / "Number"  
>>>"Total high alarm time (hh:mm)" / "Time"  
>>>"Total low alarm time (hh:mm) - Numeric" / "Number"  
>>>"Total low alarm time (hh:mm)" / "Time"  
>>>"Total time above 8.0°C (hh:mm)" / "Time"  
>>>"Total time above 8°C (hh:mm) - Numeric" / "Number"  
>>>"Total time below -0.5°C (hh:mm) - Numeric" / "Number"  
>>>"Total time below -0.5°C (hh:mm)" / "Time"  
>>>"Transferred to" / "Organisation unit"  
>>>"Urgency of repair request" / "Long text"  
>>>"Vaccine Compartment Temperature (°C / hrs) - < 0° C - SUM" / "Number"  
>>>"Vaccine Compartment Temperature (°C / hrs) - 0 - 2° C - SUM" / "Number"  
>>>"Vaccine Compartment Temperature (°C / hrs) - 2 - 8° C - SUM" / "Number"  
>>>"Water droplets wiped off from the inside wall" / "Yes/No"  
>>>"Water removed at the bottom of the refrigerator" / "Yes/No"  
>>>"Weekly preventive maintenance - count" / "Positive or Zero integer"  
>>
>>**Short name \***: same as "Name \* - CCE"  
>>**Code**: "[EMS_[PQS data field]_[Aggregation]]" for example "EMS_ACCD_AVG"  
>
>**Data collection**
>>**Domain Type \***: "Tracker"  
>>**Value type**: see above  
>>**Aggregation type**: "Sum"  
>>**Store zero data values**: (tag)
>
>**Disaggregation and Option sets**
>>**Category combination \***: "None"
>
>**Legend set**: (none)
>**Aggregation levels**
>>**Aggregation level(s)**: "Facility"
>**Groups**: (none)

### 2 Organisation units
#### 2.1 Organisation units
In addition to the national health facility register and structure (which is assumed to be configured in the country and for details are not provided), one OU is configured for the PQS catalogue repository:  
**Name \***: "World Health Organization PQS catalogue"  
**Short name \***: "WHO PQS catalogue"  

### 3 Programs
#### 3.1 Program
>**1 Program details**
>>**Name \***: "Cold chain appliance lifecycle management - CCE"  
>>**Short name \***: " Cold chain appliance lifecycle management - CCE"  
>>**Code**: "LMIS_CCE"  
>>**Color**: "#64B5F6"  
>>**Icon**: "cold chain outline"  
>>**Event category combination**: "None"  
>>**Minimum number of attributes required to search**: "1"  
>>**Maximum number of attributes required to search**: "0"  
>>**Start page in web Capture app**: "List of enrolled tracked entities"  
>
>**2 Enrollment: Settings**  
>>**Tracked entity type \***: select "Cold chain appliance"  
>>**Allow enrollment dates in the future**: "tag"  
>>**Do not create overdue events when automatically creating program stage events**: "tag"
>
>**3 Enrollment: Data**  
>>*Note that the list below only includes the Tracked entity attributes which are not yet included in the Tracked entity type (which appear inactive) and which have to be added.*  
>>**Selected Tracked entity attributes**:
>>>"Location / GIS Coordinates / Latitude"  
>>>"Location / GIS Coordinates / Longitude"  
>>>"Location accuracy"  
>>>"Place of installation"  
>>>"Refrigerator number"  
>>>"GTIN"  
>>>"GS1 GIAI"  
>>>"Unique identifier"  
>>>"Donor name"  
>>>"Date of donation"  
>>**Manage attributes - Searchable**: "tag all"  
>>**Display in list**: "tag all"  
>>**Desktop Display**: "Default"  
>>**Mobile Display**: "Default"  
>
>**4 Enrollment: Form**
>>**Section form**
>>>**1 PQS-Details**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Details"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Appliance identifier"  
>>>>>>"Title"  
>>>>>>"Appliance image"  
>>>>>>"Appliance PQS code"  
>>>>>>"Appliance model"  
>>>>>>"Status"  
>>>>>>"Date of acceptance"  
>>>>>>"Appliance PQS device type"  
>>>>>>"Product description"  
>>>>>>"Appliance manufacturer"  
>>>>>>"Manufacturers reference"  
>>>>>>"Country of manufacture"  
>>>>>>"Address / Details"  
>>>>>>"Telephone / Details"  
>>>>>>"Email / Details"  
>>>>>>"Website address"  
>>>>>>"Valid until / Details"  
>>>
>>>**2 PQS - Specifications - Product specifications main**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Specifications - Product specifications main"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Climate zone"  
>>>>>>"Minimum rated ambient temperature (°C)"  
>>>>>>"Freeze protection"  
>>>>>>"Relative humidity (min)"  
>>>>>>"Relative humidity (max)"  
>>>>>>"Humidity control"
>>>>>>"Hold over time (hrs:mn)"  
>>>>>>"External dimensions length (mm)"  
>>>>>>"External dimensions width (mm)"  
>>>>>>"External dimensions height (mm)"  
>>>>>>"Appliance tested at (°C)""  
>>>>>>"Fuel and refrigeration cycle"  
>>>>>>"Energy source"  
>>>>>>"Lining"  
>>>>>>"Energy consumption during freezing (kwh/24h)"  
>>>>>>"Energy consumption intermittent power (kwh/24h)"  
>>>>>>"Energy consumption cool down (kwh/24h)"  
>>>>>>"Energy consumption continuous power (kwh/24h)"  
>>>
>>>**3 PQS - Specifications - Product specifications additional refrigerator**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Specifications - Product specifications additional refrigerator"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Refrigerator vaccine storage capacity (l)"  
>>>>>>"Refrigerator's gross volume (l)"  
>>>>>>"Autonomy (hrs:mn)"  
>>>>>>"Refrigerant type"  
>>>>>>"Solar radiation ref period (kwh/m2/day)"  
>>>
>>>**4 PQS - Specifications - Product specifications additional freezer**
>>>>**Section setup**
>>>>>**Name \***: "QS - Specifications - Product specifications additional freezer"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Freezer type"  
>>>>>>"Freezer net volume"  
>>>>>>"Freezer's gross volume (l)"  
>>>>>>"Waterpack freezing capacity (kg/24h)"  
>>>>>>"Waterpack storage capacity (l)"  
>>>
>>>**5 PQS - Specifications - Field group 1**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Specifications - Field group 1"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Comments"  
>>>>>>"List of accessories"  
>>>>>>"List of spare parts, reference & price"  
>>>
>>>**6 PQS - Specifications - Price and shipping**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Specifications - Price and shipping"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Shipping volume (m3)"  
>>>>>>"Shippng weight (kg)"  
>>>>>>"Minimum order"  
>>>>>>"Units per package"  
>>>>>>"Incoterms"  
>>>>>>"Price 1"  
>>>>>>"Price 2"  
>>>>>>"Price 3"  
>>>>>>"Year of base price"  
>>>
>>>**7 PQS - Specifications - Quality standard**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Specifications - Quality standard"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Quality standard"  
>>>>>>"Quality standard (other)"  
>>>>>>"Specification reference"  
>>>
>>>**8 PQS - Specifications - Verification**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Specifications - Verification"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Verification laboratory"  
>>>>>>"Address / Verification"  
>>>>>>"Telephone / Verification"  
>>>>>>"Email / Verification"  
>>>>>>"Verification report reference"  
>>>
>>>**9 PQS - Product sites**
>>>>**Section setup**
>>>>>**Name \***: "PQS - Product sites*"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Organization name"  
>>>>>>"Address / Product sites"  
>>>
>>>**10 PQS - Status**
>>>>**Section setup**
>>>>>**Name \***: "Status"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Current"  
>>>>>>"Valid until / Status"  
>>>>>>"Note"  
>>>
>>>**11 EMS - Appliance**
>>>>**Section setup**
>>>>>**Name \***: "Appliance"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Appliance manufacturer serial number"  
>>>>>>"Appliance date of production"  
>>>>>>"File integrity check"  
>>>
>>>**12 EMS - Logger**
>>>>**Section setup**
>>>>>**Name \***: "EMS - Logger"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Logger manufacturer"  
>>>>>>"Logger model"  
>>>>>>"Logger serial number"  
>>>>>>"Logger identifier"  
>>>>>>"Logger date of production"  
>>>>>>"Logger software version"  
>>>>>>"Logger PQS code"  
>>>
>>>**13 EMS - Equipment Monitoring Device (EMD)**
>>>>**Section setup**
>>>>>**Name \***: "EMS - Equipment Monitoring Device (EMD)"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"EMD identifier"  
>>>>>>"EMD manufacturer"  
>>>>>>"EMD model"  
>>>>>>"EMD serial number"  
>>>>>>"EMD date of production"  
>>>>>>"EMD software version"  
>>>>>>"EMD PQS code"  
>>>
>>>**14 EMS - Compressor Electronic Unit**
>>>>**Section setup**
>>>>>**Name \***: "EMS - Compressor Electronic Unit"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Compressor Electronic Unit Manufacturer"  
>>>>>>"Compressor Electronic Unit Product Code"  
>>>>>>"Compressor Electronic Unit Software version"  
>>>>>>"Compressor Electronic Unit production date"  
>>>>>>"Secondary Compressor Electronic Unit Manufacturer"  
>>>>>>"Secondary Compressor Electronic Unit Product Code"  
>>>>>>"Secondary Compressor Electronic Unit Software version"  
>>>>>>"Secondary Compressor Electronic Unit production date"  
>>>
>>>**15 EMS - Location**
>>>>**Section setup**
>>>>>**Name \***: "EMS - Location"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Location / GIS Coordinates / Latitude"  
>>>>>>"Location / GIS Coordinates / Longitude"  
>>>>>>"Location accuracy"  
>>>
>>>**16 Facility specific information**
>>>>**Section setup**
>>>>>**Name \***: "Xx"  
>>>>>**Desktop display \***: "Listing"  
>>>>>**Mobile display \***: "Listing"  
>>>>
>>>>**Section tracked entity attributes**
>>>>>**Selected tracked entity attributes**:
>>>>>>"Place of installation"  
>>>>>>"Refrigerator number"  
>>>>>>"GTIN"  
>>>>>>"GS1 GIAI"  
>>>>>>"Unique identifier"  
>>>>>>"Donor name"  
>>>>>>"Date of donation"  
>
>**5 Program Stages**
>>**1 Appliance transfer**  
>>>**Basic information**  
>>>>**Name \***: "Appliance transfer"  
>>>
>>>**Data entry options**  
>>>>**Location type**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Sent from"  
>>>>>"Transferred to"  
>>>>>"Received from"  
>>>>>"Received at"  
>>>>
>>>>**Configure data items**    
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>**Customization form**: (none)  
>>
>>**2 Appliance installation**  
>>>**Basic information**  
>>>>**Name**: "Appliance installation"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Cold chain appliance installation report"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**3 Daily inspection**  
>>>**Basic information**  
>>>>**Name**: "Daily inspection"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Daily inspection completed"  
>>>>>"Appliance functional/non-functional"  
>>>>>"Appliance functional 0/1"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**4 Temperature recording**  
>>>**Basic information**  
>>>>**Name**: "Temperature recording"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Temperatur recording - EMS data file upload"  
>>>>>"Temperature recording - manual - AVG"  
>>>>>"Temperature recording - manual - MAX"  
>>>>>"Temperature recording - manual - MIN"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**5 Appliance alarm**  
>>>**Basic information**  
>>>>**Name**: "Appliance alarm"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Alarm type"  
>>>>>"Alarm cause"  
>>>>>"Alarm corrective action"  
>>>>>"Alarm resolved"  
>>>>>"Alarm escated to supervisor"    
>>>>>"Alarms reported - count"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**6 Weekly preventive maintenace**  
>>>**Basic information**  
>>>>**Name**: "Weekly preventive maintenance"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Lid gasket checked for sealing when the lid is closed"  
>>>>>"Water removed at the bottom of the refrigerator"  
>>>>>"Water droplets wiped off from the inside wall"  
>>>>>"Weekly preventive maintenance - count"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**7 Monthly preventive maintenance**  
>>>**Basic information**  
>>>>**Name**: "Monthly preventive maintenance"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Clean the grill on the side of the refrigerator"  
>>>>>"Clean refrigerator with water and mild detergent"   
>>>>>"Monthly preventive maintenance - count"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**8 Repair request**  
>>>**Basic information**  
>>>>**Name**: "Repair request"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Defect image"  
>>>>>"Reason for repair request"  
>>>>>"Repair request completed"  
>>>>>"Repair request submitted"  
>>>>>"Urgency of repair request"  
>>>>>"Cold chain technician"  
>>>>>"Repair request - count"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**9 Corrective maintenance**  
>>>**Basic information**  
>>>>**Name**: "Corrective maintenance"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Assessment of technical fault"  
>>>>>"Interventions"  
>>>>>"Technical fault resolved"  
>>>>>"Equipment restored to service"  
>>>>>"Corrective action - count"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>**Customization form**: (none)  
>>
>>**10 Appliance disposal**  
>>>**Basic information**  
>>>>**Name**: "Appliance disposal"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Reason for disposal"  
>>>>>"Method of disposal"  
>>>>>"Equipment removed from cold chain appliance inventory"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>>
>>**11 Equipment Monitoring System (EMS) data**  
>>>**Basic information**  
>>>>**Name**: "Equipment Monitoring System (EMS) data"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>
>>>>**Block data entry after completion**: tag  
>>>**Creation and scheduling**  
>>>>
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"AC current drawn by the appliance (A) - AVG"  
>>>>>"AC current drawn by the appliance (A) - MAX"  
>>>>>"AC current drawn by the appliance (A) - MIN"  
>>>>>"AC supply voltage availability (hrs) - SUM"  
>>>>>"AC supply voltage availability (s) - SUM"  
>>>>>"AC supply voltage to the appliance (V) - AVG"  
>>>>>"AC supply voltage to the appliance (V) - MAX"  
>>>>>"AC supply voltage to the appliance (V) - MIN"  
>>>>>"Alarm condition (text) - DLY"  
>>>>>"Alarm condition - DCNT - CNT"  
>>>>>"Alarm condition - DCNTACK - CNT"  
>>>>>"Alarm condition - DOOR - CNT"  
>>>>>"Alarm condition - DOORACK - CNT"  
>>>>>"Alarm condition - FRZE - CNT"  
>>>>>"Alarm condition - FRZEACK - CNT"  
>>>>>"Alarm condition - HEAT - CNT"  
>>>>>"Alarm condition - HEATACK - CNT"  
>>>>>"Alarm condition - POWR - CNT"  
>>>>>"Alarm condition - POWRACK - CNT"  
>>>>>"Ambient relative humidity (%) - AVG"  
>>>>>"Ambient relative humidity (%) - MAX"  
>>>>>"Ambient relative humidity (%) - MIN"  
>>>>>"Ambient temperature (°C) - AVG"  
>>>>>"Ambient temperature (°C) - MAX"  
>>>>>"Ambient temperature (°C) - MIN"  
>>>>>"Compartment relative humidity (%) - AVG"  
>>>>>"Compartment relative humidity (%) - MAX"  
>>>>>"Compartment relative humidity (%) - MIN"  
>>>>>"Compressor Electronic Unit temperature (°C) - AVG"  
>>>>>"Compressor Electronic Unit temperature (°C) - MAX"  
>>>>>"Compressor Electronic Unit temperature (°C) - MIN"  
>>>>>"Compressor runtime (hrs) - SUM"  
>>>>>"Compressor runtime (s) - SUM"  
>>>>>"Compressor speed (rpm) - AVG"  
>>>>>"Compressor speed (rpm) - MAX"  
>>>>>"Compressor speed (rpm) - MIN"  
>>>>>"Condenser temperature (°C) - AVG"  
>>>>>"Condenser temperature (°C) - MAX"  
>>>>>"Condenser temperature (°C) - MIN"  
>>>>>"DC current drawn by the appliance (A) - AVG"  
>>>>>"DC current drawn by the appliance (A) - MAX"  
>>>>>"DC current drawn by the appliance (A) - MIN"  
>>>>>"DC supply voltage to the appliance (V) - AVG"  
>>>>>"DC supply voltage to the appliance (V) - MAX"  
>>>>>"DC supply voltage to the appliance (V) - MIN"  
>>>>>"DC voltage (V) - MAX"  
>>>>>"DC voltage (V) - MIN"  
>>>>>"Door/lid opening (freezer/other compartment) (hrs) - SUM"  
>>>>>"Door/lid opening (freezer/other compartment) (s) - SUM"  
>>>>>"Door/lid opening (vaccine compartment) (hrs) - SUM"  
>>>>>"Door/lid opening (vaccine compartment) (s) - SUM"  
>>>>>"EMD battery remaining (d) - AVG"  
>>>>>"EMD error codes (text) - DLY"  
>>>>>"Fan speed (%) - AVG"  
>>>>>"Fan speed (%) - MAX"  
>>>>>"Fan speed (%) - MIN"  
>>>>>"File integrity check (text)"  
>>>>>"Freezer Compartment Temperature (°C) - AVG"  
>>>>>"Freezer Compartment Temperature (°C) - MAX"  
>>>>>"Freezer Compartment Temperature (°C) - MIN"  
>>>>>"Holdover, autonomy, or independence time (d) - AVG"  
>>>>>"Instant DC current drawn by the appliance, power module 1 (A) - AVG"  
>>>>>"Instant DC current drawn by the appliance, power module 2 (A) - AVG"  
>>>>>"Instant DC supply voltage to the appliance, power module 1 (V) - AVG"  
>>>>>"Instant DC supply voltage to the appliance, power module 2 (V) - AVG"  
>>>>>"Instantaneous door/lid opening (freezer compartment) (hrs) - SUM"  
>>>>>"Instantaneous door/lid opening (freezer compartment) (s) - SUM"  
>>>>>"Instantaneous door/lid opening (vaccine compartment) (hrs) - SUM"  
>>>>>"Instantaneous door/lid opening (vaccine compartment) (s) - SUM"  
>>>>>"Location accuracy (m) - AVG"  
>>>>>"Logger battery remaining (d) - AVG"  
>>>>>"Logger error codes (text) - DLY"  
>>>>>"Main ON/OFF switch (hrs) - OFF - SUM"  
>>>>>"Main ON/OFF switch (hrs) - ON - SUM"  
>>>>>"Number of door/lid openings (freezer/other compartment) - CNT"  
>>>>>"Number of door/lid openings (vaccine compartment) - CNT"  
>>>>>"Secondary Compressor Electronic Unit temperature (°C) - AVG"  
>>>>>"Secondary Compressor Electronic Unit temperature (°C) - MAX"  
>>>>>"Secondary Compressor Electronic Unit temperature (°C) - MIN"  
>>>>>"Secondary Compressor runtime (hrs) - SUM"  
>>>>>"Secondary Compressor runtime (s) - SUM"  
>>>>>"Secondary Compressor speed (rpm) - AVG"  
>>>>>"Secondary Compressor speed (rpm) - MAX"  
>>>>>"Secondary Compressor speed (rpm) - MIN"  
>>>>>"Secondary Condenser temperature (°C) - AVG"  
>>>>>"Secondary Condenser temperature (°C) - MAX"  
>>>>>"Secondary Condenser temperature (°C) - MIN"  
>>>>>"Temperature freezer sensor (°C) - AVG"  
>>>>>"Temperature heater sensor (°C) - AVG"  
>>>>>"Temperature recording - EMS data file upload"  
>>>>>"Temperature regulation sensor (°C) - AVG"  
>>>>>"Vaccine Compartment Temperature (°C) - AVG"  
>>>>>"Vaccine Compartment Temperature (°C) - MAX"  
>>>>>"Vaccine Compartment Temperature (°C) - MIN"  
>>>>>"Vaccine Compartment Temperature (°C / hrs) - < 0° C - SUM"  
>>>>>"Vaccine Compartment Temperature (°C / hrs) - 0 - 2° C - SUM"  
>>>>>"Vaccine Compartment Temperature (°C / hrs) - 2 - 8° C - SUM"  
>>>>>"Vaccine Compartment Temperature (°C / hrs) - > 8° C - SUM"  
>>>>>"zdoor"  
>>>>>"zsvd"  
>>>>>"ztice"  
>>>>>"ztlhialarm"  
>>>>>"ztloalarm"  
>>>>>"ztsur"  
>>>
>>>**Program stage form**  
>>>>**Section form** 
>>>>>**Compartment data** 
>>>>>>"Compartment relative humidity (%) - MIN"  
>>>>>>"Compartment relative humidity (%) - AVG"  
>>>>>>"Compartment relative humidity (%) - MAX"  
>>>>>>"Freezer Compartment Temperature (°C) - MIN"  
>>>>>>"Freezer Compartment Temperature (°C) - AVG"  
>>>>>>"Freezer Compartment Temperature (°C) - MAX"  
>>>>>>"Holdover, autonomy, or independence time (d) - AVG"  
>>>>>>"Vaccine Compartment Temperature (°C) - MIN"  
>>>>>>"Vaccine Compartment Temperature (°C) - AVG"  
>>>>>>"Vaccine Compartment Temperature (°C) - MAX"  
>>>>>>"Vaccine Compartment Temperature (°C / hrs) - < 0° C - SUM"  
>>>>>>"Vaccine Compartment Temperature (°C / hrs) - 0 - 2° C - SUM"  
>>>>>>"Vaccine Compartment Temperature (°C / hrs) - 2 - 8° C - SUM"  
>>>>>>"Vaccine Compartment Temperature (°C / hrs) - > 8° C - SUM"  
>>>>>
>>>>>**Appliance power supply** 
>>>>>>"AC current drawn by the appliance (A) - MIN"  
>>>>>>"AC current drawn by the appliance (A) - AVG"  
>>>>>>"AC current drawn by the appliance (A) - MAX"  
>>>>>>"AC supply voltage availability (s) - SUM"  
>>>>>>"AC supply voltage availability (hrs) - SUM"  
>>>>>>"AC supply voltage to the appliance (V) - MIN"  
>>>>>>"AC supply voltage to the appliance (V) - AVG"  
>>>>>>"AC supply voltage to the appliance (V) - MAX"  
>>>>>>"DC current drawn by the appliance (A) - MIN"  
>>>>>>"DC current drawn by the appliance (A) - AVG"  
>>>>>>"DC current drawn by the appliance (A) - MAX"  
>>>>>>"DC supply voltage to the appliance (V) - MIN"  
>>>>>>"DC supply voltage to the appliance (V) - AVG"  
>>>>>>"DC supply voltage to the appliance (V) - MAX"  
>>>>>>"DC voltage (V) - MIN"  
>>>>>>"DC voltage (V) - MAX"  
>>>>>>"Main ON/OFF switch (hrs) - ON - SUM"  
>>>>>>"Main ON/OFF switch (hrs) - OFF - SUM"  
>>>>>
>>>>>**Appliance ambience** 
>>>>>>"Ambient relative humidity (%) - MIN"  
>>>>>>"Ambient relative humidity (%) - AVG"  
>>>>>>"Ambient relative humidity (%) - MAX"  
>>>>>>"Ambient temperature (°C) - MIN"  
>>>>>>"Ambient temperature (°C) - AVG"  
>>>>>>"Ambient temperature (°C) - MAX"  
>>>>>
>>>>>**Compressor performance** 
>>>>>>"Compressor Electronic Unit temperature (°C) - MIN"  
>>>>>>"Compressor Electronic Unit temperature (°C) - AVG"  
>>>>>>"Compressor Electronic Unit temperature (°C) - MAX"  
>>>>>>"Compressor runtime (s) - SUM"  
>>>>>>"Compressor runtime (hrs) - SUM"  
>>>>>>"Compressor speed (rpm) - MIN"  
>>>>>>"Compressor speed (rpm) - AVG"  
>>>>>>"Compressor speed (rpm) - MAX"  
>>>>>>"Secondary Compressor Electronic Unit temperature (°C) - MIN"  
>>>>>>"Secondary Compressor Electronic Unit temperature (°C) - AVG"  
>>>>>>"Secondary Compressor Electronic Unit temperature (°C) - MAX"  
>>>>>>"Secondary Compressor runtime (s) - SUM"  
>>>>>>"Secondary Compressor runtime (hrs) - SUM"  
>>>>>>"Secondary Compressor speed (rpm) - MIN"  
>>>>>>"Secondary Compressor speed (rpm) - AVG"  
>>>>>>"Secondary Compressor speed (rpm) - MAX"  
>>>>>
>>>>>**Condenser performance** 
>>>>>>"Condenser temperature (°C) - MIN"  
>>>>>>"Condenser temperature (°C) - AVG"  
>>>>>>"Condenser temperature (°C) - MAX"  
>>>>>>"Secondary Condenser temperature (°C) - MIN"  
>>>>>>"Secondary Condenser temperature (°C) - AVG"  
>>>>>>"Secondary Condenser temperature (°C) - MAX"  
>>>>>
>>>>>**Logger data** 
>>>>>>"Logger battery remaining (d) - AVG"  
>>>>>>"Logger error codes (text) - DLY"  
>>>>>>"Alarm condition (text) - DLY"  
>>>>>>"Alarm condition - DCNT - CNT"  
>>>>>>"Alarm condition - DCNTACK - CNT"  
>>>>>>"Alarm condition - DOOR - CNT"  
>>>>>>"Alarm condition - DOORACK - CNT"  
>>>>>>"Alarm condition - FRZE - CNT"  
>>>>>>"Alarm condition - FRZEACK - CNT"  
>>>>>>"Alarm condition - HEAT - CNT"  
>>>>>>"Alarm condition - HEATACK - CNT"  
>>>>>>"Alarm condition - POWR - CNT"  
>>>>>>"Alarm condition - POWRACK - CNT"  
>>>>>
>>>>>**EMD data** 
>>>>>>"EMD battery remaining (d) - AVG"  
>>>>>>"EMD error codes (text) - DLY"  
>>>>>>"Location accuracy (m) - AVG"  
>>>>>>"File integrity check (text)"  
>>>>>
>>>>>**Appliance door/lid** 
>>>>>>"Door/lid opening (vaccine compartment) (s) - SUM"  
>>>>>>"Door/lid opening (vaccine compartment) (hrs) - SUM"  
>>>>>>"Instantaneous door/lid opening (vaccine compartment) (s) - SUM"  
>>>>>>"Instantaneous door/lid opening (vaccine compartment) (hrs) - SUM"  
>>>>>>"Number of door/lid openings (vaccine compartment) - CNT"  
>>>>>>"Door/lid opening (freezer/other compartment) (s) - SUM"  
>>>>>>"Door/lid opening (freezer/other compartment) (hrs) - SUM"  
>>>>>>"Instantaneous door/lid opening (freezer compartment) (s) - SUM"  
>>>>>>"Instantaneous door/lid opening (freezer compartment) (hrs) - SUM"  
>>>>>>"Number of door/lid openings (freezer/other compartment) - CNT"  
>>>>>
>>>>>**Fan**  
>>>>>>"Fan speed (%) - MIN"  
>>>>>>"Fan speed (%) - AVG"  
>>>>>>"Fan speed (%) - MAX"  
>>>>>
>>>>>**Status**  
>>>>>>"Status"  
>>>>>
>>>>>**Manufacturer specific data objects**  
>>>>>>"DC voltage (V) - MAX" / "Number"  
>>>>>>"DC voltage (V) - MIN" / "Number"  
>>>>>>"Instant DC current drawn by the appliance, power module 1 (A) - AVG"  
>>>>>>"Instant DC current drawn by the appliance, power module 2 (A) - AVG"  
>>>>>>"Instant DC supply voltage to the appliance, power module 1 (V) - AVG"  
>>>>>>"Instant DC supply voltage to the appliance, power module 2 (V) - AVG"  
>>>>>>"Temperature freezer sensor (°C) - AVG"  
>>>>>>"Temperature heater sensor (°C) - AVG"  
>>>>>>"Temperature recording - EMS data file upload"  
>>>>>>"Temperature regulation sensor (°C) - AVG"  
>>>>>>"zdoor"  
>>>>>>"zsvd"  
>>>>>>"ztice"  
>>>>>>"ztlhialarm"  
>>>>>>"ztloalarm"  
>>>>>>"ztsur"  
>>
>>**12 Fridge-tag**  
>>>**Basic information**  
>>>>**Name**: "Fridge-tag"  
>>>
>>>**Data entry options**  
>>>>**Location typea**: "Do not collect location data"  
>>>>**Allow multiple events in this stage**: tag  
>>>>**Validation strategy**: "On complete"  
>>>>**Block data entry after completion**: tag  
>>>
>>>**Creation and scheduling**  
>>>>**Scheduled days from reference date**: "0"  
>>>>**Reference date for scheduling**: "Incident date"  
>>>>**Hide scheduled date**: tag  
>>>
>>>**Data**  
>>>>**Program stage data**  
>>>>>"Events"  
>>>>>"Events - Count"  
>>>>>"Status"  
>>>>>"Total high alarm time (hh:mm)"  
>>>>>"Total high alarm time (hh:mm) - Numeric"  
>>>>>"Total low alarm time (hh:mm)"  
>>>>>"Total low alarm time (hh:mm) - Numeric"  
>>>>>"Total time above 8.0°C (hh:mm)"  
>>>>>"Total time above 8°C (hh:mm) - Numeric"  
>>>>>"Total time below -0.5°C (hh:mm)"  
>>>>>"Total time below -0.5°C (hh:mm) - Numeric"  
>>>>
>>>>**Configure data items**  
>>>>>**Display in reports**: tag all  
>>>
>>>**Program stage form**  
>>>>**Basic form**  
>>>
>>>**Customization form**: (none)  
>
>**6 Notifications**
>>**Notifications**: (none)
>
>**7 Access and Sharing**
>>**Access level**: "Open"  
>>**Organisation unit access**: assign acces as needed but include "World Health Organization PQS catalogue"  
>>**Role access**: (configure specifically if required)  
>
>**8 Customization**: (none)

#### 3.2 Tracked entity type
>**Basic information**
>>**Name \***: "Cold chain appliance - CCE"  
>>**Short name \***: "Cold chain appliance - CCE"  
>>**Location type**: "Do not collect location data"  
>>**Minimum number of attributes required to search**: "1"  
>>**Maximum number of attributes required to search**: "0"  
>
>**Tracked entity type attributes**:
>>"Address / Details"  
>>"Address / Product sites"  
>>"Address / Verification"  
>>"Ambient temperature during testing (°C)"  
>>"Appliance PQS code"  
>>"Appliance PQS device type"  
>>"Appliance date of production"  
>>"Appliance identifier"  
>>"Appliance image"  
>>"Appliance manufacturer"  
>>"Appliance manufacturer serial number"  
>>"Appliance model"  
>>"Appliance tested at (°C)"  
>>"Autonomy (hrs:mn)"  
>>"Climate zone"  
>>"Comments"  
>>"Compressor Electronic Unit Manufacturer"  
>>"Compressor Electronic Unit Product Code"  
>>"Compressor Electronic Unit Software version"  
>>"Compressor Electronic Unit production date"  
>>"Country ID"  
>>"Country of manufacture"  
>>"Current"  
>>"Date of acceptance"  
>>"EMD PQS code"  
>>"EMD date of production"  
>>"EMD identifier"  
>>"EMD manufacturer"  
>>"EMD model"  
>>"EMD serial number"  
>>"EMD software version"  
>>"Electronic product information"  
>>"Email / Details"  
>>"Email / Verification"  
>>"Energy consumption continuous power (kwh/24h)"  
>>"Energy consumption cool down (kwh/24h)"  
>>"Energy consumption during freezing (kwh/24h)"  
>>"Energy consumption intermittent power (kwh/24h)"  
>>"Energy source"  
>>"External dimensions height (mm)"  
>>"External dimensions length (mm)"  
>>"External dimensions width (mm)"  
>>"File integrity check"
>>"Freeze protection"
>>"Freezer net volume"
>>"Freezer type"
>>"Freezer's gross volume (l)"
>>"Fuel and refrigeration cycle"
>>"Hold over time (hrs:mn)"
>>"Humidity control"
>>"Incoterms"
>>"Lining"
>>"List of accessories"
>>"List of spare parts, reference & price"
>>"Logger PQS code"
>>"Logger date of production"
>>"Logger identifier"
>>"Logger manufacturer"
>>"Logger model"
>>"Logger serial number"
>>"Logger software version"
>>"Manufacturers"
>>"Manufacturers reference"
>>"Minimum order"
>>"Minimum rated ambient temperature (°C)"
>>"Note"
>>"Organization name"
>>"Performance at (°C)"
>>"Price 1"
>>"Price 2"
>>"Price 3"
>>"Product description"
>>"Quality standard"
>>"Quality standard (other)"
>>"Refrigerant type"
>>"Refrigerator vaccine storage capacity (l)"
>>"Refrigerator's gross volume (l)"
>>"Relative humidity (max)"
>>"Relative humidity (min)"
>>"Secondary Compressor Electronic Unit Manufacturer"
>>"Secondary Compressor Electronic Unit Product Code"
>>"Secondary Compressor Electronic Unit Software version"
>>"Secondary Compressor Electronic Unit production date"
>>"Shipping volume (m3)"
>>"Shippng weight (kg)"
>>"Solar radiation ref period (kwh/m2/day)"
>>"Specification reference"
>>"Status"
>>"Telephone / Details"
>>"Telephone / Verification"
>>"Title"
>>"Unique identifier"
>>"Units per package"
>>"Valid until / Details"
>>"Valid until / Status"
>>"Verification laboratory"
>>"Verification report reference"
>>"Waterpack freezing capacity (kg/24h)"
>>"Waterpack storage capacity (l)"
>>"Website address"
>>"Year of base price"
>
>**Display in list**: tag all  
>**Searchable**: tag all except for "Appliance image"

#### 3.3 Tracked entity attributes
>**Basic information**
>>**Name \***: 
>>>"Appliance identifier" / "Text" / "id"
>>>"Title" / "Text" / "title"
>>>"Appliance image" / "Image" / "main_image"
>>>"Appliance PQS code" / "Text" / "details.imd-pqs_code"
>>>"Appliance model" / "Text" / "details.product_name"
>>>"Status" / "Text" / "details.status"
>>>"Date of acceptance" / "Text" / "details.date_of_acceptance"
>>>"Appliance PQS device type" / "Text" / "details.appliance_type"
>>>"Product description" / "Text" / "details.product_description"
>>>"Appliance manufacturer" / "Text" / "details.manufacturer"
>>>"Manufacturers reference" / "Text" / "details.manufacturers_reference"
>>>"Country of manufacture" / "Text" / "details.country_of_manufacture"
>>>"Address / Details" / "Text" / "details.address"
>>>"Telephone / Details" / "Text" / "details.telephone"
>>>"Email / Details" / "Text" / "details.email"
>>>"Website address" / "Text" / "details.website_address"
>>>"Valid until / Details" / "Text" / "details.valid_until"
>>>"Climate zone" / "Text" / "specifications.product_specifications_main.climate_zone"
>>>"Minimum rated ambient temperature (°C)" / "Text" / "specifications.product_specifications_main.minimum_rated_ambient_temperature_(°c)"
>>>"Freeze protection" / "Text" / "specifications.product_specifications_main.freeze_protection"
>>>"Relative humidity (min)" / "Text" / "specifications.product_specifications_main.relative_humidity_(min)"
>>>"Relative humidity (max)" / "Text" / "specifications.product_specifications_main.relative_humidity_(max)"
>>>"Humidity control" / "Text" / "specifications.product_specifications_main.humidity_control"
>>>"Hold over time (hrs:mn)" / "Text" / "specifications.product_specifications_main.hold_over_time_(hours:mn)"
>>>"External dimensions length (mm)" / "Text" / "specifications.product_specifications_main.external_dimensions_length_(mm)"
>>>"External dimensions width (mm)" / "Text" / "specifications.product_specifications_main.external_dimensions_width_(mm)"
>>>"External dimensions height (mm)" / "Text" / "specifications.product_specifications_main.external_dimensions_height_(mm)"
>>>"Appliance tested at (°C)" / "Text" / "specifications.product_specifications_main.appliance_tested_at_(°c)"
>>>"Performance at (°C)" / "Text" / "specifications.product_specifications_main.performance_at_(°c)"
>>>"Ambient temperature during testing (°C)" / "Text" / "specifications.product_specifications_main.ambient_temperature_during_testing_(°c)"
>>>"Fuel and refrigeration cycle" / "Text" / "specifications.product_specifications_main.fuel_and_refrigeration_cycle"
>>>"Energy source" / "Text" / "specifications.product_specifications_main.energy_source"
>>>"Lining" / "Text" / "specifications.product_specifications_main.lining"
>>>"Energy consumption during freezing (kwh/24h)" / "Text" / "specifications.product_specifications_main.energy_consumption_during_freezing_(kwh/24h)"
>>>"Energy consumption intermittent power (kwh/24h)" / "Text" / "specifications.product_specifications_main.energy_consumption_intermittent_power_(kwh/24h)"
>>>"Energy consumption cool down (kwh/24h)" / "Text" / "specifications.product_specifications_main.energy_consumption_cool_down_(kwh/24h)"
>>>"Energy consumption continuous power (kwh/24h)" / "Text" / "specifications.product_specifications_main.energy_consumption_continuous_power_(kwh/24h)"
>>>"Refrigerator vaccine storage capacity (l)" / "Text" / "specifications.product_specifications_additional_refrigerator.refrigerator_vaccine_storage_capacity(l)"
>>>"Refrigerator's gross volume (l)" / "Text" / "specifications.product_specifications_additional_refrigerator.refrigerator's_gross_volume_(litres)"
>>>"Autonomy (hrs:mn)" / "Text" / "specifications.product_specifications_additional_refrigerator.autonomy_(hrs:mn)"
>>>"Refrigerant type" / "Text" / "specifications.product_specifications_additional_refrigerator.refrigerant_type"
>>>"Solar radiation ref period (kwh/m2/day)" / "Text" / "specifications.product_specifications_additional_refrigerator.solar_radiation_ref_period_(kwh/m2/day)"
>>>"Freezer type" / "Text" / "specifications.product_specifications_additional_refrigerator.freezer_type"
>>>"Freezer net volume" / "Text" / "specifications.product_specifications_additional_refrigerator.freezer_net_volume"
>>>"Freezer's gross volume (l)" / "Text" / "specifications.product_specifications_additional_refrigerator.freezer's_gross_volume_(litres)"
>>>"Waterpack freezing capacity (kg/24h)" / "Text" / "specifications.product_specifications_additional_refrigerator.waterpack_freezing_capacity_(kg/24_hrs)"
>>>"Waterpack storage capacity (l)" / "Text" / "specifications.product_specifications_additional_refrigerator.waterpack_storage_capacity_(litres)"
>>>"Comments" / "Long text" / "specifications.field_group_1.comments"
>>>"List of accessories" / "Text" / "specifications.field_group_1.list_of_accessories"
>>>"List of spare parts, reference & price" / "Text" / "specifications.field_group_1.list_of_spare_parts,_reference_&_price"
>>>"Shipping volume (m3)" / "Text" / "specifications.price_and_shipping.shipping_volume_(m3)"
>>>"Shipping weight (kg)" / "Text" / "specifications.price_and_shipping.shipping_weight_(kg)"
>>>"Minimum order" / "Text" / "specifications.price_and_shipping.minimum_order"
>>>"Units per package" / "Text" / "specifications.price_and_shipping.units_per_package"
>>>"Incoterms" / "Text" / "specifications.price_and_shipping.incoterms"
>>>"Price 1" / "Text" / "specifications.price_and_shipping.price_1"
>>>"Price 2" / "Text" / "specifications.price_and_shipping.price_2"
>>>"Price 3" / "Text" / "specifications.price_and_shipping.price_3"
>>>"Year of base price" / "Text" / "specifications.price_and_shipping.year_of_base_price"
>>>"Quality standard" / "Text" / "specifications.quality_standard.quality_standard"
>>>"Quality standard (other)" / "Text" / "specifications.quality_standard.quality_standard_(other)"
>>>"Specification reference" / "Text" / "specifications.quality_standard.specification_reference"
>>>"Verification laboratory" / "Text" / "specifications.verification.verification_laboratory"
>>>"Address / Verification" / "Text" / "specifications.verification.address"
>>>"Telephone / Verification" / "Text" / "specifications.verification.telephone"
>>>"Email / Verification" / "Text" / "specifications.verification.email"
>>>"Verification report reference" / "Text" / "specifications.verification.verification_report_reference"
>>>"Organization name" / "Text" / "product_sites.organization_name"
>>>"Address / Product sites" / "Text" / "product_sites.address"
>>>"Current" / "Text" / "status.current"
>>>"Valid until / Status" / "Text" / "status.valid_until"
>>>"Note" / "Text" / "status.note"
>
>**Data collection**
>>**Values type**: please refer to the list just above
>
>**Data handling**: (no settings)  
>**Search performance**: (no settings)  
>**Legends**: (no settings)  
>**Attributes** please refer to the list just above  

#### 3.4 Program rules
Programs rules are used to convert text options, for example "functional" into a numeric value, for example "1" in order to use them for visualisations or for counting the number of event data items (for example counting the number of reported alarms) for showing in visualisations.

>**1 CCE - Alarm report - count**  
>>**Basic information**  
>>>**Name \***: "CCE - Alarm report - count"  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>**Expression**  
>>>**Edit condition expression**: "d2:hasValue(#{CCE - Alarms reported - PRV})"  
>>**Actions**  
>>>**Edit action**  
>>>>**Action type \***: "Assign value"  
>>>>**Data element to assign to***: "Alarms reported - count"  
>>>>**Expression \***  
>>>>>**Edit expression**: "1"  
>
>**2 CCE - Appliance - assign 0 "Non-functional"**  
>>**Basic information**  
>>>**Name \***: "CCE - Appliance - assign 0 "Non-functional""  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Program stage trigger rule**: "Daily inspection"  
>>**Expression**  
>>>**Edit condition expression**: "d2:hasValue(#{CCE - Appliance functional non-functional - PRV}) && #{CCE - Appliance functional non-functional - PRV} == 'Non-functional'"  
>>**Actions**  
>>>**Edit action**  
>>>>**Action type \***: "Assign value"  
>>>>**Data element to assign to***: "Appliance functional 0/1"  
>>>>**Expression \***  
>>>>>**Edit expression**: "0"  
>
>**3 CCE - Appliance - assign 0 "Functional"**  
>>**Basic information**  
>>>**Name \***: "CCE - Appliance - assign 1 "Functional""  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Program stage trigger rule**: "Daily inspection"  
>>>**Priority**: "1"  
>>**Expression**  
>>>**Edit condition expression**: "d2:hasValue(#{CCE - Appliance functional non-functional - PRV}) && #{CCE - Appliance functional non-functional - PRV}=='Functional'"  
>>**Actions**  
>>>**Edit action**  
>>>>**Action type \***: "Assign value"  
>>>>**Data element to assign to***: "Appliance functional 0/1"  
>>>>**Expression \***  
>>>>>**Edit expression**: "1"  
>
>**4 CCE - Corrective maintenance - count**  
>>**Basic information**  
>>>**Name \***: "CCE - Corrective maintenance - count"  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Program stage trigger rule**: "Corrective maintenance"  
>>**Expression**  
>>>**Edit condition expression**: "d2:hasValue(#{CCE - Corrective action - PRV})"  
>>**Actions**  
>>>**Edit action**  
>>>>**Action type \***: "Assign value"  
>>>>**Data element to assign to***: "Corrective action - count"  
>>>>**Expression \***  
>>>>>**Edit expression**: "1"  
>
>**5 CCE - Monthly preventive maintenance - count**  
>>**Basic information**  
>>>**Name \***: "CCE - Monthly preventive maintenance - count"  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Program stage trigger rule**: "Monthly preventive maintenance"  
>>**Expression**  
>>>**Edit condition expression**: "d2:hasValue(#{CCE - Clean the grill on the side of the refrigerator - PRV})"  
>>**Actions**  
>>>**Edit action**  
>>>>**Action type \***: "Assign value"  
>>>>**Data element to assign to***: "Monthly preventive maintenance - count"  
>>>>**Expression \***  
>>>>>**Edit expression**: "1"  
>
>**6 CCE - Repair request - count**  
>>**Basic information**  
>>>**Name \***: "CCE - Repair request - count"  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Program stage trigger rule**: "Repair request"  
>**Expression**  
>>>**Edit condition expression**: "d2:hasValue(#{CCE - Repair request - PRV})"  
>>**Actions**  
>>>**Edit action**  
>>>>**Action type \***: "Assign value"  
>>>>**Data element to assign to***: "Repair request - count"  
>>>>**Expression \***  
>>>>>**Edit expression**: "1"  
>
>**7 CCE - Weekly preventive maintenance - count**  
>>**Basic information**  
>>>**Name \***: "CCE - Weekly preventive maintenance - count"  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Program stage trigger rule**: "Weekly preventive maintenance"  
>>**Expression**  
>>>**Edit condition expression**: "d2:hasValue(#{CCE - Lid gasket checked for sealing when the lid is closed - PRV})"  
>>**Actions**  
>>>**Edit action**  
>>>>**Action type \***: "Assign value"  
>>>>**Data element to assign to***: "Weekly preventive maintenance - count"  
>>>>**Expression \***  
>>>>>**Edit expression**: "1"  

#### 3.5 Program rule variables
>**1 CCE - Alarms reported - PRV**
>>**Basic information**  
>>>**Name \***: "CCE - Alarms reported - PRV"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Alarm cause"  
>
>**2 CCE - Appliance functional non-functional - PRV**
>>**Basic information**  
>>>**Name \***: "CCE - Appliance functional non-functional - PRV"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Appliance functional/non-functional"  
>
>**3 CCE - Appliance identifier**
>>**Basic information**  
>>>**Name \***: "CCE - Appliance identifier"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Appliance identifier"  
>
>**4 CCE - Clean the grill on the side of the refrigerator - PRV**
>>**Basic information**  
>>>**Name \***: "CCE - Clean the grill on the side of the refrigerator - PRV"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Clean the grill on the side of the refrigerator"  
>
>**5 CCE - Corrective action - PRV**
>>**Basic information**  
>>>**Name \***: "CCE - Corrective action - PRV"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Assessment of technical fault"  
>
>**6 CCE - Lid gasket checked for sealing when the lid is closed - PRV**
>>**Basic information**  
>>>**Name \***: "CCE - Lid gasket checked for sealing when the lid is closed - PRV"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Lid gasket checked for sealing when the lid is closed"  
>
>**7 CCE - Repair request - PRV**
>>**Basic information**  
>>>**Name \***: "CCE - Repair request - PRV"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Reason for repair request"  
>
>**8 CCE - Temperature recording - current - PRV**
>>**Basic information**  
>>>**Name \***: "CCE - Temperature recording - current - PRV"  
>>
>>**Configuration**  
>>>**Program \***: "Cold chain appliance lifecycle management - CCE"  
>>>**Source type \***: "Data element from current event"  
>>>**Data element \***: "Temperature recording - manual - MIN"  

### 4 Option sets
#### 4.1 Option sets
>**1 CCE - Alarm count 0/1**
>>**Basic information**  
>>>**Name \***: "CCE - Alarm count 0/1"  
>>>**Value type**: "Number"  
>>
>>**Options**  
>>>**Options**  
>>>>**0**
>>>>>**Name \***: "0"  
>>>>>**Code \***: "0"  
>>>>
>>>>**1**
>>>>>**Name \***: "1"  
>>>>>**Code \***: "1"  
>
>**2 CCE - Alarm type**
>>**Basic information**  
>>>**Name \***: "CCE - Alarm type"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 Audible alarm**
>>>>>**Name \***: "Audible alarm"  
>>>>>**Code \***: "Audible alarm"  
>>>>
>>>>**2 Visual alarm**
>>>>>**Name \***: "Visual alarm"  
>>>>>**Code \***: "Visual alarm"  
>>>>
>>>>**3 Mobile app notification**
>>>>>**Name \***: "Mobile app notification"  
>>>>>**Code \***: "Mobile app notification"  
>
>**3 CCE - Appliance functional / non-functional**
>>**Basic information**  
>>>**Name \***: "CCE - Appliance functional / non-functional"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 Functional**
>>>>>**Name \***: "Functional"  
>>>>>**Code \***: "FUNCTIONAL"  
>>>>
>>>>**2 Non-functional**
>>>>>**Name \***: "Non-functional"  
>>>>>**Code \***: "NON_FUNCTIONAL"  
>
>**4 CCE - Appliance functional 0/1**
>>**Basic information**  
>>>**Name \***: "CCE - Appliance functional 0/1"  
>>>**Value type**: "Number"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 0**
>>>>>**Name \***: "0"  
>>>>>**Code \***: "0"  
>>>>
>>>>**2 1**
>>>>>**Name \***: "1"  
>>>>>**Code \***: "1"  
>
>**5 Appliance PQS code**
>>**Basic information**  
>>>**Name \***: "CCE - Appliance PQS code"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**Name \***: "E003-023" / **Code \***: "E003-023"  
>>>>**Name \***: "E003-024" / **Code \***: "E003-024"
>>>>**Name \***: "E003-025" / **Code \***: "E003-025"
>>>>**Name \***: "E003-040" / **Code \***: "E003-040"
>>>>**Name \***: "E003-045" / **Code \***: "E003-045"
>>>>**Name \***: "E003-048" / **Code \***: "E003-048"
>>>>**Name \***: "E003-059" / **Code \***: "E003-059"
>>>>**Name \***: "E003-060" / **Code \***: "E003-060"
>>>>**Name \***: "E003-061" / **Code \***: "E003-061"
>>>>**Name \***: "E003-068" / **Code \***: "E003-068"
>>>>**Name \***: "E003-069e" / **Code \***: "E003-069e"
>>>>**Name \***: "E003-071" / **Code \***: "E003-071"
>>>>**Name \***: "E003-072" / **Code \***: "E003-072"
>>>>**Name \***: "E003-073" / **Code \***: "E003-073"
>>>>**Name \***: "E003-074e" / **Code \***: "E003-074e"
>>>>**Name \***: "E003-075e" / **Code \***: "E003-075e"
>>>>**Name \***: "E003-076e" / **Code \***: "E003-076e"
>>>>**Name \***: "E003-079e" / **Code \***: "E003-079e"
>>>>**Name \***: "E003-084" / **Code \***: "E003-084"
>>>>**Name \***: "E003-086" / **Code \***: "E003-086"
>>>>**Name \***: "E003-087e" / **Code \***: "E003-087e"
>>>>**Name \***: "E003-088e" / **Code \***: "E003-088e"
>>>>**Name \***: "E003-089e" / **Code \***: "E003-089e"
>>>>**Name \***: "E003-097e" / **Code \***: "E003-097e"
>>>>**Name \***: "E003-098e" / **Code \***: "E003-098e"
>>>>**Name \***: "E003-099" / **Code \***: "E003-099"
>>>>**Name \***: "E003-102e" / **Code \***: "E003-102e"
>>>>**Name \***: "E003-106e" / **Code \***: "E003-106e"
>>>>**Name \***: "E003-107e" / **Code \***: "E003-107e"
>>>>**Name \***: "E003-108e" / **Code \***: "E003-108e"
>>>>**Name \***: "E003-109e" / **Code \***: "E003-109e"
>>>>**Name \***: "E003-110e" / **Code \***: "E003-110e"
>>>>**Name \***: "E003-112e" / **Code \***: "E003-112e"
>>>>**Name \***: "E003-113e" / **Code \***: "E003-113e"
>>>>**Name \***: "E003-114e" / **Code \***: "E003-114e"
>>>>**Name \***: "E003-115e" / **Code \***: "E003-115e"
>>>>**Name \***: "E003-116e" / **Code \***: "E003-116e"
>>>>**Name \***: "E003-117e" / **Code \***: "E003-117e"
>>>>**Name \***: "E003-118e" / **Code \***: "E003-118e"
>>>>**Name \***: "E003-120e" / **Code \***: "E003-120e"
>>>>**Name \***: "E003-122e" / **Code \***: "E003-122e"
>>>>**Name \***: "E003-123" / **Code \***: "E003-123"
>>>>**Name \***: "E003-125" / **Code \***: "E003-125"
>>>>**Name \***: "E003-126" / **Code \***: "E003-126"
>>>>**Name \***: "E003-127" / **Code \***: "E003-127"
>>>>**Name \***: "E003-128" / **Code \***: "E003-128"
>>>>**Name \***: "E003-129e" / **Code \***: "E003-129e"
>>>>**Name \***: "E003-130" / **Code \***: "E003-130"
>>>>**Name \***: "E003-131e" / **Code \***: "E003-131e"
>>>>**Name \***: "E003-132e" / **Code \***: "E003-132e"
>>>>**Name \***: "E003-133" / **Code \***: "E003-133"
>>>>**Name \***: "E003-134" / **Code \***: "E003-134"
>>>>**Name \***: "E003-135e" / **Code \***: "E003-135e"
>>>>**Name \***: "E003-136e" / **Code \***: "E003-136e"
>>>>**Name \***: "E003-137e" / **Code \***: "E003-137e"
>>>>**Name \***: "E003-138" / **Code \***: "E003-138"
>>>>**Name \***: "E003-139e" / **Code \***: "E003-139e"
>>>>**Name \***: "E003-140" / **Code \***: "E003-140"
>>>>**Name \***: "E003-141" / **Code \***: "E003-141"
>>>>**Name \***: "E003-142" / **Code \***: "E003-142"
>>>>**Name \***: "E003-143" / **Code \***: "E003-143"
>>>>**Name \***: "E003-144" / **Code \***: "E003-144"
>>>>**Name \***: "E003-145e" / **Code \***: "E003-145e"
>>>>**Name \***: "E003-146" / **Code \***: "E003-146"
>>>>**Name \***: "E003-147" / **Code \***: "E003-147"
>>>>**Name \***: "E003-148" / **Code \***: "E003-148"
>>>>**Name \***: "E003-149" / **Code \***: "E003-149"
>>>>**Name \***: "E003-150" / **Code \***: "E003-150"
>>>>**Name \***: "E003-151" / **Code \***: "E003-151"
>>>>**Name \***: "E003-152" / **Code \***: "E003-152"
>>>>**Name \***: "E003-153" / **Code \***: "E003-153"
>>>>**Name \***: "E003-154" / **Code \***: "E003-154"
>>>>**Name \***: "E003-155" / **Code \***: "E003-155"
>>>>**Name \***: "E003-156" / **Code \***: "E003-156"
>>>>**Name \***: "E003-157" / **Code \***: "E003-157"
>>>>**Name \***: "E003-158" / **Code \***: "E003-158"
>>>>**Name \***: "E003-159" / **Code \***: "E003-159"
>>>>**Name \***: "E003-160" / **Code \***: "E003-160"
>>>>**Name \***: "E003-161" / **Code \***: "E003-161"
>>>>**Name \***: "E003-162" / **Code \***: "E003-162"
>>>>**Name \***: "E003-163" / **Code \***: "E003-163"
>>>>**Name \***: "E003-164" / **Code \***: "E003-164"
>>>>**Name \***: "E003-165" / **Code \***: "E003-165"
>>>>**Name \***: "E003-166" / **Code \***: "E003-166"
>>>>**Name \***: "E003-167" / **Code \***: "E003-167"
>>>>**Name \***: "E003-168" / **Code \***: "E003-168"
>>>>**Name \***: "E003-169" / **Code \***: "E003-169"
>>>>**Name \***: "E003-170" / **Code \***: "E003-170"
>>>>**Name \***: "non-PQS appliance" / **Code \***: "non-PQS"
>
>**6 CCE - Company**
>>**Basic information**  
>>>**Name \***: "CCE - Company"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Option**  
>>>>**1 B Medical Systems Sarl (Dometic)**
>>>>>**Name \***: "B Medical Systems Sarl (Dometic)"  
>>>>>**Code \***: "B_MEDICAL_SYSTEMS_SARL_DOMETIC"  
>>>>
>>>>**2 Dulas Ltd**
>>>>>**Name \***: "Dulas Ltd"  
>>>>>**Code \***: "DULAS_LTD"  
>>>>
>>>>**3 Haier Medical and Laboratory Products Co., Ltd**
>>>>>**Name \***: "Haier Medical and Laboratory Products Co., Ltd"  
>>>>>**Code \***: "HAIER_MEDICAL_LABORATORY_PRODUCTS_CO_LTD"  
>>>>
>>>>**4 Vestfrost Solutions**
>>>>>**Name \***: "Vestfrost Solutions"  
>>>>>**Code \***: "VESTFROST_SOLUTIONS"  
>>>>
>>>>**5 Zero Appliances (Pty) Ltd**
>>>>>**Name \***: "Zero Appliances (Pty) Ltd"  
>>>>>**Code \***: "ZERO_APPLIANCES_PTY_LTD"  
>>>>
>>>>**6 Godrej & Boyce MFG. Co. Ltd.**
>>>>>**Name \***: "Godrej & Boyce MFG. Co. Ltd."  
>>>>>**Code \***: "GODREJ_BOYCE"  
>>>>
>>>>**7 Qingdao Aucma Global Medical Co.,Ltd.**
>>>>>**Name \***: "Qingdao Aucma Global Medical Co.,Ltd."  
>>>>>**Code \***: "Qingdao Aucma Global Medical Co.,Ltd."  
>
>**7 Donor name**
>>**Basic information**  
>>>**Name \***: "CCE - Donor name"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 Donor unknown**
>>>>>**Name \***: "Donor unknown"  
>>>>>**Code \***: "DONOR_UNKNOWN"  
>>>>
>>>>**2 GAVI**
>>>>>**Name \***: "GAVI"  
>>>>>**Code \***: "GAVI"  
>>>>
>>>>**3 MOH**
>>>>>**Name \***: "MOH"  
>>>>>**Code \***: "MOH"  
>>>>
>>>>**4 Other**
>>>>>**Name \***: "Other"  
>>>>>**Code \***: "OTHER_DONOR"  
>>>>
>>>>**5 UNICEF**
>>>>>**Name \***: "UNICEF"  
>>>>>**Code \***: "UNICEF"  
>>>>
>>>>**5 WHO**
>>>>>**Name \***: "WHO"  
>>>>>**Code \***: "WHO"  
>
>**8 CCE - Energy source**
>>**Basic information**  
>>>**Name \***: "CCE - Energy source"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 110-240V, 50/60Hz**
>>>>>**Name \***: "110-240V, 50/60Hz"  
>>>>>**Code \***: "10_240V_50_60HZ"  
>>>>
>>>>**2 Electric Mains 220-240V 50/60Hz**
>>>>>**Name \***: "Electric Mains 220-240V 50/60Hz"  
>>>>>**Code \***: "ELECTRIC_MAINS_220_240V_50_60_HZ"  
>>>>
>>>>**3 Electric Mains 220-240V 50/60Hz or Electric Mains 115/60Hz optional**
>>>>>**Name \***: "Electric Mains 220-240V 50/60Hz or Electric Mains 115/60Hz optional"  
>>>>>**Code \***: "LECTRIC_MAINS_220_240V_50_60HZ_ELECTRIC_MAINS_115_60HZ_OPTIONAL"  
>>>>
>>>>**4 Solar charged battery 12-24V DC**
>>>>>**Name \***: "Solar charged battery 12-24V DC"  
>>>>>**Code \***: "SOLAR_CHARGED_BATTERY_12_24V_DC"  
>>>>
>>>>**5 Solar charged battery;#9;#12-24V DC**
>>>>>**Name \***: "Solar charged battery;#9;#12-24V DC"  
>>>>>**Code \***: "SOLAR_CHARGED_BATTERY_N9_N12_24V_DC"  
>>>>
>>>>**6 Solar direct drive**
>>>>>**Name \***: "Solar direct drive"  
>>>>>**Code \***: "SOLAR_DIRECT_DRIVE"  
>
>**9 CCE - Equipment switches on/off**  
>>**Basic information**  
>>>**Name \***: "CCE - Equipment switches on/off "  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 Yes**
>>>>>**Name \***: "Yes"  
>>>>>**Code \***: "Yes"  
>>>>
>>>>**2 No**
>>>>>**Name \***: "No"  
>>>>>**Code \***: "No"  
>
>**10 CCE - Place of installation**
>>**Basic information**  
>>>**Name \***: "CCE - Place of installation"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 Catalogue**
>>>>>**Name \***: "Catalogue"  
>>>>>**Code \***: "CATALOGUE"  
>>>>
>>>>**2 Laboratory**
>>>>>**Name \***: "Laboratory"  
>>>>>**Code \***: "LABORATORY"  
>>>>
>>>>**3 Other placeXx**
>>>>>**Name \***: "Other place"  
>>>>>**Code \***: "OTHER_PLACE"  
>>>>
>>>>**4 Pharmacy**
>>>>>**Name \***: "Pharmacy"  
>>>>>**Code \***: "PHARMACY"  
>>>>
>>>>**5 Vaccine store**
>>>>>**Name \***: "Vaccine store"  
>>>>>**Code \***: "VACCINE_STORE"  
>>>>
>>>>**6 WHO PQS catalogue**
>>>>>**Name \***: "WHO PQS catalogue"  
>>>>>**Code \***: "WHO PQS catalogue"  
>
>**11 CCE - PQS category**
>>**Basic information**  
>>>**Name \***: "CCE - PQS category"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 E003 / Refrigerators and freezers**
>>>>>**Name \***: "E003 / Refrigerators and freezers"  
>>>>>**Code \***: "E003_REFRIGERATORS_FREEZERS"  
>>>>
>>>>**2 E004 / Cold boxes and vaccine carriers**
>>>>>**Name \***: "E004 / Cold boxes and vaccine carriers"  
>>>>>**Code \***: "E004_COLD_BOXES_VACCINE_CARRIERS"  
>
>**12 CCE - Refigerator number**
>>**Basic information**  
>>>**Name \***: "CCE - Refigerator number"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 Refrigerator 1**
>>>>>**Name \***: "Refrigerator 1"  
>>>>>**Code \***: "REFRIGERATOR_1"  
>>>>
>>>>**2 Refrigerator 2**
>>>>>**Name \***: "REFRIGERATOR_2"  
>>>>>**Code \***: "REFRIGERATOR_2"  
>
>**13 CCE - Status**
>>**Basic information**  
>>>**Name \***: "CCE - Status"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 OK**
>>>>>**Name \***: "OK"  
>>>>>**Code \***: "OK"  
>>>>
>>>>**2 ALARM**
>>>>>**Name \***: "ALARM"  
>>>>>**Code \***: "ALARM"  
>
>**14 CCE - Type of appliance**
>>**Basic information**  
>>>**Name \***: "CCE - Type of appliance"  
>>>**Value type**: "Text"  
>>
>>**Options**  
>>>**Options**  
>>>>**1 Battery solar powered combined refrigerator and freezer**
>>>>>**Name \***: "Battery solar powered combined refrigerator and freezer"  
>>>>>**Code \***: "BATTERY_SOLAR_POWERED_COMBINED_REFRIGERATOR_FREEZER"  
>>>>
>>>>**2 Combined icelined refrigerator/waterpacks freezer**
>>>>>**Name \***: "Combined icelined refrigerator/waterpacks freezer"  
>>>>>**Code \***: "COMBINED_ICELINED_REFRIGERATOR_WATERPACKS_FREEZER"  
>>>>
>>>>**3 Icelined refrigerator**
>>>>>**Name \***: "Icelined refrigerator"  
>>>>>**Code \***: "ICELINED_REFRIGERATOR"  
>>>>
>>>>**4 Solar direct drive refrigerator**
>>>>>**Name \***: "Solar direct drive refrigerator"  
>>>>>**Code \***: "SOLAR_DIRECT_DRIVE_REFRIGERATOR"  
>>>>
>>>>**5 Two mode battery solar refrigerator OR freezer**
>>>>>**Name \***: "Two mode battery solar refrigerator OR freezer"  
>>>>>**Code \***: "TWO_MODE_BATTERY_SOLAR_REFRIGERATOR_OR_FREEZER"  
>>>>
>>>>**6 Vaccine/waterpacks freezer**
>>>>>**Name \***: "Vaccine/waterpacks freezer"  
>>>>>**Code \***: "VACCINE_WATERPACKS_FREEZER"  
>>>>
>>>>**7 Solar direct drive combined refrigerator/freezer**
>>>>>**Name \***: "Solar direct drive combined refrigerator/freezer"  
>>>>>**Code \***: "SOLAR_DIRECT_DRIVE_COMBINED_REFRIGERATOR_FREEZER"  
>>>>
>>>>**8 Solar direct drive freezer**
>>>>>**Name \***: "Solar direct drive freezer"  
>>>>>**Code \***: "SOLAR_DIRECT_DRIVE_FREEZER"  

### 5 Other
#### 5.1 Legends
>**1 Alarm count**
>**Name \***: "Alarm count"  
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
>**Name \***: "Cold chain appliance - temperature ranges"  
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
>**Name \***: "Functional / non-functional"  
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
