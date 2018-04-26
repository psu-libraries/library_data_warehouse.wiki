# Library Data Warehouse Steering Committee Final Report

## Membership
- Steve Borrelli (Co-Chair)
- Rob Olendorf (Co-Chair)
- Sherry Lonsdale
- Julia Proctor
- Matt Cizek
- Nathan Piekielek (through February 2018)

## Introduction (Steve)
_Notes:_
_- Data sources as Github Issues was included in the outline but is not addressed in the below. Does it need to be?_
_- Have at this, update as desired_

The Data Warehouse Steering Committee was charged with conducting a data inventory to recommend data for inclusion, review related University Libraries data policies and procedures, and to develop a plan for the infrastructure necessary for storing and sharing of data including a plan for sustainability. The project builds from recommendations from the Library Data Visualization Team report from April 2016 which recommended creating a team to identify data sources for inclusion and developing a data warehouse before deciding on a visualization tool. The Steering Committee met weekly from December 2017 through June 2018.

A process for conducting a needs assessment to solicit information relative to the data needs of library personnel was developed. The process included creating a prioritized list of stakeholders representing roles across the University Libraries system and crafting a semi-structured interview protocol. This protocol was used to conduct interviews with 23 individuals representing 14 functional roles across 15 University Park and two campus libraries. The resulting interview data were used to create five aggregate personas to inform data needs. These personas were added to the [PSU-Libraries Github repository of personas](https://github.com/psu-libraries/personas/wiki). Interview data were used to develop a matrix of data needs across interviewees and roles to create a prioritized list of data sources and desired data.

The committee engaged the Student Advisory Board to assess the student perspective of libraries analyzing usage data for operational and student success analyses. Participants support the idea of these varieties of analyses. The group did acknowledge some privacy concerns. However, all agreed that the library is part of their educational experience and that related data does not warrant further confidentiality efforts beyond those employed for other educational data the university collects. Further, that per the university investment in the Libraries, that the libraries have a responsibility to investigate contributions to student success. This was echoed by all participants. 

An investigation comparing intended Data Warehouse practices with University and University Libraries policies as related to data access, privacy and confidentiality was conducted, finding no conflicts between intended practice and institutional policies.

The Steering Committee recognizes the potential of this project to advance the ability of academic libraries' to inform decision-making. The motivations and assumptions made in addressing the charge relate directly to opening library data, increasing availability internally and externally. By connecting related but otherwise disconnected data, redundancies will be reduced, and efficiencies increased allowing for data synthesis to increase the data’s value that would not exist if held separately. It will enhance the ability of the University Libraries to inform decision making by providing a common basis for decision making and improve the ability to assess the impact of library services and resources. To promote the openness of the project, the work of the committee was documented using Github. Any files that included sensitive or personally identifiable information were stored in Box. Otherwise, all documentation including this report is available on Github.


## Connection to strategic plans (Sherry )

Part of our research also involved reviewing the University Strategic Plan in addition to the University Libraries Strategic Plan to evaluate how we are strategically aligned and the specific goals we would impact with this project.  We have constructed the following two table to illustrate which sections of the strategic plans and goals are relevant and would support by developing a data warehouse and new reporting infrastructure.

  - University Strategic Plan, Thematic Priorities
     - Driving Digital Innovation
        - Strategy 1: Infrastructure
           - Goal: Utilize digital infrastructures to connect and network Penn State and private/public entities; ensure modernization of equipment and policies to support digital innovation
        - Strategy 2: Education
           - Goal: Build, coordinate, and strengthen our capacities in data science, analytics, interconnectivity, and artificial intelligence
           - Goal: Coordinate and strengthen programs related to developing optimal, secure, interconnected, and legal cyber environments
        - Strategy 3: Research
           - Goal: Grow Penn State’s research network integration and interconnectivity and facilitate its use to solve 21st-Century problems, including smart-and-connected communities that use secure and legal cyber environments
           - Goal: Leverage big data for decision-making in novel fields, and translate this work for widespread dissemination by educators and reporters (is this a stretch?)
     - Transforming Education
        - Strategy: Learning Analytics
           - Vision: To advance the use of appropriate learning analytic tools and sharing of relevant data with students, faculty, and staff members on a timely basis to enhance student success.
        -Strategy: College Readiness/Earning a Penn State Degree
           - Vision: To identify opportunities and pursue initiatives to improve access to, and affordability of, a Penn State education.
     - Goal 2: Transform the Teaching and Learning Environment
        - Strategy: Open Educational Resources
           - Vision: To guide the University in becoming a leader in open and affordable course content among its peer institutions in support of the access and affordability imperative.

  - University Libraries Strategic Plan, Programmatic Areas:
     - Discovery, Access & Preservation
        - Goal 1: Simplify finding and access to collections and other information sources. 
        - Goal 2: Improve access for future generations through stewardship of collections and resources
     - Advancing University Research
        - Goal 1: Provide scholarly collections and services needed for cross-disciplinary research, by undergraduate, graduate, and faculty researchers
        - Goal 2: Maximize the array of research materials available to the Penn State community by broadening the concept of what constitutes “collecting” and by promoting new forms of scholarly communication.

** University Open Access Task force, and also a Library Open Access committee that fits in here somewhere **


## Data Inventory and Recommendations (Rob)

Based on our interviews with data users and stakeholders, we identified 25 data sources that could be included in the data warehouse.  A full list of prioritized data sources are being kept as GitHub issues and can be found as a prioritized list at https://waffle.io/psu-libraries/library_data_warehouse in the prioritized column. The highest priority data sources are References/Consultations from Desk Tracker, Circulation Data from Sirsi, Instruction Statistics, 3-D printing, Electronic Resource Use, Database Use, Reserver Use and Equipment Checkout. Data were prioritized based on the number of people using the data and to the data's apparent relationship to the libraries strategic goals.

While conducting the interviews and discussing the data needs with user and stakeholders, several issues became clear.

- Users often manually access, process and analyze the data themselves.

- Some data sets used by users are probably not appropriate for inclusion into the data warehouse.

- Several users are keeping data in local spreadsheets

- Data sources, needs and priorities change over time

- The data sources themselves are often poorly understood by the users.

- It is difficult for users to merge data from different sources together.

To address these needs, we recommend the features outlined below, and also provide policy recommendations for the data warehouse that address more administrative issues.

## Recommended Features (Rob)

### Data Storage 

Data storage is probably the most fundamental feature of the data warehouse. As a location for storage, we recommend using cloud based storage, either storage provided by Advanced Cyberinfrastructure (ACI) or possibly commercial providers such as Amazon Web Services (AWS) or Google Computing. All of these services provide 24 hour support, manage the lifecycle of the hardware and other services that would be difficult for the library to provide on its own.

The type of database varies. The two most common forms of databases currently used are SQL based databases with specialized schema, or document based NoSQL solutions. SQL based databases work best for tabular data, while NoSQL databases can be useful for less structured data such as server logs. The data in our inventory are both tabular and document based. While final decisions should be left up to the implementation team, we recommend using a hybrid approach using the [PostgreSQL](https://www.postgresql.org/) relational database as the primary data store, coupled with [ElasticSearch](https://www.elastic.co/) indexing. PostgreSQL is a widely used open source SQL database. Additionally the current support the JSONb data type which supports NoSQL type functionality. Like Solr, ElasticSearch is a Lucene based tool for indexing text. The attractive feature with ElasticSearch is the ability to couple it with the Business Intelligence and Dashboarding tool, [Kibana](https://www.elastic.co/products/kibana), and increasingly common practice.

### Data normalization

One of the desired features highlighted in our interviews was the need to normalize data. Currently, users often do this themselves. The result being data is processed and normalized in differing and sometimes inefficient ways. As part of ingesting data, data should be normalized using standard best practices. Also, as noted in the policy section, normalized data collections procedures should be developed and followed.

### Controlled direct read access to storage

Direct access to a database is typically frowned upon. However, several analysis tools currently used or potentially used require direct access to the data warehouse. User accounts can be created on an as needed basis for users with a need for direct access to the data warehouse.

### Role based views

**Users should be limited to what data they can see based on their role **

### API access

An open API should be developed giving users access to a limited subset of the data in the warehouse. Personally identifying information, and information deemed inappropriate for external consumption should be excluded. As outlined below, a committee should be given responsibility for determining which data should be open to access. An open API will also require careful documentation of the API and the data that is allowed.

### Administrative Interface 

An administrative interface is required to allow warehouse managers to perform their jobs. While direct access to a database is possible, it is not considered a best practice for most routine activities. There are several open source modules for creating such administrative interfaces, such as [ActiveAdmin](https://activeadmin.info/) in ruby. This interface will allow managers to do perform their duties, while also ensuring that any changes to the database are validated and also preventing potentially catastrophic mistakes.

### API access for specialized views and dashboards

Specialized web based views and dashboards were a frequently mentioned need in our interviews. In conjunction with the development of an API, documentation, training and perhaps development support for creating dashboards for specific users would be a valuable service. Requests for creating specific views and dashboards would be accepted on a case by case basis by the Data Warehouse Committee.

- Issues/Ticketing system

The ability to address issues and requests as the arise is an important feature. There are many options, including building an integrated issue system or using an existing system already used by the library.

## Infrastructure (Rob)

### Resources needed for initial development

Initial development will require two developers, ideally at least one will be knowledgeable in data warehouses. The developers will determine the exact technological requirements in consultation with the Data Warehouse Committee. At the time of deployment, servers for the storage of data and web interface will need to be provisioned and maa

### Resources required after deployment 

At the time of deployment, servers for the storage of data and web interface will need to be provisioned. To facilitate maintenance and additional development will likely require 1.5 developers.

## Policy (Julia)
###Rob to integrate open access policy 
### University Data Policy 

The Data Access and Patron Privacy Team report states that as of May 2018 Penn State will be adopting a unified policy with regard to confidentiality and privacy that aligns with the European Union's General Data Protection Regulation Policy. Our local policy will be retired at that time. At the time of this writing, Penn State's Privacy Policy, AD53 is in place. AD53 defines Personally Identifiable Information (PII) as, "Information maintained by the University that can be used to distinguish or trace an individual's identity." The "General Privacy" section of the policy states, "The University shall limit the collection, use, disclosure or storage of PII to that which reasonably serves the University's academic, research, or administrative functions, or other legally required purposes. Such collection, use, disclosure and storage shall comply with applicable Federal and state laws and regulations, and University policies."

A Penn State Libraries Data Warehouse would have to take measures to ensure that PII is not being unnecessarily collected and stored, and should be regularly assessed to determine if the data being collected is serving Penn State's academic, research, or administrative functions. 

The Family Educational Rights and Privacy Act (FERPA) is also a consideration for a potential Data Warehouse. FERPA requires that student education records not be released to anyone, including family members, without the student's consent. Any Library employees who have increased access to patron information through the data warehouse would need FERPA training to ensure the library remains in compliance with the law. 

### Library Data Policy

Currently Policy UL-AD08 - Confidentiality and Privacy of Patron Records - requires that records of all kinds of borrowing and use of library materials and equipment are confidential.  In addition to the confidentiality regarding patron borrowing and use, pricing information for electronic licenses must remain confidential. 

Openly sharing library data has many benefits; however, any data that can be used to identify library users should not be publicly available through the data warehouse. Similarly, any specific pricing information for collections materials should not be made available beyond Penn State Libraries faculty and staff. 


### Recommended Data Warehouse Policies

- Policies concerning data collection
  - Standardizing data collected and procedures

- Adding data source

- Deprecating data sources

- Privacy 
  - Role based access to attributes
  - How to allow access based on request
  - What is completely public, much of the data should be publicly available as responsibly possible

## Marketing and education

Making sure that people know about it and that they are trained to use it
  - Marketing

  - Workshops

  - Good documentation

  - 

## Sustainability (Sherry)

In planning the data warehouse we will also need to consider how to support and sustain this system as it is implemented and build services to the libraries user community as a long term data repository.  Determining the owner of the Data Warehouse is a consideration including allocating the necessary funding in order to sustain the expansion and growth as more data and usage is developed. Areas that will require resources and a contingency plan for data sources changing in the future.  We have identified several of these aspects as follows:

- Anticipated need for operation and system/data enhancements for expansion
- Anticipated need to commit resources to implement changes
  - Plan for flexibility changes to ILS
  - Changes to other data source
  - Developing changes to import from new vendor database schemas
-Ownership
  - Initial costs and continuing our own hardware plan for lifecycle
  - Using cloud type services plan for paying for services

## Assessment (Steve)

### Overview:
Assessment of the Data Warehouse should be based on the four focal areas of meeting the needs of users, data quality, system behavior, and if available resources are suitable for continued development and support. Annual fiscal-year reporting will serve as the delivery mechanism for communicating assessment results. Component investigations should be scheduled to accommodate the timeline for reporting.

### Focal areas:
#### 1. Meeting User Needs:
Suggested action: Open Feedback Discussions
* Initial efforts should include developing a process for early adopters that can be employed broadly across stakeholders once the full product has been released. Open feedback discussions should focus on learning what needs are being met by the data warehouse, what needs aren’t adequately addressed in order to identify how the system can be improved to better support user needs. Ideally, these should happen at the 1-month, 3-month, and 6-month intervals with early adopters. One month after a broad release, an initial open discussion with all users and stakeholders should be scheduled. Semi-annual open discussions will provide periodic feedback opportunities for all stakeholders. Findings from the open discussions including examples of use and changes made should be summarized and included in the annual report.

Suggested Action: Usage Metrics Dashboard
* Development of a dashboard of measures of use over defined periods will provide an overview of the breadth and depth of system usage. Initial measures should include the number of users, number of system accesses, number of Super Users (defined as users with direct access to the database). The inclusion of measures relating to queried tables or warehouse components will assist in identifying priority areas for further development.

#### 2. Data Quality:
_Notes from March:_
_- Is the data going in of sufficient quality?_
  _- Data quality analysis_ 

Suggested action: Data Quality Analysis
* Annual reporting should include a section on data quality management specific to each data source included.
* _I don’t have any idea what this involves or how frequently it should happen (need some help here)_


#### 3. System Behavior:
_Notes From March:_
_- Is it behaving as expected?_
  _- Automated tests to ensure data is being ingested_
  _- Regression testing _

Suggested action: Regression Testing
* Results of regression testing should be reviewed on a regular basis, and summarized and reported on annually
* (_I don’t know what I’m talking about here) Regression testing should be run continuously to identify if development activities have negatively impacted earlier development…._

Suggested action: Server Log Analysis
* Server logs should be consistently monitored for system behavior and include, server and query performance and appropriate refreshing of each data source as scheduled.
*_Is this what you had in mind Rob?_




#### 4. Sustainability
Suggested action: Synthesis of projected needs
* A projection summarizing project needs informed by system performance, stakeholder feedback, system behavior and data quality evidence should be integrated into an annual report.

## Affinities With Other Units (matt)

- LLS Services
- Collection Reporting Group
- University Director of Business Intelligence Reporting
- University Data Warehouse
- Advanced Cyberinfrastructure (ACI)
- Office of Planning and Assessment (OPA)
- University open Access taskforce
- Library Open@PSU  

## Constraints, Risks and Dependencies (matt)

( hopefully we have planned to avoid these risks, such as policies for private data, policy for data documentation)


## risks
- Money

- Reliability of data, loss of context

- lack of use

- Release of private data

## constraints

- funding

- Not all data will be in scope

## dependencies

- data sources



## Contributions to Diversity (matt)

 - we really don't know except the idea that open data/open access/open source gives under priveleged/represented communities access to information that the would not otherwise have.


