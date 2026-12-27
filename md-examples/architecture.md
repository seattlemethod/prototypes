# Information Architecture for Accounting, Reporting, Assurance, and Analytics

## A Unified, Standards-Based Information Architecture

## 1. Vision

The objective is to establish a **unified information architecture that supports accounting, reporting, assurance, and analytics as interconnected capabilities of one coherent information system**, rather than as separate applications exchanging documents, spreadsheets, and data.

The architecture should make it possible to:

1. **Represent reality:** Describe economic resources, agents, agreements, business events, transactions, and their consequences.
2. **Establish meaning:** Define concepts, relationships, rules, constraints, and interpretations using explicit semantic models.
3. **Perform accounting:** Recognize, measure, classify, aggregate, and reconcile economic information according to applicable accounting policies.
4. **Generate reports:** Produce financial statements, disclosures, regulatory reports, management reports, and other information products from structured information.
5. **Provide assurance:** Establish whether information is complete, accurate, valid, consistent, appropriately authorized, and supported by sufficient evidence.
6. **Enable analytics:** Support investigation, explanation, comparison, forecasting, decision-making, and continuous monitoring.
7. **Maintain accountability:** Connect reported information to the underlying events, decisions, authority, responsibilities, policies, and evidence.
8. **Support trustworthy AI:** Allow intelligent agents to interpret information and perform authorized actions within explicit standards, rules, and governance constraints.

**Fundamental principle:** Accounting, reporting, assurance, and analytics should operate on a shared, semantically meaningful information foundation.

## 2. Conceptual Architecture

The architecture comprises **nine interconnected logical layers**.

| Layer | Name | Primary purpose |
|---|---|---|
| 9 | Experiences and Applications | Enable people and AI agents to interact with the system |
| 8 | Accounting, Reporting, Assurance, and Analytics | Provide specialized business capabilities |
| 7 | Information Products | Organize information into reports, statements, disclosures, and analytical views |
| 6 | Knowledge and Reasoning | Interpret information, apply rules, derive conclusions, and explain results |
| 5 | Semantic Information Models | Establish shared meaning, concepts, relationships, and constraints |
| 4 | Information Kernel | Provide a consistent representation of facts, claims, context, and relationships |
| 3 | Evidence and Provenance | Preserve sources, origins, transformations, justifications, and traceability |
| 2 | Business Reality and Events | Represent entities, resources, commitments, activities, and economic events |
| 1 | Governance and Accountability | Establish authority, responsibility, policies, obligations, and controls |

These are logical layers, not necessarily separate databases or software components. Governance, provenance, and semantics also operate across layers.

## 3. The Nine Layers

### Layer 1: Governance and Accountability

**Question:** Who has authority to do what, under which rules, and who is accountable for the consequences?

**Core concepts:** Organizations, legal entities, agents, roles, responsibilities, authority, delegation, policies, standards, obligations, permissions, prohibitions, controls, objectives, decisions, and accountability relationships.

**Example: Equipment purchase.** The architecture identifies who authorized and executed the purchase, the governing authority and policies, who recorded it, the applicable accounting standards, and who is accountable for financial reporting. Governance establishes conditions for legitimate actions, rather than merely annotating transactions.

### Layer 2: Business Reality and Events

**Question:** What actually exists, happened, or is expected to happen?

| Category | Examples |
|---|---|
| Agents | Organizations, individuals, counterparties |
| Resources | Cash, inventory, equipment, intellectual property |
| Commitments | Contracts, purchase orders, obligations |
| Events | Sales, purchases, deliveries, payments |
| Activities | Manufacturing, shipping, providing services |
| Relationships | Ownership, control, custody, contractual rights |
| States | Inventory on hand, outstanding obligations |
| Changes | Acquisition, consumption, transfer, impairment |

**Distinction:** An economic event is not an accounting entry. A customer receiving goods is an economic event; determining whether revenue recognition criteria are satisfied is an accounting interpretation; recognizing revenue and a receivable is an accounting representation.

