# Refinery Process Calculations and Engineering Basis

## 1. Document Control

| Field | Description |
|---|---|
| Project | AI-Enabled PKO Refinery Monitoring and OT Security Platform |
| Reference refinery capacity | 100 MT/day — capacity basis pending confirmation |
| Technology reference | Desmet edible-oil refining technology |
| Document title | Refinery Process Calculations and Engineering Basis |
| Document identifier | PKO-ENG-CALC-001 |
| Document status | Preliminary engineering document |
| Development stage | Stage 2C — Process Calculations and Engineering Basis |
| Refining routes | Chemical and physical |
| Monitoring architecture | Read-only process monitoring and decision support |
| Plant configuration | Pending verification against approved engineering documents |
| Calculation approval status | Not approved for operational control or plant setpoints |

### 1.1 Purpose

This document establishes a controlled engineering basis for defining,
classifying, documenting and validating process calculations for the
AI-Enabled PKO Refinery Monitoring and OT Security Platform.

It provides a traceable reference for calculations relating to:

- Refinery throughput and production accounting.
- Material balance and oil recovery.
- Chemical refining and reagent consumption.
- Physical refining and fatty-acid distillate recovery.
- Bleaching and filtration performance.
- Heat recovery and utility consumption.
- Vacuum-system monitoring.
- Process efficiency and performance indicators.

The calculations are intended to support process monitoring,
engineering analysis, production reporting and future analytical
or AI-enabled decision-support functions.

### 1.2 Relationship with Existing Engineering Documents

This document supplements, and does not replace, the following
project engineering documents:

1. `desmet-100tpd-refinery-guide.md`
2. `chemical-refining-process-basis.md`
3. `refinery-equipment-register.md`
4. `refinery-process-variable-dictionary.md`
5. `continuous-vs-batch-refinery-comparison.md`

The preliminary calculations in the refinery guide provide introductory
definitions. This document will establish the more detailed calculation
register, engineering assumptions, input requirements, units,
verification status and validation requirements.

Calculation identifiers introduced here shall be distinct from
equipment identifiers and process-variable identifiers.

### 1.3 Engineering Limitations

This document is a preliminary engineering reference.

Unless supported by approved plant documentation or verified operating
evidence:

- No equipment capacity shall be treated as confirmed.
- No process variable shall be assumed to be measured by an installed
  instrument.
- No operating limit, alarm threshold or control setpoint shall be
  inferred from a calculation.
- No design value shall automatically be treated as an actual operating
  value.
- No missing process data shall be replaced with invented values.
- No calculation shall be approved for plant control solely because
  its mathematical formula is defined.

All calculations must remain subject to appropriate engineering review
and verification before operational use.

### 1.4 Monitoring and Safety Boundary

The intended platform is read-only.

Its calculations may support monitoring, reporting, trend analysis,
data-quality assessment and engineering decision support.

The platform shall not independently initiate or modify:

- Pump or motor operation.
- Chemical dosing.
- Steam supply.
- Heating or cooling duty.
- Vacuum-system operation.
- Process start-up or shutdown.
- Any other plant control action.

## 2. Engineering Calculation Philosophy

### 2.1 General Principles

All refinery process calculations shall follow consistent engineering
principles to ensure accuracy, traceability, repeatability and
appropriate interpretation.

The following principles shall apply:

1. Every calculation must have a clearly defined engineering purpose.
2. Every calculation must identify its process boundary.
3. Every input must have a defined source, measurement basis and unit.
4. Measured, laboratory, calculated and assumed values must remain
   distinguishable.
5. All equations must be dimensionally consistent.
6. Mass-based and volume-based quantities must not be interchanged
   without an appropriate density basis and compatible reference
   conditions.
7. Chemical and physical refining calculations must be distinguished
   where their process mechanisms differ.
8. Calculation results must retain sufficient input and timestamp
   traceability for independent review.
9. Missing, invalid or unverified inputs must not produce apparently
   valid engineering results.
10. Calculation results must not be interpreted as operating limits
    unless separately approved.

### 2.2 Process Boundary Definition

Each calculation must define the process section or equipment boundary
to which it applies.

Examples include:

- Crude-oil reception and feed transfer.
- Acid conditioning.
- Chemical neutralization and separation.
- Bleaching and filtration.
- Physical deacidification and deodorization.
- PFAD condensation and collection.
- Finished-oil transfer and storage.
- Steam, cooling water and vacuum utilities.

For material-balance calculations, all relevant input, output,
recycle, by-product and inventory-change streams must be considered
within the selected boundary.

A calculation covering an individual process section must not be
presented as a complete refinery material balance.

### 2.3 Measurement and Data Classification

Calculation inputs shall retain their original data classification.

| Classification | Description |
|---|---|
| MEASURED | Obtained directly from a verified instrument or measurement system |
| LABORATORY | Obtained from an identified laboratory analysis |
| CALCULATED | Derived from other validated inputs using an approved calculation |
| ASSUMED | Introduced as an explicitly documented engineering assumption |
| DESIGN_REFERENCE | Obtained from a design document or vendor reference, subject to verification |
| USER_REPORTED | Based on operating information reported by plant personnel |
| DOCUMENT_PENDING | Awaiting confirmation from an appropriate engineering document |
| FIELD_VERIFIED | Confirmed against the installed plant or verified field evidence |

These classifications describe the origin or verification basis of
information. They shall not be used interchangeably.

A calculated result must not automatically inherit the verification
status of its inputs. Its calculation basis and all material input
dependencies must be assessed.

### 2.4 Engineering Units and Dimensional Consistency

Every calculation shall specify the engineering units of its inputs
and output.

The preferred units for this project are:

| Quantity | Preferred unit |
|---|---|
| Mass | kg or MT |
| Mass flow | kg/h or MT/h |
| Volume | m³ |
| Volumetric flow | m³/h |
| Temperature | °C |
| Temperature difference | K or °C difference |
| Pressure | kPa, bar or mbar, with reference basis stated |
| Density | kg/m³ |
| Time | seconds, minutes or hours |
| Energy | kJ or MJ |
| Power / heat-transfer rate | kW |
| Specific energy consumption | kWh/MT |
| Concentration | %, mg/kg or another explicitly defined basis |
| Acidity | % FFA, with the reporting basis identified |

Conversions between units must be explicit and documented.

Where pressure is used, absolute pressure and gauge pressure must
be clearly distinguished.

Where concentration is reported as a percentage, the basis must be
identified where relevant, for example mass fraction or volume fraction.

### 2.5 Mass and Volume Basis

Mass-based and volume-based measurements must remain separate unless
a validated conversion is available.

For conversion between volume and mass:

Mass = Volume × Density

The density value must correspond to the relevant material,
temperature and measurement basis.

A volumetric flow rate must not be treated as a mass flow rate without
an appropriate density value.

Oil, chemical solution, soapstock, PFAD, steam and cooling-water
quantities must be identified according to their respective material
and measurement bases.

### 2.6 Time-Basis Consistency

Production and consumption calculations must use consistent reporting
periods.

Examples include:

- Hourly.
- Shift-based.
- Daily.
- Batch-based.
- Campaign-based.

Input and output quantities used in the same recovery or consumption
calculation must cover the same defined period and process boundary.

Where storage tanks or intermediate vessels are involved, changes
in inventory during the reporting period must be considered before
a material balance is interpreted as complete.

### 2.7 Calculation Result Interpretation

A calculation result shall be interpreted in the context of:

- Input-data quality.
- Instrument and laboratory verification.
- Process operating mode.
- Feedstock type.
- Refining route.
- Process boundary.
- Reporting period.
- Relevant equipment configuration.

A mathematically valid result may still be unsuitable for engineering
interpretation if its inputs, assumptions or process boundary are
unverified.

## 3. Reference Refinery Capacity and Throughput Basis

### 3.1 Reference Design Capacity

The project uses a nominal refinery reference capacity of
100 metric tonnes per day (MT/day).

The capacity is currently a project design reference associated
with the Desmet 100 TPD refinery technology reference.

The exact capacity basis remains pending documentary verification.

The following alternatives must remain open:

1. 100 MT/day of crude-oil feed processed.
2. 100 MT/day of finished refined-oil production.

These alternatives represent different engineering capacity bases
and must not be treated as equivalent.

### 3.2 Theoretical Average Hourly Capacity

For a nominal 24-hour operating day:

Theoretical average hourly capacity:

Q = 100 MT/day ÷ 24 h/day

Q = 4.167 MT/h

This value is a theoretical average derived from the reference
daily capacity.

It is not confirmation of:

- Actual hourly feed rate.
- Maximum instantaneous throughput.
- Guaranteed vendor capacity.
- Actual daily production.
- Continuous operation for 24 hours.
- Equipment-specific hydraulic or mechanical capacity.

### 3.3 Operating-Time Adjustment

Where the refinery operates for fewer than 24 hours per day,
the average rate required to process a specified daily quantity
will differ from the 24-hour theoretical average.

For a defined operating period:

Average throughput = Processed mass ÷ Operating time

Where:

- Processed mass is expressed in MT.
- Operating time is expressed in hours.
- Average throughput is expressed in MT/h.

The calculation must use actual or explicitly defined operating time.
Calendar time, scheduled production time and actual running time
must not be treated as interchangeable.

Actual process operating time must be greater than zero.
If the operating duration is zero, unavailable or invalid,
the average operating throughput must be NOT_EVALUATED.

### 3.4 Feed Throughput and Finished-Oil Production

Crude-oil feed throughput and finished-oil production shall be
recorded as separate quantities.

Where both are available for the same reporting period:

Crude-oil feed throughput =
Total crude-oil feed mass processed during the period.

Finished-oil production =
Total finished refined-oil mass produced during the period.

The two quantities must use consistent reporting boundaries
and account for relevant intermediate inventories.

Finished-oil production must not be substituted for crude-oil
feed throughput when calculating feed capacity utilization.

### 3.5 Capacity Utilization

Capacity utilization may be calculated only after the reference
capacity basis has been confirmed.

For a confirmed feed-capacity basis:

Feed capacity utilization (%) =

(Actual crude-oil feed rate ÷ Rated crude-oil feed rate) × 100

For a confirmed finished-product-capacity basis:

Production capacity utilization (%) =

(Actual finished-oil production rate ÷ Rated finished-oil
production rate) × 100

The numerator and denominator must represent the same material
basis and compatible time periods.

Until the reference capacity basis is verified, these indicators
shall remain NOT_EVALUATED.

### 3.6 Capacity Verification Requirements

The reference capacity basis must be confirmed using appropriate
engineering evidence, such as:

- Approved process design documentation.
- Vendor technical specifications.
- Process design basis.
- Approved process flow diagrams.
- Equipment design and performance documentation.
- Contractual capacity guarantees, where available.

The verification must establish:

1. Whether the stated capacity refers to crude-oil feed or finished oil.
2. The feedstock or product basis.
3. The applicable refining route.
4. The defined operating period.
5. Whether the capacity is nominal, guaranteed or maximum.
6. Any stated design conditions or limitations.

### 3.7 Current Engineering Status

| Parameter | Current value or status |
|---|---|
| Reference capacity | 100 MT/day |
| Capacity basis | Pending confirmation |
| Theoretical 24-hour average | 4.167 MT/h |
| Actual operating throughput | Not yet established |
| Maximum instantaneous throughput | Not yet established |
| Capacity utilization | NOT_EVALUATED |
| Supporting capacity documentation | Pending verification |

## 4. Calculation Classification and Verification Status

### 4.1 Purpose

Every refinery calculation shall have a unique identifier and a
documented engineering classification.

The classification shall identify the calculation purpose,
applicable process section, refining route, input requirements,
engineering basis and verification status.

A calculation identifier shall not be used as an equipment tag
or process-variable identifier.

### 4.2 Calculation Categories

The following categories shall be used in the calculation register.

| Category | Description |
|---|---|
| THROUGHPUT | Feed, intermediate-stream and finished-product flow calculations |
| MATERIAL_BALANCE | Reconciliation of process inputs, outputs, by-products and inventory changes |
| RECOVERY | Finished-oil recovery and material recovery indicators |
| CHEMICAL_CONSUMPTION | Reagent consumption and dosing calculations |
| PROCESS_PERFORMANCE | Process-section efficiency and performance indicators |
| HEAT_TRANSFER | Heat duty, heat recovery and temperature-difference calculations |
| UTILITY_CONSUMPTION | Steam, cooling water, electricity and other utility consumption |
| VACUUM_PRESSURE | Vacuum pressure, absolute pressure and pressure-related indicators |
| RESIDENCE_TIME | Nominal process residence-time calculations |
| DATA_QUALITY | Input validation, calculation eligibility and result-quality checks |

### 4.3 Refining-Route Applicability

Each calculation shall identify its applicable refining route.

| Route classification | Application |
|---|---|
| COMMON | Applicable to common process sections or both refining routes |
| CHEMICAL | Specific to chemical refining operations |
| PHYSICAL | Specific to physical refining operations |
| CONDITIONAL | Applicable only when a particular equipment arrangement or process configuration is verified |

Calculations associated with common equipment must still identify
any route-dependent inputs or operating conditions.

### 4.4 Calculation Development Status

Calculation development status shall be recorded separately from
input-data verification and operational approval.

The following development statuses are proposed:

| Status | Description |
|---|---|
| PROPOSED | Calculation identified but its engineering basis has not been fully defined |
| DEFINED | Purpose, process boundary and preliminary mathematical relationship documented |
| INPUTS_IDENTIFIED | Required input variables, units and sources identified |
| VALIDATION_PENDING | Formula or calculation method requires engineering validation |
| TESTED | Calculation tested using documented test cases and expected results |
| ENGINEERING_REVIEWED | Calculation reviewed by an appropriately qualified engineer |
| APPROVED | Calculation approved for its explicitly stated engineering application |
| RETIRED | Calculation withdrawn or superseded |

A calculation may be mathematically defined or tested without being
approved for operational use.

### 4.5 Input Verification Status

The verification status of each calculation input shall be recorded
independently.

Possible statuses include:

- DOCUMENT_PENDING.
- DESIGN_REFERENCE.
- USER_REPORTED.
- FIELD_VERIFIED.
- LABORATORY_VERIFIED.
- INSTRUMENT_VERIFIED.
- ENGINEERING_APPROVED.

The applicable status shall reflect the evidence available for
the individual input.

Verification of one input does not establish verification of
the remaining inputs.

### 4.6 Calculation Eligibility

A calculation shall be evaluated for eligibility before its result
is produced or published.

At minimum, eligibility checks shall consider:

1. Availability of all mandatory inputs.
2. Validity of input values.
3. Compatible engineering units.
4. Consistent reporting periods.
5. Valid process and equipment context.
6. Required instrument or laboratory verification.
7. Availability of the approved calculation method.
8. Compliance with the defined process boundary.

Where mandatory conditions are not satisfied, the calculation
shall not produce an apparently valid engineering result.

The calculation result shall instead be identified as unavailable,
incomplete or not evaluated, with the reason recorded.

### 4.7 Calculation Approval Boundary

Approval shall be specific to the intended application.

Approval for monitoring or reporting does not automatically
authorize use for:

- Process control.
- Automatic chemical dosing.
- Equipment protection.
- Alarm or trip configuration.
- Safety instrumented functions.
- Plant operating procedures.

Any proposed extension into these applications shall require
separate engineering review and the appropriate management
of change and functional-safety processes.

### 4.8 Calculation Register Requirements

Each calculation-register entry shall include, where applicable:

| Field | Description |
|---|---|
| Calculation ID | Unique project calculation identifier |
| Calculation name | Short engineering description |
| Category | Calculation category |
| Process section | Applicable refinery section |
| Route applicability | COMMON, CHEMICAL, PHYSICAL or CONDITIONAL |
| Purpose | Engineering reason for the calculation |
| Formula | Mathematical relationship |
| Input variables | Required process variables |
| Input units | Engineering units of each input |
| Output variable | Calculated result |
| Output unit | Engineering unit of the result |
| Process boundary | Defined calculation boundary |
| Assumptions | Documented assumptions and limitations |
| Development status | Current calculation development status |
| Verification requirements | Required evidence and input verification |
| Approval status | Approval for the stated application |


