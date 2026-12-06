# Continuous versus Batch Refinery Engineering Comparison

## Document Control

| Field | Description |
|---|---|
| Project | AI-Enabled PKO Refinery Monitoring and OT Security Platform |
| Document | Continuous versus Batch Refinery Engineering Comparison |
| Document status | PRELIMINARY ENGINEERING REFERENCE |
| Refinery reference | Desmet 100 TPD reference — capacity basis pending confirmation (crude-oil feed or finished-oil production) |
| Revision | 0.1 |
| Evidence basis | User-reported operating experience and preliminary technology references |
| Approval status | NOT APPROVED FOR PLANT IMPLEMENTATION |

---

## 1. Purpose

This document records engineering differences between continuous and
batch vegetable-oil refining arrangements, with particular reference
to the proposed Desmet 100 TPD palm kernel oil (PKO) refinery project.

It identifies equipment and process characteristics that may affect:

- Process continuity and throughput.
- Heat recovery and energy consumption.
- Equipment sizing and pumping capacity.
- Chemical dosing and mixing.
- Bleaching capacity and process contact time.
- Deaeration and deodorization.
- Fatty-acid recovery and vacuum generation.
- Process monitoring and OT data requirements.

The document is an engineering reference. It does not establish that
any listed equipment, capacity, arrangement or instrument is installed
in the referenced refinery.

## 2. Evidence and Verification Principles

The following evidence classifications apply:

| Classification | Meaning |
|---|---|
| USER_REPORTED | Operating experience or information reported by the project owner |
| DOCUMENT_PENDING | Requires confirmation from approved vendor or plant documentation |
| DESIGN_REFERENCE | Preliminary engineering concept used to develop the project |
| ENGINEERING_ASSUMPTION | A provisional assumption requiring engineering review |
| DOCUMENT_VERIFIED | Confirmed against an applicable approved document |
| FIELD_VERIFIED | Confirmed against installed plant equipment |
| APPROVED_FOR_MONITORING | Approved for inclusion in the plant monitoring design |

A published technology example does not establish the exact configuration
of the project refinery.

Equipment counts, capacities, operating conditions, instrument tags and
control arrangements must be checked against approved PFDs, P&IDs,
equipment datasheets and vendor documentation.

## 3. Important Process-Mode Distinction

A refinery should not automatically be classified as entirely continuous
or entirely batch-operated.

Different process sections may use different operating modes.

For example, continuous oil preparation, neutralization and bleaching
may be integrated with a deodorization section that operates
semi-continuously.

The operating mode must therefore be recorded separately for each
process section.

| Process section | Possible operating mode | Project evidence status |
|---|---|---|
| Crude-oil reception and transfer | Continuous or batch | DOCUMENT_PENDING |
| Acid conditioning | Continuous or batch | DOCUMENT_PENDING |
| Chemical neutralization | Continuous or batch | DOCUMENT_PENDING |
| Physical refining preparation | Continuous or batch | DOCUMENT_PENDING |
| Bleaching | Continuous or batch | DOCUMENT_PENDING |
| Filtration | Continuous or batch | DOCUMENT_PENDING |
| Deaeration | Dependent on process arrangement | DOCUMENT_PENDING |
| Deodorization | Continuous or semi-continuous | DOCUMENT_PENDING |
| Oil cooling and heat recovery | Dependent on process arrangement | DOCUMENT_PENDING |
| Finished-oil transfer | Continuous or batch | DOCUMENT_PENDING |

The project owner's reported operating experience indicates
that both chemical and physical refining can be operated
continuously. This is recorded as USER_REPORTED and does not
by itself verify the Desmet plant layout.

## 4. Equipment and Design Features

### 4.1 Heat Exchangers and Heat Recovery

Continuous refinery arrangements may use heat exchangers to recover
heat from hot outgoing oil and transfer it to incoming crude oil.

This arrangement can:

- Reduce external heating demand.
- Improve thermal energy utilisation.
- Reduce the heating duty required from downstream heaters.
- Integrate incoming and outgoing process streams.

