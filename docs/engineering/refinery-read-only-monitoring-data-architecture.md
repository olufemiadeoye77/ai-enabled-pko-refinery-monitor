# Refinery Read-Only Monitoring Data Architecture

## Document Control

| Field | Description |
|---|---|
| Project | AI-Enabled PKO Refinery Monitoring and OT Security Platform |
| Reference refinery capacity | 100 MT/day — capacity basis pending confirmation (crude-oil feed or finished refined-oil production) |
| Technology reference | Desmet edible-oil refining technology |
| Document ID | PKO-ENG-ARCH-001 |
| Document status | Preliminary engineering document |
| Development stage | Stage 2D — Read-Only Monitoring Data Architecture |
| Process routes | Chemical refining and physical refining |
| Monitoring philosophy | Read-only process monitoring and defensive OT cybersecurity |
| Plant verification | Pending |
| Live system integration | Not implemented |
| Architecture implementation status | Proposed logical architecture |

## 1. Purpose

This document defines a proposed logical architecture for acquiring, validating, organizing, integrating, monitoring and reporting refinery process and operational-technology (OT) information.

The architecture is intended to provide a traceable foundation for a future AI-enabled refinery monitoring platform. It describes logical functions and information flows rather than claiming that specific instruments, networks, servers, gateways, software platforms or communications interfaces are installed at the reference refinery.

The architecture is engineering-led and read-only. It is intended to support process visibility, engineering calculations, data-quality assessment, trend analysis, operational reporting and defensive OT cybersecurity monitoring.

It does not authorize process intervention, equipment control or autonomous operation.

## 2. Scope

The proposed architecture covers:

- Identification of potential process and operational data sources.
- Read-only data acquisition and source identification.
- Timestamp preservation and data organization.
- Validation, normalization and data-quality classification.
- Relationships between equipment IDs, process-variable IDs and calculation IDs.
- Integration of approved engineering calculations.
- Monitoring, reporting and historical analysis.
- Defensive OT cybersecurity event monitoring.
- Access control, auditability, failure handling and testing requirements.

The architecture is applicable to the chemical and physical refining routes described in the project's engineering documentation.

It is a logical design proposal. It is not an as-built plant network design, instrumentation design, control-system design, detailed software specification or cybersecurity certification.

## 3. Architecture Principles

### 3.1 Read-only operation

The monitoring platform must not issue commands to PLCs, DCS, SCADA, safety instrumented systems, motor-control systems, drives, valves or other plant equipment.

No process-control write path is included in this architecture.

### 3.2 No autonomous process control

The platform must not independently change process conditions, operating parameters, equipment states, dosing rates, temperatures, pressures, flows or production settings.

Analytical outputs are informational and require appropriate human review.

### 3.3 Engineering traceability

Every displayed process value and calculated result should be traceable to its source, timestamp, unit, process boundary, validation status and applicable engineering definition.

### 3.4 Separation of information types

The architecture must distinguish:

- Directly measured observations.
- Laboratory results.
- Operator-entered records.
- Calculated values.
- Assumed or design-reference values.
- User-reported information.
- Pending or unverified information.
- Verified and approved engineering information.

A calculated value must never be presented as though it were a direct instrument measurement.

### 3.5 Explicit uncertainty

Missing, invalid, stale, unverified or contradictory information must remain identifiable. Missing information must not be silently replaced with zero or an invented value.

### 3.6 Security by design

Data acquisition must be constrained by approved access permissions and documented trust boundaries. Monitoring must not weaken existing plant safety, availability or cybersecurity arrangements.

### 3.7 Implementation transparency

Proposed components and interfaces must be labelled as proposed until their actual implementation and configuration have been verified.

## 4. Logical Architecture and Data Flow

The proposed architecture is divided into five logical layers.

### 4.1 Layer 1 — Approved Data Sources

Potential sources include:

- Verified process instruments and measurement systems.
- Approved PLC, DCS or SCADA read-only data interfaces, if authorized and available.
- Laboratory results and laboratory information records.
- Operator-entered production and operating records.
- Approved equipment documentation and engineering registers.
- OT cybersecurity event records from authorized monitoring sources.

The availability, ownership, accuracy and accessibility of each source must be confirmed before integration.

### 4.2 Layer 2 — Read-Only Data Acquisition

