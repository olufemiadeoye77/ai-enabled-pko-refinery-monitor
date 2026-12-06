# Refinery Process-Variable Dictionary

## Document Control

| Field | Description |
|---|---|
| Project | AI-Enabled PKO Refinery Monitoring and OT Security Platform |
| Reference refinery capacity | 100 MT/day — capacity basis pending confirmation (crude-oil feed or finished-oil production) |
| Technology reference | Desmet edible-oil refining technology |
| Document status | Preliminary engineering document |
| Current development stage | Stage 2B — Process-Variable Dictionary |
| Monitoring philosophy | Read-only process monitoring |
| Plant verification | Pending |

---

## 1. Purpose

This document establishes the project-defined process-variable
dictionary for the refinery monitoring platform.

It defines the process measurements, laboratory results,
equipment-status signals and calculated indicators that may
be required for monitoring refinery operations.

The dictionary is separate from:

1. The equipment register.
2. The installed instrument register.
3. The equipment-to-instrument mapping.
4. The process calculation register.
5. The monitoring alarm and event rules.

A process-variable ID identifies a monitoring concept. It is
not an installed instrument tag or proof that a measurement
is available from the plant control system.

## 2. Scope

The dictionary will cover the following process areas:

- Crude-oil reception and storage.
- Common acid conditioning.
- Chemical neutralization and separation.
- Washing and drying, where installed.
- Bleaching and filtration.
- Deodorization and physical deacidification.
- PFAD recovery and finished-oil handling.
- Utilities and supporting systems.

The initial process-variable definitions cover common acid
conditioning and chemical neutralization and separation,
including preliminary washing and drying variables.

Additional process areas will be developed in subsequent
sections.

## 3. Evidence and Verification Principles

Every process variable must be distinguished from the
evidence supporting its inclusion.

The project uses the following evidence classifications:

| Evidence status | Meaning |
|---|---|
| USER_REPORTED | Information supplied by the plant representative |
| DOCUMENT_PENDING | Requires confirmation from plant documentation |
| DESIGN_REFERENCE | Based on general process or technology reference |
| ENGINEERING_ASSUMPTION | Temporary assumption requiring engineering review |
| DOCUMENT_VERIFIED | Confirmed by an approved plant document |
| FIELD_VERIFIED | Confirmed against installed equipment |
| APPROVED_FOR_MONITORING | Approved for use in the monitoring system |

A proposed process variable does not prove that a corresponding
instrument is installed.

The evidence status records the basis for including a variable
in the project dictionary. It does not establish that the
measurement instrument or data source is installed or available.

Measurement availability must be assessed separately. At this
stage, the measurement availability of all variables in this
initial dictionary is NOT_VERIFIED.

Actual instrument tags, measurement ranges, engineering units,
signal types and data sources must be verified against approved
plant documentation and installed equipment.

## 4. Variable Identification Convention

Project process-variable identifiers use the following pattern:

PV-AREA-NNN

Where:

- PV identifies a process variable.
- AREA identifies the process area.
- NNN is a sequential three-digit number.

The identifiers are project-defined and are not plant instrument
tags.

The initial area identifier is:

| Area code | Process area |
|---|---|
| AC | Acid conditioning |
| CN | Chemical neutralization and separation |

## 5. Variable Classification

Each variable is assigned a data classification.

| Classification | Description |
|---|---|
| MEASURED | Value obtained from a measurement instrument or verified data source |
| LABORATORY | Result obtained from laboratory analysis |
| EQUIPMENT_STATUS | Operating or availability state of equipment |
| EVENT_DERIVED | Duration or state derived from recorded process events |
| CALCULATED | Value produced from validated input measurements and an approved calculation |

A laboratory result must not be represented as a continuous
online measurement unless an appropriate online analyser
is confirmed.

An event-derived variable requires reliable event timestamps.

A calculated variable requires a separately documented
calculation basis, input measurements and engineering units.

## 6. Common Acid Conditioning

### 6.1 Process Description