## 5. Common Process Calculations

### 5.1 Purpose and Applicability

This section defines preliminary calculation methods applicable
to common refinery throughput, production accounting and
process-monitoring functions.

The calculations are intended to support engineering review,
operational reporting and future read-only monitoring.

Their use is conditional on verified input measurements,
consistent reporting periods, defined process boundaries and
approved calculation methods.

The calculations do not establish equipment capacity,
operating limits, alarm thresholds or control setpoints.

The following calculation groups are addressed:

1. Oil throughput and production rates.
2. Operating-time and throughput indicators.
3. Process material balance.
4. Oil recovery and accounting reconciliation.
5. Chemical and process-material consumption indicators.
6. Nominal continuous-process residence time.

Route-specific chemical and physical refining calculations
are addressed in subsequent sections.

### 5.2 Oil Throughput and Production Rate

**Calculation ID: CALC-COM-001**

Purpose:

Determine the quantity of oil processed or produced over
a defined reporting period.

For a total mass measurement:

Oil throughput (MT) = Oil mass (kg) / 1,000

For a mass-flow measurement expressed in kg/h, total
mass over a reporting period must be determined by
integrating the mass-flow values over the applicable
time interval. A single instantaneous flow reading
must not be treated as the total mass processed.

For a volumetric measurement:

Oil mass (kg) = Oil volume (m³) × Oil density (kg/m³)

Oil throughput (MT) = Oil mass (kg) / 1,000

Required inputs:

- Oil mass or validated oil-volume measurement.
- Density corresponding to the relevant oil stream,
  where volume is converted to mass.
- Measurement timestamp or reporting-period start and end.
- Identified process stream and measurement location.

Potential process-variable associations:

- PV-AC-008: Crude-oil feed flow.
- PV-CN-001: Conditioned-oil feed flow to neutralization.

These variables represent different process measurement
boundaries and must not be treated as interchangeable
without a verified process-flow and measurement basis.

Output:

- Oil throughput in MT for the defined reporting period.
- Where time-resolved flow data are available, oil mass
  flow in kg/h or MT/h.

Validation requirements:

- Confirm whether the source measures mass or volume.
- Confirm the measurement location and process boundary.
- Confirm density source, temperature basis and applicability
  when converting volume to mass.
- Prevent duplicate accounting of the same oil stream.
- Identify missing, stale or invalid measurements.

### 5.3 Average Operating Throughput

**Calculation ID: CALC-COM-002**

Purpose:

Determine the average oil throughput over a defined
period of actual process operation.

Formula:

Average operating throughput (MT/h) =
Oil mass processed during the reporting period (MT) /
Actual process operating time (h)

Required inputs:

- Validated oil mass processed.
- Actual process operating duration.
- Process section and reporting-period definition.
- Validated operating-state or event records.

The operating-time basis must distinguish:

- Calendar time.
- Scheduled production time.
- Actual process operating time.
- Equipment downtime and process interruptions.

These time bases must not be substituted for one another.

For a batch process, the reporting period must cover the
defined batch or group of batches.

For a continuous process, the calculation must use the
actual operating duration associated with the measured
throughput.

Output:

Average operating throughput in MT/h.

Validation requirements:

- Confirm the process operating-state definition.
- Exclude periods when the relevant process section was
  not operating, where actual operating throughput is intended.
- Retain downtime and interruption records separately.
- Do not interpret an average value as maximum instantaneous
  throughput or guaranteed equipment capacity.

### 5.4 Reference Capacity and Theoretical Hourly Rate

**Calculation ID: CALC-COM-003**

The project currently uses a preliminary refinery reference
capacity of 100 MT/day.

The capacity basis remains unconfirmed. It may represent:

- Crude-oil feed capacity; or
- Finished refined-oil production capacity.

These alternatives must remain separate until verified
against approved design documentation or vendor guarantees.

For a 24-hour theoretical operating period:

Theoretical average rate (MT/h) =
Reference capacity (MT/day) / 24 (h/day)

Using the current reference value:

100 / 24 = approximately 4.167 MT/h

This value is a theoretical 24-hour average derived from
the stated reference capacity.

It is not evidence of:

- Actual operating throughput.
- Maximum instantaneous flow.
- Guaranteed equipment performance.
- A confirmed crude-feed capacity.
- A confirmed finished-oil production capacity.
- Continuous operation over 24 hours.

The calculation must identify the capacity basis in its
metadata. Until the capacity basis is verified, capacity
utilization must remain NOT_EVALUATED.

### 5.5 Process Material Balance

**Calculation ID: CALC-COM-004**

Purpose:

Assess the reconciliation of material entering, leaving
and accumulating within a defined process boundary.

General mass-balance relationship:

Input mass + Initial inventory =
Output mass + Final inventory + Accounted losses

An equivalent form is:

Unaccounted balance =
Input mass - Output mass - Inventory increase
- Accounted losses

Where:

Inventory increase = Final inventory - Initial inventory

A positive unaccounted balance indicates that recorded inputs
exceed recorded outputs, inventory increase and accounted
losses. A negative value indicates the opposite reconciliation
difference. Neither sign independently identifies a physical
process loss or proves a measurement error.

The balance must use a clearly defined process boundary
and a common reporting period.

Potential material streams may include:

- Crude-oil feed.
- Refined or intermediate oil streams.
- Soapstock or other separated phases.
- Fatty-acid distillate or other recovered by-products,
  where applicable to the selected process route.
- Added process chemicals.
- Wash water or other process additions.
- Identified waste, discharge and process-loss streams.
- Changes in vessel and tank inventories.

The applicable streams depend on the process section
and refining route.

Required inputs:

- Validated mass measurements or defensible mass estimates.
- Defined process boundary.
- Reporting-period start and end.
- Opening and closing inventories where relevant.
- Identified additions, withdrawals, by-products and losses.
- Documented measurement uncertainty and reconciliation basis.

Important limitations:

- A process material balance must not combine unrelated
  process sections without accounting for intermediate
  transfers and inventory changes.
- Volume measurements must not be added directly to mass
  measurements without an appropriate density conversion.
- Unmeasured losses must not be assigned arbitrary values
  merely to force balance closure.
- Missing streams must be identified as incomplete inputs.
- A calculated difference is not automatically a physical
  process loss.
- Uncertainty in instruments, sampling and inventory
  measurements must be considered during engineering review.

Output:

- Input mass.
- Output mass.
- Inventory change.
- Accounted losses.
- Unaccounted balance, where sufficient data exist.

Calculation status:

NOT_EVALUATED when required boundary or input data are
unavailable.

INCOMPLETE when one or more required streams or inventory
values are missing.

A numerical balance must not be represented as validated
until its inputs and accounting boundary have been reviewed.

### 5.6 Oil Recovery

**Calculation ID: CALC-COM-005**

Purpose:

Determine the mass-based recovery of finished oil from
crude-oil feed over a defined reporting period.

Formula:

Oil recovery (%) =
(Finished-oil mass / Crude-oil feed mass) × 100

Required inputs:

- Crude-oil feed mass.
- Finished-oil mass.
- Consistent reporting-period boundaries.
- Opening and closing inventories where they affect
  the accounting boundary.
- Defined product and feed measurement points.

The calculation must use mass values rather than comparing
unconverted feed and product volumes.

The same reporting period and a consistent accounting
basis must be maintained.

Where the process has significant intermediate inventories,
transfers or production delays, the accounting method must
consider the relationship between feed processed and
finished product produced during the reporting period.

Output:

Finished-oil recovery in percent.

Important limitations:

- Recovery is not identical to process yield at every
  intermediate process stage.
- A reporting-period ratio may be distorted by inventory
  changes or time delays between feed processing and
  finished-product measurement.
- A recovery value above 100 percent must trigger
  accounting and data-quality review rather than automatic
  correction or clipping.
- No target recovery percentage is established here.

### 5.7 Specific Chemical and Process-Material Consumption

**Calculation ID: CALC-COM-006**

Purpose:

Express the consumption of a process material relative
to a defined quantity of oil processed.

General formula:

Specific consumption (kg/MT) =
Material consumed (kg) / Oil processed (MT)

Potential applications include:

- Phosphoric acid consumption.
- Sodium hydroxide consumption.
- Bleaching-earth consumption.
- Other approved process-material consumption indicators.

The actual material and applicable process route must
be identified for each calculation instance.

The oil-mass denominator must represent oil processed
within the same defined process boundary and reporting
period as the material-consumption numerator.

The material and oil quantities must correspond to the
same applicable process route and calculation instance.
For example, material consumed in a specific process
section must not automatically be divided by whole-
refinery throughput unless that wider boundary is
explicitly justified and documented.

Where the required oil-throughput quantity is unavailable,
invalid or zero, specific consumption must not be
calculated. The result must retain an appropriate
unavailable or invalid calculation status.

Required inputs:

- Material consumed during the reporting period.
- Corresponding oil mass processed.
- Defined process boundary and reporting period.
- Validated measurement or inventory-reconciliation basis.
- Material concentration or composition, where required
  to distinguish solution mass from active chemical mass.

Important distinctions:

- Dosing rate is not the same as total material consumption.
- A pump operating signal alone does not establish
  actual chemical consumption.
- A dosing-rate measurement may require time integration
  to determine total consumption.
- Inventory reconciliation must account for opening
  inventory, deliveries, closing inventory and other
  documented transfers.
- Solution mass and active chemical mass must not be
  treated as equivalent unless concentration is included
  in the calculation basis.

For a direct mass-flow measurement:

Material consumed (kg) =
Time integral of material mass flow (kg/h)
over the reporting period, expressed in hours.

For a volumetric dosing measurement:

Material mass (kg) =
Measured material volume (m³) × Applicable density (kg/m³)

The applicable concentration basis must be stated when
active chemical consumption is calculated.

Where the measured material is a chemical solution and
consumption is required on an active-chemical basis:

Active chemical mass =
Solution mass × Active chemical mass fraction

This relationship may be used only when the concentration
is verified and explicitly reported as a compatible mass
fraction. Other concentration bases require an appropriate
validated conversion.

Output:

Specific material consumption in kg/MT of oil processed.

No chemical consumption target, dosing factor or
operating setpoint is established by this calculation.

### 5.8 Nominal Continuous-Process Residence Time

**Calculation ID: CALC-COM-007**

Purpose:

Estimate nominal residence time in a continuous process
section using its effective working volume and corresponding
volumetric oil-flow rate.

Formula:

Nominal residence time (h) =
Effective working volume (m³) /
Volumetric oil flow rate (m³/h)

Where the flow is expressed in m³/min:

Nominal residence time (min) =
Effective working volume (m³) /
Volumetric oil flow rate (m³/min)

Potential process-variable associations:

- PV-AC-009: Nominal conditioning residence time.
- PV-CN-017: Nominal neutralization residence time.

These are separate process-section calculations.
They must retain their individual process boundaries,
effective working volumes and corresponding flow inputs.

Required inputs:

- Verified effective working volume.
- Corresponding volumetric oil-flow rate.
- Confirmed process-section boundary.
- Compatible measurement and operating basis.
- Validated timestamps and data-quality status where
  time-resolved values are used.

Important limitations:

- Effective working volume is not necessarily the vessel's
  total geometric volume.
- The calculation is not applicable to a batch duration
  measurement.
- Effective working volume must be greater than zero.
- The corresponding volumetric flow rate must be valid
  and greater than zero for this calculation.
- Zero or negative flow must result in NOT_EVALUATED;
  division must not be attempted.
- Missing, unavailable, invalid or unverified required
  inputs must result in INCOMPLETE.
- The calculation does not establish actual residence-time
  distribution.
- It does not prove that every portion of oil receives
  the same residence time.
- Flow variation, mixing, bypassing, dead zones and
  equipment geometry may affect actual process behaviour.
- A mass-flow measurement requires a suitable density
  conversion before it can be used as volumetric flow.

Output:

Nominal residence time in hours or minutes.

Calculation status:

NOT_EVALUATED if the process section is not operating
or the corresponding volumetric flow rate is zero
or negative.

INCOMPLETE if required inputs are missing, unavailable,
invalid, incompatible or insufficiently verified.

The result remains an engineering estimate until the
volume, flow measurement and process configuration
are verified.

### 5.9 Common Calculation Validation Rules

All calculations in this section must follow these rules:

1. Each calculation must have a unique calculation ID.
2. Each input must retain its process-variable ID or
   documented external source identifier.
3. Each result must retain its calculation timestamp
   and reporting-period definition.
4. Units must be compatible before arithmetic is performed.
5. Mass and volume must remain distinct unless a validated
   density conversion is applied.
6. Missing or invalid inputs must not be replaced with zero.
7. Laboratory results must retain their sample timestamps
   and analytical reporting basis.
8. Calculated results must not be classified as direct
   measurements.
9. Unverified inputs must be identified in the result
   evidence and verification metadata.
10. A mathematically valid result must not automatically
    be treated as an engineering-approved result.
11. No calculation in this section authorizes process
    control, equipment protection, alarm or trip functions.
12. All calculation methods require engineering review
    before approval for operational reporting.

13. Any calculation requiring division must verify that
    its denominator is valid, compatible with the calculation
    basis and greater than zero where the calculation requires
    a positive quantity. A zero denominator must never be used.
    Negative, unavailable or invalid denominators must be
    assessed against the physical meaning of the calculation.
    Invalid conditions must not produce infinite, undefined
    or misleading numerical results. The calculation status
    must identify why the result cannot be evaluated.

## 6. Chemical Refining Calculations

### 6.1 Purpose and Applicability

This section establishes the engineering basis for
chemical-refining calculations associated with acid
conditioning, caustic neutralization and subsequent
separation and treatment stages where applicable.

The calculations are intended to support engineering
assessment, material-consumption accounting and future
read-only process monitoring.

The actual process configuration, equipment arrangement,
measurement locations and operating basis remain subject
to documentary and field verification.

The calculations do not establish chemical dosing
setpoints, operating limits, equipment-control actions
or process-safety functions.

### 6.2 Chemical-Refining Process Boundary

The preliminary calculation boundary may include:

1. Crude-oil feed to the chemical-refining route.
2. Acid conditioning and phosphoric-acid addition.
3. Caustic solution preparation and dosing.
4. Neutralization and mixing.
5. Soapstock separation.
6. Water washing and secondary separation, where installed.
7. Vacuum drying or other final moisture-removal stages,
   where installed.

The actual stages and their sequence must be confirmed
against the approved process-flow diagrams, equipment
documentation and verified plant configuration.

Washing, secondary separation and drying arrangements
must not be assumed to exist in every configuration.

### 6.3 Required Input Categories

Potential inputs for chemical-refining calculations include:

- Crude-oil feed mass or validated mass-flow data.
- Crude-oil feed flow and reporting-period definition.
- Laboratory-measured feed free fatty acid (FFA).
- Phosphoric-acid solution quantity and concentration.
- Caustic-solution quantity and concentration.
- Laboratory-measured residual acidity, where applicable.
- Neutralization process temperature and operating records.
- Soapstock quantity and its measurement basis.
- Washing-water quantity, where applicable.
- Laboratory results for residual soap and final moisture,
  where applicable.
- Opening and closing inventories for relevant materials.

Each input must retain its process-variable identifier,
source classification, unit, timestamp and verification
status where applicable.

Laboratory results must retain their sampling and
analytical reporting basis.

### 6.4 Chemical Dosing Calculation Limitations

Chemical consumption and chemical requirement are
different engineering quantities.

Recorded chemical consumption may be calculated from
validated mass-flow integration, measured quantity or
documented inventory reconciliation.

A theoretical chemical requirement must not be treated
as actual consumption or an approved dosing instruction.