### Layer 3: Evidence and Provenance

**Question:** How do we know something, and where did the information come from?

**Core concepts:** Evidence, source records, observations, assertions, attestations, provenance, data lineage, transformations, verification, validation results, digital signatures, audit trails, and evidence relationships.

A reported revenue amount might be traceable through its reporting concept, accounting balances, journal entries, recognition determinations, customer contracts, delivery evidence, and governing authorizations and policies.

The resulting **evidence graph** distinguishes evidence of an event, evidence supporting an accounting treatment, evidence of correct calculation, and evidence supporting an assurance conclusion.

### Layer 4: Universal Information Kernel

**Question:** What is the smallest common structure needed to represent meaningful information?

| Dimension | Question | Example |
|---|---|---|
| Subject | Who or what is the information about? | ABC Company |
| Predicate | What is being asserted? | Has revenue |
| Object or Value | What is the value or related thing? | $10 million |
| Time | When does it apply? | Fiscal year 2026 |
| Location or Scope | Where does it apply? | Consolidated operations |
| Context | Under which circumstances? | IFRS reporting |
| Basis | Why is the assertion justified? | Applicable recognition requirements |
| Method | How was it determined? | Aggregation of recognized revenue |
| Provenance | Where did it originate? | Accounting records |
| Status | What is its current standing? | Validated and approved |

These dimensions are not all simple fact attributes. Some characterize a proposition; others characterize its context, derivation, evidence, or lifecycle.

**Information object types:**

1. **Entity:** Something that exists or is modeled as existing.
2. **Event:** Something that happens.
3. **State:** A condition holding at a point or over an interval.
4. **Fact:** A proposition treated as established within a defined context.
5. **Claim:** An assertion that may require evaluation or substantiation.
6. **Rule:** A condition governing interpretation or behavior.
7. **Decision:** A selection or judgment made by an authorized agent.
8. **Action:** Something performed by an agent or system.
9. **Evidence:** Information supporting or challenging a claim.
10. **Conclusion:** A determination derived from evidence and reasoning.

### Layer 5: Semantic Information Models

**Question:** What does the information mean?

| Semantic model | Purpose |
|---|---|
| Enterprise ontology | Organizations, agents, roles, authority |
| Economic ontology | Resources, events, agents, commitments |
| Accounting ontology | Accounts, recognition, measurement, classification |
| Reporting ontology | Statements, disclosures, reporting concepts |
| Assurance ontology | Assertions, risks, controls, procedures, evidence |
| Analytics ontology | Measures, dimensions, indicators, analytical relationships |
| Governance ontology | Policies, responsibilities, obligations |
| Provenance ontology | Sources, derivations, activities, agents |

**Revenue example:** Economic activities, recognition requirements, accounting records, reporting concepts, management assertions, assurance procedures, and performance indicators are related through shared semantics.

**Candidate standards:** RDF, OWL, SHACL, XBRL, ISO Accounting and Economic Ontology, OMG Standard Business Report Model, W3C PROV-O, SKOS, SQL, and graph query languages. Their precise roles and interoperability require evaluation; they do not automatically form a complete architecture.

### Layer 6: Knowledge and Reasoning

**Question:** What can be determined from available information and applicable rules?

- **Validation:** Check structures, constraints, consistency, and completeness.
- **Calculation:** Compute balances, aggregations, ratios, and reconciliations.
- **Inference:** Derive relationships and apply classification rules.
- **Judgment support:** Identify policies, evaluate recognition criteria and evidence, support professional judgments.
- **Explanation:** Show calculations, rules, assumptions, uncertainties, and supporting evidence.

Preserve distinctions among deterministic calculations, formal inference, rule-based decisions, statistical inference, estimates, and professional judgment.

### Layer 7: Information Products

**Question:** How should information be organized for a particular purpose or audience?