The reported refinery arrangement uses a common
acid-conditioning tank.

The reported operation includes:

1. Receiving crude oil.
2. Starting mechanical agitation.
3. Introducing phosphoric acid.
4. Heating the oil to approximately 80 degrees C.
5. Allowing the required mixing and conditioning period.
6. Transferring conditioned oil to the selected downstream route.

The reported heating temperature is approximately 80 degrees C.
It is not an approved operating limit, alarm threshold or
control setpoint.

The actual acid concentration, dosing rate, conditioning time,
heating arrangement and operating limits require confirmation
from approved plant documentation.

### 6.2 Process-Variable Register

| Variable ID | Variable name | Classification | Route | Evidence status | Equipment association | Purpose |
|---|---|---|---|---|---|---|
| PV-AC-001 | Conditioning oil temperature | MEASURED | COMMON | USER_REPORTED | REF-TNK-002 | Monitor oil temperature during acid conditioning |
| PV-AC-002 | Conditioning tank level | MEASURED | COMMON | USER_REPORTED | REF-TNK-002 | Monitor tank inventory and operating level |
| PV-AC-003 | Conditioning agitator status | EQUIPMENT_STATUS | COMMON | USER_REPORTED | REF-AGT-001 | Monitor validated agitator operating feedback and, where available, separate start-command and trip indications |
| PV-AC-004 | Phosphoric acid dosing rate | MEASURED | COMMON | USER_REPORTED | REF-DOS-001 | Monitor the phosphoric-acid addition rate during conditioning |
| PV-AC-005 | Acid storage tank level | MEASURED | COMMON | ENGINEERING_ASSUMPTION | REF-TNK-005 | Monitor acid inventory; confirm actual storage arrangement |
| PV-AC-006 | Batch conditioning duration | EVENT_DERIVED | COMMON | DESIGN_REFERENCE | REF-TNK-002 | Assess elapsed time between validated batch-conditioning start and completion events |
| PV-AC-007 | Residual phosphorus | LABORATORY | COMMON | DESIGN_REFERENCE | Process sample point to be identified | Assess conditioning effectiveness using a defined laboratory analyte basis and method |
| PV-AC-008 | Crude-oil feed flow | MEASURED | COMMON | DESIGN_REFERENCE | Feed transfer equipment to be verified | Monitor crude-oil feed throughput |
| PV-AC-009 | Nominal conditioning residence time | CALCULATED | COMMON | ENGINEERING_ASSUMPTION | REF-TNK-002 and corresponding feed-flow measurement to be verified | Estimate nominal continuous-process conditioning residence time |

The equipment associations refer to project equipment IDs.
They do not establish installed instrument locations or
confirmed physical connections.

The route designation COMMON identifies a process function
that is reported or proposed as common to the refining routes.
It does not confirm that a particular physical tank, pump,
pipeline or instrument is shared by both routes. The installed
arrangement must be checked against approved plant drawings.

**Source-dependent classification**

The classification shown for PV-AC-004 is provisional.
A direct acid-flow measurement is classified as MEASURED.
A dosing rate inferred from pump calibration, stroke
frequency or other validated inputs is classified as
CALCULATED. The final classification must reflect the
verified measurement and data-acquisition method.

### 6.3 Engineering Units and Measurement Sources