A caustic requirement calculation is not established
in this section. Its development requires an approved
engineering and chemical basis, including the relevant
feed-oil FFA measurement basis, NaOH solution
concentration, oil feed quantity, neutralization
requirements and an approved excess-alkali basis.

No excess-alkali factor, dosing ratio, chemical
consumption target or operating setpoint is established
by this document.

### 6.5 Calculation Development and Approval

Chemical-refining calculations will be defined individually
after their process boundaries, input variables, units,
measurement sources and engineering assumptions have
been reviewed.

The common specific-consumption method in Section 5.7
may be applied to validated chemical and process-material
consumption data without creating a duplicate calculation
method.

Route-specific calculations must identify whether they
represent:

- Measured chemical consumption.
- Calculated active-chemical consumption.
- Theoretical chemical requirement.
- Material or inventory reconciliation.
- Laboratory-measured process-quality indicators.

These categories must not be treated as interchangeable.

All proposed calculations remain subject to engineering
review and approval before operational reporting.

### 6.6 Phosphoric-Acid Consumption and Accounting

Phosphoric-acid addition during acid conditioning may be
assessed using the applicable process-variable records,
including PV-AC-004.

The measurement method must be confirmed before the
dosing-rate classification is accepted. A direct acid-flow
measurement may be classified as MEASURED. A dosing rate
inferred from pump calibration, stroke frequency or other
validated inputs must be classified as CALCULATED.

Total phosphoric-acid solution consumption must be
established from validated quantity measurements,
time-integrated flow measurements or documented inventory
reconciliation, as applicable.

Where the active phosphoric-acid quantity is required,
the solution quantity and verified concentration must
be considered together. The concentration basis must be
confirmed before conversion to active chemical mass.

The following quantities must remain distinct:

- Phosphoric-acid solution consumption.
- Active phosphoric-acid mass.
- Instantaneous or period-average dosing rate.
- Theoretical chemical requirement, where separately
  established through an approved engineering method.

The common specific-consumption method in Section 5.7
(CALC-COM-006) may be applied to validated acid-consumption
and corresponding oil-throughput data.

PV-AC-005 may support acid inventory monitoring only after
the actual storage arrangement, measurement method and
inventory basis have been verified.

Acid consumption must not be inferred solely from a pump
command, equipment status or unvalidated dosing-system
signal. No acid dosage target, concentration target or
operating setpoint is established by this section.

### 6.7 Caustic Consumption and Accounting

Caustic consumption during chemical neutralization may be
assessed using the applicable process variables, including
PV-CN-004 and PV-CN-005.

PV-CN-005 represents the NaOH dosing rate. Its final
classification must reflect the verified measurement
method. Direct caustic-flow measurement may be classified
as MEASURED. A rate inferred from pump calibration, stroke
frequency or other validated inputs must be classified
as CALCULATED.

Actual NaOH solution consumption must be established from
validated quantity measurements, time-integrated dosing
records or documented inventory reconciliation, as
applicable.

Where active NaOH consumption is required, the solution
quantity and verified NaOH concentration must be used
together. PV-CN-004 identifies the solution concentration
input. Its analytical method, concentration unit and
concentration basis must be confirmed before conversion
to active NaOH mass.

The following quantities must remain distinct:

- NaOH solution consumption.
- Active NaOH mass.
- NaOH dosing rate.
- Theoretical NaOH requirement.
- Approved operating dosing instruction, if separately
  established by the responsible engineering authority.

The common specific-consumption method in Section 5.7
(CALC-COM-006) may be applied to validated caustic
consumption and corresponding oil-throughput data.

The theoretical caustic requirement remains outside the
established calculation basis of this document. The
limitations in Section 6.4 continue to apply. No theoretical
NaOH requirement, excess-alkali factor, dosing ratio,
consumption target or operating setpoint may be inferred
from the monitoring variables alone.

### 6.8 Soapstock and Chemical-Refining Material Accounting

Soapstock quantity may be assessed using PV-CN-010,
subject to confirmation of the installed measurement
or accounting method.

The reported quantity must identify its measurement
basis, such as mass, volume or a validated inventory
calculation. A volumetric quantity must not be treated
as a mass quantity without an applicable, verified
density basis.

Where soapstock quantity is calculated from inventory
or production records, the accounting boundary, reporting
period, opening and closing inventories, receipts,
transfers and withdrawals must be identified.

The common process-material balance in Section 5.5
(CALC-COM-004) may be applied to a defined chemical-
refining process boundary. Relevant input and output
streams, intermediate transfers, inventory changes and
accounted losses must be included where applicable.

Soapstock mass is not equivalent to oil loss. Soapstock
may contain multiple constituents, and its composition
must not be assumed from its total measured quantity.
Any assessment of oil retained in soapstock requires
appropriate laboratory results or another validated
composition basis.

The following quantities must therefore be reported
separately where the required data are available:

- Total soapstock quantity.
- Soapstock mass, where a validated mass basis exists.
- Relevant laboratory composition or oil-content results.
- Calculated material-balance difference.
- Any separately established oil-loss estimate.

A material-balance difference must not automatically
be classified as process loss or attributed entirely
to soapstock. Missing streams, inventory changes,
measurement uncertainty and boundary limitations must
be disclosed.

Where chemical-stage oil recovery is assessed, the common
oil-recovery method in Section 5.6 (CALC-COM-005) may be
applied only after the feed and product boundaries,
reporting period and relevant inventory changes have
been defined. A chemical-stage recovery result must not
be presented as overall refinery recovery unless the
calculation boundary supports that interpretation.

### 6.9 Chemical-Refining Residence-Time Calculations

Nominal continuous-process residence time may be assessed
for acid conditioning and neutralization using the common
method in Section 5.8 (CALC-COM-007).

The applicable process variables include:

- PV-AC-009 for nominal acid-conditioning residence time.
- PV-CN-017 for nominal neutralization residence time.

Each calculation must use the effective working volume
and corresponding volumetric oil-flow rate for its own
process section. The volume, flow measurement location,
operating condition and compatible engineering units
must be verified independently for each calculation.

The effective working volume must not be replaced by
total geometric vessel volume without an approved
engineering basis. Where the available flow measurement
is mass-based, an appropriate verified density basis
is required before conversion to volumetric flow.

These results represent nominal calculated residence
time only. They do not establish the actual residence-time
distribution, effective treatment time, mixing quality
or process performance.

Batch conditioning duration, including PV-AC-006, is
a separate event-derived quantity and must not be
calculated using the continuous-process residence-time
method.

Event-derived neutralization retention duration, where
applicable, is represented separately by PV-CN-008 and
must be based on validated process-event start and completion
timestamps. It is distinct from the nominal calculated
neutralization residence time represented by PV-CN-017.
The two indicators must not be treated as interchangeable
or combined without a separately documented engineering
basis. The applicable process configuration and event
measurement basis must first be verified.

The calculated residence-time results remain engineering
estimates until the relevant equipment configuration,
effective working volumes and flow measurement bases
have been verified.

No residence-time target, minimum retention requirement
or operating setpoint is established by this section.

## 7. Bleaching Process Calculations

### 7.1 Purpose and Applicability

This section establishes the preliminary engineering basis
for calculations associated with bleaching-material
preparation, dosing, oil treatment, filtration feed
accounting and bleaching-stage performance monitoring.

The section covers bleaching-earth consumption, bleacher
inventory, nominal residence time, material accounting
and relevant process indicators.

The actual bleaching arrangement, equipment configuration,
process sequence and installed measurement points remain
subject to documentary and field verification.

These calculations are intended for engineering review,
production accounting and future read-only monitoring.

They do not establish bleaching-earth dosage targets,
operating limits, equipment-control instructions or
process-safety functions.

### 7.2 Preliminary Bleaching Process Boundary

The preliminary calculation boundary may include:

1. Conditioned oil received from the preceding refining
   stage.
2. Bleaching-earth storage and handling.
3. Bleaching-earth weighing, preparation and dosing.
4. Other bleaching-material addition, where applicable.
5. Bleacher vessel or vessels.
6. Oil heating, agitation and vacuum operation,
   where installed.
7. Bleached-oil discharge from the bleacher.
8. Transfer interface between the bleacher and filtration
   system.
9. Downstream filtration system, treated as a separate
   process boundary unless a combined balance is explicitly
   defined.

The following equipment and arrangements may require
verification:

- Bleaching-earth storage hopper or silo.
- Weighing or batch measurement arrangement.
- Screw feeder or other dosing equipment.
- Bleacher vessel, agitator and heating arrangement.
- Vacuum equipment and associated instruments.
- Oil transfer pumps and pipelines.
- Bleacher outlet and filtration-feed measurement points.

The number, capacity, design and arrangement of these
items must not be assumed from this preliminary document.

### 7.3 Required Input Categories

Potential inputs include:

- Oil mass or validated oil mass-flow data entering
  the bleaching stage.
- Oil inventory at the beginning and end of the
  reporting period, where applicable.
- Bleaching-earth mass added.
- Bleaching-earth inventory, where inventory
  reconciliation is used.
- Other bleaching-material quantities, where applicable.
- Bleaching-material composition or active fraction,
  where relevant and supported by evidence.
- Bleacher operating status and operating duration.
- Bleacher working volume and oil flow, where residence
  time is evaluated.
- Oil temperature and relevant heating records.
- Bleacher pressure or vacuum measurements, where installed.
- Bleacher agitation operating records, where available.
- Bleached-oil discharge mass or flow.
- Filtration-feed mass or flow.
- Relevant laboratory results for bleached-oil quality.

Each input must retain its process-variable identifier,
measurement source, engineering unit, timestamp and
verification status.

Laboratory results must retain their sampling time,
analytical method and reporting basis.

### 7.4 Bleaching-Material Consumption

**Calculation ID: CALC-BLE-001**

Purpose:

Determine the quantity of bleaching earth consumed
relative to the quantity of oil processed through
the defined bleaching-stage boundary.

Formula:

Specific bleaching-earth consumption (kg/MT oil) =

Bleaching-earth mass consumed (kg) /
Oil mass processed through the bleaching stage (MT)

The numerator and denominator must cover the same
reporting period and compatible process boundary.

Where bleaching-earth usage is estimated from storage
inventory records, the initial calculation shall be:

Net storage inventory depletion (kg) =

Opening inventory (kg)
+ Receipts and transfers into storage (kg)
- Closing inventory (kg)
- Transfers out of storage (kg)

This result represents net inventory depletion. It does
not automatically represent material issued to the
bleaching process or actual process consumption.

The reconciliation must separately identify:

- Material issued to the bleaching area.
- Material returned to storage.
- Transfers between storage locations.
- Non-process issues and documented stock adjustments.
- Unused material remaining in intermediate hoppers
  or dosing equipment, where measurable.

Actual process consumption requires a defined measurement
or reconciliation boundary that accounts for material
delivered to the process and relevant returns or unused
material.

Inventory-derived values are accounting estimates and
must not automatically be classified as direct
measurements of material fed into the bleacher.

Required inputs:

- Bleaching-earth mass added or reconciled consumption.
- Oil mass processed through the bleaching stage.
- Reporting-period start and end.
- Relevant opening and closing bleaching-earth inventories,
  where inventory reconciliation is used.

Validation requirements:

- The oil mass denominator must be valid and positive.
- A valid zero oil throughput shall result in
  NOT_EVALUATED.
- Missing, invalid or unverified mandatory inputs
  shall result in INCOMPLETE or the appropriate
  unavailable status.
- Confirm that earth quantity and oil throughput
  represent the same period and process boundary.
- Identify manual additions, transfers and inventory
  adjustments separately.
- Do not infer an approved dosage target from historical
  consumption.

### 7.5 Other Bleaching-Material Consumption

**Calculation ID: CALC-BLE-002**

Purpose:

Account separately for each additional material used
in the bleaching stage, where its addition is confirmed.
Each material shall retain its own identity, measurement
basis, consumption result and reporting period.

Potential materials may include silica, citric acid or
other approved process aids, depending on the actual
process configuration.

The calculation method shall follow the material
consumption approach defined in Section 5.7.

Where a material is supplied as a solution or mixture,
the calculation must distinguish:

- Total solution or mixture mass.
- Active chemical mass, where composition is verified.
- Oil mass processed through the applicable boundary.

Silica, bleaching earth and other solid materials
must not automatically be classified as chemical
injector streams. Their actual storage, feeding and
dosing arrangements must be documented separately.

### 7.6 Bleacher Nominal Residence Time

**Calculation ID: CALC-BLE-003**

Purpose:

Estimate nominal oil residence time in a continuously
operated bleaching vessel where the relevant working
volume and oil flow are available and verified.

Formula:

Nominal residence time (h) =

Effective oil working volume (m³) /
Corresponding volumetric oil flow (m³/h)

The effective working volume must represent the
applicable oil-holding volume, not automatically the
total geometric vessel volume.

Where oil flow is measured by mass, conversion to
volumetric flow requires an applicable verified
oil-density value.

Validation requirements:

- Effective working volume must be valid and positive.
- A valid zero flow during a confirmed stopped process
  shall result in NOT_EVALUATED.
- If zero oil flow is recorded while the bleacher is
  indicated as running, flag a data-quality inconsistency
  for review. Do not treat the observation as an ordinary
  stopped-process condition until the flow measurement,
  equipment status and operating context have been checked.
- Negative flow shall result in INCOMPLETE unless
  a validated reverse-flow calculation basis exists.
- Missing or invalid inputs shall not produce a
  numerical residence-time result.
- The calculation represents nominal residence time,
  not actual residence-time distribution.
- Batch operation requires a separately defined
  cycle-time and holding-period method.

### 7.7 Bleaching-Stage Material Balance

**Calculation ID: CALC-BLE-004**

Purpose:

Reconcile oil and bleaching-material quantities
within a defined bleaching-stage boundary.

Potential balance inputs include:

- Oil entering the bleaching stage.
- Bleaching earth and other materials added.
- Bleached-oil discharge from the bleacher, including
  the transfer to filtration where this is the same
  physical stream.
- Oil retained in the vessel and associated equipment.
- Documented spills, drains, waste and other losses.
- Relevant opening and closing inventories.

For a bleacher-only boundary, the bleacher discharge
is the output at the filtration interface. It must not
be counted again as a separate filtration-transfer
output. A combined bleacher-and-filtration balance must
instead define its external input and output streams
and account for the internal transfer consistently.

The calculation boundary must distinguish the bleacher
itself from the downstream filtration system unless
both are deliberately included in a combined balance.

Bleaching-earth addition must be recorded separately
from oil mass.

A total mass difference must not automatically be
interpreted as oil loss because the material streams
may contain oil, solids, moisture and other components.

### 7.8 Bleaching-Stage Process Indicators

Potential monitoring indicators include:

- Bleacher oil temperature.
- Bleacher operating pressure or vacuum.
- Bleacher agitation status.
- Oil throughput.
- Bleaching-earth consumption.
- Nominal residence time.
- Bleacher operating duration.
- Bleached-oil laboratory quality results.

These indicators require confirmed measurement locations,
valid instruments, documented units and an approved
engineering interpretation.

No bleaching temperature, vacuum level, residence-time
target, earth dosage or product-quality threshold is
established by this section.

### 7.9 Bleaching Calculation Validation Requirements

Before any bleaching calculation is approved:

1. Confirm the actual bleaching process boundary.
2. Verify the installed bleacher configuration.
3. Confirm the bleaching-earth feeding and weighing method.
4. Verify oil throughput measurement and reporting period.
5. Confirm opening and closing inventory requirements.
6. Distinguish material additions from actual consumption.
7. Confirm the working volume used for residence-time
   calculations.
8. Verify oil density where mass-to-volume conversion
   is required.
9. Preserve laboratory sampling and analytical basis.
10. Identify missing, invalid and unverified inputs.
11. Confirm that material balances account for relevant
    streams and inventory changes.
12. Obtain engineering review before operational reporting.

All calculations remain read-only and subject to the
approval requirements in Section 4.7.
## 8. Filtration Process Calculations

### 8.1 Purpose and Applicability