- **Accounting:** General ledger, trial balance, reconciliations, consolidation schedules.
- **Reporting:** Financial statements, disclosures, regulatory, sustainability, and management reports.
- **Assurance:** Evidence packages, risk assessments, control evaluations, assurance reports.
- **Analytics:** Dashboards, ratios, forecasts, variance analyses, scenario models.

**Principle:** A report is a generated representation of structured information, not the primary container of that information. Views may include HTML, PDF, XBRL, spreadsheets, dashboards, and APIs, while retaining links to meaning, provenance, and evidence.

### Layer 8: Four Integrated Business Capabilities

#### A. Accounting

1. Identify economic events.
2. Determine applicable policies.
3. Evaluate recognition criteria.
4. Determine measurement.
5. Classify accounting consequences.
6. Record accounting representations.
7. Aggregate and reconcile balances.
8. Maintain evidence and provenance.

**Output:** Structured accounting information.

#### B. Reporting

1. Identify reporting requirements.
2. Select reporting concepts.
3. Map accounting information to concepts.
4. Apply presentation and disclosure requirements.
5. Aggregate and disaggregate.
6. Validate reporting relationships.
7. Generate information products.
8. Publish approved reports.

**Output:** Structured, explainable reports.

#### C. Assurance

1. Identify subject matter.
2. Establish suitable criteria.
3. Identify assertions.
4. Assess risks.
5. Evaluate controls.
6. Design procedures.
7. Obtain and evaluate evidence.
8. Form conclusions.
9. Communicate results.

**Output:** Evidence-supported assurance conclusions. Integration must preserve required assurance-provider independence.

#### D. Analytics

1. Define questions.
2. Identify measures and dimensions.
3. Retrieve semantically consistent information.
4. Calculate indicators.
5. Compare actual and expected outcomes.
6. Identify anomalies.
7. Develop forecasts and scenarios.
8. Explain results and uncertainties.

**Output:** Insights and decision-support information.

### Layer 9: Experiences and Applications

**Question:** How do people and intelligent systems interact with the architecture?

| User | Typical experience |
|---|---|
| Accountant | Accounting workbench |
| Controller | Financial close and reporting dashboard |
| CFO | Financial analysis and management reporting |
| Auditor | Evidence and assurance workbench |
| Analyst | Analytical exploration environment |
| Regulator | Structured reporting interface |
| Executive | Decision-support environment |
| AI agent | Governed semantic and action interfaces |

Interfaces may differ, but should share underlying meanings, identities, and traceability mechanisms.

## 4. Integrated Lifecycle Example: Sale of Goods

| Stage | Information object | Relationship |
|---|---|---|
| Governance | Sales authorization policy | Governs the transaction |
| Commitment | Customer contract | Establishes rights and obligations |
| Event | Delivery of goods | Provides evidence of performance |
| Accounting | Revenue recognition determination | Interprets event under accounting rules |
| Recording | Journal entry | Represents accounting consequences |
| Reporting | Revenue disclosure | Presents recognized revenue |
| Assurance | Revenue occurrence assertion | Is evaluated using evidence |
| Analytics | Revenue growth indicator | Uses reported or underlying revenue data |
| Decision | Expansion decision | Uses analytical conclusions |

Users should be able to navigate **backward** from a report to events, evidence, and authority; **forward** to assurance, analytics, and decisions; and **across** to related receivables, cash collections, contracts, risks, and measures.

## 5. Cross-Cutting Requirements

| Requirement | Meaning |
|---|---|
| Semantic consistency | Explicit shared meanings |
| Traceability | Connections to information origins |
| Explainability | Explainable calculations, rules, and conclusions |
| Accountability | Responsible agents associated with decisions and actions |
| Interoperability | Meaning preserved across systems |
| Validation | Systematic evaluation of constraints |
| Provenance | Origins and transformations preserved |
| Reproducibility | Results reconstructable from recorded inputs and methods |
| Extensibility | New domains and frameworks can be added |
| Governed automation | Actions constrained by authority and rules |

