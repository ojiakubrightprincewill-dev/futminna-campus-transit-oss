# Business Model and Sustainability Plan

## Project Overview

**Project name:** FUTMINNA Campus Transit OSS  
**Repository name:** `futminna-campus-transit-oss`

FUTMINNA Campus Transit is an open-source campus shuttle tracking API and mobile client. Its purpose is to make campus transportation information easier to access by helping students and other authorised users view shuttle routes, obtain location updates where available, and make better travel decisions.

The project is designed for the Nigerian university environment, where affordability, reliable internet access, device limitations, transport coordination, and long-term maintenance are important considerations.

## 1. Business Model One: Open-Core

Under the Open-Core model, the core version of the software is released as open source. Anyone can inspect, use, modify, and contribute to the core project under its chosen open-source licence. More advanced or enterprise-focused features are offered commercially.

Possible free core features include:
- Viewing available shuttle routes and stops.
- Basic shuttle location and arrival information, where tracking devices and connectivity are available.
- Basic route and service information through the API and mobile client.
- Community bug reports, documentation, and contributions.

Possible paid features include:
- Single sign-on (SSO) for institutional accounts.
- Advanced audit logs and administrative reports.
- High-availability deployment and backup services.
- Advanced fleet analytics and integration with university systems.
- Priority technical support and service-level agreements.

### Advantages of Open-Core

1. The open-source core allows universities and developers to inspect and improve the software.
2. Paid advanced features can create income for continued development.
3. Universities can begin with the basic version and purchase additional services when needed.
4. Community contributions can improve quality and encourage wider adoption.

### Disadvantages of Open-Core

1. The boundary between free and paid features must be clearly explained.
2. Some users may feel that important functionality is being withheld.
3. Maintaining separate community and commercial features can increase development work.
4. Revenue may be limited if institutions do not need or cannot afford the paid features.

## 2. Business Model Two: Managed SaaS

Under the Managed Software-as-a-Service (SaaS) model, the software can remain open source while a provider earns revenue by hosting, operating, maintaining, and supporting it for institutions.

Instead of installing and managing the entire system themselves, universities pay for a managed service. The provider handles server infrastructure, updates, backups, monitoring, and technical support.

Possible services include:
- Hosting the shuttle tracking API and database.
- Maintaining the mobile and web services.
- Monitoring system availability and performance.
- Providing backups and recovery support.
- Training university transport staff.
- Customising the platform and integrating it with institutional systems.
- Providing agreed support response times.

### Advantages of Managed SaaS

1. Universities do not need to maintain all the technical infrastructure themselves.
2. The provider can earn recurring income through institutional subscriptions.
3. Updates, backups, monitoring, and maintenance can be handled centrally.
4. Universities can receive technical support and training.
5. A common hosted service can make deployment easier for institutions with limited technical staff.

### Disadvantages of Managed SaaS

1. Hosting, data storage, and internet connectivity create continuing operating costs.
2. Universities may be concerned about placing operational data with an external provider.
3. Poor internet connectivity can affect access to a cloud-hosted service.
4. Some institutions may prefer to host the system on their own infrastructure.
5. The provider must maintain strong security, privacy, backups, and service availability.

## 3. Comparison of the Two Models

| Criteria | Open-Core | Managed SaaS |
|---|---|---|
| Main source of income | Paid advanced features and enterprise licences or services | Hosting subscriptions, maintenance, support, and customisation |
| Basic software access | Core features are open source | Software can remain open source; managed hosting is paid |
| University technical responsibility | Institution may manage its own installation | Provider manages hosting and operations |
| Recurring costs | Depends on hosting and paid feature needs | Regular hosting and service costs |
| Control | Institutions can operate their own copy of the open core | Provider operates the hosted service, subject to the service agreement |
| Main challenge | Deciding which features are free and which are paid | Maintaining reliable and secure hosting |

## 4. Suitability for Nigerian Universities

Both models can work in Nigerian universities, but institutions have different budgets, infrastructure, internet access, and technical capacity.

