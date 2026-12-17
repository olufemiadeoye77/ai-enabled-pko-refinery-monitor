	# Refinery Monitoring Data Model and Database Schema Design

## Document Control

| Field | Description |
|---|---|
| Project | AI-Enabled Desmet PKO Refinery Monitoring and OT Security Platform |
| Document ID | PKO-DATA-DB-001 |
| Document title | Refinery Monitoring Data Model and Database Schema Design |
| Stage | Stage 2E |
| Document status | Preliminary |
| Database reference | PostgreSQL |
| Database compatibility objective | PostgreSQL, MySQL and Microsoft SQL Server |
| Process coverage | Chemical refining and physical refining |
| System operating boundary | Read-only monitoring and defensive OT security |
| Implementation status | Design only; no database deployed |
| Plant integration status | Not implemented; plant verification and authorization pending |

## 1. Purpose

This document defines a preliminary relational data model and database
schema design for the refinery monitoring platform.

It translates the logical monitoring architecture into proposed data
entities, relationships, field definitions, primary keys, foreign keys,
integrity requirements and database implementation considerations.

The design is intended to support:

- Equipment and process-variable reference information.
- Approved data-source definitions and source mappings.
- Original and normalized process observations.
- Data-quality assessments, flags and verification records.
- Process-boundary traceability.
- Engineering calculation execution and result provenance.
- OT security events and audit records.
- Controlled configuration and access management.
- Historical reporting and future analytics.

The database is intended to support monitoring, traceability and
decision-support functions. It is not a process-control database.

## 2. Scope and Design Principles

### 2.1 Included scope

The proposed model covers the logical storage of reference information,
observations, calculation records, quality information, security events
and audit information.

It provides a proposed relational structure that can be implemented
using a suitable relational database management system.

### 2.2 Excluded scope

This document does not establish:

- An as-built refinery database.
- Actual PLC, DCS, SCADA or historian tags.
- Installed instruments or verified measurement points.
- Actual plant network addresses, protocols or server locations.
- A live connection to plant equipment or control systems.
- Approved operating limits, alarms, interlocks or control setpoints.
- Autonomous process control or control-system write-back.
- Approved production, product-release or process-performance decisions.
- A final database vendor, hosting environment or production deployment.

### 2.3 Design principles

The design shall follow these principles:

1. Preserve the distinction between equipment IDs, PV IDs and calculation IDs.
2. Retain original source observations and their provenance.
3. Separate original values from normalized values.
4. Distinguish observation quality status from individual quality flags.
5. Preserve historical configuration and calculation versions.
6. Do not silently replace missing, invalid or unverified values.
7. Do not treat calculated values as measured values.
8. Apply explicit relationships rather than inferring them from names.
9. Use primary keys and foreign keys to maintain referential integrity.
10. Apply least-privilege access and auditable configuration changes.
11. Keep the logical schema portable between supported relational databases.
12. Maintain the platform's read-only boundary from plant control systems.

## 3. Database Architecture and Design Boundaries

### 3.1 Logical data flow

The proposed data flow is:

1. An authorized source provides a record or an authorized user enters
   a permitted record.
2. The acquisition component records source identity and receipt time.
3. Validation checks examine structure, timestamps, units and mappings.
4. The original observation is retained.
5. Any approved normalization is recorded with conversion provenance.
6. Quality assessments and verification information are associated
   with the observation.
7. Eligible observations may be referenced by engineering calculations.
8. Calculation runs, inputs, outputs and evaluation status are retained.
9. Authorized reporting and analytics components retrieve permitted data.

This is a logical design. It does not assert that any source or interface
currently exists at the refinery.

### 3.2 Proposed database groups

| Group | Main purpose |
|---|---|
| Reference data | Equipment, process variables, sources and process boundaries |
| Source configuration | Source mappings and configuration versions |
| Observation data | Original and normalized observations |
| Quality and verification | Quality assessments, flags and verification evidence |
| Engineering calculations | Calculation references, development status, application-specific approval records, runs, inputs and results |
| OT security | Security events and monitoring alerts |
| Governance and audit | Principals, roles, configuration history and audit records |

### 3.3 Database independence

PostgreSQL is the reference implementation target for this design.
The logical entities, relationships and constraints should remain
implementable in MySQL and Microsoft SQL Server.

Vendor-specific features must not become mandatory parts of the
engineering data model without documented justification and approval.

## 4. Entity Identification and Relationships

### 4.1 Identification domains

The following identifiers remain separate:

- Equipment ID: identifies a documented equipment item.
- PV ID: identifies a defined process variable.
- Calculation ID: identifies a documented engineering calculation.
- Source ID: identifies a data source.
- Mapping ID: identifies a configured relationship between a source
  and a project reference.
- Observation ID: identifies an acquired or entered observation.
- Calculation run ID: identifies one execution of a calculation.

An identifier from one domain must not be substituted for an identifier
from another domain.


### 4.2 Proposed entity relationships

The logical relationships include:

- One equipment reference may be associated with multiple PV definitions.
- One PV definition may be associated with multiple equipment items
  through explicit `equipment_pv` records.
- A PV definition may be associated with a process boundary through
  an explicitly approved `source_mapping` that references `pv_id`
  and the exact process-boundary identity and definition version.
- One data source may have multiple source mappings.
- One data source may have multiple ingestion batches.
- One ingestion batch may contain multiple observations.
- One mapping may produce multiple observations over time.
- One observation may have multiple quality flags.
- One observation may have multiple quality assessment history records.
- One observation may have multiple verification records.
- One calculation reference may have multiple calculation runs.
- One calculation reference may have multiple application-specific
  approval records, preserving each approval decision and its history.
- One authorized principal may review multiple calculation approval
  records, with each decision linked to its reviewer.
- One calculation run may use multiple input observations.
- One calculation run may produce one or more result records.
- One security source may produce multiple security events.
- One security event may be associated with multiple security alerts.
- One security event may have no associated alert where no approved
  monitoring rule generates one.
- One security alert may have multiple detection-provenance records
  where additional or alternative supporting evidence is retained.
- One observation, quality flag, calculation run or calculation result
  may be referenced by multiple alert-detection provenance records.
- An alert without an associated security event must have at least one
  valid alert-detection provenance record.
- One principal may have multiple role-assignment records over time.
- One role definition may be associated with multiple principal-role
  assignment records.
- One role definition may have multiple role-permission assignment
  records over time.
- Each role-permission assignment identifies one controlled permission
  and its exact permission-definition version.
- One controlled permission may be assigned to multiple roles through
  explicit role-permission records.
- One authorized principal may perform multiple auditable actions.

Relationships must be explicitly configured and reviewed.


### 4.3 Relationship diagram

The following is a conceptual representation, not an as-built database
or plant connectivity diagram.

```mermaid
erDiagram
    EQUIPMENT ||--o{ EQUIPMENT_PV : associates
    PROCESS_VARIABLE ||--o{ EQUIPMENT_PV : defines
    DATA_SOURCE ||--o{ SOURCE_MAPPING : supplies
    DATA_SOURCE ||--o{ INGESTION_BATCH : supplies
    PROCESS_VARIABLE ||--o{ SOURCE_MAPPING : maps
    EQUIPMENT ||--o{ SOURCE_MAPPING : identifies
    PROCESS_BOUNDARY ||--o{ SOURCE_MAPPING : contextualizes
    SOURCE_MAPPING o|--o{ OBSERVATION : produces
    INGESTION_BATCH o|--o{ OBSERVATION : contains
    OBSERVATION ||--o{ QUALITY_ASSESSMENT : assessed_by
    OBSERVATION ||--o{ QUALITY_FLAG : carries
    OBSERVATION ||--o{ VERIFICATION_RECORD : verified_by
    CALCULATION_REFERENCE ||--o{ CALCULATION_RUN : executes
    CALCULATION_REFERENCE ||--o{ CALCULATION_APPROVAL : has_approval_history
    PRINCIPAL ||--o{ CALCULATION_APPROVAL : reviews
    CALCULATION_RUN ||--o{ CALCULATION_INPUT : uses
    OBSERVATION ||--o{ CALCULATION_INPUT : referenced_by
    CALCULATION_RUN ||--o{ CALCULATION_RESULT : produces
    SECURITY_SOURCE ||--o{ SECURITY_EVENT : records
    SECURITY_EVENT ||--o{ SECURITY_ALERT : may_generate
    SECURITY_ALERT ||--o{ ALERT_DETECTION_PROVENANCE : has_evidence
    OBSERVATION o|--o{ ALERT_DETECTION_PROVENANCE : supports
    QUALITY_FLAG o|--o{ ALERT_DETECTION_PROVENANCE : supports
    CALCULATION_RUN o|--o{ ALERT_DETECTION_PROVENANCE : supports
    CALCULATION_RESULT o|--o{ ALERT_DETECTION_PROVENANCE : supports
    PRINCIPAL ||--o{ PRINCIPAL_ROLE : assigned_to
    PRINCIPAL ||--o{ PRINCIPAL_ROLE : assigned_by
    PRINCIPAL ||--o{ PRINCIPAL_ROLE : revoked_by
    ROLE_DEFINITION ||--o{ PRINCIPAL_ROLE : assigned_as
    ROLE_DEFINITION ||--o{ ROLE_PERMISSION : grants
    PRINCIPAL ||--o{ ROLE_PERMISSION : assigned_by
    PRINCIPAL ||--o{ ROLE_PERMISSION : revoked_by
    PRINCIPAL ||--o{ AUDIT_EVENT : performs
```

The diagram omits implementation details and does not imply that
all relationships are mandatory for every record.

## 5. Equipment and Process-Variable Reference Tables

### 5.1 `equipment`

Purpose: store the project's controlled equipment reference register.

| Proposed field | Logical type | Requirement |
|---|---|---|
| equipment_id | VARCHAR | Primary key; project equipment ID |
| equipment_name | VARCHAR | Required |
| equipment_description | TEXT | Optional |
| equipment_category | VARCHAR | Required where classified |
| process_area | VARCHAR | Optional |
| register_reference | VARCHAR | Document reference |
| verification_status | VARCHAR | Required |
| effective_from | TIMESTAMP | Optional |
| effective_to | TIMESTAMP | Optional |
| record_version | INTEGER | Required |
| created_at | TIMESTAMP | Required |
| updated_at | TIMESTAMP | Required |

Equipment IDs must correspond to the project equipment register.
They do not prove the existence or identity of an installed plant asset.

### 5.2 `process_variable`

Purpose: store controlled process-variable definitions.

| Proposed field | Logical type | Requirement |
|---|---|---|
| pv_id | VARCHAR | Primary key |
| pv_name | VARCHAR | Required |
| description | TEXT | Required |
| process_stage | VARCHAR | Required where defined |
| default_unit | VARCHAR | Optional |
| data_classification | VARCHAR | Required |
| expected_data_type | VARCHAR | Required |
| measurement_context | TEXT | Optional |
| dictionary_reference | VARCHAR | Required |
| definition_version | INTEGER | Required |
| verification_status | VARCHAR | Required |
| created_at | TIMESTAMP | Required |

A PV definition does not establish that a physical instrument,
signal or historian tag exists.

### 5.3 `equipment_pv`

Purpose: explicitly associate equipment references with PV definitions.

| Proposed field | Logical type | Requirement |
|---|---|---|
| equipment_pv_id | UUID or VARCHAR | Primary key |
| equipment_id | VARCHAR | Foreign key |
| pv_id | VARCHAR | Foreign key |
| relationship_description | TEXT | Required |
| verification_status | VARCHAR | Required |
| effective_from | TIMESTAMP | Optional |
| effective_to | TIMESTAMP | Optional |
| configuration_version | INTEGER | Required |

The relationship must not be inferred from matching names alone.

## 6. Data Sources and Source Mappings

### 6.1 `data_source`

Purpose: identify an authorized source of records.

| Proposed field | Logical type | Requirement |
|---|---|---|
| source_id | UUID or VARCHAR | Primary key |
| source_name | VARCHAR | Required |
| source_type | VARCHAR | Required |
| source_description | TEXT | Optional |
| owning_system | VARCHAR | Optional |
| source_timezone | VARCHAR | Optional |
| source_verification_status | VARCHAR | Required |
| authorization_reference | VARCHAR | Optional |
| configuration_version | INTEGER | Required |
| created_at | TIMESTAMP | Required |