This layer is responsible for collecting information through authorized read-only interfaces.

Its logical responsibilities include:

- Identifying and recording the originating source.
- Preserving source timestamps where available.
- Recording acquisition timestamps separately.
- Preserving original values and units.
- Recording source identifiers and acquisition status.
- Detecting communication failures and incomplete records.
- Preventing unauthorized write operations.

No particular protocol, gateway, historian, server or network topology is assumed.

### 4.3 Layer 3 — Validation and Normalization

This layer evaluates incoming information before it is used for calculations or reporting.

Responsibilities include:

- Data-type and format validation.
- Unit identification and controlled conversion.
- Timestamp and time-zone validation.
- Range and plausibility checks against approved engineering criteria.
- Missing-data and stale-data detection.
- Duplicate and conflicting-record detection.
- Source and verification classification.
- Process-boundary and equipment-association checks.

Validation must not silently alter or conceal the original source record.

### 4.4 Layer 4 — Engineering Calculations and Monitoring

This layer integrates approved engineering calculation definitions with eligible input observations.

It is responsible for:

- Applying documented calculation formulas.
- Checking input eligibility and completeness.
- Applying denominator and process-validity safeguards.
- Recording calculation identifiers and input provenance.
- Distinguishing measured inputs from calculated outputs.
- Reporting NOT_EVALUATED where calculation requirements are not satisfied.
- Maintaining traceability to the relevant engineering document.

The calculation engine must not invent missing process values or operating limits.

### 4.5 Layer 5 — Reporting and Defensive OT Monitoring

This layer presents information to authorized users.

Potential outputs include:

- Process trends and historical summaries.
- Throughput and material-balance reports.
- Chemical and process-material consumption reports.
- Bleaching, filtration and inventory reports.
- Physical-refining and deodorization reports.
- Data-quality and measurement-availability reports.
- Calculation status and exception reports.
- OT cybersecurity event and anomaly reports.
- Audit and system-health records.

A displayed warning or analytical observation is not an automatic process-control instruction.

## 5. Data Sources and Acquisition

### 5.1 Source categories

Each proposed source must be recorded in a source register before integration.

The register should identify, where applicable:

- Source ID.
- Source category.
- Source owner.
- Physical or logical location.
- Equipment or process association.
- Original source identifier.
- Data description.
- Engineering unit.
- Timestamp characteristics.
- Expected update frequency.
- Verification status.
- Read-only access method.
- Data-retention requirements.
- Known limitations.

### 5.2 Instrument data

Instrument data may be considered for acquisition only after the instrument identity, measurement purpose, engineering unit, calibration status and source interface have been verified.

A proposed process-variable ID is not evidence that an instrument or plant tag exists.

### 5.3 Laboratory data

Laboratory records should retain sample identification, sampling time, analysis time, reported result, unit, test method where available and laboratory verification status.

Laboratory results must not be represented as continuous instrument measurements.

### 5.4 Operator-entered information

Operator-entered records should preserve the identity or authorized role of the submitting user, entry timestamp, stated observation time, unit, comments and review status where available.

Manual entries must remain distinguishable from instrument-derived observations.

### 5.5 Engineering documents

Engineering documents may provide approved calculation definitions, equipment associations, process descriptions and reference information.

A preliminary or user-reported value must not be promoted to an approved operating limit or control setpoint through data integration.

### 5.6 Acquisition restrictions

Acquisition must use an approved interface and documented permissions.

Before any connection to a plant system is considered, the responsible plant engineering and OT cybersecurity authorities must approve the proposed access method and assess its impact on safety, availability and security.

No live connection is claimed by this document.

## 6. Equipment, Variable and Calculation Relationships

The architecture uses three separate identification domains.

### 6.1 Equipment identifiers

Equipment IDs identify physical or logical plant equipment documented in the equipment register.

Examples include:

- REF-TNK-002 — acid-conditioning tank.
- REF-AGT-001 — agitator.
- REF-HTG-001 — heating system.
- REF-DOS-001 — phosphoric-acid dosing.
- REF-DOS-002 — sodium-hydroxide dosing.
- REF-MIX-001 — neutralization mixer.
- REF-CEN-001 — primary separator.
- REF-DRY-001 — vacuum drying or deaeration equipment.

These are project equipment identifiers. Their mapping to actual plant asset tags remains subject to field verification.