| Variable ID | Proposed engineering unit | Measurement or data source | Verification requirement |
|---|---|---|---|
| PV-AC-001 | degrees C | Temperature transmitter or approved temperature record | Confirm installed temperature measurement and location |
| PV-AC-002 | To be confirmed | Level transmitter or approved level record | Confirm level instrument, range and unit |
| PV-AC-003 | Status value | Motor starter, MCC, PLC or approved equipment-status record | Distinguish start command, actual run feedback and trip indication; confirm signal availability and meaning |
| PV-AC-004 | To be confirmed | Direct acid-flow measurement, or validated calculation from dosing-system operating data | Confirm the actual measurement method; retain MEASURED only for a direct measurement and use CALCULATED when the rate is inferred from validated inputs |
| PV-AC-005 | To be confirmed | Level measurement or approved inventory record | Confirm storage tank and measurement arrangement |
| PV-AC-006 | Minutes or hours | Validated batch-conditioning start and completion timestamps | Define event start and end conditions |
| PV-AC-007 | Laboratory reporting unit to be confirmed | Laboratory analysis | Define whether the reported result is elemental phosphorus or another specified analyte basis; confirm sampling point, analytical method, frequency and reporting unit |
| PV-AC-008 | To be confirmed | Feed flowmeter or approved mass/volume record | Confirm measurement location, unit and compensation basis |
| PV-AC-009 | Minutes or hours | Calculated from effective working volume and corresponding volumetric oil flow rate | Confirm effective working volume, flow measurement location, compatible units and applicable operating basis |

No instrument tag numbers or measurement ranges are assigned
at this stage.

### 6.4 Important Monitoring Considerations

**Conditioning temperature**

The reported approximate temperature of 80 degrees C is
recorded as operating-context information only.

The monitoring system must not treat this value as a validated
alarm threshold or automatically classify deviations from it
as process faults.

**Agitation status**

A running indication alone does not prove adequate mixing.
Where available, additional motor current, speed or other
validated operating information may improve monitoring.

**Acid dosing**

Dosing rate and total acid consumption are different variables.
Total consumption requires a validated integration or inventory
reconciliation method. The dosing-rate classification depends on
its source: a direct flow measurement is MEASURED, while a rate
inferred from pump calibration, stroke frequency or other validated
inputs is CALCULATED and requires a documented calculation basis.

**Batch conditioning duration**

Duration requires clearly defined batch-conditioning start and
completion events. The system must not infer batch duration from
the interval between arbitrary telemetry records.

**Continuous nominal conditioning residence time**

Where continuous operation is applicable, nominal residence time
may be estimated as effective working volume divided by the
corresponding volumetric oil flow rate. The volume and flow rate
must represent the same process section and compatible operating
basis and units. This is a nominal estimate only; it does not
establish the actual residence-time distribution or prove that
every portion of oil receives an identical conditioning period.

**Residual phosphorus**

Residual phosphorus is a laboratory quality indicator unless
an online analyser is confirmed. Sampling frequency and the
approved acceptance criteria remain to be established.

**Feed flow**

The actual feed measurement location and whether the measurement
represents mass flow or volumetric flow must be confirmed.

### 6.5 Outstanding Verification Requirements

The following information is required before these variables
can be approved for plant monitoring:

1. Approved P&ID showing the acid-conditioning tank and
   associated process connections.
2. Installed temperature measurement tag and location.
3. Tank level measurement arrangement and engineering unit.
4. Agitator motor-status signal and available electrical data.
5. Phosphoric-acid dosing system arrangement and measurement basis.
6. Acid storage tank identification and level measurement.
7. Batch-conditioning start and completion event definitions.
8. Residual-phosphorus laboratory method and sampling point.
9. Crude-oil feed flow measurement location and unit.
10. Effective conditioning working volume and the corresponding
    volumetric flow measurement for the same process section,
    including the operating basis, where a continuous residence-
    time calculation is applicable.
11. Approved operating procedures and applicable process limits.

## 7. Chemical Neutralization and Separation

### 7.1 Process Description

This section defines proposed monitoring variables for the
chemical refining route downstream of common acid conditioning.

The preliminary engineering basis describes the following
process sequence:

1. Conditioned oil leaves the common acid-conditioning stage.
2. Caustic soda (NaOH) is introduced downstream of acid
   conditioning.
3. Oil and caustic pass through a static or high-shear mixer.
4. The mixture enters a neutralization retention vessel,
   where such a vessel is installed.
5. Neutralized oil enters a primary disc centrifuge.
6. The primary separation produces neutralized oil and
   a soapstock phase.
7. Neutralized oil proceeds to washing and wash separation.
8. The washed oil proceeds to vacuum drying.