Possible source categories include approved manual records, laboratory
records, authorized historians and future read-only interfaces.
These are design categories, not verified installed sources.

### 6.2 `source_mapping`

Purpose: define an explicitly reviewed relationship between a source
identifier and project reference information.

| Proposed field | Logical type | Requirement |
|---|---|---|
| mapping_id | UUID or VARCHAR | Primary key; unique immutable configuration record |
| mapping_series_id | UUID or VARCHAR | Required controlled identifier for the logical mapping series |
| source_id | UUID or VARCHAR | Foreign key |
| original_source_identifier | VARCHAR | Required |
| equipment_id | VARCHAR | Optional foreign key |
| pv_id | VARCHAR | Optional foreign key |
| process_boundary_id | VARCHAR | Optional; part of the composite foreign key to process_boundary |
| process_boundary_definition_version | INTEGER | Required with process_boundary_id; identifies the exact boundary definition version |
| source_unit | VARCHAR | Optional |
| target_unit | VARCHAR | Optional |
| conversion_rule_reference | VARCHAR | Optional |
| verification_status | VARCHAR | Required |
| approval_reference | VARCHAR | Optional |
| effective_from | TIMESTAMP | Required where activated |
| effective_to | TIMESTAMP | Optional |
| configuration_version | INTEGER | Required |
| created_at | TIMESTAMP | Required |

The optional source_mapping.conversion_rule_reference is mapping-level
metadata that may identify a candidate or intended conversion rule
associated with the mapping configuration. It does not execute a
conversion, require that a conversion be performed, or establish that
a conversion was actually applied. The exact conversion rule reference
and version used for a normalized result must be recorded separately
in normalized_observation.

At least one applicable project reference or process context must be
provided according to the approved mapping rules.

A mapping must not become active solely because its source identifier
resembles an equipment ID or PV ID.

### 6.3 Mapping history

Changes to mappings must be versioned.

A prior mapping must remain recoverable so that historical observations
can be interpreted using the configuration that applied when they
were acquired.

Retired mappings should be made inactive through controlled status
and effective-date handling rather than silently deleted.

Each logical mapping series must have a stable mapping_series_id.
Every distinct mapping configuration must be retained as a separately
identifiable source_mapping record with its own unique mapping_id.

The configuration_version must be a positive integer that identifies
the revision within its mapping series. The combination of
mapping_series_id and configuration_version must be unique.
The first configuration must use the documented initial version,
and each subsequent approved configuration must use the next
version in that series.

A change to mapping content must create a new source_mapping record
with a new mapping_id and the next configuration_version in the same
mapping_series_id. Existing configuration records must not be
overwritten. The mapping_series_id is a logical lineage reference;
its physical implementation must use a controlled, consistently
enforced reference strategy. This logical identifier does not, by
itself, define a separate mapping_series entity or require a foreign-key
relationship to such an entity. Any physical implementation must
document how mapping-series identity and uniqueness are enforced.

The effective periods of mappings for the same source identifier and
applicable project context must not produce more than one eligible
mapping at the same applicable time. Mapping context must account for
the relevant equipment, PV and process-boundary references. Any
ambiguous mapping resolution must be rejected or held for review.

## 7. Original and Normalized Observations

### 7.1 `observation`

Purpose: retain the original acquired or entered observation.

| Proposed field | Logical type | Requirement |
|---|---|---|
| observation_id | UUID or VARCHAR | Primary key |
| source_id | UUID or VARCHAR | Foreign key |
| mapping_id | UUID or VARCHAR | Foreign key, where mapped |
| mapping_configuration_version | INTEGER | Required where mapping_id is populated |
| equipment_id | VARCHAR | Optional foreign key |
| pv_id | VARCHAR | Optional foreign key |
| process_boundary_id | VARCHAR | Optional; part of the composite foreign key to process_boundary |
| process_boundary_definition_version | INTEGER | Required with process_boundary_id; identifies the exact boundary definition version |
| original_source_identifier | VARCHAR | Required |
| original_value | DECIMAL or TEXT | Required according to source type |
| original_unit | VARCHAR | Optional where applicable |
| observation_timestamp | TIMESTAMP | Required where available |
| source_timezone | VARCHAR | Optional |
| source_utc_offset | VARCHAR | Optional |
| acquisition_timestamp | TIMESTAMP | Required |
| data_classification | VARCHAR | Required |
| source_record_reference | VARCHAR | Optional |
| source_record_hash | VARCHAR | Optional |
| ingestion_batch_id | UUID or VARCHAR | Optional |
| record_version | INTEGER | Required |
| created_at | TIMESTAMP | Required |

The implementation must preserve the original reported value, unit,
source identifier and available timestamp information.

A missing source timestamp must be represented explicitly and must
not be replaced with an invented observation time.

The acquisition timestamp must not be substituted for the observation
timestamp.

Where mapping_id is populated, the observation must preserve the
configuration_version of the source_mapping used to interpret the
original source record. The mapping_configuration_version must be
required for a mapped observation and must identify the exact mapping
configuration applicable when the observation was acquired or entered.

The observation source_id and original_source_identifier must agree
with the referenced source_mapping. Where equipment_id, pv_id or
process_boundary_id is populated on the observation, each value must
agree with the corresponding reference in that mapping. A conflicting
reference must be rejected rather than silently accepted or substituted.

Historical interpretation must use the preserved mapping identifier
and mapping configuration version, not assume that the latest mapping
configuration was applicable at the time of acquisition. Where
mapping_id is absent, the record must follow an explicitly approved
unmapped-record handling rule and must not imply that a source mapping
was verified.

### 7.2 Value representation

Where observations are numeric, a suitably precise decimal type should
be used.

Textual states, laboratory remarks and non-numeric source values must
not be forced into numeric fields.

The selected implementation may use a typed value structure or
separate numeric and textual value columns, provided the original
source representation remains recoverable.

### 7.3 `normalized_observation`

Purpose: retain a normalized representation without overwriting the
original observation.

| Proposed field | Logical type | Requirement |
|---|---|---|
| normalized_observation_id | UUID or VARCHAR | Primary key |
| observation_id | UUID or VARCHAR | Foreign key |
| normalized_value | DECIMAL or TEXT | Required when normalization succeeds |
| normalized_unit | VARCHAR | Required where applicable |
| conversion_rule_reference | VARCHAR | Required when a conversion rule is applied; otherwise null |
| conversion_rule_version | VARCHAR | Required with conversion_rule_reference; otherwise null |
| normalization_status | VARCHAR | Required |
| processing_timestamp | TIMESTAMP | Required |
| warning_reference | VARCHAR | Optional |

A normalization failure must not destroy or replace the original value.

A normalized value is not independent evidence that the source
measurement was accurate.

Where normalization applies a conversion rule, the normalized
record must retain both the exact conversion_rule_reference and
conversion_rule_version used. Both fields are required together;
neither may be populated without the other.

Each referenced conversion-rule version must be immutable and
remain retrievable for historical interpretation and audit.
A change to a conversion rule must create a separately identifiable
version rather than overwrite a version already used by a normalized
observation.

Where no conversion is performed, both conversion-rule fields must
remain null. A normalized result must not imply that a conversion
rule was applied when none was used.

### 7.4 `ingestion_batch`

Purpose: optionally group records received during one acquisition
or controlled import operation.

| Proposed field | Logical type | Requirement |
|---|---|---|
| ingestion_batch_id | UUID or VARCHAR | Primary key |
| source_id | UUID or VARCHAR | Foreign key |
| batch_started_at | TIMESTAMP | Required |
| batch_completed_at | TIMESTAMP | Optional |
| received_record_count | BIGINT | Required |
| accepted_record_count | BIGINT | Required |
| rejected_record_count | BIGINT | Required |
| batch_status | VARCHAR | Required |
| error_summary | TEXT | Optional |

Batch counts must reconcile with the records processed under the
documented ingestion rules.

The ingestion rules must define what constitutes one received record
and how accepted, rejected and duplicate deliveries are counted.
Each received record must have a traceable processing outcome.
Where every received record has one mutually exclusive terminal
disposition, received_record_count must equal the sum of
accepted_record_count and rejected_record_count. Any alternative
counting arrangement must have an explicit reconciliation rule.

Duplicate deliveries must be counted and handled according to the
documented duplicate identity strategy. A recognized repeated delivery
must not silently create another accepted observation. Duplicate
handling must preserve the original source evidence and its outcome.

## 8. Quality Assessments, Flags and Verification

### 8.1 `quality_assessment`

Purpose: retain an overall quality assessment for an observation.

| Proposed field | Logical type | Requirement |
|---|---|---|
| quality_assessment_id | UUID or VARCHAR | Primary key |
| observation_id | UUID or VARCHAR | Foreign key |
| overall_quality_status | VARCHAR | Required |
| eligibility_status | VARCHAR | Required |
| assessment_timestamp | TIMESTAMP | Required |
| ruleset_version | VARCHAR | Required |
| assessment_reason | TEXT | Optional |
| supersedes_assessment_id | UUID or VARCHAR | Optional self-reference |

The proposed overall status vocabulary includes:

- VALID
- INVALID
- STALE
- MISSING
- CONFLICTING
- UNVERIFIED
- NOT_EVALUATED

The eligibility status must be maintained separately from the
overall quality status. The proposed eligibility vocabulary includes:

- ELIGIBLE
- INELIGIBLE
- CONDITIONAL
- NOT_EVALUATED

The active assessment must be determined through an explicit
supersession relationship or another approved version-control
mechanism. Timestamp ordering alone must not be treated as proof
that an assessment supersedes another assessment.

Superseded assessments, their assessment timestamps and their
ruleset versions must remain available for historical review.

For each observation, the approved implementation must identify
the current assessment unambiguously. Where supersession
relationships are used, an assessment must not supersede itself,
and the active supersession chain must not contain conflicting
branches that leave multiple assessments classified as current.
The implementation must enforce no more than one current
assessment per observation. If another approved version-control
mechanism is selected, it must provide equivalent unambiguous
current-assessment identification.

### 8.2 `quality_flag`

Purpose: record individual quality conditions independently from
the overall quality status.

| Proposed field | Logical type | Requirement |
|---|---|---|
| quality_flag_id | UUID or VARCHAR | Primary key |
| observation_id | UUID or VARCHAR | Foreign key |
| flag_code | VARCHAR | Required |
| flag_state | VARCHAR | Required |
| raised_at | TIMESTAMP | Required |
| cleared_at | TIMESTAMP | Optional |
| rule_version | VARCHAR | Required |
| reason | TEXT | Required |
| reviewed_by_principal_id | UUID or VARCHAR | Optional foreign key to principal; populated where the reviewer is resolved |
| reviewed_by_identity_reference | VARCHAR | Optional authenticated identity reference; required when a review has occurred |
| reviewed_by_identity_resolution_status | VARCHAR | Optional; required when a review has occurred |

Proposed flag codes include:

- STALE
- SOURCE_UNVERIFIED
- INSTRUMENT_UNVERIFIED
- TIMESTAMP_INVALID
- UNIT_UNVERIFIED
- DUPLICATE
- CONFLICTING_VALUE
- PROCESS_BOUNDARY_UNVERIFIED

The proposed flag-state vocabulary is:

- ACTIVE
- CLEARED

Multiple flags may apply to one observation simultaneously.

A flag must not silently clear another flag or change the overall
quality status without an explicit assessment.

The implementation should preserve the flag's raised and cleared
timestamps and maintain a traceable history of flag-state changes.

An append-only `quality_flag_event` record is a candidate design
for retaining individual flag events. Proposed fields include:

| Proposed field | Logical type | Requirement |
|---|---|---|
| quality_flag_event_id | UUID or VARCHAR | Primary key |
| quality_flag_id | UUID or VARCHAR | Foreign key |
| event_type | VARCHAR | Required |
| event_timestamp | TIMESTAMP | Required |
| event_sequence | BIGINT | Required; positive and unique within each quality_flag |
| actor_principal_id | UUID or VARCHAR | Optional foreign key to principal; populated where the actor is resolved |
| actor_identity_reference | VARCHAR | Required authenticated identity reference |
| actor_identity_resolution_status | VARCHAR | Required; RESOLVED or UNRESOLVED |
| event_reason | TEXT | Required |

