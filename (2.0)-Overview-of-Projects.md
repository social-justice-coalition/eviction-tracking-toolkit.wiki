# 1. Historical Data Analysis

Part 1: This is existing information that we are currently trying to access through public court documents.
In this part, we will gather the historical data from websites of high counts. Make the cases’ record to reportable data in a structured way. We used BeautifulSoup package of python to scrape the eviction cases in 2018 and found out the cases about “Occupier” (it is because using the keyword - “eviction” may gather some unrelative cases), and used SpaCy and Regex packages to extract the following information. 

However, some information is difficult to extract through the automatic way due to the unstructured data. So these data will be gathered by hand. In addition, some information cannot be found at all in the cases, like ID, phone number, income, disability and so on. So for these data, we may not add it as a column of the dataset. This is an ongoing project and will continue development moving forward.

### Fields

* Case #
* ERF #
* Date
* People Affected
* Street Address
* Cost 
* Owner of the land
* Type of doc/cert/image
* ID
* Evicted phone number
* Evictor phone number
* Demographic info
* Employment info
* Income per month
* Use of force or violence
* Ammenities / access to resources
* Name of plantiff
* Name of defendant
* Eviction sheets (Musa’s old method)
* Alternative accomodations
* Relevant circumstances (why do you live here? Ie. school, hospital)
* Disability status
* Tenure period
* Court info/ judges
* Previous residence

# 2. Spatial analysis through historical aerial image of Khayelitsha

With aerial images captured across 2015-2019, a supervised classification was conducted through ERDAS IMAGINE. The classified rasters which encompass classifications including “Formal”, “Informal”, “Green”, “Bare”, “Road”, and “Noise” were further refined and analyzed using ArcGIS to generate a heatmap of informal settlements. The maps will enable SJC researchers to identify the evolution and transition of informal settlements hot spots. This knowledge will contribute to SJC’s community workshops which aim to raise residents’ awareness of their housing rights. The maps will also add on the scant of spatial analysis of Khayelitsha. Given the last regional census was conducted around a decade ago, this analysis will renew the knowledge of the spatial distribution and density change of informal settlements over the past 5 years.

# 3: Eviction Tracking and Monitoring System

## Data Capture: Initial Report / Remote Capture
This is new information that the system will attempt to generate.

### Fields

* Name
* Contact info
* Location (Address if available)
* Timestamp, not reported
* Date of Action (eviction/demolishment/threat)
* Type of Action (eviction/demolishment/threat)
* Geolocation
* Photo or video of eviction 
* Officials/State vehicle information or photo

## Data Capture: Expanded Report / In Situ Capture

### Fields

#### Reporting Questions
* Name
* Date
* Phone number for follow-up (Required)
* Description of Incident
* Image(s) related to the eviction or officers on site
* Location 
* Eviction Status
    * Under Threat of Eviction (future)
    * Eviction in Progress (present)
    * Already Removed (past)
    * Resolved (Not evicted)