Open-Core is useful where a university has developers or an ICT unit capable of installing and maintaining software. It allows the institution to inspect the code, adapt the system, and avoid depending entirely on one service provider. However, the institution must provide people and resources to operate it.

Managed SaaS is useful where a university wants a ready-to-use service without managing all the servers and software updates. It can reduce the technical burden on the university, but recurring subscription costs and dependable internet access must be considered.

A suitable deployment should also consider:
- Affordable subscription levels for public universities.
- Mobile-friendly design and low-data usage.
- Clear procedures for reporting inaccurate shuttle information.
- Data minimisation and protection of users' location information.
- Backup and recovery arrangements.
- Options for institutions with limited or unreliable internet access.

## 5. Recommended Model

The recommended approach is a **Managed SaaS model built around an open-source core**.

This approach combines the transparency and collaborative benefits of open source with the practical convenience of managed hosting. The core API and mobile client can be made available to the community, while universities that need convenience can pay for hosting, maintenance, support, training, and custom integrations.

This hybrid approach is suitable because:
1. Universities with capable ICT departments can deploy and manage the open-source version themselves.
2. Universities with fewer technical resources can subscribe to the managed service.
3. Recurring service income can support maintenance, security updates, hosting, and developer time.
4. The project can grow through contributions from students, developers, and institutions.
5. Institutions can choose a deployment option that matches their budgets and technical capacity.

The project should offer transparent pricing and avoid making essential safety-related transport information unnecessarily expensive.

## 6. Revenue Generation and Sustainability

The project can generate income through several channels:

- **Institutional subscriptions:** Universities pay an agreed fee for managed hosting and maintenance.
- **Technical support:** Institutions pay for priority support and agreed response times.
- **Training:** The project team provides training for ICT staff, transport administrators, and shuttle operators.
- **Customisation:** Institutions pay for approved integrations, reports, or features developed for their needs.
- **Deployment services:** The team charges for installation, configuration, migration, and setup.
- **Optional advanced services:** Institutions may pay for additional analytics, audit reporting, or high-availability arrangements.

Revenue should be reinvested in server costs, backups, security reviews, documentation, testing, and continued software development. The project should also encourage community contributions so that progress does not depend on paid staff alone.

## 7. Intellectual Property Protection and Community Trust

The project should select and clearly publish an appropriate open-source licence. The licence should explain how people may use, study, modify, and redistribute the code. The project must not claim that software is open source unless the chosen licence meets the recognised open-source requirements.

To protect intellectual property and maintain trust:
- Keep copyright notices and licence information in the repository.
- Require contributors to confirm that they have the right to submit their contributions.
- Do not copy third-party code, images, or libraries without checking their licences and attribution requirements.
- Keep trademarks, project branding, and official university identity separate from the software licence where necessary.
- Publish clear terms for any separately licensed commercial components.
- Explain which features and services are free and which require payment.
- Keep the open-source core available under its published licence.
- Protect user information through appropriate access controls, secure storage, and data-minimisation practices.

A suitable licence should be selected after considering how the project will be used and distributed. For example, a permissive licence such as MIT may encourage broad reuse, while a copyleft licence may require distributed derivative works to share their source under the licence's terms. Legal or institutional guidance should be obtained before making a final licensing decision.

Community trust is strengthened when the project is transparent about its roadmap, pricing, security practices, governance, and commercial activities. Paid services should add convenience and support without misleading users about their rights to the open-source code.

## 8. Conclusion

The Open-Core and Managed SaaS models both offer ways to sustain the FUTMINNA Campus Transit project. Open-Core provides an open foundation with optional paid capabilities, while Managed SaaS earns income from hosting, maintenance, and support.

A Managed SaaS service built around an open-source core is recommended because it gives Nigerian universities deployment flexibility while creating recurring revenue to support the project. With transparent licensing, responsible data protection, affordable pricing, and active community governance, the project can remain useful and sustainable over time.