### 6.2 Process-variable identifiers

PV IDs identify defined process variables in the process-variable dictionary.

Examples include PV-AC variables for acid conditioning and PV-CN variables for chemical neutralization.

A PV ID describes a variable definition. It does not prove that a corresponding instrument, signal or historian tag exists.

### 6.3 Calculation identifiers

Calculation IDs identify documented engineering calculations.

Examples include CALC-COM calculation definitions for common refinery calculations and process-specific calculation families for bleaching, filtration, inventory, physical refining, deodorization and vacuum monitoring.

A calculation ID is not an equipment ID or a process-variable ID.

### 6.4 Relationship model

The logical relationship is:

1. An equipment record identifies the equipment or process asset.
2. A process-variable definition describes a parameter associated with an equipment item or process boundary.
3. A source mapping identifies where an observation may originate.
4. An observation record stores the acquired or entered value and its provenance.
5. A calculation definition identifies the engineering method that may use eligible observations.
6. A calculation result records the result, status, inputs and calculation version.

Relationships must be explicitly configured and reviewed. They must not be inferred solely from similar names.

### 6.5 Mapping requirements

Each mapping should include:

- Mapping ID.
- Equipment ID, where applicable.
- PV ID, where applicable.
- Original source identifier.
- Process stage or boundary.
- Unit and conversion rule.
- Source verification status.
- Effective date or configuration version.
- Reviewer and approval status.

Unresolved mappings must remain pending and must not be treated as verified plant integration.

## 7. Observation Data Model

### 7.1 Minimum observation fields

A proposed observation record should contain, where applicable:

| Field | Description |
|---|---|
| Observation ID | Unique record identifier |
| Source ID | Originating data source |
| Equipment ID | Associated equipment, if verified |
| PV ID | Associated process-variable definition |
| Original source identifier | Original tag, record or source reference |
| Value | Original reported value |
| Unit | Original engineering unit |
| Observation timestamp | Time the value represents |
| Acquisition timestamp | Time the platform received the record |
| Data classification | Measured, laboratory, manual, calculated or other applicable class |
| Verification status | Verification state of the source or record |
| Quality status | Validity and quality assessment |
| Process boundary | Relevant process stage or accounting boundary |
| Record version | Version or revision information, where applicable |

### 7.2 Original and normalized values

Where unit conversion or normalization is necessary, the original value and unit should be retained.

The normalized value should be stored separately with its conversion method, target unit and conversion status.

The original source record must remain recoverable.

### 7.3 Data classifications

The implementation should preserve the project's established classifications, including:

- MEASURED.
- LABORATORY.
- CALCULATED.
- ASSUMED.
- DESIGN_REFERENCE.
- USER_REPORTED.
- DOCUMENT_PENDING.
- FIELD_VERIFIED.
- LABORATORY_VERIFIED.
- INSTRUMENT_VERIFIED.
- ENGINEERING_APPROVED.

These classifications must be applied according to the governing engineering documentation. They are not interchangeable.

### 7.4 Calculated observations

Calculated results must identify their calculation ID, calculation version, input observation references, execution timestamp and evaluation status.

They must not be reclassified as MEASURED.

## 8. Data Quality and Verification

### 8.1 Quality assessment

Each observation should be assessed for:

- Presence and completeness.
- Data type and format.
- Unit validity.
- Timestamp validity.
- Source identity.
- Plausibility against approved criteria.
- Duplicate or conflicting records.
- Staleness.
- Verification status.
- Process-boundary suitability.

### 8.2 Overall quality status and quality flags

The data model should distinguish an observation's overall quality
status from the individual quality flags raised during validation.

**Overall quality status**

Each observation should have one controlled overall quality status
representing its current assessment for downstream processing.

The proposed overall status vocabulary may include:

- VALID — passed all applicable validation checks and is eligible
  for downstream use within its approved scope.
- INVALID — failed a required validation check and is not eligible
  for downstream use.
- STALE — older than the approved freshness requirement and not
  eligible for time-sensitive use.
- MISSING — an expected observation or required information was
  not received.
- CONFLICTING — inconsistent records require investigation and the
  affected observation is not eligible for use until resolved.
- UNVERIFIED — the source, measurement or mapping has not been
  sufficiently verified for the intended use.