The project owner's operating experience describes hot outlet oil
transferring heat to incoming oil through heat exchangers.

Operating observation: USER_REPORTED.
Project heat-recovery arrangement: DOCUMENT_PENDING.

The following details require verification:

1. Number and type of heat exchangers.
2. Process streams connected to each exchanger.
3. Oil flow direction and exchanger arrangement.
4. Design and operating temperatures.
5. Design pressure and pressure drop.
6. Heat-transfer duty and exchanger capacity.
7. Bypass and isolation arrangements.
8. Installed temperature and pressure measurements.

Heat recovery must not be assumed to be identical across chemical
and physical refining routes.

### 4.2 Fatty-Acid Scrubber

A fatty-acid scrubber may be associated with the deodorization and
vacuum system to recover or condense fatty-acid vapours carried
from the deodorizer.

Its actual service, position and connection to the vacuum system
must be confirmed from the process drawings.

Potential monitoring variables include:

- Scrubber inlet and outlet temperature.
- Scrubbing-medium flow, where applicable.
- Scrubber pressure or vacuum condition.
- Recovered fatty-acid quantity, where measured.
- Relevant pump or circulation equipment status.

The presence of a scrubber in a published technology example does
not prove that the same equipment is installed in this project.

No dedicated fatty-acid scrubber equipment ID has been assigned
in the preliminary equipment register. A separate equipment entry
may be introduced if the approved project drawings and vendor
documentation confirm its presence and process duty.

Operating observation: USER_REPORTED.
Project scrubber configuration and process connection: DOCUMENT_PENDING.

### 4.3 Bleaching Tank Capacity and Additional Bleacher

Continuous operation requires the bleaching system to support the
required process throughput and validated contact conditions.

The project owner's operating experience identifies larger bleaching
tank capacity and the possible use of an additional bleacher as
differences that may be encountered when comparing continuous
and batch arrangements.

The actual number of bleaching vessels and their working capacities
must be confirmed.

Relevant engineering considerations include:

- Oil throughput.
- Effective working volume.
- Clay and other adsorbent dosing arrangement.
- Mixing and agitation.
- Temperature.
- Vacuum conditions, where applicable.
- Contact time.
- Filtration capacity.
- Changeover, cleaning and maintenance requirements.

An additional bleaching vessel must not be assumed without vendor
documentation or plant drawing confirmation.

Operating observation: USER_REPORTED.
Project equipment configuration: DOCUMENT_PENDING.

### 4.4 Pumps and Electric Motors

Continuous processing may require pumps and motors selected to
support the required continuous flow, operating pressure and
process duty.

The project owner's operating experience identifies pumps
and corresponding electric motors selected for the required
continuous process duty and capacity as features of the
continuous arrangements encountered.

Pump selection cannot be determined from capacity alone.

Verification should include:

- Required flow rate.
- Total dynamic head.
- Fluid density and viscosity at operating temperature.
- Pump type and efficiency.
- Motor rated power and operating speed.
- Starting method and electrical supply.
- Minimum-flow and protection arrangements.
- Seal and materials-of-construction requirements.
- Standby and duty-pump philosophy.

A higher motor rating must not automatically be interpreted as
proof of higher actual process flow.

Operating observation: USER_REPORTED.
Project equipment configuration: DOCUMENT_PENDING.

### 4.5 Deaerator Vessels

Deaeration equipment may be used to remove entrained air and
non-condensable gases from oil before downstream processing.

The exact function, vessel arrangement and vacuum connection
must be established from the applicable process design.

Potential monitoring variables include:

- Deaerator pressure.
- Oil inlet and outlet temperature.
- Oil feed flow.
- Vessel level, where applicable.
- Vacuum-system status.
- Relevant vent or ejector operating status.

A deaerator vessel must not be confused with the deodorizer column.
Their process duties and monitoring requirements are different.

Operating observation: USER_REPORTED.
Project equipment configuration: DOCUMENT_PENDING.

### 4.6 Injectors, Spargers and Ejectors

The term injector must be used carefully because different devices
perform different process functions.

