# Library Data Warehouse Steering Committee Final Report

## Membership
- Steve Borrelli (Co-Chair)
- Rob Olendorf (Co-Chair)
- Sherry Lonsdale
- Julia Proctor
- Matt Cizek
- Nathan Piekielek (through February 2018)

## Introduction (Steve)
The Data Warehouse Steering Committee was charged with conducting a data inventory to recommend data for inclusion, review related University Libraries data policies and procedures, and to develop a plan for infrastructure necessary for storing and sharing of data including a plan for sustainability. The project builds from recommendations from the Library Data Visualization Team report from April 2016 which recommended creating a team to identify data sources for inclusion and developing a data warehouse before deciding on a visualization tool. The Steering Committee met weekly from December 2017 through June 2018.

A process for conducting a needs assessment to solicit information relative to the data needs of library personnel was developed. This included developing a list of stakeholders representing roles across the University Libraries system from which a prioritized list was developed, and the development of a semi-structured interview protocol. This protocol was used to conduct interviews with 23 individuals representing 14 functional roles across 15 University Park and two campus libraries. The resulting interview data were used to create five aggregate personas to inform data needs. These personas were added to the [PSU-Libraries Github repository of personas](https://github.com/psu-libraries/personas/wiki). Interview data were used to develop a matrix of data needs across interviewees and roles to create a prioritized list of data sources and desired data. 

An investigation comparing intended Data Warehouse practices with University and University Libraries policies as related to data access, privacy and confidentiality was conducted, finding no conflicts between intended practice and institutional policies.

The Steering Committee recognize the promise of this project to academic libraries. The motivations and assumptions made in addressing the charge directly relate to opening library data, making it more available internally and externally. By connecting related but otherwise disconnected data redundancies will be reduced and efficiencies increased allowing for data synthesis to increase the data’s value that would not exist if held separately. It will enhance the ability of the University Libraries to inform decision making by providing a common basis for decision making, and enhance the ability to assess the impact of library services and resources. To promote the openness of the project, the work of the committee was documented using Github. Any files that included sensitive or personally identifiable information were stored in Box, otherwise all documentation including this report is available on Github. 

-Data sources as Github Issues was not addressed in the above. Does it need to be?

## Connection to strategic plans (Sherry )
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

## Activities (move to intro)

The steering committee began weekly meetings in December 2017. To date, the Steering Committee has created and deployed a semi-structured interview protocol designed to solicit information relative to the data needs of library personnel. Developed a prioritized list of potential interviewees from across the University Libraries. Conducted interviews with 23 individuals representing 14 functional roles, across 15 University Park and two campus libraries. Interview data were used to create five aggregate personas to inform data needs. These personas were added to the [PSU-libraries Github repository of personas](https://github.com/psu-libraries/personas/wiki). Additionally, interview data were used to develop a matrix of identified data needs across interviewees and roles to create a prioritized list of data sources and desired data. An investigation comparing intended Data Warehouse practices with University and University Libraries policies particularly as related to data access, privacy and confidentiality was conducted, finding no conflicts between intended practice and institutional policies.

## Data Inventory and Recommendations (Rob)

## Recommended Features (Rob)

- Data Storage 

- Data normalization

- Controlled direct read access to storage

- Role based views

- API access

- Administrative Interface 

- API access for specialized views and dashboards


## Infrastructure (Rob)

- Resources needed for initial development
- 

## Policy (Julia)

### University Data Policy 

- Refer to policy. Abstract what is relevant to the data warehouse

### Library Data Policy

[Work in progress]

- Refer to policy. Abstract what is relevant to the data warehouse

The Data Access and Patron Privacy Team report states that as of May 2018 Penn State will be adopting a unified policy with regard to confidentiality and privacy that aligns with the European Union's General Data Protection Regulation Policy. Our local policy will be retired at that time. Currently our policy requires the following:

records of all kinds of borrowing and use of library materials and equipment are confidential.  

-in compliance with federal and state laws, professional standards of confidentiality
-ALA Code of Ethics: "We protect each library user's right to privacy and confidentiality with respect to information sought or received and resources consulted, borrowed, acquired, or transmitted." 
-Pennsylvania Statute:"Records related to the circulation of library materials which contain the names or other personally identifying details regarding the users of the State Library or any local library which is established or maintained under any law of the Commonwealth or the library of any university, college or educational institution chartered by the Commonwealth or the library of any public school or branch reading room, deposit station or agency operated in connection therewith, shall be confidential and shall not be made available to anyone except by a court order in a criminal proceeding." (24 P.S. 9375, 2012)
-FERPA

-Acquisitions information such as prices paid for licensed materials also must remain confidential.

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


- Anticipated resources needed for operation and enhancement

  - Plan for flexibility changes to ILS

  - Changes to other data source

     - Will need to commit resources to implement changes

  - if we use our own hardware plan for lifecycle 

  - if we use cloud-ish services plan for paying for it

- What department pays for it / ownership


## Assessment (Steve)

- Is the data warehouse meeting the needs of the users?
  - Examples of use?
- Is the data going in of sufficient quality?
  - Data quality analysis 
- What is the ROI?
  - Quarterly report of of usage  

- Is it behaving as expected?
  - Automated tests to ensure data is being ingested
  - Regression testing 

## Affinities With Other Units (matt)

- LLS Services
- Collection Reporting Group
- University Director of Business Intelligence Reporting
- University Data Warehouse
- ACI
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