- NOT_EVALUATED — insufficient information is available to determine
  the observation's overall quality.

**Quality flags**

Individual quality flags should record specific conditions identified
during validation. Multiple flags may apply to the same observation
at the same time.

Examples include:

- STALE — the observation exceeds the approved freshness requirement.
- SOURCE_UNVERIFIED — the source identity or source mapping has not
  been verified.
- INSTRUMENT_UNVERIFIED — the associated instrument or measurement
  arrangement has not been verified.
- TIMESTAMP_INVALID — the timestamp is missing, malformed or otherwise
  invalid under the approved timestamp rules.
- UNIT_UNVERIFIED — the reported unit or unit mapping has not been
  confirmed.
- DUPLICATE — a duplicate observation has been detected.
- CONFLICTING_VALUE — another record reports an inconsistent value
  for the same defined observation context.
- PROCESS_BOUNDARY_UNVERIFIED — the observation's process boundary
  or measurement location has not been confirmed.

These examples are proposed flags, not a declaration that the
corresponding conditions have already been detected in plant data.

The overall status and quality flags must be retained separately.
An observation may, for example, have an overall status of UNVERIFIED
while also carrying STALE and SOURCE_UNVERIFIED flags. Recording one
condition must not silently remove or conceal another.

The rules for assigning overall status, raising and clearing flags,
resolving conflicts, determining downstream eligibility and retaining
quality history must be explicitly defined and tested.

The final implemented status and flag vocabularies must be controlled,
documented and versioned.

### 8.3 Engineering verification

Instrument calibration, laboratory verification, field verification and engineering approval are separate activities.

A successful software validation check does not establish that an instrument is calibrated or that an engineering assumption is correct.

### 8.4 No silent correction

The platform must not silently:

- Replace missing values with zero.
- Clip values to an assumed range.
- Remove unexplained outliers.
- Change source timestamps.
- Convert an assumed value into a measured value.
- Treat an unverified mapping as an established plant connection.

Corrections must be traceable and authorized.

## 9. Timestamp and Historical Data Management

### 9.1 Timestamp separation

The architecture distinguishes:

- Observation timestamp: when the source says the event or measurement occurred.
- Acquisition timestamp: when the monitoring platform received the record.
- Processing timestamp: when the platform validated or processed the record.
- Reporting timestamp: when a report or calculation was generated.

These timestamps must not be treated as equivalent.

### 9.2 Time-zone handling

The implementation must document the source time zone, platform time zone and storage convention.

Where UTC is used for storage, the original source time and applicable offset should be preserved where available.

### 9.3 Historical records

Historical records should retain source provenance, data classification, quality status and relevant configuration or calculation versions.

Any corrections, replacements or reprocessing should be auditable.

### 9.4 Missing intervals

Missing historical intervals must be identified explicitly.

Interpolation or estimation, if later approved for a particular analytical purpose, must be labelled as such and must not be represented as an actual measurement.

## 10. Engineering Calculation Integration

### 10.1 Governing calculation definitions

The document `refinery-process-calculations-and-engineering-basis.md` is the governing project reference for calculation definitions within its documented scope.

The monitoring architecture does not redefine or independently approve its engineering formulas.

### 10.2 Calculation execution

Before a calculation is evaluated, the platform should verify:

- Required input availability.
- Input quality and verification eligibility.
- Unit compatibility.
- Process-boundary compatibility.
- Timestamp and reporting-period compatibility.
- Denominator validity.
- Required operating-time or flow conditions.
- Applicable calculation version.

### 10.3 Calculation status

Where the required inputs or conditions are not satisfied, the platform should report NOT_EVALUATED or another approved status rather than generating a misleading numerical result.

A valid mathematical result does not by itself establish process performance, product quality or operational acceptability.

### 10.4 Provenance

Each calculation result should retain:

- Calculation ID.
- Calculation definition version.
- Input observation IDs.
- Input classifications and quality statuses.
- Input units and conversion details.
- Evaluation timestamp.
- Reporting period.
- Result and result unit.
- Evaluation status.
- Relevant warnings or exceptions.

### 10.5 Engineering approval

A calculation must not be treated as approved for operational use solely because it has been implemented in software.

Engineering review and approval must follow the project's documented approval requirements.

## 11. Monitoring and Reporting Outputs

### 11.1 Process monitoring