The permitted event types and transition rules require approval
before implementation. A cleared flag must not be silently
reopened or overwritten without a traceable event.

### 8.3 `verification_record`

Purpose: record verification activities and their evidence.

| Proposed field | Logical type | Requirement |
|---|---|---|
| verification_id | UUID or VARCHAR | Primary key |
| subject_type | VARCHAR | Required |
| subject_id | VARCHAR | Required |
| verification_type | VARCHAR | Required |
| verification_status | VARCHAR | Required |
| verification_date | TIMESTAMP | Required |
| reviewer_principal_id | UUID or VARCHAR | Optional foreign key to principal; populated where the reviewer is resolved |
| reviewer_identity_reference | VARCHAR | Required authenticated identity reference |
| reviewer_identity_resolution_status | VARCHAR | Required; RESOLVED or UNRESOLVED |
| evidence_reference | VARCHAR | Optional |
| approval_reference | VARCHAR | Optional |
| comments | TEXT | Optional |
| record_version | INTEGER | Required |

Verification types may include source, field, laboratory, instrument
and engineering verification.

A software validation result must not be treated as proof of instrument
calibration or engineering approval.

Verification must be interpreted within its documented subject,
scope, evidence and applicable configuration. A verification
record must not be assumed to remain valid indefinitely where
the subject, scope, evidence or relevant configuration changes.

Permitted verification-status values and status transitions must
be governed by an approved verification workflow.

The subject reference must be validated against the relevant entity
type by application logic or an approved relational design.

## 9. Process Boundaries and Historical Records

### 9.1 `process_boundary`

Purpose: identify controlled process or accounting boundaries.

| Proposed field | Logical type | Requirement |
|---|---|---|
| process_boundary_id | VARCHAR | Stable logical boundary identifier; part of the composite primary key |
| boundary_name | VARCHAR | Required for this definition version |
| boundary_description | TEXT | Required |
| boundary_type | VARCHAR | Required |
| process_route | VARCHAR | Optional |
| process_stage | VARCHAR | Required |
| boundary_reference | VARCHAR | Required |
| verification_reference | VARCHAR | Optional |
| verification_status | VARCHAR | Required |
| definition_version | INTEGER | Positive integer; part of the composite primary key with process_boundary_id |
| effective_from | TIMESTAMP | Optional |
| effective_to | TIMESTAMP | Optional |

Process boundaries must be consistent with the governing engineering
documentation.

Candidate boundary types include:

- PROCESS
- INVENTORY
- TRANSFER
- PRODUCTION
- ACCOUNTING

The final vocabulary requires engineering and design approval.

The `process_boundary_id` identifies the stable logical boundary.
Each immutable definition revision is identified by the combination
of `process_boundary_id` and `definition_version`. This combination
must be the primary key, or be enforced as an equivalent unique
composite key referenced by dependent records.

The `definition_version` must be a positive integer, unique within
its process_boundary_id, and assigned using a documented sequential
versioning rule. A change to boundary definition content must create
a new version. Existing versions must not be overwritten or reused.

Where both effective dates are supplied, `effective_to` must be later
than `effective_from`. Where effective periods are used to determine
historical applicability, their boundaries must be unambiguous and
must not overlap for the same process_boundary_id. An effective
period must not be used to imply that a definition was approved or
verified when it was not.

Every dependent record that identifies a process boundary must retain
both process_boundary_id and the exact definition version. The
composite reference must resolve to one retained process_boundary
definition. Historical observations and calculation runs must
therefore resolve to the exact boundary definition applicable to
their recorded context, rather than the latest available version.

A tank inventory boundary, filtration boundary, transfer boundary
and production boundary must not be treated as interchangeable.

### 9.2 Historical interpretation

Historical observations must remain associated with the source
mapping and its configuration version, and with the exact process
boundary definition version applicable to the record.

Calculation runs must likewise retain the exact process boundary
definition version used for their execution or reporting context.
A later change in equipment mapping, unit conversion or process
definition must not silently rewrite historical meaning.

### 9.3 Corrections and replacements

Corrections must be represented through traceable replacement,
supersession or correction records.

The original observation must remain recoverable.

A structured `observation_correction` record is a candidate design
for documenting corrections. Proposed fields include:

| Proposed field | Logical type | Requirement |
|---|---|---|
| correction_id | UUID or VARCHAR | Primary key |
| original_observation_id | UUID or VARCHAR | Foreign key; unique as a direct predecessor in the correction chain |
| replacement_observation_id | UUID or VARCHAR | Foreign key; unique as a direct replacement in the correction chain |
| correction_type | VARCHAR | Required |
| correction_reason | TEXT | Required |
| correction_timestamp | TIMESTAMP | Required |
| actor_principal_id | UUID or VARCHAR | Optional foreign key to principal; populated where the actor is resolved |
| actor_identity_reference | VARCHAR | Required authenticated identity reference |
| actor_identity_resolution_status | VARCHAR | Required; RESOLVED or UNRESOLVED |
| approval_reference | VARCHAR | Optional |

The correction record must preserve the relationship between the
original and replacement observations. The correction workflow,
permitted correction types and approval requirements require
approval before implementation.

The original and replacement observation references must identify
different observation records. A correction record must not use
the same observation as both its original and replacement.

The correction records must form linear, traceable chains. Each
original_observation_id may have no more than one direct replacement,
and each replacement_observation_id may have no more than one direct
predecessor. These uniqueness rules prevent branching and ambiguous
replacement paths.

A replacement observation may itself become the original observation
in a later correction. This permits a sequence of successive
corrections while preserving every preceding relationship. The
resulting chain must remain acyclic. A correction that would create
a cycle, duplicate predecessor, duplicate replacement or ambiguous
lineage must be rejected.

A correction record represents an applied correction relationship,
not merely a proposed or pending correction. Any pending, rejected
or withdrawn correction request must not be represented as an
effective replacement relationship by this candidate entity.
The correction workflow, permitted correction types and approval
requirements remain subject to the approval stated above.

The implementation must distinguish a corrected source record from
a newly acquired observation. The terminal replacement in a valid
correction chain is the latest record in that chain; earlier records
and every correction relationship must remain available for
historical reconstruction.

### 9.4 Missing intervals

Expected but absent observations should be represented through an
explicit missing-data assessment or a separate expected-observation
record where the approved design requires it.

The absence of a database row must not automatically be interpreted
as a measured zero.

## 10. Engineering Calculation Definitions and Execution Records

### 10.1 `calculation_reference`

Purpose: register references to the governing engineering calculation
definitions without duplicating their formulas.

| Proposed field | Logical type | Requirement |
|---|---|---|
| calculation_id | VARCHAR | Primary key |
| calculation_name | VARCHAR | Required |
| governing_document_id | VARCHAR | Required |
| governing_document_version | VARCHAR | Required |
| calculation_definition_version | VARCHAR | Required |
| process_scope | VARCHAR | Required |
| description | TEXT | Required |
| development_status | VARCHAR | Required |
| effective_from | TIMESTAMP | Optional |
| effective_to | TIMESTAMP | Optional |

The `development_status` field shall use the development-status
vocabulary established in the governing Stage 2C calculations document:

- PROPOSED
- DEFINED
- INPUTS_IDENTIFIED
- VALIDATION_PENDING
- TESTED
- ENGINEERING_REVIEWED
- APPROVED
- RETIRED

Development status describes calculation maturity. It does not,
by itself, establish approval for a particular application.

Application-specific approval decisions shall be retained separately
in the proposed `calculation_approval` entity.

The governing engineering document remains:

`refinery-process-calculations-and-engineering-basis.md`

The database stores the calculation reference and execution provenance.
It does not independently redefine or approve engineering formulas.

### 10.2 `calculation_approval`

Purpose: retain application-specific engineering approval decisions
for an identified calculation definition version.

| Proposed field | Logical type | Requirement |
|---|---|---|
| calculation_approval_id | UUID or VARCHAR | Primary key |
| calculation_id | VARCHAR | Foreign key to calculation_reference |
| calculation_definition_version | VARCHAR | Required |
| application_scope | VARCHAR | Required |
| approval_status | VARCHAR | Required |
| reviewer_principal_id | UUID or VARCHAR | Required foreign key to principal |
| decision_timestamp | TIMESTAMP | Required |
| effective_from | TIMESTAMP | Optional |
| effective_to | TIMESTAMP | Optional |
| approval_reference | VARCHAR | Required |
| evidence_reference | VARCHAR | Required |
| decision_reason | TEXT | Required |
| supersedes_approval_id | UUID or VARCHAR | Optional self-reference to a prior approval record |

The application scope must identify the specific approved use.
Examples include MONITORING, REPORTING and ENGINEERING_ANALYSIS.
The approved scope must not be interpreted as authorization for
process control, automatic chemical dosing, equipment protection,
alarm or trip configuration, safety instrumented functions or plant
operating procedures.

The approval status shall use a controlled vocabulary. Proposed
decision states are APPROVED, REJECTED, SUSPENDED, WITHDRAWN and
EXPIRED. The approved workflow must define permitted transitions
and the meaning of each state.

Each decision must identify the exact calculation definition version,
authorized reviewer, decision timestamp, approval reference and
supporting evidence. The evidence must be retrievable and sufficient
to establish the decision and its application scope.

Approval records are historical decision records. A new decision
must create a new approval record rather than silently overwrite
an earlier decision. Where a decision supersedes an earlier one,
the superseded record must remain traceable. Effective dates and
supersession relationships must not create ambiguous concurrent
approval for the same calculation version and application scope.

**APPROVAL DECISION TEMPORAL RESOLUTION**

- `decision_timestamp` records when the approval decision was formally
  recorded. `effective_from` records when that decision takes effect.
  Where `effective_from` is null, the effective start defaults to
  `decision_timestamp`.
- Where `effective_to` is populated, it defines the exclusive end of
  the decision's effective period. Where it is null, no pre-declared
  end time is recorded. The effective interval is
  `[effective_from, effective_to)`.
- An `APPROVED` decision authorizes only the identified calculation
  definition version and application scope during its applicable
  effective period, subject to any later effective decision in its
  supersession chain.
- `REJECTED`, `SUSPENDED`, `WITHDRAWN` and `EXPIRED` decisions do not
  authorize approved-use execution. Their effective dates and
  supersession relationships must identify when the corresponding
  non-approval decision takes effect.
- A `supersedes_approval_id` reference must identify a prior decision
  for the same `calculation_id`, `calculation_definition_version`
  and `application_scope`. Supersession chains must not contain
  cycles or contradictory branches that prevent deterministic
  historical resolution.
- For any point in time, the approval history must resolve to no more
  than one applicable decision for a given calculation definition
  version and application scope. Conflicting or overlapping applicable
  decisions must be rejected or resolved through an authorized,
  auditable correction process.
- A later decision must not silently change the historical effective
  status of an earlier decision before the later decision's effective
  start. Retroactive corrections, where exceptionally authorized,
  must preserve the original decision, correction authority, reason,
  evidence and audit history.
- Historical calculation-run approval validation must resolve the
  applicable decision as of the run's `execution_timestamp`, not
  merely inspect the latest approval record or its present status.


An APPROVED decision applies only to the stated calculation version
and application scope. A change to the calculation definition
requires a separately evaluated approval decision. Development
status and application approval status must remain distinct.

The presence of an approval record does not authorize plant-control
or safety-system interaction. Any extension beyond the approved
monitoring, reporting or engineering-analysis scope requires
separate engineering, organizational and applicable management
of change and functional-safety review.

### 10.3 `calculation_run`

Purpose: record an individual execution or evaluation.

| Proposed field | Logical type | Requirement |
|---|---|---|
| calculation_run_id | UUID or VARCHAR | Primary key |
| calculation_id | VARCHAR | Foreign key |
| calculation_definition_version | VARCHAR | Required |
| run_classification | VARCHAR | Required; controlled values: APPROVED_USE, EXPLORATORY, DEVELOPMENT |
| application_scope | VARCHAR | Required; identifies the intended calculation use, such as MONITORING, REPORTING or ENGINEERING_ANALYSIS |
| calculation_approval_id | UUID or VARCHAR | Optional foreign key to calculation_approval; required for APPROVED_USE runs |
| execution_timestamp | TIMESTAMP | Required |
| reporting_period_start | TIMESTAMP | Optional |
| reporting_period_end | TIMESTAMP | Optional |
| process_boundary_id | VARCHAR | Optional; part of the composite foreign key to process_boundary |
| process_boundary_definition_version | INTEGER | Required with process_boundary_id; identifies the exact boundary definition version |
| evaluation_status | VARCHAR | Required |
| ruleset_version | VARCHAR | Optional |
| execution_principal_id | UUID or VARCHAR | Optional foreign key to principal; populated where the executor is resolved |
| execution_identity_reference | VARCHAR | Required authenticated identity reference |
| execution_identity_resolution_status | VARCHAR | Required; RESOLVED or UNRESOLVED |
| warning_summary | TEXT | Optional |

