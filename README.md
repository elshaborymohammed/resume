<div align="center">

# Mohammed Elshaboury

**Technical Lead &nbsp;|&nbsp; Software Architect**

Distributed Systems · Event-Driven Microservices · Cloud-Native Platforms · Applied AI/ML

[LinkedIn](https://www.linkedin.com/in/elshaborymohammed) &nbsp;·&nbsp; [GitHub](https://github.com/elshaborymohammed) &nbsp;·&nbsp; [Web Resume](https://elshaborymohammed.github.io/resume/) &nbsp;·&nbsp; Egypt

</div>

---

## Professional Summary

Technical Lead and Software Architect with **13+ years of experience** designing, building, and scaling distributed, high-performance systems. Combines deep backend engineering expertise in **Spring Boot, Apache Kafka, and Kubernetes** with hands-on technical leadership: setting architectural direction, governing engineering standards, and mentoring engineers toward senior-level ownership.

Specializes in **event-driven microservices**, **cloud-native infrastructure**, and the disciplined application of **Clean Architecture** and **Domain-Driven Design** to reduce technical debt and accelerate delivery. Currently extending this foundation into **applied AI/ML**, with recent specialization in deep learning and generative models.

---

## Core Competencies

| Area | Skills |
|---|---|
| **Architecture & Design** | Software Architecture, Distributed Systems, Microservices, Event-Driven Architecture, Domain-Driven Design, Clean Architecture, CQRS, SOLID |
| **Backend** | Java, Spring Boot, REST APIs, Apache Kafka, Apache Ignite, Apache APISIX |
| **Data** | PostgreSQL, MySQL, Elasticsearch, SQLite, SQL & NoSQL |
| **Cloud & DevOps** | Kubernetes, Docker, AWS, CI/CD, Grafana Stack, Git |
| **Quality** | Test-Driven Development, JUnit, Mockito, Testcontainers, Clean Code |
| **AI / ML** | PyTorch, TensorFlow, Deep Learning, NLP, Generative Adversarial Networks |
| **Mobile** | Native Android, SQLite, background services, GPS tracking |
| **Ways of Working** | Agile delivery, technical mentorship, design reviews, requirements engineering |

---

## Professional Experience

### Tech Lead Software Engineer
**Solutions by STC** · Cairo, Egypt · *May 2022 – Dec 2025*

- **Technical leadership:** As Tech Lead, owned sprint planning, code reviews, and technical mentorship while setting architectural direction across the microservices platform.
- **Event-driven architecture:** Architected a microservices ecosystem on Spring Boot and Apache Kafka, replacing synchronous REST communication with event-driven data streaming. This markedly improved system availability and enabled near-real-time data flow across distributed nodes.
- **Cloud-native migration:** Guided the migration to a fully containerized platform on Kubernetes and Docker, substantially improving resource utilization and resilience under production load.
- **Low-latency data access:** Engineered an in-memory data access layer with Apache Ignite, fronted by Apache APISIX as the cloud-native API gateway, significantly reducing direct database load for high-frequency reads.
- **Engineering excellence:** Established CI/CD practices and led design reviews, shortening the path from commit to production and increasing release cadence.

<sub>**Stack:** Java · Spring Boot · Apache Kafka · Kubernetes · Docker · Apache Ignite · Apache APISIX · CI/CD</sub>

### Senior Software Engineer
**Fillflix GmbH** · Cairo, Egypt · *Dec 2020 – Apr 2022*

- **Scalability:** Implemented the CQRS pattern to decouple read and write workloads across high-traffic microservices, substantially improving scalability under concurrent load.
- **Engineering standards:** Partnered with the Architecture team to evaluate emerging technologies and define backend engineering standards adopted across the Java codebase.
- **Data strategy:** Designed a hybrid persistence model pairing Elasticsearch for high-performance full-text search with MySQL for ACID-compliant transactions, markedly improving retrieval speed while preserving data consistency.
- **Modernization:** Refactored legacy architecture by identifying performance bottlenecks and introducing modular improvements, increasing system capacity and simplifying the integration of new features.
- **Product alignment:** Translated business requirements into technical specifications, bridging product strategy and engineering execution.

<sub>**Stack:** Java · Spring Boot · Microservices · CQRS · Elasticsearch · MySQL</sub>

### Senior Software Engineer
**Over Coffee Solutions** · 6th of October, Egypt · *Sep 2019 – Jun 2020*

- Contributed to the design and development of Android applications, applying prior mobile engineering experience to a new product domain.
- Collaborated with product and backend teams to scope technical requirements and deliver features aligned with business priorities.
- Applied structured testing and debugging practices to maintain application stability across releases.

<sub>**Stack:** Android · Java</sub>

### Senior Software Engineer
**ITSmart** · Giza, Egypt · *Jan 2017 – Aug 2019*

- Designed and delivered native Android applications end to end, from SQLite schema through backend integration to UI, for consumer-facing products.
- Built multi-threaded integrations with backend REST services, including wrapper classes and data-staging layers for reliable client-server communication.
- Delivered a background location-tracking service integrated into production logistics applications.
- Analyzed performance and capacity constraints and implemented improvements to efficiency and availability.
- Translated business requirements into functional and technical specifications aligned with product goals.

<sub>**Stack:** Android · Java · SQLite · REST · GPS tracking</sub>

### Senior Software Engineer
**Alawael** · Egypt · *Jun 2015 – Dec 2016*

- Owned the full software development lifecycle for internal business applications: requirements analysis, development, testing, deployment, and post-release enhancement.
- Translated business requirements into technical specifications and delivered the corresponding solutions.
- Investigated and improved the performance of existing systems.

### Software Engineer
**Alawael** · Egypt · *Jun 2014 – May 2015*

- Conducted structured QA, including UI validation, edge-case testing, and debugging, prior to each release.
- Built claims-documentation features supporting core business workflows.

### Software Engineer
**Overload** · Egypt · *May 2012 – May 2014*

- Developed web-based commerce applications using Java, JSP, Servlets, SQL, HTML, and CSS.
- Diagnosed and resolved production issues in .NET applications and led handover sessions covering system configuration, source code, and deployment procedures.

<sub>**Stack:** Java · JSP · Servlets · SQL · .NET</sub>

---

## Selected Projects

**[Saudi Esports Federation Platform](https://saudiesports.sa)** · *Solutions by STC*
The Saudi Esports Federation's official digital platform, which brings the federation's services for clubs, teams, players, and stakeholders online. It runs on a Spring Boot microservices backend covering user and organization accounts, team and club registration and management, the SEF Awards program, and an incident and disciplinary case-management workflow (case filing, legal representatives, deliberation sessions, and a full audit trail). Shared services handle document management, scheduled jobs, reporting, and OTP verification with email and SMS notifications. Services communicate over REST and Apache Kafka, and their relational schemas are versioned with Liquibase.

**Security Operations Platform** · *Jul 2022 – Present*
A multi-tenant security operations platform that detects and tracks security incidents such as DDoS attacks and other threats. Each tenant gets an isolated view of its own security posture. The platform turns incoming security data into events, raises alarms when threats are detected, and produces incident reports so security teams can monitor, investigate, and respond quickly.

**Fillflix** · *Dec 2020 – May 2022*
An end-to-end B2B freight logistics platform that digitizes day-to-day operations for carrier companies and self-employed carriers. It brings the full carrier workflow into a single subscription-based product:
- **Load marketplace & bidding:** carriers discover loads, submit competitive bids, and manage the load lifecycle from award to delivery.
- **Fleet & driver operations:** centralized management of vehicles and drivers, including assignment of drivers to loads.
- **Real-time visibility:** live GPS tracking and integrated navigation give dispatchers and drivers a shared, up-to-date view of every shipment.
- **Subscription model:** tiered access to platform services for businesses of different sizes.

Under the hood, the platform runs on high-traffic Java microservices that use CQRS to separate read and write workloads, with Elasticsearch powering fast search and MySQL guaranteeing transactional consistency.

**Logistics & GPS Tracking**
- **[Masarat GPS Tracking](https://play.google.com/store/apps/details?id=com.masarategy)**: real-time tracking of all driver locations.
- **Jiibli Driver**: real-time GPS tracking used to assign drivers to package deliveries.
- **[Jiibli Naql](https://play.google.com/store/apps/details?id=com.itsmart.jiiblinaql)** and **Jiibli Market**

**Commerce & Marketplaces**
- **[Ratbli](https://play.google.com/store/apps/details?id=com.itsmart.partyuser)**: e-commerce platform facilitating communication between clients and providers.
- **[Ratbli Provider](https://play.google.com/store/apps/details?id=com.itsmart.partyvendor)**: real-time tracking of order requests and their status.
- **Gulf Recruiter**: recruitment platform matching employers with candidates by skills, experience, and projects.
- **AlGharafa Sporting Club**

**Enterprise & Financial Systems**
- **Financial System**: integrated ERP covering accounting, variable cost centers, cheque management, inventory, production, sales, purchasing, HR, and reporting.
- **Crystal Financial**: financial system with cost centers, cheque management, and accounting reports.

---

## Certifications & Professional Development

| Credential | Issuer | Completed |
|---|---|---|
| [Software Architecture Fundamentals](https://www.credly.com/badges/88701cb9-09e9-4edd-b6c7-2bd5911b2dc1/linked_in_profile) | O'Reilly | Aug 2026 |
| [DDD Distilled](https://www.credly.com/badges/f01217db-c173-405f-a259-9adaa3d086f5/linked_in_profile) | O'Reilly | Jul 2026 |
| [Generative Adversarial Networks (GANs) Specialization](https://www.coursera.org/account/accomplishments/specialization/6HKRZ6UQ62YF) | Coursera | Apr 2026 |
| [PyTorch for Deep Learning Specialization](https://www.coursera.org/account/accomplishments/specialization/ER7HG8QE7XP2) | Coursera | Feb 2026 |
| [Natural Language Processing Specialization](https://www.coursera.org/account/accomplishments/specialization/certificate/8YNKQNCS49BB) | Coursera | Oct 2020 |
| [TensorFlow in Practice Specialization](https://www.coursera.org/account/accomplishments/specialization/certificate/4TS8NYMXZ7C7) | Coursera | Aug 2020 |
| [Deep Learning Specialization](https://www.coursera.org/account/accomplishments/specialization/certificate/H872Z6FSWEG6) | Coursera | Jul 2020 |
| Become an AI and Machine Learning Specialist: Part I | LinkedIn Learning | Aug 2018 |

---

## Education

**Bachelor of Science in Mathematics and Computer Science**
Faculty of Science, Port Said University · Port Said, Egypt · *2008 – 2012*

Relevant coursework: Data Structures and Algorithms, Object-Oriented Programming, Compilers, Automata Theory, Logic Programming, System Analysis, Artificial Intelligence, Mathematics.

---

## Languages

**Arabic:** Native &nbsp;·&nbsp; **English:** Professional proficiency (C1; writing B2)

---

<div align="center">
<sub>For opportunities and collaboration, connect on <a href="https://www.linkedin.com/in/elshaborymohammed">LinkedIn</a>.</sub>
</div>
