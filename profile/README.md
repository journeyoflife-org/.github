# Journey Of Life

**Digital infrastructure for the pastoral work of the Catholic Church in Europe — built and operated in-house by a charitable organization, on hardware it owns.**

The mission is practical rather than promotional: parishes, shrines, cemeteries and funeral ministries need systems that treat people with dignity, keep their data in their own jurisdiction, and still work on a volunteer's Tuesday evening.

> **Scope note:** This README is a map, not a control assertion. Control evidence lives in the governance and compliance repositories linked below. Where a claim is not demonstrated by evidence, it is labelled as unverified rather than asserted.

---

## Start here

| If you are… | Read this first |
| :--- | :--- |
| A priest, parish volunteer, or ministry coordinator | [For parish and ministry teams](#for-parish-and-ministry-teams) |
| An investor, partner, or diocesan stakeholder | [For partners and investors](#for-partners-and-investors) |
| An engineer or operator | [Organization map](#organization-map) and [Contributing](#contributing) |
| An LLM or automated reader | [For LLM and automated readers](#for-llm-and-automated-readers) |

The organization currently contains **42 repositories**. The tables below are a representative map, not an exhaustive index. Use the repository list for the full inventory.

---

## What this organization builds

| Layer | What lives there | Representative repositories |
| :--- | :--- | :--- |
| **Contracts** | Shared domain models, identity, hub services | `jol-core`, `jol-hub`, `jol-auth` |
| **Applications** | Parish and ministry platforms, commerce, analytics | `jol-backend-platform`, `jol-ecommerce-engine`, `jol-analytics-ai` |
| **Presentations** | One site per rite and pastoral context, resolved per tenant | `jol-site-parish`, `jol-site-diocese`, `jol-site-cathedral`, `jol-site-basilica`, `jol-site-deanery`, `jol-site-cemetery-care`, `jol-site-funeral`, `jol-site-orthodox`, `jol-site-protestant`, `jol-site-other-church` |
| **AI estate** | Retrieval, inference and audited tool servers, kept inside their own network segments | `jol-rag-server`, `jol-llm`, `jol-mcp-servers`, `jol-hermes-agents` |
| **Integrations** | Registries, taxonomy, and links to parish management systems | `jol-link-registry`, `jol-domain-taxonomy`, `jol-bitrix24-integration` |
| **Platform and governance** | Infrastructure as code, hardening, policy, security, compliance, operations | `jol-infrastructure`, `jol-devops`, `jol-security`, `jol-compliance`, `jol-scripts` |

Commercial marketplace software is developed in the separate [`jolarca-dev`](https://github.com/jolarca-dev) organization, with its own governance and audit surface. Ministry and commerce code are deliberately not commingled.

---

## For parish and ministry teams

This software is intended to support real pastoral work — not to replace pastoral judgement.

What that means in practice:

- Parish, shrine, cemetery-care and funeral websites can share a common platform while remaining distinct in content and context.
- Data is intended to stay in the organization’s own jurisdiction and on infrastructure it controls.
- AI features are designed as assistive tools. No AI output is published to a parish without a human standing behind it.
- Religious affiliation and related information are treated as **special category personal data** under GDPR Article 9. The systems are designed for that assumption, not excused by it.

What this software is **not**:

- It is not a legal, financial, medical or pastoral authority.
- It does not replace canonical, diocesan or civil requirements.
- It does not make pastoral decisions on behalf of a priest or parish.

---

## For partners and investors

Journey Of Life is an operating software and infrastructure programme, not a single application.

Key structural facts:

- The platform is built and operated in-house by a charitable organization on organization-owned hardware in the EU.
- There is no public-cloud control plane for production infrastructure.
- Ministry software and commercial marketplace software are separated into distinct GitHub organizations with separate governance and audit surfaces.
- Production changes are intended to be recorded with issue, risk assessment, rollback plan, review and evidence — aligned to SOC 2 CC8.1.
- Secrets are not stored in git; Vault-backed configuration, pre-commit and CI secret scanning, and short-lived CI tokens are used.
- Least privilege is the default: default-deny network policy, pod security standards, and no standing administrative access to production.
- Claims are verified or labelled. If a control cannot be demonstrated with command output, it is documented as unverified rather than asserted.

For due diligence, start with `jol-compliance`, `jol-security`, `jol-infrastructure`, and the governance records in the `custos-arcae` organization.

---

## Organization map

```text
Contracts
  jol-core, jol-hub, jol-auth

Applications
  jol-backend-platform, jol-ecommerce-engine, jol-analytics-ai

Presentations
  jol-site-* (parish, diocese, cathedral, basilica, deanery,
              cemetery-care, funeral, orthodox, protestant, other-church)

AI estate
  jol-rag-server, jol-llm, jol-mcp-servers, jol-hermes-agents

Integrations
  jol-link-registry, jol-domain-taxonomy, jol-bitrix24-integration

Platform and governance
  jol-infrastructure, jol-devops, jol-security, jol-compliance, jol-scripts