A run must preserve the exact calculation definition version used.

### 10.4 `calculation_input`

Purpose: identify every input used or considered by a calculation run.

| Proposed field | Logical type | Requirement |
|---|---|---|
| calculation_input_id | UUID or VARCHAR | Primary key |
| calculation_run_id | UUID or VARCHAR | Foreign key |
| observation_id | UUID or VARCHAR | Optional foreign key |
| source_calculation_result_id | UUID or VARCHAR | Optional foreign key |
| source_reference | VARCHAR | Optional reference to an approved source or reference record |
| source_actor_identity | VARCHAR | Optional identity of the person or system supplying the input |
| source_evidence_reference | VARCHAR | Optional supporting evidence reference |
| input_reason | TEXT | Optional explanation of the input or its unavailability |
| input_source_type | VARCHAR | Required |
| input_name | VARCHAR | Required |
| input_numeric_value | DECIMAL | Optional |
| input_text_value | TEXT | Optional |
| input_unit | VARCHAR | Optional |
| input_classification | VARCHAR | Required |
| input_quality_status | VARCHAR | Required |
| conversion_reference | VARCHAR | Optional |
| input_role | VARCHAR | Required |

The numeric and text value fields are mutually exclusive; both
must not be populated for the same calculation input. Where a
value was supplied or is available, it must be retained in the
appropriate value field even if it is later assessed as stale,
invalid, conflicting or otherwise ineligible. Both value fields
may be null only where no input value was supplied or is available.
In that case, the required input_quality_status must record the
applicable quality state, and input_reason or supporting evidence
must explain the absence where necessary. A missing value must
not be represented by an invented zero or placeholder value.

The proposed input-source vocabulary includes:

- OBSERVATION
- CALCULATION_RESULT
- APPROVED_REFERENCE
- MANUAL_ENTRY

The source reference must be consistent with the declared input
source type:

- OBSERVATION must identify the originating observation through
  `observation_id`.
- CALCULATION_RESULT must identify the originating result through
  `source_calculation_result_id`.
- APPROVED_REFERENCE must identify the approved reference through
  `source_reference` and retain supporting evidence through
  `source_evidence_reference` where applicable.
- MANUAL_ENTRY must identify the supplying person or authorized
  system through `source_actor_identity` and retain an appropriate
  reason or supporting evidence.

References must resolve to identifiable records or documented
evidence. A manual entry must not be presented as a measured
observation merely because it is stored as a calculation input.

Where an input is derived from another calculation, its originating
calculation result must also be traceable.

An input must not be represented as a measured observation unless
that classification is supported by its provenance.

### 10.5 `calculation_result`

Purpose: retain calculation outputs and their evaluation state.

| Proposed field | Logical type | Requirement |
|---|---|---|
| calculation_result_id | UUID or VARCHAR | Primary key |
| calculation_run_id | UUID or VARCHAR | Foreign key |
| result_name | VARCHAR | Required |
| result_numeric_value | DECIMAL | Optional |
| result_text_value | TEXT | Optional |
| result_unit | VARCHAR | Optional |
| result_status | VARCHAR | Required |
| result_timestamp | TIMESTAMP | Required |
| warning_reference | TEXT | Optional |

The numeric and text result fields are mutually exclusive.
Both must not be populated for the same result record.

A dimensional numeric result must retain its applicable unit.
A NOT_EVALUATED result must not be assigned an invented numeric value.

A valid mathematical result does not independently establish process
performance, product quality or operational acceptability.

### 10.6 Calculation provenance

Each result must be traceable to:

- Calculation ID and definition version.
- Calculation run.
- Input observation IDs or other approved input references.
- Originating calculation-result IDs where derived inputs are used.
- Input source types, classifications and quality assessments.
- Original input values and units, where available.
- Normalized input values and units, where conversion is performed.
- Unit conversion details.
- Process boundary.
- Reporting period.
- Execution timestamp.
- Evaluation status and warnings.

## 11. Calculation Inputs and Results

### 11.1 Input eligibility

Before execution, the calculation component must evaluate the
requirements defined by the governing calculation.

These may include:

- Input availability.
- Input quality and verification eligibility.
- Input source-reference validity.
- Derived-input lineage and originating calculation-result validity.
- Unit compatibility.
- Process-boundary compatibility.
- Timestamp and reporting-period compatibility.
- Denominator validity.
- Operating-time or flow requirements.
- Applicable calculation definition version.

### 11.2 Ineligible inputs

Missing, conflicting, stale, invalid or unverified inputs must be
handled according to the governing calculation's eligibility rules.

The system must not silently substitute zero, assumed values or
unverified values.

### 11.3 Result status

The result status must distinguish successful evaluation from
NOT_EVALUATED and other approved exception states.

A numerical output must not be displayed as an approved operational
target or process limit merely because a calculation completed.

### 11.4 Reprocessing

Reprocessing must create a traceable new calculation run.

Prior runs and results must remain available for historical review.

Reprocessing must preserve the source calculation-result references
and derivation lineage used by each new run. A new run must not
silently replace the provenance of an earlier run.

The system must retain the calculation definition and input versions
used by each run.

## 12. OT Security Events and Audit Records

### 12.1 `security_source`

Purpose: identify an authorized source of cybersecurity events.

| Proposed field | Logical type | Requirement |
|---|---|---|
| security_source_id | UUID or VARCHAR | Primary key |
| source_name | VARCHAR | Required |
| source_type | VARCHAR | Required |
| source_description | TEXT | Optional |
| source_verification_status | VARCHAR | Required |
| authorization_reference | VARCHAR | Optional |
| configuration_version | INTEGER | Required |

No actual OT security event source or integration is assumed to exist.

### 12.2 `security_event`

Purpose: preserve security events received from authorized sources.

| Proposed field | Logical type | Requirement |
|---|---|---|
| security_event_id | UUID or VARCHAR | Primary key |
| security_source_id | UUID or VARCHAR | Foreign key |
| original_event_identifier | VARCHAR | Optional |
| event_type | VARCHAR | Required |
| event_severity | VARCHAR | Required |
| event_timestamp | TIMESTAMP | Optional |
| acquisition_timestamp | TIMESTAMP | Required |
| source_identity | VARCHAR | Optional |
| affected_asset_reference | VARCHAR | Optional |
| event_description | TEXT | Required |
| event_provenance | TEXT | Required |
| investigation_status | VARCHAR | Required |

An alert or anomaly is an indication for investigation, not proof
of compromise.

Original event information and acquisition provenance must be retained.


The source event timestamp and acquisition timestamp represent
different events and must not be treated as interchangeable.
Where the source provides a valid event timestamp, its original
meaning and available time-zone or offset information must be
preserved. Where the source timestamp is missing, invalid or
ambiguous, the event timestamp must remain unavailable or be
explicitly classified as uncertain. The acquisition timestamp
must not be substituted and presented as the source event time.

Duplicate detection must use a documented event-identity strategy.
Where an original event identifier is available, it should be
evaluated together with the security-source identity and any
necessary source-specific context. Where no reliable original
identifier exists, any alternative duplicate-detection method
must be documented and assessed for possible false matches.

Duplicate ingestion must not silently discard original source
evidence. The implementation must preserve traceability to the
source event and the duplicate-ingestion assessment. Duplicate
detection must not incorrectly merge distinct security events.


### 12.3 `security_alert`

Purpose: record alerts produced by approved monitoring rules.

| Proposed field | Logical type | Requirement |
|---|---|---|
| security_alert_id | UUID or VARCHAR | Primary key |
| security_event_id | UUID or VARCHAR | Optional foreign key |
| alert_rule_reference | VARCHAR | Required |
| alert_rule_version | VARCHAR | Required |
| alert_timestamp | TIMESTAMP | Required |
| alert_severity | VARCHAR | Required |
| alert_status | VARCHAR | Required |
| analyst_principal_id | UUID or VARCHAR | Optional foreign key to principal; populated where the analyst is resolved |
| analyst_identity_reference | VARCHAR | Optional authenticated identity reference; required when an analyst is assigned |
| analyst_identity_resolution_status | VARCHAR | Optional; required when an analyst is assigned |
| investigation_reference | VARCHAR | Optional |

Alerts must not automatically trigger plant control actions.


Alert status values must use an approved, documented vocabulary.
The vocabulary must define the permitted lifecycle transitions,
including the initial status, investigation, resolution and
closure states where applicable.

A status change must record the previous status, new status,
change timestamp and responsible principal or service identity.
The reason or investigation reference must be retained where
applicable.

Alert-status history must be preserved through an append-only
event record or an approved equivalent mechanism. Updating the
current alert status must not erase the previous status or its
history.

An alert may be associated with a security event, but an alert
must also be permitted where an approved monitoring rule detects
an anomaly without a corresponding individual security event.
Such an alert must retain its rule, source and detection
provenance.

Alert creation, status changes and closure must be auditable.
No alert lifecycle transition may initiate a plant control action.


### 12.4 `alert_detection_provenance`

Purpose: retain the supporting evidence and alternative detection
origins associated with an alert produced by an approved monitoring
rule.

| Proposed field | Logical type | Requirement |
|---|---|---|
| alert_detection_provenance_id | UUID or VARCHAR | Primary key |
| security_alert_id | UUID or VARCHAR | Required foreign key to security_alert |
| provenance_type | VARCHAR | Required controlled value |
| observation_id | UUID or VARCHAR | Optional foreign key |
| quality_flag_id | UUID or VARCHAR | Optional foreign key |
| calculation_run_id | UUID or VARCHAR | Optional foreign key |
| calculation_result_id | UUID or VARCHAR | Optional foreign key |
| source_evidence_reference | VARCHAR | Optional approved evidence reference |
| provenance_description | TEXT | Required |
| recorded_at | TIMESTAMP | Required |

The proposed provenance-type vocabulary is:

- PROCESS_OBSERVATION
- QUALITY_FLAG
- CALCULATION_RUN
- CALCULATION_RESULT
- APPROVED_EXTERNAL_EVIDENCE

Each provenance record must identify exactly one evidence origin.
The provenance_type must agree with the corresponding populated
reference field:

- PROCESS_OBSERVATION requires observation_id.
- QUALITY_FLAG requires quality_flag_id.
- CALCULATION_RUN requires calculation_run_id.
- CALCULATION_RESULT requires calculation_result_id.
- APPROVED_EXTERNAL_EVIDENCE requires source_evidence_reference
  and documented authorization for the referenced evidence.

All other origin-reference fields must be null for that provenance
record. A generic untyped identifier must not replace a typed foreign
key or be treated as a validated relationship.

The existing security_alert.security_event_id remains the direct
optional foreign key for an associated cybersecurity event. It must
not be duplicated in this entity. Where security_event_id is absent,
at least one valid alert_detection_provenance record is required.
Where security_event_id is populated, additional provenance records
may retain supporting process, quality, calculation or approved
external evidence.

One alert may have multiple provenance records. Each provenance
record belongs to exactly one alert. Evidence records may be
referenced by multiple provenance records where applicable.

An observation reference must resolve to the original observation
record. A quality-flag reference must resolve to its associated
observation and flag history. A calculation-run or calculation-result
reference must preserve the calculation definition, execution and
input lineage documented in Sections 10 and 11.

The recorded_at timestamp identifies when the provenance record
was retained. It must not replace or be substituted for the original
observation timestamp, calculation execution timestamp or any
originating event timestamp.

Provenance records must be retained through an append-only record
or an approved equivalent history mechanism. Corrections must not
silently overwrite the original evidence attribution.

These are proposed logical relationships. They do not establish
that any source, integration, monitoring engine or analytics
platform is installed, connected or operational.