Potential reporting areas include:

- Common refinery throughput and material balance.
- Chemical refining and neutralization.
- Physical refining.
- Bleaching and bleaching-earth accounting.
- Filtration and filter-leaf performance.
- Bleached-oil transfer and BOT inventory.
- Deodorization and PFAD accounting.
- Vacuum and utility monitoring.

The availability of each report depends on verified source data and approved calculation inputs.

### 11.2 Data-quality reporting

Reports should identify:

- Missing or stale observations.
- Unverified sources and mappings.
- Invalid units or timestamps.
- Conflicting records.
- Incomplete reporting periods.
- Calculations not evaluated.
- Outstanding verification actions.

### 11.3 Operational reporting

Reports should present engineering context, units, reporting periods, data limitations and calculation status.

They should not present preliminary reference values as approved operating targets, alarms or control limits.

### 11.4 AI-assisted analytics

Future AI-assisted functions may include trend summaries, anomaly screening, data-quality pattern detection and correlation of process observations with authorized OT security events.

AI-generated outputs must be labelled as analytical findings or decision-support information.

They must not independently initiate process actions or replace qualified engineering judgement.

### 11.5 Report traceability

Reports should identify their generation time, reporting period, data sources, calculation versions and relevant quality limitations.

## 12. OT Cybersecurity and Trust Boundaries

### 12.1 Security objectives

The architecture should support:

- Protection of plant-system availability.
- Restricted and authorized data access.
- Integrity of acquired observations.
- Traceability of access and configuration changes.
- Detection and reporting of relevant security events.
- Separation between monitoring functions and control functions.

### 12.2 Trust boundaries

The detailed trust boundaries must be established through a verified OT asset inventory and network assessment.

The logical architecture distinguishes:

1. Plant process and control assets.
2. Authorized read-only acquisition boundary.
3. Monitoring data-processing environment.
4. Reporting and user-access environment.
5. Approved external or enterprise services, if any.

These are logical zones for design discussion, not a claim about the refinery's installed network segmentation.

### 12.3 Read-only enforcement

Read-only access must be enforced through technical controls, permissions and interface design.

A written intention to operate read-only is insufficient without verification of the actual access configuration.

### 12.4 Security event monitoring

Where authorized event sources are available, the platform may collect and correlate relevant security events.

Event collection must preserve source identity, event time, acquisition time and event provenance.

An anomaly or alert is an indication for investigation, not proof of compromise.

### 12.5 No bypass of plant security

The monitoring platform must not bypass existing firewalls, access controls, safety arrangements, change-management procedures or OT cybersecurity policies.

Any proposed connection requires the appropriate plant authorization and risk assessment.

## 13. Access Control and Audit Logging

### 13.1 Access control

The implemented platform should apply least-privilege access.

User roles should be defined for activities such as:

- Viewing reports.
- Reviewing data-quality exceptions.
- Managing approved source mappings.
- Reviewing engineering calculation configurations.
- Administering the monitoring platform.
- Reviewing audit and security records.

Permissions must be documented and tested.

### 13.2 Configuration control

Changes to source mappings, units, calculation versions, validation rules and access permissions should be authorized and recorded.

Engineering configuration changes must be subject to suitable review and version control.

### 13.3 Audit records

Audit records should capture, where applicable:

- User or service identity.
- Action performed.
- Timestamp.
- Affected record or configuration.
- Previous and new values for configuration changes.
- Authorization or approval reference.
- Outcome of the action.

### 13.4 Audit protection

Audit records should be protected against unauthorized modification and deletion.

Retention and access requirements must be established by the responsible organization.

## 14. Failure Handling and Recovery

### 14.1 Source communication failure

Loss of a source connection must be reported.

The platform must not present the last received value as current without a visible timestamp and stale-data status.

### 14.2 Incomplete or invalid data

Invalid or incomplete records should be retained or quarantined according to the approved data-management policy.

They must not silently enter calculations that require valid inputs.

### 14.3 Processing failure

Calculation or processing failures should be logged with sufficient information for investigation.

A failed calculation must not be replaced with a fabricated result.

### 14.4 Recovery

Recovery procedures should address:

- Restoration of authorized source access.
- Recovery of stored observations.
- Reprocessing rules.
- Duplicate detection after reconnection.
- Audit continuity.
- Verification of calculation outputs after recovery.