This section establishes the preliminary engineering basis
for monitoring and calculating filtration performance
following the bleaching stage.

It covers pressure leaf filtration, filter-leaf
configuration, filtration throughput, differential
pressure, filtration cycles, spent filter cake,
retained oil accounting and polishing filtration,
where installed.

The actual filter types, number of vessels, filter-leaf
arrangement, filtration area, operating sequence and
instrumentation remain subject to documentary and
field verification.

The calculations are intended for engineering review,
production accounting and future read-only monitoring.

They do not establish filter design ratings, operating
pressure limits, filter replacement criteria, cleaning
instructions or equipment-control actions.

### 8.2 Preliminary Filtration Process Boundary

The preliminary filtration boundary may include:

1. Bleacher oil discharge.
2. Transfer of oil and suspended bleaching material
   to the primary filtration system.
3. Pressure leaf filter vessel or vessels.
4. Filter leaves and associated filtration surfaces.
5. Filtration of oil from suspended solids.
6. Collection and discharge of spent filter cake.
7. Filtered-oil collection and transfer.
8. Polishing or safety filtration, where installed.
9. Transfer of filtered bleached oil to the BOT.

The following equipment and arrangements may require
verification:

- Pressure leaf filter vessels.
- Filter-leaf type, quantity and arrangement.
- Effective filtration area.
- Filter inlet and outlet pressure instruments.
- Filtration-feed and filtrate flow measurement.
- Filter cake discharge arrangements.
- Filter venting, draining and cleaning arrangements.
- Polishing or safety filters, where installed.
- Associated pumps, valves and transfer pipelines.

The number, capacity, design pressure, filtration area
and arrangement of these items must not be assumed.

Primary filtration and polishing filtration must be
identified as separate process stages where both exist.

### 8.3 Required Input Categories

Potential inputs include:

- Oil mass or validated oil flow entering filtration.
- Oil mass or validated flow leaving the primary filter.
- Oil mass or flow leaving a polishing filter, where installed.
- Filter inlet pressure.
- Filter outlet pressure, where measured.
- Pressure measurement reference and instrument units.
- Filter operating status.
- Filter start and end times.
- Filtration cycle identification.
- Filter-leaf quantity and configuration.
- Verified effective filtration area.
- Wet filter-cake mass.
- Filter-cake moisture and composition, where measured.
- Retained oil in filter cake, where analytically established.
- Filter drains, vents, samples and other documented streams.
- Relevant opening and closing inventories.
- Relevant laboratory results for filtered-oil quality.

Each input must retain its process-variable identifier,
measurement location, measurement source, unit, timestamp
and verification status.

For filtration-feed and filtrate measurements, identify
whether the measured quantity represents the oil phase
alone or a combined stream containing oil, bleaching earth,
suspended solids or other materials.

A total stream mass or volumetric flow measurement must
not automatically be classified as oil mass or oil
volumetric flow. Any conversion to an oil-phase quantity
requires a validated measurement, separation or analytical
basis appropriate to the stream and reporting period.

Pressure measurements must retain their reference basis,
such as gauge or absolute pressure.

### 8.4 Filter Differential Pressure

**Calculation ID: CALC-FIL-001**

Purpose:

Determine the pressure difference across a filter
under a defined operating condition.

Formula:

Filter differential pressure (ΔP) =

Filter inlet pressure - Filter outlet pressure

The inlet and outlet pressures must use compatible
units and the same pressure reference basis.

For example, gauge pressure must be compared with
gauge pressure, or absolute pressure with absolute
pressure.

Where the outlet pressure is not measured, a valid
differential-pressure calculation cannot be produced
from an assumed or undocumented outlet pressure.

Validation requirements:

- Confirm inlet and outlet measurement locations.
- Confirm pressure units and reference basis.
- Confirm that measurements are time-aligned.
- Identify filter operating status and flow condition.
- Record whether the filter is operating, isolated,
  draining, cleaning or undergoing another activity.
- Do not compare pressure differences without
  considering changes in flow, oil temperature,
  viscosity and filtration conditions.
- Missing or invalid pressure inputs shall not
  produce a numerical differential pressure.

Differential pressure alone does not establish filter
blockage, filter-leaf damage, cake exhaustion or
a requirement for cleaning.

### 8.5 Filtration Rate

**Calculation ID: CALC-FIL-002**

Purpose:

Determine the rate at which oil passes through
a defined filtration stage.

The flow measurement must represent the oil phase
if the result is reported as an oil filtration rate.
Where the measured feed contains oil and suspended
bleaching material, combined-stream flow must not
automatically be treated as oil volumetric flow.

A combined-stream measurement may be used only where
the calculation is explicitly identified as a total
slurry or stream rate, or where a validated method
establishes the corresponding oil-phase flow.

Where volumetric flow and effective filtration area
are available:

Area-based filtration rate (m³/m²/h) =

Volumetric oil flow (m³/h) /
Effective filtration area (m²)

Where mass flow and effective filtration area
are available:

Mass-based filtration rate (kg/m²/h) =

Oil mass flow (kg/h) /
Effective filtration area (m²)

The effective filtration area must be supported by
equipment documentation or verified engineering
records.

The calculation must identify whether the area
represents one filter vessel, one active filter,
or the total active filtration system.

Where multiple filters operate in parallel, the
measured flow and effective filtration area must
represent the same active filtration boundary.

Total system flow must not be divided by the area
of only one filter unless that filter carries the
entire measured flow.

The number of filter leaves must not be substituted
for filtration area without verified dimensions
and the applicable effective-area basis.

The volumetric area-based rate has dimensions
equivalent to length per unit time (m/h).
The original volumetric expression may be retained
for clarity of the engineering calculation.

Validation requirements:

- Effective filtration area must be valid and positive.
- Flow must be valid and expressed on a compatible
  time basis.
- A valid zero flow during a stopped or isolated
  filter condition shall result in NOT_EVALUATED.
- Negative flow shall result in INCOMPLETE unless
  a validated reverse-flow calculation basis exists.
- Where mass flow is converted to volumetric flow,
  applicable oil density must be verified.
- Record filter operating configuration and active
  filtration area.
- Do not treat a calculated filtration rate as
  a vendor-rated filter capacity.

### 8.6 Filter Throughput per Cycle

**Calculation ID: CALC-FIL-003**

Purpose:

Determine the total quantity of oil processed
during a defined filtration cycle.

Formula:

Filter throughput per cycle (MT) =

Integrated oil mass entering the defined filter
boundary during the cycle (kg) / 1,000

The integrated quantity must represent oil mass,
not automatically the total mass of an oil-and-solids
filtration-feed stream.

Where the available measurement represents a combined
stream, an appropriate validated composition or
separation basis is required to establish oil mass.
If that basis is unavailable, oil throughput per cycle
must remain INCOMPLETE or unavailable rather than
being reported from the uncorrected combined-stream
quantity.

Where only oil-phase volume is measured, conversion
to mass requires an applicable verified oil-density
value.

Each cycle must have a unique identifier or traceable
start and end timestamps.

Validation requirements:

- Confirm filter identity and cycle boundaries.
- Integrate flow over the complete applicable cycle.
- Distinguish primary filtration from polishing filtration.
- Account for filter changeover and parallel operation,
  where applicable.
- Identify bypass, recirculation, drains and other
  streams that affect the selected boundary.
- Do not count recirculated oil repeatedly as new
  oil entering the filtration boundary.
- Distinguish gross circulation flow from net oil
  throughput across the defined boundary.
- Do not treat a partial cycle as a complete cycle.
- Missing cycle timestamps or flow data shall result
  in an incomplete or unavailable result.

Throughput per cycle is a calculated process quantity
derived from measured or validated oil-phase inputs.
It does not independently establish filter capacity
or an approved filter loading limit.

### 8.7 Filter Cake and Retained-Oil Accounting

**Calculation ID: CALC-FIL-004**

Purpose:

Account for spent filter cake and estimate retained
oil only where the required measurements and
analytical basis are available.

Potential inputs include:

- Wet spent filter-cake mass.
- Filter-cake moisture.
- Filter-cake oil content.
- Relevant solids and other material composition.
- Cake discharge period and filter-cycle identity.
- Relevant sampling and laboratory records.

Wet filter-cake mass must not automatically be
classified as oil loss.

The cake may contain spent bleaching earth,
other suspended solids, moisture and retained oil.

Any retained-oil calculation must use a validated
analytical method and a clearly defined mass basis.

Where oil content is reported as a mass fraction:

Retained oil in cake (kg) =

Wet filter-cake mass (kg) ×
Verified oil mass fraction in wet cake

The analytical result must explicitly establish
whether the oil fraction is reported on a wet-cake
or dry-solids basis.

For a verified wet-basis oil mass fraction:

Retained oil (kg) =
Wet filter-cake mass (kg) × Wet-basis oil mass fraction

Where oil content is reported on a dry-solids basis,
a validated moisture measurement may be used to
establish dry cake mass:

Dry cake mass (kg) =
Wet filter-cake mass (kg) ×
(1 - Wet-basis moisture mass fraction)

Retained oil (kg) =
Dry cake mass (kg) × Dry-basis oil mass fraction

These conversions are valid only when the moisture
and oil analytical results have compatible sampling,
composition and reporting bases.

A dry-basis analytical result must not be applied
directly to wet-cake mass without an appropriate,
validated moisture conversion.

Validation requirements:

- Confirm the filter-cake sampling method.
- Confirm sample representativeness and sampling time.
- Verify whether analytical oil content is wet-basis
  or dry-basis.
- Confirm the filter-cycle and cake-discharge boundary.
- Distinguish measured cake mass from calculated
  retained-oil quantity.
- Do not classify unmeasured cake oil as zero.
- Do not infer total oil loss from wet cake mass alone.

### 8.8 Filtration-Stage Oil Recovery

**Calculation ID: CALC-FIL-005**

Purpose:

Determine the apparent proportion of oil entering
a defined filtration boundary that is measured as
filtered oil leaving that boundary.

Preliminary formula:

Apparent filtration oil recovery (%) =

Filtered-oil mass leaving the defined boundary /
Oil mass entering the same boundary × 100

The numerator and denominator must represent oil mass,
not uncorrected total masses of combined streams
containing oil and suspended solids.

Where either measurement represents a combined stream,
a validated method must establish the oil-phase mass
before the apparent oil-recovery calculation is made.
If the oil-phase mass cannot be established, the
calculation must remain INCOMPLETE or unavailable.

The calculation must use compatible reporting periods,
consistent mass units and the same process boundary.

Relevant inventory changes, retained oil, drains,
samples, bypass streams and other documented outputs
must be considered when interpreting the result.

A recovery value greater than 100% must trigger
an accounting and data-quality review. It must not
automatically be clipped to 100%.

The simple output-to-input ratio is an apparent
filtration recovery indicator. It is not, by itself,
a complete oil recovery or material balance.

A complete filtration-stage oil balance must account
for relevant oil retained in filter cake, equipment
hold-up changes, drains, samples, bypass streams,
other outputs and inventory changes.

Any inventory-corrected recovery calculation must
have its own explicitly defined accounting boundary
and validated input data.

The oil-mass denominator must be valid and positive.
A valid zero oil feed shall result in NOT_EVALUATED.
Missing or invalid mandatory inputs shall result
in INCOMPLETE or the appropriate unavailable status.

### 8.9 Polishing and Safety Filtration

Where polishing or safety filtration is installed,
it shall be documented as a separate filtration stage.

Potential monitoring indicators include:

- Filter inlet and outlet pressure.
- Differential pressure.
- Oil flow and throughput.
- Filter operating duration.
- Filter change or replacement events.
- Relevant filtered-oil quality results.

Primary pressure leaf filtration and polishing
filtration must not be combined into one calculation
unless a defined combined boundary and measurement
basis are documented.

The actual filter type, filter element arrangement,
effective area, operating conditions and performance
requirements remain subject to verification.

### 8.10 Filtration Calculation Validation Requirements

Before any filtration calculation is approved:

1. Confirm the installed filter type and equipment identity.
2. Verify the number and arrangement of filter leaves.
3. Verify the effective filtration area.
4. Confirm pressure instrument locations and reference basis.
5. Confirm flow measurement locations and units.
6. Define filter-cycle start and end conditions.
7. Identify active, standby and isolated filter vessels.
8. Distinguish primary and polishing filtration.
9. Verify cake mass and laboratory analytical basis.
10. Identify oil retained in cake only where supported
    by valid measurements and analysis.
11. Reconcile relevant drains, bypasses, transfers
    and inventory changes.
12. Confirm the calculation boundary and reporting period.
13. Obtain engineering review before operational reporting.

All calculations remain read-only and subject to the
approval requirements in Section 4.7.

## 9. Bleached-Oil Transfer and BOT Inventory Calculations

### 9.1 Purpose and Applicability

This section establishes the preliminary engineering basis
for calculating and reconciling bleached-oil transfer
quantities and Bleached Oil Tank (BOT) inventories.

The calculation scope includes:

- Filtered-oil transfer from filtration to BOT storage.
- Oil transfer quantity over a defined reporting period.
- BOT tank level, volume and mass relationships.
- Opening and closing BOT inventory.
- Tank-by-tank inventory reconciliation.
- Transfer losses, returns, drains and relevant hold-up changes.
- Differences between filtered-oil production, transferred
  quantity and recorded BOT inventory.

The actual tank arrangement, transfer lines, pumps,
instrumentation and measurement methods remain subject
to engineering documentation and field verification.

No tank capacity, pump capacity, transfer rate,
instrument accuracy or operating limit is assumed.

These calculations are intended for engineering review,
production accounting and future read-only monitoring.

They do not authorize automatic pump operation,
tank filling, transfer control, valve operation or
other process-control actions.

### 9.2 Preliminary Process Boundary

The preliminary transfer boundary is:

Filtered-oil collection or filtration outlet
→ transfer piping and associated equipment
→ BOT inlet
→ BOT storage inventory.

The boundary must identify:

- Filtration outlet measurement point.
- Transfer pump and associated equipment, where installed.
- Transfer flow or quantity measurement point, where installed.
- BOT inlet and outlet connections.
- Tank return and recirculation connections.
- Drain and sampling points.
- Other transfers into or out of the BOT.
- Relevant pipeline and equipment hold-up.

The actual arrangement may include multiple filters,
transfer pumps, parallel pipelines or multiple BOT tanks.

Each stream must be identified before transfer
quantities are calculated or reconciled.

A transfer pump running indication alone does not
establish the quantity of oil transferred.

Likewise, a valve-open indication does not establish
that oil is flowing or quantify the transferred mass.

### 9.3 Required Input Categories

Potential input categories include:

**Transfer measurements**

- Oil mass-flow measurement, where installed.
- Oil volumetric-flow measurement, where installed.
- Totalized transfer quantity.
- Transfer start and end timestamps.
- Transfer pump operating status.
- Relevant valve and line configuration.
- Transfer source and destination tank identity.

**BOT inventory measurements**

- Tank identity.
- Opening and closing level readings.
- Validated tank calibration or strapping table.
- Corresponding tank volume.
- Applicable oil density.
- Oil temperature where required by the volume or density basis.
- Tank inlet and outlet transfer records.
- Other inventory adjustments.

**Accounting and process information**

- Filtered-oil production quantity.
- Oil transferred to each BOT.
- Oil withdrawn from each BOT.
- Returns and recirculation.
- Drains and samples.
- Relevant line and equipment hold-up changes.
- Opening and closing inventory for the reporting period.
- Relevant measurement and laboratory records.

Each input must retain its process boundary,
measurement basis, source classification, unit,
timestamp and verification status.

### 9.4 BOT Tank Level, Volume and Mass

Tank level, volume and mass are different physical
quantities and must not be treated as interchangeable.

A tank level measurement indicates the height of
the liquid at the measurement location.

It does not independently establish the oil volume
or mass contained in the tank.

Where a validated tank calibration table is available:

BOT oil volume (m³) =
Calibrated volume corresponding to the measured
liquid level

The calibration basis must identify:

- Tank identity.
- Tank geometry and configuration.
- Calibration or strapping table.
- Reference datum and level measurement basis.
- Applicable tank internals or displacement corrections.
- Relevant calibration revision.
- Applicable temperature and volume-reference basis.

Where tank volume and applicable oil density
are verified:

BOT oil mass (kg) =
BOT oil volume (m³) × Oil density (kg/m³)

BOT oil mass (MT) =
BOT oil mass (kg) / 1,000

The density must correspond to the relevant oil,
temperature and measurement basis.

Where volume is measured at a different temperature
from the density reference temperature, an approved
and validated temperature-correction method may
be required.

The method must identify the reference temperature,
measurement temperature and applicable correction
basis.

A density value from another oil grade or an
unverified temperature basis must not be substituted.

Tank geometry alone must not be treated as an
approved calibration table where the actual
calibration basis is unavailable.

Where the calibration table, level measurement,
density or required corrections are unavailable
or invalid, the calculated tank mass must not
be presented as a verified inventory quantity.

### 9.5 Transfer Quantity Measurement

**Calculation ID: CALC-BOT-001**

Purpose:

Determine the quantity of oil transferred from
a defined source boundary to a specified BOT
over a defined transfer event or reporting period.

Where a validated mass-flow measurement is available:

Transferred oil mass (kg) =
Integrated oil mass flow over the transfer period

Transferred oil mass (MT) =
Transferred oil mass (kg) / 1,000

Where a validated volumetric-flow measurement
is available, transferred mass may be determined
using compatible volume and density measurements.

Where density is sufficiently representative
and validated for the complete transfer period:

Transferred oil mass (kg) =
Transferred oil volume (m³) × Applicable oil density (kg/m³)

Where density or temperature varies materially
during the transfer, the calculation must use
validated interval-specific volume and density
values or another approved mass-determination method.

The density and volume measurements must have
compatible temperature and reference conditions.

A single density value must not be assumed valid
for the entire transfer period without an
appropriate engineering basis.

Where only a totalized volume is available,
the totalizer's measurement period, reset history
and accumulated-value basis must be established.

Where transfer quantity is determined through
tank inventory differences, the calculation must
account for all other tank inflows and outflows
during the measurement period.

A simple decrease in source-tank level or increase
in destination-tank level must not automatically
be attributed to one transfer without checking
other simultaneous inventory changes.

Validation requirements:

- Confirm source and destination tank identity.
- Confirm transfer start and end times.
- Verify flow-meter or totalizer measurement basis.
- Verify applicable density where volume is converted
  to mass.
- Identify parallel transfers and simultaneous flows.
- Identify recirculation, return and bypass streams.
- Distinguish measured transfer quantity from
  inventory-derived estimates.
- Do not infer transferred quantity from pump
  operating duration alone.

### 9.6 BOT Opening and Closing Inventory

**Calculation ID: CALC-BOT-002**

Purpose:

Determine the change in BOT oil inventory over
a defined reporting period.

Where validated opening and closing oil masses
are available:

BOT inventory change (MT) =

Closing BOT oil inventory (MT) -
Opening BOT oil inventory (MT)

A positive result represents an increase in
recorded BOT inventory.

A negative result represents a decrease in
recorded BOT inventory.

The calculation must use the same tank identity,
compatible measurement basis and clearly defined
reporting-period boundaries.

Where multiple BOT tanks are installed, each tank
shall be assessed separately before aggregation.

An aggregate BOT inventory may be calculated only
when the individual tank quantities use compatible
mass and verification bases.

Opening and closing level readings must not be
subtracted and reported as an oil-mass difference.

The corresponding calibrated volumes and
applicable density basis must first be established.

Inventory changes may also be affected by:

- Tank calibration and level-measurement uncertainty.
- Oil-density and temperature measurement uncertainty.
- Temperature-related volume changes where the
  volume basis is not appropriately corrected.
- Transfers into and out of the tank.
- Oil returned to the tank.
- Sampling and draining.
- Tank heel and unusable inventory.
- Changes in line or equipment hold-up.

A calculated inventory change is not automatically
equal to production or transfer quantity.

Total physical BOT inventory must be distinguished
from usable or transferable BOT inventory.

Where operationally restricted, isolated or otherwise
unusable oil quantities are reported separately,
the inventory definition and reporting purpose
must be explicitly identified.

Tank heel must not automatically be deducted from
total physical inventory. Its treatment depends on
the approved inventory definition and whether the
reporting objective concerns total physical stock
or usable and transferable inventory.

Any usable-inventory calculation must identify
the verified basis for classifying oil as usable,
restricted or unavailable.

### 9.7 BOT Transfer and Inventory Reconciliation

**Calculation ID: CALC-BOT-003**

Purpose:

Reconcile recorded BOT inventory changes with
documented transfers and other identified
inventory movements.

Preliminary accounting relationship:

Expected closing BOT inventory (MT) =

Opening BOT inventory (MT)
+ Recorded transfers into BOT (MT)
+ Other documented additions (MT)
- Recorded transfers out of BOT (MT)
- Other documented withdrawals (MT)

Inventory reconciliation difference (MT) =

Actual closing BOT inventory (MT)
- Expected closing BOT inventory (MT)

Interpretation of the reconciliation difference:

- A positive difference means actual recorded
  closing inventory exceeds expected closing inventory.
- A negative difference means actual recorded
  closing inventory is below expected closing inventory.
- A zero difference establishes arithmetic agreement
  between the recorded quantities only. It does not
  independently establish measurement accuracy,
  completeness or physical inventory verification.

The reconciliation must identify the reporting
period, tank identity, inventory basis and
all relevant transfer and adjustment records.

Potential additions and withdrawals must be
classified according to their actual process
or accounting origin.

Examples include:

- Filtered oil received from the filtration stage.
- Oil returned from downstream processing.
- Oil transferred to another storage tank.
- Oil issued for subsequent processing.
- Samples and documented drains.
- Other approved inventory adjustments.

The preliminary reconciliation equation above applies to
the defined BOT tank inventory boundary.

Where the selected accounting boundary is limited to the
BOT tank, pipeline and equipment hold-up must not be added
to or deducted from the tank inventory equation as though
it were a direct tank movement.

Where the accounting boundary is expanded to include
associated pipelines or equipment, the opening and closing
oil inventories within those items must also be included
consistently in the combined inventory reconciliation.

The selected boundary must clearly identify whether
pipeline and equipment hold-up is included or excluded.

The same hold-up change must not be counted twice as both
a tank movement and a separate inventory adjustment.

Where relevant hold-up changes cannot be quantified,
the reconciliation must disclose this limitation
rather than imply a complete inventory balance.

A reconciliation difference does not independently
prove physical oil loss, leakage, theft,
instrument failure or process inefficiency.

It indicates that recorded inventory and
documented movements do not fully reconcile
under the selected accounting basis.

The difference requires investigation of
measurement quality, timing, omitted streams,
tank calibration, density, transfer records
and inventory adjustments.

### 9.8 Distinguishing Production, Transfer and BOT Inventory

The following quantities must be reported separately:

1. Filtered-oil quantity leaving the filtration boundary.
2. Oil quantity transferred to each BOT.
3. Oil quantity physically held in each BOT.
4. Change in BOT inventory over the reporting period.
5. Oil withdrawn from BOT storage for subsequent processing.

These quantities may differ because of:

- Different reporting-period boundaries.
- Transfer delays and intermediate storage.
- Multiple BOT tanks.
- Transfers between BOT tanks, which must be recorded
  as an outflow from the source tank and an inflow
  to the destination tank.
- Simultaneous tank filling and withdrawal.
- Recirculation and return streams.
- Pipeline and equipment hold-up.
- Drains, samples and other documented movements.
- Measurement and inventory reconciliation differences.

Filtered-oil production must not automatically
be equated with BOT transfer quantity.

BOT transfer quantity must not automatically
be equated with closing BOT inventory.

Closing BOT inventory must not automatically
be equated with oil production during the period.

Any production or transfer reporting calculation
must identify its specific measurement boundary
and accounting period.

### 9.9 Product Quality and Inventory Status

BOT inventory quantity and product quality
are separate engineering and production records.

The presence of oil in a BOT does not by itself
establish that the oil has passed all required
quality checks or received product-release approval.

Where product-quality or release information
is incorporated into monitoring, it must retain
its own laboratory, quality-assurance or
authorized approval evidence.

Inventory quantity calculations must not
automatically assign a product-release status.

No product specification, release limit or
quality acceptance criterion is established
by this section.

### 9.10 BOT Calculation Validation Requirements

Before any BOT calculation is approved:

1. Verify the identity and service of each BOT.
2. Confirm the actual transfer and storage arrangement.
3. Verify the tank calibration or strapping table.
4. Confirm the level measurement datum and basis.
5. Verify the oil density and applicable temperature basis.
6. Confirm flow-meter or totalizer measurement locations.
7. Verify transfer-event timestamps and reporting periods.
8. Identify simultaneous transfers and tank movements.
9. Account for returns, drains, samples and other adjustments.
10. Identify relevant line and equipment hold-up changes.
11. Reconcile each BOT individually before aggregation.
12. Distinguish measured quantities from inventory-derived estimates.
13. Separate inventory quantity from product-quality approval.
14. Obtain engineering and production-accounting review.

All calculations remain read-only and subject to the
approval requirements in Section 4.7.

## 10. Physical Refining, Deodorization and PFAD Calculations

### 10.1 Purpose and Applicability

This section establishes the preliminary engineering basis
for developing material-balance, production, recovery and
process-performance calculations for the physical-refining
route of the reference palm kernel oil (PKO) refinery.

The calculation scope covers the physical-refining process
boundary, deodorizer feed, deodorized-oil production,
palm fatty acid distillate (PFAD), PFAD composition,
fatty-acid recovery, stripping steam and associated
process streams where applicable.

The calculations are intended for engineering review,
production accounting and future read-only monitoring.

The actual refinery configuration, equipment arrangement,
instrumentation, operating conditions and vendor design
basis remain subject to documentary and field verification.

This section does not establish operating setpoints,
product specifications, alarm limits, vacuum requirements,
steam-consumption targets or equipment-control functions.

### 10.2 Preliminary Physical-Refining Process Boundary

The preliminary physical-refining calculation boundary
may include the following process stages, subject to
confirmation against approved process documentation:

1. Conditioned crude-oil feed to the physical-refining route.
2. Pretreatment and bleaching, where included in the
   selected process boundary.
3. Bleached-oil filtration and transfer.
4. Deodorizer feed storage and transfer, where applicable.
5. Deaeration or feed preparation, where installed.
6. Deodorizer heating and heat recovery.
7. Physical refining and steam stripping.
8. Deodorized-oil cooling and discharge.
9. PFAD collection and storage.
10. Fatty-acid scrubbing or recovery systems, where installed.
11. Relevant steam, condensate, vacuum and utility streams.

The selected calculation boundary must identify
the actual inlet and outlet streams and the equipment
included in the assessment.

The upstream physical-refining preparation boundary
must be distinguished from the deodorizer boundary.
Where bleaching and filtration are included in a wider
physical-refining assessment, their process streams
must be identified separately from deodorizer feed.

Bleaching, filtration and BOT inventory calculations
are addressed separately in Sections 7, 8 and 9.

Where these stages are included in a wider refinery
material balance, their outputs and inventory movements
must be reconciled without double counting.

A process stage must not be treated as installed merely
because it appears in a preliminary process description.

### 10.3 Required Input Categories

Physical-refining calculations may require the following
input categories, subject to actual equipment configuration
and measurement availability.

**Feed and production measurements**

- Deodorizer feed mass or validated mass-flow measurement.
- Feed volumetric flow, where applicable.
- Feed density and measurement-temperature basis.
- Deodorized-oil mass or validated production measurement.
- PFAD quantity and measurement basis.
- Opening and closing inventory for relevant storage tanks.
- Transfers, returns, drains and other identified movements.

**Laboratory and product-quality information**

- Feed free fatty acid (FFA) result and analytical basis.
- Deodorized-oil FFA result and analytical basis.
- PFAD FFA or fatty-acid composition, where analysed.
- Moisture and volatile matter, where measured.
- Neutral-oil content, where measured.
- Other PFAD composition data required for the
  intended recovery calculation.

**Process and utility measurements**

- Relevant process temperatures.
- Pressure and vacuum measurements with their
  absolute or gauge reference identified.
- Stripping-steam mass or validated flow measurement.
- Heating-steam and other utility consumption,
  where separately measured.
- Condensate quantity, where relevant.
- Scrubber feed, recovered material and discharge
  measurements, where applicable.

Every input must retain its source classification,
engineering verification status, unit, timestamp,
process boundary and measurement basis.

Missing, invalid or unverified inputs must not be
replaced with assumed values without explicit
classification and engineering approval.

### 10.4 Deodorizer Feed Quantity

**Calculation ID: CALC-PHY-001**

Purpose:

Determine the quantity of oil entering the deodorizer
at its defined feed measurement boundary over a specified
transfer event or reporting period.

The deodorizer inlet measurement boundary must be
distinguished from upstream tank transfers and
intermediate storage movements.

Where a validated mass-flow measurement is available:

Deodorizer feed mass (kg) =
Integrated mass flow over the reporting period

Deodorizer feed mass (MT) =
Deodorizer feed mass (kg) / 1,000

Where a validated volumetric measurement is used,
the corresponding density and temperature basis
must be established before calculating mass.

Where feed is supplied from an intermediate tank,
the accounting method must distinguish:

- Quantity transferred from the preceding process stage.
- Quantity entering the deodorizer boundary.
- Opening and closing intermediate inventory.
- Returns, recirculation and other identified movements.

A pump operating period or valve-open status alone
must not be treated as proof of transferred oil quantity.

Where multiple deodorizer feed streams exist,
each stream must be identified and assessed separately
before aggregation.

Where the measurement is located upstream of the
deodorizer inlet, relevant intermediate inventory,
transfer delays and line hold-up must be considered
before reporting the quantity as deodorizer feed.

The same oil quantity must not be counted once as
an upstream transfer and again as an independent
deodorizer feed measurement.

### 10.5 Deodorized-Oil Production

**Calculation ID: CALC-PHY-002**

Purpose:

Determine the quantity of deodorized oil leaving
the defined deodorizer process boundary.

Where a validated mass measurement is available:

Deodorized-oil production (MT) =
Measured deodorized-oil mass (kg) / 1,000

Where a mass-flow measurement is used, the mass
must be integrated over the defined reporting period.

Where volumetric measurement is used, the density
and temperature basis must be compatible with
the measured volume.

The calculation must identify whether the reported
quantity represents:

- Gross deodorizer discharge.
- Net oil transferred to downstream storage.
- Oil produced after accounting for relevant
  intermediate inventory changes.

These quantities are not automatically interchangeable.

Gross deodorizer discharge must be distinguished
from net downstream transfer and inventory-adjusted
production over the reporting period.

Internal recirculation must not be counted repeatedly
as new deodorized-oil production.

Where the deodorizer outlet and downstream storage
inlet are separated by transfer piping or equipment,
relevant line hold-up, returns and transfer delays
must be considered.

Deodorized-oil production must not be inferred solely
from the quantity of oil transferred into a finished-oil
storage tank.

### 10.6 PFAD Quantity and Production Rate

**Calculation ID: CALC-PHY-003**

Purpose:

Determine the quantity and production rate of palm
fatty acid distillate recovered from the physical-refining
process over a defined period.

Where validated mass measurement is available:

PFAD quantity (MT) =
Measured PFAD mass (kg) / 1,000

Average PFAD production rate (kg/h) =
PFAD mass (kg) / Actual PFAD production time (h)

The reporting method must distinguish:

- PFAD generated during the deodorization period.
- PFAD discharged from the recovery or collection system.
- PFAD transferred to storage.
- PFAD held in process equipment or storage.
- PFAD withdrawn or transferred for subsequent use.

Measured PFAD discharge or transfer must not automatically
be treated as the quantity generated during the same period.

