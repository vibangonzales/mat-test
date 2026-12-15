# FINAL DRAFT Concept of Operations

Multimodal for All Travelers (MAT) Standards Support Project – Phase 3

<img src="media/image1.png" alt="MAT document cover graphic" style="max-width:100%;height:auto" />

Version 0.04 April 15, 2026

**Version 1.0 XXX**

**In support of:** USDOT Contract \# FHWA- 693JJ321D000005

TOPR \# 693JJ323F00344N

**For approval by:** Robert Sheehan, Architecture and Standards Program Manager, Intelligent Transportation Systems/JPO

FHWA

**For use by:** Siva Narla, Senior Director, Transportation Technology

Institute of Transportation Engineers

Multimodal and Accessible Transportation Standards Support (MAT-2)

**Prepared by:**

- Carol Schweiger
- Polly Okunieff
- Doug Benison
- Tiffany Rad
- Patrick Chan
- Medora Cosgrove
- Himaja Nimmagadda

## Change History

| Version | Date | Author / Editor | Summary |
| --- | --- | --- | --- |
| Draft v0.01 | 02/23/2026 | C. Schweiger, P. Okunieff, D. Benison, P. Chan, T. Rad, M. Cosgrove, H. Nimmagadda | Initial Draft of ConOps |
| Draft v0.02 | 3/3/2026 | C. Schweiger, P. Okunieff, D. Benison, P. Chan, T. Rad, M. Cosgrove, H. Nimmagadda | Draft with input from RSD co-chairs |
| Draft v0.03 | 3/4/2026 | M. Cosgrove | Copy edited version |
| Draft v0.04 | 4/15/2026 | P. Okunieff, C. Schweiger, P. Chan | Updated with input from ConOps Walkthrough; major updates Sections 3.2.1 Stakeholder Needs Breakdown and 4 Description of Proposed System |
| Final v1.0 | | | Ballot Version. Updated document to be consistent with System Requirements Specification and System Design Document. |

<span id="section-1"></span>

## 1 Scope

<span id="section-1-1"></span>

### 1.1 Background and Scope

The Institute of Transportation Engineers (ITE), in coordination with the United States Department of Transportation (USDOT), and their standards development partners, have supported the advancement of Intelligent Transportation Systems (ITS) standards for more than two decades. Over time, traditional ITS technologies have evolved from supporting primarily fixed-route and roadway-based transportation systems to enabling integration with multimodal transportation environments that serve travelers using a wide range of modes and mobility options. This evolution has highlighted the need for coordinated standards that support interoperability and security across various transportation services and platforms.

Recent developments in transportation technology have accelerated the convergence of ITS with multimodal travel systems that support travelers using vehicles, walking, bicycling, micromobility devices, assistive mobility technologies, and other emerging transportation modes. These systems often operate within shared public infrastructure such as roadways and pedestrian pathways and therefore require consistent technical standards to ensure reliable communication, coordinated operations, and protection of traveler data. Ensuring that cybersecurity considerations are addressed within both standards and deployments has become a critical priority for enabling safe and trusted transportation services.

The objective of this project is to continue prior Multimodal for All Travelers (MAT) standards work related to RSD systems for demand-responsive services and to support the development of near-term standards that enable interoperable, secure, and accessible transportation operations. This includes identifying standards gaps, coordinating stakeholder engagement, defining operational use cases, and supporting implementation readiness. By advancing these activities, the effort aims to enable a transportation ecosystem in which mobility services including demand responsive services can operate cohesively while maintaining strong security protections and meeting the needs of agencies, operators, and travelers.

<span id="section-1-2"></span>

### 1.2 Purpose of a Concept of Operations

This Concept of Operations (ConOps) uses the template provided by the USDOT which is based on the Institute of Electrical and Electronic Engineers (IEEE) 1362-1998 – Guide for Information Technology—System Definition—ConOps Document. The ConOps is a systems engineering foundation document that frames the overall system and sets the technical course for the RSD standards development. Its purpose is to clearly convey a high-level view of the system to be developed in a way that every stakeholder can understand. The ConOps will answer who, what, where, when, why, and how questions about the standards from the viewpoint of each stakeholder.

Per the IEEE standard, the ConOps document provides:

- A means of describing a user’s needs without having to address the detailed technical issues.

- A mechanism for documenting a system’s characteristics and the user’s needs in a manner that can be verified by users without requiring any technical knowledge.

- A document within which users can state their desires, visions, and expectations.

The ConOps audience will be key stakeholder groups representing their user and system needs. The system concept describes technology-independent solutions except where existing systems are used. As a systems integration effort, the ConOps focuses on mitigating standards gaps for all users, and integrating data and provisioning information flows among systems, subsystems, and components.

The stakeholder discussion of user challenges and needs provides the primary basis of development for the ConOps. A ConOps Walkthrough Briefing Deck will be prepared to guide the review of the ConOps. ITE will conduct a ConOps Walkthrough with the USDOT and the RSD Subcommittee. Walkthroughs are meetings with developers of the document to go through the document’s key elements. The purpose of the ConOps Walkthrough will be to thoroughly review key ConOps sections, including a consolidated list of user needs. ITE will coordinate and schedule the ConOps walkthrough with USDOT and the RSD Subcommittee. It is anticipated that the ConOps Walkthrough will be held during two half-day meetings scheduled for March 24 and 25, 2026. Meetings will be held virtually.

The ConOps Walkthrough Briefing Deck will be developed and provided to the RSD Subcommittee at least three to seven days prior to the walkthrough for their review. Instructions for the walkthrough will be provided with the briefing deck to prepare reviewers for the walkthrough.

The ConOps Walkthrough Briefing Deck will be in Microsoft Word format to enable track changes. The briefing deck template will provide space to record RSD Subcommittee agreement or modifications to each ConOps section.

Each section will be thoroughly reviewed prior to moving on to the next section. The modification and redlined markups and agreement will be documented, and the completed workbook will become the ConOps Comment Resolution Report.

Using the concepts for system/standard functionalities and performance criteria established in the ConOps, the functional, performance, interface and data/workflow requirements will be developed and documented in a system requirements specification (SyRS). This document will serve as a high-level design guide for the system/standard. Key aspects of our requirements development process will be as follows:

- **Driven by Stakeholder Needs**: requirements must relate back to a unique user need.

- **Requirements Traceability**: requirements must be traceable to a source user need operational scenario, or a parent requirement.

- **Attainability**: requirements will be defined such that they can be realistically met at a defined cost.

- **Unambiguity**: requirement language will be clearly defined, specifically the desired functionalities and performance criteria.

- **Verifiability**: requirement language will be structured to help ensure that each requirement can be demonstrated using a reasonable test procedure.

- **Implementation**: Requirements must define “what” a system will do and not “how.”

- **Allocate-able**: A requirement must be allocated to a particular system/standard component or interface, or organization.

- **Concise**: each requirement shall be complete and concise and shall refer to a need.

- **Consistent**: a requirement shall not duplicate another requirement or introduce any contradiction.

An example requirement statement for a parent/child requirement combination is as follows:

- **1.1** The System shall provide a web-based user interface to simultaneously book a standing order/subscription trip through a single request from a customer.

- **1.1.a.** Once the trip is successfully booked, the system shall provide the customer with a 6-character confirmation number for future reference.

- **1.1.b.** If the booking is unsuccessful, the system shall provide the customer with a configurable message.

The identification of business and technical requirements will be built holistically from the ConOps. The requirements will focus on the following core aspects: functional definition, usability, interface and integration; and data management. These requirements will be developed by individual functional categories or modules such as reservations, scheduling, and dispatching.

The SyRS will be composed of several types of requirements including:

- **Functional Requirements**: Functional requirements will define what individual components of the system/standard will deliver to meet the identified use cases and operational scenarios. This section will stipulate requirements as they relate to software functions used by transit agency staff, customers and Stakeholders, and communication components to facilitate data exchange among Stakeholders, and between vehicles and mobility service providers’ control centers. Requirements will include all necessary aspects such as user interaction, data exchange, data processing, quality control, safety, and security.

- **Interface Requirements**: The critical functionalities of demand-responsive transit service, as they relate to the Stakeholders, will be included. Gathering information related to required interfaces is an important aspect of ConOps development.

- **Data Management Requirements**: Building on the ConOps, the data and information requirements will define various types of data and metadata relevant to the system/standard. The requirements will address the needs for data acquisition, processing, storage, management, and exchange.

- **Security/Infrastructure**: There will be a special focus on data security and privacy considering the type of data and the requirements. Data security and related infrastructure requirements will be defined.

A requirements traceability matrix (RTM) will be developed in Microsoft Excel format. The RTM will map each requirement back to a need. The RTM will become a living document which will be updated until the baseline requirements are developed. Once the baseline requirements have been developed, ITE will follow the configuration management process identified for making changes.

Overall, the system requirements development process shall include the following:

- A System Requirements Review Panel will be established using members of the RSD Subcommittee.

- A “Walkthrough” process with the RSD Subcommittee shall be conducted to finalize the requirements. The following activities will be performed before and after the Walkthrough:

    - Development of the draft System Requirements document.

    - Development of the Walkthrough briefing deck. The briefing deck will be developed in Microsoft PowerPoint.

    - The Walkthrough will be conducted with the RSD Subcommittee using Zoom or MS Teams video conference and PowerPoint slide deck. RSD Subcommittee members will be provided with materials in advance to review.

    - RSD Subcommittee comments shall be compiled, and the resolution of these comments shall be followed by review by the COR.

    - The draft System Requirements shall be based on comment resolution, followed by the finalization of the System Requirements.

Please note that in the efforts conducted prior to the requirements development process, the study team developed a broad transit industry stakeholder list and has been communicating with these stakeholders throughout the MAT project. The communication has been done via virtual meetings and email communication and has encouraged the stakeholders to engage with the project team and provide comments on our deliverables throughout the project. Stakeholders that are included in our list of stakeholders include the American Public Transportation Association (APTA), the Community Transportation Association of America (CTAA), the American Association of State Highway and Transportation Officials (AASHTO) Council on Public Transportation, the Intelligent Transportation Society of America (ITS America), and the National Rural Transit Assistance Program (RTAP). The study team is in the process of engaging with stakeholders from local demand-responsive transportation (DRT) DRT providers, State Departments of Transportation (DOTs), and state transit associations.

The use of the systems engineering (SE) approach consisting of developing a Needs Assessment, Concept of Operations, Systems Requirements and System Design Document will support comprehensive, end-to-end traceability of stakeholder needs to verify and validate any deployed system based on the resulting RSD standards. The SE approach provides a “structured, requirements-driven process to design, deploy, and operate transportation technology projects, ensuring interoperability, reducing risk, and meeting user needs” \[23 CFR 940\]. Additionally, since there are several similar RSD and demand-responsive service related standards, the SE methodology will enable a structured approach to validate and identify gaps and overlaps in existing standards while building the foundation for designing and deploying standards-based deployments.

<span id="section-1-3"></span>

### 1.3 Document Overview

This ConOps document establishes a high-level description of the Reservations, Scheduling, and Dispatching (RSD) standards initiative supporting MAT environments. The purpose of this document is to communicate a clear, shared understanding of system goals, user needs, operational context, and expected outcomes. It serves as a foundation for subsequent standards development activities by defining system concepts, identifying operational scenarios, and describing how stakeholders interact with the system.

This document is intended for a broad audience of stakeholders, including transportation agencies, service operators, standards developers, system integrators, technology providers, and related organizations involved in planning, deploying, or supporting demand-responsive transportation services. As a systems integration focused document, it emphasizes interoperability, coordination of data exchanges, and secure information flows across systems and operational environments.

<span id="section-1-4"></span>

### 1.4 Standard Overview

The RSD standards addressed in this effort apply to systems that support demand-responsive transportation services, which include transportation provided by public or private entities that do not operate on fixed routes. Demand-responsive systems encompass a wide variety of service types, including dial-a-ride, taxi subsidy, route deviation, vanpool, and complementary paratransit services. These systems rely on coordinated operational processes that enable travelers to request trips, operators to assign resources, and providers to deliver transportation services efficiently.

RSD systems typically perform three core functions:

- **Reservations.** Capabilities allow customers or their representatives to request trips through booking interfaces.

- **Scheduling.** Functions match trip requests with available resources based on time, origin and destination, vehicle type, and rider requirements.

- **Dispatching.** Functions manage real-time vehicle deployment and trip execution to ensure efficient and reliable service.

A central objective of the standards effort is to ensure that RSD systems can operate seamlessly across transportation ecosystems while maintaining strong cybersecurity protections. This includes addressing secure data exchange, protecting traveler information, and supporting trusted interactions among systems and stakeholders. By advancing interoperable and secure standards, the initiative aims to enable coordinated and efficient transportation services that function reliably across organizational and technological boundaries.

Previous MAT standards initiatives produced foundational guidance, including assessments, roadmaps, and cybersecurity coordination planning, which established the groundwork for ongoing standards development. Building upon that work, the current effort focuses on defining and implementing critical activities needed to address remaining standards gaps and improve interoperability within ITS environments.

<span id="section-2"></span>

## 2 Current System and Situation

<span id="section-2-1"></span>

### 2.1 Background and Scope

Reservations, scheduling, and dispatching (RSD) systems and related standards are used to provide demand-responsive services. These are systems for transporting individuals, including through the provision of designated public transportation service by public entities and of transportation service by private entities, including but not limited to specified public transportation service, which is not a fixed route system \[49 CFR Part 37, Section 37.3\]. As described in the Federal Transit Administration (FTA) Americans with Disabilities Act (ADA) Circular, demand responsive systems encompass a wide variety of service types, including traditional dial-a-ride service, taxi subsidy service, vanpool service, route deviation service, and complementary paratransit.

<span id="section-2-2"></span>

### 2.2 Description of Current System

An RSD technology system typically includes three major functions:

- **Reservations**: a customer reserves a trip by contacting the agency providing the service, or by using the agency’s RSD system directly.

- **Scheduling**: the RSD system matches the trip to the time, origin/destination, vehicle type (and other requirements such as child car seat, luggage storage, or a personal care attendant \[PCA\]) needed for providing the trip.

- **Dispatching**: the agency uses the RSD system to assist in dispatching vehicles to pickup and dropoff customers.

The underlying database in RSD software systems acts as the central repository for the data that enables, optimizes, and records all aspects of demand-responsive transportation. It manages this data which is necessary for RSD systems including client/customer data and characteristics, vehicle operator data and vehicle data. This data is critical for RSD systems to be used in real-time to perform the aforementioned functions.

Key roles of this database include the following:

- **Centralized Data Management:** It stores comprehensive, up-to-the-minute information on passengers (eligibility, mobility aids, frequently used pickup and dropoff addresses), vehicles, vehicle operators, and funding sources.

- **Real-Time Optimization (Continuous Dynamic Optimization): RSD** systems use database-backed algorithms to instantly re-optimize routes based on new bookings, cancellations, or traffic delays, ensuring high efficiency and on-time performance.

- **Trip Matching and Scheduling:** It links passenger trip requests (time, date, destination) with available vehicles, automatically clustering trips to maximize shared rides.

- **Regulatory Compliance and Reporting:** The database maintains detailed audit logs to meet Americans with Disabilities Act (ADA) requirements, Federal Transit Administration (FTA) reporting, and other compliance needs, reducing manual data entry.

- **Operational Visibility:** It provides the ability to report on various aspects of demand-responsive services and to calculate key metrics such as on-time performance, revenue miles, cost per trip, and number of no-shows, supporting data-informed decision-making.

- **Integration with Geographic Information Systems (GIS) and Automatic Vehicle Location (AVL):** This database interacts with GIS, and technology such as AVL and on-board mobile data terminals (MDT) to receive real-time vehicle location data and send electronic manifests to vehicle operators.

It is important to recognize that the contents of this database are local and can be initially populated in one of two ways. If the RSD system is being deployed without there being an earlier RSD system in-place, the data must be manually entered. If there is a prior RSD system, typically the existing database is converted by the new RSD system vendor to the new database and its required format needed by the new RSD system. Often, the RSD system vendor will develop a list of fields that will be converted from the existing database to the new database. (This development often includes the logic required to populate fields in the new database that have no match in the old database.)

Services that require RSD functions include demand-responsive and on-demand services including but not limited to microtransit. These services are defined as follows:

- **Demand-Response Service**: Any system of transporting individuals, including the provision of designated public transportation service by public entities and the provision of transportation service by private entities, including but not limited to specified public transportation service, which is not a fixed route system \[49 CFR Part 37, Section 37.3\]. Also commonly referred to as a demand response system. As described in the FTA ADA Circular, demand responsive systems encompass a wide variety of service types, including traditional dial-a-ride service, taxi subsidy service, vanpool service, route deviation service, and complementary paratransit \[RSD Glossary\].

- **On-Demand Service**: A concept envisioning an interconnected and coordinated mobility ecosystem to meet the needs of all users by providing the safe, reliable, and efficient movement of travelers and goods. This service offers users personalized mobility and goods delivery options upon request, matched with coordinated network strategies of service providers and operations managers. This is based on the principle that transportation is a commodity where options have distinguishable values \[RSD Glossary\].

- **Microtransit**: A technology-enabled transit service that typically uses shuttles or vans to provide pooled on-demand transportation with dynamic routing. Typically, microtransit services are operated by or provided on behalf of a government entity or nonprofit organization but privately operated microtransit programs may also exist. Variations could include fixed schedules and routes and larger or smaller vehicles \[RSD Glossary\].

