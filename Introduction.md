Welcome to the eviction-tracking wiki!

# {Project Name} 

Anti-eviction reporting, tracking, and mapping system built for a coalition of nonprofits in Cape Town, South Africa.

## Context

Over 400 informal settlements accommodate upwards of 150,000 households who are suffering from high levels of unemployment, poor service delivery, and violent crime. In 2018, an unprecedented 20,000 and counting housing evictions and demolitions (primarily on state-owned land) occurred in Cape Town. These actions, however, are poorly documented.

Questions exist as to how well they adhere to requirements of the “Prevention of Illegal Evictions Act” which establishes the conditions upon which individuals can or cannot be removed from land they have occupied illegally.  Unlawful occupations are not illegal in South Africa, it is criminal to remove without following the due process of law. How do we hold people accountable for unlawfully removing people?

The evictions and demolitions are generally carried out by the Anti Land-Invasion Unit that operates under the city government. There are also private owners and developers who are responsible for the evictions and demolitions.

## Project Objectives:     
To create a reporting mechanism to capture information on evictions and demolitions in informal settlements using mobile technology but not necessarily smartphone/ app. Additionally, there is a demonstrated need to monitor and track outcomes, so a component of the system will include this functionality.

## Project Scope: 
We are identifying and implementing a data collection system to collect reported information about informal settlement evictions and demolitions and monitor eviction constituents over time.

## Project Deliverables: 
* Reporting Mechanism - Initial data capture system (Ushahidi) to capture essential data points.
* Case management tool (likely CommCare) to gather and aggregate more details around evictions and demolitions.
* Database linking the initial data capture system and the case management tool and store the aforementioned systems
* Webpage to display aggregated information
* Dashboard to display aggregated information
* Manual for the Social Justice Coalition (This guide) to maintain the aforementioned tools
* Research report and visualizations using historical and any newly collected information around evictions and demolitions in Cape Town

PROJECT DETAILS:

Stakeholders:
Name, Title/Group        Role (area of influence, interest)
  Social Justice Coalition, primarily Musa and potentially research team members
Co-head of programs
 Sister organizations doing similar work
Shared technology, will also inform decisions in the same way as SJC
Example: Reclaim the City (RTC)
 Community members
Will be using the tool, spreading the use of it and training more communities










Exclusions:


Description of Data:

Phase A - Historical Data Analysis
Part 1: This is existing information that we are currently trying to access through public court documents.
In this part, we will gather the historical data from websites of high counts. Make the cases’ record to reportable data in a structured way. a Used BeautifulSoup package of python to scrape the eviction cases in 2018 and found out the cases about “Occupier” (it is because using the keyword - “eviction” may gather some unrelative cases), and used SpaCy and Regex packages to extract the following information. 
However, some information is hard to be extracted by the automatic way due to the unstructured data. So these data will be gathered by hand. In addition, some information cannot be found at all in the cases, like ID, phone number, income, disability and so on. So for these data, we may not add it as a column of the dataset.
Case #
ERF #
Date
People Affected
Street Address
Cost 
Owner of the land
Type of doc/cert/image
ID
Evicted phone number
Evictor phone number
Demographic info
Employment info
Income per month
Use of force or violence
Ammenities / access to resources
Name of plantiff
Name of defendant
Eviction sheets (Musa’s old method)
Alternative accomodations
Relevant circumstances (why do you live here? Ie. school, hospital)
Disability status
Tenure period
Court info/ judges
Previous residence
 
Part 2: Spatial analysis through historical aerial image of Khayelitsha

With aerial images captured across 2015-2019, a supervised classification was conducted through ERDAS IMAGINE. The classified rasters which encompass classifications including “Formal”, “Informal”, “Green”, “Bare”, “Road”, and “Noise” were further refined and analyzed using ArcGIS to generate a heatmap of informal settlements. The maps will enable SJC researchers to identify the evolution and transition of informal settlements hot spots. This knowledge will contribute to SJC’s community workshops which aim to raise residents’ awareness of their housing rights. The maps will also add on the scant of spatial analysis of Khayelitsha. Given the last regional census was conducted around a decade ago, this analysis will renew the knowledge of the spatial distribution and density change of informal settlements over the past 5 years.

Part 3: Integrating court case information into a city-wide map

With the addresses and related information scrapped through court cases, a geodatabase will be built which will contribute to historical eviction cases repository. Spatial analysis tailored to specific legal or research purposes can be achieved using this geodatabase. It can be passed to NGOs with GIS specialists for online showcasing and future updating. 

Phase B - Data Capture
This is new information that our tool(s) / system will attempt to generate
B1- Initial Report / Remote Capture
Name
Contact info
Location (Address if available)
Timestamp, not reported
Date of Action (eviction/demolishment/threat)
Type of Action (eviction/demolishment/threat)
Geolocation
Photo or video of eviction 
Officials/State vehicle information or photo

