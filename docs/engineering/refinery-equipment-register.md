# Refinery Equipment Register

## 1. Document purpose

This register establishes the preliminary equipment model for the
AI-Enabled PKO Refinery Monitoring and OT Security Platform.

The reference refinery capacity is 100 MT/day, based on the
preliminary engineering guide.

The register identifies equipment that may be required for the
process areas described in the engineering basis. It is not an
as-built equipment list and does not confirm that any listed
equipment is installed at the plant.

The actual plant configuration must be verified against approved
PFDs, P&IDs, equipment lists, datasheets and field observations.

## 2. Identification principles

Each equipment item receives a unique project equipment identifier.

The identifier format is:

`REF-[EQUIPMENT CLASS]-[SEQUENCE NUMBER]`

Examples:

- REF-TNK-001
- REF-PMP-001
- REF-BLE-001

These identifiers are project placeholders. They are not:
- Manufacturer equipment numbers.
- Desmet standard equipment numbers.
- Installed plant equipment tags.
- Instrument tags.
- PLC or DCS addresses.

Equipment IDs, process-variable IDs, instrument tags, data-source
identifiers and calculated-indicator IDs must remain separate.

## 3. Evidence and verification status

The project uses the following evidence classifications:

| Status | Meaning |
|---|---|
| USER_REPORTED | Information reported by the user; not independently verified |
| DOCUMENT_PENDING | Awaiting supporting plant documentation |
| DESIGN_REFERENCE | Based on a general process or technology reference |
| ENGINEERING_ASSUMPTION | A preliminary engineering assumption requiring confirmation |
| DOCUMENT_VERIFIED | Supported by an approved or controlled plant document |
| FIELD_VERIFIED | Confirmed through an appropriate plant field-verification process |
| APPROVED_FOR_MONITORING | Approved for use in the monitoring platform |

A preliminary equipment entry must not be treated as an installed
equipment item merely because it appears in this register.

## 4. Process route classification

| Route classification | Meaning |
|---|---|
| COMMON | Potentially shared by chemical and physical refining routes |
| CHEMICAL | Associated with chemical refining |
| PHYSICAL | Associated with physical refining |
| CONDITIONAL | Depends on the actual plant configuration or selected process route |
| UTILITY | Supports one or more refinery process areas |

The route classification describes the intended process relationship,
not confirmed physical installation or piping connectivity.

## 5. Preliminary equipment register

### 5.1 Crude-oil reception and storage

| Equipment ID | Equipment description | Process area | Route | Evidence status | Verification notes |
|---|---|---|---|---|---|
| REF-TNK-001 | Crude-oil storage tank | Reception | COMMON | ENGINEERING_ASSUMPTION | Tank quantity, capacity and arrangement pending verification |
| REF-PMP-001 | Crude-oil transfer pump | Reception | COMMON | ENGINEERING_ASSUMPTION | Pump duty and installed arrangement pending verification |
| REF-FLT-003 | Crude-oil strainer or filter | Reception | CONDITIONAL | DESIGN_REFERENCE | Type and location pending P&ID verification |
| REF-HEX-001 | Heat exchanger | Process heating or heat recovery | CONDITIONAL | DESIGN_REFERENCE | Actual service, location and duty pending P&ID verification |

### 5.2 Acid conditioning and common pretreatment

| Equipment ID | Equipment description | Process area | Route | Evidence status | Verification notes |
|---|---|---|---|---|---|
| REF-TNK-002 | Acid-conditioning tank | Conditioning | COMMON | USER_REPORTED | User-reported common conditioning tank; field arrangement pending verification |
| REF-AGT-001 | Conditioning-tank agitator | Conditioning | COMMON | USER_REPORTED | Agitation reported; equipment details pending verification |
| REF-DOS-001 | Phosphoric-acid dosing system | Conditioning | COMMON | USER_REPORTED | Dosing arrangement and capacity pending verification |
| REF-HTG-001 | Acid-conditioning tank heating system | Conditioning | COMMON | USER_REPORTED | Heating to approximately 80°C reported; confirm whether heating uses a coil, jacket or external exchanger, and verify heating medium and control arrangement |
| REF-TNK-005 | Acid storage tank | Chemical storage | COMMON | ENGINEERING_ASSUMPTION | Storage arrangement and containment pending verification |
| REF-PMP-002 | Conditioned-oil transfer pump | Conditioning | COMMON | ENGINEERING_ASSUMPTION | Pump identity and duty pending verification |
| REF-DRY-001 | Vacuum drying/deaeration equipment | Pretreatment and drying | CONDITIONAL | DESIGN_REFERENCE | Confirm whether chemical-route drying and physical-route deaeration/drying use one shared unit or separate units; verify connections and duties from P&IDs |


