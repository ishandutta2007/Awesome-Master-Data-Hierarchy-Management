# Awesome-Master-Data-Hierarchy-Management

# Top Master Data & Hierarchy Management Ecosystem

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

## SaaS/Hosted Platforms

- **[Reltio](https://www.reltio.com/)**  
  **Advanced hierarchy management with attribute inheritance**—the most complete commercial hierarchy feature set surfaced . **Named hierarchy versions with temporal validity**: maintain current, future, and historical hierarchy versions with defined validity periods . **Lifecycle management and activation**: manage versions over time and activate the appropriate structure based on business timelines—preparing changes without disrupting current operations . **Structural validation**: apply hierarchy rules to prevent invalid changes from reaching downstream consumers, with notifications about issues . **Attribute inheritance and overrides**: apply common attribute values through hierarchy levels while allowing local overrides for individual nodes or branches . **Simplified maintenance**: drag-and-drop node move, sibling ordering, hierarchy cloning, and copying a node to another parent within the hierarchy . **Best for**: organizations needing temporal hierarchy versions and governed structural changes without disrupting live operations.

- **[Oracle Data Relationship Management](https://www.oracle.com/)**  
  **Hierarchy management within a version**—a version can contain one or more hierarchies representing business views, reporting structures, or collections of related items . **Shared nodes across hierarchies**: a node can exist in multiple hierarchies and always has the same descendants in every hierarchy to ensure synchronization; it can have the same or different parents in each hierarchy . **Hierarchy properties**: default display properties, default match-by property for synchronization, shared-node enablement, node type mapping, hierarchy sort order, and user-specific sort order . **Hierarchy constraints**: limit available hierarchies and nodes for visualization and selection when updating node-type property values . **Best for**: enterprises needing shared-node hierarchies across multiple business views (Balance Sheet, Line of Business, Geographic, Legal, Management Summary).

- **[Semarchy xDM](https://www.semarchy.com/)**  
  **Hierarchy management within an integrated MDM/RDM/data governance hub**—supports 27 domains including hierarchies . **Multi-style, multi-domain, multi-usage**—the same data model supports multiple implementation styles concurrently . **Legal hierarchy management**: xDM for Parties centers on the Legal Entity, with hierarchies and legal structure managed as critical business processes . **Best for**: organizations wanting hierarchy management alongside reference data management and governance in one platform.

- **[Stibo Systems STEP](https://www.stibosystems.com/)**  
  **Hierarchical data models with inheritance**—a global manufacturer created a facility hierarchy (country → site → complex → building → room) that mirrors physical structure and allows data inheritance through the hierarchy . **QR codes per room** link directly to maintenance ticket systems; facility data feeds multiple systems . **Best for**: organizations needing physical or facility hierarchies with inheritance and downstream system integration.

- **[Informatica MDM](https://www.informatica.com/)**  
  **Hierarchy configuration across entity types**—hierarchies show relationships between records within the same entity base object or across different entity base objects . **Setup workflow**: create entity base objects, entity types (product group, product), relationship base objects, hierarchy configuration, hierarchy profile, and packages . **Hierarchy Manager display configuration**: entity object labels, tooltips, entity lists, relationship lists, search fields, entity details, and relationship details per entity/relationship type . **Best for**: enterprises needing configurable hierarchies across multiple entity types within a broader MDM platform.

- **[TIBCO EBX](https://www.tibco.com/)**  
  **Dimension-based hierarchy views**—dimensions can have many intermediate levels; members at the lowest level are leaf members . **Hierarchy types**: **irregular hierarchies** (members skip one level—e.g., some countries have no state but all have cities), **Group By hierarchies** (defined using columns in the same table—Brand, Segment, Type, Packaging in any order), and **time-based hierarchies** (using date fields) . **Configuration**: hierarchical view mode, dimension levels, labels, filters, sort options, skip-level permission, orphan and root node display . **Best for**: organizations needing flexible hierarchy modeling with irregular levels and time-based dimensions.

- **[Ataccama ONE](https://www.ataccama.com/)**  
  **Hierarchy views built on reference-data tables**—visualize and manage hierarchical relationships for reporting, standardization, and organizational structures . **Common use cases**: organizational structures (reporting relationships, department hierarchies), geographic hierarchies (regions to cities), product classifications (class of business, chart of accounts), regulatory reporting . **How it works**: hierarchies are built on existing relationships between reference data tables—each level corresponds to a table connected to the preceding level via attributes; multiple views can use the same tables; navigation to source tables for editing . **Data changes**: automatic synchronization when published tables change; orphaned nodes appear if a root record is deleted . **Best for**: organizations wanting hierarchy views on top of governed reference data—accepting proprietary licensing with no open-source edition.

- **[Tamr](https://www.tamr.com/)**  
  **AI-native MDM for complex relationship and hierarchy management**—designed for tech and telecom companies managing intertwined webs of interconnected information . **How it works**: match and cluster data at different levels based on business-defined criteria; unify duplicate records and assign unique identifiers; connect entities in real time using AI/ML models, agentic data curation, and rules to create **enterprise knowledge graphs**; enrich with third-party sources; verify matches and update hierarchy structures . **Best for**: organizations with complex, high-volume interconnected datasets where rules-based MDM is buckling.

- **[Profisee](https://www.profisee.com/)**  
  **MDM with Microsoft Purview integration**—data stewards and business users access Profisee MDM assets (instances, entities, attributes) through the FastApp portal . **Data modeling**: core is the underlying data model representing master data definitions—identify source elements, enrich with third-party sources, establish ownership and permissions . **Governance integration**: Purview unified catalog, dictionaries, and glossaries inform which elements belong in the master data model; ownership and sensitivity classifications from Purview can be enforced within MDM . **Best for**: Microsoft-centric organizations wanting MDM with Purview governance integration.

- **[Pimcore](https://www.pimcore.com/)**  
  **Multi-domain MDM with hierarchy and relation modeling**—models hierarchies, relations, and cross-domain links that grow with requirements . **Key properties**: **linked, not duplicated**—market and channel-specific information hangs off the same record; **industry standards**—import or model classifications like ETIM or GS1, then extend them per channel; **one set of rules**—validation, responsibilities, and approval workflows apply across domains and channels . **Best for**: organizations wanting MDM with PIM/DAM on one open-core platform—accepting no SOC 2/ISO 27001 certification.

## Open-Source GitHub Projects

- **[UnoPim Master Data Management](https://github.com/unopim/master-data-management)**  
  **Open-source MDM package with dedicated hierarchy management**—turns UnoPim into a hub for governed master data: sites, suppliers, customers, equipment, locations, or any business entity . **Hierarchies and relations**: hierarchical entity types form trees (site → department → line → equipment) with **allowed parent types**, stored as **materialized paths** so subtree reads stay fast at volume . **Relation types** link records across entity types with one-to-one or one-to-many cardinality . **Records tree** shows ancestors of other entity types as grey context rows—a record is always seen in its full chain . **Cross-references**: register source systems (ERP, MES, CMMS, CRM) with trust priority; every record keeps external IDs per source system; crosswalk view answers "which golden record is ID X in system Y?" . **Merge, unmerge, and survivorship**: fold duplicates into surviving golden records; survivorship rules decide each field's winning value . **Data access grants**: scope who may view, edit, merge, or approve records down to a subtree of a hierarchy . **REST API**: OAuth2, API ACL, cursor pagination, ETags, Idempotency-Key replay, upsert by source system ID . **Best for**: organizations wanting a dedicated open-source MDM package with materialized-path hierarchies, cross-system crosswalks, and subtree-scoped access.

- **[Pimcore (open source)](https://github.com/pimcore/pimcore)**  
  **Open-core Data & Experience Management Platform**—combines MDM, PIM, DAM, and CMS in one PHP/Symfony stack . **Hierarchy modeling**: models hierarchies, relations, and cross-domain links; **linked, not duplicated**—one consistent record instead of copies; **industry standards** like ETIM or GS1 can be imported, extended, and distributed per channel . **Data quality**: validation rules, mandatory fields, integrity checks; matching, cleansing, and consolidation to unify records; **consolidation and survivorship** with rules deciding which value wins; conflicts resolved through approval workflows . **Access control**: RBAC down to field level and content level, with SSO and 2FA . **Best for**: organizations wanting multi-domain MDM with hierarchy modeling on an open-core platform with full hosting control.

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

---

**Made for data governance leaders, MDM architects, and developers evaluating master data and hierarchy management infrastructure.**  
Let's make hierarchy management choices more open, temporal-aware, and honestly scoped.