#### 4.6.1 Chemical dosing injectors

Potential chemical dosing points include:

| Device | Process duty | Route |
|---|---|---|
| Phosphoric-acid injection system | Acid conditioning | Chemical and physical routes, subject to process design |
| Caustic-soda injection system | Chemical neutralization | Chemical route |
| Citric-acid dosing system | Optional pretreatment or trace-metal management | Where specified by process design |
| Antioxidant dosing system | Optional antioxidant addition | Where specified by process design |

The acid-conditioning and caustic injection locations must be
verified against the approved process design.

Caustic addition is downstream of acid conditioning in the
project's preliminary chemical-refining basis. Its exact injection
point remains subject to drawing verification.

#### 4.6.2 Steam spargers

Steam spargers introduce steam directly into oil or process vessels
for a defined process duty.

In deodorization, stripping steam supports the removal of volatile
components from the oil.

Potential monitoring variables include:

- Steam flow.
- Steam pressure.
- Steam temperature, where relevant.
- Steam supply condition.
- Sparger or distribution-system status, where available.

The number and location of spargers must be established from
the deodorizer design and vendor drawings.

#### 4.6.3 Deaerator air ejector or venturi

A venturi or ejector arrangement may be used to create or support
vacuum in a deaeration system.

The exact device type, motive medium and service must be verified.
It must not automatically be classified as a deodorizer vacuum
steam ejector.

#### 4.6.4 Steam-jet vacuum ejectors

Steam-jet ejectors use motive steam to generate vacuum.

A conventional vacuum arrangement may use multiple ejector stages
and associated condensers.

The number of stages, booster arrangements, intercondensers and
aftercondensers depend on the actual vacuum-system design.

#### 4.6.5 Mechanical vacuum pumps

Some vacuum arrangements use mechanical vacuum pumps rather
than conventional steam-jet ejector systems.

The selected technology may use liquid-ring or other mechanical
vacuum equipment, depending on the vendor design.

The project must establish whether the vacuum system uses:

- Steam-jet ejectors.
- Mechanical vacuum pumps.
- A combination of vacuum-generation technologies.
- A different vendor-specific arrangement.

The project owner's terms air vacuum and water vacuum are recorded
as USER_REPORTED descriptions. Their exact equipment meaning and
configuration remain to be verified.

## 5. Continuous and Batch Refinery Comparison

| Engineering consideration | Continuous arrangement | Batch arrangement |
|---|---|---|
| Material flow | Sustained process flow through connected equipment | Material processed in defined batches |
| Heat recovery | May use integrated feed/product heat exchangers | Heat recovery depends on batch equipment and design |
| Pumping | Pumps selected for continuous process duty | Transfer and circulation duties may be intermittent |
| Bleaching | Capacity and contact conditions designed around sustained throughput | Batch vessel capacity and cycle time influence output |
| Chemical dosing | May use controlled dosing related to continuous oil flow | May use batch quantity and recipe-based dosing |
| Process monitoring | Continuous trends and equipment-status monitoring | Batch identification, sequence, cycle and batch records |
| Process transitions | Start-up, steady-state, rate changes and shutdown | Filling, processing, emptying and batch changeover |
| Production accounting | Flow and inventory reconciliation over time | Batch quantity and batch yield reconciliation |
| Maintenance | May require duty/standby equipment and planned maintenance | Maintenance and cleaning may be coordinated with batch cycles |

This is a general engineering comparison. The actual refinery design
may combine features from both arrangements.

## 6. Vacuum-System Configuration

The vacuum system must be treated as a separate engineering subsystem.

Potential arrangements or technology features include:

1. Conventional steam-jet ejector systems with associated condensers.
2. Closed chilled barometric vacuum systems.
3. Sublimax or ice-condensing systems.
4. Mechanical vacuum pump systems.
5. Vendor-specific combinations of these technologies.

These descriptions are not necessarily mutually exclusive.
Some technologies may be combined or may describe related
features of a particular vendor-specific vacuum arrangement.

The exact arrangement determines:

- Vacuum-generation equipment.
- Motive-steam requirements, if applicable.
- Cooling-water or chilled-service requirements.
- Condenser arrangement.
- Non-condensable gas handling.
- Pressure measurement locations.
- Vacuum-system operating and maintenance requirements.

The terms air vacuum and water vacuum are retained as USER_REPORTED
descriptions pending clarification of the actual equipment.

No universal ejector count is assigned in this document.

## 7. Monitoring and OT Data Implications

The equipment differences identified above affect the monitoring
requirements of the refinery.

Potential monitoring categories include:

| Equipment or process area | Candidate monitoring data |
|---|---|
| Heat exchangers | Oil inlet/outlet temperatures, flow and pressure drop where measured |
| Fatty-acid scrubber | Temperature, pressure, circulation status and recovered quantity where measured |
| Bleaching vessels | Oil temperature, vessel level, agitation status, vacuum and dosing data |
| Pumps and motors | Run feedback, trip status, current, flow and discharge pressure where available |
| Deaerator | Pressure, temperature, flow and level where applicable |
| Chemical injectors | Reagent dosing rate, reagent concentration and relevant equipment status |
| Steam spargers | Steam flow and pressure |
| Steam-jet ejectors | Motive-steam condition and vacuum-system pressure |
| Mechanical vacuum pumps | Run status, trip status, relevant pressure and motor measurements |

These are candidate monitoring variables, not confirmed installed
instruments. Their applicability depends on verification of the
relevant equipment, availability of the measurement point, and
validation of the instrument or data source.

The monitoring platform is intended to be read-only. It must not
issue start, stop, reset, setpoint or process-control commands to
PLCs, DCS, SCADA or safety systems.

## 8. Design Verification Requirements

Before the equipment register and monitoring dictionary are approved,
the following evidence is required:

1. Approved process flow diagrams for chemical and physical routes.
2. Confirmation of the 100 TPD design-capacity basis, including
   whether it refers to crude-oil feed capacity or finished-oil
   production capacity.
3. Approved P&IDs for acid conditioning and chemical neutralization.
4. Approved P&IDs for bleaching and filtration.
5. Approved P&IDs for deaeration and deodorization.
6. Heat-exchanger datasheets and process duty information.
7. Bleaching vessel datasheets and working capacities.
8. Pump and motor datasheets.
9. Deaerator and deodorizer datasheets.
10. Fatty-acid scrubber datasheet and process connection details.
11. Chemical injector and dosing-system details.
12. Steam sparger and steam distribution drawings.
13. Vacuum-system process drawings and equipment datasheets.
14. Instrument index and approved instrument tags.
15. Approved control narratives and operating descriptions.
16. Confirmation of process mode for each individual section.

## 9. Injector and Ejector Count Policy

No definitive injector or ejector total is assigned to the
Desmet 100 TPD project at this stage.

Equipment counts depend on:

- Chemical or physical refining route.
- Continuous, batch or semi-continuous equipment selection.
- Deodorizer configuration.
- Number and arrangement of steam spargers.
- Vacuum-generation technology.
- Optional chemical dosing systems.
- Vendor-specific design.

Any preliminary count must be labelled illustrative and must not
be represented as an installed equipment inventory.

## 10. Relationship to Other Project Documents

This document supports the development of:

- `refinery-equipment-register.md`
- `refinery-process-variable-dictionary.md`
- `chemical-refining-process-basis.md`
- `desmet-100tpd-refinery-guide.md`

Equipment IDs, process-variable IDs and actual plant instrument
tags must remain separate namespaces.

Any equipment or process-variable additions must be reconciled
against the existing registers to prevent duplicate identifiers.

## 11. Development Status

This document is a preliminary engineering reference based on
user-reported operating experience and technology concepts
requiring verification.

It does not constitute an approved process design, vendor
specification, plant operating procedure or control philosophy.

No plant operating limits, alarm thresholds, equipment capacities,
instrument tags or final equipment counts are established here.

Further development requires review against approved Desmet
documentation and, where applicable, field verification.