[Figure 1](#_Ref111618528) presents a typical process for RSD services. Please note that this Needs Assessment does not include the payment portion of the process. The database described above is used and managed throughout this process.

<img src="media/image20.png" style="max-width:100%;height:auto;width:5.64575in" alt="Timeline Description automatically generated" />\
(Source: Transit Cooperative Research Program (TCRP) Report 210)

<span id="_Ref111618528" class="anchor"></span>**Figure 1. Reservation, Scheduling, and Dispatching within the Steps**

Making a reservation for using a specific mobility service consists of trip booking, management of standing orders or subscription trips, and modifying or cancelling a trip. Another term that is often used as a substitute for reservation is “booking,” which “allows reservation of specific assets for a specific place, time and date,” \[TOMP\].

Scheduling demand-responsive service trips consists of using multiple criteria or parameters to deliver the service using specific vehicles (with specific vehicle operators if necessary based on their capabilities) taking specific routes for public transit service. Criteria and parameters used in scheduling may include the following:

- Actual street network in the service providers’ service areas, including parameters associated with street network segments (e.g., physical barriers, running speed by time of day, and appropriate dwell times for the boarding and alighting of passengers)

- Dwell time

- On-board capacity, including capacity for mobility aids/devices

- Average vehicle speed profile for street segments

- Grouping based on geographic location of origin and destination of trips

- Avoidance of street segments with detours/road closures

- Accessibility needs such as the need for a lift/ramp-equipped vehicle

Scheduling must set priority levels on all ADA complementary paratransit trips, which require higher service standards. Scheduling for paratransit or demand-responsive transit trips includes the generation of daily manifests for each run, indicating pull-in and pullout times, the projected arrival time of a vehicle at each pickup and drop-off location, and listing the trip events in chronological order.

When creating a daily manifest, scheduling must consider any vehicle assignment restrictions. For example, certain vehicles can provide only a specific type of trip (e.g., buses with wheelchair ramps/lifts). Dispatching “refers to an operations management function which involves assigning vehicles, tracking fleet location, managing schedule adherence, managing trip manifests and other operational functions,” \[HIRTA ConOps, p. 4\]. Dispatching consists of multiple functions, particularly when it is done for public transit service \[EDT\], and every transit agency does not dispatch service in the same way. In the dispatching use case, the following high-level dispatch functions are considered:

- Dispatching and scheduling of transit vehicles in accordance with established policies and procedures.

- Operation of a two-way radio and/or other communication system and/or phone system to dispatch transit vehicles and vehicle operators.

- Preparatory work at the beginning of each shift, such as assigning vehicles to vehicle operators, distributing keys and on-board computers (e.g., tablets), coordination of repair work and vehicle substitution to maintain service levels, monitoring and reporting of vehicle operator tardiness, attendance, and situational occurrences to supervisors.

- Directing vehicle operators regarding the timely and efficient routing of transit services.

- Using computer-aided dispatch (CAD)/automatic vehicle location (AVL) system to monitor and manage operations, and to assist in resolving operating issues.

- Coordinating schedules and preparation of recommended routes in the event of service disruptions.

- Receiving and responding to customer inquiries or complaints regarding service.

- Maintaining a log of radio transmissions and other critical operational data.

- Advising staff and other agencies of emergency situations, weather conditions, road closures and other matters relevant to mobility service.

- Receipt, verification and reconciliation of completed trip information to ensure accuracy in billing and recordkeeping.

Please note that as this MAT Standards project continues (please see Section 3 for Next Steps), we are incorporating, as appropriate, output from the current Transit Data Interoperability project being conducted by ITS America for the Federal Transit Administration (FTA). The purpose of the FTA project is to develop a national roadmap for transit data interoperability in the United States. ITE will review output and deliverables from this project to:

- Identify areas of useful integration with the MAT Standards project and areas of overlap.

- Identify gaps beyond those identified in the prior phase of the MAT Standards project that are most important to recognize and address.

- Recognize activities that the FTA project identifies for potential future USDOT programs.

- Identify the “pain” points or points of friction that are hindering “The Complete Trip” that can be removed through the development of MAT standards.

- Identify actions that USDOT could take in the future to ensure a clear path forward toward transit data interoperability.

<span id="section-2-3"></span>

### 2.3 Description of the Current Situation

The existing issues associated with RSD standards gaps and discrepancies are listed below, and identified through the *Multimodal and Accessible White Paper on Reservations, Scheduling, and Dispatching* \[MAT White Paper\]:

- **Proprietary Systems**: The use of different proprietary systems for RSD limits the development and adoption of standardized RSD processes, resulting in inconsistent and fragmented data across agencies.

- **Limited Deployment of Open-Source Software**: While some open-source software products like RideSheet and RidePilot include RSD functionality, their deployment is limited to a small number of agencies, restricting widespread standardization.

- **Low Priority in Transit Industry**: Standardizing RSD functionality has not been a priority for the transit industry, despite its importance for efficient operations.

- **Unique Agency Processes**: Many transit agencies claim to have unique methods for reservations, scheduling, and dispatching, which complicates the creation of universal standards even though the basic functionality is similar across agencies.

- **Lack of Governance**: Efforts to standardize RSD processes are being conducted by nontraditional standards development organizations (SDOs) (a.k.a. Community Standards Development Organizations (CSDOs)) like MobilityData and California Integrated Travel Project (Cal-ITP), which face challenges in securing consistent funding and industry support.

- **Missing or Non-Harmonized Standards**: There is a lack of comprehensive standards or specifications governing essential RSD processes, such as reservations, scheduling, and dispatching, which are critical for transit operations. Also, existing RSD standards have not been harmonized.

- **Vendor Prioritization**: Vendors have not prioritized the inclusion of standards or specifications like the Transactional Data Specifications (TDS) in their product roadmaps, which hinders the adoption of these standards or specifications. This makes it challenging to widely deploy RSD systems across multiple agencies in a region since it will be difficult to exchange data among agencies. (One approach to addressing this issue is to ensure that RSD procurement specifications are used in the demand-response transit industry. These specifications act as the foundational, legally-binding, technical and functional requirements that define the performance, management, and operational standards for vehicles, technology, and services. They are crucial for ensuring that RSD software enables efficient scheduling, and services comply with federal, state, and local regulations while maximizing operational efficiency.)

- **Lack of Funding**: There is a significant lack of funding to complete the development and demonstration of RSD standards that are currently in progress, such as the general on-demand feed specification (GOFS). This has led to the delay in or non-completion of several standardization efforts.

These issues collectively contribute to the fragmentation and inefficiency in RSD systems across the transit industry.

<span id="section-2-4"></span>

<span id="current-system-stakeholders"></span>

### 2.4 Current System Stakeholders

[**Table 1**](#_Ref219839648) identifies all agencies and groups with a vested interest in the project, as well as their roles, responsibilities, and current operational scenarios.

<table>
<caption><p><span id="_Ref219839648" class="anchor"></span>Table 1. Stakeholders and Roles/Responsibilities</p></caption>
<colgroup>
<col style="width: 19%" />
<col style="width: 61%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr>
<th><p>Stakeholder Name</p></th>
<th><p>Stakeholder Roles and Responsibilities</p></th>
<th><p>Reference</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Agency</p></td>
<td><p>Identifies a transit entity which is often synonymous with a transit agency. Note that in some cases, such as when a single agency operates multiple separate services, agencies and brands are distinct. A transit agency operates and manages transit services, including fixed-route and demand-responsive transit, and collaborates with other stakeholders to improve access to public transit.</p>
<p>For RSD, a transit agency directly oversees or contracts for call center staff, dispatchers, reservationists, schedulers, vehicle operators, supervisors, and system administrators responsible for operations, management, maintenance, safety and security.</p></td>
<td><p>RSD Glossary, 2.9.</p></td>
</tr>
<tr>
<td><p>Broker</p></td>
<td><p>The broker enters into a main agreement with a transit agency but also enters into sponsorship agreements with other funding entities such as human service agencies that fund transportation for their clients. On the service delivery side, a broker contracts with and pays each service provider on behalf of the sponsors. One of the broker’s main functions is to organize the service delivery network. A broker can also perform other functions more typically associated with a transit agency or sponsoring human service agency (e.g., eligibility determination, fare media or account management, complaint management and customer service functions).</p></td>
<td><p>RSD Glossary, adapted from 2.24, Brokerage.</p></td>
</tr>
<tr>
<td><p>Caregivers and Family Members</p></td>
<td><p>These stakeholders may assist and support passengers/riders with access to transportation services.</p></td>
<td><p>generated</p></td>
</tr>
<tr>
<td><p>Customer Service Representative</p></td>
<td><p>A person who assists passengers with questions and needs (fare and route information, directions, etc.), refers customers to an appropriate person for additional assistance, and may perform reception duties.</p></td>
<td><p>RSD Glossary, 2.39.</p></td>
</tr>
<tr>
<td><p>Dispatcher</p></td>
<td><p>Staff who communicate with passengers, vehicle operators, and maintenance staff ensure buses arrive on time to locations, alert vehicle operators to delays, driving conditions, and traffic pattern changes.</p></td>
<td><p>RSD Glossary, 2.48.</p></td>
</tr>
<tr>
<td><p>Government and Regulatory Bodies</p></td>
<td><p>Entities that provide funding, policy guidance, technical support, and oversight for the agencies providing demand-response transit service. Also, these entities ensure compliance with transportation regulations, support public transportation, and develop transportation policies.</p>
<p>Finally, these stakeholders include those organizations that benefit from data/reporting capabilities such as FTA, Federal Highway Administration (FHWA), USDOT, Intelligent Transportation Systems Joint Program Office (ITS JPO), State Departments of Transportation (DOTs), and Metropolitan Planning Organizations (MPOs) / Regional Planning Organizations (RPOs).</p></td>
<td><p>generated</p></td>
</tr>
<tr>
<td><p>Mobility Coordinator/ Manager</p></td>
<td><p>Staff that facilitate short-range planning and management activities and projects for improving coordination among public transportation and other transportation service providers but does not include operating public transportation services.</p></td>
<td><p>RSD Glossary, adapted from 2.89, Mobility Management.</p></td>
</tr>
<tr>
<td><p>Operations Manager</p></td>
<td><p>The individual that provides oversight and monitoring of the service providers but does not perform any of the call and control center functions (reservations, scheduling, dispatching, handling rider’s service-day calls) nor any service delivery functions.</p></td>
<td><p>RSD Glossary, adapted from 2.7, Administrator Broker.</p></td>
</tr>
<tr>
<td><p>Passenger/Rider</p></td>
<td><p>End user of a demand-response transit system. They benefit from improved mobility, and access to education, healthcare, entertainment, shopping, and other life activities.</p></td>
<td><p>generated</p></td>
</tr>
<tr>
<td><p>Reservationist</p></td>
<td><p>An individual responsible for performing reservations, including receiving and booking trip requests.</p></td>
<td><p>RSD Glossary, 2.122.</p></td>
</tr>
<tr>
<td><p>Rider Companion</p></td>
<td><p>A companion (e.g., friend or family member) is a person who accompanies a customer on a trip. A companion does not count as a Personal Care Attendant (PCA) unless the eligible individual regularly makes use of a personal care attendant, and the companion is acting in that capacity. For ADA complementary paratransit systems, a registered customer is typically permitted to have one companion (or a limited number of companions) accompanying the rider on a trip, if the trip time and the trip’s origin and destination of the companion’s trip is exactly the same as the ADA paratransit customer. A companion fare is the same as the customer fare versus PCAs who ride free. Many transit agencies have a policy of allowing additional companions but on a space-available basis only.</p></td>
<td><p>RSD Glossary, 2.30.</p></td>
</tr>
<tr>
<td><p>Scheduler</p></td>
<td><p>An individual responsible for performing scheduling, including the process of determining the path and schedule of vehicles to serve requested trips.</p></td>
<td><p>RSD Glossary, 2.132.</p></td>
</tr>
<tr>
<td><p>Social Service Organization / Client-Traveler Advocate Operation</p></td>
<td><p>While there is some overlap with the Mobility Coordinator, these types of groups are typically heavily involved with creating an awareness of transportation options among their clients / members and support their independent travel. They may also become a liaison when travel issues arise.</p></td>
<td><p>generated</p></td>
</tr>
<tr>
<td><p>Technology Vendor/ Developer</p></td>
<td><p>A technology vendor/developer designs, develops and deploys software, assistive technologies, and infrastructure for transportation systems. Further, they create and integrate platforms for transit operations and management, including demand-response scheduling and dispatching software using relevant data standards.</p></td>
<td><p>generated</p></td>
</tr>
<tr>
<td><p>Vehicle Operator</p></td>
<td><p>A vehicle operator (also referred to as a public transportation operator or vehicle operator) is an individual responsible for the safe and efficient transportation of passengers using a transit vehicle. Key responsibilities include: Operating the vehicle safely and efficiently along designated routes and schedules; Collecting fares and managing farebox transactions; Assisting passengers, including those with disabilities, with boarding and alighting, in accordance with regulations like the ADA; Maintaining a clean and safe environment within the vehicle; Performing pre- and post-trip inspections to ensure the vehicle is in good working order; Reporting any accidents, incidents, or mechanical issues to the appropriate authorities; Providing information to passengers regarding routes, schedules, and transfers; and Communicating effectively with passengers and transit dispatch.</p></td>
<td><p>RSD Glossary, 2.104.</p></td>
</tr>
</tbody>
</table>

<span id="section-3"></span>

## 3 Justification for and Nature of Changes

Section 3 describes the known limitations of existing RSD systems. Justifications for the development of RSD systems and applications that use standards or specifications to improve demand-responsive transit services are considered. The section represents the transition from the RSD systems that exist today to the system(s) or applications desired that use standards. Under desired changes we may expect new system and application development; RSD capability changes; system processing changes; interface changes; operational environment changes; and support changes. To help guide future RSD system development, discussion of priorities amongst these changes may be necessary.

<span id="section-3-1"></span>

### 3.1 Process for Identifying Stakeholder Needs

The process used to identify stakeholder needs is provided below. The key steps that were followed to identify user needs are as follows:

- Reviewed the needs that were identified by RSD stakeholders (an RSD Subcommittee consisting of representatives from major stakeholder groups \[e.g., American Public Transportation Association\]) and developed prior to and during the development of the RSD Glossary.

- Conducted research about the needs of demand-response transit stakeholders in RSD in the transit industry. This included reviewing user needs that were identified for RSD functions in prior, current, and relevant USDOT ITS JPO projects (e.g., ITS4US projects).

- Used subject matter expertise (e.g., understanding of demand-response transit RSD, operations and business processes) provided by the ITE subject matter experts.

- Incorporated the Final Needs Assessment into the RSD Concept of Operations.

<span id="section-3-2"></span>

### 3.2 Justification of Desired Needs

As was discussed in Section 2 (Current System or Situation), there are limitations in the way RSD functions are accomplished with transit agencies and the demand-response transit services they provide. One of the issues with the current situation is that the existing standards and specifications are not always used by RSD systems and applications, and the standards and specifications that exist are not harmonized. This ConOps is intended to be a generic ConOps, non-specific to any single RSD system or application. This section discusses common, all-purpose justification for changes to develop relevant RSD standards for demand-responsive transit in the U.S. market.

The needs are divided into five categories to correspond with the stakeholders involved in each of the Reservations – Scheduling – Dispatching processes. In addition, there is a general category and special consideration was given to stakeholder cybersecurity and privacy needs.

Needs for each category are collected in the five tables listed in Section 3.2.1 below. The table includes the following columns:

- UNID – User Needs Identification number

- Description – Describes a uniquely identifiable, solution-free Need Statement

- Rationale – Describes the intent or justification for the why the capability is needed in the system

<span id="section-3-2-1"></span>

<span id="stakeholder-needs-breakdown"></span>

#### 3.2.1 Stakeholder Needs Breakdown

From the stakeholders' perspective, the needs for RSD standards are as follows:

<span id="section-3-2-1-1"></span>

##### 3.2.1.1 Need 01: Reservations

<table>
<caption><p><span id="_Toc227132603" class="anchor"></span>Table 2. Stakeholder Need 01 Reservations</p></caption>
<colgroup>
<col style="width: 5%" />
<col style="width: 43%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><p>UN ID</p></th>
<th><p>Description</p></th>
<th><p>Rationale</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>1a</p></td>
<td><p><strong>Multiple Booking Access Methods</strong>. Passengers need the ability to access Reservations through customizable communications channels.</p></td>
<td><p>Passengers including customers with limited access to electronic devices (e.g., smart phones or computers with internet access) must have the ability to access information, conduct trip planning, selection, cancellation, execution, and acquire reservation and current trip status through multiple communication channels including electronic channels, Interactive Voice Response (IVR), and call center agents.</p></td>
</tr>
<tr>
<td><p>1b</p></td>
<td><p><strong>Multiple Passenger Reservations.</strong> Customers need the ability to make advanced reservations for the specific rider and their companion(s) (e.g., self-serve, agency driven, caregiver).</p></td>
<td><p>Several types of people or organizations make reservations for themselves or for other riders. Passengers may make reservations for themselves and/or their caregiver, or a social service organization or caregiver may make reservations for an eligible rider (and a companion). Regardless of the type, the Reservation system must provide access to an authorized person who can make advanced reservations for the rider and their caregiver and/or companion(s).</p></td>
</tr>
<tr>
<td><p>1c</p></td>
<td><p><strong>Recurring Trips</strong>: Passengers need the ability to make and manage subscriptions/ standing order bookings for recurring trips (e.g., every Monday, every third Wednesday).</p></td>
<td><p>Customers may book one-time, round-trip or recurring (a.k.a. standing order) trip reservations. Customers should be able to reserve multiple, recurring trips that occur in the future, so they set up their request only once for standing order trips.</p></td>
</tr>
<tr>
<td><p>1d</p></td>
<td><p><strong>Flexibility</strong>: Passengers need flexibility in making spontaneous reservations.</p></td>
<td><p>Customers must have the ability to make same-day, on-demand (as soon as possible) reservations in accordance with the agency’s policies to allow riders to arrange more spontaneous travel rather than making a reservation one or more days in advance.</p></td>
</tr>
<tr>
<td><p>1e</p></td>
<td><p><strong>Preferences and Accommodations:</strong> Passengers need to tailor their reservations to accommodate their preferences including (but not limited to):</p>
<ul>
<li><p>Select pick-up/drop-off locations and times (days)</p></li>
<li><p>Identify notifications to be sent</p></li>
<li><p>Group travel (multiple passengers including family members and/or caregivers)</p></li>
<li><p>Select preferred language</p></li>
<li><p>Accommodate support animal</p></li>
<li><p>Accommodate wheelchairs and other mobility devices including tie-down types.</p></li>
<li><p>Accommodate luggage, shopping charts, buggies, etc.</p></li>
</ul></td>
<td><p>Customers may require accommodations to meet their current circumstances or preferences. As such, the reservations process should allow the customer to tailor their vehicle request or information method to meet their preferences, including any special circumstances (e.g., need for wheelchair-accessible vehicles [WAV]).</p></td>
</tr>
<tr>
<td><p>1f</p></td>
<td><p><strong>User Profile:</strong> Passengers need to access regularly used/requested information such as rider profile information (e.g., frequently used addresses, preferences, mobility aids, etc.) without having to retype the information into the reservations request.</p></td>
<td><p>For a recurring customer or a registered user of the system, a customer often retypes in the same information repeatedly. The information may be stored by the Reservation system or by the Customer. Regardless, the regularly used information should be available to be selected in the reservation request automatically.</p>
<p>Note: Only data that is necessary to fulfil the reservation should be available, but no more. This need should be balanced with Need 04 (a. Security and b. PII Ownership)</p></td>
</tr>
<tr>
<td><p>1g</p></td>
<td><p><strong>Fare Benefits:</strong> Passengers meeting transit agency policies for fare benefits need to confirm they are using a reduced fare when making a reservation.</p></td>
<td><p>Discounts can be applied by transit agencies for passengers based on criteria identified by the agency or government policies. Passengers should confirm whether they are using a benefit for which a fare reduction may be applied.</p></td>
</tr>
<tr>
<td><p>1h</p></td>
<td><p><strong>Connecting Multiple Modalities:</strong> Customers need to be able to personalize their trip plans using multimodal transportation methods that include walking, microtransit, and fixed route transit.</p></td>
<td><p>Trip planning tools can include multimodal transportation planners. To accommodate multiple mobility services, Reservation systems should enable customers to plan multimodal trip plans that include reservations and travel using Demand Responsive Transit.</p></td>
</tr>
<tr>
<td><p>1j</p></td>
<td><p><strong>Manage Reservations:</strong> Customers need the ability to manage their reservations including viewing or cancelling the reservations or updating details that will not impact scheduling. For example, it may include adding notifications, changing contact information, and changing companion information. It does not include changing pick up / drop off times or locations, or changing the number of passengers</p></td>
<td><p>Sometimes customers change contact or preference information after a reservation is made. This includes the ability of the customer to change specific information details that are unrelated to most scheduling logistics. Thus, it covers the ability for a customer to cancel their reservation or change notifications or contact information of their reservations.</p>
<p>The contact methods are covered in Need 01a. Customers should be able to manage their reservations using multiple communication channels.</p></td>
</tr>
<tr>
<td><p>1k</p></td>
<td><p><strong>Energy Considerations:</strong> Customers need the ability to select an option to reserve a trip that provides for carbon reduction based on the type of vehicles and/or policies supported by the Transit Agency.</p></td>
<td><p>As more customers request carbon neutral options, some agencies are providing choices for customers to select a “green” alternative. As more agencies switch to alternative fuel and electric vehicle fleets, this may become more prevalent throughout the transit industry.</p></td>
</tr>
</tbody>
</table>

<span id="section-3-2-1-2"></span>

##### 3.2.1.2 Need 02: Scheduling

<table>
<caption><p><span id="_Toc227132604" class="anchor"></span>Table 3. Stakeholder Need 02 Scheduling</p></caption>
<colgroup>
<col style="width: 6%" />
<col style="width: 43%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><p>UN ID</p></th>
<th><p>Description</p></th>
<th><p>Rationale</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>2a</p></td>
<td><p><strong>Customer Service Schedule:</strong> Scheduling systems need to schedule reservations to accommodate customer preferences and to meet customer convenience and trustworthiness.</p></td>
<td><p>Scheduling systems must review and schedule advanced reservations including standing orders to provide the services requested by the customer including date and time, number of passengers, number of personal care attendants (PCAs), number of companions, physical and information preferences, etc.</p></td>
</tr>
<tr>
<td><p>2b</p></td>
<td><p><strong>Service Productivity and Optimization:</strong> Scheduling systems need to schedule agency resources (driver work, vehicle usage – wear and tear, fuel) to balance agency efficiency with customer convenience.</p></td>
<td><p>In paratransit (and especially for dedicated service), productivity is commonly measured as the cost of passenger trips per hour [as described by the National Transit Database]." While customer convenience is typically described as the quality of service, that is as described by the RSD glossary, "[t]he quantity of service (QOS)…produced per unit of resources applied.</p></td>
</tr>
<tr>
<td><p>2c</p></td>
<td><p><strong>Route Optimization:</strong> Scheduling systems need to minimize the miles traveled with and without passengers for each daily vehicle schedule (from pull-out to pull-in) while meeting customer reservations needs.</p></td>
<td><p>Scheduling systems should maximize operational efficiency, reduce operating costs, and improve other service factors for all passengers. For example, by leveraging algorithms, scheduling can minimize "deadhead" miles (e.g., miles traveled without passengers to reach the first pickup or return to the garage/yard), maximize vehicle capacity utilization, ensure timely arrivals, and adapt to real-time changes like traffic congestion or trip cancellations and modifications.</p>
<p>The effect of optimization could have impacts on traffic, the environment, human resources, etc.</p></td>
</tr>
<tr>
<td><p>2d</p></td>
<td><p><strong>Service Coordination:</strong> Coordinating agencies need to integrate key services including inter-agency resource availability and service schedules.</p></td>
<td><p>Service coordination is conducted often by transit agencies to better accommodate customer needs. Coordination may include the following:</p>
<ul>
<li><p>Managing information dissemination which could include sharing resources (e.g., vehicles), and identifying the availability of resources;</p></li>
<li><p>Integrating scheduling of coordinated agencies services; and</p></li>
<li><p>Managing and reconciling fare payment among service providers.</p></li>
</ul>
<p>Also, service coordination requires additional protections of PII and enforcing cybersecurity provisions.</p></td>
</tr>
<tr>
<td><p>2e</p></td>
<td><p><strong>Coordination with Fixed Routes</strong>: Scheduling systems need to coordinate with the Transit Agency fixed-route services depending on agency policies (e.g., riders can use demand-response services to access fixed-route services).</p></td>
<td><p>Transit agencies and customers can use DRT services to provide first- and last-mile access to fixed-route transit and other mobility services. Transit agencies may have a policy that requests that riders use paratransit service to access fixed-route services before considering taking the whole trip on paratransit. This need accommodates both conditions.</p></td>
</tr>
<tr>
<td><p>2f</p></td>
<td><p><strong>Customer Reservation Communication:</strong> Scheduling systems need to share the reservation details and status via the customer's preferred communications channel throughout reservations planning process</p></td>
<td><p>Passengers need to know the details of their reservations as recorded by the Scheduling system. This includes whether the reservation is pending, confirmed, rejected or cancelled. Booking details include rider preferences and accommodations including pickup and dropoff times, and pickup windows.</p>
<p>NOTE: Reservations states are defined in <em>RSD Glossary Reservation Status</em></p></td>
</tr>
<tr>
<td><p>2g</p></td>
<td><p><strong>Reschedule:</strong> Scheduling systems need to update the trip plans (manifests) for drivers and vehicles due to many planned changes such as construction, weather, and customer bookings including cancellations.</p></td>
<td><p>Changes occur to driver manifests throughout the course of the service day. Prior to starting a route, a manifest may be changed by the scheduling system, or scheduler. If a piece of work has started, Dispatching (Service coordination and support [Need 03b]) manages the changes.</p></td>
</tr>
</tbody>
</table>

<span id="section-3-2-1-3"></span>

##### 3.2.1.3 Need 03: Dispatching

<table>
<caption><p><span id="_Toc227132605" class="anchor"></span>Table 4. Stakeholder Need 03 Dispatching</p></caption>
<colgroup>
<col style="width: 6%" />
<col style="width: 43%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><p>UN ID</p></th>
<th><p>Description</p></th>
<th><p>Rationale</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>3a</p></td>
<td><p><strong>Reliable Dispatch/Operator Communication</strong>: Dispatchers need dependable data and voice communication methods (such as data radios, cell phones, tablets, or mobile data terminals (MDTs)) to provide timely information between vehicle operators and Dispatchers including current (or updated) manifests and manifest change notifications.</p></td>
<td><p>When a schedule changes due to unforeseen circumstances, Dispatch and the Vehicle Operator must communicate with each other. The communication is usually through digital messages, updated manifest information, and/or voice communication. Actions that impact real-time operations may include customer no-shows or last-minute cancellations, or traffic congestion, construction, and weather. The impacts to the manifest needs to be communicated in a concise and timely way.</p></td>
</tr>
<tr>
<td><p>3b</p></td>
<td><p><strong>Service Coordination and Support</strong>: Dispatchers need the ability to manage and coordinate service as resources and information change, including moving trips from one vehicle to another, or from an agency vehicle to another service provider’s vehicle.</p></td>
<td><p>During DRT operations, dispatchers must manage resources to meet customer travel needs and real-time situations. This may be as simple as an agency replacing or adjusting a trip plan, or it may require that trip details need to be exchanged between multiple systems or service providers, such as from one scheduling system to another.</p>
<p>Real-time situations are managed using technology systems, such as automatic vehicle location (AVL) and computer-aided dispatching (CAD). These support technologies facilitate the efficient and effective management of vehicles and vehicle operators reliably and in a timely manner.</p></td>
</tr>
<tr>
<td><p>3c</p></td>
<td><p><strong>Safety Considerations</strong>: Dispatch systems need to provide safe notifications [communications] for vehicle operators during operations.</p></td>
<td><p>Dispatch systems must provide timely and safe communication, and vehicle operators typically are limited to using on-board devices while they are operating vehicles. Thus, Dispatch systems must be able to deliver</p>
<p>hands-off and eyes-off notifications.</p></td>
</tr>
<tr>
<td><p>3d</p></td>
<td><p><strong>Advanced Customer Status Communications:</strong> Dispatch systems need to collect, aggregate and notify Passengers of their current reservation event and status information. This may include information about same day confirmation status, expected delays and estimated time of arrival (ETA).</p></td>
<td><p>Dispatching systems collect and monitor vehicle locations, destinations, trip timings and other pertinent information about passengers and their reservations. The system then packages this operational information for one or more end users including passengers.</p></td>
</tr>
</tbody>
</table>

<span id="section-3-2-1-4"></span>

##### 3.2.1.4 Need 04: Security and Privacy

<span id="_Toc227132606" class="anchor"></span>**Table 5. Stakeholder Need 04 Security and Privacy**

| UN ID | Description | Rationale |
|----|----|----|
| 4a | **Security and Privacy Considerations:** Systems need to ensure Confidentiality, Integrity, and Availability (CIA) for at-rest and in-transit data at all layers of security including data and communications. | Cybersecurity threats and personal data security are critical to meet federal, state and local laws and policies. The standard for security is the data and communications CIA. |
| 4b | **PII Data ownership:** Passenger and users need to manage and control the use and distribution of their personal and operational data throughout the lifecycle of their engagement with the reservations system. | PII belongs to the “person” for which the information describes. Systems that use, store or manage PII must disclose who, when, how and how often their data is used. In addition, this need includes the lifecycle of the data from when it is entered, updated or deleted. |

<span id="section-3-2-1-5"></span>

##### 3.2.1.5 Need 05: General

<table>
<caption><p><span id="_Toc227132607" class="anchor"></span>Table 6. Stakeholder Need 05 General</p></caption>
<colgroup>
<col style="width: 5%" />
<col style="width: 0%" />
<col style="width: 43%" />
<col style="width: 0%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th colspan="2"><p>UN ID</p></th>
<th><p>Description</p></th>
<th colspan="2"><p>Rationale</p></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2"><p>5a</p></td>
<td><p><strong>Accessible Design:</strong> All RSD system users need the ability to customize the accessibility features in the RSD system to accommodate their abilities.</p></td>
<td colspan="2"><p>Users, whether passengers, schedulers, dispatchers, and other stakeholders require an inclusive design that supports their need for accessible features in RSD systems to fulfill their work. For example, the following specific needs are included in the general accessible design need:</p>
<ul>
<li><p>People with visual disabilities (PwVD) must have the ability to customize their RSD features to accommodate their abilities, such as accessing audio, auto-described graphics, and haptic feedback or audio alerts to assist them to use RSD systems.</p></li>
</ul>
<p>People with audio disabilities (PwAD) must have the ability to customize their RSD features to accommodate their abilities, such as accessing text-based or haptic feedback alerts to assist them to use RSD systems.</p></td>
</tr>
<tr>
<td colspan="2"><p>5b</p></td>
<td><p><strong>Preparedness and Response:</strong> Agency staff (schedulers and dispatchers) need to prepare plans for communicating the impact of disaster response to current or impacted DRT riders.</p></td>
<td colspan="2"><p>Agency staff must be able to communicate the impact of disaster response to their customers during an “emergency” or major disruption. The criticality of an emergency or major disruption may be defined in an Agency’s <em>Emergency Preparedness and Response Plan</em>. This plan must include the details of what and how they will communicate with impacted riders on the effects on their reservations and DRT service due to the disruption.</p>
<p>This need may use Need 03d as the method for communicating to their riders and customers.</p></td>
</tr>
<tr>
<td><p>5c</p></td>
<td colspan="3"><p><strong>Service Trustworthiness and Convenience:</strong> Passengers need to have confidence in the booking, implementation, and quality of the service articulated by agency policies and reservation request.</p></td>
<td><p>Passengers must trust that the services they requested include accommodations, preferences, and performance of the reservation to be provided by the transit agency, vehicle, and driver.</p></td>
</tr>
<tr>
<td colspan="2"><p>5d</p></td>
<td></td>
<td colspan="2"></td>
</tr>
</tbody>
</table>

By addressing these needs, RSD standards will lead to improved mobility, enhanced customer satisfaction, and improved demand-responsive transit service effectiveness and efficiency.

<span id="section-3-3"></span>

### 3.3 Priorities among Changes

After compiling the needs described in the prior subsection, the needs were prioritized based on industry best practices, legal compliance requirements (e.g., ADA service criteria), FTA reporting and service requirements, impact on user experience, and compliance with state and local work rules (e.g., vehicle operators’ breaks).

The recommended priorities, from highest to lowest, are as follows:

1.  **ADA Compliance and Other Legal Mandates** **(Highest Priority)**: Standards must first ensure that the system meets all Federal, state, and local legal requirements to avoid sanctions and guarantee service to all travelers.

    1.  **Service Area: **Service must be provided to origins and destinations within corridors of a mile on each side of fixed routes, including small areas surrounded by corridors.

    2.  **Response Time: **Service must be available to pick up passengers at their requested time, with next-day reservation service mandatory. Agents may negotiate pickup times within one hour of the request.

    3.  **Fares: **Paratransit fares cannot exceed twice the fare for a similar trip on the fixed-route system.

    4.  **Trip Purpose Restrictions: **No restrictions or priorities based on trip purpose are allowed.

    5.  **Hours and Days of Service: **Service must operate during the same hours and days as the fixed-route system.

    6.  **Capacity Constraints: **No constraints, such as limiting the number of trips, waiting lists, or significant numbers of missed/untimely trips, are permitted.

2.  **Service Quality and User Experience**: These standards directly affect the daily lives of riders and the reliability of the service.

    1.  **On-Time Performance (OTP)**: Defining strict windows for on-time pickups (e.g., 30-minute windows) and reducing excessively late trips.

    2.  **Negotiation Integrity**: Standards for negotiating trip times, ensuring the agency does not force a ride more than one hour before/after the requested time and within the passenger’s feasible travel constraints (e.g., when the passenger completes their workday).

    3.  **Reduced Call Wait Times**: Standards for telephone hold times to ensure access to booking services.

3.  **Operational Efficiency and Technology**: Standards that optimize resources, reduce costs, and improve data accuracy.

    1.  **Real-Time Data and Tracking**: Standards for AVL to provide real-time updates to dispatch and riders.

    2.  **Shared Ride Optimization**: Standards for scheduling software to maximize vehicle capacity and reduce "deadhead" (empty) time.

    3.  **Data Interoperability**: Standards for exchanging data between booking systems, vehicles, and third-party providers (e.g., taxis).

4.  **Safety and Security**

    1.  **Vehicle Operator Training and Compliance**: Standards for training personnel to handle vehicles and assist passengers with disabilities.

    2.  **Vehicle Maintenance**: Standards to ensure vehicles are safe, clean, and equipped with functioning lifts/ramps.

    3.  **Cybersecurity and data privacy**: Standards to ensure that data and systems are secure and protected.

5.  **Financial and Reporting Stability**

    1.  **Cost Management**: Standards for reporting, such as cost per trip and cost per mile, to ensure the sustainability of the service.

    2.  **Reporting Accuracy**: Uniform standards for recording trip data, cancellations, and no-shows.

<span id="section-3-4"></span>

### 3.4 Changes Considered but not Included

Although the list of needs is fairly comprehensive for the RSD domain, a few activities were considered and may appear in the needs list but were excluded from the RSD systems engineering scope. The needs considered but excluded are:

1.  **Payment**: Payment (e.g., fare, product and commercial/management services) was considered but deemed greater in scope than just RSD. Although payment is referenced in some of the needs, it will not be handled as part of these systems engineering documents.

2.  **Operations**: Though operational activities are initiated by dispatching, and some dispatching provides changes to operations (e.g., cancelled rides, inserting new rides), the details and use cases of operations extend beyond rider services. These services were considered but excluded from the RSD system included in this project.

<span id="section-3-5"></span>

### 3.5 Assumptions and Constraints

The following presents discussion of assumptions and constraints in developing the system change scenarios presented herein.

- **Assumptions:**

    - Currently, there are gaps in standards and specifications associated with demand-response transit RSD systems. Many of these systems do not utilize existing RSD standards and typically, their RSD systems are proprietary.

    - While there are several efforts to standardize RSD processes, they are being conducted by non-traditional standards development organizations such as MobilityData.

- **Constraints:**

    - Standardizing RSD functionality has not been a priority in the transit industry.

    - The non-traditional SDOs such as MobilityData are challenged by a lack of funding to lead RSD standards and specifications development.

    - In order for RSD system developers and vendors to prioritize using standards and specifications, procurement specifications must include requirements for RSD standards. Currently, these requirements may or may not be included in procurement specifications.

<span id="section-4"></span>

## 4 Concepts for the Proposed System

<span id="section-4-1"></span>

### 4.1 Background and Scope

This section provides a description of the proposed reservations, scheduling, and dispatching (RSD) System of Interest (SOI), with a focus on those critical functions, components, and interfaces within the RSD system. The Proposed SOI context diagram is shown in [Figure 2](#_Ref223355744). A description of the RSD Actors, Components and Subsystems (the boxes and ovals from the Context Diagram) are listed in [Table 7](#_Ref222832744) and their associated stakeholders in [Table 8](#_Ref223343019). [Table 9](#_Ref223356705) lists the Information Flow descriptions.

<span id="section-4-2"></span>

### 4.2 Description of the Proposed System

<figure>
<img src="media/image4.png" style="max-width:100%;height:auto;width:6.67939in" />
<figcaption><p><span id="_Ref218244831" class="anchor"></span>(Source: S. Misra, 2026)</p></figcaption>
</figure>

<span id="_Ref223355744" class="anchor"></span>**Figure 2. RSD Context Diagram**

<span id="_Ref222832744" class="anchor"></span>**Table 7. RSD Actors, Components, and Subsystems**

| Actor / Component / Subsystems Name | Description | Description Source |
|----|----|----|
| Agency Administration | Identifies a transit entity which is often synonymous with a transit agency. Note that in some cases, such as when a single agency operates multiple separate services, agencies and brands are distinct. This document uses the term "agency" in place of "brand". | 2.9 Agency |
| Booking | The process of making a reservation for space on a means of transport for the movement of people or goods. | 2.21 Booking |
| Brokerage | This is a service model where the transit agency contracts with one or more service providers to deliver portions of the dedicated service such as in specific geographic areas. Alternatively, it is a service model where the transit agency retains a third-party entity to be a “middleman” between one or more trip-sponsoring agencies and (commonly) a multi-carrier service delivery network. Typically, the broker enters into a main agreement with a transit agency but also enters into sponsorship agreements with other funding entities such as human service agencies that fund transportation for their clients. On the service delivery side, a broker contracts with and pays each service provider on behalf of the sponsors. One of the broker’s main functions is to organize the service delivery network. A broker can also perform other functions more typically associated with a transit agency transportation service. | Adapted from 2.24 Brokerage and 2.108 Partial (or Hybrid) Broker |
| Call Center | A center (centralized or distributed) used to handle calls from travelers or potential riders related to booking, payment, and service information. | Generated |
| Communications Broker | A service that manages (forwards and stores) message traffic between systems or subsystems for priority communications. Communications include between vehicles/vehicle operators and dispatch system, dispatch system and riders, agency and other service providers, agency and different provider vehicles, and other key stakeholders as needed. | Generated |
| Customer | A person who explores and needs to procure demand responsive travel services. | Generated |
| Customer Profile | A description of information about a customer. This information may include private information about them including name, demographic information, address, contact information, preferences, accommodations and other details as needed to provide transportation services. | Generated |
| Dispatching | This is the process of monitoring vehicle operations and transmitting voice/data instructions. This may involve making sure that the drivers are keeping up with their schedules, responding to no-shows, assisting drivers \[vehicle operators\] with incidents and emergencies, communicating late cancellations to the drivers, scheduling same day add-on trips to vehicle runs and communicating these add-on trips to the drivers, switching trips from one run to another in response to vehicles running late or to vehicles that have become disabled and communicating these changes to the drivers, assisting lost drivers and assisting with navigation, responding to the ETA calls from customers, and, where the system has MDT/AVL capabilities, ensuring that the proper pickup/ drop-off times are being entered into the system, and ensuring that the vehicle is in the right place. | RSD Glossary \[2.50 Dispatching\] |
| Vehicle Operator (for RSD) | A person who safely operates and navigates \[a transit vehicle\], collects fares, helps passengers (including those with disabilities), answers questions, performs vehicle inspections, maintains route schedules and trip logs, communicates with dispatchers and traffic controllers, and troubleshoots incidents and emergencies. | Glossary, 2.25. |
| Dynamic Optimization | Dynamic optimization, also called real-time continuous optimization, is a capability of a paratransit scheduling/dispatching system as well as of on-demand technologies currently being utilized for microtransit and alternative services. This capability is an automated function which is designed to run virtually continuously (or at configured intervals) throughout the service day. For paratransit systems, the process typically begins once the next-day scheduling has been completed. Dynamic optimization considers changes that have occurred (such as cancellations, late running vehicles, no-shows, etc.) since the last time the process was run, and then re-assigns trips among dedicated vehicles and non-dedicated vehicles if available, to fill in the new holes that have been created and to otherwise re-optimize the schedule in an objective fashion. In addition, these systems have configurable guards against modifying a rider’s pick-up time or interrupting what a driver \[vehicle operator\] is doing at the moment. | 2.58 Dynamic Optimization (also called Real-Time, Continuous Optimization) |
| Electronic Channel | A communication source that is implemented by computer such as a web site, mobile application, or integrated voice response system. The channel manages translating messages from and to different formats such as voice to text, text to voice, haptic signals and more. | Generated |
| Funding Source | The source of finance \[for a service\] | Generated |
| Information Channel | An information source \[where users can access information about services\]. | Generated |
| Mobility App | A software application that is typically available on a smart phone or mobility device. | Generated |
| Payment Service | A service or function that allows people to pay for work performed | Generated |
| Reservations | The process of receiving and booking requests, and the allotment in advance of seating accommodation for a passenger for immediate-response, same day, advance-reservation, and/or subscription (standing order) trips. In many systems, the staff that receive reservations also receive process cancellations, change-orders, and provide general information about the system and other customer service functions. | 2.123 Reservations |
| Real-time Service Management | Vehicle and operator revenue service that is dispatched, managed and monitored now. | Generated |
| Resource Management | Source of supply and support that is administered. \[This includes the asset information that is collected about the resource.\] | Generated |
| Scheduling | In a demand-responsive service, the process of determining the path and schedule of vehicles in the system so that they serve the trips that have been requested. Also, the process of assigning a booked trip request to a specific vehicle run and determining in the vehicle run the scheduled (as opposed to requested) pick-up time and drop-off times for the trip. | 2.133 Scheduling |
| Scheduling Batch | the most efficient (cost and convenience) based on all the reservations booked prior to the day of work. | Generated |
| Scheduling Optimization (same day) | The specific process to schedule the resources, pick up / drop off times/locations, and paths of travel to design the most efficient (cost and convenience) based on same day bookings. | Generated |
| Starter Operations | Processes that occur prior to dispatching work to the field including checking vehicle health, validating trip manifests, verifying operator availability and more. | Generated |
| Vehicle (for RSD) | A means of conveyance to transport people and goods. \[The vehicle includes vehicle characteristics to accommodate rider needs such as ramps, lifts, seat belts, luggage storage, bicycle racks and more.\] | Generated |

Each system component is associated with one or more stakeholders as described in Section [2.4](#current-system-stakeholders). These are listed in [Table 8](#_Ref223343019).

<span id="_Ref223343019" class="anchor"></span>**Table 8. System Component and Associated Stakeholders**

| Actor / Component | Stakeholder |
|----|----|
| Agency Administration | Agency |
| Booking | Customer, Caregivers and Family Members, Mobility Coordinator / Manager, Facilities (social service agencies) |
| Brokerage | Broker (including mobile network operator (MNO)) |
| Call Center | Customer Service Representative |
| Communications Broker | Communications and security staff, technology vendor, communications vendor |
| Customer | Rider, Rider Companion |
| Customer Profile | Technology Vendor / Developer, Customer, Caregivers and Family Members, Mobility Coordinator / Manager |
| Dispatching | Dispatcher (Dispatch controller) |
| Vehicle Operator (for RSD) | Vehicle Operator |
| Dynamic Optimization | Operations Manager (Dispatch controller) |
| Electronic Channel | Technology Vendor / Developer, MNO |
| Funding Source | Government and Regulatory Bodies |
| Information Channel | Technology Vendor / Developer |
| Mobility App | Agency, Broker, Technology Vendor / Developer, MNO |
| Payment Service | Agency, |
| Reservations | Reservationist, customer service agent |
| Real-time Service Management | Operations Manager (dispatcher) |
| Resource Management | Operations Manager (asset manager) |
| Scheduling (same day and batch) | Scheduler |
| Starter Operations | Maintenance Dispatcher, Operators Manager (dispatcher) |
| Vehicle (for RSD) | Vehicle Operator, Vehicle Owner |

The information flows identified in [Figure 2](#_Ref223355744) are described in [Table 9](#_Ref223356705).

<table style="width:97%;">
<caption><p><span id="_Ref223356705" class="anchor"></span>Table 9. Information Flows</p></caption>
<colgroup>
<col style="width: 7%" />
<col style="width: 17%" />
<col style="width: 53%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr>
<th><p>Info Flow #</p></th>
<th><p>Name</p></th>
<th><p>Description</p></th>
<th><p>Source</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>1</p></td>
<td><p>Customer Request</p></td>
<td><p>User input from a traveler to summon assistance, request travel information, make a reservation, or request any other traveler service.</p></td>
<td><p>ARC-IT 9.3 (traveler request)</p></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>Customer Information and Reporting</p></td>
<td><p>Multimodal (possibly non-roadway) transit provider services information and trip reservation confirmations.</p></td>
<td><p>ARC-IT 9.3 (service information request)</p></td>
</tr>
<tr>
<td><p>3</p></td>
<td><p>Booking Request</p></td>
<td><p>Request for paratransit support.</p></td>
<td><p>ARC-IT 9.3 (demand responsive transit service)</p></td>
</tr>
<tr>
<td><p>4</p></td>
<td><p>Booking Status</p></td>
<td><p>The situation at a particular time during the booking process. A booking state may include, but is not limited to, one of the following:</p>
<p>Started: User requested the usage or reservation of an asset(s) or a seat(s).</p>
<p>Pending: The requested seat(s) or asset(s) is/are temporary reserved for the user. Reservation is pending for payment.</p>
<p>Released: If a User decides to go for other options than the one(s) narrowed down, the PENDING state can be cancelled by the Provider. Then the booking state is changed to RELEASED.</p>
<p>Confirmed: Reservation has been paid and the seat(s) or vehicle(s) has/have been granted for the user</p>
<p>Cancelled: The reservations have been cancelled by one of the parties involved</p>
<p>Changed: If a reservation needs to be changed after it has been CONFIRMED by the User or TO (e.g., a different asset has been assigned, different starting time), the Provider will indicate it to the other party and the booking state will change to CHANGED.</p>
<p>Finished: Reservation period has ended and the utilization of the asset or seat is no longer valid.</p></td>
<td><p>RSD Glossary 2.22 Booking State</p></td>
</tr>
<tr>
<td><p>5</p></td>
<td><p>Trips, Manifests, Driver Communications</p></td>
<td><p>2.157 Trip</p>
<p>A trip reflects the completed transport of a passenger from origin to destination and is synonymous with a “passenger trip.” A round trip therefore consists of 2 trips. The total trips figure usually includes trips taken by customers, PCAs and companions, whereas customer or registrant trips include just trips taken by program registered (or eligible) customers.</p>
<p>2.53 Driver Manifest, Trip Manifest, Or Trip Sheet</p>
<p>A printed or electronic driver/trip manifest/sheet includes the list of trips or stops in the proper sequence for a specific vehicle run, along with needed information about the customers to be transported (name, mobility device used, disability, etc.). The manifests also provide spaces or capabilities for the driver to document actual service data that pertain to each trip and stop (that is not captured automatically) and run-level summary information.</p></td>
<td><p>RSD Glossary 2.157 Trip</p>
<p>2.53 Driver Manifest, Trip Manifest, Or Trip Sheet</p></td>
</tr>
<tr>
<td><p>6</p></td>
<td><p>Location, Trip Status, Operational Events</p></td>
<td><p>Location: Dynamic transit schedule adherence and transit vehicle location information.</p>
<p>2.162 Trip Status</p>
<p>Refers to the current state or progress of a scheduled trip within a transportation or dispatching system.</p>
<p>It indicates where the trip is in its lifecycle, helping agencies, drivers, and passengers understand whether the trip is upcoming, in progress, delayed, canceled, or completed.</p>
<p>Examples:</p>
<ul>
<li><p>Scheduled – The trip is planned and confirmed, but has not yet started.</p></li>
<li><p>Assigned – A vehicle/driver has been allocated to the trip.</p></li>
<li><p>In Progress / En Route – The vehicle is actively traveling to pick up or drop off passengers.</p></li>
<li><p>Arrived / Boarding – The vehicle has reached the pickup location and is waiting or boarding passengers.</p></li>
<li><p>Completed – The trip has finished, and all planned drop-offs are done.</p></li>
<li><p>No-Show – The passenger did not appear at the scheduled time and location.</p></li>
<li><p>Canceled – The trip was canceled by the agency, passenger, or due to operational issues.</p></li>
<li><p>Delayed – The trip is running behind schedule due to traffic, mechanical issues, or other disruptions.</p></li>
<li><p>Operational Events: Visual or audio information (e.g., routes, messages, guidance, emergency information) that is provided to the traveler.</p></li>
</ul></td>
<td><p>Location: ARC-IT 9.3 [transit schedule adherence information]</p>
<p> </p>
<p>RSD Glossary [2.162 Trip Status]</p>
<p>Operational Events: ARC-IT 9.3 [traveler interface updates]</p></td>
</tr>
<tr>
<td><p>7</p></td>
<td><p>Trip Assignments</p></td>
<td><p>Route assignment information for transit vehicle operator.</p>
<p>Alternatively: Current and projected transit schedule information used to initialize the transit vehicle with a vehicle assignment, monitor schedule performance, and develop corrective actions on-board.</p></td>
<td><p>ARC-IT 9.3 [route assignment or transit schedule information]</p></td>
</tr>
<tr>
<td><p>8</p></td>
<td><p>Trip Status</p></td>
<td><p>2.162 Trip Status</p>
<p>Refers to the current state or progress of a scheduled trip within a transportation or dispatching system.</p>
<p>It indicates where the trip is in its lifecycle, helping agencies, drivers, and passengers understand whether the trip is upcoming, in progress, delayed, canceled, or completed.</p>
<p>Examples:</p>
<ul>
<li><p>Scheduled – The trip is planned and confirmed, but has not yet started.</p></li>
<li><p>Assigned – A vehicle/driver has been allocated to the trip.</p></li>
<li><p>In Progress / En Route – The vehicle is actively traveling to pick up or drop off passengers.</p></li>
<li><p>Arrived / Boarding – The vehicle has reached the pickup location and is waiting or boarding passengers.</p></li>
<li><p>Completed – The trip has finished, and all planned drop-offs are done.</p></li>
<li><p>No-Show – The passenger did not appear at the scheduled time and location.</p></li>
<li><p>Canceled – The trip was canceled by the agency, passenger, or due to operational issues.</p></li>
<li><p>Delayed – The trip is running behind schedule due to traffic, mechanical issues, or other disruptions.</p></li>
</ul></td>
<td><p>RSD Glossary 2.162 Trip Status</p></td>
</tr>
<tr>
<td><p>9</p></td>
<td><p>Trip Status Update (ETA, Vehicle Location and other customer info (push and pull))</p></td>
<td><p>Dynamic transit schedule adherence and transit vehicle location information.</p>
<p> </p>
<p>Note: see Location in flow 6</p></td>
<td><p>ARC-IT 9.3 [transit schedule adherence information]</p></td>
</tr>
<tr>
<td><p>10</p></td>
<td><p>Vehicle Operator and Vehicle Availability (Resource Availability)</p></td>
<td><p>2.124 Resource Availability</p>
<p>The ability of an asset to perform a required function under given conditions at a given instant in time, or over a given time interval, assuming that the required external resources are provided.</p></td>
<td><p>RSD Glossary 2.124 Resource Availability</p></td>
</tr>
<tr>
<td><p>11</p></td>
<td><p>Accessibility Features</p></td>
<td><p>2.3 Accessibility Features</p>
<p>Elements of a structure or system that would enable people with different abilities to use the service or structure. Accessible features may include required equipment (ramps, lifts, stop announcement systems, video displays, audio equipment, securement systems, etc.). The regulations require transit agency (or vendor) employees to be properly trained in how to use them and for these systems to be operable.</p></td>
<td><p>RSD Glossary 2.3 Accessibility Features</p></td>
</tr>
<tr>
<td><p>12</p></td>
<td><p>Eligibility Management Workflow</p></td>
<td><p>2.60 Eligibility</p>
<p>With respect to ADA complementary paratransit, the U.S. DOT regulations limit eligibility to individuals who are unable to use fixed route services due to a disability. Eligibility for paratransit is to be based on an individual’s functional ability, specifically whether they are able to use the fixed route system independently. The regulations define three categories of eligibility: a person with a disability who cannot navigate the transit system without assistance, a person with a disability who requires an accessible vehicle when one is not available on fixed route, and a person with a disability who is unable to reach the transit stop, The regulatory requirements and nuances related to ADA complementary paratransit eligibility and the eligibility determination process are found in 49 CFR Part 37, Sections 37.123 and 37.125</p></td>
<td><p>RSD Glossary 2.3 Accessibility Features</p></td>
</tr>
<tr>
<td><p>13</p></td>
<td><p>Billing and reimbursements</p></td>
<td><p>Information exchange on services rendered, invoicing and remittance between Funding Source and Agency Administration (organization who delivered services).</p></td>
<td><p>generated</p></td>
</tr>
<tr>
<td><p>14</p></td>
<td><p>Reporting</p></td>
<td><p>Information exchange on services rendered and requested between scheduling (including as reported by dispatching) and Agency Administration.</p></td>
<td><p>generated</p></td>
</tr>
</tbody>
</table>

<span id="section-4-3"></span>

### 4.3 Support Environment

The support environment for the RSD is composed of the systems and services reflected as supplementary functions or components in the context diagram (shown in Figure 2). Details of the components and functions that are **not** included in the proposed system include the following:

- **Agency Administration**: The institutional, business processes and policies, and technologies that support the agency except those included in the proposed system.

- **Call Center:** The services, people and technology associated with the call center support the RSD functions.

- **Vehicle Operator (for RSD):** Licensures and personal information.

- **Dynamic Optimization:** Algorithms and processes deployed by the systems.

- **Electronic Channel:** The technology that implements the electronic channels. The information flow is included in the proposed system.

- **Funding Source:** Sources that provide payment and financial functions and services for riders and customers.

- **Information Channel:** The technology that implements the information channels. The information flow is included in the proposed system.

- **Mobility App:** The technology that implements the mobility apps. The information flow and functions are included in the proposed system.

- **Payment Service:** Payment functions and services that support payment for services.

- **Real-time Service Management:** The technology that implements the real-time service management. The information flow is included in the proposed system.

- **Resource Management:** The technology that implements resource management and most of the asset information contained in the vehicle and operator management systems. The information flow is included in the proposed system; the processes to manage vehicle assets and operator resource management are peripheral to the support environment.

- **Vehicle (for RSD):** The assets and management of vehicles are part of the support environment.

<span id="section-4-4"></span>

### 4.4 Modes of Operations for Proposed System

The modes of operations are described in [Table 10](#_Ref222732038).

<table style="width:97%;">
<caption><p><span id="_Ref222732038" class="anchor"></span>Table 10. Modes of Operations</p></caption>
<colgroup>
<col style="width: 32%" />
<col style="width: 65%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p>Mode</p></th>
<th style="text-align: center;"><p>Definition</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Normal (operational)</p></td>
<td><p>All interfaces and subsystems are operating normally.</p></td>
</tr>
<tr>
<td><p>Degraded when Client Profiles in the Reservations is not working</p></td>
<td><p>This mode may occur due to several circumstances that range in severity. Regardless, the Customer will need to input their saved information from scratch (e.g., contact information, favorite places, favorite trips, preferences, etc.) The various priorities are listed below.</p>
<ul>
<li><p>Critical: cyberattack will require implementing a cybersecurity plan.</p></li>
<li><p>Medium: Due to communications or interface issue</p></li>
</ul></td>
</tr>
<tr>
<td><p>Degraded when Reservations functions cannot be accessed</p></td>
<td><p>This mode may occur when the Reservations system cannot be accessed through any of the Information Channels including the Call Center or Electronic Channels. This mode may be precipitated when one or more components of Reservations is not operating including cyber attacks. This function is of high priority and may need to be addressed by non-electronic and automated methods.</p></td>
</tr>
<tr>
<td><p>Degraded when Scheduling is not operating consistently</p></td>
<td><p>This mode occurs when the Scheduling functions are down or not working properly. Each booking option may revert to manual recording and the optimization of the schedule will need to be manually processed and formatted; exchange of information with Dispatching may require communications via email to operate properly.</p></td>
</tr>
<tr>
<td><p>Degraded when Dispatching is not operating consistently</p></td>
<td><p>This mode occurs when the Dispatching functions are down or not working properly. Manual processes may be required to provide manifests and daily work schedules to vehicle operators such as hard copies of schedule. A backup process may be implemented (e.g., via email) to send the manifest electronically to vehicles in service. In addition, there may be a backup system to track vehicles and communicate vehicle locations and estimated time of arrival to Customers.</p></td>
</tr>
<tr>
<td><p>Degraded when Resource Management is off-line</p></td>
<td><p>This mode occurs when communications between Resources and Scheduling or Resources and Dispatching cannot communicate about available resources. This exchange is of high priority but can be backfilled by manual exchanges (via radio, email or telephone) with Resource Management staff.</p></td>
</tr>
<tr>
<td><p>Degraded when communications is disrupted between vehicles and dispatching</p></td>
<td><p>This mode occurs when communications between vehicles and dispatching is disrupted and dispatching staff cannot exchange information with vehicle operators. This exchange is of high priority and usually mitigated by backup or duplicate communications systems such as cell phone or radio.</p></td>
</tr>
<tr>
<td><p>Failure</p></td>
<td><p>Failure mode operates as a mission critical impact. Information provision, communications and services between systems will be manually implemented. If no backup or redundant service if available, the operations will be suspended temporarily.</p></td>
</tr>
</tbody>
</table>

<span id="section-4-5"></span>

### 4.5 Operational Policies and Constraints

The following operational policies and constraints may apply:

- Public agencies may implement operational policies, rules, or regulations that take precedence over the use of this standard. No governmental operational policies, rules or regulations shall be violated when applying this proposed Reservations, Scheduling and Dispatching (RSD) standard. Regulatory and legal constraints must include ADA Compliance labor rules, driver standards from FTA/FMCSA, FTA vehicle standards, Title VI, and billing constraints from funding sources (when services beyond ADA paratransit are used). Such constraints may drive how trips are booked, schedules are developed, and driver/vehicle assignments are made.

- Each operating agency may have service quality standards that the RSD standard has to fulfill.

- Each operating agency may have operational and financial constraints that restrict the use of this standard. Operational constraints may include the availability of specialized vehicles, trained drivers, data sharing capabilities or accessibility capabilities (e.g., TDD, Braille).

- While developers are aware of the need for guidance that is feasible and implementable, certain technologies may not be available given resource constraints.

<span id="section-4-5-1"></span>

#### 4.5.1 Security Policies and Constraints

The following operational policies and constraints may apply:

- **Data Scope:** Protect customer data (identity, location, trip, payment) across its lifecycle from app input to brokerage and vehicle systems.

- **Encryption:** Encrypt data in transit and at rest.

- **Access Control:** Limit access to authorized flows and minimum necessary information; enforce least-privilege (the minimum access required)

- **Integrity and Audit:** Ensure data integrity and maintain audit logs for accountability.

- **Privacy Compliance:** Apply consent mechanisms and privacy governance for lawful collection, processing, and retention.

- **Segmentation and Monitoring:** Use system segmentation and monitoring to prevent over-sharing and insider misuse.

<span id="section-5"></span>

## 5 Operational Scenarios

<span id="section-5-1"></span>

### 5.1 Actors of the Proposed System

The actors of the proposed system are inclusive of the specific systems and components identified in [Table 7](#_Ref222832744). These terms are used to specify actors in the use cases (see Sections 5.3 through 5.5). Note that actors are referenced using capitalized labels (e.g., Electronic Channel, Dispatching).

<span id="section-5-1-1"></span>

#### 5.1.1 Actors

Actors are presented as the components of the proposed system context diagram. The actors that are primary or secondary actors include:

- Customer

- Information Channels

    - Call Center

    - Electronic Channels

- Reservations

    - Reservations

    - Customer Profile

- Scheduling

    - Scheduling Optimization (same day)

    - Batch Optimization

    - Brokerage

- Resource Management

    - Vehicle Operators

    - Vehicles

- Dispatching

    - Starter Operations

    - Real-time Service Management

    - Communication Broker

    - Dynamic Optimization

- Vehicles in Service

- Agency Administration

Actor functions and subfunctions are described in [Table 11](#_Ref222294312).

<span id="section-5-1-2"></span>

#### 5.1.2 Actor and System Functions

[Table 11](#_Ref222294312) provides a more detailed set of subfunctions for each actor or component. Each actor includes a set of functions, subsystems, or technological platforms. The actors include descriptions that list the high level functional descriptions performed by the actor. This is included to ensure that the scope of the actor is understood.

<table style="width:97%;">
<caption><p><span id="_Ref222294312" class="anchor"></span>Table 11. Actor Functions</p></caption>
<colgroup>
<col style="width: 18%" />
<col style="width: 21%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p>Actor</p></th>
<th style="text-align: center;"><p>Functions / Subsystems</p></th>
<th style="text-align: center;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Customer</p></td>
<td><p>Rider</p></td>
<td><ul>
<li><p>Registers for demand responsive transit (DRT) service.</p></li>
<li><p>Manages reservations (including cancellations).</p></li>
<li><p>Takes trips using DRT service based on their reservations.</p></li>
<li><p>Uses appropriate Information Channel for their preferences and accessibility needs.</p></li>
<li><p>Receive updates / notification on their trips</p></li>
</ul></td>
</tr>
<tr>
<td><p>Information Channels</p></td>
<td><p>Call Center</p>
<p>Electronic Channels</p></td>
<td><ul>
<li><p>Relays communications between customer and Reservations through multiple communications channels.</p></li>
<li><p>Manages information media between Customer and Reservations based on Customer access needs.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Call Center</p></td>
<td><p>Call Agents</p>
<p>IVR</p></td>
<td><ul>
<li><p>Provides telephone medium for Customer to manage their reservations including agent or interactive voice response (IVR).</p></li>
<li><p>Provides TTY-type (teletypewriter) capability for Customer to manage their reservation.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Electronic Channels</p></td>
<td><p>Mobile device</p>
<p>Web</p>
<p>IVR</p></td>
<td><ul>
<li><p>Provides automated media such as web or mobile device for Customer to manage and view their reservations. This includes methods that support people with auditory and visual disabilities.</p></li>
<li><p>Provides automated means for Customer to receive updates on their reservations and trip status.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Reservations</p></td>
<td><p>Reservations System</p></td>
<td><ul>
<li><p>Manages and stores Customer Profile (so that customer does not need to update their preferences and capabilities for each booking request).</p></li>
<li><p>Completes and forwards booking request from Customer to agency Scheduling system.</p></li>
<li><p>Stores information about Customer reservations and trip history.</p></li>
<li><p>Exchanges information on bookings between Customer (via Information Channels) and Scheduling.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Scheduling System</p></td>
<td><p>Batch Optimization</p>
<p>Scheduling Optimization (same day)</p></td>
<td><ul>
<li><p>Identifies availability of service resources (vehicle types / characteristics) to meet reservation needs.</p></li>
<li><p>Optimizes schedules to meet reservations needs.</p></li>
<li><p>Documents trip plans (stop sequence for rider pickup and dropoff and rider information for manifest) for each vehicle.</p></li>
</ul>
<p>Batch Optimization:</p>
<ul>
<li><p>Generates trip plans at a certain time prior to the operating day</p></li>
<li><p>Sends trip plans to Dispatching for validation and distribution to vehicles/operators</p></li>
</ul>
<p>Scheduling Optimization (same day):</p>
<ul>
<li><p>Groups and inserts reservations into trip plans based on same day receipt and cancellations</p></li>
<li><p>Sends trip plans to Dispatching for validation and distribution to vehicles/operators as the trip plans are filled.</p></li>
<li></li>
</ul></td>
</tr>
<tr>
<td><p>Brokerage</p></td>
<td><p>3<sup>rd</sup> Party Broker</p></td>
<td><ul>
<li><p>Acts as intermediary between transit agency (provider) and customer (rider).</p></li>
<li><p>Manages discovery by customer of service information of one or more transit agencies (service operators).</p></li>
<li><p>Manages forwarding of customer reservation requests to service provider (e.g., transit agency, social service agency) that can meet customer travel needs.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Resource Management</p></td>
<td><p>Vehicle Asset Management and Operator Availability Lists</p></td>
<td><ul>
<li><p>Master resource that stores vehicle asset information including accessibility features such as lifts, ramps, special seats (child), number of seats, etc.</p></li>
<li><p>Resource on periodic bidding, selection and assignment process (a.k.a. bid pick) of drivers operating demand-responsive transit (DRT) vehicles. The resource may also contain information about the driver, their training, certifications, and other private information.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Dispatching</p></td>
<td><p>Starter Operations</p>
<p>Real time Service Management</p></td>
<td><p>Starter Operations</p>
<ul>
<li><p>Validates Manifests (trip plans per vehicle / driver) determined by Scheduling. Validates against known work zones, street closures, driver / vehicle availability on day of service, etc.</p>
<ul>
<li><p>Sends update to Resource Management if vehicle becomes unavailable.</p></li>
<li><p>Requests information from Resource Management if there is an inconsistency (e.g., vehicle is out of service or a driver is unavailable).</p></li>
</ul></li>
<li><p>Performs vehicle assignments.</p></li>
</ul>
<p>Real time Service Management</p>
<ul>
<li><p>Manages fleet including monitoring their locations and operational events.</p></li>
<li><p>Manages rider events during operations such as no-shows.</p></li>
</ul>
<p>Note: Level of automation will drive which of these functions are in scheduling, dispatching, or some other component (based on service and system configuration).</p></td>
</tr>
<tr>
<td><p>Communications Broker (Dispatching)</p></td>
<td><p>Communications Broker (Dispatching)</p></td>
<td><ul>
<li><p>Automatically receives messages, transforms them and directs them to recipient including between vehicles and real time service management, dynamic optimization, and riders (via electronic channels as appropriate).</p></li>
<li><p>Stores messages as they are received and transmitted</p></li>
<li><p>Automatically sends alerts to riders about the status of their vehicle based on current location of vehicle and events that might impact their vehicle.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Dynamic Optimization (Dispatching)</p></td>
<td><p>Real-Time, Continuous Optimization (RSD Glossary)</p></td>
<td><ul>
<li><p>Monitors changes that occur in revenue service (such as cancellations, late running vehicles, no-shows, etc.) since the last time the process was run</p></li>
<li><p>Re-assigns trips for dedicated vehicles and non-dedicated vehicles if available, to fill in holes that have been created using tools to re-optimize the schedule in an objective fashion while guarding against modifying a rider’s pick-up time or interrupting what an operator is currently doing.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Vehicles in Service</p></td>
<td><p>Mobility Data Terminal and Radio (mobile device)</p></td>
<td><ul>
<li><p>Receives Manifest from Service Management prior to revenue service.</p></li>
<li><p>Receives updates from Dispatching for changes to Manifest.</p></li>
<li><p>Broadcasts current location and operational events to Dispatching.</p></li>
<li><p>Communications between Driver and Dispatching as necessary.</p></li>
</ul></td>
</tr>
<tr>
<td><p>Agency Administration</p></td>
<td></td>
<td><ul>
<li><p>Manages reporting and invoicing.</p></li>
</ul></td>
</tr>
</tbody>
</table>

<span id="section-5-2"></span>

### 5.2 Use Case Methodology

<span id="section-5-2-1"></span>

#### 5.2.1 Use Case Template

A use case identifies the interactions—such as data flow and functions—among users (actors) and a system to enable the user to achieve a goal. The purpose of the use cases in the context of this project is to identify specific areas where standardization may have an impact on the capabilities and means of interaction among the different actors, such as customers and demand-responsive systems.

To address the RSD system where additional effort is warranted, use cases were developed for specific scenarios in each of the components and functions from the Context Diagram ([Figure 2](#_Ref223355744)) where the development of a standard may benefit travelers.

A use case template was defined to guide the development of the use cases in this document. The purpose of the use case template was two-fold:

- Present a consistent format to help understanding and use of the operational scenario

- Ensure the use case is complete

The use case template used, and their definitions, are presented in Section 5.2.2.

<span id="section-5-2-2"></span>

#### 5.2.2 Use Case Definitions

<table style="width:97%;">
<caption><p><span id="_Toc227132613" class="anchor"></span>Table 12. Use Case Template: Definitions</p></caption>
<colgroup>
<col style="width: 28%" />
<col style="width: 68%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case “Number”: “Title”</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Item</p></td>
<td style="text-align: left;"><p><strong>Description</strong></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p><em>The goal or purpose of this use case.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p><em>A summary of the use case, defining the problem the system (or standard) aims to solve and proposed benefits.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ol type="1">
<li><p><em>An enumeration of the actors (as described in 5.1) that participate and interact with other actors.</em></p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><ol start="2" type="1">
<li><p><em>An enumeration of support actors (as described in Section 5.1).</em></p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p><em>A figure or depiction of the actors and flows/transactions between the actors.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p><em>What must be true or happen before and after the use case runs.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><ol start="3" type="1">
<li><p><em>An event or state that initiates the use case.</em></p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p><em>A condition that occurs following the events/activities related to the use case.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><ol start="4" type="1">
<li><p><em>Any assumptions or constraints associated with the use case.</em></p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p><em>Any privacy or cybersecurity provision that is assumed by the user as part of the use case.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p><em>Accommodations or challenges faced by all types of riders and users of the system including people using assistive devices such as wheelchairs, people with disabilities, older adults or persons with children.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p><em>Provision for information flows including data input, processed, generated, and output as part of this use case. The requirements may be at the data element level.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p><em>Any issues, challenges, or anomalies associated with the use case.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p><em>Related user needs from Section <a href="#stakeholder-needs-breakdown">3.2.1</a> that cover this use case.</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><p><em>An enumeration of the references that informed the development of this use case. The full reference for the source documents are listed in Appendix</em></p></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132614" class="anchor"></span>Table 13. Use Case Template: Main, Alternate, and Exception Flows</p></caption>
<colgroup>
<col style="width: 11%" />
<col style="width: 7%" />
<col style="width: 51%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: left;"><p>Use Case “Number”: “Title”</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><p>Item</p></td>
<td style="text-align: center;"><p><strong>Step</strong></p></td>
<td style="text-align: center;"><p><strong>Description</strong></p></td>
<td style="text-align: center;"><p><strong>Related Standard</strong></p></td>
</tr>
<tr>
<td rowspan="5" style="text-align: left;"><p>Main Flow</p></td>
<td style="text-align: left;"><p>1</p></td>
<td style="text-align: left;"><p><em>The sequence of events or interactions that the actors perform to complete a process or transaction in pursuit of the goal.</em></p></td>
<td style="text-align: center;"><p><em>Includes reference to standard if applicable</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>2</p></td>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>3</p></td>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>4</p></td>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>5</p></td>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;"><p>Alternate</p>
<p>Flows</p></td>
<td style="text-align: left;"><p>3a</p></td>
<td style="text-align: left;"><p><em>Variations on the main theme above in pursuit of the goal. For example, alternative flow for step 3</em></p></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>3b</p></td>
<td style="text-align: left;"><p><em>Variations on the main theme above in the pursuit of goal. For example, a second variation on step 3</em></p></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>Exception Flows</p></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><p><em>Exceptions are what happens when things go wrong at the system level.</em></p></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><p>Extensions</p></td>
<td style="text-align: left;"><p><em>&lt;None&gt;</em></p></td>
<td style="text-align: center;"></td>
</tr>
</tbody>
</table>

<span id="section-5-3"></span>

### 5.3 Customer Perspective

This section presents the customer’s perspective for planning a trip using a mobility application. The use cases in this section will present actions and multiple flows on who, what, and how to create a profile, book trips, cancel trips and monitor their trips. The main flow will note steps taken by a customer using a mobility app to navigate around the mobility application. The alternate flow will focus on, but not limited to, steps taken by the customer’s companion, when the customer does not have the capability of using the application to plan their own trip.

The areas that are not specifically covered in these use cases from the customer’s perspective include eligibility determination/process, payment, payment reconciliation, and financial management functions.

<span id="section-5-3-1"></span>

#### 5.3.1 Registration – Use Case 1

<table style="width:97%;">
<caption><p><span id="_Toc227132615" class="anchor"></span>Table 14. Use Case 1 On-line Sign-up / Registration</p></caption>
<colgroup>
<col style="width: 26%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 1: On-line Sign-up / Registration</p></th>
</tr>
<tr>
<th style="text-align: left;"><p>Item</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p>The goal of this use case is to illustrate the process for the Customer to access transit-based transportation services using smart devices.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p>This use case consists of the registration process for discovering, planning, and signing up for mobility services. The main flow focuses on the methods used to get the customer information into the mobility application to create a profile. However, the alternate flows focus on how the customer can register for a profile in person as well as setting up a profile including additional information for paratransit mobility option. The exception flow looks into how the customer can use a phone to contact the call center to create a profile.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ul>
<li><p>Customer</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><ul>
<li><p>Agency Administration</p></li>
<li><p>Electronic Channels</p></li>
<li><p>Call Center</p>
<ul>
<li><p>Customer Service Representative</p></li>
</ul></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p>See <a href="#_Ref227100727">Figure 3</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p>Customer has a computer or mobile device that is capable of loading the Mobility App. Customer has access to the phone to call the call center.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><p>Customer logs into the Mobility App to create a Customer Profile.</p>
<p>Customer calls the call center for assistance in creating a Customer Profile</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p>Once the Customer has successfully created a Customer Profile and the information is reviewed and verified, the Customer will receive an email or text notifying the Customer that they can now make a reservation for a trip using transit-based transportation services.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><p>The use case considers the Customer’s transportation options based upon the Customer’s Profile which will include but not limited to the following:</p>
<ul>
<li><p>Persons with disabilities</p></li>
<li><p>Seniors</p></li>
<li><p>Low-income customers</p></li>
<li><p>Veterans</p></li>
<li><p>Curbside management in terms of the designated zones where customers can wait for service</p></li>
<li><p>Preferred type of service-pickup/drop off</p></li>
<li><p>Service Animal required</p></li>
<li><p>Personal Care Attendant (PCA) required</p></li>
<li><p>Mobility Aid(s) required</p></li>
<li><p>Customer has access to a smart or mobile device / phone to set up a Customer Profile</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p>Customer data should be inputted into an app by encrypting it in transit and at rest, restricting access via least-privilege and enforcement controls, ensuring integrity and auditability, and applying privacy and data minimization measures to safeguard confidentiality, integrity, and privacy.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p>The Customer may face challenges associated with specific types of riders and users of the system including:</p>
<ul>
<li><p>Customers using assistive devices such as wheelchairs</p></li>
<li><p>Customers with disabilities</p></li>
<li><p>Older adults or persons traveling with children or PCAs</p></li>
<li><p>The Customer is technology-challenged or may not have access to technology.</p></li>
<li><p>Call centers and IVR will have TTY-type communications capability to communicate with the hearing impaired</p></li>
<li><p>System is capable in communicating in multiple languages</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p>The Customer Profile includes:</p>
<ul>
<li><p>Personal identification such as legal name, birthdate, and address, contact details (email/phone), and payment information</p></li>
<li><p>Designated favorite travel locations</p></li>
<li><p>Designated favorite trips</p></li>
<li><p>Mobility aid usage for Customers that may need to go through an Eligibility Determination Process for Paratransit based trips</p></li>
<li><p>Eligibility (conditional, unconditional, temporary)</p></li>
<li><p>Emergency Contact</p></li>
<li><p>Disability conditions</p></li>
<li><p>Disability type (short term, permanent);</p></li>
<li><p>If short term disability, then</p>
<ul>
<li><p>Recovery time</p></li>
<li><p>Is it recurring?</p></li>
</ul></li>
</ul>
<ul>
<li><p>Checklist of mobility aids used</p></li>
<li><p>Need of a personal care attendant?</p></li>
<li><p>Specific questions on accessibility/functional disability such as:</p>
<ul>
<li><p>Can take the stairs?</p></li>
<li><p>Can walk in adverse weather (snow/ice)?</p></li>
<li><p>Can walk more than a specific (e.g., one block) distance?</p></li>
<li><p>Can transfer across vehicles/routes)?</p></li>
<li><p>Can wait at a stop?</p></li>
<li><p>Can follow driver instructions /passenger information?</p></li>
</ul></li>
<li><p>Contact information of the personal physician/medical professional</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p>The electronic channel is down, causing the smart device to not be able to connect to the website to register a new profile</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p>Need 01 – Reservations; Need 5a Accessible Design</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><ul>
<li><p>[Transit Benefit Program]</p></li>
<li><p>[OneBusAway]</p></li>
<li><p>[Access-A-Ride]</p></li>
<li><p>[MTM Link]</p></li>
<li><p>[Uber Account]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132616" class="anchor"></span>Table 15. Use Case 1 Signup/Registration using smart devices</p></caption>
<colgroup>
<col style="width: 13%" />
<col style="width: 9%" />
<col style="width: 48%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: left;"><p>Use Case 1: Signup/Registration using smart devices</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="5" style="text-align: left;"><p>Main Flow</p></td>
<td style="text-align: left;"><p>1</p></td>
<td style="text-align: left;"><p>The Customer logs into the transit site and clicks on registration. The site will collect the information in a secure environment.</p></td>
<td style="text-align: left;"><p>SSL/ITLS Encryption</p>
<p>PCI DSS Compliance</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>2</p></td>
<td style="text-align: left;"><p>The Customer fills in the registration form on the page. For Customers requesting Paratransit services, the Agency Administration will provide the eligibility application to a potential Customer who requests specialized transportation service if they are not already eligible for these services.</p></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>3</p></td>
<td style="text-align: left;"><p>The Customer will scan in documents for proof of information entered.</p></td>
<td style="text-align: left;"><p>300 DPI (dots per inch) in black and white or grayscale, saved as PDF or PDF/A for archiving.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>4</p></td>
<td style="text-align: left;"><p>The Agency Administration which is responsible for approving new customers will review and verify the information. For Customers requesting Paratransit services the Agency Administration will conduct an additional interview with the Customer to assess his eligibility for specialized transportation services. Based on the interview the information will be reviewed and verified.</p></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>5</p></td>
<td style="text-align: left;"><p>The Agency Administration will send a confirmation email or text to the Customer.</p></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td rowspan="3" style="text-align: left;"><p>Alternate</p>
<p>Flows</p></td>
<td style="text-align: left;"><p>2a</p></td>
<td style="text-align: left;"><p>The Customer will have access to a local office to walk in and get assistance from the Customer Service Representative in using the Mobility App with the required backup.</p></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>3a</p></td>
<td style="text-align: left;"><p>The Customer will mail the documents for proof of information to a given address.</p></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>3b</p></td>
<td style="text-align: left;"><p>The Customer will come into an office with the documents for proof of information. The customer may receive a ride from the transit agency.</p></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>Exception Flows</p></td>
<td style="text-align: left;"><p>5a</p></td>
<td style="text-align: left;"><p>If the information could not be verified, the Customer will be notified of the issue by email or text and to repeat step 2. For Customers requesting Paratransit services the Agency Administration will conduct an interview with the Customer to assess his eligibility for specialized transportation services. Based on the interview the information will be reviewed and verified.</p></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>Extensions</p></td>
<td style="text-align: left;"><p><em>&lt;None&gt;</em></p></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image6.svg" style="max-width:100%;height:auto;width:6.5in" />
<figcaption><p><span id="_Ref227100727" class="anchor"></span>Figure 3. Use Case 1: Signup/Registration using various Information Channels</p></figcaption>
</figure>

<span id="section-5-3-2"></span>

#### 5.3.2 Reservations / Bookings – Use Case 2

<table style="width:97%;">
<caption><p><span id="_Toc227132617" class="anchor"></span>Table 16. Use Case 2 Reservations / Bookings</p></caption>
<colgroup>
<col style="width: 23%" />
<col style="width: 73%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 2: UC 2 Reservations / Bookings</p></th>
</tr>
<tr>
<th style="text-align: left;"><p>UC 2</p></th>
<th style="text-align: left;"><p>UC 2 Reservations / Bookings</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p>The goal of this use case is to illustrate how Mobility reservations/scheduling from the Customer’s perspective are used across various sectors to provide efficient, reliable, and accessible transportation options for diverse user needs</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p>This use case consists of the process for a customer to book a request using a mobility app. The alternate flow will document the steps taken by the customer’s companion to book a request for a customer not able to book a trip on their own. The exception flow will show the steps the customer can take to book a trip without the use of a smart device</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ul>
<li><p>Customer</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><ul>
<li><p>Customer’s Companion</p></li>
<li><p>Agency Administration</p></li>
<li><p>Call taker/Reservationist</p></li>
<li></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p>See <a href="#_Ref227100747">Figure 4</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p>The Customer has a Customer Profile which has been verified and approved. The Customer will have unfettered access to the electronic channel to book a trip.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><p>The Customer makes a booking request for a trip.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p>The Customer receives a confirmed booking with a set pickup window (often a 30-minute window), a notification of vehicle availability, and in many cases, a requirement for the passenger to provide a return trip request at the time of booking, real-time tracking of the trip, potential updates for vehicle capacity, or notifications of delays, with predictions.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><p>Known, time-varying OD (origin-destination) passenger demand, fixed vehicle capacities, and established stop locations. Key constraints include vehicle availability, fixed operating routes, consistent travel times between points, and the necessity to manage headways to prevent bus bunching.</p>
<p>The Mobility App will use an open standard designed to facilitate seamless, interoperable digital communication between transport operators (e.g., bikes, buses, trains). The providers, supporting booking, ticketing, and trip planning in one place use a standardized data format for DRT, such as paratransit and microtransit.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p>Booking requests must be protected through layered controls including encryption in transit and at rest, strict access enforcement and least privilege, integrity monitoring and audit logging, and applicable privacy safeguards to ensure the confidentiality, integrity, availability, and lawful processing of rider data.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p>The Customer may face challenges associated with all types of riders and users of the system including:</p>
<ul>
<li><p>Customers using assistive devices such as wheelchairs.</p></li>
<li><p>Customers with disabilities.</p></li>
<li><p>Older adults or persons traveling with children or companions.</p></li>
<li><p>The Customer is technology challenged or may not have easy access to devices.</p></li>
<li><p>Call centers and IVR will have TTY-type communications capability to communicate with the hearing impaired.</p></li>
<li><p>System is capable in communicating in multiple languages.</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p>Scheduling a trip on public transit requires detailed information to ensure timely pickup and meeting rider accessibility preferences:</p>
<ul>
<li><p>Trip Details (Pickup/Drop-off)</p></li>
<li><p>Available routes and times</p></li>
<li><p>A confirmation email or text with link to ticket</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p>Scheduling a public transit trip can be challenging due to unreliable, outdated, or inaccurate information. Key issues include inaccurate ETAs, poor real-time notifications, and limited, inflexible schedules that cause missed connections. Other common problems involve poor walking directions, incorrect station details, and technical issues with mobility apps.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p>Need 01 – Reservations; Need 5a Accessible Design</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><ul>
<li><p>[MTM Link]</p></li>
<li><p>[Ecolane]</p></li>
<li><p>[Fort Erie Case Study]</p></li>
<li><p>[Metro Presentation]</p></li>
<li><p>[TDS]</p></li>
<li><p>[TOMP]</p></li>
<li><p>[TripSpark]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132618" class="anchor"></span>Table 17. Use Case 2 Creating a Reservation / Booking</p></caption>
<colgroup>
<col style="width: 14%" />
<col style="width: 10%" />
<col style="width: 48%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: center;"><p>Use Case 2: Creating a Reservation / Booking</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="4" style="text-align: center;"><p>Main Flows</p></td>
<td><p>1</p></td>
<td><p>The Customer opens a Mobility App on their smart device.</p></td>
<td></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>The Customer enters the Trip Details.</p></td>
<td><p>TOMP-API User Story 1.1.</p>
<p>TDS – Telegram 1A</p></td>
</tr>
<tr>
<td><p>3</p></td>
<td><p>The Customer reviews the available type of vehicle, routes, schedules and costs.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6</p>
<p>TDS – Telegram 1B</p></td>
</tr>
<tr>
<td><p>4</p></td>
<td><p>The Customer books or selects ticket: For fixed-route, the Customer purchases their fare (single trip, day pass) in the app. For on-demand or micro transit, the Customer enters their pick/drop-off points to request a ride.</p></td>
<td><p>TOMP-API User Story 1.6</p>
<p>TDS – Telegram 1B</p>
<p>TDS – Telegram 2A</p></td>
</tr>
<tr>
<td style="text-align: center;"></td>
<td><p>5</p></td>
<td><p>The Customer receives a confirmation email or text with link to ticket.</p></td>
<td><p>TDS-Telegram 2B</p></td>
</tr>
<tr>
<td rowspan="5" style="text-align: center;"><p>Alternate</p>
<p>Flows</p></td>
<td><p>1a</p></td>
<td><p>The Customer’s companion opens a Mobility App on their smart device.</p></td>
<td></td>
</tr>
<tr>
<td><p>2a</p></td>
<td><p>The Customer’s companion enters the Trip Details.</p></td>
<td><p>TOMP-API User Story 1.1.</p>
<p>TDS – Telegram 1A</p></td>
</tr>
<tr>
<td><p>3a</p></td>
<td><p>The Customer’s companion reviews the available types of vehicles, routes, schedules and costs.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6</p></td>
</tr>
<tr>
<td><p>4a</p></td>
<td><p>The Customer’s companion books or selects ticket: For fixed-route, the Customer purchases their fare (single trip, day pass) in the app. For on-demand or micro transit, the Customer enters their pick/drop-off points to request a ride.</p></td>
<td><p>TOMP-API User Story 1.6</p>
<p>TDS – Telegram 1B</p>
<p>TDS – Telegram 2A</p></td>
</tr>
<tr>
<td><p>5a</p></td>
<td><p>The Customer’s companion receives a confirmation email or text with link to ticket</p></td>
<td><p>TDS-Telegram 2B</p>
<p>TDS-Telegram 2B</p></td>
</tr>
<tr>
<td rowspan="8" style="text-align: center;"><p>Exception Flows</p></td>
<td><p>2a</p></td>
<td><p>The Customer calls the call center to speak with a Call taker/Reservationist for Trip details (origin, destination, time, constraints).</p></td>
<td><p>TOMP-API User Story 1.1., 1.6</p></td>
</tr>
<tr>
<td><p>2b</p></td>
<td><p>The Customer dials the number for the Interactive Voice Response (IVR) to provide Trip Details (origin, destination, time, constraints).</p></td>
<td></td>
</tr>
<tr>
<td><p>3a</p></td>
<td><p>The Customer speaks with the Call taker/Reservationist to review the type of vehicle, available routes, schedules and costs.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6,2.4</p></td>
</tr>
<tr>
<td><p>3b</p></td>
<td><p>The Customer reviews details using the IVR system.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6, 2.4</p></td>
</tr>
<tr>
<td><p>4a</p></td>
<td><p>The Call taker/Reservationist will assist the Customer to book a trip/return trip and select a ticket.</p></td>
<td><p>TOMP-API User Story 1.6</p>
<p>TDS – Telegram 1B</p>
<p>TDS – Telegram 2A</p></td>
</tr>
<tr>
<td><p>4b</p></td>
<td><p>The Customer will book a trip /return trip using the IVR system.</p></td>
<td><p>TDS – Telegram 1B</p>
<p>TOMP-API User Story 1.6</p></td>
</tr>
<tr>
<td><p>5a</p></td>
<td><p>The customer service representative will send the Customer or their Rider Companion a confirmation and directions on how to board.</p></td>
<td><p>TDS-Telegram 2B</p></td>
</tr>
<tr>
<td><p>5b</p></td>
<td><p>The IVR system will confirm the trip and give directions on how to board.</p></td>
<td><p>TDS-Telegram 2B</p></td>
</tr>
<tr>
<td style="text-align: center;"><p>Extensions</p></td>
<td><p>&lt;None&gt;</p></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image7.png" style="max-width:100%;height:auto;width:6.5in" />
<figcaption><p><span id="_Ref227100747" class="anchor"></span>Figure 4. Use Case 2: Reservations Processes</p></figcaption>
</figure>

<span id="section-5-3-3"></span>

#### 5.3.3 Cancel Reservation – Use Case 3

<table style="width:97%;">
<caption><p><span id="_Toc227132619" class="anchor"></span>Table 18. Use Case 3 Cancel a Reservation / Booking</p></caption>
<colgroup>
<col style="width: 27%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 3: Cancel a Reservation / Booking</p></th>
</tr>
<tr>
<th style="text-align: left;"><p>Item</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p>The goal of this use case is to illustrate how to cancel a booked trip from the Customer’s perspective.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p>This use case consists of the process for a customer canceling a trip using a mobility app. The alternate flow will document the steps taken by the customer’s companion to cancel a trip for a customer not able to cancel a trip on their own. The exception flow will show the steps the customer can take to cancel a trip without the use of a smart device.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ul>
<li><p>Customer</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><ul>
<li><p>Transit Operator</p></li>
<li><p>Call taker/Reservationist</p></li>
<li><p>Customer Companion</p></li>
<li><p>Call taker/Reservationist</p></li>
<li><p>IVR system</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p>See <a href="#_Ref227100756">Figure 5</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p>Preconditions for canceling a booked trip without penalty generally require notifying the provider at least 1–2 hours before the scheduled pickup to avoid penalties. For paratransit, failure to do so results in a late cancellation or "no-show", while for train/bus travel, a 24-hour window from booking is often required for full refunds. The Customer will have unfettered access to the electronic channel</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><p>The customer makes a cancellation request for a booked trip.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p>Post-conditions for canceling a booked transit trip typically involve a refund of the fare (full or partial) to the original payment method.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><p>Canceling a booked transit trip, particularly in paratransit, requires cancellation at a predetermined period of time before the pickup window to avoid penalty, with "late cancellations" often treated as no-shows. Constraints include strict time-based penalties, potential service suspension for frequent violations, and requirements to cancel before the driver arrives.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p>Customer data should be protected against unauthorized modification or destruction of data, including ensuring non-repudiation and authenticity of data as part of the use case.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p>The Customer may face challenges associated with all types of riders and users of the system including:</p>
<ul>
<li><p>Customers using assistive devices such as wheelchairs</p></li>
<li><p>Customers with disabilities</p></li>
<li><p>Older adults or persons traveling with children or companions</p></li>
<li><p>The Customer is technology challenged or may not have easy access to devices</p></li>
<li><p>Call centers and IVR will have TTY-type communications capability to communicate with the hearing impaired</p></li>
<li><p>System is capable in communicating in multiple languages</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p>To cancel a transit trip using a Mobility App, the Customer needs their account ID, specific trip details (date, pick-up/destination address), and to act before the deadline (prior to the pick-up window). The cancellation is typically managed within a Mobility App.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p>Issues encountered when using a smart device to cancel transit trips typically involve technical glitches, such as mismatched ID data between static and real-time schedules, or app-specific errors like being logged into too many devices. Other issues include poor connectivity impacting location accuracy, and, in some cases, failure to cancel due to improper input of trip details like the start date.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p>Need 01a and Need 01j; Need 5a Accessible Design</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><ul>
<li><p>[Mobility All Access]</p></li>
<li><p>[MetroAccess Customer Guide]</p></li>
<li><p>[Nassau Inter-County Express</p></li>
<li><p>[Metro Trips]</p></li>
<li><p>[TripSpark]</p></li>
<li><p>[IVR Solutions]</p></li>
<li><p>[Transit Apps]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132620" class="anchor"></span>Table 19. Use Case 3 Main, Alternate, and Exception Flows</p></caption>
<colgroup>
<col style="width: 13%" />
<col style="width: 9%" />
<col style="width: 48%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: center;"><p>Use Case 3: Cancel a Reservation / Booking (Pre-conditions)</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="6" style="text-align: center;"><p>Main Flow</p></td>
<td><p>1</p></td>
<td><p>The Customer opens the Mobility App.</p></td>
<td></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>The Customer reviews all of their planned Trips.</p></td>
<td></td>
</tr>
<tr>
<td><p>3</p></td>
<td><p>The Customer selects the booked trip.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6</p></td>
</tr>
<tr>
<td><p>4</p></td>
<td><p>The Customer selects the "Cancel Trip" option.</p></td>
<td></td>
</tr>
<tr>
<td><p>5</p></td>
<td><p>A confirmation message requesting to delete the trip appears. (If the cancellation request is entered past the no penalty deadline, the message will notify the Customer about the penalty) The Customer then has the option to cancel the trip.</p></td>
<td></td>
</tr>
<tr>
<td><p>6</p></td>
<td><p>The Customer receives a confirmation that the booked trip has been cancelled in either an email or text.</p></td>
<td><p>TDS-Telegram 2B</p></td>
</tr>
<tr>
<td rowspan="6" style="text-align: center;"><p>Alternate Flows</p></td>
<td><p>1a</p></td>
<td><p>The Customer’s companion opens the Mobility App.</p></td>
<td></td>
</tr>
<tr>
<td><p>2a</p></td>
<td><p>The Customer’s companion reviews all of the customer’s booked Trips.</p></td>
<td></td>
</tr>
<tr>
<td><p>3a</p></td>
<td><p>The Customer’s companion selects the booked trip.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6</p></td>
</tr>
<tr>
<td><p>4a</p></td>
<td><p>The Customer’s companions selects the "Cancel Trip" option.</p></td>
<td></td>
</tr>
<tr>
<td><p>5a</p></td>
<td><p>A confirmation message requesting to delete the booked trip appears. (If the cancellation request is entered past the no penalty deadline, the message will notify the Customer’s companion about the penalty) The Customer’s companion then has the option to cancel the trip.</p></td>
<td></td>
</tr>
<tr>
<td><p>6a</p></td>
<td><p>The Customer’s companion receives a confirmation that the booked trip is cancelled in either an email or text.</p></td>
<td><p>TDS – Telegram 2B</p></td>
</tr>
<tr>
<td rowspan="10" style="text-align: center;"><p>Exception Flows</p></td>
<td><p>1a</p></td>
<td><p>The Customer calls the customer service representative number to cancel the booked trip.</p></td>
<td></td>
</tr>
<tr>
<td><p>1b</p></td>
<td><p>The Customer dials the number for the Interactive Voice Response (IVR).</p></td>
<td></td>
</tr>
<tr>
<td><p>2a</p></td>
<td><p>The Customer reviews the booked Trip Details with the Call taker/Reservationist.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6</p></td>
</tr>
<tr>
<td><p>2b</p></td>
<td><p>The Customer listens to the Trip Detail given by the IVR system.</p></td>
<td></td>
</tr>
<tr>
<td><p>3a</p></td>
<td><p>The Customer selects the trip with the assistance of the Call taker.</p></td>
<td></td>
</tr>
<tr>
<td><p>3b</p></td>
<td><p>The Customer selects the booked trip to cancel using the IVR.</p></td>
<td></td>
</tr>
<tr>
<td><p>4a</p></td>
<td><p>The Call taker will assist the Customer to cancel the booked trip.</p></td>
<td><p>TOMP-API User Stories 1.1, 1.2, 1.6</p></td>
</tr>
<tr>
<td><p>4b</p></td>
<td><p>The Customer will cancel the booked trip using the IVR.</p></td>
<td><p>TDS – Telegram 1B</p>
<p>TOMP-API User Stories 1.1, 1.2, 1.6</p></td>
</tr>
<tr>
<td><p>6a</p></td>
<td><p>The Customer receives a confirmation that the booked trip was cancelled by the customer service representative.</p></td>
<td><p>TDS-Telegram 2B</p></td>
</tr>
<tr>
<td><p>6b</p></td>
<td><p>The Customer receives a confirmation that the booked trip was cancelled by the IVR system.</p></td>
<td><p>TDS-Telegram 2B</p></td>
</tr>
<tr>
<td style="text-align: center;"><p>Extensions</p></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image8.png" style="max-width:100%;height:auto;width:6.5in" />
<figcaption><p><span id="_Ref227100756" class="anchor"></span>Figure 5. Use Case 3: Cancel a Reservation / Booking</p></figcaption>
</figure>

<span id="section-5-3-4"></span>

#### 5.3.4 Trip Execution – Use Case 4

<table style="width:97%;">
<caption><p><span id="_Toc227132621" class="anchor"></span>Table 20. Use Case 4 Trip Execution</p></caption>
<colgroup>
<col style="width: 27%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 4: Execution</p></th>
</tr>
<tr>
<th style="text-align: left;"><p>Item</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p>The goal of executing a trip in transit is to achieve a seamless, reliable, and convenient travel experience that maximizes time efficiency and minimizes stress.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p>The use case for execution is from the Rider's perspective and will focus on the seamless delivery of the service, and the process after completion using a mobility app. The alternate flow will focus on the rider’s companion using their mobility application to receive a seamless delivery of service for the rider and themselves. The exception flow will focus on the rider’s ability to confirm a trip and monitor the arrival of their mode of transportation without using a smart device.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ul>
<li><p>Rider</p></li>
<li><p>Transit Operator</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><ul>
<li><p>Rider’s Companion</p></li>
<li><p>Call taker/Reservationist</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p>See <a href="#_Ref227100915">Figure 6</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p>The Rider will have valid, up-to-date travel documents for the trip, securing payment methods, and confirming that the itinerary aligns with personal schedules and health requirements. The Rider will have unfettered access to the electronic channel.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><p>The Rider confirms that the mode of transportation is on its way.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p>The Rider receives immediate confirmation, real-time tracking capabilities, precise pickup/delivery windows, and established electronic channels for adjustments or delays.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><p>Assumptions include a seamless, reliable experience with guaranteed space, punctuality, and set pricing, while constraints include fixed schedules, capacity limitations, and potential delays. Key expectations are that the reserved, paid service will be honored, allowing efficient, comfortable, and timely travel without unexpected changes to the journey’s route or cost. Constraints will include long polling interval of Real-time information collected by CAD/AVL systems. makes it difficult to:</p>
<ul>
<li><p>Generate accurate vehicle arrival predictions</p></li>
<li><p>Provide timely departure information</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p>Customer data including identity, location, trip history, and payment information generated, transmitted, processed, or stored throughout the transportation lifecycle (from mobile application scheduling and payment to vehicle dispatch and trip completion) should be protected using end-to-end encryption, strong authentication and authorization controls, least-privilege access enforcement, continuous monitoring, and data minimization practices to ensure confidentiality, integrity, availability, and privacy by design.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p>The Rider may face challenges associated with all types of riders and users of the system including:</p>
<ul>
<li><p>Riders using assistive devices such as wheelchairs.</p></li>
<li><p>Riders with disabilities.</p></li>
<li><p>Older adults or persons traveling with children or companions.</p></li>
<li><p>The Rider is technology challenged or may not have easy access to devices.</p></li>
<li><p>Call centers and IVR will have TTY-type communications to communicate with the hearing impaired.</p></li>
<li><p>System is capable in communicating in multiple languages.</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p>Executing a reserved trip in transit requires real-time, accurate information on booking, scheduling, and service changes to ensure a smooth, on-time experience. Key requirements for riders include digital access to tickets, specific, confirmed travel dates and times, vehicle location tracking, and, for special services, defined pickup windows.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p>Key issues for riders during a trip in transit include broken promises regarding assigned seats or amenities, poor communication during delays, and rigid scheduling that ignores actual arrival/departure needs. Riders frequently face anxiety over reliability, lack of real-time updates, and safety concerns, especially when service disruptions occur.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p>Need 1a – Multiple Booking Access Methods; Need 2f – Customer Reservation Communication; Need 3d – Advanced Customer Status Communications; Need 5a Accessible Design; Need 5b Preparedness and Response;</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><ul>
<li><p>[Via]</p></li>
<li><p>[APIs and Platforms]</p></li>
</ul>
<ul>
<li><p>[OneBusAway]</p></li>
<li><p>[TransLoc]</p></li>
<li><p>[DTTP]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132622" class="anchor"></span>Table 21. Use Case 4 Trip Execution</p></caption>
<colgroup>
<col style="width: 13%" />
<col style="width: 9%" />
<col style="width: 48%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: center;"><p>Use Case 4: Execution</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="6" style="text-align: center;"><p>Main Flow</p></td>
<td><p>1</p></td>
<td><p>The Rider will confirm the booking, check real-time arrival info via the Mobility App and ensure that the Customer is at the correct stop in advance of the pickup window.</p></td>
<td><p>TDS – Telegram 2B</p></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>The Rider will prepare payment, such as a digital ticket, smart card, or exact cash.</p></td>
<td></td>
</tr>
<tr>
<td><p>3</p></td>
<td><p>The Rider will board the vehicle and may validate payment to the vehicle operator.</p></td>
<td></td>
</tr>
<tr>
<td><p>4</p></td>
<td><p>During the Trip the Rider will monitor the route, especially for transfers, and be prepared to signal the driver for their stop.</p></td>
<td></td>
</tr>
<tr>
<td><p>5</p></td>
<td><p>Documentation: The Rider will keep the receipts of tickets for expense reporting if necessary.</p></td>
<td></td>
</tr>
<tr>
<td><p>6</p></td>
<td><p>The Rider will give a rating and leave feedback and report a problem with the trip.</p></td>
<td><p>TOMP-API User Story 1.5</p>
<p>TOMP-API 1.6</p></td>
</tr>
<tr>
<td rowspan="6" style="text-align: center;"><p>Alternate Flows</p></td>
<td><p>1a</p></td>
<td><p>The Rider’s companion will confirm the booking, check real-time arrival info by calling the Call Center and speaking to a Reservationist or IVR system, to ensure the Customer is at the correct stop in advance of the pickup window.</p></td>
<td><p>TDS – Telegram 2B</p></td>
</tr>
<tr>
<td><p>2a</p></td>
<td><p>The Rider’s companion will prepare payment, such as a digital ticket, smart card, or exact cash.</p></td>
<td></td>
</tr>
<tr>
<td><p>3a</p></td>
<td><p>The Rider’s companion will board the vehicle and may validate payment to the vehicle operator</p></td>
<td></td>
</tr>
<tr>
<td><p>4a</p></td>
<td><p>During the Trip the Rider’s companion will monitor the route, especially for transfers, and be prepared to signal the driver for their stop.</p></td>
<td></td>
</tr>
<tr>
<td><p>5a</p></td>
<td><p>The Rider’s companion will keep receipts of tickets for expense reporting if necessary.</p></td>
<td></td>
</tr>
<tr>
<td><p>6a</p></td>
<td><p>The Rider’s companion will give a rating and leave feedback and report a problem with the trip.</p></td>
<td><p>TOMP-API User Story 1.5</p>
<p>TOMP-API User Story 1.6</p></td>
</tr>
<tr>
<td style="text-align: center;"><p>Exception Flows</p></td>
<td><p>1a</p></td>
<td><p>The Rider’s will confirm the booking, check real-time arrival info by calling the Call Center and speaking to a Reservationist or IVR system, to ensure the rider is at the correct stop in advance of the pickup window.</p></td>
<td><p>TDS – Telegram 2B</p></td>
</tr>
<tr>
<td style="text-align: center;"><p>Extensions</p></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<img src="media/image10.svg" style="max-width:100%;height:auto;width:6.5in" />

<span id="_Ref227100915" class="anchor"></span>**Figure 6. Use Case 4: Trip Execution**

<span id="section-5-4"></span>

### 5.4 Agency (Business) Perspective

This section presents the business perspective from the agency's point of view. The use cases in this section present actions and flows on who, what, when, how and how often agencies support the provision of service information for users / customers to discover and book rides that serve the customer’s needs. During booking, the agency will schedule and optimize the vehicle and driver manifests to optimize the use of their resources to serve their customers. These resources are then managed and dispatched throughout the agency’s region to provide the scheduled services.

Operations are not specifically covered in the use cases; operations include the provision of real-time information to customers en-route to their destinations, management and dynamic scheduling for on-demand travel, rerouting due to obstacles in the roadway, vehicle replacement, and other communications with drivers or passengers during service. In addition, these use cases exclude payment, payment reconciliation, or financial management functions, call center or complaint communications with customers.

<span id="section-5-4-1"></span>

#### 5.4.1 Reservations and Scheduling – Use Case 5

<table style="width:97%;">
<caption><p><span id="_Toc227132623" class="anchor"></span>Table 22. Use Case 5 Definition</p></caption>
<colgroup>
<col style="width: 28%" />
<col style="width: 68%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 5: Reservations and Scheduling</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Item</p></td>
<td><p><strong>Description</strong></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td><p>Manage information needed to provide information to customer and retrieve information needed to optimize on-demand scheduling of resources that meet customer demand.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td><p>This use case describes retrieval of information needed to provide the customer with demand-responsive service options and collect information needed to generate optimized schedules for agency resources.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td><ol start="5" type="1">
<li><p>Scheduling system.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td><ol start="6" type="1">
<li><p>Customer-facing services via third party applications, information channels, Resource Management, and Reservations.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td><p>See <a href="#_Ref222227726">Figure 7</a> for sequential flow and <a href="#_Ref222227740">Figure 8</a> for bundled scheduling.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td><p>After user authentication in the Reservations module, Reservations receives and manages a booking request (3) to scheduling (TOMP-Nr 3.6).</p>
<p>Scheduling requests and stores the most up-to-date information on available resources (Drivers and Vehicles) (flow 11) from the Resource Management.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td><ol start="7" type="1">
<li><p>Reservations component sends booking request for specific service (service provider).</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td><p>Scheduling accepts or rejects booking request.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td><ol start="8" type="1">
<li><p>Reservations system is not part of the agency services. It is independent from Scheduling/Dispatching systems. The Reservation system has secure access to the agency’s Scheduling interface to respond to booking requests.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td><p>Customer data including identity, location, trip history, and payment information generated, transmitted, processed, or stored throughout the transportation lifecycle (from mobile application scheduling and payment to vehicle dispatch and trip completion) should be protected using end-to-end encryption, strong authentication and authorization controls, least-privilege access enforcement, continuous monitoring, and data minimization practices to ensure confidentiality, integrity, availability, and privacy by design.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td><p>Not applicable.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td><p>Booking request (flow 3) includes: customer identifier, ride request (date, time, origin, destination, number of riders, and if needed round trip ride information – date, time, destination, # of riders), customer preferences (e.g., ramp/lift, secure tie-down, signage/annunciator, luggage space).</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td><p>None.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td><p>Need 02: Scheduling, Need 04: Security and Privacy; Need 5a Accessible Design</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td><ul>
<li><p>[TOMP]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132624" class="anchor"></span>Table 23. Use Case 5 Main, Alternate, and Exception Flows</p></caption>
<colgroup>
<col style="width: 11%" />
<col style="width: 13%" />
<col style="width: 47%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: left;"><p>Use Case 5: Reservations and Scheduling</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="6" style="text-align: center;"><p>Main Flow</p></td>
<td style="text-align: left;"><p>1</p></td>
<td><p>Scheduling reviews booking request, verifies completeness, logs and sends confirmation of receipt.</p></td>
<td><p>TOMP: Nr. 3.7</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>2</p></td>
<td><p>Scheduling reviews request details and matches to:</p>
<ul>
<li><p>Customer id is registered for service</p></li>
<li><p>Origin / destination are within coverage</p></li>
<li><p>Active services during depart time (and arrival time)</p></li>
<li><p>Available driver and vehicle (already on schedule).</p>
<ul>
<li><p>Vehicle with accessible accoutrements is available for trip (including all requested seats)</p></li>
<li><p>Driver with proper licensure is available to drive trip</p></li>
</ul></li>
<li><p>If the customer requested round trip, then the Scheduling system will match return trip information (from Step ii to iv) to confirm availability</p></li>
<li><p>If the customer requested a recurring trip, then the Scheduling system will match the trip information and store the reservation for future dates.</p></li>
</ul></td>
<td><p>TDS – Telegram 1A</p>
<p>TOMP: Nr. 3.1, 3.2, 3.3, 3.4,</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>3</p></td>
<td><p>If request matches available resources, then send Booking status (flow 4) is pending requiring confirmation from customer.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>4</p></td>
<td><p>Scheduling sends Booking Status (flow 4) to Reservations system for customer to respond to accept or reject.</p></td>
<td><p>TDS – Telegram 1B</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>5</p></td>
<td><p>When Scheduling receives response from Reservations that the booking was confirmed, it changes status to confirmed, and confirms the schedule in Scheduling.</p></td>
<td><p>TDS - Telegram 2A</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>6</p></td>
<td><p>Scheduling sends Reservations confirmation that trip is scheduled with all the trip information</p></td>
<td><p>TDS - Telegram 2B</p></td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;"><p>Alternate</p>
<p>Flows</p></td>
<td style="text-align: left;"><p>3a</p></td>
<td><p>If request for does not match available resources (for any of the segments requested – one leg only or both legs) then send Booking status (flow 4) with the reason that the request was rejected.</p></td>
<td><p>TDS – Telegram 1B</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>3b</p></td>
<td><p>If at one of the two legs in a round trip request does not match (either there are back), then the Booking Status (flow 4) will identify the leg that did not match and request a new Booking Request (flow 3).</p></td>
<td><p>TDS – Telegram 1B</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>5a</p></td>
<td><p>If Scheduling receives response from Reservations that the booking was rejected, it erases the temporary booking from the trip information (vehicle / driver).</p></td>
<td></td>
</tr>
<tr>
<td rowspan="2" style="text-align: center;"><p>Exception Flows</p></td>
<td style="text-align: left;"><p>Batch Scheduling</p></td>
<td><p><em>For systems that optimize the reservations for the next day (e.g., reservations received prior to 8pm the day before), the customer confirmation will be sent to</em> Reservations <em>following</em> Scheduling / Optimization<em>.</em></p></td>
<td><p>TDS - Telegram 2B</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Booking Cancellation</p></td>
<td><p><em>If a Booking Request (</em>flow <em>3) cancels a service, prior to starting service (dispatching services), then</em> Scheduling <em>will remove the booking from the schedule. If the scheduled trips have been transferred to</em> Dispatching<em>, a message will be sent to</em> Dispatching <em>to cancel the trip (and round trip).</em></p></td>
<td><p>TOMP: Nr. 3.8</p></td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><p>Extensions</p></td>
<td><p><em>&lt;None&gt;</em></p></td>
<td></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image11.png" style="max-width:100%;height:auto" />
<figcaption><p><span id="_Ref222227726" class="anchor"></span>Figure 7. Use Case 5: Individual Booking Scheduling</p></figcaption>
</figure>

<figure>
<img src="media/image12.png" style="max-width:100%;height:auto" />
<figcaption><p><span id="_Ref222227740" class="anchor"></span>Figure 8. Use Case 5: Batch Scheduling</p></figcaption>
</figure>

<span id="section-5-4-2"></span>

#### 5.4.2 Scheduling and Dispatching – Use Case 6

<table style="width:97%;">
<caption><p><span id="_Toc227132625" class="anchor"></span>Table 24. Use Case 6 Definition</p></caption>
<colgroup>
<col style="width: 28%" />
<col style="width: 68%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 6: Scheduling and Dispatching</p></th>
</tr>
<tr>
<th style="text-align: left;"><p>Item</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td><p>Provide optimized planned schedules for demand-responsive transit that can be actuated by dispatching to start and manage the service.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td><p>This use case describes the processes associated with scheduling resources, transmitting the resources to dispatching, and allocating the resources to transit services.</p>
<ul>
<li><p>Case 1: Scheduling submits optimized schedule prior to Dispatching.</p></li>
<li><p>Case 2: Scheduling receives a cancellation to an optimized schedule and sends an exception to Dispatching (to forward to the vehicle/driver).</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td><ol start="9" type="1">
<li><p>Scheduling, Dispatching.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td><ol start="10" type="1">
<li><p>Resource Management.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td><p>See <a href="#_Ref222228086">Figure 9</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td><p>Reservations were verified by Scheduling and confirmed by Customer.</p>
<p>Available resources are identified for reserved trips.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td><ol start="11" type="1">
<li><p>Preparing to create active schedules (manifests) for trip planning (e.g., drivers/vehicles).</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td><p>Trips (vehicles and drivers) are assigned and start their service plan for the day.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td><ol start="12" type="1">
<li><p>Note this use case occurs prior to starting daily service. Secure connection between Scheduling and Dispatch.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td><p>Booking requests should be protected through layered controls including encryption in transit and at rest, strict access enforcement and least privilege, integrity monitoring and audit logging, and applicable privacy safeguards to ensure the confidentiality, integrity, availability, and lawful processing of rider data.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td><p>Not applicable.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td><p>Trip Assignment at a minimum, will include each reservation including contact information for the rider(s) in order of pickup and dropoff locations. Maps with information on construction and safe, accessible stop locations for pickup and dropoff.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td><p>N/A</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td><p>Need 03: Dispatching; Need 04: Security and Privacy; Need 05a Accessible Design</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td><ul>
<li><p>[TDS]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132626" class="anchor"></span>Table 25. Use Case 6 Main, Alternate, and Exception Flows</p></caption>
<colgroup>
<col style="width: 11%" />
<col style="width: 7%" />
<col style="width: 51%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: left;"><p>Use Case 6: Scheduling and Dispatching</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3" style="text-align: left;"><p>Main Flow (case 1)</p></td>
<td style="text-align: left;"><p>1</p></td>
<td><p>At the conclusion of the schedule optimization process, a Trip Assignment (flow 7) for each vehicle/driver will be generated and sent to Dispatching.</p></td>
<td><p>TDS – Telegram 2BB</p>
<p>TDS – Telegram 3A</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>2</p></td>
<td><p>Dispatching will confirm that all trip assignments can be distributed as received.</p></td>
<td><p>TDS – Telegram 3B</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>3</p></td>
<td><p>Dispatch will distribute the trip assignment (flow 5) to each applicable driver/vehicle pair. This will include uploading the trip assignment to the driver’s mobile data terminal (MDT).</p></td>
<td><p>TDS – Telegram 3A</p></td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;"><p>Alternate Flows (case 1)</p></td>
<td style="text-align: left;"><p>2a-1</p></td>
<td><p>If a trip assignment must be changed due to a vehicle or driver change, change of pickup / dropoff location, or must be canceled due to unexpected circumstances (e.g., weather conditions) then Dispatching will issue a Trip Status (flow 8) message that identifies the dispatched, changed or cancelled trip assignment.</p></td>
<td><p>TDS – Telegram 3B</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>2a-2</p></td>
<td><p>Dispatching will issue a Trip Update Status (flow 9) to the Information Channel that best suits the customer (see contact information) with changed or cancelled service.</p></td>
<td></td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;"><p>Alternate Flow (case 2)</p></td>
<td style="text-align: left;"><p>4</p></td>
<td><p>When Dispatching receives an updated Trip Assignment (flow 7) from Scheduling after the Trip Assignment has been sent to the vehicles (but before starting its service, then Dispatching will send an updated Trip Assignment/Manifest to the driver with a message summarizing the change(s).</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>5</p></td>
<td><p>Driver will review the messages and confirm receipt of the updated change.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>Exception Flows</p></td>
<td style="text-align: left;"></td>
<td><p><em>&lt;None&gt;</em></p></td>
<td></td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><p>Extensions</p></td>
<td style="text-align: left;"><p><em>&lt;None&gt;</em></p></td>
<td></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image13.png" style="max-width:100%;height:auto" />
<figcaption><p><span id="_Ref222228086" class="anchor"></span>Figure 9. Use Case 6: Scheduling and Dispatching Flows</p></figcaption>
</figure>

<span id="section-5-4-3"></span>

#### 5.4.3 Dispatching and Service Management – Use Case 7

<table style="width:97%;">
<caption><p><span id="_Toc227132627" class="anchor"></span>Table 26. Use Case 7 Definition</p></caption>
<colgroup>
<col style="width: 28%" />
<col style="width: 68%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 7: Dispatching and Service Management</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Item</p></td>
<td style="text-align: left;"><p><strong>Description</strong></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p>Generating and transmitting tactical service plans to resources delivering the service.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p>This case describes the processes associated with delivering transit services as the demand-responsive activities are initiated. This includes transacting information through channels with the customer, driver, and other stakeholders that require information.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ol start="13" type="1">
<li><p>Dispatching.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><ol start="14" type="1">
<li><p>Electronic Channels, Vehicle in service, Scheduling, Agency Administration.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p>See <a href="#_Ref222232684">Figure 10</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p>Initial Trip Assignments (manifests) provided and verified by Dispatching are disseminated to the appropriate vehicle/driver MDT (vehicle in service).</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><ol start="15" type="1">
<li><p>Revenue service starts.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p>Vehicles in service have the most up to date trip assignments and riders are sent trip update status. Riders have been picked up and dropped off at their designated locations.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><ol start="16" type="1">
<li><p>Secure communications channels are established between system and external components. Incident management practices are not included in this use case. Delays due to traffic, weather, or events that can be measured are included in this use case.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p>Scheduling and dispatch should be protected through layered controls that ensure confidentiality, integrity, availability, and accountability, including strict access control and least privilege to limit who can create or modify rides, encrypted communications to protect scheduling and dispatch data in transit, integrity monitoring to prevent unauthorized alteration of scheduling systems or records, comprehensive audit logging to provide traceability of ride actions, and contingency and resilience measures.</p>
<p>Note: The System Requirements will describe the “encrypted communications” level of encryption with respect to data in-transit (data, secure tunnel, carrier methods, or other) and data at-rest. Of particular concern is privacy considerations for volunteer drivers and the manifest data that stays on their app (phone). By design, most commercial Mobile Data Terminals support "store and forward" so data in transit and data at rest scope will overlap.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p>N/A</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p>Trip Assignments/Manifests</p>
<p>Trip Status Updates</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p><em>&lt;none&gt;</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p>Need 03: Dispatching; Need 04: Security and Privacy; Need 05 General</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><ul>
<li><p>[TDS]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132628" class="anchor"></span>Table 27. Use Case 7 Main, Alternate, and Exception Flows</p></caption>
<colgroup>
<col style="width: 11%" />
<col style="width: 7%" />
<col style="width: 51%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: left;"><p>Use Case 7: Dispatching and Service Management</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="4" style="text-align: left;"><p>Main Flow</p></td>
<td><p>1</p></td>
<td><p>When service starts and drivers start their trips, Dispatching will begin to collect Location and Trip Status (6) information on each trip to estimate time of arrival (ETA) at each pickup and drop off location. Receipt of the Trip Status message is a frequent and ongoing message between the Vehicle in service and Dispatching.</p></td>
<td><p>TDS- Telegram 5</p></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>When Dispatching receives the Trip Status (flow 6) message it will trigger a specific message to the Rider via the Electronic Channel (as selected by the customer):</p>
<ol type="a">
<li><p>When a vehicle is within a specified estimated time to pickup or dropoff, Dispatching will send an ETA (flow 9).</p></li>
<li><p>When a vehicle is at the destination (operational event) Dispatching will send an alert to the rider about the vehicle’s location (pickup / drop off).</p></li>
<li><p>If the vehicle is delayed by more than the pickup/drop off time range, then Dispatching will send an update on the ETA.</p></li>
<li><p>If the Rider is delayed boarding the vehicle by more than the wait time range, Dispatching will send a warning that it is about to leave.</p></li>
</ol></td>
<td></td>
</tr>
<tr>
<td><p>3</p></td>
<td><p>When a Rider boards a vehicle at a pick up location, the Vehicle in service will send a Trip Status (flow 6) message with the operation event.</p></td>
<td><p>TDS- Telegram 5</p></td>
</tr>
<tr>
<td><p>4</p></td>
<td><p>When a Rider alights a vehicle at the drop off location, the Vehicle in service will send a Trip Status (6) message with the operation event.</p></td>
<td><p>TDS- Telegram 5</p></td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;"><p>Alternate</p>
<p>Flows</p></td>
<td><p>3a-1</p></td>
<td><p>When a Rider is a no-show at a pick up location, the Vehicle will send a Trip Status (flow 6) message with the Operation Event. (see follow up (step 4a) by Dispatching).</p></td>
<td><p>TDS- Telegram 5</p></td>
</tr>
<tr>
<td><p>3a-2</p></td>
<td><p>Dispatching will send a Trip Status (flow 8) message to Scheduling who will forward the message to the Agency Administration (flow 14) about the no-show.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>Exception Flows</p></td>
<td></td>
<td><p>When a cancellation is received by Scheduling via Reservations after trip services have already started, Dispatching will generate an updated Manifest to the MDT (flow 5) and simultaneously relay through Driver Communications (flow 5) about the change in schedule. The change may require that subsequent Rider trips be updated to accommodate the cancellation (see Step 2).</p></td>
<td></td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><p>Extensions</p></td>
<td style="text-align: left;"><p><em>&lt;None&gt;</em></p></td>
<td></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image14.png" style="max-width:100%;height:auto" />
<figcaption><p><span id="_Ref222232684" class="anchor"></span>Figure 10. Use Case 7: Dispatching and Service Management</p></figcaption>
</figure>

<span id="section-5-5"></span>

### 5.5 Multiagency (Broker) Perspective

As defined in the RSD Glossary, a broker:

> “\[A\] broker enters into a main agreement with a transit agency but also enters into sponsorship agreements with other funding entities such as human service agencies that fund transportation for their clients. On the service delivery side, a broker contracts with and pays each service provider on behalf of the sponsors. One of the broker’s main functions is to organize the service delivery network. A broker can also perform other functions more typically associated with a transit agency or sponsoring human service agency (e.g., eligibility determination, fare media or account management, complaint management and customer service functions).”

As described, a multiagency perspective is typically managed by a broker that *organizes service delivery* among multiple transit agencies*.* In this role, a broker collects and aggregates information on services provided by multiple transit agencies, presents the information for service discovery by customers, and acts as a channel for customers to book travel with specific agencies (without referral, agency bidding or other optimization functions). The functions serve as an alternative flow for the agency information provision (Section 6.4.1) and reservations (Section 6.4.2) use cases.

Similar to the agency perspective, these use cases exclude payment/financial activities, reporting and customer communications.

<span id="section-5-5-1"></span>

#### 5.5.1 Agency Information Provision – Use Case 8

<table style="width:97%;">
<caption><p><span id="_Toc227132629" class="anchor"></span>Table 28. Use Case 8 Definition</p></caption>
<colgroup>
<col style="width: 18%" />
<col style="width: 78%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 8: Agency Information Provision</p></th>
</tr>
<tr>
<th style="text-align: left;"><p>Item</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p>Collect and aggregate agency service information from multiple agencies for customer discovery.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p>This use case describes the processes for acquiring and processing information from multi-agencies and transforming the data for customer discovery.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ol start="17" type="1">
<li><p>Brokerage.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><ol start="18" type="1">
<li><p>Scheduling (single agency), Resource Management.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p>See <a href="#_Ref222233120">Figure 11</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p>Agreements between Brokerage and Agencies including sharing service information, commercial rules (for payment and distribution of services), etc. The information should be sufficient to enable a customer to generate a reservation request from a specific provider.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><ol start="19" type="1">
<li><p>Periodic updates due to changing resources or schedules.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p>Brokerage aggregates resource and service information about participating agencies.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><ol start="20" type="1">
<li><p>Agencies use the same format and deliver complete information about their resources and schedules.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p>Brokerage and Agencies shall protect rider data and privacy by requiring centralized governance, strict access segmentation, encryption, auditing, and formal privacy controls across organizational boundaries.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p>As described by vehicle types that can accommodate rider needs and capabilities.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p>GTFS Flex (service information): coverage, hours of operations, vehicle types and assets (accessible features).</p>
<p>GOFS-Lite Commercial Rules: not included in scope of system.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p>Not applicable.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p>Need 04: Security and Privacy; Need 05 General</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><ul>
<li><p>[General On-demand Feed Specification (GOFS)-Lite]</p></li>
<li><p>[General Transit Feed Specification (GTFS)-Flex]</p></li>
<li><p>[Transport Operator to Mobility Provider (TOMP)]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132630" class="anchor"></span>Table 29. Use Case 8 Main, Alternate, and Exception Flows</p></caption>
<colgroup>
<col style="width: 12%" />
<col style="width: 7%" />
<col style="width: 51%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: left;"><p>Use Case 8: Agency Information Provision</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><p>Item</p></td>
<td style="text-align: center;"><p><strong>Step</strong></p></td>
<td style="text-align: center;"><p><strong>Description</strong></p></td>
<td style="text-align: center;"><p><strong>Related Standard</strong></p></td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;"><p>Main Flow</p></td>
<td style="text-align: center;"><p>1</p></td>
<td style="text-align: center;"><p>Each agency generates and sends service information to the Brokerage.</p></td>
<td style="text-align: center;"><p>GTFS Flex, GOFS-Lite</p>
<p>TOMP – Nr. 2.4</p></td>
</tr>
<tr>
<td style="text-align: center;"><p>2</p></td>
<td style="text-align: center;"><p>Each agency generates and sends updated service information to the Brokerage with changes.</p></td>
<td style="text-align: center;"><p>GTFS Flex, GOFS-Lite</p>
<p>TOMP – Nr. 2.4</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Alternate</p>
<p>Flows</p></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"><p><em>&lt;None&gt;</em></p></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>Exception Flows</p></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"><p><em>&lt;None&gt;</em></p></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><p>Extensions</p></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"><p><em>&lt;None&gt;</em></p></td>
<td style="text-align: center;"></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image15.png" style="max-width:100%;height:auto" />
<figcaption><p><span id="_Ref222233120" class="anchor"></span>Figure 11. Use Case 8: Agency Information Provision</p></figcaption>
</figure>

<span id="section-5-5-2"></span>

#### 5.5.2 Reservations Brokerage – Use Case 9

<table style="width:97%;">
<caption><p><span id="_Toc227132631" class="anchor"></span>Table 30. Use Case 9 Definition</p></caption>
<colgroup>
<col style="width: 28%" />
<col style="width: 68%" />
</colgroup>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><p>Use Case 9: Reservations Brokerage</p></th>
</tr>
<tr>
<th style="text-align: left;"><p>Item</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Goal</p></td>
<td style="text-align: left;"><p>Managing reservations with multiple agencies.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Description</p></td>
<td style="text-align: left;"><p>This use case describes the processes associated with brokering reservations requests from potential riders to actuate a reservation.</p>
<p>NOTE: This use case does not include tendering bids to service providers (agencies) to bid on booking requests (flow 3).</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Primary Actor</p></td>
<td style="text-align: left;"><ol start="21" type="1">
<li><p>Brokerage.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Secondary Actors</p></td>
<td style="text-align: left;"><p>Reservations (agency).</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Illustration</p></td>
<td style="text-align: left;"><p>See <a href="#_Ref222233878">Figure 12</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Pre-conditions</p></td>
<td style="text-align: left;"><p>Brokerage has most up to date service information and commercial rules for each agency providing service.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Triggers</p></td>
<td style="text-align: left;"><p>Brokerage receives a booking request (flow 3) from Reservations.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Post-conditions</p></td>
<td style="text-align: left;"><p>Brokerage hands off booking request (flow 3) to appropriate agency.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Assumptions/</p>
<p>Constraints</p></td>
<td style="text-align: left;"><ol start="22" type="1">
<li><p>Does not include bidding for service by different operators. Brokerage has secure communications channel with brokered agency Scheduling.</p></li>
</ol></td>
</tr>
<tr>
<td style="text-align: left;"><p>Security and Privacy</p></td>
<td style="text-align: left;"><p>Customer data transmitted from the scheduling organization to the brokerage should be encrypted in transit, restricted to authorized and minimum necessary information flows, protected across secured system boundaries limited to least-privileged access and logged for accountability to ensure confidentiality, integrity, and privacy.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Accessibility</p></td>
<td style="text-align: left;"><p>Based on booking request (flow 3) needs.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Information Requirements</p></td>
<td style="text-align: left;"><p>See:</p>
<ul>
<li><p>Booking Request</p></li>
<li><p>Agency Information Provision</p></li>
</ul></td>
</tr>
<tr>
<td style="text-align: left;"><p>Issues</p></td>
<td style="text-align: left;"><p>This is one type of implementation. This is a placeholder for more broker strategies.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>User Needs</p></td>
<td style="text-align: left;"><p>Need 04: Security and Privacy; Need 05 General</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Source Documents</p></td>
<td style="text-align: left;"><ul>
<li><p>[TOMP]</p></li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:97%;">
<caption><p><span id="_Toc227132632" class="anchor"></span>Table 31. Use Case 9 Main, Alternate, and Exception Flows</p></caption>
<colgroup>
<col style="width: 12%" />
<col style="width: 7%" />
<col style="width: 51%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr>
<th colspan="4" style="text-align: left;"><p>Use Case 9: Reservations Brokerage</p></th>
</tr>
<tr>
<th style="text-align: center;"><p>Item</p></th>
<th style="text-align: center;"><p>Step</p></th>
<th style="text-align: center;"><p>Description</p></th>
<th style="text-align: center;"><p>Related Standard</p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="6" style="text-align: center;"><p>Main Flow</p></td>
<td style="text-align: left;"><p>1</p></td>
<td><p>Brokerage receives booking request (flow 3) from Reservations.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>2</p></td>
<td><p>Based on commercial rules and service information, Brokerage identifies the “best” agency supplier.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>3</p></td>
<td><p>Brokerage forwards the booking request (flow 3) message to the best agency Scheduling.</p></td>
<td><p>TOMP – Nr. 2.4, 2.5</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>4</p></td>
<td><p>Agency Scheduling processes booking request (follow UC 5 – Section 6.4.1, all steps).</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>5</p></td>
<td><p>Agency Scheduling confirms receipt and pending booking (from UC 5, Step 3). Repeats UC 5, Steps 4-6.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>6</p></td>
<td><p>When Scheduling receives confirmation from the customer on the Booking Status (4), then Scheduling will send a status update to the Brokerage acknowledging that the reservation was successful.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>Alternate</p>
<p>Flows</p></td>
<td style="text-align: left;"><p>6a</p></td>
<td><p>If any of UC 4 Steps 3-6 cannot be fulfilled or if the customer rejects the booking, then the Scheduling relays to the Brokerage that the booking was not completed or fulfilled.</p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>Exception Flows</p></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><p><em>&lt;None&gt;</em></p></td>
<td></td>
</tr>
<tr>
<td style="text-align: left;"><p>Extensions</p></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><p><em>&lt;None&gt;</em></p></td>
<td></td>
</tr>
</tbody>
</table>

<figure>
<img src="media/image16.png" style="max-width:100%;height:auto" />
<figcaption><p><span id="_Ref222233878" class="anchor"></span>Figure 12. Use Case 9: Reservations through a Brokerage</p></figcaption>
</figure>

<span id="section-6"></span>

## 6 Summary of Impacts

Section 6 presents the potential operational, organizational, and developmental impacts of creating RSD standards on travelers, transit agencies, RSD software developers and providers, and governmental agencies.

<span id="section-6-1"></span>

### 6.1 Operational Impacts

The implementation of RSD standards will require several operational changes as follows.

<span id="section-6-1-1"></span>

#### 6.1.1 Travelers (Customer and Riders)

The use of RSD standards has the potential to enhance the traveler experience by leading to increased service reliability, reduced wait times, and improved communication. Key impacts can include faster on-demand booking, real-time vehicle tracking, more efficient routing, and better, consistent, and more accessible, personalized service. The following are potential impacts on travelers:

- Improved Reliability and Predictability: RSD standardization has the potential to create more efficient routes, reducing on-board travel times and enhancing the likelihood of on-time, consistent service.

- Enhanced Communication: RSD standards can enable travelers receiving automated trip confirmations, reminders, and accurate estimated time of arrival (ETA) updates, and may facilitate same-day trip adjustments.

- Increased Booking Flexibility: RSD standards can facilitate user-friendly booking methods, including the use of mobile apps and web portals, allowing for more booking options.

- Better Service Coordination: RSD standards can facilitate integration with taxi or ride-share providers, increasing the number of vehicles available to provide demand-response service and potentially reducing wait times for passengers.

- Personalization: RSD standards can facilitate personalization of demand-response transit service. Individual passenger needs, such as use of a wheelchair or being accompanied by a personal care attendant (PCA), can be noted during the reservations process.

<span id="section-6-1-2"></span>

#### 6.1.2 Transit Agencies

RSD standards have the potential to improve operational efficiency by reducing manual workloads and increasing on-time performance. Standards can enable more data-driven operations, which can result in reducing per-trip costs, and improving fleet management. The key operational impacts on transit agencies are as follows:

- Enhanced Scheduling Efficiency and Flexibility: RSD standards have the potential to facilitate more dynamic, real-time adjustments to routes, and quickly adapting to late trip cancellations or changes.

- Improved Service Reliability and Productivity: RSD standards can potentially facilitate increased service productivity (managing more rides with existing resources) and improved on-time performance.

- Enhanced Customer Communication: As mentioned earlier, the use of RSD standards has the potential to automate customer communication, such as service notifications (e.g., trip reminders) and alerts, real-time vehicle tracking, and use of an IVR for riders to obtain updated trip information, and request and cancel trips.

- Compliance with Federal, State and Local Rules: The use of RSD standards can facilitate compliance with Federal rules (e.g., ADA complementary paratransit rules, six service criteria), and with State rules (e.g., driver breaks).

- Increased Staff Productivity: RSD standards have the potential to help manage higher demand for service and reduce reliance on manual, labor-intensive activities in reservations, scheduling and dispatching, allowing staff to focus on more critical tasks.

<span id="section-6-1-3"></span>

#### 6.1.3 Software Providers

The adoption of RSD standards encourages software developers and providers to consider and potentially move away from proprietary RSD systems to open and interoperable architectures. For software developers, this transition impacts operations by necessitating compliance with RSD standards to improve data exchange between and among various RSD systems, which can result in reducing the need for custom integrations for each agency. Further, RSD standards ensure consistent metadata and data formats, reducing manual errors in data transfer and exchange between RSD systems and other transit software (e.g., computer-aided dispatch \[CAD\]/automatic vehicle location \[AVL\]).

<span id="section-6-1-4"></span>

#### 6.1.4 Governmental Agencies

The adoption of RSD standards has significant operational impacts on governmental agencies, including U.S. Department of Transportation (USDOT), state DOTs and regional/local agencies. These standards facilitate enhanced data accuracy which has a direct impact on Federal and State reporting, and better coordination between and among agencies and providers. RSD standards can result in improved reporting (e.g., automated and consistent reporting to state and Federal agencies), improved tracking of performance indicators or measures of effectiveness, improved justification for grant/funding applications, and improved integration with other mobility services such as transportation network companies (TNCs), bikesharing, scootersharing and carsharing.

<span id="section-6-2"></span>

### 6.2 Organizational Impacts

The proposed RSD standards will impact the stakeholder organizations that utilize RSD systems.

<span id="section-6-2-1"></span>

#### 6.2.1 Transit Agencies

RSD standards facilitate automating scheduling, enhancing operational efficiency, and improving on-time performance. These potential improvements can reduce manual labor, enable real-time service adjustments, improve driver-dispatch communication, and support data-driven decision-making. Further, vehicles can be better utilized, resulting in higher productivity (passengers per vehicle hour or per vehicle mile), reduced staff required for RSD functions, enhanced data management, requiring less manual effort, and facilitate the operation of new demand-response services (e.g., microtransit).

<span id="section-6-2-2"></span>

#### 6.2.2 Governmental Agencies

RSD standards have the potential to facilitate coordinated, regional, and multimodal travel, resulting in improved passenger, agency, and operational performance. Thus, the organizational impacts could include the following:

- Enhanced Data-Driven Decision Making: Standardized data formats allow for better analysis of paratransit demand and operations, service productivity, and vehicle utilization, which could lead to data-driven service planning, impacting governmental agency staffing and workloads.

- Service Integration and Interoperability: RSD standards will improve data exchange between and among disparate RSD systems used by multiple transit and social service agencies in a region which will facilitate mobility in a local or regional area, meaning less manual effort on the part of agencies providing demand-response services.

- Streamlined Compliance and Reporting: Using standardized data formats can facilitate automated and more accurate reporting and ADA compliance, reducing the burden on agency staff.

- Support for Technology Use: RSD systems that use the standards can facilitate the deployment of new technologies, meaning the potential for reduced staffing and effort in agencies to implement the new technologies.

<span id="section-6-3"></span>

### 6.3 Impacts During Development

A detailed assessment of impacts will be conducted during the development of the system requirements but we anticipate the following impacts during the RSD standards development:

- RSD stakeholders’ participating in the Concept of Operations walk-through and subsequent systems engineering activities;

- RSD system developers and providers will need to plan for incorporating the RSD standards into their products;

- As the proposed standards are developed, they will need to be tested, requiring a plan to determine the appropriate contributors and the number of contributors to the standards;

- Pilot demonstration and acceptance testing will be required. Before the proposed standards can be used, major actors may have to accommodate pilot demonstration and acceptance testing. This accommodation may require human effort to support the precondition, testing, and post-condition observations necessary to verify whether the standards can be used throughout the industry;

- Outreach and training will be necessary throughout the development process;

- Agencies may need to modify operating procedures for the use of RSD systems that use the new RSD standards;

<!-- -->

- The RSD Subcommittee will need to determine the appropriate updates to the RSD standards during the development phases of the standards. A set of interim standards, with the understanding that new versions may be released in the future, may be needed.

<span id="section-7"></span>

## 7 Analysis of the Proposed Standard

Section 7 presents an analysis of the benefits, limitations, advantages, disadvantages, alternatives and trade-offs considered for the RSD standards.

<span id="section-7-1"></span>

### 7.1 Benefits

The key benefits expected from the deployment of Reservations, Scheduling, and Dispatching (RSD) standards include the following:

- Improved Interoperability: RSD standards enable seamless communication between different software systems, facilitating better integration and coordination among transit agencies, service providers, and applications.

- Enhanced Efficiency: Standardized data formats, such as TODS and TDS, streamline operations like scheduling, dispatching, and trip reservations, reducing manual errors and improving operational efficiency.

- Cost-Effectiveness: Adoption of standards like TDS fosters the cost-effective evolution and growth of DRT services, benefiting cities, planning agencies, and healthcare organizations.

- Improved User Experience: RSD standards enhance trip planning and booking for travelers, providing real-time service descriptions, booking options, and pricing information.

- Accessibility: RSD standards can improve access to specialized transportation services for individuals with specific needs, such as seniors, persons with disabilities, or those requiring mobility device accommodations.

- Scalability and Replicability: Open-source tools, based on RSD standards, offer replicable and low-cost solutions for small and rural transportation providers, enabling them to modernize their systems.

- Transparency and Collaboration: Centralized mobility management systems, supported by RSD standards, encourage collaboration among providers, streamline data collection, and improve reporting and transparency for stakeholders.

- Support for Multimodal Travel: RSD standards facilitate multimodal trip planning and integration, allowing travelers to seamlessly combine various transportation modes, such as fixed-route transit, microtransit, and on-demand services.

- Future Innovation: Standardized RSD processes pave the way for advanced technologies like artificial intelligence and machine learning to optimize real-time dispatching and scheduling.

- Mobility for All: By addressing gaps in standards for demand-response transit RSD systems, RSD standards promote transportation services for all travelers, and facilitate “The Complete Trip.”

<span id="section-7-2"></span>

### 7.2 Disadvantages and Limitations

This ConOps attempts to identify typical, alternative and exception-based functionality for RSD systems. However, as noted, the proposed system excludes some critical subsystems related to eligibility and payment. Although these systems are separate and independent, some of the conditions constrain options for specific customers and riders. Moreover, the information, communications and security requirements related to information flows may need additional data and services to support those functions.

In addition, as agencies coordinate services with social service agencies, and public and private transportation providers, some RSD functions may be performed outside the transit agency. For example, a brokerage model could be employed. The ConOps only considers the discovery of multiple service operations through a broker, rather than bidding or coordinated scheduling.

Although, real-time traffic and construction impact scheduling and dispatching activities; these were not included in the analysis. Furthermore, limited external information was conserved as part of the proposed system.

Some organizations provide on-demand transit or microtransit services. Although the proposed system may cover aspects of on-demand and microtransit services, it focuses on DRT. In particular, both these functions require the Dynamic Optimization functions. As noted in [Figure 2. RSD Context Diagram](#_Ref223355744), the Dynamic Optimization component was not included in this analysis.

Finally, as technology evolves with machine learning and artificial intelligence, RSD services will evolve the individual RSD services, perhaps reconfiguring functions and services to new RSD models.

<span id="section-7-3"></span>

### 7.3 Alternatives and Trade-offs Considered

An alternative RSD component configuration was not considered for the proposed system. In order to simplify the analysis and standard development, the RSD configuration was developed to describe a single agency providing the three major functions – RSD.

## Appendix A – Acronyms and Abbreviations

[Table 32](#_Ref219828222) defines the acronyms and abbreviations present throughout this document.

<span id="_Ref219828222" class="anchor"></span>**Table 32. Acronyms and Abbreviations**

| Acronyms and Abbreviations | Definitions |
|----|----|
| ADA | Americans with Disabilities Act |
| AVL | Automatic vehicle location |
| CAD | Computer-aided dispatch |
| Cal-ITP | California Integrated Travel Project |
| ConOps | Concept of Operations |
| CSDO | Community Standards Development Organization |
| DOT | Department of Transportation |
| DRT | Demand-responsive Transportation |
| ETA | Estimated Time of Arrival |
| FHWA | Federal Highway Administration |
| FTA | Federal Transit Administration |
| GOFS | General on-demand Feed Specification |
| IEEE | Institute of Electrical and Electronic Engineers |
| ITE | ITE-A Community of Transportation Professionals |
| ITS | Intelligent Transportation Systems |
| ITS JPO | Intelligent Transportation Systems Joint Program Office |
| IVR | Interactive Voice Response |
| MAT | Multimodal for All Travelers |
| MDT | Mobile Data Terminals |
| MPO | Metropolitan Planning Organization |
| PCA | Personal Care Attendant |
| PII | Personally Identifiable Information |
| PMP | Project Management Plan |
| PwAD | People with audio disabilities |
| PwVD | People with visual disabilities |
| OTP | On-Time Performance |
| RPO | Regional Planning Organization |
| RSD | Reservations, Scheduling, and Dispatching |
| RTM | Requirements Traceability Matrix |
| SDO | Standards Development Organization |
| TCRP | Transit Cooperative Research Program |
| TNC | Transportation Network Company |
| TOMP | Transport Operators (TO) to or from \[Mobility as a Service\] MaaS Providers (MP) |
| USDOT | United States Department of Transportation |
| WBS | Work Breakdown Structure |

## Appendix B – References

\[23 CFR 940\] *PART 940—INTELLIGENT TRANSPORTATION SYSTEM ARCHITECTURE AND STANDARDS,* Accessed February 26, 2026, https://www.ecfr.gov/current/title-23/chapter-I/subchapter-K/part-940

\[Access-A-Ride\] *Public transportation for people with disabilities: Access-A-Ride Paratransit Service (AAR),* Access NYC, Accessed February 22, 2026, https://access.nyc.gov/programs/access-a-ride/.

\[APIs and Platforms\] AltexSoft Editorial Team. *Public Transportation Apps’ APIs and Platforms: Maps, Scheduling, Trip Planning, and Mobile Ticketing,* AltexSoft, Accessed February 22, 2026, https://www.altexsoft.com/blog/public-transportation-apps-apis-and-platforms-maps-scheduling-trip-planning-and-mobile-ticketing/.

\[DTTP\] Huadong Meng, Jacob Tsao, Kun Zhou, Justin Picar, and Wei-Bin Zhang. *Dynamic Transit Trip Planner (DTTP) (Interactive Transit Station Information System \[ITSIS\]),* April 2018, https://dot.ca.gov/-/media/dot-media/programs/research-innovation-system-information/documents/final-reports/ca18-2521-finalreport-a11y.pdf.

\[Ecolane\] *Maximize Transit Efficiency,* Ecolane, Accessed February 22, 2026, https://www.ecolane.com/solutions.

\[EDT\] “Extra-Help Transit Dispatcher Job Description,” El Dorado Transit, https://eldoradotransit.com/jobs/extra-help-transit-dispatcher-filing-date-ongoing/.

\[Fort Erie Case Study\] Bonnie Powell, Colin Endsley, Stanley E. Young, Andrew Duvall, Josh Sperling, and Rick Grahn. *Fort Erie On-Demand Transit Case Study*, National Renewable Energy Laboratory (NREL), January 2023, https://docs.nlr.gov/docs/fy23osti/84578.pdf.

\[GOFS-Lite\] *GOFS GitHub Repo*, General On-Demand Feed Specification, Accessed February 22, 2026, https://gofs.org/.

\[GTFS-Flex\] *GTFS Schedule Changes*, General Transit Feed Specification, Accessed February 22, 2026, https://gtfs.org/documentation/schedule/change-history/recent-additions/.

\[IVR Solutions\] *Revving up revenue: How IVR solutions drive growth for taxi businesses,* The Taxi Insurer, June 2024, https://www.taxiinsurer.co.uk/contact-us/news/how-ivr-solutions-drive-growth-for-taxi-businesses/.

\[MAT White Paper\] *Multimodal and Accessible White Paper on Reservations, Scheduling, and Dispatching*, prepared for ITE and USDOT, July 2023, https://www.ite.org/ITEORG/assets/File/Multimodal%20and%20Accessible%20White%20Papers%20for%20RSD_FINAL_2023-07-21.pdf.

\[MATSA Roadmap\] *Roadmap for Multimodal and Accessible Travel Standardization Work Multimodal and Accessible Travel Standards Assessment*, prepared for USDOT ITS JPO, February 16, 2021, Report No. FHWA-JPO-21-845, https://rosap.ntl.bts.gov/view/dot/58673/dot_58673_DS1.pdf.

\[Metro Presentation\] *Building a Better Customer Experience, Rider’s Advisory Council Presentation,* Washington Metropolitan Area Transit Authority, October 2023, https://www.wmata.com/about/riders-advisory-council/RAC-PDFs/upload/5-Customer-Experience-for-RAC.pdf.

\[MetroAccess Customer Guide\] *Customer Guide to MetroAccess*, Washington Metropolitan Area Transit Authority, December 2025, 2026, https://www.wmata.com/service/accessibility/metro-access/upload/MetroAccess-Customer-Guide.pdf.

\[Metro Trips\] *Scheduling Metro Mobility Trips*, Metropolitan Council, Accessed February 22, 2026, https://metrocouncil.org/Transportation/Services/Metro-Mobility-Home/Scheduling-Trips.aspx.

\[Mobility All Access\] *Mobility All Access*, Maryland Transit Administration, Accessed February 22, 2026, https://www.mtm-inc.net/mtm-link/.

\[MTA Mobility Application\] *Medical Transportation Management (MTM) Link Tool*, Medical Transportation Management (MTM), Accessed February 22, 2026, https://www.mta.maryland.gov/mobility-all-access.

\[MTM Link\] *MTA Mobility Application Procedures and Instructions*, PrintFriendly, Accessed February 22, 2026, https://www.printfriendly.com/document/mta-mobility-application-procedures-instructions.

\[NICE\] *GoMobile App*, Nassau Inter-County Express, Accessed February 22, 2026, https://www.nicebus.com/Tools/GoMobile-App.

\[OneBusAway\] Alan Borning, Brian Ferris, Kari Watkins. *OneBusAway: A Transit Traveller Information System*, January 2009, https://www.researchgate.net/publication/221600458_OneBusAway_A_Transit_Traveller_Information_System.

\[RSD Needs Assessment\] *Reservations, Scheduling, and Dispatch (RSD) Needs Assessment,*, prepared and approved by ITE Standards Coordination Committee and RSD subcommittee, approved 8 October 2025. Not Yet Published.

\[RSD Glossary\] *Reservations, Scheduling, and Dispatch (RSD) Glossary*, prepared and approved by ITE Standards Coordination Committee and RSD subcommittee, approved 8 October 2025. Not Yet Published.

\[TDS\] Roger Teal, et al. *Development of Transactional Data Specifications for Demand-Responsive Transportation*, prepared for Transportation Research Board, Transit Cooperative Research Program (TCRP) Research Report 210, Project G-16, © 2020

\[TOMP\] *Blueprint for an Application Programming Interface (API) from Transport Operator to MaaS Provider*, Version Dragonfly (1.2), 30-09-2020, https://dutchmobilityinnovations.com/fileattachment?file=0HTF4lMkS2Zn11qtOi49kg%3D%3D&v=1&zip=true&isDownload=true

\[TripSpark\] *Riders Do the Talking with IVR for Trip Booking*, Accessed February 22, 2026, https://www.tripspark.com/blog/riders-do-the-talking-with-ivr-for-trip-booking/.

\[Transit Apps\] Jiahe Bian, Wei Li, Chanam Lee. *Current practices and emerging trends of transit apps for fixed-route bus services in the US*, 2023, https://www.sciencedirect.com/science/article/pii/S1077291X23000139.

\[Transit Benefit Program\] TRANServe. *Transit Benefit Program Applicant Guide*, prepared for Office of the Secretary of Transportation, U.S. Department of Transportation, January 2022, https://www.transportation.gov/transerve/participants/doc-bis-transit-benefit-applicant-guide.

\[TransLoc\] Kal Bhojak. *One App, Every Ride: Unlocking the Power of a Unified Rider Experience*, TransLoc, June 2025, https://transloc.com/blog/one-app-every-ride-unlocking-the-power-of-a-unified-rider-experience/.

\[Uber Account\] *How do I create an Uber account?*, Uber, Accessed February 22, 2026, https://help.uber.com/riders/article/how-do-i-create-an-uber-account--?nodeId=fdfc0273-f67e-4545-9885-f89d0ca0aacf.

\[Via\] *Ride with Via*, Via, Accessed February 22, 2026, https://ridewithvia.com/.

## Appendix C – Relationship to the U.S. National ITS Architecture

The Architecture Reference for Cooperative and Intelligent Transportation, known as ARC-IT, provides a common framework for planning, defining, and integrating intelligent transportation systems for the United States. This section describes which portions of ARC-IT are addressed by this ConOps document for the RSD standards initiative supporting MAT environments. The ARC-IT framework is found at <https://www.arc-it.net/>.

At the highest level of abstraction, the physical architecture consists of center components, field components, vehicle components and personal components. ARC-IT defines these components as follows:

- **Center:** An entity that provides application, management, administrative, and support functions from a fixed location not in proximity to the road network. The terms "back office" and "center" are used interchangeably. Center is traditionally a transportation-focused term, evoking management centers to support transportation needs, while back office generally refers to commercial applications.

- **Field:** These are intelligent infrastructure elements distributed near or along the transportation network which perform surveillance (e.g., traffic detectors, cameras), traffic control (e.g., traffic signal controllers), information provision (e.g., DMS) and local transaction (e.g., tolling, parking) functions. Typically, their operation is governed by transportation management functions running in back offices. Field also includes Roadside Unit (RSU) and other non-Dedicated Short-Range Communication (DSRC) wireless communications infrastructure that provides communications between mobile elements and fixed infrastructure.

- **Personal:** Equipment used by travelers to access transportation services pre-trip and en-route. This includes mobile/handheld as well as desktop equipment owned and operated by the traveler.

- **Vehicle:** Vehicles, including driver information and safety systems applicable to all vehicle types.

Service packages and associated diagrams show the key interfaces and flow of information exchanged between components to provide an ITS service.

The two primary service packages of ARC-IT addressed by the RSD standards initiative are PT03 Dynamic Transit Operations, and TI04 Trip Planning and Payment.

<span id="section-c-1"></span>

### C.1 PT03 Dynamic Transit Operations

From ARC-IT, the Dynamic Transit Operations service package allows travelers to request trips and obtain itineraries using a personal device such as a smart phone, tablet, or personal computer. The trips and itineraries cover multiple transportation services (public transportation modes, private transportation services, shared-ride, walking and biking). This service package builds on existing technology systems such as computer-aided dispatch/ automated vehicle location (CAD/AVL) systems and automated scheduling software, providing a coordination function within and between transit providers that would dynamically schedule and dispatch or modify the route of an in-service vehicle by matching compatible trips together. Figure 13 depicts the physical objects and flows involved with Dynamic Transit Operations.

<img src="media/image17.jpg" title="Physical Image" style="max-width:100%;height:auto;width:6.66667in" />

**Figure 13. Service Package Diagram - Dynamic Transit Operations**

The RSD standards initiative includes all the physical objects except the Traffic Management Center and the Maintenance and Construction Management Center. This initiative also includes the information flows between the Transit Information Center, the Traveler Information Center, the Transit Vehicle OBE, the Basic Transit Vehicle, and the Personal Information Device.

The initiative does not include the information flows with the Traffic Management Center or the Maintenance and Construction Management Center. This ConOps document does include the information flow with 'people' (i.e., Traveler, Transit Vehicle Operator, Transit Operations Personnel), but no direct requirements are expected for these information flows during the requirements phase.

<span id="section-c-2"></span>

### C.2 TI04 Trip Planning and Payment

From ARC-IT, the Trip Planning and Payment service package offers the user trip planning and pre-trip guidance services. It generates a trip plan, including a multimodal route and associated service information (e.g., parking information), based on traveler preferences and constraints. Routes may be based on static information or reflect real time network conditions. The route determination functions are performed by the center in this service package. The trip plan may be confirmed by the traveler and advanced payment and reservations for transit and alternate mode (e.g., airline, rail, and ferry) trip segments, and ancillary services are accepted and processed. The confirmed trip plan may include specific routing information that can be supplied to the traveler as general directions or as turn-by-turn route guidance depending on the level of user equipment. Figure 14 depicts the physical objects and flows involved with Trip Planning and Payment.

<img src="media/image18.jpg" title="Physical Image" style="max-width:100%;height:auto;width:6.67708in" />

**Figure 14. Service Package Diagram - Trip Planning and Payment**

The RSD standards initiative includes the Transit Information Center, the Traveler Information Center, the Payment Administration Center, the Personal Information Device, the Traveler Support Equipment, and Light Vehicle OBE physical objects. This initiative also includes the information flows between these physical objects, but does not include the information flows with any of the physical objects not mentioned above.

This ConOps document also includes the information flow with 'people' (i.e., Traveler, Light Vehicle Operator, TIC Operator), but no direct requirements are expected for these information flows during the requirements phase.

<span id="section-c-3"></span>

### C.3 Actors in ARC-IT

The actors involved in the RSD use cases, as described in Section 5.1 are mapped to the most relevant ARC-IT physical objects in [Table 33](#_Ref222294328).

<span id="_Ref222294328" class="anchor"></span>**Table 33. ARC-IT Physical Objects for RSD Actors**

| ARC-IT Physical Object | Actor | Comment |
|----|----|----|
| Payment Administration Center | Payment Services | This Physical Object provides general payment administration capabilities and supports the electronic transfer of funds from the customer to the transportation provider. It supports traveler enrollment and collection of both pre-payment and post-payment transportation fees in coordination with the financial infrastructure supporting electronic payment transactions. It may post a transaction to the customer account, generate a bill (for post-payment accounts), debit an escrow account, or interface to a financial infrastructure to debit a customer designated account. |
| Personal Information Device | Electronic Channels, Information Channels, Mobility App | This Physical Object provides the capability for travelers to receive formatted traveler information, trip planning, route guidance, and other personally focused transportation services wherever they are. Frequently a smart phone. |
| TIC Operator |  | Reservations are made through the Transportation Information Center (TIC). The only human Physical Object attached to the TIC is the TIC Operator. |
| Transit Management Center (TRMC) | Agency Administration, Booking, Dispatching, Dynamic Optimization, Resource Management, Scheduling | This Physical Object manages transit vehicle fleets and coordinates with other modes and transportation services. It provides operations, maintenance, customer information, planning and management functions for the transit property. |
| Transit Operations Personnel |  | The only human Physical Object attached to the Transit Management Center (TRMC) is the Transit Operations Personnel. |
| Transit Vehicle Operator | Driver | This Physical Object represents the person that receives and provides additional information that is specific to operating transit vehicles. The information received by the operator would include status of on-board systems and dynamic routing or passenger pickup information. |
| Transportation Information Center (TIC) | Brokerage, Call Center, Customer Profile, Reservations | This Physical Object handles requests from customers, through personal information devices, such as a smartphone or a computer. The TIC manages and stores the user profile. The TIC receives requests from customers and matches the trip requests with the appropriate providers, based on the transit and fare schedules received from the providers. The TIC processes payments based on the customer profile. |
| Traveler | Customer | This Physical Object represents any individual who uses transportation services. The interfaces to the traveler provide general pre-trip and en-route information supporting trip planning. |
| Vehicle (also Basic Transit Vehicle) | Vehicle | The 'Basic Transit Vehicle' represents the transit vehicle that hosts the on-board equipment that hosts a broad range of components that are unique to a transit vehicle including the farebox and associated electronics, passenger counters, and transit security systems. |

The ARC-IT definitions for TRMC, TIC, and Traveler are in section 3.2.2. The complete Physical Object definitions are found at <https://www.arc-it.net/>.