### 12.5 `audit_event`

Purpose: record relevant user and service actions.

| Proposed field | Logical type | Requirement |
|---|---|---|
| audit_event_id | UUID or VARCHAR | Primary key |
| principal_id | UUID or VARCHAR | Optional foreign key |
| actor_identity_reference | VARCHAR | Required authenticated identity reference |
| actor_identity_resolution_status | VARCHAR | Required; RESOLVED or UNRESOLVED |
| action_type | VARCHAR | Required |
| action_timestamp | TIMESTAMP | Required |
| affected_entity_type | VARCHAR | Optional |
| affected_record_reference | VARCHAR | Optional |
| previous_value_reference | TEXT | Optional |
| new_value_reference | TEXT | Optional |
| authorization_reference | VARCHAR | Optional |
| action_outcome | VARCHAR | Required |
| source_context | TEXT | Optional |

Audit records must be protected against unauthorized modification
and deletion. They must be append-only for ordinary application
roles. Any exceptional privileged maintenance operation must be
authorized, independently controlled and itself auditable.

Audit events must be generated for relevant controlled actions,
including:

- Principal creation, disabling, reactivation and other approved
  identity-lifecycle changes.
- Principal-role assignment, permitted modification, expiry and
  revocation.
- Role-permission assignment and revocation, permission-definition
  changes and changes to permission-management authorization.
- Role creation, retirement and other approved role-definition changes.
- Calculation approval creation, rejection, suspension, withdrawal,
  expiry and supersession.
- Changes to calculation references, development status and
  calculation definition versions.
- Observation correction and replacement operations.
- Quality-assessment creation and supersession.
- Quality-flag activation, clearing, reopening and other approved
  state changes.
- Verification creation, review, status changes and supersession
  where applicable.
- Security-alert creation, assignment, status transitions,
  investigation and closure.
- Changes to source mappings, verification records, access roles,
  role permissions, security settings and engineering configuration.
- Changes to audit configuration, audit retention settings and
  protected audit-record access, including authorized exports.
- Exceptional privileged maintenance affecting audit evidence,
  security configuration or access-control records.

For these actions, the audit record must identify the responsible
principal or service, action, timestamp, affected record, outcome
and applicable authorization reference. Previous and new value
references should be retained where applicable and safe to record.
Approval and evidence references must remain resolvable.

Where an action also creates a domain-specific lifecycle record,
such as a quality_flag_event, security-alert status event,
principal_role assignment or role_permission assignment, the
central audit_event must be linked to that record or retain a
resolvable reference to it. The central audit event supplements
rather than replaces the domain-specific history.

Read access to protected audit records, audit exports and audit
configuration changes must generate auditable activity. Security
monitoring must retain the underlying database or platform evidence
needed to investigate privileged access and security-setting changes.

Audit-event creation must be part of the controlled operation or
otherwise reliably linked to it. A failed audit write must not allow
a controlled change to appear successfully completed without its
required audit evidence.

Sensitive information must not be unnecessarily copied into audit
payloads.

Every audit event must retain actor_identity_reference and
actor_identity_resolution_status. Where the actor resolves to a
registered principal, the status must be RESOLVED and principal_id
must reference that principal. Where the actor cannot be resolved,
the status must be UNRESOLVED and principal_id must remain null.
The available source identity and resolution limitation must be
retained. An unresolved identity must not be represented as a
verified principal.

Audit-record read access must be restricted to authorized roles.
Access to audit records, audit exports and audit configuration
must itself be subject to appropriate access controls and
auditable activity.

Privileged database or platform maintenance must not permit
undocumented alteration or removal of audit evidence. Exceptional
maintenance must use an approved procedure with independent
authorization, documented scope, retained evidence and subsequent
review. The maintenance action and its outcome must be auditable
through a protected mechanism independent of the change being
performed where technically practicable.

Audit evidence must be protected against unauthorized alteration,
deletion and premature retention expiry. Backup and recovery
arrangements must preserve audit records and their integrity.

## 13. Users, Roles and Access Control

### 13.1 `principal`

Purpose: identify an authorized human user or service identity.

| Proposed field | Logical type | Requirement |
|---|---|---|
| principal_id | UUID or VARCHAR | Primary key |
| principal_type | VARCHAR | Required |
| principal_reference | VARCHAR | Required |
| identity_provider_reference | VARCHAR | Required |
| principal_status | VARCHAR | Required |
| created_at | TIMESTAMP | Required |
| disabled_at | TIMESTAMP | Optional |

Authentication credentials and secrets must not be stored as
plaintext application data.

Principal references must identify the authenticated human or
service identity within its applicable identity provider or
authentication domain. Where identifiers are not globally unique,
the identity-provider or domain context must also be retained.

The combination of principal_reference and
identity_provider_reference must uniquely identify a principal.

Principal identity records must not be silently reused for a
different person or service. Disabling a principal must prevent
further access through that principal, subject to approved session
termination and revocation controls.

Principal status values must use an approved and documented
vocabulary. The implementation must distinguish active, disabled
and other applicable lifecycle states.

Disabling a principal must not delete its historical observations,
calculations, approvals, role assignments or audit records.
Historical attribution must remain resolvable after the principal
is disabled.

Reactivation, where permitted, must be authorized and auditable.
A disabled principal must not regain access merely because an
existing role assignment remains in the database.

### 13.2 `role_definition`

Purpose: define approved application roles.

| Proposed field | Logical type | Requirement |
|---|---|---|
| role_id | UUID or VARCHAR | Primary key |
| role_name | VARCHAR | Required |
| role_description | TEXT | Required |
| role_status | VARCHAR | Required |

Role names and identifiers must be unique within the application
role namespace. Role definitions must have controlled lifecycle
states, and retired roles must not be assigned to new principals.

The permissions associated with each role must be explicitly
defined, approved and maintained under configuration control.
A role name alone must not be treated as sufficient evidence of
the permissions it grants.

Changes to role permissions must be authorized, documented and
auditable. Where permission definitions are versioned, the
applicable version must be identifiable for historical review.

Role permissions must follow least privilege. Administrative
permissions must be separated from ordinary monitoring, reporting
and engineering-review permissions.

### 13.3 `role_permission`

Purpose: record the controlled permissions assigned to an application
role, including the exact permission-definition version and the
authorization and identity evidence for each assignment.

| Proposed field | Logical type | Requirement |
|---|---|---|
| role_permission_id | UUID or VARCHAR | Primary key; identifies one permission-assignment lifecycle record |
| role_id | UUID or VARCHAR | Required foreign key to role_definition |
| permission_id | VARCHAR | Required identifier from the controlled permission registry |
| permission_definition_version | VARCHAR or INTEGER | Required exact version of the permission definition |
| assigned_at | TIMESTAMP | Required |
| assigned_by_principal_id | UUID or VARCHAR | Optional foreign key to principal |
| assigned_by_identity_reference | VARCHAR | Required authenticated identity reference |
| assigned_by_identity_resolution_status | VARCHAR | Required; RESOLVED or UNRESOLVED |
| authorization_reference | VARCHAR | Required reference to the approved authorization for the change |
| revoked_at | TIMESTAMP | Optional |
| revoked_by_principal_id | UUID or VARCHAR | Optional foreign key to principal |
| revoked_by_identity_reference | VARCHAR | Optional authenticated identity reference |
| revoked_by_identity_resolution_status | VARCHAR | Optional; RESOLVED or UNRESOLVED |
| revocation_reason | TEXT | Optional |

The permission registry must define stable permission identifiers,
permission descriptions, permitted operations, applicable resource
scope and controlled permission-definition versions. Permission
identifiers and versions must not be inferred from role names.

Each role_permission record must identify one existing role and one
permission definition at an exact version. The referenced permission
definition and its historical meaning must remain resolvable.

A role-permission assignment must be authorized by an identity with
the approved permission-management authority. Its authorization
reference, assigning identity, assignment timestamp and affected
role and permission must be retained.

Where the assigning or revoking identity resolves to a registered
principal, the corresponding principal foreign key must be populated
and the resolution status must be RESOLVED. Where it cannot be
resolved, the identity reference and source context must be retained,
the status must be UNRESOLVED and the principal foreign key must
remain null.

A permission revocation must retain revoked_at, the revoking identity
reference, its resolution status and a reason where required by the
approved procedure. If no revocation has occurred, all revocation
attribution fields and revocation_reason must remain null.

Role-permission grant details and permission-definition history
must be retained and must not be silently rewritten or deleted.
The original grant identity, permission, definition version,
authorization reference and assignment timestamp must remain
unchanged.

Revocation may be recorded as one controlled, auditable closure
transition on the existing assignment record by populating its
revocation fields. Those fields must be populated consistently
and only once; an existing revocation must not be silently replaced
or removed. If the assignment has not been revoked, all revocation
fields must remain null. A subsequent grant must create a new
role_permission record with a new role_permission_id. A changed
permission definition must create a separately identifiable version.

The implementation must reject duplicate or contradictory active
assignments for the same role, permission and applicable definition
version. It must evaluate the role lifecycle, permission-definition
version and assignment state together when determining effective
permissions.

Permission-definition changes must create a new controlled version.
Existing role_permission records must continue to identify the
permission-definition version that applied when the assignment was
made. A new version must not silently change the meaning of a
historical assignment.

Role-permission creation, revocation, permission-definition changes
and authorization changes must be auditable. Role-management access
must not automatically confer permission to grant or approve
engineering calculation use, engineering configuration changes
or security-audit access.

### 13.4 `principal_role`

Purpose: associate principals with approved roles.

| Proposed field | Logical type | Requirement |
|---|---|---|
| principal_role_id | UUID or VARCHAR | Primary key |
| principal_id | UUID or VARCHAR | Foreign key |
| role_id | UUID or VARCHAR | Foreign key |
| assigned_at | TIMESTAMP | Required |
| assigned_by_principal_id | UUID or VARCHAR | Optional foreign key to principal |
| assigned_by_identity_reference | VARCHAR | Required authenticated identity reference |
| assigned_by_identity_resolution_status | VARCHAR | Required; RESOLVED or UNRESOLVED |
| authorization_reference | VARCHAR | Required reference to the approved assignment authorization |
| expires_at | TIMESTAMP | Optional |
| revoked_at | TIMESTAMP | Optional |
| revoked_by_principal_id | UUID or VARCHAR | Optional foreign key to principal |
| revoked_by_identity_reference | VARCHAR | Optional authenticated identity reference |
| revoked_by_identity_resolution_status | VARCHAR | Optional; RESOLVED or UNRESOLVED |
| revocation_reason | TEXT | Optional |

The assigning and revoking identity fields must follow the
RESOLVED/UNRESOLVED attribution rules in Section 14.2. Where an
identity resolves to a registered principal, its corresponding
principal_id must be recorded. Where it cannot be resolved, the
identity reference and source context must be retained, the status
must be UNRESOLVED and the principal_id must remain null.

The authorization_reference must identify the approval, request,
ticket or other controlled authorization evidence that permitted
the assignment or revocation. It must remain resolvable and must
identify the scope and outcome of the authorization. An audit event
alone must not be treated as a substitute for the underlying
authorization evidence.

Where revoked_at is populated, the revoking identity reference
must also be retained. A principal_id must be supplied where
the revoking identity is represented in the principal registry.

Where revoked_at is not populated, revoked_by_principal_id,
revoked_by_identity_reference, revoked_by_identity_resolution_status
and revocation_reason must all remain null. Where revoked_at is
populated, the revoking identity reference and its resolution status
must both be populated. A RESOLVED identity requires
revoked_by_principal_id; an UNRESOLVED identity requires that field
to remain null. The implementation must reject inconsistent
combinations of revocation fields.

Role assignment must be authorized by a principal or service
identity with an approved role-management permission. The
assigning identity must be identifiable and its authorization
must be retained.

Role assignments must retain their historical records. Revocation
must be recorded through revoked_at and the corresponding
revoked_by_principal_id, revoked_by_identity_reference and
revoked_by_identity_resolution_status fields, applying the
RESOLVED/UNRESOLVED rules above, together with revocation_reason
where required by the approved procedure. Existing assignment
records must not be silently deleted or overwritten to represent
revocation; revocation must use the controlled lifecycle transition
described in Section 14.7.