The exact equipment arrangement, caustic injection location,
mixing configuration and retention arrangement require
confirmation against approved plant drawings.

The caustic dosing location must remain downstream of
phosphoric-acid conditioning. The monitoring platform must
not infer that the dosing point is physically located at
a particular pipeline or vessel without verification.

### 7.2 Process-Variable Register

| Variable ID | Variable name | Classification | Route | Evidence status | Equipment association | Purpose |
|---|---|---|---|---|---|---|
| PV-CN-001 | Conditioned-oil feed flow to neutralization | MEASURED | CHEMICAL | DESIGN_REFERENCE | Feed transfer equipment to be verified | Monitor oil flow entering the chemical neutralization stage |
| PV-CN-002 | Feed free fatty acid (FFA) | LABORATORY | CHEMICAL | DESIGN_REFERENCE | Process sample point to be identified | Establish feed acidity for neutralization assessment |
| PV-CN-003 | Residual acidity after acid conditioning | LABORATORY | CHEMICAL | DESIGN_REFERENCE | Process sample point to be identified | Assess residual acidity before caustic treatment |
| PV-CN-004 | NaOH solution concentration | LABORATORY | CHEMICAL | DESIGN_REFERENCE | REF-TNK-006 | Confirm caustic solution concentration using an approved analysis |
| PV-CN-005 | NaOH dosing rate | MEASURED | CHEMICAL | DESIGN_REFERENCE | REF-DOS-002 | Monitor caustic addition rate |
| PV-CN-006 | Neutralization mixer status | EQUIPMENT_STATUS | CHEMICAL | DESIGN_REFERENCE | REF-MIX-001 | Monitor mixer operating or stopped state |
| PV-CN-007 | Neutralization temperature | MEASURED | CHEMICAL | DESIGN_REFERENCE | Neutralization process location to be verified | Monitor oil temperature during neutralization |
| PV-CN-008 | Neutralization retention duration | EVENT_DERIVED | CHEMICAL | DESIGN_REFERENCE | REF-TNK-007, if installed | Assess elapsed retention time using validated process events |
| PV-CN-009 | Primary centrifuge operating status | EQUIPMENT_STATUS | CHEMICAL | DESIGN_REFERENCE | REF-CEN-001 | Monitor primary separation equipment status |
| PV-CN-010 | Soapstock quantity | MEASURED | CHEMICAL | DESIGN_REFERENCE | REF-TNK-008, if installed | Monitor separated soapstock quantity using a verified measurement or record |
| PV-CN-011 | Wash-water flow | MEASURED | CHEMICAL | DESIGN_REFERENCE | Washing-water supply arrangement to be verified | Monitor water supplied to the oil-washing stage |
| PV-CN-012 | Wash-water temperature | MEASURED | CHEMICAL | DESIGN_REFERENCE | Washing-water supply arrangement to be verified | Monitor wash-water temperature |
| PV-CN-013 | Washing centrifuge operating status | EQUIPMENT_STATUS | CHEMICAL | DESIGN_REFERENCE | REF-CEN-002, if installed | Monitor wash-stage separation equipment status |
| PV-CN-014 | Vacuum drying pressure | MEASURED | CHEMICAL | DESIGN_REFERENCE | REF-DRY-001, if applicable | Monitor vacuum conditions during drying |
| PV-CN-015 | Residual soap in washed oil | LABORATORY | CHEMICAL | DESIGN_REFERENCE | Product sample point to be identified | Assess washing and separation effectiveness |
| PV-CN-016 | Final oil moisture after drying | LABORATORY | CHEMICAL | DESIGN_REFERENCE | Product sample point to be identified | Assess oil dryness after vacuum drying |
| PV-CN-017 | Nominal neutralization residence time | CALCULATED | CHEMICAL | ENGINEERING_ASSUMPTION | Neutralization process section and effective working volume to be verified | Estimate nominal residence time during continuous operation |