### 5.3 Chemical refining

| Equipment ID | Equipment description | Process area | Route | Evidence status | Verification notes |
|---|---|---|---|---|---|
| REF-TNK-006 | Caustic preparation or storage tank | Chemical preparation | CHEMICAL | DESIGN_REFERENCE | Preparation and storage arrangement pending verification |
| REF-DOS-002 | Caustic dosing/injection system | Neutralization | CHEMICAL | USER_REPORTED | Caustic addition downstream of acid conditioning reported; confirm exact injection point, control arrangement and capacity against P&IDs and field evidence |
| REF-MIX-001 | Neutralization mixer | Neutralization | CHEMICAL | DESIGN_REFERENCE | Mixer type and location pending P&ID verification |
| REF-TNK-007 | Neutralization retention vessel | Neutralization | CONDITIONAL | DESIGN_REFERENCE | Separate vessel may or may not be installed |
| REF-CEN-001 | Primary separator or centrifuge | Separation | CHEMICAL | DESIGN_REFERENCE | Manufacturer, model and duty pending verification |
| REF-TNK-008 | Soapstock collection tank | By-product handling | CHEMICAL | CONDITIONAL | Presence and arrangement pending verification |
| REF-TNK-009 | Washing-water tank | Washing | CONDITIONAL | DESIGN_REFERENCE | Washing stage and tank arrangement pending verification |
| REF-CEN-002 | Washing separator or centrifuge | Washing | CONDITIONAL | DESIGN_REFERENCE | Washing configuration pending verification |


### 5.4 Bleaching and filtration (common refining section)

| Equipment ID | Equipment description | Process area | Route | Evidence status | Verification notes |
|---|---|---|---|---|---|
| REF-TNK-010 | Bleaching-earth storage or preparation vessel | Earth handling | COMMON | DESIGN_REFERENCE | Storage and preparation arrangement pending verification |
| REF-DOS-003 | Bleaching-earth feeding or dosing system | Earth handling | COMMON | DESIGN_REFERENCE | Feeder type and dosing arrangement pending verification |
| REF-BLE-001 | Bleaching vessel | Bleaching | COMMON | DESIGN_REFERENCE | Continuous or batch configuration pending verification |
| REF-AGT-002 | Bleaching-vessel agitator | Bleaching | COMMON | DESIGN_REFERENCE | Agitation arrangement pending verification |
| REF-FLT-001 | Pressure-leaf filter | Filtration | COMMON | DESIGN_REFERENCE | Filter design and number of units pending verification |
| REF-FLT-002 | Polishing filter | Filtration | COMMON | DESIGN_REFERENCE | Filter type and location pending verification |
| REF-TNK-012 | Bleached-oil buffer tank | Bleached-oil handling | COMMON | DESIGN_REFERENCE | Presence and arrangement pending verification |
| REF-PMP-003 | Bleached-oil transfer pump | Bleached-oil handling | COMMON | ENGINEERING_ASSUMPTION | Pump duty and arrangement pending verification |

### 5.5 Deodorization and physical deacidification

| Equipment ID | Equipment description | Process area | Route | Evidence status | Verification notes |
|---|---|---|---|---|---|
| REF-HEX-002 | Oil heat-recovery exchanger | Deodorizer heating | CONDITIONAL | DESIGN_REFERENCE | Exchanger arrangement and service pending verification |
| REF-HEX-003 | Final oil-heating exchanger | Deodorizer heating | CONDITIONAL | DESIGN_REFERENCE | Heating-medium arrangement pending verification |
| REF-DEO-001 | Deodorizer | Deodorization | COMMON | DESIGN_REFERENCE | Actual design, compartments and configuration pending verification |
| REF-VAC-001 | Vacuum system | Deodorization | COMMON | DESIGN_REFERENCE | Vacuum-generation arrangement pending verification |
| REF-CND-001 | Vapour condenser | Vapour recovery | CONDITIONAL | DESIGN_REFERENCE | Condenser arrangement and service pending verification |
| REF-PMP-004 | Deodorized-oil transfer pump | Deodorization | COMMON | ENGINEERING_ASSUMPTION | Pump duty and arrangement pending verification |
| REF-HEX-004 | Deodorized-oil cooling exchanger | Oil cooling | CONDITIONAL | DESIGN_REFERENCE | Cooling and heat-recovery arrangement pending verification |

