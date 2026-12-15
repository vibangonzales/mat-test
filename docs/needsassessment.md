# DRAFT Needs Assessment

Multimodal for All Travelers (MAT) Standards Support Project – Phase 3

<img src="media/image1.png" alt="MAT document cover graphic" style="max-width:100%;height:auto" />

Version 1.0 March 4, 2026

**In support of:** USDOT Contract \# FHWA- 693JJ321D000005

TOPR \# 693JJ323F00344N

**For approval by:** Robert Sheehan, Architecture and Standards Program Manager, Intelligent Transportation Systems/JPO

FHWA

**For use by:** Siva Narla, Senior Director, Transportation Technology

Institute of Transportation Engineers

Multimodal and Accessible Transportation Standards Support (MAT-2)

**Prepared by:**

- Siva Narla
- Carol Schweiger
- Medora Cosgrove

## Change History

| Version | Date | Author / Editor | Summary |
| --- | --- | --- | --- |
| Draft v0.01 | 01/21/2026 | C. Schweiger, M. Cosgrove | Initial Draft for this Needs Assessment v0.01. |
| Draft v0.02 | 01/21/2026 | C. Schweiger, M. Cosgrove, P. Okunieff | Quality control review |
| Draft v1.0 | 03/04/2026 | C. Schweiger, M. Cosgrove, P. Okunieff | Draft addressing feedback from the RSD subcommittee. |

## List of Tables