An assignment must grant access only while the principal and
role are active and the assignment is within its effective
validity period. An expired or revoked assignment must no
longer grant access.

The implementation must reject invalid assignment periods,
including an expiry timestamp earlier than the assignment
timestamp. Where a role assignment is revoked, the revocation
timestamp must not precede its assignment timestamp.

Assignment creation, modification where permitted, expiry and
revocation must be auditable. Changes to assignment authorization
must not silently overwrite or delete historical evidence.
The implementation must preserve assignment lifecycle history
through append-only audit events or an approved equivalent
immutable history mechanism.

Role assignments must be reviewed periodically, and obsolete
or unnecessary access must be revoked.

### 13.5 Role examples

Possible application roles include report viewer, data-quality reviewer,
mapping administrator, engineering configuration reviewer, platform
administrator and security auditor.

These are proposed application roles, not actual plant user accounts.

The implementation must enforce least privilege and separate
administrative duties where appropriate.

Where approval or privileged-access policies require separation
of duties, a principal must not approve its own role assignment,
privileged access request or role-permission change.

Role-management permissions must not automatically confer
engineering calculation approval, engineering configuration
approval or security-audit permissions.

The implementation must enforce approved role combinations
and any applicable restrictions on conflicting duties. Exceptions
must require documented authorization, defined scope and
auditable review.

## 14. Data Integrity and Validation Constraints

### 14.1 Primary keys

Every independently stored entity must have a stable primary key.

Primary keys must be unique and must not be reused after record
retirement.

Primary-key values must remain stable throughout the lifetime of
a record. A record identifier must not be reassigned to a different
entity after deletion, retirement or archival.

Where records are versioned or superseded, each version or
historical record must retain an identifiable reference to its
logical entity and its applicable version.

Identifier generation and uniqueness enforcement must remain
effective across concurrent transactions and any approved
distributed ingestion or processing components.

### 14.2 Foreign keys

Foreign keys must protect relationships between reference records,
observations, assessments, calculation records and security records.

A referenced record must exist before a dependent relationship is
accepted.

Foreign-key relationships must preserve the identity and domain
of the referenced entity. An identifier from one entity type or
reference domain must not be accepted as a substitute for an
identifier from another domain.

Where a record contains alternative source-reference fields,
the implementation must enforce consistency between the
declared source type and the applicable reference fields.

For calculation_input, the declared input_source_type must agree
with the populated source-reference fields. Exactly one primary
source reference must be supplied, using the field appropriate
to the declared source type:

- OBSERVATION requires observation_id. The fields
  source_calculation_result_id, source_reference and
  source_actor_identity must be null.
- CALCULATION_RESULT requires source_calculation_result_id.
  The fields observation_id, source_reference and
  source_actor_identity must be null.
- APPROVED_REFERENCE requires source_reference. The fields
  observation_id, source_calculation_result_id and
  source_actor_identity must be null. Supporting evidence must
  be retained where required by the approved reference.
- MANUAL_ENTRY requires source_actor_identity. The fields
  observation_id, source_calculation_result_id and
  source_reference must be null. At least one of input_reason
  or source_evidence_reference must be provided.

source_evidence_reference is supplemental evidence and does not
replace the required primary source reference. It may accompany
any source type where relevant. References belonging to another
input-source type must not be populated, and required references
must not be silently omitted.

**SOURCE-MAPPING AND OBSERVATION REFERENCE VALIDATION**

Each source_mapping record must reference an existing data_source
and contain a valid mapping_series_id, unique mapping_id and positive
configuration_version. The combination of mapping_series_id and
configuration_version must be unique. Each mapping_id must identify
one exact retained configuration, and its configuration_version
must agree with that configuration's mapping series.

A change to mapping content must create a new mapping_id and the next
configuration_version in the same mapping_series_id. It must not
overwrite a configuration referenced by historical observations.
The mapping-series reference must resolve through the documented
controlled reference strategy.

When an observation contains mapping_id, its mapping must exist and
its mapping_configuration_version must match the referenced mapping
configuration exactly. The observation source_id and
original_source_identifier must agree with the mapping. Every
populated equipment_id, pv_id or process_boundary_id must agree with
the corresponding mapping reference. Conflicting references must be
rejected rather than silently substituted.

Mapping applicability must be evaluated using the documented,
source-specific timestamp basis and the mapping effective period.
The implementation must not substitute the latest mapping for the
historical configuration applicable to an observation. Where the
required timestamp or mapping evidence is unavailable, the record
must not be represented as having a verified mapping.

Where mapping_id is null, the record must follow the documented
unmapped-record handling process. A missing mapping must not be
silently inferred from matching equipment or PV identifiers.

Each equipment_pv relationship must reference existing equipment
and process-variable records. Relationship history and effective
periods must be validated so that changes do not silently alter the
historical interpretation of observations.

**PROCESS-BOUNDARY VERSION VALIDATION**

Each process_boundary definition must have a positive definition_version.
The combination of process_boundary_id and definition_version must
identify exactly one immutable definition. A version must not be
overwritten, reused or ambiguously associated with another definition
under the same process_boundary_id.

Where source_mapping.process_boundary_id is populated,
process_boundary_definition_version must also be populated. Both
values must resolve together to the exact retained process_boundary
definition. Neither field may be populated without the other.

The same paired-reference rule applies to observation and
calculation_run. A populated process_boundary_id without its
process_boundary_definition_version, or a version without its
process_boundary_id, must be rejected.

For a mapped observation, its process-boundary identity and version
must agree with the corresponding values in the exact source_mapping
configuration referenced by that observation. Conflicting or
incomplete references must be rejected rather than silently
substituted.

A calculation_run with a populated process-boundary reference must
resolve both values to one retained boundary definition. Historical
queries and reports must use the stored definition version and must
not substitute the latest boundary definition.

Where effective periods are used, validation must confirm that the
referenced definition is applicable to the documented timestamp
basis. Ambiguous, overlapping or unresolvable applicability must
not be treated as verified boundary attribution.

**NORMALIZATION REFERENCE VALIDATION**

Each normalized_observation must reference an existing original
observation. Where conversion is performed, both its
conversion_rule_reference and conversion_rule_version must be
populated and must identify the exact retained immutable rule version
used. Neither field may be populated without the other.

Where no conversion is performed, both conversion-rule fields must
be null. A missing or unavailable historical rule version must not
be replaced by the latest version without an explicitly documented
and traceable correction or reprocessing operation.

**INGESTION-BATCH REFERENCE VALIDATION**

Each observation assigned to an ingestion_batch must reference an
existing batch. Its source_id must agree with the batch source_id.
Batch record counts and processing outcomes must reconcile under
the documented ingestion and duplicate-handling rules. Rejected
records must not be represented as accepted observations.

**OBSERVATION-CORRECTION LINEAGE VALIDATION**

Each observation_correction must reference existing original and
replacement observation records. The two references must be distinct.

Each original_observation_id must be unique among direct predecessor
references, and each replacement_observation_id must be unique among
direct replacement references. These constraints must prevent
branching correction paths and ambiguous predecessor relationships.

A replacement observation may be referenced as the original observation
in a subsequent correction, allowing a linear sequence of corrections.
The complete chain must be traversable in both directions without
ambiguity. The implementation must reject any correction that would
create a cycle, including a cycle involving multiple existing
correction records.

A correction chain must have one unambiguous terminal replacement.
Existing correction relationships must not be silently reassigned,
deleted or rewritten to make an invalid chain appear valid.

A correction record must represent an applied correction relationship.
Pending or rejected correction requests must not be treated as
effective replacement relationships. Correction type, workflow and
approval requirements remain subject to the approved correction
procedure.

The validation must distinguish correction of an existing observation
from acquisition of a new observation. A new acquisition must not be
misrepresented as a correction merely because its values resemble
those of an earlier record.

QUALITY-FLAG EVENT CONSISTENCY VALIDATION

Each quality_flag must have one valid initial RAISED event. The event history must use an approved event-type vocabulary and permitted transition sequence.

Each quality_flag_event must have a positive event_sequence that is unique within its quality_flag. Event sequence, rather than timestamp ordering alone, must determine the authoritative event order. Event records must retain their original event_timestamp.

The initial RAISED event must agree with the quality_flag.raised_at timestamp. Where the current quality_flag.flag_state is CLEARED, the latest effective event in the ordered sequence must establish the CLEARED state, and quality_flag.cleared_at must agree with the timestamp of the latest effective clearing event. Where the current flag state is ACTIVE, cleared_at must be null and the latest effective event in the ordered sequence must establish or restore the ACTIVE state. Any earlier clearing event in that history must be followed by an approved reopening event.

The current quality_flag.flag_state must agree with the state resulting from the complete valid event sequence. A cleared flag may be reopened only where the approved transition vocabulary permits reopening and a new event records that transition.

Missing, duplicate, contradictory or invalid event sequences must be rejected. Existing event records must not be silently rewritten to reconcile inconsistent current-state fields.

VERIFICATION SUBJECT VALIDATION

Each verification_record.subject_type must use an approved, controlled entity-type vocabulary. The permitted subject types and their corresponding reference domains must be documented before implementation.

Each subject_id must resolve to an existing record of the exact entity type identified by subject_type. An identifier that happens to match a record in another entity domain must not be accepted.

Where a verification subject has a versioned definition or configuration, evidence_reference must be populated and must identify the exact subject version to which the verification applies. That evidence reference and the identified version must remain resolvable for historical interpretation.

A change to a subject definition or relevant configuration must not automatically transfer an earlier verification status to the changed version. Verification applicability must be evaluated against the subject identity, scope, evidence and applicable version.

Where an assessment supersedes another assessment, both records
must belong to the same observation. Self-supersession and
conflicting active supersession chains must be rejected.

Identity attribution for platform actions must preserve the
authenticated human or service identity through an identity reference
and an explicit identity-resolution status.

The identity-resolution status must use the controlled values
RESOLVED and UNRESOLVED. A RESOLVED identity must reference an
existing principal through the applicable principal foreign-key
field. An UNRESOLVED identity must retain its available identity
reference and must not contain an invented or unverified principal
foreign key.

The identity reference must retain sufficient provider or
authentication-domain context to distinguish identities from
different identity providers or domains. It must not contain
passwords, authentication tokens, private keys or other credentials.

For completed actions, the identity reference and
identity-resolution status are required, whether or not the
principal can be resolved. Where the relevant action has not
occurred, optional attribution fields must remain null rather
than implying that a review, assignment or investigation occurred.

Attribution fields for an action must form a consistent set. Where
an optional action has not occurred, its principal, identity-reference
and identity-resolution fields must all remain null. Once the action
has occurred, its identity reference and resolution status must both
be populated. Where the status is RESOLVED, the applicable principal
foreign-key field must also be populated. Where the status is
UNRESOLVED, that principal foreign-key field must remain null.
An identity reference must not be populated without its corresponding
resolution status, and a resolution status must not be populated
without its identity reference.

For audit_event, the applicable principal foreign-key field is
principal_id. For the other action records covered by this rule,
the applicable principal field is the corresponding actor,
reviewer, executor or analyst principal field.

These rules apply to quality-flag events, verification records,
observation corrections, calculation runs, security-alert analyst
assignments, audit events, principal_role assignments and
role_permission assignments.

For principal_role, the assigning identity must use
assigned_by_principal_id, assigned_by_identity_reference and
assigned_by_identity_resolution_status as one consistent set.
The revoking identity must use the corresponding revoked_by fields
when revocation has occurred. For role_permission, the assigning
and revoking identity fields must follow the same rule.

The assigning identity fields are required for each principal_role
or role_permission assignment and must contain an identity reference
and resolution status. A RESOLVED assigning identity requires the
corresponding principal foreign key; an UNRESOLVED assigning identity
requires that foreign key to remain null.

Where revoked_at is null, all optional revoked_by identity fields
and revocation_reason must remain null. Where revocation has occurred,
the revoking identity reference and resolution status must both be
populated. A RESOLVED revoking identity requires the corresponding
principal foreign key; an UNRESOLVED revoking identity requires
that foreign key to remain null.

Each principal_role and role_permission assignment must retain a
resolvable authorization_reference. The authorization evidence
must identify the permitted action and scope and must be valid for
the action timestamp. A missing, invalid, expired or out-of-scope
authorization must prevent the assignment or revocation from being
accepted as authorized.