Recovery procedures must be tested before production deployment.

### 14.5 Safe degradation

If acquisition, processing or reporting becomes unavailable, the platform must fail without affecting plant control or safety functions.

The plant must remain independent of the monitoring platform for safe process operation.

## 15. Validation and Testing Requirements

Before implementation or connection to plant systems, the following testing activities should be defined and documented.

### 15.1 Data-model testing

Verify that observation records preserve source identifiers, timestamps, units, classifications and quality statuses.

### 15.2 Mapping testing

Verify that equipment, process-variable and source mappings are unique where required, traceable and supported by approved evidence.

### 15.3 Calculation testing

Test calculation implementations against independently checked engineering examples, including invalid inputs, missing inputs, zero denominators, negative or non-positive flows where prohibited, and incomplete time periods.

### 15.4 Data-quality testing

Test missing, stale, duplicated, conflicting, malformed and out-of-range records.

### 15.5 Security testing

Verify access restrictions, read-only enforcement, authentication, authorization, audit logging and relevant network controls.

### 15.6 Failure and recovery testing

Test communication interruption, processing failure, storage interruption and recovery without affecting plant control systems.

### 15.7 AI analytics testing

Any future AI-assisted function must be evaluated using documented datasets, known limitations and appropriate performance measures.

Synthetic test data must be clearly distinguished from actual plant observations.

### 15.8 Acceptance

Testing and acceptance criteria must be agreed by the responsible engineering, operations, IT and OT cybersecurity stakeholders before implementation.

## 16. Outstanding Engineering and Implementation Decisions

The following items remain unresolved and must not be assumed:

1. Confirm the reference capacity basis: crude-oil feed or finished refined-oil production.
2. Verify the actual plant equipment inventory and equipment-to-asset-tag mapping.
3. Verify available instruments, measurement ranges, units and calibration status.
4. Verify the actual PLC, DCS, SCADA and historian environment, if present.
5. Identify approved read-only interfaces and their technical restrictions.
6. Verify the existing OT network architecture and security zones.
7. Identify available laboratory and operator-record systems.
8. Define source timestamp conventions and time synchronization.
9. Define approved data-retention and backup requirements.
10. Select and approve the future monitoring infrastructure and software components.
11. Define user roles, identity management and audit requirements.
12. Agree engineering validation and approval responsibilities.
13. Define reporting frequency and operational review arrangements.
14. Establish AI analytics validation and governance requirements.
15. Complete a formal security and operational risk assessment before any plant connection.

No specific cloud provider, protocol, database, historian, server, gateway, PLC vendor or DCS vendor is selected by this document.

## 17. Relationship to Other Engineering Documents

This architecture is intended to complement, not replace, the project's engineering documents.

| Project document | Relationship to this architecture |
|---|---|
| `desmet-100tpd-refinery-guide.md` | Provides the preliminary refinery process and technology context |
| `chemical-refining-process-basis.md` | Defines the documented chemical-refining process basis |
| `refinery-equipment-register.md` | Provides equipment identifiers and equipment descriptions |
| `refinery-process-variable-dictionary.md` | Defines process-variable identifiers and variable descriptions |
| `refinery-process-calculations-and-engineering-basis.md` | Provides engineering calculation definitions and safeguards |
| `README.md` | Describes project purpose, scope and safety restrictions |

The architecture does not replace any of these engineering documents or establish new process design limits.

Where a conflict is identified, the relevant engineering document must be reviewed and the discrepancy resolved through controlled engineering revision.

## 18. Development and Approval Status

This document describes a proposed logical architecture for a future read-only refinery monitoring platform.

It does not demonstrate that:

- Plant data has been connected.
- Instruments or source tags have been verified.
- A historian or monitoring server has been installed.
- Network segmentation or read-only gateways have been implemented.
- Live OT cybersecurity monitoring is operational.
- AI analytics have been validated against live plant data.
- The architecture has received plant engineering or cybersecurity approval.

The next development activities should include source and asset verification, detailed data mapping, interface assessment, security-zone design, implementation planning and stakeholder review.

Any future implementation must preserve the project's read-only philosophy and must not introduce autonomous process control or unauthorized access to plant systems.

**Document status: Preliminary — proposed logical architecture, pending engineering, operational and OT cybersecurity review.**