The equipment associations refer to project equipment IDs.
They do not prove that the equipment is installed or that
the proposed measurement is available.

**Source-dependent classification**

The classifications shown for PV-CN-005 and PV-CN-010
are provisional.

For PV-CN-005, a direct caustic-flow measurement is
classified as MEASURED. A dosing rate inferred from
pump calibration, stroke frequency or other validated
inputs is classified as CALCULATED.

For PV-CN-010, a direct flow or weighing measurement
is classified as MEASURED. A quantity derived from
validated tank inventory, production records or other
accounting inputs is classified as CALCULATED.

The final classifications must reflect the verified
measurement and data-acquisition methods.

REF-TNK-007, REF-TNK-008 and REF-CEN-002 are conditional
equipment associations. Their use depends on confirmation
of the actual plant arrangement.

### 7.3 Engineering Units and Measurement Sources

| Variable ID | Proposed engineering unit | Measurement or data source | Verification requirement |
|---|---|---|---|
| PV-CN-001 | To be confirmed | Oil flow measurement or approved mass/volume record | Confirm measurement location, unit and flow basis |
| PV-CN-002 | Laboratory reporting unit to be confirmed | Feed-oil laboratory analysis | Confirm test method, sampling point and reporting basis |
| PV-CN-003 | Laboratory reporting unit to be confirmed | Laboratory analysis after acid conditioning | Confirm analytical method and sample location |
| PV-CN-004 | Concentration unit to be confirmed | Approved laboratory assay of NaOH solution | Confirm concentration basis and test method |
| PV-CN-005 | To be confirmed | Dosing flow measurement or validated dosing record | Confirm whether rate is directly measured or derived |
| PV-CN-006 | Status value | Motor starter, MCC, PLC or approved equipment-status record | Confirm signal availability and status meaning |
| PV-CN-007 | degrees C | Temperature measurement or approved process record | Confirm instrument location, range and unit |
| PV-CN-008 | Minutes or hours | Validated process start and completion timestamps | Confirm retention vessel and event definitions |
| PV-CN-009 | Status value | Motor starter, MCC, PLC or approved equipment-status record | Confirm centrifuge status signal and meaning |
| PV-CN-010 | To be confirmed | Validated flow, weighing, inventory or production record | Confirm measurement method and accounting basis |
| PV-CN-011 | To be confirmed | Wash-water flow measurement or approved record | Confirm flow measurement location and unit |
| PV-CN-012 | degrees C | Temperature measurement or approved water-temperature record | Confirm measurement location and unit |
| PV-CN-013 | Status value | Motor starter, MCC, PLC or approved equipment-status record | Confirm washing centrifuge installation and signal |
| PV-CN-014 | Pressure unit to be confirmed | Vacuum pressure transmitter or approved pressure record | Confirm pressure reference, location, range and unit |
| PV-CN-015 | Laboratory reporting unit to be confirmed | Laboratory analysis of washed oil | Confirm analytical method and sample point |
| PV-CN-016 | Laboratory reporting unit to be confirmed | Laboratory moisture analysis | Confirm analytical method and sample point |
| PV-CN-017 | Minutes or hours | Effective working volume divided by corresponding volumetric oil flow rate | Confirm effective volume, flow measurement location, compatible units and continuous operating basis |

No instrument tags, measurement ranges or operating limits
are assigned at this stage.

### 7.4 Important Monitoring Considerations

**Feed FFA and residual acidity**

Feed FFA and residual acidity after acid conditioning are
separate quality indicators. They must retain their individual
sample points, timestamps and analytical results.

Neither result should be assumed to be continuously available
unless an appropriate online analyser is verified.

**NaOH concentration and dosing rate**

NaOH concentration and NaOH dosing rate are different inputs.
A concentration result must not be substituted for a dosing
rate measurement.

The actual caustic dosing calculation must be validated against
oil feed flow, measured feed FFA, NaOH concentration, residual
acidity and the approved operating excess-alkali requirement.

No dosing formula, excess-alkali factor or control setpoint
is established by this dictionary.

