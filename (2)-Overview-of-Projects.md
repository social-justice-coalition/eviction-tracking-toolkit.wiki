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

# 3: Integrating court case information into a city-wide map

With the addresses and related information scrapped through court cases, a geodatabase will be built which will contribute to historical eviction cases repository. Spatial analysis tailored to specific legal or research purposes can be achieved using this geodatabase. It can be passed to NGOs with GIS specialists for online showcasing and future updating. 

# 4: Eviction Tracking and Monitoring System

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

* Community Name
* Were you removed or are you under threat of removal?
* Were you served any paper work?
* From whom?
* Include picture if available
* If not, what type of document was it? (Interdict, Eviction Notice, Other)
* Date received
* Mode of delivery
* Individuals Impacted
* Head(s) of Houshold
* Name (should this be de-identified?) (optional?)
* ID or SSN
* Date of Birth
* Gender
* Race
* Martial Status
* Disability Status (Grants - child, disability, pension, who & how much)
* Employment Status
* Monthly Income
* Other(s) - Number of inhabitants
* Date of Birth
* Gender
* Disability Status
* Employment Status
* Contact Info
* Phone
* Housing Information
* What type of structure were you removed from or are you under threat of removal from?
* If shack, please describe the following:
* Windows
* Doors
* Walls
* Flooring
* Furniture
* Move in Date / Tenure
* Type of Structure (L-shaped, simple, deluxe)
* Cost of Structure
* Were you relocated after this eviction?
* To where?
* Did you rebuild your structure after this demolition?
* Costs incurred
* Location
* Previous Residence
* Removal Information
* Organization Name
* Date of Incident
* Time of Incident
* Number of people on the ground
* Vehicle Number
* Any harm / force / violence
* Dialogue / description
* Were you offered alternative housing?
* Where?
* Price?
* Description?
* Historic Information Capture
* Why did you decide to take land unlawfully in the first place? / Reason for moving to this place (ie. distance to work, transportation costs, cost of living, other?)
* Have you ever experienced an eviction or demolition before?
* By whom?
* When?
* Where?
* Description
* OR.. Y/N
* Are you aware of PIE?
* Where did you first learn of PIE?
* Did you attempt to exercise your rights under PIE?
* Have you or your spouse applied to / are you on the housing list?
* Have you ever been to court about the land where you live?
* Associated court/case #
* Have you heard/were you told your home would be demolished?
* How did you hear about this tool?
* Do you have anywhere else to go? Will you be made homeless?
* Quantify how much people lose during the course of an eviction
* Why did you decide to take land unlawfully in the first place? / Reason for moving to this place
* Do you know of any other people impacted / structures demolished in the area?
* Domestic violence
* What was the home damaged?
* Scenarios when the eviction happened?
* Audio upload
* Who was in the structure when this happened?
* Injuries/resistance
* Verbal consent / script / guide

# 5. Handoff and training for communities and NGOs 
This is the final phase which aims to enhance project sustainability.

{INSERT LINK TO VIDEOS AND GUIDES HERE}

Since the information generated by the tool will contribute to several NGOs working in the field,  it can enhance the communication and cooperation of the organizations. It is possible to propose a cross-organization campaign against illegal eviction. We will create a handout which includes information of occupiers’ legal rights, instruction of the tool, and contacts of the related organizations. Another manual (or video) will be created for NGO’s upkeeping of the tool. 
 

### Sustainability Plan:
We aim to implement and test our system by two weeks before our departure date. We hope to spend the second to last week allowing the SJC to operate the system independently while we observe and spend the last week addressing any sustainability concerns moving forward.
Throughout the process, we test and iterate our design to ensure that it is usable by the nonprofit as well as the community members who are expected to do the reporting. 
We will have ongoing workshops to train SJC about how to sustain the system. We are also exploring the idea of making short YouTube videos to explain how to report.