Where direct generation measurement is unavailable,
generation may be estimated using a defined collection-system
or storage-system material balance, provided the boundary
and relevant movements are sufficiently measured.

For a defined collection boundary, the estimate may use:

Estimated PFAD generation =
Measured PFAD outflows
+ Closing PFAD inventory
- Opening PFAD inventory
- Identified non-process PFAD additions

All relevant outflows must be included, such as transfers,
withdrawals, samples, drains and identified disposal streams.

Internal recirculation must not be counted as an additional
outflow. Unmeasured movements, equipment hold-up and
unquantified losses must be disclosed as limitations.

Where the required inventory and movement data are
unavailable or unverified, estimated generation must
remain unavailable or incomplete rather than being
inferred from discharge or transfer alone.

Where PFAD is measured volumetrically, a validated
density and temperature basis must be established.

Where PFAD inventory is determined from tank level,
the applicable tank calibration and density basis
must be verified before converting the inventory
to mass.

PFAD production rate must use a clearly defined
operating-time basis.

The actual PFAD production time must be positive
and compatible with the PFAD quantity measurement period.

A valid zero operating time must result in
NOT_EVALUATED rather than division by zero.

Missing, invalid or negative operating time must
result in INCOMPLETE rather than a valid-looking
production-rate result.

PFAD mass must not automatically be interpreted
as pure fatty-acid mass or total FFA removed from oil.

### 10.7 PFAD Composition and Fatty-Acid Recovery

**Calculation ID: CALC-PHY-004**

Purpose:

Estimate the mass of fatty-acid components recovered
in PFAD where representative and validated composition
data are available.

PFAD is a mixed process by-product and must not
automatically be treated as pure fatty acids.

Depending on feedstock and process conditions,
PFAD may contain:

- Free fatty acids.
- Neutral oil.
- Unsaponifiable matter.
- Sterols and tocopherols.
- Moisture and other volatile components.
- Other constituents identified by laboratory analysis.

Where a validated mass fraction is available:

Fatty-acid mass in PFAD (kg) =
PFAD mass (kg) × Fatty-acid mass fraction

The composition result must identify the analytical
method, sample identity, sampling period and whether
the reported result is expressed on a wet or dry basis.

Where the composition is reported on a dry basis,
the moisture basis must be established before
applying the result to wet PFAD mass.

A PFAD FFA result must not automatically be treated
as a complete fatty-acid composition measurement
unless the analytical method and reporting basis
support that interpretation.

An FFA percentage reported as acidity equivalent
must not automatically be treated as a directly
measured total fatty-acid mass fraction.

The analytical method must establish whether the
reported result represents FFA content, acidity
expressed on an equivalent basis or a broader
fatty-acid composition measurement.

Fatty-acid recovery calculations require a defined
feed and product accounting boundary.

Where the intended calculation compares fatty acids
entering with feed oil against fatty acids recovered
in PFAD, the feed and PFAD composition measurements
must use compatible analytical and mass bases.

A PFAD mass measurement alone is insufficient
to establish fatty-acid recovery.

No assumed PFAD composition, fatty-acid fraction
or recovery target is established by this document.

### 10.8 Deodorization-Stage Material Balance

**Calculation ID: CALC-PHY-005**

Purpose:

Establish a material-balance basis for the defined
deodorization and physical-refining process boundary.

The balance must identify all relevant material
entering, leaving or accumulating within the boundary.

Potential input streams include:

- Deodorizer feed oil.
- Direct stripping steam.
- Other documented process additions.

Potential output streams include:

- Deodorized oil.
- PFAD.
- Scrubber-recovered material, where applicable.
- Condensate and other identified liquid streams.
- Water vapour and other identified volatile streams.
- Other documented process outputs.

Opening and closing inventories must be included
where they are relevant to the selected boundary.

Direct stripping steam must not be treated as oil
production or oil feed.

Where steam and condensate enter or leave the selected
boundary, their mass contribution must be handled
consistently in the overall balance.

The balance must distinguish oil-derived products
from steam, water and other utility or process streams.

The calculation method must state whether it represents:

- An oil-derived material balance, which accounts for
  oil feed, oil-derived outputs and relevant oil inventory
  changes without treating injected steam as oil feed.
- A total process-boundary mass balance, which includes
  all identified material inputs and outputs, including
  direct steam, condensate, water and other relevant streams.

A total process-boundary balance must account for
steam entering the boundary and the corresponding
condensate, vapour and other identified outputs.
Unmeasured streams must be disclosed as limitations.

The two balance types must not be combined or compared
as though they represent the same accounting basis.

A discrepancy in the material balance does not
independently prove oil loss or equipment failure.

Unmeasured, unquantified or unverified streams
must be disclosed as limitations.

### 10.9 Stripping Steam and Utility Accounting

**Calculation ID: CALC-PHY-006**

Purpose:

Establish a measurement and calculation basis for
stripping-steam consumption and relevant utilities
associated with physical refining.

Stripping steam, heating steam and steam used by
vacuum-generation equipment must be distinguished
where their services and measurement boundaries
are separate.

Direct steam injected into the deodorizer is a
process-contact stream and must be accounted for
separately from indirect heating steam.

Steam ejectors, where installed, serve a vacuum-generation
function and must not be confused with deodorizer
steam spargers or chemical dosing injectors.

Where validated steam mass-flow measurement is available:

Steam consumption (kg) =
Integrated steam mass flow over the reporting period

Where steam mass flow is recorded in kg/h, integration
must use valid time-aligned measurements over the
defined reporting period.

Totalizer resets, accumulation intervals, missing
measurements and measurement-boundary changes must
be identified and handled using a validated method.

Where only volumetric or other indirect measurement
is available, the conversion method and required
steam-property basis must be validated.

Specific stripping-steam consumption may be expressed as:

Specific stripping-steam consumption (kg/MT oil) =

Stripping-steam mass (kg) /
Corresponding oil throughput (MT)

The calculation must identify the oil throughput
boundary used as its denominator.

The stripping-steam measurement and corresponding
oil throughput must cover compatible reporting periods
and process boundaries.

The oil-throughput denominator must be valid and
positive. A valid zero throughput must result in
NOT_EVALUATED; missing, invalid or negative throughput
must not produce a valid-looking specific-consumption
result.

Stripping steam must not be combined with heating
steam or vacuum-ejector steam unless the measurement
and reporting purpose explicitly requires an
aggregated utility total.

No steam-consumption target or operating setpoint
is established by this section.

### 10.10 Fatty-Acid Scrubber Accounting

**Calculation ID: CALC-PHY-007**

Purpose:

Establish an accounting basis for fatty-acid recovery
or scrubbing systems where such equipment is confirmed
as part of the refinery configuration.

The actual scrubber arrangement, operating medium,
feed streams, recovered streams and discharge routes
must be verified against approved process documentation.

Where measurements are available, the calculation
may account for:

- Scrubber inlet vapour or process stream.
- Scrubbing-medium input.
- Recovered liquid or condensed material.
- Scrubber discharge and identified waste streams.
- Opening and closing scrubber-system inventory.

Recovered material must not automatically be
classified as pure fatty acids.

Its composition and mass basis must be established
through appropriate measurement or laboratory analysis.

Where scrubber recovery is included in a wider PFAD
or fatty-acid recovery calculation, the same recovered
material must not be counted twice.

Where no separate scrubber measurement exists,
the system must not be assigned an assumed recovery
quantity or efficiency.

### 10.11 Physical-Refining Performance Indicators

Potential physical-refining indicators may include:

1. Deodorizer feed quantity.
2. Deodorized-oil production quantity.
3. PFAD production quantity.
4. PFAD production rate.
5. PFAD mass as a fraction of deodorizer feed.
6. Measured fatty-acid mass in PFAD.
7. Specific stripping-steam consumption.
8. Deodorization-stage material-balance difference.
9. Feed and deodorized-oil FFA results.
10. Inventory and transfer reconciliation status.

Each indicator must state its calculation boundary,
reporting period, source inputs, units and limitations.

Where PFAD mass is expressed as a fraction or percentage
of deodorizer feed, both quantities must use compatible
mass bases, process boundaries and reporting periods.

The calculation must account for relevant inventory
changes, transfer delays and collection-system movements.
PFAD inventory movement from one reporting period must
not be compared directly with deodorizer feed from an
incompatible period.

PFAD mass as a percentage of feed must not be
labelled fatty-acid recovery unless PFAD composition
and the intended recovery definition support it.

Feed FFA reduction must not automatically be equated
with fatty-acid mass recovered in PFAD.

Any difference may be influenced by other process
streams, inventory changes, sampling, measurement
uncertainty and analytical variation.

No performance target, alarm threshold or product
acceptance criterion is established by this section.

### 10.12 Physical-Refining Calculation Validation Requirements

Before a physical-refining calculation is approved:

1. Verify the actual physical-refining process boundary.
2. Confirm the feed and product measurement locations.
3. Verify deodorizer feed and discharge measurement bases.
4. Identify relevant intermediate and storage inventories.
5. Verify PFAD measurement and collection arrangements.
6. Establish the analytical basis of PFAD composition.
7. Distinguish PFAD mass from fatty-acid mass.
8. Verify stripping-steam measurement and service.
9. Separate direct stripping steam from heating and
   vacuum-generation steam.
10. Verify the presence and configuration of any
    fatty-acid scrubber.
11. Identify relevant condensate and volatile streams.
12. Verify reporting periods and actual operating times.
13. Account for returns, transfers and process hold-up.
14. Check for duplicate counting of recovered streams.
15. Document unmeasured streams and calculation limitations.
16. Verify positive and valid denominators wherever
    required by the calculation.
17. Verify density and temperature bases for volumetric
    measurements and inventory conversions.
18. Verify tank calibration where inventory is derived
    from tank-level measurements.
19. Confirm consistent opening and closing inventory
    treatment in applicable material balances.
20. Obtain engineering, laboratory and production-accounting
    review as applicable.

All calculations remain read-only and subject to the
approval requirements in Section 4.7.


## 11. Heat Recovery, Heating, Cooling and Energy Calculations

### 11.1 Purpose and Applicability

This section establishes a preliminary engineering basis for
calculating and monitoring heat recovery, process heating,
process cooling and energy consumption within the refinery.

The calculation framework may cover:

- Crude-oil preheating.
- Heat recovery between hot outgoing oil and incoming crude oil.
- External process heating.
- Cooling of process oil.
- Heat-exchanger thermal performance.
- Steam and other thermal utility consumption.
- Electrical energy consumption.
- Specific energy consumption.

The actual heat-exchanger arrangement, heating and cooling
services, utility sources and measurement locations must be
verified against approved engineering documentation.

The calculations are intended for engineering analysis,
production reporting and future read-only monitoring.

No exchanger duty, efficiency, operating target, temperature
limit or utility-consumption target is established by this section.

### 11.2 Preliminary Heat-Recovery Process Boundary

The preliminary heat-recovery arrangement may involve hot
outgoing refined oil transferring thermal energy to incoming
crude oil through one or more heat exchangers.

This arrangement has been identified as USER_REPORTED operating
context. Its actual project configuration remains DOCUMENT_PENDING.

The following information requires verification:

1. Number and type of heat exchangers.
2. Process streams connected to each exchanger.
3. Hot-side and cold-side flow directions.
4. Oil flow rates through each exchanger.
5. Inlet and outlet temperatures on both sides.
6. Exchanger design duty and heat-transfer area.
7. Pressure and pressure-drop measurement locations.
8. Bypass, recirculation and parallel exchanger arrangements.
9. Fouling, cleaning and maintenance history where available.
10. External heating and cooling services connected to the process.

A heat-recovery calculation must identify the specific exchanger
and its process boundary.

Where multiple exchangers operate in series or parallel, their
individual duties must be distinguished before calculating
an aggregate heat-recovery duty.

The same recovered heat must not be counted more than once
when calculating total refinery energy performance.

### 11.3 Required Input Categories

Potential input variables include:

- Hot-side oil mass flow or volumetric flow.
- Cold-side oil mass flow or volumetric flow.
- Hot-side inlet and outlet temperatures.
- Cold-side inlet and outlet temperatures.
- Oil density at the applicable temperature.
- Oil specific heat capacity.
- Heating-medium flow and relevant thermal properties.
- Cooling-medium flow and relevant thermal properties.
- Steam mass flow and steam enthalpy where applicable.
- Electrical power and energy measurements.
- Exchanger operating status and configuration.
- Measurement timestamps and reporting periods.

Each input must identify its source, measurement location,
engineering unit, verification status and time basis.

Mass-flow and volumetric-flow measurements must not be
interchanged without a validated density basis.

Specific heat capacity and other thermal properties must be
appropriate to the material, composition and temperature range.

### 11.4 Oil-Side Heat Duty

**Calculation ID: CALC-ENE-001**

Purpose:

Estimate the thermal duty associated with heating or cooling
an oil stream over a defined process boundary.

Where mass flow and representative specific heat capacity
are available:

Oil-side thermal duty (kW) =

Mass flow (kg/s) ×
Specific heat capacity (kJ/kg.K) ×
Temperature change (K)

The temperature change must be calculated using the
appropriate inlet and outlet measurement locations.

For heating:

Temperature change magnitude = Outlet temperature - Inlet temperature

For cooling:

Temperature change magnitude = Inlet temperature - Outlet temperature

The calculated duty is reported as a non-negative magnitude.
The direction of heat transfer must be reported separately
as heating or cooling, with the relevant process stream and
measurement boundary identified.

A negative temperature-change magnitude under the applicable
heating or cooling definition indicates that the measurement
locations, stream direction or operating classification
require review. It must not be silently converted into a
positive result.

Where the calculation represents heat recovered from another
process stream, it must be identified as recovered thermal
duty rather than external utility duty.

Where flow is recorded in kg/h, it must be converted to kg/s
before applying the stated kW equation.

Where specific heat capacity varies materially across the
temperature range, the calculation method must account for
the applicable temperature-dependent property basis.

A fixed specific heat capacity must not be assumed to be
valid for every oil type, composition or operating condition.

Where only volumetric flow is available, conversion to mass
flow requires validated density at an appropriate temperature.

### 11.5 Heat-Recovery Duty

**Calculation ID: CALC-ENE-002**

Purpose:

Estimate the thermal energy transferred between hot and
cold process streams through a verified heat exchanger.

Where valid hot-side measurements are available:

Hot-side heat duty (kW) =

Hot-side mass flow (kg/s) ×
Hot-side specific heat capacity (kJ/kg.K) ×
(Hot-side inlet temperature - Hot-side outlet temperature)

Where valid cold-side measurements are available:

Cold-side heat duty (kW) =

Cold-side mass flow (kg/s) ×
Cold-side specific heat capacity (kJ/kg.K) ×
(Cold-side outlet temperature - Cold-side inlet temperature)

Both duties should be compared over compatible reporting
periods and under sufficiently stable operating conditions.

Differences between the hot-side and cold-side duties may
result from heat losses, environmental heat transfer,
measurement uncertainty, changes in stream inventory,
property assumptions or measurement timing.

The difference must not automatically be interpreted
as exchanger failure or actual heat loss.

Hot-side and cold-side duty estimates must remain separately
identifiable in the calculation record. They must not be
silently averaged or substituted for one another. Any
reconciled duty used in a subsequent calculation must have
a documented engineering basis and must disclose material
measurement imbalance and uncertainty.

Where only one side has sufficiently reliable measurements,
the result must be identified as a single-side duty estimate
rather than a fully reconciled exchanger heat balance.

The calculation must identify the measurement boundary,
stream identity, flow basis, temperature basis and property
assumptions.

### 11.6 Heat-Recovery Effectiveness

**Calculation ID: CALC-ENE-003**

Purpose:

Evaluate heat-exchanger effectiveness where the required
thermal measurements and stream properties are available.

Heat-exchanger effectiveness may be expressed as:

Heat-exchanger effectiveness (%) =