[Table 1. Stakeholders and Roles/Responsibilities](#_Ref219839648)

[Table 2. Acronyms and Abbreviations](#_Ref219828222)

## List of Figures

[Figure 1. Reservation, Scheduling, and Dispatching within the Steps](#_Ref111618528)

## Executive Summary

Longstanding challenges in reservations, scheduling, and dispatching (RSD) reflecting the continued use of proprietary systems and limited standardization or open-source development. Although agencies often describe their operational processes as unique, the core functions of RSD are similar across providers. These gaps contribute to fragmented data, inefficiencies in service delivery, and barriers to interoperability across demand‑responsive services. Overall, delivering efficient demand-responsive transit services is impeded by the lack of consistent standards in RSD. In addition to the use of proprietary software, etc., the absence of a single set of standards to support interoperability is a considerable factor. As service delivery costs continue to rise, transit agencies face increasing financial challenges. The transit industry needs to prioritize RSD standards as a way to improve efficiency and curtail growth in operating costs.

The purpose of this needs assessment is to further examine gaps and discrepancies associated with existing RSD operations and characterizations for demand-responsive services (since these gaps and discrepancies were identified in a prior phase of this project), to characterize the roles and responsibilities of the broad range of stakeholders involved, and to identify the stakeholder needs regarding RSD standardization. In the Needs Assessment effort, stakeholders identified needs related to reservation flexibility, real-time information, system interoperability, accessibility, safety, data exchange, customer support, scheduling optimization, multilingual access, and standardized governance processes. Additional needs were documented from customer, agency, broker, and accessibility perspectives, reflecting the operational and technological considerations present across demand-responsive services.

This *RSD* *Needs Assessment* document will inform you about the development of a *Concept of Operations* (ConOps). The ConOps will frame the overall system and set a technical course for the RSD standards development. Using plain, non-technical language, the ConOps will also describe users’ needs. It will also document the system’s characteristics and the user’s needs in a manner that can be verified by users and within which users can state their desires, visions, and expectations. The ConOps will be informed by stakeholder groups, peer review, and a document walk through to validate that the overall system meets stakeholder expectations and required functions.

<span id="section-1"></span>

## 1 Introduction and Background

<span id="section-1-1"></span>

### 1.1 Project Purpose

The United States Department of Transportation (USDOT) and Institute of Transportation Engineers (ITE), a Community of Transportation Professionals and their standards development partners, have worked on Intelligent Transportation Systems (ITS) standards since the inception of the ITS Standards Program over 20 years ago. In recent years traditional ITS technologies have been a key enabler supporting the integration of multimodal and all access forms of transportation with more established forms of public-sector transportation. Multimodal for All Travelers (MAT) use cases and systems tend to incorporate a wide range of transportation options – vehicles, walking, bicycling, e-scooters, assistive devices, and other, which tend to utilize the roadways and public ways (i.e., sidewalks) but in a manner that could expose travelers to greater vulnerabilities. Additionally, ensuring that the security needs of travelers are addressed in both standards and ITS deployments. USDOT previously had a MAT Standards project that produced a MAT Standards and Cybersecurity Coordination Plan which this project is expected to build on. This project is to define and implement critical activities to better address ongoing convergence of ITS technologies with multimodal and All Travelers and the future integration of new innovative forms of MAT.

MAT unifies a wide range of transportation options – vehicles, walking, bicycling, e-scooters, assistive devices, and others, which tend to utilize the roadways and public rights of way (i.e., sidewalks) but in a manner that could expose travelers to greater vulnerabilities. Additionally, ensuring that the security needs of travelers are addressed in both standards and ITS deployments. USDOT previously had a MAT Standards project that produced a MAT Standards and Cybersecurity Coordination Plan which this project is expected to build on \[MATSA Roadmap\]. This project is to define and implement critical activities to better address ongoing convergence of ITS technologies with MAT and the future integration of new innovative forms of MAT.

The objective of this project is to continue the work related to reservations, scheduling and dispatching (RSD) for demand-responsive services, started under the MAT Standards project, to address, plan for, and execute development of the near-term necessary standards with a focus on ensuring appropriate interoperability to make MAT experience seamless and secure for users.

<span id="section-1-2"></span>

### 1.2 Purpose and Scope of Assessment

Reservations, scheduling, and dispatching (RSD) systems and related standards are used to provide demand-responsive services. These are systems for transporting individuals, including through the provision of designated public transportation service by public entities and of transportation service by private entities, including but not limited to specified public transportation service, which is not a fixed route system \[49 CFR Part 37, Section 37.3\]. As described in the Federal Transit Administration (FTA) Americans with Disabilities Act (ADA) Circular, demand responsive systems encompass a wide variety of service types, including traditional dial-a-ride service, taxi subsidy service, vanpool service, route deviation service, and complementary paratransit.

An RSD technology system typically includes three major functions:

- **Reservations**: a customer reserves a trip by contacting the agency providing the service, or by using the agency’s RSD system directly.

- **Scheduling**: the RSD system matches the trip to the time, origin/destination, vehicle type (and other requirements such as child car seat, luggage storage, or a personal care attendant \[PCA\]) needed for providing the trip.

- **Dispatching**: the agency uses the RSD system to assist in dispatching vehicles to pickup and dropoff customers.

The underlying database in RSD software systems acts as the central repository for the data that enables, optimizes, and records all aspects of demand-responsive transportation. It manages this data which is necessary for RSD systems including client/customer data and characteristics, vehicle operator data and vehicle data. This data is critical for RSD systems to be used in real-time to perform the aforementioned functions.

Key roles of this database include the following:

- **Centralized Data Management:** It stores comprehensive, up-to-the-minute information on passengers (eligibility, mobility aids, frequently used pickup and dropoff addresses), vehicles, vehicle operators, and funding sources.

- **Real-Time Optimization (Continuous Dynamic Optimization): RSD** systems use database-backed algorithms to instantly re-optimize routes based on new bookings, cancellations, or traffic delays, ensuring high efficiency and on-time performance.

- **Trip Matching and Scheduling:** It links passenger trip requests (time, date, destination) with available vehicles, automatically clustering trips to maximize shared rides.

- **Regulatory Compliance and Reporting:** The database maintains detailed audit logs to meet American with Disabilities Act (ADA) requirements, Federal Transit Administration (FTA) reporting, and other compliance needs, reducing manual data entry.

- **Operational Visibility:** It provides the ability to report on various aspects of demand-responsive services and to calculate key metrics such as on-time performance, revenue miles, cost per trip, and number of no-shows, supporting data-informed decision-making.

- **Integration with Geographic Information Systems (GIS) and Automatic Vehicle Location (AVL):** This database interacts with GIS, and technology such as AVL and on-board mobile data terminals (MDT) to receive real-time vehicle location data and send electronic manifests to vehicle operators.

It is important to recognize that the contents of this database are local, and can be initially populated in one of two ways. If the RSD system is being deployed without there being an earlier RSD system in-place, the data must be manually entered. If there is a prior RSD system, typically the existing database is converted by the new RSD system vendor to the new database and its required format needed by the new RSD system. Often, the RSD system vendor will develop a list of fields that will be converted from the existing databases to the new database. (This development often includes the logic required to populate fields in the new database that have no match in the old database.)

Services that require RSD functions include demand-responsive and on-demand services including but not limited to microtransit. These services are defined as follows:

- **Demand-Response Service**: Any system of transporting individuals, including the provision of designated public transportation service by public entities and the provision of transportation service by private entities, including but not limited to specified public transportation service, which is not a fixed route system \[49 CFR Part 37, Section 37.3\]. Also commonly referred to as demand response system. As described in the FTA ADA Circular, demand responsive systems encompass a wide variety of service types, including traditional dial-a-ride service, taxi subsidy service, vanpool service, route deviation service, and complementary paratransit \[RSD Glossary\].

- **On-Demand Service**: A concept envisioning an interconnected and coordinated mobility ecosystem to meet the needs of all users by providing the safe, reliable, and efficient movement of travelers and goods. This service offers users personalized mobility and goods delivery options upon request, matched with coordinated network strategies of service providers and operations managers. This is based on the principle that transportation is a commodity where options have distinguishable values \[RSD Glossary\].

- **Microtransit**: A technology-enabled transit service that typically uses shuttles or vans to provide pooled on-demand transportation with dynamic routing. Typically, microtransit services are operated by or provided on behalf of a government entity or nonprofit organization but privately operated microtransit programs may also exist. Variations could include fixed schedules and routes and larger or smaller vehicles \[RSD Glossary\].

[**Figure 1**](#_Ref111618528) presents a typical process for RSD services. Please note that this Needs Assessment does not include the payment portion of the process. The database described above is used and managed throughout this process.

<img src="media/image20.png" style="max-width:100%;height:auto" alt="Timeline Description automatically generated" />

(Source: Transit Cooperative Research Program (TCRP) Report 210)

<span id="_Ref111618528" class="anchor"></span>

**Figure 1. Reservation, Scheduling, and Dispatching within the Steps**

Making a reservation for using a specific mobility service consists of trip booking, management of standing orders or subscription trips, and modifying or cancelling a trip. Another term that is often used as a substitute for reservation is “booking,” which “allows reservation of specific assets for a specific place, time and date,” \[TOMP\].

Scheduling demand-responsive service trips consists of using multiple criteria or parameters to deliver the service using specific vehicles (with specific vehicle operators if necessary based on their capabilities) taking specific routes for public transit service. Criteria/parameters used in scheduling may include the following:

- Actual street network in the service providers’ service areas, including parameters associated with street network segments (e.g., physical barriers, running speed by time of day, and appropriate dwell times for the boarding and alighting of passengers)

- Dwell time

- On-board capacity, including capacity for mobility aids/devices

- Average vehicle speed profile for street segments

- Grouping based on geographic location of origin and destination of trips

- Avoidance of street segments with detours/road closures

- Accessibility needs such as the need for a lift/ramp-equipped vehicle

Scheduling must set priority levels on all ADA complementary paratransit trips, which require higher service standards. Scheduling for paratransit or demand-responsive transit trips includes the generation of daily manifests for each run, indicating pull-in and pullout times, the projected arrival time of a vehicle at each pickup and drop-off location, and listing the trip events in chronological order.

When creating a daily manifest, scheduling must consider any vehicle assignment restrictions. For example, certain vehicles can provide only a specific type of trip (e.g., buses with wheelchair ramps/lifts). Dispatching “refers to an operations management function which involves assigning vehicle, tracking fleet location, managing schedule adherence, managing trip manifests and other operational functions,” \[HIRTA ConOps, p. 4\]. Dispatching consists of multiple functions, particularly when it is done for public transit service \[EDT\], and every transit agency does not dispatch service in the same way. In the dispatching use case, the following high-level dispatch functions are considered:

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

Please note that as this MAT Standards project continues (please see [Section 3](#section-3) for Next Steps), we are incorporating, as appropriate, output from the current Transit Data Interoperability project being conducted by ITS America for the Federal Transit Administration (FTA). The purpose of the FTA project is to develop a national roadmap for transit data interoperability in the United States. ITE will review output and deliverables from this project to:

- Identify areas of useful integration with the MAT Standards project and areas of overlap;

- Identify gaps beyond those identified in the prior phase of the MAT Standards project that are most important to recognize and address;

- Recognize activities that the FTA project identifies for potential future USDOT programs;

- Identify the “pain” points or points of friction that are hindering “The Complete Trip” that can be removed through the development of MAT standards; and

- Identify actions that USDOT could take in the future to ensure a clear path forward toward transit data interoperability.

<span id="section-2"></span>

## 2 Problem Definition and Analysis

<span id="section-2-1"></span>

### 2.1 Identification of Current Conditions/Issues

The existing issues associated with RSD standards gaps and discrepancies are listed below, and identified through the *Multimodal and Accessible White Paper on Reservations, Scheduling, and Dispatching* \[MAT White Paper\]:

- **Proprietary Systems**: The use of different proprietary systems for RSD limits the development and adoption of standardized RSD processes, resulting in inconsistent and fragmented data across agencies.

- **Limited Deployment of Open-Source Software**: While some open-source software products like RideSheet and RidePilot include RSD functionality, their deployment is limited to a small number of agencies, restricting widespread standardization.

- **Low Priority in Transit Industry**: Standardizing RSD functionality has not been a priority for the transit industry, despite its importance for efficient operations.

- **Unique Agency Processes**: Many transit agencies claim to have unique methods for reservations, scheduling, and dispatching, which complicates the creation of universal standards even though the basic functionality is similar across agencies.

- **Lack of Governance**: Efforts to standardize RSD processes are being conducted by nontraditional standards development organizations (SDOs) (a.k.a. Community Standards Development Organizations (CSDOs)) like MobilityData and California Integrated Travel Project (Cal-ITP), which face challenges in securing consistent funding and industry support.

- **Missing or Non-Harmonized Standards**: There is a lack of comprehensive standards or specifications governing essential RSD processes, such as reservations, scheduling, and dispatching, which are critical for transit operations. Also, existing RSD standards have not been harmonized.

- **Vendor Prioritization**: Vendors have not prioritized the inclusion of standards or specifications like the Transactional Data Specifications (TDS) in their product roadmaps, which hinders the adoption of these standards or specifications. This makes it challenging to widely deploy RSD systems across multiple agencies in a region since it will be difficult to exchange data among agencies. (One approach to addressing this issue is to ensure that RSD procurement specifications are used in the demand-response transit industry. These specifications act as the foundational, legally-binding, technical and functional requirements that define the performance, management, and operational standards for vehicles, technology, and services. They are crucial for ensuring that RSD software enables efficient scheduling, and services comply with federal, state, and local regulations while maximizing operational efficiency.)

- **Lack of Funding**: There is a significant lack of funding to complete the development and demonstration of RSD standards that are currently in progress, such as general on-demand feed specification (GOFS). This has led to the delay in or non-completion of several standardization efforts.

These issues collectively contribute to the fragmentation and inefficiency in RSD systems across the transit industry.

<span id="section-2-2"></span>

### 2.2 Stakeholder Identification and Characterization

[**Table 1**](#_Ref219839648) identifies all agencies and groups with a vested interest in the project, as well as their roles, responsibilities, and current operational scenarios.

<table>
<caption><p><span id="_Ref219839648" class="anchor"></span>Table 1. Stakeholders and Roles/Responsibilities</p></caption>
<colgroup>
<col style="width: 23%" />
<col style="width: 57%" />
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
<td><p>n/a</p></td>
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
<td><p>n/a</p></td>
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
<td><p>n/a</p></td>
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
<td><p>n/a</p></td>
</tr>
<tr>
<td><p>Technology Vendor/ Developer</p></td>
<td><p>A technology vendor/developer designs, develops and deploys software, assistive technologies, and infrastructure for transportation systems. Further, they create and integrate platforms for transit operations and management, including demand-response scheduling and dispatching software using relevant data standards.</p></td>
<td><p>n/a</p></td>
</tr>
<tr>
<td><p>Vehicle Operator</p></td>
<td><p>A vehicle operator (also referred to as a public transportation operator or vehicle operator) is an individual responsible for the safe and efficient transportation of passengers using a transit vehicle. Key responsibilities include: Operating the vehicle safely and efficiently along designated routes and schedules; Collecting fares and managing farebox transactions; Assisting passengers, including those with disabilities, with boarding and alighting, in accordance with regulations like the ADA; Maintaining a clean and safe environment within the vehicle; Performing pre- and post-trip inspections to ensure the vehicle is in good working order; Reporting any accidents, incidents, or mechanical issues to the appropriate authorities; Providing information to passengers regarding routes, schedules, and transfers; and Communicating effectively with passengers and transit dispatch.</p></td>
<td><p>RSD Glossary, 2.104.</p></td>
</tr>
</tbody>
</table>

<span id="section-2-3"></span>

### 2.3 Stakeholder Needs and Expectations

The process used to identify user needs is provided below. The needs will eventually be used for the concept development and the requirements definition. The key steps that were followed to identify user needs are as follows:

- Reviewed the needs that were identified and developed by RSD stakeholders (through the RSD Subcommittee) prior to and during the development of the RSD Glossary.

- Conducted research about the needs of demand-response transit stakeholders in RSD in the transit industry. This included reviewing user needs that were identified for RSD functions in prior, current, and relevant USDOT ITS JPO projects (e.g., ITS4US projects).

- Used subject matter expertise (e.g., understanding of demand-response transit RSD, operations and business processes) provided by the ITE subject matter experts.

- Incorporated the Final Needs Assessment into the RSD Concept of Operations.

<span id="section-2-3-1"></span>

#### 2.3.1 Stakeholder Needs

From the stakeholders' perspectives, the needs for RSD standards are as follows:

1.  **Need 01: Reservations**:

    1.  **Usability:** All RSD system users need the ability to use this functionality (e.g., it needs to be accessible and usable by persons with disabilities).

    2.  **Advance Notice**: Passengers need the ability to make reservations, for themselves and others, in advance depending on the specific service being reserved (e.g., self-serve, agency, caregiver).

    3.  **Multiple Booking Options**: Agencies need to provide passengers with various methods to make reservations, such as calling or messaging a reservationist or dispatcher, using a mobile application, or using an Internet/online booking system.

    4.  **Recurring Trips**: Passengers need the ability to make and manage subscription/standing order bookings for recurring trips (e.g., every Monday, every third Wednesday).

    5.  **Flexibility**: Passengers need the ability to make same-day or as-soon-as-possible (ASAP) reservations in accordance with the agency’s policies to allow riders to arrange more spontaneous travel than making a reservation one day or more in advance.

    6.  **Special Accommodations:** Information channels that provide reservation services need to offer support for multiple languages for users, ADA, pets, group travel, etc.

    7.  **User Profiles:** Reservations systems need to store rider profile information (e.g., frequently used addresses, preferences, mobility aids, etc.).

    8.  **Fare Reduction:** Agencies need fare reduction programs for underserved populations.

    9.  **Inter-Agency Coordination:** Multiple agencies and organizations need Inter-agency scheduling and payment integration.

    10. **Connecting Multiple Modalities:** Passengers need trip plans that include walking, microtransit, fixed routes, etc.

    11. **Preparedness and Response:** Agencies need to develop disaster preparedness and response as well as traffic incident management and emergency response.

    12. **Energy Considerations:** Passengers need to be able to select carbon reduction and electrification (e.g., charging locations) options.

2.  **Need 02: Scheduling**:

    1.  **Usability:** All RSD system users need the ability to use this functionality (e.g., it needs to be accessible and usable by persons with disabilities).

    2.  **Service Productivity**: Scheduling systems need to be integrated with reservations and optimize resources to balance efficiency with customer convenience.

    3.  **Route Optimization**: Scheduling should attempt to maximize efficiency, reduce operating costs, and improve service quality for all passengers. By leveraging algorithms, scheduling can minimize "deadhead" (e.g., miles traveled without passengers to reach the first pickup), maximize vehicle capacity utilization, ensure timely arrivals, and adapt to real-time changes like traffic or trip cancellations.

    4.  **Service Coordination:** Scheduling activities need to incorporate other service provider resources and assign trips to the appropriate service, consider accounting for the agency’s resources and the availability of other service providers (e.g., taxis, TNCs, and other providers, such as agencies on aging, other transit agencies and other social service agencies).

    5.  **Coordination with Fixed Routes**: If a passenger can use fixed-route services for some trips, scheduling activities need to take the current fixed-route services into account, including the use of paratransit service to act as a feeder to fixed-route services.

    6.  **Technology Integration**: Scheduling activities should incorporate technology that ensures critical scheduling information (including pick-up and drop-off information) can be effectively managed and communicated.

    7.  **Communication:** The system should communicate pickup times/windows and pre-trip and arrival notifications for passengers.

    8.  **Audible Alerts:** Vehicle sound beacons for visually impaired travelers.

    9.  **Cancellation:** The system should incorporate automatic cancellation options (e.g., using interactive voice response (IVR)).

3.  **Need 03: Dispatching**:

    1.  **Usability:** All RSD system users need the ability to use this functionality (e.g., it needs to be accessible and usable by persons with disabilities).

    2.  **Real-Time Communication**: Dispatchers need reliable communication tools (such as voice and data radios, cell phones, tablets, or mobile data terminals (MDTs)) to provide vehicle operators with their manifests and notify them of manifest changes.

    3.  **Service Coordination and Support**: Dispatchers need the ability to manage and coordinate service in real-time, including moving trips from one vehicle to another, or from an agency vehicle to another service provider’s vehicle. This may require that trip details be communicated from one scheduling system to another. These activities rely on access to technology systems, such as automatic vehicle location (AVL) and computer-aided dispatching (CAD), to efficiently and effectively manage vehicles and vehicle operators in real time.

    4.  **Safety Considerations**: Dispatch systems need to ensure safe communication methods, to avoid vehicle operators using on-board devices while they are operating vehicles.

    5.  **Communication**: Estimated time of arrival (ETA) updates, notifications for service disruptions (e.g., weather emergencies), and automated notifications (call/text).

    6.  **Tracking:** Vehicle tracking on maps.

4.  **Need 04: General**:

    1.  **Security and Privacy Considerations**: Systems need to ensure confidentiality, integrity, and availability (CIA) for at-rest and in-transit data at all layers of security including data and communications.

By addressing these needs, RSD standards will lead to improved mobility, enhanced customer satisfaction, and improved demand-responsive transit service effectiveness and efficiency.

<span id="section-2-3-2"></span>

#### 2.3.2 Needs Prioritization/Ranking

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

    2.  **Negotiation Integrity**: Standards for negotiating trip times, ensuring the agency does not force a ride more than one hour before/after the requested time and within the passenger’s feasible travel constraints (e.g., when passenger completes their workday).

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

<span id="section-2-3-3"></span>

#### 2.3.3 Needs Considered but Not Included

Although the list of needs is fairly comprehensive for the RSD domain, a few activities were considered and may appear in the needs list but were excluded from the scope of the RSD systems engineering scope. The needs considered but excluded are:

1.  **Payment**: Payment (e.g., fare, product and commercial/management services) was considered but deemed greater in scope than just RSD. Although payment is referenced in some of the needs, it will not be handled as part of these systems engineering documents.

2.  **Operations**: Though operational activities are initiated by dispatching, and some dispatching provides changes to operations (e.g., cancelled rides, inserting new rides), the details and use cases of operations extend beyond rider services. These services were considered but excluded from the RSD system included in this project.

<span id="section-3"></span>

## 3 Next Steps

The next step is the development of the Concept of Operations (ConOps), which will use the template provided by the USDOT that is based on the Institute of Electrical and Electronic Engineers (IEEE) 1362-1998 – Guide for Information Technology—System Definition—ConOps Document. The ConOps is a foundation document that frames the overall system and sets the technical course for the RSD standards development. Its purpose is to clearly convey a high-level view of the system to be developed in a way that every stakeholder can understand. The ConOps will answer who, what, where, when, why, and how questions about the standards from the viewpoint of each stakeholder.

Per the IEEE standard, the ConOps document will provide:

- A means of describing a user’s needs without having to address the detailed technical issues.

- A mechanism for documenting a system’s characteristics and the user’s needs in a manner that can be verified by users without requiring any technical knowledge.

- A document within which users can state their desires, visions, and expectations.

The ConOps audience will be key stakeholder groups representing their user needs. The system concept will describe technology-independent solutions except where existing systems are used. As a systems integration effort, the ConOps will focus on mitigating standards gaps for all users, and integrating data and provisioning information flows among systems, subsystems, and components.

The stakeholder discussion of user challenges and needs will provide the primary basis of development for the ConOps. The ConOps Walkthrough Briefing Deck will be prepared to guide the review of the ConOps. Upon finalization of the Final ConOps, ITE will present the ConOps in a public webinar.

The ConOps will be developed in accordance with the project Work Breakdown Structure (WBS) documented in the Project Management Plan (PMP).

ITE will conduct a ConOps Walkthrough with the USDOT and the RSD Subcommittee. Walkthroughs are meetings with developers of the document to go through the document’s key elements. The purpose of the ConOps Walkthrough will be to thoroughly review key ConOps sections, including a consolidated list of user needs. ITE will coordinate and schedule ConOps walkthrough with USDOT and the RSD Subcommittee. It is anticipated that the ConOps Walkthrough will be held during two half-day meetings scheduled for March 24 and 25, 2026. Meetings will be held virtually.

The ConOps Walkthrough Briefing Deck will be developed and provided to the RSD Subcommittee at least three to seven days prior to the walkthrough for their review. Instructions for the walkthrough will be provided with the briefing deck to prepare reviewers for the walkthrough.

The ConOps Walkthrough Briefing Deck will be in Microsoft Word format to enable track changes. The briefing deck template will provide space to record RSD Subcommittee agreement or modifications to each ConOps section.

Each section will be thoroughly reviewed prior to moving on to the next section. The modification and redlined markups and agreement will be documented, and the completed workbook will become the ConOps Comment Resolution Report.

Using the concepts for system/standard functionalities and performance criteria established in the ConOps, the functional, performance, interface and data/workflow requirements will be developed and documented in a System Requirements Specification (SyRS). This document will serve as a high-level design guide for the system/standard. Key aspects of our requirements development process will be as follows:

- **Driven by Stakeholder Needs**: requirements must relate back to a unique user need.

- **Requirements Traceability**: requirements must be traceable to a source user need operational scenario, or a parent requirement.

- **Attainability**: requirements will be defined such that those can be realistically met at a defined cost.

- **Unambiguity**: requirement language will be clearly defined, specifically the desired functionalities and performance criteria.

- **Verifiability**: requirement language will be structured to help ensure that each requirement can be demonstrated using a reasonable test procedure.

- **Implementation**: Requirements must define “what” a system will do and not “how.”

- **Allocate-able**: A requirement must be allocated to a particular system/standard component or interface, or organization.

- **Concise**: each requirement shall be complete and concise and shall refer to a need.

- **Consistent**: a requirement shall not duplicate another requirement or introduce any contradiction.

An example requirement statement for a parent/child requirement combination is as follows

- **1.1** The System shall provide a web-based user interface to simultaneously book a standing order/subscription trip through a single request from a customer.

- **1.1.a.** Once the trip is successfully booked, the system shall provide the customer with a 6-character confirmation number for future reference.

- **1.1.b.** If the booking is unsuccessful, the system shall provide the customer with a configurable message.

The identification of business and technical requirements will be built holistically from the ConOps. The requirements will focus on the following core aspects: functional definition, usability, interface and integration; and data management. These requirements will be developed by individual functional categories or modules such as reservations, scheduling, and dispatching.

The SyRS will be composed of several types of requirements including:

- **Functional Requirements**: Functional requirements will define what individual components of the system/standard will deliver to meet the identified use cases and operational scenarios. This section will stipulate requirements as they relate to software functions used by transit agency staff, customers and Stakeholders, and communication components to facilitate data exchange among Stakeholders, and between vehicles and mobility service providers’ control centers. Requirements will include all necessary aspects such as user interaction, data exchange, data processing, quality control, safety, and security.

- **Interface Requirements**: The critical functionalities of demand-responsive transit service as they relate to the Stakeholders will be included. Gathering information related to required interfaces is an important aspect of ConOps development.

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

Please note that in the efforts conducted prior to the requirements development process, the study team developed a broad transit industry stakeholder list and has been communicating with these stakeholders throughout the MAT project. The communication has been done via virtual meetings and email communication and has encouraged the stakeholders to engage with the project team and provide comments on our deliverables throughout the project. Stakeholders that are included in our list of stakeholders include the American Public Transportation Association (APTA), the Community Transportation Association of America (CTAA), the American Association of State Highway and Transportation Officials (AASHTO) Council on Public Transportation, the Intelligent Transportation Society of America (ITS America), and the National Rural Transit Assistance Program (RTAP). The study team is in the process of engaging with stakeholders from local DRT providers, State Departments of Transportation (DOTs), and state transit associations.

## Appendix A – Acronyms and Abbreviations

[**Table 2**](#_Ref219828222) defines the acronyms and abbreviations present throughout this document.

<span id="_Ref219828222" class="anchor"></span>

**Table 2. Acronyms and Abbreviations**

| Acronyms and Abbreviations | Definitions |
|----|----|
| ADA | Americans with Disabilities Act |
| AVL | Automatic vehicle location |
| CAD | Computer-aided dispatch |
| Cal-ITP | California Integrated Travel Project |
| ConOps | Concept of Operations |
| CSDO | Community Standards Development Organization |
| DOT | Department of Transportation |
| ETA | Estimated time of Arrival |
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

\[TCRP Report 210\] Roger Teal, et al. ***Development of Transactional Data Specifications for Demand-Responsive Transportation***, prepared for Transportation Research Board, Transit Cooperative Research Program (TCRP) Research Report 210, Project G-16, © 2020 National Academy of Sciences.

\[TOMP\] *Blueprint for an Application Programming Interface (API) from Transport Operator to MaaS Provider*, Version Dragonfly (1.2), 30-09-2020, https://dutchmobilityinnovations.com/fileattachment?file=0HTF4lMkS2Zn11qtOi49kg%3D%3D&v=1&zip=true&isDownload=true.

\[HIRTA ConOps\] Santosh Mishra, et al. *Phase 1 Concept of Operations (ConOps): Heart of Iowa Regional Transit Agency ITS4US Deployment Project*, prepared for USDOT ITS JPO, August 4, 2021, Report No. FHWA-JPO-21-859.

\[EDT\] “Extra-Help Transit Dispatcher Job Description,” El Dorado Transit, https://eldoradotransit.com/jobs/extra-help-transit-dispatcher-filing-date-ongoing/.

\[MAT White Paper\] *Multimodal and Accessible White Paper on Reservations, Scheduling, and Dispatching*, prepared for ITE and USDOT, July 2023, https://www.ite.org/ITEORG/assets/File/Multimodal%20and%20Accessible%20White%20Papers%20for%20RSD_FINAL_2023-07-21.pdf.

\[MATSA Roadmap\] *Roadmap for Multimodal and Accessible Travel Standardization Work Multimodal and Accessible Travel Standards Assessment*, prepared for USDOT ITS JPO, February 16, 2021, Report No. FHWA-JPO-21-845, https://rosap.ntl.bts.gov/view/dot/58673/dot_58673_DS1.pdf.

\[RSD Glossary\] *Reservations, Scheduling, and Dispatch (RSD) Glossary*, prepared and approved by ITE Standards Coordination Committee and RSD subcommittee, approved 8 October 2025. Not Yet Published.
