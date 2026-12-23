+++
title = "CV"
seoTitle = "CV: Senior Cloud & Platform Architect"
description = "CV for Tommy Eriksen, Senior Cloud & Platform Architect: 25 years in IT, platform ownership in banking and pharma, AI agents with guardrails."
url = "/about/cv/"
+++

# Tommy Eriksen

**Senior Cloud & Platform Architect | Platform Product Owner | Direction and architecture that land in production**

Gørlev / Copenhagen area, Denmark · [t@tommyeriksen.dk](mailto:t@tommyeriksen.dk) · [linkedin.com/in/toeriksen](https://www.linkedin.com/in/toeriksen)

## Profile

I'd rather own whether a platform works than just have opinions on how it should. In 25 years in IT, eight of them at BEC Financial Technologies in Danish banking, I have owned roadmaps and priorities for cloud, integration and operations platforms, and worked with engineers, architects, security and consuming teams until the first systems ran in production. Today I'm Senior Cloud Architect at Lundbeck, where I own the GitHub and Palo Alto Cortex Cloud platforms and govern AWS and Azure in a regulated setting. On the side I'm the infrastructure architect behind We Are Falcon's live-TV software. I own the architecture and the infrastructure code; AI agents write and test the changes, and I own the guardrails and the production accountability. I use AI thoughtfully, and human judgment stays accountable. I'm calm when things are on fire, and direct, usually with a smile.

**What I'm looking for:** real mandate over a technical platform's direction, roadmap and architecture decisions, as Platform PM/TPM, Platform Lead, Cloud/Platform/Infrastructure Architect, Cloud Platform Owner or CCoE Lead. Ideally about 60–70% direction, roadmap and stakeholders, and 30–40% hands-on close to production. People leadership is welcome but not the core.

## Key strengths

- **Platform ownership:** roadmap and prioritisation for technical platforms, taken into production (Azure CCoE, API Connect, Kafka), and today GitHub and Cortex Cloud at Lundbeck.
- **Architecture close to production:** Azure, AWS and private cloud: network, firewalling, load balancing, provisioning, recovery.
- **AI-augmented engineering with guardrails:** agents implement and test, while human approval gates, automated review loops and production accountability stay with people.
- **Regulated environments:** eight years in Danish banking technology, now GxP-regulated pharma, including service qualification. I build security, resilience and compliance into the platform as guardrails from the start.
- **Incidents and resilience:** Log4Shell Major Incident Owner across 400+ systems; business continuity and DR governance.

## Experience

### Lundbeck · Senior Cloud Architect, Infrastructure Architecture · 2026–present

Cloud platforms on AWS and Azure in a regulated (GxP) pharma organisation. I own two of the platforms engineers build and secure on, GitHub and Palo Alto Cortex Cloud, and govern the managed AWS and Azure platform in a team of two.

- **GitHub:** platform architect and owner. I'm setting up the operating model, SOPs and documentation for GitHub Enterprise Cloud.
- **Cloud security posture:** system owner of Palo Alto Cortex Cloud since October 2026. I wrote the implementation approach for replacing Prisma Cloud, took it to the stakeholders, and run the vendor dialogue, the sandbox and the qualification (IQ and test protocols).
- **Managed AWS and Azure platform:** account and subscription provisioning, network connectivity (transit gateways, VPCs, SD-WAN) and qualification and exceptions for new cloud services under GxP.
- **AI-assisted documentation:** built plugins that draft controlled-infrastructure documentation and give engineers read-only access to AWS and Azure through MCP servers. Shared with the architecture team, planned for broader adoption.

### We Are Falcon · Infrastructure Architect (part-time) · 2026–present

I'm the infrastructure architect behind We Are Falcon's live-TV software (Falcon Play, Rundown and Media Server): I own the architecture and the infrastructure code, and keep the platform running in production. The application code running on top is not part of my role. From the get-go, all delivery has been AI-augmented. Agents write and test the infrastructure changes, and I own the guardrails and put the changes into production.

- Architecture and operation of a full private cloud: network, firewalls, isolated zones, central load balancing and VPN, with Cloudflare at the edge and DNS managed as code. Automated provisioning of the playout stations, unified monitoring and alerting, and documented recovery of both the database and the whole platform.
- Post-quantum in production: hybrid post-quantum key exchange (X25519MLKEM768) on the edge load balancers, SSH and VPN, with legacy key exchange removed.
- Made AI-augmented delivery the standard way of working, at scale: Claude, Cursor and Codex each work through one issue, one branch and one pull request, and a human merges. Against estimates for doing the same work by hand, that's roughly 2.5–3 times faster. Deploys and CI only run what a change actually touches.
- I own the guardrails: agents can't merge and have no access to production, secrets or the machines. Policy rules are enforced by a ratchet check in CI that catches secrets, disabled certificate checks and loose permissions. Automated review sends changes back to the agent that wrote them, and learning loops carry approved learnings into a shared knowledge base.
- Led the incident response on php2shell, a critical PHP remote code execution vulnerability: PHP hardening, AppArmor on php-fpm, an audit of all webroots and alerting on AppArmor denials.

### BEC Financial Technologies · 2018–2026

Technology provider for Danish banks, serving more than 20% of all Danish bank customers.

#### Head of Operational Security · 2025–2026

- Led the Operational Security department: 12 people in two teams covering business continuity and cybersecurity, including incident response, awareness, vulnerability and patch management, crisis management and disaster recovery. Core contributor to BEC's Cyber Resilience Program.
- Implemented a new vulnerability and patch management process with an external supplier and made roles and ownership clear, which cut older vulnerabilities significantly. Coordinated the audit-findings task force with JN Data and system owners.
- Matured disaster recovery and business continuity governance (review cycle, templates, KPIs, ServiceNow), reduced MTTR, and ran a crisis management test across BEC and its customers.
- Introduced agile ways of working in both teams, which raised employee satisfaction, productivity and transparency.

#### Product Owner, Cloud Center of Excellence · 2024–2025

Set the direction for cloud adoption for BEC and its member banks. I started with no Azure background. The team built BEC's Azure platform, and together we got the first BEC-developed systems into full, compliant production.

- Owned the BEC Azure Cloud Platform roadmap, based on Microsoft Cloud Adoption Framework and Enterprise Scale.
- Continuously prioritised which Microsoft PaaS services to bring onto the platform, to get the most value from the capacity available.
- Cut the compliance backlog to zero in eight months, working closely with security, architecture and operations.
- Co-authored BEC's Cloud Vision. Central contributor to the joint cloud strategy of the suppliers behind more than 50% of Danish bank customers, and to the Common Azure Platform Service.
- Supported the Databricks platform team during their pilot from a platform perspective.

#### Development Manager & Product Manager, IT Operations · 2021–2023

- Led up to 25 people in four teams (Middleware, Secure Operations, Database Operations, Central Operations). Worked with the leadership group on priorities, compliance and continuous improvement across approx. 65 people.
- Major Incident Owner during Log4Shell (December 2021): coordinated triage across 400+ systems in regulated environments, with no compromise and no business impact.
- Took over a large, ageing compliance backlog and reduced it by approx. 80% in 12 months with sustainable solutions.
- Owned roadmaps and prioritisation across IT Operations and championed shift-left. Initiated and owned risk-heavy platform and infrastructure initiatives with JN Data and vendors. Highest employee satisfaction in the area.

#### Product Owner, Integration Platforms, Platform Operations & Tech Academy · 2019–2021

- Product Owner for BEC's IBM API Connect and Confluent Kafka event streaming platforms, run by two teams. Both went into full production on my roadmaps and priorities, with the first consumer applications live.
- Worked closely with 30+ consuming teams. Modern integration patterns and shift-left processes let development teams adapt, deploy and develop faster.
- Built a Platform Operations team from scratch in Warsaw (8 recruits) for middleware operations, which freed Danish specialists for other work.
- Developed the organisation-wide process for risk assessment and approval of open-source components. Ran Tech Academy (learning plans, train-the-trainer, Udemy for Business).

#### Infrastructure Specialist · 2018–2019

- DevOps specialist on Red Hat OpenShift Container Platform and co-developer of an in-house deployment engine for classic infrastructure (Windows/WAS). The platform got its first internal customers into production.

### KMD · Senior Platform Architect & Data Architect · 2015–2018

- Platform architect and tech lead for KMDPaaS: SaltStack-based deployment automation for virtual and physical servers, integrated with the CMDB. Cut server provisioning from days to minutes.
- Tech lead for onboarding a large customer (500+ server instances) with no operational errors. Later responsible for KMD's CMDB implementation in ServiceNow.

### Earlier career · 2001–2016

Partner & CTO at Rackhosting.com (2001–2012), infrastructure consultant at Cortex Consult (2012) and independent at Cloudline.dk (2012–2016). Hosting, MSP networks (OSPF, BGP, firewalling, load balancing), virtualisation and automation.

## Skills and tools

- **Platform & product:** roadmap, prioritisation, stakeholder management, SAFe, agile, Jira, Confluence
- **Cloud & infrastructure:** Azure (CAF, Enterprise Scale), AWS (Transit Gateway, VPC), private cloud, networking, firewalling, load balancing, Cloudflare, post-quantum TLS and SSH, Cisco SD-WAN, OpenShift, Kubernetes, Docker
- **Platform security & developer platform:** Palo Alto Cortex Cloud and Prisma Cloud, GitHub Enterprise Cloud, GitHub Advanced Security, Dependabot
- **Regulated environments:** GxP qualification (IQ and test protocols, impact assessment, QA exceptions)
- **AI-augmented engineering:** agentic workflows, automated review loops, approval gates, traceability, MCP servers, ChatGPT and Codex plugins and skills
- **Automation & observability:** Ansible, SaltStack, Python, GitHub automation, Jenkins, Azure DevOps, Grafana stack, Prometheus, Elastic Stack

## Certifications

SAFe PO/PM (2019) · TOGAF Foundation (2017) · ITIL Foundation (2017) · VMware VSP-CP and VOP-CP (2015)