A role_permission record must reference an existing role and an
exact permission identifier and definition version in the controlled
permission registry. The role, permission definition and assignment
must be valid for the applicable time. Retired roles, revoked
assignments and superseded permission definitions must not silently
grant current permissions.

The effective permission set for a principal must be derived from
the principal's active role assignments, active role definitions
and the applicable role_permission records and permission-definition
versions. Disabled principals, expired or revoked assignments,
retired roles and revoked role-permission records must not confer
access.

Audit-event principal attribution continues to use principal_id.
Formal calculation approvals continue to require
reviewer_principal_id and must not use an unresolved reviewer
identity as a substitute.

Alert-detection provenance must enforce exactly one evidence
origin for each alert_detection_provenance record. The populated
evidence-reference field must agree with provenance_type, and all
other evidence-reference fields must remain null. The implementation
must reject records containing no evidence origin, multiple evidence
origins or a provenance type that conflicts with its reference field.
The APPROVED_EXTERNAL_EVIDENCE type must retain its required evidence
reference and documented authorization.

These mutually exclusive reference and type-consistency rules must
be enforced through suitable database constraints or an equivalent
reliable validation mechanism. Foreign-key validation must also
confirm that each populated typed reference resolves to the correct
evidence entity.

The implementation must prevent deletion of referenced historical
records where deletion would break required provenance, audit or
engineering traceability.


**GROUP D APPROVAL-TO-RUN VALIDATION**

- Every calculation_run must contain a valid `run_classification` using the controlled values `APPROVED_USE`, `EXPLORATORY` or `DEVELOPMENT`.
- Every calculation_run must identify its `application_scope`. The value must use the same controlled scope domain used by `calculation_approval`.
- An `APPROVED_USE` calculation run must reference a `calculation_approval` record through `calculation_approval_id`. An `EXPLORATORY` or `DEVELOPMENT` run may leave this field null and must not be represented as an approved monitoring, reporting or engineering-analysis result.
- Where `calculation_approval_id` is populated, the referenced approval must match the run's `calculation_id`, `calculation_definition_version` and `application_scope` exactly.
- For an `APPROVED_USE` run, the referenced approval must represent an `APPROVED` decision applicable at the run's `execution_timestamp`. Applicability must be evaluated using the approval decision history, `effective_from`, `effective_to` and `supersedes_approval_id`, rather than relying only on the latest current approval status.
- The approval history must resolve to one unambiguous applicable decision for the calculation definition version and application scope at the run's execution timestamp. Ambiguous or overlapping approval periods and contradictory applicable decisions must prevent the run from being classified as `APPROVED_USE`.
- A linked approval on an `EXPLORATORY` or `DEVELOPMENT` run, if present, does not by itself change the run classification or authorize the run as an approved-use result.
- A successful calculation evaluation must not be treated as evidence of application approval. Calculation execution status and application approval status are separate concepts.

### 14.3 Controlled vocabularies

The following values must use controlled, documented and versioned
vocabularies where applicable:

- Data classification.
- Verification status.
- Overall quality status.
- Quality flag code.
- Normalization status.
- Calculation evaluation status.
- Security event severity.
- Alert status.
- Access role, permission identifier, permission-definition version
  and action type.
- Identity-resolution status.
- Calculation run classification.
- Calculation application scope.
- Calculation approval decision status.

- Calculation application scope uses the proposed controlled
  values `MONITORING`, `REPORTING` and `ENGINEERING_ANALYSIS`.
  These values must be stored and validated consistently against
  the approved vocabulary; unrecognized or differently represented
  values must not be treated as equivalent.
- Any additional application scope must undergo formal authorization,
  documented definition and controlled vocabulary versioning before
  it is used in an approval decision or calculation run.

Lifecycle vocabularies must define permitted initial states,
subsequent states and valid transitions. A record must not move
directly into a state that bypasses required authorization,
verification or review.

The implementation must distinguish current status from
historical status changes. Where lifecycle history is required,
each relevant transition must retain its previous state, new
state, timestamp, responsible identity and applicable reason or
evidence reference.

A disabled principal must not regain access through an existing
role assignment. An expired or revoked role assignment must not
grant access. A retired role must not be assigned to a new
principal.

Quality assessments and quality flags must preserve their
respective assessment and activation or clearing histories.
Security alerts must preserve their status-transition history.

Permission identifiers and permission-definition versions must
resolve through a controlled permission registry. Permission
definitions, permitted operations, resource scopes and lifecycle
states must be documented and version controlled. Unknown,
retired or differently represented permission identifiers must
not be treated as equivalent to an approved permission.

The vocabulary and transition rules must be configuration
controlled. Changes to approved vocabularies, permission definitions
or transition rules must be authorized and auditable. Historical
versions must remain retrievable so that prior role-permission
assignments and access decisions can be reconstructed.

### 14.4 Numeric and time validation

The application and database must enforce suitable checks for:

- Numeric precision and permitted data types.
- Required timestamps.
- Reporting-period ordering.
- Valid record versions.
- Non-negative counts where counts are required.
- Valid effective-date intervals.
- Required units and conversion references where applicable.

Engineering-specific physical constraints must come from approved
engineering definitions, not invented database constraints.

Timestamps representing different events must remain distinct.
For example, a source event timestamp must not be substituted
with an acquisition timestamp. Missing, invalid or ambiguous
source timestamps must remain unavailable or explicitly classified
as uncertain.

Effective-date intervals must be evaluated consistently.
Where an end timestamp is supplied, it must not precede the
corresponding start timestamp. The applicable boundary convention
for interval endpoints must be documented.

Role-assignment expiry must not precede assignment creation.
Revocation must not precede assignment creation. An expired or
revoked assignment must not remain effective after its applicable
end of validity.

Where source timestamps contain time-zone or UTC-offset
information, the original meaning and available offset information
must be preserved. Normalized timestamps must not erase the
original source-time evidence.

Unit conversions and numeric calculations must retain their
approved conversion references, precision and applicable
measurement basis. Missing inputs must not be replaced with
invented zero values.

### 14.5 Duplicate handling

Duplicate detection must use a documented record identity strategy.

A duplicate must not be silently discarded where doing so would
remove source evidence.

The original source record and the duplicate assessment must remain
traceable according to the approved retention policy.

Uniqueness and duplicate-detection rules must be scoped to the
relevant source, entity type and identity domain. A value that
is unique within one source must not automatically be assumed
to be globally unique.

Where source identifiers are reused or are not globally unique,
the documented identity strategy must include the necessary
source and contextual identifiers.

Duplicate assessment must distinguish a repeated delivery of
the same source record from separate legitimate records that
share similar values or timestamps.

Duplicate detection must not merge distinct observations,
calculation results, security events or audit events without
an approved and documented identity determination.

Any accepted duplicate-handling action must preserve the
original evidence, the decision and the applicable provenance.

### 14.6 Transaction integrity

Related records created during one logical operation must be
committed consistently or handled through a documented reliable
mechanism that preserves their logical integrity.

A partially completed ingestion or calculation operation must not
appear as a complete, valid operation.

Where a controlled operation creates or changes multiple related
records, the implementation must preserve their logical
consistency. Required dependent records must not be treated as
successfully created when the parent operation has failed.

Where audit evidence is required for a controlled change, the
change and its required audit evidence must be committed
consistently or linked through a documented reliable mechanism.
A failed audit write must not permit the controlled operation
to appear successfully completed without its required evidence.

This requirement applies to principal lifecycle changes,
principal_role assignment, expiry and revocation, role-permission
assignment and revocation, permission-definition changes, role
creation or retirement, security-alert status transitions, audit
configuration changes and protected audit-record access or export.

Where a domain-specific lifecycle record and a central audit_event
are both required, the operation must preserve their logical link
and prevent one record from appearing successfully committed while
the other required record is absent or unresolvable.

Retries and recovery from interrupted operations must not create
uncontrolled duplicate records, conflicting lifecycle states
or incomplete provenance.

Concurrent updates must not silently overwrite approved
historical information or produce conflicting current states.
The implementation must use suitable transaction, locking or
version-control mechanisms.

**OBSERVATION-CORRECTION TRANSACTION INTEGRITY**

Creation of a correction relationship must validate the complete
affected correction chain as part of the same logical transaction
or an equivalent reliable integrity mechanism. The transaction must
confirm that the original and replacement observations exist, that
the references are distinct, and that predecessor and replacement
uniqueness rules remain satisfied.

Cycle detection and chain validation must account for concurrent
correction attempts. Concurrent operations must not create branching,
duplicate or cyclic correction paths through individually valid but
mutually conflicting transactions.

A failed correction validation must prevent the invalid relationship
from being committed as successful. Retries must not create duplicate
correction records or alter an already established historical
relationship. A later correction must extend the valid chain from
its current terminal observation rather than create a competing
replacement branch.

**INGESTION-BATCH TRANSACTION INTEGRITY**

An ingestion batch and its associated observation records must be
processed through a logically consistent operation or a documented
reliable recovery mechanism. An observation must not be committed as
successfully assigned to a batch whose source reference conflicts
with the observation source.

Batch completion must be validated against the received, accepted
and rejected record counts and their documented reconciliation rules.
A batch with unresolved processing outcomes or incomplete required
reconciliation must not be represented as successfully completed.

Retries and recovery must preserve the original source-record identity
and must not create uncontrolled duplicate observations or inflate
accepted counts. Repeated delivery, rejection, recovery and final
acceptance outcomes must remain traceable.

Where a batch is processed in stages, its status and counts must
represent the actual completed processing state. Partial processing
must remain distinguishable from successful completion. A failed
transaction must not leave counts, batch status and observation
relationships representing contradictory outcomes.

Alert and alert-detection provenance integrity must be evaluated
across the completed logical transaction. An alert with a null
security_event_id must not be committed as valid unless at least
one valid alert_detection_provenance record references that alert.
An alert with a populated security_event_id may exist without an
additional alert-detection provenance record.

The implementation must permit an alert and its required provenance
records to be created within the same logical transaction. It must
validate the completed relationship before commit, using a suitable
deferred database constraint, transaction-level validation or an
equivalent reliable mechanism. A failed validation must prevent the
inconsistent logical operation from being committed as successful.

The validation must also apply when security_event_id is changed
from populated to null, and when provenance records are corrected
or removed. Such changes must not leave an alert without either
its associated security event or at least one valid provenance
record.



**GROUP D APPROVAL TRANSACTION INTEGRITY**

- When a calculation run is committed as `APPROVED_USE`, its `calculation_approval_id` reference and the matching calculation ID, definition version and application scope must be validated as part of the same transaction or an equivalent reliable integrity mechanism.
- The approval decision referenced by a historical calculation run must remain traceable. Approval decisions must not be silently overwritten, deleted or reassigned in a way that changes the historical decision referenced by that run.
- New approval, suspension, withdrawal, rejection, expiry or superseding decisions must be recorded as traceable decision records in accordance with the approval lifecycle rules. They must not rewrite the approval reference stored on an existing run.
- Approval applicability for a historical run must be evaluated at that run's `execution_timestamp`. A suspension, withdrawal, expiry or superseding decision that becomes effective after that timestamp must not automatically invalidate a run that was validly approved when executed.
- A transaction that changes an approval decision or its effective period must preserve the ability to resolve the applicable approval decision for every existing linked run. If a change would create an ambiguous or unresolvable historical approval relationship, it must be rejected or handled through an explicitly approved correction process that preserves the original audit history.

### 14.7 Immutability and correction

Original observations, security events, audit events, principal-role
assignment records, role-permission assignment records and permission
definition versions must be protected from ordinary application
updates and deletion.

This protection does not prohibit a specifically authorized,
controlled lifecycle transition that records revocation on an
existing principal_role or role_permission record. Such a transition
must preserve the original grant details, populate the applicable
revocation fields consistently, generate the required audit evidence
and prevent subsequent alteration or removal of the revocation
history.

Role-permission revocation, principal-role revocation and permission
definition changes must preserve the original assignment and
definition history. A new grant or changed definition must create
a separately identifiable record or version rather than rewriting
the historical record.

Historical access decisions must remain reconstructable from the
principal status, principal-role assignment history, role lifecycle,
role_permission history and exact permission-definition versions
applicable at the time of the decision.

