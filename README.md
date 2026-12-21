<p align="center">
  <img src="assets/banner.svg" alt="Awesome Master Data & Hierarchy Management Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌳 Awesome-Master-Data-Hierarchy-Management

## 🧭 Top Master Data & Hierarchy Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Temporal Hierarchy Versions, Attribute Inheritance & Self-Hosted MDM Hubs*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Master Data & Hierarchy Management**. These tools organize shared business entities—products, customers, locations, cost centers—into governed tree structures with parent-child relationships, enabling roll-up reporting, territory alignment, and organizational design without duplicating data across systems.



**Examples** include Oracle Data Relationship Management, Reltio, Informatica MDM, Semarchy xDM, Stibo Systems, Profisee, TIBCO EBX, Ataccama ONE, Tamr, Pimcore, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the MDM hub and reference-data layers**, though the tools solve different problems. **UnoPim Master Data Management** is the standout open-source package for dedicated hierarchy management—materialized paths for fast subtree reads, allowed parent types, cross-entity relation types, and ancestor context rows showing a record's full chain . **Pimcore** provides multi-domain MDM with hierarchy modeling and industry-standard classifications (ETIM, GS1) . **Ataccama ONE** offers hierarchy views built on connected reference-data tables, though it is proprietary with no open-source edition . The gap versus SaaS is **temporal hierarchy versions and attribute inheritance**—Reltio's 2026.2 release adds named hierarchy versions with validity periods, lifecycle activation, structural validation, and attribute inheritance with local overrides , while open-source projects model current-state hierarchies without temporal versioning.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Master Data Management (MDM) market is estimated at **$18.2B–$27.2B in 2025** and projected to reach **$21.6B–$32.0B in 2026** (growing at ~17%–18.6% CAGR), driven by enterprise AI readiness, cloud migrations, and regulatory compliance. The sector is **moderately concentrated** at the enterprise core—dominated by established leaders like Informatica, Oracle, SAP, IBM, Reltio, and Stibo Systems—while **fragmented at the edge** across specialized cloud-native SaaS entrants, vertical solutions, and open-source MDM/PIM hubs.

## ☁️ SaaS/Hosted Platforms