Security, confidentiality, access control, temporal consistency, versioning, identity management, and resilience are also essential.

## 6. Possible Implementation Technologies

| Component | Possible technology |
|---|---|
| Shared information representation | RDF, JSON-LD, relational models |
| Ontologies | RDF Schema, OWL |
| Concept vocabularies | SKOS |
| Validation | SHACL, domain-specific rules |
| Provenance | PROV-O |
| Accounting semantics | ISO Accounting and Economic Ontology, extensions |
| Reporting semantics | XBRL, OMG SBRM |
| Business transactions | UBL, Peppol, transactional APIs |
| Knowledge storage | Knowledge graphs and relational databases |
| Reasoning | Rule engines, Datalog, Prolog, OWL reasoners |
| Analytics | SQL, SPARQL, statistical and analytical engines |
| AI | Language models connected to governed semantic services |
| Presentation | HTML, XBRL, PDF, spreadsheets, dashboards |

These are candidates, not a requirement to deploy every technology. The key requirement is **semantic integration**, not technological uniformity.

## 7. Critical Distinctions

1. **Reality vs. representation:** An event differs from its record.
2. **Fact vs. claim:** An assertion is not necessarily established as fact.
3. **Evidence vs. conclusion:** Evidence supports but does not equal a conclusion.
4. **Accounting vs. reporting:** Accounting determines and represents economic consequences; reporting communicates information under defined requirements.
5. **Validation vs. assurance:** Passing formal checks does not establish freedom from material misstatement or replace independent judgment.
6. **Data vs. meaning:** Values alone may not establish their meaning.
7. **Information vs. presentation:** Financial statements are views, not necessarily authoritative storage.
8. **Automation vs. authority:** Technical ability to act does not imply authorization.

## 8. Five Foundational Models

1. **Enterprise and Accountability Model:** Organizations, authority, responsibilities, objectives, policies, decisions, actions.
2. **Economic Reality Model:** Resources, agents, commitments, events, states, economic consequences.
3. **Universal Information Model:** Information objects, assertions, context, meaning, identity, time, relationships.
4. **Evidence and Reasoning Model:** Evidence, provenance, rules, methods, calculations, judgments, validations, conclusions.
5. **Information Product Model:** Reports, statements, disclosures, analytical views, assurance products, requirements.

Accounting, reporting, assurance, and analytics operate as specialized capabilities over these common foundations.

## 9. Why This Architecture Is Different

Traditional architectures often integrate transaction processing, ledgers, warehouses, consolidation, audit documentation, and BI through interfaces, mappings, reconciliations, and manual interpretation.

This architecture starts with a shared representation of **economic reality, meaning, accountability, evidence, and information relationships**. Potential benefits include less duplication, fewer semantic inconsistencies, reduced reconciliation effort, systematic validation, explainability, integrated assurance, reliable analytics, and better-governed AI. These are design objectives, not guaranteed outcomes.

## 10. Recommendation and Next Steps

Treat this as an **Enterprise Financial Information and Accountability Architecture**, aligned with **Accounting & Audit by Design**.

> Economic reality is represented through structured information; that information is interpreted using explicit semantic models and rules; accounting, reporting, assurance, and analytics operate on the resulting shared information foundation; and governance, evidence, provenance, and accountability connect the entire system.

Develop six deliverables:

1. **Conceptual ontology:** Principal classes and relationships.
2. **Information kernel specification:** Common information-object structure and context.
3. **Domain ontologies:** Accounting, reporting, assurance, and analytics semantics.
4. **Relationship model:** Events, claims, evidence, accounting representations, reports, conclusions, and decisions.
5. **Standards mapping:** Existing open standards, overlaps, and gaps.
6. **Reference implementation:** End-to-end revenue recognition, reporting, assurance, and analytics example.

**Priority:** Design the ontology and relationship model before selecting software architecture. The hardest challenge is a precise, coherent, operational representation of what information means, how it relates to reality, and why it can be trusted.
'''