Corrections and supersession must be performed through controlled,
auditable operations.

Database permissions and application controls must enforce this
requirement; a written policy alone is insufficient.

Immutability must not prevent approved correction workflows.
Corrections must create identifiable replacement or superseding
records while preserving the original source evidence and its
historical attribution.

Ordinary application roles must not be able to silently alter
or delete original observations, security events, audit records,
calculation approval decisions or required historical lifecycle
evidence.

Exceptional maintenance must require documented authorization,
controlled scope, retained evidence and independent review.
Any permitted alteration or removal of historical records must
be traceable and subject to applicable retention and legal
requirements.

Archival, backup, restoration and migration processes must
preserve the relationships and provenance needed to reconstruct
the relevant historical record. Restoration must not silently
replace newer valid records with older states.

Source-mapping configurations and their historical versions must be
protected against silent alteration or deletion. A mapping change
must preserve the previously referenced configuration and create a
separately identifiable configuration record. Historical observations
must continue to resolve to the mapping configuration they originally
referenced.

Conversion-rule versions used by normalized observations must also
remain retrievable for historical interpretation and audit. Approved
corrections or reprocessing must preserve the original normalized
result, its rule reference and the evidence supporting the change.

Process-boundary definitions and every retained definition version
must be protected against silent alteration or deletion. A boundary
definition change must create a separately identifiable version under
the same stable process_boundary_id. Historical source mappings,
observations and calculation runs must continue to resolve to the
exact boundary definition version they originally referenced.

Observation-correction records must remain immutable and retrievable
for the required historical retention period. The original and
replacement observations, every intermediate correction relationship
and the terminal replacement must remain available for reconstruction
of the complete correction chain.

Correction history must not be rewritten by changing an existing
correction's original or replacement reference, deleting an
intermediate correction, or reusing its identifiers. Any exceptional
maintenance or approved correction of the correction history must
preserve the original relationship, authorization, reason, evidence
and audit trail.

Changes to equipment_pv relationships and other effective-dated
reference relationships must preserve the historical relationship
information needed to interpret previously acquired observations.

## 15. Indexing and Historical-Data Management

### 15.1 Candidate indexes

Subject to workload testing, candidate indexes include:

- Observation timestamp.
- Acquisition timestamp.
- Source ID and source identifier.
- Equipment ID.
- PV ID.
- Process-boundary ID and definition version, including composite
  lookups from source mappings, observations and calculation runs.
- Overall quality status.
- Calculation ID and execution timestamp.
- Calculation run ID.
- Security event timestamp and severity.
- Audit timestamp and principal ID.

Indexes must be selected based on actual query patterns and measured
performance.

### 15.2 Time-series volume

The expected observation volume, sampling frequency and retention
period have not been verified.

Partitioning or specialized time-series extensions must therefore
remain optional implementation decisions.

### 15.3 Historical queries

Historical queries should support filtering by source, equipment,
PV, process boundary, time interval, classification and quality status.

Queries must preserve the distinction between observation time,
acquisition time and processing time.

### 15.4 Performance safeguards

Database performance testing should include realistic expected data
volumes, concurrent users, reporting queries and historical retrieval.

No production capacity or performance guarantee is established
by this preliminary design.

## 16. Backup, Recovery and Retention

### 16.1 Backup

The deployed database must have an approved backup strategy covering:

- Reference data and configuration.
- Original observations.
- Quality and verification history.
- Calculation runs and results.
- Security and audit records.

### 16.2 Recovery

Recovery procedures must define recovery objectives, restoration
authority, validation checks and evidence of successful restoration.

Backup restoration must be tested periodically.

### 16.3 Retention

Retention periods have not yet been established.

The responsible organization must define retention requirements for
observations, calculation history, security events, audit records,
configuration versions and backups.

### 16.4 Deletion

Deletion or archival must be controlled by approved retention and
legal requirements.

Original source evidence and audit history must not be silently
removed through routine application operations.

## 17. Database Cybersecurity Requirements

### 17.1 Network separation

The database must be located within an approved monitoring
environment whose network boundaries and permitted communication
paths are established through a verified OT/IT architecture and
documented security risk assessment.

Network access to the database must be restricted to explicitly
authorized application components, administrative workstations
and other approved services.

Database network ports must not be exposed to untrusted networks
or made directly accessible from plant control-system networks
without separately approved architecture and security controls.

Administrative database access must use approved, restricted
management paths. Network rules and permitted connections must
be documented, reviewed and auditable.

These requirements describe a proposed security design. They do
not establish that network segmentation, firewalls or access
restrictions have been implemented at the reference refinery.

### 17.2 Read-only plant boundary

The monitoring database and its application services must not
provide a write-back path for commands, setpoints, configuration
changes or control actions to PLC, DCS, SCADA, safety systems,
motor-control systems or other plant equipment.

Any future plant data acquisition interface must be separately
authorized and technically verified as read-only before connection.

Database write permissions used for internal monitoring-platform
functions must not be interpreted as permission to modify plant
control systems.

The platform must not bypass existing plant firewalls, access
controls, safety arrangements, change-management procedures or
OT cybersecurity policies.

The actual read-only boundary and its enforcement mechanisms
must be verified before implementation or connection to plant
systems. A written intention to operate read-only is insufficient.

### 17.3 Database access

Dedicated identities must be used for application services,
reporting users, database administration and other approved
database functions.

Access must follow least-privilege principles. Each identity
must receive only the permissions required for its documented
responsibilities.

Application reporting identities must have read-only database
permissions unless a separately documented application function
requires additional permissions.

Application identities requiring write access for internal
monitoring-platform operations must be restricted to the necessary
schemas, tables and operations. They must not receive unrestricted
database administration privileges.

Database administration privileges must be separated from
ordinary application and reporting permissions. Privileged access
must be restricted to authorized personnel or service identities,
authenticated securely and subject to audit.

User and service identities must be approved, uniquely attributable
where practicable, periodically reviewed and disabled or revoked
when no longer authorized.

Role assignments and privilege changes must be authorized,
documented and auditable. Shared accounts must not be used where
individual accountability is required.

### 17.4 Encryption and secrets

Database connections carrying authentication credentials or
sensitive information must use approved encryption in transit.

Stored database information, backups and exported records must
be protected using encryption at rest where required by the
approved information-security risk assessment and organizational
policy.

Encryption mechanisms, key ownership, key access, rotation,
revocation and recovery arrangements must be documented and
controlled.

Passwords, encryption keys, certificates, tokens and connection
secrets must be stored and managed through an approved
secrets-management mechanism.

Secrets must not be committed to Git, embedded in source code,
stored in plaintext configuration files or exposed in application
logs.

Access to secrets must be restricted to authorized identities
and reviewed. Compromised or exposed secrets must be subject
to an approved revocation and replacement process.

### 17.5 Monitoring and audit protection

Database authentication attempts, access failures, privileged
operations, permission changes, principal and role lifecycle
changes, role-permission changes, configuration changes and
relevant database service events must be logged and monitored.

Security-relevant database events must retain sufficient
timestamps, source context, event classification and identity
information to support investigation and traceability.

Privileged database activities and changes to security-relevant
settings must be attributable to an authorized identity wherever
the available authentication evidence permits. Where an identity
cannot be resolved to a registered principal, the available
authenticated identity and source context must be retained without
inventing a principal identity.

Database audit records must be protected against unauthorized
alteration, deletion and premature retention expiry. Backup,
restoration and recovery arrangements must preserve their integrity,
retention metadata and traceable relationships.

Access to audit records, audit exports, audit configuration and
security-monitoring functions must be restricted. Read access to
protected audit records and exports, changes to audit settings,
retention changes and privileged maintenance affecting audit
evidence must themselves be auditable.

Security-alert status transitions and relevant investigation actions
must retain their domain-specific history and corresponding central
audit evidence where required by Section 12.5.

Monitoring and logging arrangements must not interfere with plant
control-system availability, safety functions or approved OT
operating arrangements.

### 17.6 Vulnerability, patch and configuration management

Database software, database drivers, operating systems and
dependent components must follow an approved vulnerability
management and patch-management process.

Security updates and configuration changes must be assessed for
security impact, compatibility, operational impact and availability
requirements before production deployment.

Changes must be authorized, documented, tested in an appropriate
environment and subject to an approved deployment process.

The implementation must maintain records of relevant software
versions, security updates, configuration changes and identified
vulnerabilities.

Where a vulnerability cannot be remediated immediately, the
risk, compensating controls, responsible authority and planned
remediation must be documented and reviewed.

Configuration changes must preserve least privilege, approved
network boundaries, audit protection, encryption requirements
and the read-only plant boundary.

## 18. PostgreSQL Reference Implementation Considerations

### 18.1 Reference selection

PostgreSQL is the proposed reference database for a future
implementation because it provides relational integrity, transaction
support, indexing and strong integration options for Python-based
applications.

This selection is a design preference, not a requirement to install
or deploy PostgreSQL during Stage 2E.

### 18.2 Logical-to-physical type mapping

The logical types in this document must be mapped to the selected
database's supported types during implementation.

Potential PostgreSQL mappings include:

| Logical requirement | PostgreSQL candidate |
|---|---|
| Stable generated identifier | UUID |
| Project reference identifier | VARCHAR |
| Numeric engineering value | NUMERIC |
| Whole-number count | BIGINT |
| Short controlled value | VARCHAR |
| Long description | TEXT |
| Timestamp stored consistently | TIMESTAMPTZ |
| Boolean state | BOOLEAN |
| Structured optional metadata | JSONB, only where justified |

JSON or JSONB must not replace relational columns for core entities,
identifiers, foreign keys or controlled engineering classifications.

### 18.3 Time handling

The implementation should use a documented UTC storage convention
for normalized timestamps where appropriate.

Original source time, source time zone and offset must be retained
where available.

### 18.4 UUID strategy

UUIDs are suitable candidates for generated record identifiers
that may be created by more than one application component.

Project identifiers such as REF, PV and CALC IDs should remain
their documented project identifiers.

### 18.5 PostgreSQL-specific features

PostgreSQL-specific extensions, partitioning, JSONB features,
triggers and advanced indexing must be evaluated individually.

They must not be required by the logical model unless their benefit,
operational impact and portability implications are documented.

## 19. Outstanding Decisions and Implementation Requirements

The following matters remain open and require resolution before
production implementation:

1. Confirm the refinery reference capacity basis.
2. Verify actual equipment and plant asset identifiers.
3. Verify installed instruments and available process measurements.
4. Confirm source systems and authorized read-only interfaces.
5. Confirm source mappings and process boundaries.
6. Establish expected observation frequency and data volume.
7. Define data-quality and verification rules.
8. Confirm unit conversion governance.
9. Define calculation execution and approval workflows.
10. Establish OT/IT network zones and trust boundaries.
11. Select hosting and infrastructure arrangements.
12. Define database administration responsibilities.
13. Define user identities and access roles.
14. Establish backup, recovery and retention requirements.
15. Define security monitoring and audit requirements.
16. Perform database and application security assessment.
17. Complete implementation and performance testing.
18. Obtain relevant engineering, OT cybersecurity and organizational
    approvals.

No unresolved item should be silently treated as verified.

## 20. Document Approval and Development Status

This document is a preliminary Stage 2E database design.

It establishes a proposed logical relational model and PostgreSQL
reference direction for future implementation.

It does not establish an installed database, a live refinery data
connection, verified plant instrumentation, approved engineering
calculations for operational control or authorization to interact
with control systems.

The database schema, field types, access model, security controls,
retention policy and deployment configuration must undergo
implementation review, testing and approval before production use.

The monitoring platform remains read-only and independent of plant
control functions.

## 21. Relationship to Other Project Documents

This document should be read with:

- `docs/engineering/refinery-read-only-monitoring-data-architecture.md`
- `docs/engineering/refinery-process-variable-dictionary.md`
- `docs/engineering/refinery-equipment-register.md`
- `docs/engineering/refinery-process-calculations-and-engineering-basis.md`
- `docs/engineering/chemical-refining-process-basis.md`
- `docs/engineering/desmet-100tpd-refinery-guide.md`
- `README.md`

Where calculation definitions are concerned, the governing
engineering calculations document takes precedence over this
database design.

Where equipment and process-variable identifiers are concerned,
their respective controlled project registers and dictionaries
remain authoritative.