| Product | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limit | Key Capabilities & Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Data Relationship Management](https://www.oracle.com/)** | ~$67.36B annual revenue (FY2026) | ~$150,000+/yr (enterprise NUP/Processor or EDMCS subscription; quote-based) | No self-service DRM trial; Oracle Cloud Free Tier offers 30-day trial with $300 credits + Always Free OCI resources | **Hierarchy management within a version** with shared nodes across hierarchies, node type mapping, and constraints. **Best for**: enterprises needing shared-node hierarchies across multiple business views (Balance Sheet, Line of Business, Geographic, Legal). |
| **[Informatica MDM](https://www.informatica.com/)** | ~$1.64B annual GAAP revenue | ~$200,000+/yr (consumption-based via IPUs & domains) | No self-service MDM trial; 30-day free trial available for core IDMC integration/ingestion tools | **Hierarchy configuration across entity types** with entity base objects, relationship base objects, and Hierarchy Manager display configuration. **Best for**: enterprises needing configurable hierarchies across multiple entity types within a broader MDM platform. |
| **[TIBCO EBX](https://www.tibco.com/)** | ~$1B+ standalone est. (part of Cloud Software Group) | ~$180,000+/yr (enterprise quote-based; smaller modular listings ~$400–$500/mo) | No self-service free trial; guided PoC / custom demo via sales | **Dimension-based hierarchy views** supporting irregular hierarchies, Group By hierarchies, and time-based hierarchies. **Best for**: organizations needing flexible hierarchy modeling with irregular levels and time-based dimensions. |
| **[Stibo Systems STEP](https://www.stibosystems.com/)** | ~$190M+ annual revenue (DKK 1.311B) | ~$300,000+/yr (median enterprise subscription baseline) | No self-service free trial; time-limited guided PoC via sales/partners | **Hierarchical data models with inheritance** (e.g., country → site → complex → building → room) and downstream system integration. **Best for**: organizations needing physical or facility hierarchies with inheritance. |
| **[Reltio](https://www.reltio.com/)** | ~$185M ARR ($1.7B last standalone valuation; acquired by SAP) | ~$200,000+/yr (consumption-based on record/profile volume) | No full-platform free trial; previously offered Identity 360 free tier (up to 10,000 profiles) | **Named hierarchy versions with temporal validity**, lifecycle activation, structural validation, attribute inheritance with local overrides, and drag-and-drop maintenance. **Best for**: organizations needing temporal hierarchy versions without disrupting live operations. |
| **[Ataccama ONE](https://www.ataccama.com/)** | ~$60M–$95M+ est. annual revenue ($550M valuation) | ~$90,000–$130,000+/yr (Essential/Pro/Enterprise tiers by named users, objects & DQ rules) | No self-service free trial; custom demo / targeted PoC via sales | **Hierarchy views built on reference-data tables** with automatic synchronization when published tables change. **Best for**: organizations wanting hierarchy views on top of governed reference data. |
| **[Tamr](https://www.tamr.com/)** | ~$38M+ est. annual revenue ($90M+ total funding) | Custom quote-based (Starter/Advanced/Enterprise tiers by golden record volume; unlimited user seats) | No free trial; 30-minute personalized product demo | **AI-native MDM** using ML, agentic data curation, and rules to create enterprise knowledge graphs. **Best for**: organizations with complex, high-volume interconnected datasets where rules-based MDM is buckling. |
| **[Semarchy xDM](https://www.semarchy.com/)** | ~$20M–$30M est. annual revenue | ~$10,000–$15,000+/yr (entry-level 50k–100k Golden Records/Base Objects; unlimited users) | 30-day free trial (cloud or on-prem) | **Multi-style, multi-domain, multi-usage** MDM/RDM/governance hub supporting 27 domains including legal hierarchies. **Best for**: organizations wanting hierarchy management alongside RDM and governance in one platform. |
| **[Profisee](https://www.profisee.com/)** | ~$19M–$28M est. annual revenue | Custom quote-based (scales by record volume/domains; mid-market alternative below $200k/yr) | No free trial or free tier; custom demo / PoC via sales | **MDM with Microsoft Purview integration** via FastApp portal, enforcing Purview ownership and sensitivity classifications. **Best for**: Microsoft-centric organizations wanting MDM with Purview governance integration. |
| **[Pimcore](https://www.pimcore.com/)** | ~$8M–$12M est. ARR | €8,400/yr (Professional), €25,200/yr (Enterprise), €34,200/yr (PaaS) | Community Edition €0 forever (for <€/$5M annual revenue, non-prod, or academic/non-profit) | **Multi-domain MDM with hierarchy and relation modeling**, industry standards (ETIM, GS1), and unified validation/approval workflows. **Best for**: organizations wanting MDM with PIM/DAM on one open-core platform. |



## 💻 Open-Source GitHub Projects

- **[UnoPim](https://github.com/unopim/unopim)** <a href="https://github.com/unopim/unopim/stargazers"><img src="https://img.shields.io/github/stars/unopim/unopim?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source PIM & DAM platform built on Laravel**—featuring AI agents, multi-channel catalog management, and an ecosystem that extends into master data structures. **Best for**: teams wanting a modern Laravel-based PIM/MDM foundation with an active community.

- **[Pimcore (open source)](https://github.com/pimcore/pimcore)** <a href="https://github.com/pimcore/pimcore/stargazers"><img src="https://img.shields.io/github/stars/pimcore/pimcore?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-core Data & Experience Management Platform**—combines MDM, PIM, DAM, and CMS in one PHP/Symfony stack. Models hierarchies, relations, and cross-domain links with industry standards (ETIM, GS1), validation rules, consolidation/survivorship, and RBAC with SSO/2FA. **Best for**: organizations wanting multi-domain MDM with hierarchy modeling on an open-core platform with full hosting control.

- **[Akeneo PIM Community Edition](https://github.com/akeneo/pim-community-dev)** <a href="https://github.com/akeneo/pim-community-dev/stargazers"><img src="https://img.shields.io/github/stars/akeneo/pim-community-dev?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Dedicated open-source Product Information Management (PIM)**—built on PHP/Symfony with category trees, attribute families, and localization workflows. **Best for**: retail and e-commerce teams focused on product catalog hierarchies.

- **[AtroCore](https://github.com/atrocore/atrocore)** <a href="https://github.com/atrocore/atrocore/stargazers"><img src="https://img.shields.io/github/stars/atrocore/atrocore?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Metadata-driven open-source business application platform**—provides configurable core structures for MDM, PIM, and DAM with entity relationships and REST APIs. **Best for**: organizations needing a modular, metadata-driven MDM core.

- **[AtroPIM](https://github.com/atrocore/atropim)** <a href="https://github.com/atrocore/atropim/stargazers"><img src="https://img.shields.io/github/stars/atrocore/atropim?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source PIM module built on AtroCore**—adds product hierarchies, classification trees, and channel syndication on top of AtroCore's MDM architecture. **Best for**: teams wanting flexible product hierarchy modeling on a GPLv3 stack.

- **[UnoPim Master Data Management](https://github.com/unopim/master-data-management)** <a href="https://github.com/unopim/master-data-management/stargazers"><img src="https://img.shields.io/github/stars/unopim/master-data-management?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source MDM package with dedicated hierarchy management**—turns UnoPim into a hub for governed master data: sites, suppliers, customers, equipment, locations, or any business entity. Features materialized paths for fast subtree reads, allowed parent types, relation types with cardinality, ancestor context rows, cross-system crosswalks with trust priority, merge/unmerge with survivorship, subtree-scoped data access grants, and OAuth2 REST APIs. **Best for**: organizations wanting a dedicated open-source MDM package with materialized-path hierarchies and cross-system crosswalks.



- **[DataBridge AI](https://pypi.org/project/databridge-ai/)**  

  **Headless, MCP-native data reconciliation engine with 292 tools**—including a **Hierarchy Builder with 44 tools** for creating and managing multi-level hierarchy projects (up to **15 levels**) . **Capabilities**: create hierarchy projects, add hierarchies with source mappings, export hierarchy CSVs, generate hierarchy scripts, create mart configurations . **Data versioning**: semantic versioning, snapshots, rollback, and diff for hierarchies and catalog assets . **Lineage tracking**: column-level lineage and impact analysis . **dbt integration**: generate dbt projects from hierarchies . **Deployment**: pip-installable; runs as MCP server for Claude Desktop or as web UI dashboard . **Best for**: teams wanting a programmatic, MCP-accessible hierarchy builder with versioning and lineage—accepting early-stage tooling.



### Additional Strong Open-Source Options



- **UnoPim PIM** — The PIM foundation on which UnoPim MDM runs; products, categories, and master data in one admin . **Best for**: organizations wanting PIM and MDM in one open-source platform.

- **AtroCore** — Enterprise-ready Business Application Platform (PHP) with ready-made MDM/PIM/DAM solutions . **Best for**: teams wanting a configurable platform for complex data management.



**Frameworks for building custom systems**: For **dedicated hierarchy management with materialized paths and subtree-scoped access**, **UnoPim Master Data Management** provides allowed parent types, cross-entity relations, ancestor context rows, and cross-system crosswalks . For **multi-domain MDM with hierarchy modeling and industry standards**, **Pimcore** models hierarchies, relations, and ETIM/GS1 classifications with consolidation and survivorship . For **programmatic hierarchy building with versioning and lineage**, **DataBridge AI** provides 44 hierarchy tools with semantic versioning, rollback, and dbt integration . **No open-source project matches Reltio's temporal hierarchy versions with validity periods and lifecycle activation** or **Oracle DRM's shared-node synchronization across hierarchies** .



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Temporal hierarchy versions are a commercial differentiator**: Reltio's 2026.2 release adds named hierarchy versions with defined validity periods, lifecycle management and activation, and attribute inheritance with local overrides . **No open-source project surfaced provides temporal hierarchy versioning**—UnoPim, Pimcore, and DataBridge model current-state hierarchies (DataBridge adds semantic versioning for snapshots, but not validity-period-based activation) .

- **Shared-node synchronization is Oracle-specific**: Oracle DRM allows a node to exist in multiple hierarchies with the same descendants in every hierarchy—ensuring synchronization across hierarchies . This is a governance capability that open-source hierarchy tools do not replicate.

- **UnoPim MDM is the most complete open-source hierarchy package**: Materialized paths for fast subtree reads, allowed parent types, relation types with cardinality, ancestor context rows, cross-system crosswalks with trust priority, and subtree-scoped data access grants . It runs alongside Pimcore PIM or standalone.

- **Ataccama ONE has no open-source edition**: It is proprietary with quote-only pricing . Its hierarchy views are built on reference-data tables—useful for governed reference data, but not a self-hosted option.

- **DataBridge AI is early-stage**: It provides 44 hierarchy tools with versioning and lineage, but is a Python package/MCP server—not a full MDM platform with stewardship UI and governance workflows.



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Master-Data-Hierarchy-Management&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Master-Data-Hierarchy-Management&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Master-Data-Hierarchy-Management&type=date&legend=top-left)](https://www.star-history.com#ishandutta2007/Awesome-Master-Data-Hierarchy-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! 🙏 If you found it helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 this repository with your network.

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors" alt="Sponsor on GitHub" /></a>

---

**Made for data governance leaders, MDM architects, and developers evaluating master data and hierarchy management infrastructure.**  

Let's make hierarchy management choices more open, temporal-aware, and honestly scoped.