* Name of Community
* Estimated Number of People Impacted
* Officer Identifying Information (license plate # of vehicle(s) on-site, officer name, etc.)
* Names and contacts to follow up with

#### Follow-Up Survey Questions
* Community Name
* Name, Surname (Head of Household)
* Eviction Status
    * Under threat of eviction (future)
    * Eviction in progress (present)
    * Already removed (past)
    * Resolved (not evicted)
* Description of Eviction or Threat
* Household Geolocation
* Was anyone living in the home at the time of the eviction? (select one)
    * Yes
    * No
* Was someone from your household physically present at the time of the eviction? (select one)
    * Yes
    * No
    * I don’t know
* If yes, who was home at the time of the eviction?
* Document(s) Received (select all that apply)
    * None
    * Interdict
    * Eviction Notice (Court Order)
    * Other
* Date Document was Received (DD/MM/YYYY)
* Document Mode of Delivery (select one)
    * Delivered in-person (by hand)
    * Dropped off at residence (left, but not in person)
    * Other
    * Unknown
* Was the document read out loud in a language that you understand? (select one)
    * Yes, it was read out loud in a language I understand
    * It was read out loud, but not in a language I understand
    * No, it was not read out loud
* If document received, what is the date stamped on the document? (DD/MM/YYYY)
* Date and time of removal (DD/MM/YYY) if known:
* Please select ALL entities represented on site at the time of removal (select all that apply)
    * Landlord
    * Anti-land invasion unit
    * Sheriff
    * Police (but no sheriff)
    * Other
* How long have you lived/did you live in this home? (select one)
    * Less than 1 month
    * 1-5 months
    * 6-12 months
    * 1-2 years
    * 2+ years
* Please describe any identifying information of the parties present at the time of removal (e.g., badge number, plate number, names, ranks, etc.)
* Nature of the removal (Please select all that apply)
    * Innocent people were physically harmed during the removal process
    * Physical force was used during the removal process
    * Physical violence was used during the removal process 
* Head of Household Phone Number
* Head of Household DOB (DD/MM/YYYY)
* Number of Adults in Unit
* Number of Children in Unit
* Have you or anyone in your household applied to be on the housing list? (select one)
    * Yes
    * No
* If yes, when did they apply to be on the housing list (DD/MM/YYYY)?
* Monthly Household Income (Combined)
* Head of Household Gender (select one)
    * Female
    * Male
    * Non-binary
    * Other
* Photograph of eviction notice or interdict document
* Please share any photos of the removal that you have (including photos of the sheriff or other individuals present)
* Please share any videos of the removal that you have
* Have you ever been to court about the land where you live? (select one
    * Yes
    * No
* If yes, please provide the case name, case number, or any supporting details:
* Does anyone in the household have special persons circumstances? (select all that apply)
    * Pensioner
    * Minor
    * Persons living with disabilities
    * Chronic health condition
    * Elderly
    * Other
* Please describe any special persons circumstances not captured above:

#### Expanded Demographic Information (Optional)
* Where did you live before you moved to this community? Why did you choose to move to this community? 
* Have you ever experienced an eviction or forced removal before? If yes, please describe: 
* Race(s)
    * Black
    * Coloured
    * Indian
    * East Asian
    * White
    * Other
    * Prefer not to say
* Nationality: 
* Religion
    * Atheist
    * Traditional African Religion
    * Buddhist
    * Christian
    * Hindu
    * Jewish
    * Muslim
    * Other
    * Prefer not to say
* Highest Level of Educational Attainment
    * No Formal Schooling
    * Primary School
    * High School
    * Further Education and Training (FET)
    * College / Technikan
    * University 
    * Other
    * Prefer not to say
* Does anyone in the unit identify as LGBTQIA+ (lesbian, gay, bisexual, transgender, intersex, queer, asexual, non-binary, pansexual, or other?)
    * Yes
    * No
    * Prefer not to say
* Please describe any grants received in the unit (who, who much): 


# 4. Handoff and training for communities and NGOs 
This is the final phase which aims to enhance project sustainability.

{INSERT LINK TO VIDEOS AND GUIDES HERE}

Since the information generated by the tool will contribute to several NGOs working in the field,  it can enhance the communication and cooperation of the organizations. It is possible to propose a cross-organization campaign against illegal eviction. We will create a handout which includes information of occupiers’ legal rights, instruction of the tool, and contacts of the related organizations. Another manual (or video) will be created for NGO’s upkeeping of the tool. 
 

### Sustainability Plan:
We aim to implement and test our system by two weeks before our departure date. We hope to spend the second to last week allowing the SJC to operate the system independently while we observe and spend the last week addressing any sustainability concerns moving forward.
Throughout the process, we test and iterate our design to ensure that it is usable by the nonprofit as well as the community members who are expected to do the reporting. 
We will have ongoing workshops to train SJC about how to sustain the system. We are also exploring the idea of making short YouTube videos to explain how to report.