The dosing-rate classification depends on the measurement
method. A rate obtained from a direct flow measurement is
MEASURED. A rate inferred from pump calibration, stroke
frequency or other validated inputs is CALCULATED and
requires a documented calculation basis.

**Neutralization mixing and retention**

A mixer running indication does not independently establish
adequate mixing.

Retention duration requires a verified process start event
and completion event. If no separate retention vessel exists,
the actual process arrangement and suitable event definitions
must be established before calculating a duration.

For continuous operation, nominal neutralization residence
time may be estimated as effective working volume divided by
the corresponding volumetric oil flow rate. The volume and
flow must represent the same process section and compatible
operating basis and units. This is a nominal estimate only;
it does not establish the actual residence-time distribution.
The calculation is conditional on verification of the actual
process arrangement, effective working volume and flow source.

**Primary separation and soapstock**

Centrifuge operating status does not prove separation quality.

Soapstock quantity must be based on a verified measurement
or production-accounting method. Tank level alone must not
be treated as soapstock quantity without a validated tank
calibration and appropriate inventory calculation.

**Washing**

Wash-water flow and temperature must be associated with
the actual wash-water supply and injection arrangement.

The washing centrifuge status is conditional on confirmation
that a separate washing separator is installed.

**Vacuum drying**

The vacuum measurement must be associated with the actual
drying equipment and measurement point. The pressure value
must identify whether it is reported as absolute pressure
or gauge pressure. These are different reference systems,
and the measurement basis must be recorded.

**Residual soap and final oil moisture**

Residual soap and final oil moisture are laboratory quality
indicators unless suitable online analysers are confirmed.

Their sampling points, analytical methods, reporting units
and acceptance criteria require plant-specific approval.

### 7.5 Outstanding Verification Requirements

The following information is required before these variables
can be approved for plant monitoring:

1. Approved P&ID showing the conditioned-oil transfer route
   and caustic injection point.
2. Actual NaOH preparation and storage arrangement.
3. NaOH concentration specification, assay method and dosing basis.
4. Installed caustic dosing equipment and measurement availability.
5. Neutralization mixer type, location and status-signal availability.
6. Neutralization temperature measurement location.
7. Confirmation of a separate retention vessel, if applicable.
8. Validated retention start and completion event definitions.
9. Primary centrifuge identification and available status signals.
10. Soapstock collection and quantity measurement method.
11. Actual washing arrangement and wash-water measurement points.
12. Confirmation of a separate washing centrifuge, if applicable.
13. Vacuum drying equipment identification and pressure reference.
14. Residual-soap and final-moisture laboratory methods and sample points.
15. Effective neutralization working volume and corresponding
    volumetric oil-flow measurement for the same process section,
    where continuous residence-time calculation is applicable.
16. Approved operating procedures, quality criteria and process limits.

## 8. Data Integrity and Monitoring Boundaries


The monitoring platform must:

- Preserve original measurement timestamps.
- Preserve original engineering units and source identifiers.
- Identify missing, stale and invalid measurements.
- Distinguish laboratory data from continuous telemetry.
- Distinguish measured values from calculated values.
- Avoid treating unavailable measurements as zero.
- Record the evidence and verification status of each variable.
- Operate in a read-only monitoring role.

No PLC, SCADA, DCS or safety-system control commands
will be issued by this project.

## 9. Document Development Status

| Section | Status |
|---|---|
| Document purpose and scope | Drafted |
| Evidence and verification principles | Drafted |
| Variable identification convention | Drafted |
| Variable classification | Drafted |
| Common acid conditioning | Initial draft |
| Chemical neutralization and primary separation | Initial draft |
| Washing and drying | Preliminary variables drafted; verification pending |
| Bleaching and filtration | Pending |
| Deodorization | Pending |
| PFAD and finished-oil handling | Pending |
| Utilities | Pending |

This document remains preliminary until the process variables,
measurement sources, engineering units and installed tags
have been reviewed against plant evidence.