B2 - Expanded Report / In Situ Capture
Community Name
Were you removed or are you under threat of removal?
Were you served any paper work?
From whom?
Include picture if available
If not, what type of document was it? (Interdict, Eviction Notice, Other)
Date received
Mode of delivery
Individuals Impacted
Head(s) of Houshold
Name (should this be de-identified?) (optional?)
ID or SSN
Date of Birth
Gender
Race
Martial Status
Disability Status (Grants - child, disability, pension, who & how much)
Employment Status
Monthly Income
Other(s) - Number of inhabitants
Date of Birth
Gender
Disability Status
Employment Status
Contact Info
Phone
Housing Information
What type of structure were you removed from or are you under threat of removal from?
If shack, please describe the following:
Windows
Doors
Walls
Flooring
Furniture
Move in Date / Tenure
Type of Structure (L-shaped, simple, deluxe)
Cost of Structure
Were you relocated after this eviction?
To where?
Did you rebuild your structure after this demolition?
Costs incurred
Location
Previous Residence
Removal Information
Organization Name
Date of Incident
Time of Incident
Number of people on the ground
Vehicle Number
Any harm / force / violence
Dialogue / description
Were you offered alternative housing?
Where?
Price?
Description?
Historic Information Capture
Why did you decide to take land unlawfully in the first place? / Reason for moving to this place (ie. distance to work, transportation costs, cost of living, other?)
Have you ever experienced an eviction or demolition before?
By whom?
When?
Where?
Description
OR.. Y/N
Are you aware of PIE?
Where did you first learn of PIE?
Did you attempt to exercise your rights under PIE?
Have you or your spouse applied to / are you on the housing list?
Have you ever been to court about the land where you live?
Associated court/case #
Have you heard/were you told your home would be demolished?
How did you hear about this tool?
Do you have anywhere else to go? Will you be made homeless?
Quantify how much people lose during the course of an eviction
Why did you decide to take land unlawfully in the first place? / Reason for moving to this place
Do you know of any other people impacted / structures demolished in the area?
Domestic violence
What was the home damaged?
Scenarios when the eviction happened?
Audio upload
Who was in the structure when this happened?
Injuries/resistance
Verbal consent / script / guide

Phase C - Training for communities and NGOs 
This is the final phase which aims to enhance project sustainability.

Since the information generated by the tool will contribute to several NGOs working in the field,  it can enhance the communication and cooperation of the organizations. It is possible to propose a cross-organization campaign against illegal eviction. We will create a handout which includes information of occupiers’ legal rights, instruction of the tool, and contacts of the related organizations. Another manual (or video) will be created for NGO’s upkeeping of the tool. 


Description of Users, and Plan for Recruitment/Access:
Limited understanding of the English language
Informal settlements and vacant building and people who stop paying rent
People trade within the city 
People who can no longer afford mortgages (disability/unemployment) - generally more literate/access to data

Description of Technical Systems and Access:
USSD possibly?
Limited access to smartphones/internet, need to be platform agnostic
Community leaders could have one smartphone, according to host

Known Key Competitors or Peer Organizations:
Consider related work or previously known solutions (if applicable):
No known competitors.
There are peer organizations who may adopt our tool as well in collaboration to get an idea of evictions and forced removals on a larger scale. We have been in contact with Ndifuna Ukwaz, some occupations in the area as well as community associations who could benefit from our work.

Initial Risks: 
Mismanagement of sensitive information
Cultural insensitivity
The inaccuracy of self-reported data
Non-adoption by communities
Outdated and inaccurate governmental open data
Inconsistency in historical data documentation
Inaccuracy and vagueness of address related information in court cases
Lack of local knowledge


Constraints:
Time
Access to technology: This is proving to be less of a constraint than we initially believed.
Language: This is also proving to be less of a constraint than we initially believed.
Our biggest constraint currently, particularly in turning historical and/or existing information into meaningful insights for SJC, is data integrity and readability. We are struggling to map things based on inconsistencies in ERF numbers and geospatial information.
We need to create something with minimal maintenance required.
We need to create something that can grow to scale.
We need to bridge SJC with other organizations such as OpenUp which has GIS and IT support. 

Assumptions:
People will be willing to report instances of demolitions and evictions
No IT support within SJC

Acceptance Criteria:


Sustainability Plan:
We aim to implement and test our system by two weeks before our departure date. We hope to spend the second to last week allowing the SJC to operate the system independently while we observe and spend the last week addressing any sustainability concerns moving forward.
Throughout the process, we test and iterate our design to ensure that it is usable by the nonprofit as well as the community members who are expected to do the reporting. 
We will have ongoing workshops to train SJC about how to sustain the system. We are also exploring the idea of making short YouTube videos to explain how to report.

PROJECT PLANNING:

Project Team and Roles: to be determined after meeting with Dr. Pat Pasick. 
 Role, Description                        
 Team Member
Client Contact Lead, Programmer Lead, Checklister, Project Management
Jonathan Riley
Client Contact Back-up, Data Analysis Back-up, Cheerleader, Contextual Inquiry 
Erin Cardwell
GIS Lead, Checklister Back-up, Cheerleader Back-up
Meixin Yuan
Data Analysis Lead
Yujia Yang