Actual heat-transfer rate /
Maximum theoretically possible heat-transfer rate × 100

For a conventional two-stream heat exchanger without
phase change, and where representative specific heat
capacities are valid over the applicable temperature range:

Maximum possible heat-transfer rate (kW) =

Minimum heat-capacity rate (kW/K) ×
(Hot-stream inlet temperature - Cold-stream inlet temperature)

The minimum heat-capacity rate is the lower of the two
stream heat-capacity rates:

Hot-stream heat-capacity rate (kW/K) =
Hot-stream mass flow (kg/s) ×
Hot-stream specific heat capacity (kJ/kg.K)

Cold-stream heat-capacity rate (kW/K) =
Cold-stream mass flow (kg/s) ×
Cold-stream specific heat capacity (kJ/kg.K)

Minimum heat-capacity rate (kW/K) =
The lower of the hot-stream and cold-stream
heat-capacity rates.

The actual heat-transfer rate must be based on sufficiently
reliable measurements and a documented calculation basis.
Hot-side and cold-side duty estimates must be compared.
Where their imbalance is material and cannot be reconciled,
a single reconciled actual duty and corresponding
effectiveness must not be reported as validated.

Where phase change occurs, or specific heat capacity varies
materially over the temperature range, the maximum possible
heat-transfer rate must be established using an appropriate
validated enthalpy-based method rather than applying the
simplified constant-heat-capacity equation without
qualification.

The calculation must identify the hot and cold streams and
use compatible measurement periods and validated properties.

The simplified maximum-duty calculation must only be used
where the hot-stream inlet temperature is above the
cold-stream inlet temperature and the resulting maximum
theoretical heat-transfer rate is positive.

The effectiveness calculation must not be evaluated where
the required inlet temperatures, flow rates or thermal
properties are missing or invalid, or where the maximum
theoretical heat-transfer rate is zero or negative.

An effectiveness result outside the physically plausible
range must be flagged for investigation of measurement
quality, calculation assumptions, heat-duty reconciliation
and the selected process boundary. The result must not be
silently clipped to a range of 0% to 100%.

A temperature approach or temperature difference alone
must not be presented as heat-exchanger effectiveness.

No design effectiveness, performance target or acceptable
operating range is established by this section.

### 11.7 External Heating and Cooling Duty

**Calculation ID: CALC-ENE-004**

Purpose:

Estimate external thermal duty supplied to or removed
from refinery process streams.

Potential services include:

- Steam heating.
- Thermal-oil heating.
- Hot-water heating.
- Cooling-water systems.
- Other verified heating or cooling utilities.

Where utility-side mass flow and suitable enthalpy data
are available, the utility-stream enthalpy change is:

The utility-stream enthalpy change and the process-side
heat-transfer duty must use a clearly documented sign
convention.

For a defined utility-stream boundary:

Utility-side enthalpy change (kW) =

Utility mass flow (kg/s) ×
(Utility outlet specific enthalpy -
Utility inlet specific enthalpy)

Where the utility stream is the only relevant heat-transfer
path and the boundary is sufficiently steady, with negligible
energy accumulation and other unaccounted heat interactions:

Process-side heat-transfer duty (kW) =

- Utility-side enthalpy change (kW)

A heating utility that loses enthalpy therefore delivers
positive heat duty to the process. A cooling utility that
gains enthalpy removes positive heat duty from the process.

Where heat losses, environmental heat transfer, energy
accumulation or other significant interactions are present,
the simple opposite-sign relationship must not be assumed
to represent the complete process-side duty. These effects
must be included or disclosed in the energy balance.

The calculation record must identify the utility flow
direction, measurement boundary, sign convention and
whether the reported result is a signed energy-balance
quantity or a positive duty magnitude.

Steam calculations must identify the steam condition,
pressure basis, temperature where relevant, condensate
condition and applicable enthalpy reference.

Where steam is supplied to a heat exchanger, the calculation
must identify the steam inlet and condensate or other outlet
measurement boundaries.

Where condensate is returned, discharged, flashed or
otherwise divided into multiple streams, the applicable
mass and enthalpy balance must account for those streams
where relevant.

A condensate-return measurement must not automatically
be treated as the complete steam outlet quantity where
other outlets, drains or unmeasured losses may exist.

For reporting purposes, steam supplied, condensate
generated, condensate returned and condensate discharged
or otherwise lost must be treated as distinct quantities.

Where the measurement arrangement permits, condensate
recovery should be evaluated against the total identified
condensate generation within the same defined boundary
and reporting period.

A condensate-return ratio must not be calculated using
steam supplied as its denominator unless the calculation
explicitly defines and justifies that alternative indicator.

Any difference between steam supplied and measured
condensate returned must not automatically be classified
as process steam consumption, condensate loss or
unaccounted process loss. Direct steam injection, flash
steam, drains, leakage, accumulation, measurement
limitations and other relevant streams must first be
considered.

Where utility duty is estimated from the process-oil side,
the result must be identified as a process-side duty estimate
and not a direct utility-consumption measurement.

Heat recovered from another process stream must be
distinguished from heat supplied by an external utility.

### 11.8 Thermal Energy Consumption

**Calculation ID: CALC-ENE-005**

Purpose:

Account for thermal energy supplied to refinery processes
over a defined reporting period.

Where a validated thermal power measurement is available:

Thermal energy (kWh) =

Integrated thermal power (kW) over time (h)

Where steam mass consumption is measured, thermal energy
may be estimated using an approved enthalpy-difference
method and a defined steam and condensate reference basis.

Steam mass consumption and thermal energy consumption
are separate reporting quantities.

Steam-derived thermal energy must use a documented enthalpy
reference appropriate to the actual steam supply and
condensate or discharge conditions. Steam mass alone must
not be treated as useful thermal energy.

Directly injected steam must be distinguished from indirect
steam heating. Where direct steam enters an oil or process
stream, its mass and enthalpy contribution must be treated
consistently in the applicable process material and energy
balances.

The calculation must distinguish, where applicable:

- Process heating steam.
- Direct deodorizer stripping steam.
- Vacuum-ejector steam.
- Other verified steam consumers.
- Thermal-oil or hot-water energy supply.

A combined utility total may be reported only where the
individual services and measurement boundaries are known
and the aggregation method is documented.

Recovered process heat must not be counted as external
fuel or steam consumption.

### 11.9 Electrical Energy Consumption

**Calculation ID: CALC-ENE-006**

Purpose:

Account for electrical energy consumed by refinery equipment
and relevant utility systems.

Where validated electrical energy-meter readings are available:

Electrical energy consumption (kWh) =

Closing cumulative meter reading -
Opening cumulative meter reading

Meter identity, meter multiplier, reset events, reporting
period and measurement boundary must be verified.

Meter rollover, replacement, reset, counter rollover limits
and changes to meter multipliers must be investigated.
A negative difference between cumulative readings must not
be accepted as negative electrical consumption without a
verified correction and documented calculation basis.

Where electrical power is measured over time, energy may
be estimated by integrating valid time-aligned power data.

Motor nameplate power must not automatically be treated
as actual electrical power consumption.

Estimated electrical consumption must be distinguished
from direct meter measurements.

Where several motors or equipment groups are aggregated,
their measurement boundaries and reporting periods must
be compatible and duplicate counting must be avoided.

### 11.10 Specific Energy Consumption

**Calculation ID: CALC-ENE-007**

Purpose:

Express measured or estimated energy consumption relative
to a defined quantity of oil processed or produced.

Specific thermal energy consumption may be expressed as:

Specific thermal energy (kWh/MT oil) =

Thermal energy consumed (kWh) /
Corresponding oil throughput (MT)

Specific electrical energy consumption may be expressed as:

Specific electrical energy (kWh/MT oil) =

Electrical energy consumed (kWh) /
Corresponding oil throughput (MT)

The selected oil-throughput denominator must be explicitly
identified as crude feed, deodorizer feed, filtered oil,
deodorized oil or another defined process stream.

Energy consumption and oil throughput must cover compatible
reporting periods and process boundaries.

Where production timing, delayed transfers, opening and
closing inventories, process hold-up or reporting cut-off
differences affect the comparison, these effects must be
identified and disclosed. Energy and throughput from
different reporting intervals must not be combined without
a documented reconciliation basis.

The denominator must be valid and positive.

A valid zero throughput must result in NOT_EVALUATED.
Missing, invalid or negative throughput must result in
INCOMPLETE rather than a valid-looking specific-energy result.

Thermal and electrical energy must remain separately
identified unless an explicitly documented aggregation
method converts them to a common energy basis.

### 11.11 Heat-Recovery and Energy Performance Indicators

Potential indicators may include:

1. Hot-side and cold-side heat duty.
2. Estimated heat recovered.
3. Heat-exchanger effectiveness, where valid.
4. External heating duty.
5. Cooling duty.
6. Steam consumption by identified service.
7. Thermal energy consumption.
8. Electrical energy consumption.
9. Specific thermal energy consumption.
10. Specific electrical energy consumption.
11. Heat-balance reconciliation difference.

Each indicator must identify its process boundary,
measurement basis, reporting period, source inputs,
units and limitations.

Heat recovered, external thermal energy consumed,
electrical energy consumed and total energy consumption
must not be treated as interchangeable quantities.

No energy-efficiency target, alarm threshold or
operating setpoint is established by this section.

### 11.12 Heat-Recovery and Energy Calculation Validation Requirements

Before a heat-recovery or energy calculation is approved:

1. Verify the actual heat-exchanger and utility configuration.
2. Confirm the process streams connected to each exchanger.
3. Verify flow measurement locations and measurement bases.
4. Confirm hot-side and cold-side temperature measurement
   locations.
5. Verify oil density and specific heat-capacity sources.
6. Verify steam and utility property assumptions.
7. Confirm the applicable pressure and temperature basis.
8. Identify bypass, recirculation and parallel-flow arrangements.
9. Verify meter calibration, multipliers and totalizer resets.
10. Confirm compatible timestamps and reporting periods.
11. Distinguish recovered heat from external utility input.
12. Separate heating, stripping and vacuum-ejector steam.
13. Verify positive and valid denominators for specific
    energy calculations.
14. Check for duplicate counting of energy or utility streams.
15. Document missing measurements and calculation limitations.
16. Obtain engineering, instrumentation and production-accounting
    review as applicable.
17. Investigate material differences between hot-side and
    cold-side heat-duty estimates.
18. Confirm that the maximum theoretical heat-transfer rate
    used for effectiveness is positive and valid.
19. Investigate effectiveness results outside the physically
    plausible range without silently clipping the result.
20. Verify steam enthalpy references and distinguish direct
    steam injection from indirect steam heating.
21. Investigate meter rollover, replacement and reset events
    before accepting cumulative energy differences.

All calculations remain read-only and subject to the
approval requirements in Section 4.7.


## 12. Vacuum Systems, Steam Ejectors, Condensers and
Condensate/Utility Balances

### 12.1 Purpose and Applicability

This section establishes preliminary engineering calculation
principles for vacuum systems and their associated steam,
condensation, cooling-water and condensate services within
the refinery.

The section addresses potential vacuum services associated
with:

- Deaeration.
- Physical refining and deodorization.
- Steam-jet ejector systems, where installed.
- Mechanical vacuum-generation systems, where installed.
- Condenser and cooling-water systems.
- Condensate collection and recovery.
- Non-condensable-gas removal and discharge.

The actual refinery vacuum-system configuration has not yet
been verified against approved process drawings, equipment
datasheets or field documentation.

The terms "air vacuum" and "water vacuum" are USER_REPORTED
plant descriptions. Their exact technical meanings, equipment
arrangements and process connections remain DOCUMENT_PENDING.

These terms must not be treated as confirmed equipment names,
vacuum-generation technologies or independently verified
process-system boundaries.

All calculations in this section are preliminary and
read-only. They do not establish vacuum targets, operating
limits, equipment performance guarantees or control
setpoints.

### 12.2 Preliminary Vacuum-System Process Boundary

The vacuum-system process boundary must be established
from verified process documentation before calculations
are assigned to specific equipment or services.

Potential system components include:

- Deaerator or deaeration vessel.
- Steam-jet ejectors, where installed.
- Mechanical vacuum pumps, where installed.
- Liquid-ring vacuum pumps, where installed.
- Surface condensers.
- Direct-contact condensers.
- Inter-condensers and after-condensers.
- Cooling-water supply and return.
- Condensate collection and discharge.
- Non-condensable-gas handling and discharge.
- Associated piping, valves and instrumentation.

The presence, quantity, arrangement and process duty of
each component must be verified.

The following reported descriptions must remain separately
identified until their meanings are established:

| Reported description | Classification | Verification status |
|---|---|---|
| Air vacuum | USER_REPORTED | DOCUMENT_PENDING |
| Water vacuum | USER_REPORTED | DOCUMENT_PENDING |

Verification should establish:

1. Whether the descriptions refer to separate systems
   or different parts of one arrangement.
2. The equipment used to generate vacuum.
3. The process vessels or equipment served.
4. The connection between vacuum generation and
   deodorization or deaeration.
5. Whether steam ejectors, mechanical pumps or other
   technologies are installed.
6. The location and arrangement of condensers.
7. Cooling-water and condensate flow paths.
8. Non-condensable-gas collection and discharge routes.
9. Pressure measurement locations and reference basis.
10. The connection, if any, to a fatty-acid scrubber.

No equipment configuration must be inferred solely from
the reported terms.

### 12.3 Vacuum-Generation Technologies and Configurations

Vacuum-generation technologies that may be encountered
in industrial oil-refining facilities include:

- Steam-jet ejectors.
- Liquid-ring vacuum pumps.
- Other mechanical vacuum pumps.
- Combined ejector and mechanical vacuum systems.
- Multi-stage ejector systems with intermediate condensers.

These are potential technology categories only. Their
inclusion does not confirm installation at the reference
refinery.

Where steam-jet ejectors are confirmed, the engineering
record should identify:

- Ejector stage and equipment identity.
- Motive-steam supply.
- Motive-steam pressure and temperature basis.
- Suction connection and process service.
- Discharge connection and receiving pressure.
- Associated condenser arrangement.
- Inter-stage connections, where applicable.

Where mechanical vacuum pumps are confirmed, the record
should identify:

- Pump technology and equipment identity.
- Suction and discharge connections.
- Electrical motor and power measurement boundary.
- Cooling or sealing-liquid service, where applicable.
- Operating status and relevant measurement sources.

A vacuum-system calculation must not assume that all
vacuum-generating equipment uses the same performance
basis or utility requirements.

The installed arrangement must be established before
equipment-specific calculations are developed.

### 12.4 Vacuum Pressure Basis, Pull-Down and Continuous-Operation Calculations

#### 12.4.1 Purpose and Applicability

This section establishes a preliminary calculation and reporting
framework for vacuum pressure interpretation, vacuum pull-down,
vacuum-generation response and continuous vacuum-system operation.

The framework is intended to support:

- Consistent interpretation of vacuum readings.
- Conversion between vacuum indication and absolute pressure.
- Evaluation of recorded pressure changes during pull-down.
- Comparison of pull-down periods using verified timestamps.
- Observation of pressure response during reported ejector-stage
  introduction.
- Monitoring of vacuum-system running status during production.
- Reporting of vacuum stability over defined operating periods.

The calculations are read-only engineering and monitoring functions.
They do not constitute operating instructions, approved start-up
procedures, control logic, alarm limits or equipment performance
guarantees.

The installed vacuum-system configuration, measurement locations,
instrument ranges and operating sequence remain subject to verification.

#### 12.4.2 Vacuum Pressure Reference and Interpretation

Vacuum readings must be interpreted using an explicitly identified
pressure reference.

The following pressure quantities must not be treated as
interchangeable:

- Absolute pressure: pressure measured relative to a perfect vacuum.
- Atmospheric pressure: local atmospheric pressure at the relevant
  location and time.
- Gauge pressure: pressure measured relative to atmospheric pressure.
- Vacuum magnitude: the positive difference between atmospheric
  pressure and the system's absolute pressure.