### 5.6 PFAD recovery and finished-oil storage

| Equipment ID | Equipment description | Process area | Route | Evidence status | Verification notes |
|---|---|---|---|---|---|
| REF-TNK-003 | Fatty-acid distillate collection tank | PFAD recovery | PHYSICAL | DESIGN_REFERENCE | Tank capacity and recovery arrangement pending verification |
| REF-TNK-004 | Finished-oil storage tank | Product storage | COMMON | ENGINEERING_ASSUMPTION | Tank quantity, capacity and segregation pending verification |
| REF-PMP-005 | Finished-oil transfer pump | Product handling | COMMON | ENGINEERING_ASSUMPTION | Pump duty and destination pending verification |

### 5.7 Utilities and supporting systems

| Equipment ID | Equipment description | Process area | Route | Evidence status | Verification notes |
|---|---|---|---|---|---|
| REF-UTL-001 | Steam supply and distribution system | Utilities | UTILITY | DESIGN_REFERENCE | Boiler, headers and distribution arrangement pending verification |
| REF-UTL-002 | Heating-medium system | Utilities | UTILITY | CONDITIONAL | Heating medium and circulation arrangement pending verification |
| REF-UTL-003 | Cooling-water system | Utilities | UTILITY | DESIGN_REFERENCE | Cooling source, pumps and distribution pending verification |
| REF-UTL-004 | Compressed-air system | Utilities | UTILITY | DESIGN_REFERENCE | Supply and instrument-air arrangement pending verification |
| REF-UTL-005 | Process-water system | Utilities | UTILITY | DESIGN_REFERENCE | Water source, treatment and distribution pending verification |
| REF-UTL-006 | Electrical power distribution | Utilities | UTILITY | DESIGN_REFERENCE | Electrical architecture and monitoring points pending verification |

## 6. Register interpretation and limitations

1. The equipment list is preliminary and is not a declaration of
   installed plant equipment.
2. Equipment quantities have deliberately not been assigned.
3. No manufacturer, model, capacity, design pressure, design
   temperature or operating limit is assumed.
4. Conditional equipment must be retained only if the actual plant
   configuration supports it.
5. Chemical and physical refining equipment must not be assumed to
   operate simultaneously merely because both routes appear in
   this register.
6. The actual process route must be established from approved
   process documentation and operating arrangements.
7. Equipment IDs must not be copied into instrument-tag fields.
8. Actual instrument tags must be taken from approved P&IDs or a
   verified instrument index.
9. Equipment status and verification status must be maintained
   separately when the detailed asset model is developed.
10. Changes to equipment identity or process association must be
    traceable.

## 7. Required verification documents

The following documents are required to progress preliminary
equipment entries toward verified plant records:

| Document | Verification purpose |
|---|---|
| Process Flow Diagram (PFD) | Confirm process sequence and major equipment |
| Piping and Instrumentation Diagrams (P&IDs) | Confirm equipment connections, valves and instruments |
| Approved equipment list | Confirm installed equipment identifiers and descriptions |
| Equipment datasheets | Confirm equipment specifications and ratings |
| Desmet operating documentation | Confirm equipment operating principles and design arrangement |
| Field verification records | Confirm actual installation and identification |

## 8. Relationship with subsequent project documents

This equipment register will provide the equipment reference for:

- Process-variable dictionary.
- Instrument register.
- Equipment-to-instrument mapping.
- Process calculation definitions.
- Synthetic refinery telemetry.
- Monitoring and anomaly-detection functions.
- OT cybersecurity event correlation.

The process-variable dictionary will define what the platform
measures. The instrument register will identify the actual
measurement instruments and their verified plant tags.

These documents must retain separate identifiers and traceable
relationships.

## 9. Engineering approval principle

No preliminary equipment entry may be represented as an approved
plant asset or used as the basis for plant-specific alarm thresholds
until the required engineering evidence has been reviewed.

**Design principle: The equipment register must describe the real
refinery as verified by plant documentation and field evidence,
not an assumed standard refinery arrangement.**