For a signed gauge-pressure measurement:

P_abs = P_atm + P_gauge

For a positive vacuum-magnitude indication:

P_abs = P_atm - V

Where:

- P_abs = absolute pressure.
- P_atm = atmospheric pressure.
- P_gauge = signed gauge pressure.
- V = positive vacuum magnitude.

The pressure reference, units, measurement location and instrument
basis must accompany every recorded value used in a calculation.

A positive vacuum-magnitude value must not be entered into the
signed-gauge-pressure equation as though it were a negative gauge
pressure.

#### 12.4.3 Theoretical Full Vacuum and Operator Terminology

For preliminary reference conversions, this document uses a standard
atmospheric-pressure reference of:

- 760 mmHg.
- 760 torr.
- Approximately 1,013.25 mbar.
- Approximately 29.92 inHg.

This is a reference basis for conversion, not a statement that the
plant's actual atmospheric pressure is always 760 mmHg.

Where a suitable atmospheric-pressure measurement is available,
the measured atmospheric pressure should be used for calculations
requiring actual absolute pressure.

The theoretical full-vacuum reference corresponds to zero absolute
pressure. A real operating plant cannot achieve a perfect zero
absolute pressure.

The expression "760 mmHg vacuum" is reported operator terminology
(USER_REPORTED). In the context described by the operator, it means
a full-vacuum indication referenced to the nominal 760 mmHg
atmospheric scale. It must not be interpreted as a physically
achieved zero-absolute-pressure condition.

For a 760 mmHg atmospheric reference, the following are illustrative
conversions:

| Positive vacuum indication | Calculated absolute pressure | Approximate absolute pressure |
|---:|---:|---:|
| 500 mmHg vacuum | 260 mmHg abs | 346.6 mbar abs |
| 550 mmHg vacuum | 210 mmHg abs | 280.0 mbar abs |
| 600 mmHg vacuum | 160 mmHg abs | 213.3 mbar abs |
| 760 mmHg vacuum | 0 mmHg abs, theoretical | 0 mbar abs, theoretical |

The final row is a mathematical reference only. It is not an achievable
plant operating condition or an acceptable operating target.

Useful preliminary conversion factors include:

- 1 mmHg ≈ 1.33322 mbar.
- 1 torr ≈ 1.33322 mbar.
- 1 inHg ≈ 33.8639 mbar.
- 1 inHg = 25.4 mmHg.

Conversions must retain sufficient precision for the intended
engineering use. Rounding must not imply greater measurement accuracy
than the source instrument supports.

#### 12.4.4 Pressure Measurement and Instrument Basis

Before vacuum readings are used in calculations, the following
information should be established:

1. Instrument tag and measurement technology.
2. Whether the instrument reports absolute pressure, signed gauge
   pressure or positive vacuum magnitude.
3. Engineering unit and configured measurement range.
4. Measurement location and process boundary.
5. Calibration and verification status.
6. Timestamp and data-acquisition interval.
7. Instrument uncertainty and resolution, where available.
8. Whether the reading is a local indication or a recorded
   transmitter value.

An absolute-pressure instrument must be suitable for the expected
absolute-pressure range.

A compound or bidirectional pressure instrument may be suitable for
vacuum measurement where its range and specification support the
application.

A positive-only gauge-pressure instrument must not be assumed to
provide a valid deep-vacuum measurement.

Measurements from a process vessel, vacuum header, ejector suction,
ejector discharge or condenser must not be combined as though they
represent the same pressure boundary.

Where measurements from different locations are compared, the
measurement locations and the reason for the comparison must be
documented.

Instrument suitability, installed ranges and calibration status:
DOCUMENT_PENDING until verified.

#### 12.4.5 Reported Water-Vacuum Pull-Down and Ejector Practice

The following operating description is USER_REPORTED and records
the operator's explanation of the plant's vacuum-generation practice.
It is not an approved operating procedure or a verified equipment
configuration.

The operator reports that:

1. The water-vacuum system is started first to remove air and other
   gases from the connected system and establish an initial vacuum.
2. Some operators introduce steam when the indicated vacuum reaches
   approximately 500 mmHg.
3. The preferred practice reported by the operator is to wait until
   approximately 550–600 mmHg vacuum, with 600 mmHg identified as
   the preferred point.
4. The operator describes two steam-ejector stages as the first
   injector and second injector.
5. Booster Steam 1 and Booster Steam 2 are described as the motive-steam
   supply valves associated with the respective ejector stages.
6. The reported sequence is to bring the first and second
   ejector stages into service, with motive steam admitted
   through Booster Steam 1 and Booster Steam 2 in sequence,
   respectively.
7. The water-vacuum system is reported to remain running throughout
   production, including continuous production operation.

The reported 500 mmHg and 550–600 mmHg values are operating observations
and preferences supplied by the operator. They are not approved
start-up thresholds, control setpoints, alarm limits or equipment
performance specifications.

The exact installed arrangement and functional relationship between
the water-vacuum equipment, ejector stages, motive-steam supplies,
condensers and process vessels remain DOCUMENT_PENDING.

The terms "first injector", "second injector", "Booster Steam 1" and
"Booster Steam 2" must not be used to create equipment register IDs
or infer installed equipment details until the plant arrangement
has been verified.

#### 12.4.6 Vacuum Pressure Pull-Down

**Calculation ID: CALC-VAC-001**

Purpose:

Calculate the change in absolute pressure between two recorded
measurements during a defined vacuum pull-down period.

Calculation:

Pressure reduction (pressure units) = Initial absolute pressure
− Final absolute pressure

Where:

- Initial absolute pressure is the recorded absolute pressure at the
  beginning of the selected period.
- Final absolute pressure is the recorded absolute pressure at the
  end of the selected period.

A positive result indicates that absolute pressure decreased.
A negative result indicates that absolute pressure increased.

The calculation must use readings from the same measurement boundary
and compatible pressure references.

If the source readings are vacuum-magnitude indications, convert
them to absolute pressure using the applicable atmospheric-pressure
basis before calculating the pressure reduction.

Required inputs:

- Initial pressure and timestamp.
- Final pressure and timestamp.
- Pressure reference and unit.
- Atmospheric-pressure basis where conversion is required.
- Measurement location.
- Instrument identification and data-quality status.

Missing, invalid or incompatible pressure inputs must result in
NOT_EVALUATED rather than an assumed value.

#### 12.4.7 Average Vacuum Pull-Down Rate

**Calculation ID: CALC-VAC-002**

Purpose:

Calculate the average absolute-pressure reduction over a defined
pull-down period.

Calculation:

Average pressure-reduction rate =
Pressure reduction / Elapsed time

Where:

Elapsed time = Final timestamp − Initial timestamp.

The result may be expressed in mmHg/min, mbar/min or another
consistent pressure-per-time unit.

The calculation requires:

- Valid initial and final pressure measurements.
- A consistent pressure reference.
- A verified elapsed-time interval.
- A common measurement boundary.
- A positive elapsed time.

This is an average rate over the selected interval. It must not
be interpreted as an instantaneous equipment pumping speed or
a guaranteed vacuum-generation capacity.

Different pull-down periods should not be compared without
considering initial pressure, final pressure, system configuration,
process boundary and relevant operating conditions.

#### 12.4.8 Time to Reach a Defined Vacuum Reference

**Calculation ID: CALC-VAC-003**

Purpose:

Determine the elapsed time between the start of a recorded
pull-down period and the first valid recorded achievement of a
specified pressure reference.

Calculation:

Time to reach reference =
Achievement timestamp − Pull-down start timestamp

The reference pressure must be explicitly identified as either
absolute pressure or positive vacuum magnitude.

The achievement comparison must follow the selected pressure basis:

- For a positive vacuum-magnitude reference, achievement occurs
  when a valid measured vacuum magnitude is greater than or equal
  to the defined reference.
- For an absolute-pressure reference, achievement occurs when a
  valid measured absolute pressure is less than or equal to the
  defined reference.

Where a positive vacuum-magnitude reference is converted from
absolute pressure, the comparison must use a consistent measurement
convention and atmospheric-pressure basis.

The achievement timestamp is the timestamp of the first valid
recorded observation satisfying the defined comparison. It is not
necessarily the exact physical time at which the pressure crossed
the reference between samples.

A single valid observation satisfying the defined pressure
reference demonstrates that the reference was reached at that
recorded observation. It does not establish that the pressure
was maintained at or beyond the reference for any subsequent
period.

Any future calculation of time maintained at a defined pressure
reference must use a separately documented observation period,
pressure comparison rule, valid sampling coverage and
engineering-approved acceptance basis.

Reporting states:

- ACHIEVED: a valid measurement demonstrates that the defined
  reference was reached.
- NOT_ACHIEVED: the reference was not reached during the observed
  period.
- INCOMPLETE: the observation period ended before achievement could
  be established.
- NOT_EVALUATED: required data or measurement validity is unavailable.

The calculation must not infer an achievement timestamp between
widely spaced samples unless a separately documented interpolation
method is justified.

#### 12.4.9 Pressure Response During Ejector Introduction

**Calculation ID: CALC-VAC-004**

Purpose:

Record and evaluate pressure changes associated with the reported
introduction of vacuum-generation stages.

The monitoring record may include:

- Pressure immediately before a reported stage introduction.
- Pressure immediately after the reported stage introduction.
- Timestamp of the event.
- Stage or equipment status as recorded.
- Motive-steam supply status, where instrumented and verified.
- Relevant condenser and cooling-water status, where available.
- Measurement location and data-quality status.

Where comparable pressure measurements are available:

Pressure response =
Absolute pressure before event − Absolute pressure after event

A positive value indicates a reduction in absolute pressure across
the selected observation interval.

The calculation records an observed pressure response. It does not
prove that a particular ejector stage alone caused the pressure
change.

Other operating changes, measurement delays, system configuration,
leakage, condenser conditions and simultaneous equipment operation
may influence the observed response.

Stage-specific performance attribution requires verified equipment
configuration and suitable supporting measurements.

#### 12.4.10 Continuous Vacuum Operation During Production

**Calculation ID: CALC-VAC-005**

Purpose:

Calculate the proportion of a defined production period during
which the reported water-vacuum equipment is recorded as running.

Calculation:

Water-vacuum running-time coverage (%) =
(Verified water-vacuum running hours during production
/ Production hours) × 100

The calculation requires compatible time intervals and verified
running-status data.

The reporting boundary must identify:

- Production start and end timestamps.
- Total production-period hours.
- Water-vacuum running-status source.
- Running-status data interval.
- Valid status-observation hours.
- Verified running hours.
- Missing or invalid status periods.
- Treatment of production interruptions.
- Treatment of overlapping or duplicated records.

The full production-period running-time coverage percentage may
be reported only when valid running-status observations cover the
entire defined production period.

Where status observations cover only part of the production period:

- Report valid status-observation hours separately.
- Report verified running hours within those valid observations.
- Report missing or invalid status hours separately.
- Do not treat missing status hours as running or stopped.
- Do not present the observed running fraction as full-period
  running-time coverage.

A separate observed-status running fraction may be calculated as:

Observed-status running fraction (%) =
(Verified running hours within valid status observations
/ Valid status-observation hours) × 100

This supplementary fraction describes only the periods with
valid status data. It does not represent full production-period
running-time coverage.

Running hours must not be double-counted.

If status data are incomplete, the missing period must be reported.
It must not automatically be treated as either running or stopped.

A recorded running status demonstrates only the reported equipment
status. It does not independently establish effective vacuum duty,
adequate air removal, equipment performance or satisfactory process
conditions.

The operator's report that the water-vacuum system remains running
throughout production is USER_REPORTED. Actual running-hour
performance remains subject to instrument and operating-record
verification.

#### 12.4.11 Vacuum Stability During Production

**Calculation ID: CALC-VAC-006**

Purpose:

Summarise absolute-pressure behaviour over a defined production
observation period.

For a valid set of pressure measurements from the same measurement
boundary, report:

- Minimum absolute pressure.
- Maximum absolute pressure.
- Average absolute pressure.
- Absolute-pressure range.
- Number of valid observations.
- Number and duration of missing-data periods.
- Relevant recorded equipment-status events.

Calculation:

Absolute-pressure range =
Maximum absolute pressure − Minimum absolute pressure

The average-pressure calculation must identify its averaging
method and sampling basis.

For equally spaced valid observations, an arithmetic average may
be reported:

Arithmetic average absolute pressure =
Sum of valid absolute-pressure observations
/ Number of valid observations

For irregularly spaced observations, a time-weighted average may
be calculated using trapezoidal integration over valid adjacent
observations:

Time-weighted average absolute pressure =
Sum of [((P_i + P_(i+1)) / 2) × Delta_t_i]
/ Sum of valid Delta_t_i

Where:

- P_i and P_(i+1) are consecutive valid absolute-pressure readings.
- Delta_t_i is the elapsed time between those readings.
- Only valid adjacent observation intervals are included.

If no valid adjacent observation interval is available, or the
total valid elapsed time is zero, the time-weighted average must
be reported as NOT_EVALUATED. The calculation must not divide
by zero or produce an average from insufficient valid data.

The selected method must be documented with the result.

A maximum acceptable sampling gap and interval-validity rule must
be defined for the monitoring application before time-weighted
averages are calculated. Intervals exceeding that rule must be
excluded and reported as missing or invalid observation periods.

The calculation must not silently interpolate missing measurements
or bridge long data gaps. Trapezoidal integration is a numerical
approximation between valid observations; it does not establish
the actual pressure trajectory between measurements.

Where only partial observation coverage is available, report the
valid observation duration and missing duration alongside the
calculated average. Do not present a partial-period average as
representative of the entire production observation period without
an explicitly justified basis.

The pressure range is a descriptive statistic. It is not an approved
vacuum stability tolerance, alarm band or process acceptance criterion.

Any future assessment of pressure stability must define the process
boundary, operating period, data quality and engineering-approved
acceptance basis separately.

#### 12.4.12 Denominator, Time and Data-Quality Safeguards

All vacuum calculations must identify their reporting period and
denominator.

The following safeguards apply:

1. Pressure values must use consistent units and references.
2. Gauge pressure, absolute pressure and vacuum magnitude must not
   be mixed without documented conversion.
3. Atmospheric pressure must be identified where required for
   conversion.
4. Measurements must be associated with their actual measurement
   locations.
5. Initial and final timestamps must use a consistent time basis.
6. Elapsed time must be positive and must reflect the selected
   observation period.
7. Missing measurements must not be replaced with zero.
8. Invalid or unverified instrument readings must be identified.
9. Duplicate observations must not be counted more than once.
10. Irregular sampling intervals must be disclosed.
11. Equipment running status must not be substituted for verified
    process performance.
12. A calculated result must not be presented as a direct measurement.
13. Calculations must not combine different operating boundaries
    without a documented engineering basis.

Input classifications must follow the document's established
classification framework, including MEASURED, CALCULATED,
USER_REPORTED, DOCUMENT_PENDING and FIELD_VERIFIED.

#### 12.4.13 Vacuum Calculation Validation Requirements

Before vacuum calculations are used for engineering assessment,
the following information requires verification:

- Installed vacuum-generation equipment and equipment tags.
- Actual relationship between the water-vacuum equipment and
  steam-ejector stages.
- Number and arrangement of installed ejector stages.
- Motive-steam supply arrangement and available measurements.
- Condenser type, arrangement and relevant operating measurements.
- Process vessels and headers served by the vacuum system.
- Pressure measurement locations and instrument types.
- Instrument ranges, units and calibration status.
- Atmospheric-pressure reference or suitable local measurement.
- Available historical pressure and equipment-status records.
- Production-period definition and timestamp quality.
- The meaning and use of the plant's local terms for vacuum equipment.

No vacuum operating limit, alarm threshold, approved setpoint,
equipment capacity or guaranteed pull-down time is established
by this section.

All calculations remain preliminary and read-only until their
inputs, measurement boundaries, equipment configuration and
engineering basis have been verified and appropriately approved.
