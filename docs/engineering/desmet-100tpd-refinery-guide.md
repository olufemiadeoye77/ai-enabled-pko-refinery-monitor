# Desmet 100 MT/day Edible Oil Refinery
## Preliminary Process Engineering, Equipment and AI Monitoring Guide

**Project:** AI-Enabled PKO Refinery Monitoring and OT Security Platform
**Reference capacity:** 100 metric tonnes per day
**Technology reference:** Desmet edible-oil refining technology
**Document status:** Preliminary engineering guide — subject to plant verification
**Monitoring philosophy:** Read-only process monitoring; no autonomous process control

---

## 1. Purpose and scope

This guide establishes an engineering foundation for representing and monitoring a 100 MT/day Desmet edible-oil refinery.

It covers:

- Chemical and physical refining.
- Crude-oil conditioning and degumming.
- Neutralization, bleaching and filtration.
- Deodorization and fatty-acid distillate recovery.
- Process monitoring and quality indicators.
- Equipment and instrumentation identification.
- Process data, mass balance and performance calculations.
- OT security and AI monitoring requirements.

The guide is intended to support an engineering-led digital monitoring platform. It does not authorize changes to plant operating procedures or equipment settings.

### 1.1 Evidence classification

Every process detail in the project must be assigned an evidence status.

| Status | Meaning |
|---|---|
| USER_REPORTED | Information supplied by the plant representative |
| DOCUMENT_PENDING | Requires confirmation from plant documentation |
| DESIGN_REFERENCE | General industry or vendor technology reference |
| ENGINEERING_ASSUMPTION | Temporary assumption for project development |
| DOCUMENT_VERIFIED | Confirmed by an approved plant document |
| FIELD_VERIFIED | Confirmed against installed equipment |
| APPROVED_FOR_MONITORING | Approved for use in the monitoring system |

A user-reported equipment arrangement must not automatically become a field-verified fact.

---

## 2. Plant design basis

| Parameter | Preliminary design basis |
|---|---|
| Manufacturer/technology | Desmet |
| Nominal capacity | 100 MT/day |
| Theoretical average feed rate | 4.167 MT/hour |
| Refining routes | Chemical and physical |
| Configuration | Flexible refining arrangement, as reported |
| Feedstocks | PKO, palm oil, soybean oil and cottonseed oil |
| Product | Refined edible oil |
| Monitoring architecture | Read-only |
| Data sources | To be identified from plant instrumentation and approved records |

**Capacity calculation**

100 MT/day ÷ 24 hours = 4.167 MT/hour.

This is a theoretical continuous average, not a verified instantaneous operating rate. Actual production depends on operating hours, feedstock, product specification, equipment availability and process losses.

The capacity basis must also be confirmed as crude-oil feed capacity rather than finished refined-oil production capacity.

---

## 3. Understanding the two refining routes

The principal distinction between chemical and physical refining is how free fatty acids (FFA) are removed.

### 3.1 Chemical refining

Chemical refining uses caustic soda (NaOH) to neutralize free fatty acids.

The reaction produces soap, which is separated from the oil, normally using a centrifuge.

Typical process sequence:

Crude oil → Degumming/acid conditioning → Caustic neutralization → Soapstock separation → Washing → Drying → Bleaching → Filtration → Deodorization → Refined oil.

Chemical refining is commonly used for soybean and other soft oils that require effective removal of phosphatides and free fatty acids.

### 3.2 Physical refining

Physical refining removes free fatty acids primarily through steam stripping during high-temperature deodorization under vacuum.

Typical process sequence:

Crude oil → Acid degumming/conditioning → Vacuum drying → Bleaching → Filtration → Physical deacidification/deodorization → Cooling → Refined oil.

Physical refining is commonly applied to palm oil, palm kernel oil and coconut oil, subject to adequate feed preparation and low residual phosphorus and other impurities.

### 3.3 Important distinction

Physical refining does not normally have the caustic neutralization and soapstock-separation stage used in conventional chemical refining.

Do not model the two routes as identical processes with only different chemical dosing.

---

## 4. Common crude-oil reception and conditioning

The crude-oil reception section supplies oil to the selected refining route.

Potential equipment includes:

- Crude-oil storage tanks.
- Transfer pumps.
- Strainers or filters.
- Flow measurement.
- Heating equipment.
- Conditioning or acid-treatment tank.
- Agitator.
- Chemical dosing equipment.

The actual equipment arrangement must be confirmed against the plant PFD and equipment list.

### 4.1 Acid conditioning

In the arrangement described by the plant representative, oil enters a common conditioning tank.

The operation includes:

1. Receiving crude oil.
2. Starting agitation.
3. Introducing phosphoric acid according to the applicable process recipe.
4. Heating the oil to approximately 80°C, as reported.
5. Allowing the required mixing and reaction time.
6. Transferring the conditioned oil to the appropriate downstream section.

The acid treatment helps convert non-hydratable phosphatides into forms that can be removed during subsequent separation or treatment.

The actual acid concentration, dosing rate, reaction time and temperature must be confirmed from approved plant documentation.

### 4.2 Important monitoring variables

| Variable | Purpose |
|---|---|
| Crude-oil flow | Feed throughput |
| Oil temperature | Conditioning performance |
| Tank level | Inventory monitoring |
| Agitator status | Mixing availability |
| Acid dosing rate | Chemical consumption |
| Acid tank level | Chemical inventory |
| Conditioning time | Process consistency |
| Residual phosphorus | Degumming effectiveness |

### 4.3 Flexible routing

Where the same refinery handles different oils and refining routes, the digital system must identify the selected process route.

A PKO physical-refining batch must not be evaluated using the same process expectations as a soybean chemical-refining batch.

The actual bypasses, transfer lines and routing valves must be established from the plant drawings.

---

## 5. Chemical refining process

### 5.1 Caustic dosing and neutralization

After the acid-conditioning operation, oil intended for chemical refining receives caustic soda.

**Critical engineering requirement:** Caustic dosing must be downstream of the phosphoric-acid conditioning operation.

Introducing NaOH into the same acid-conditioning tank would consume acid, increase chemical consumption and create additional neutralization salts. The actual injection location must be confirmed from the plant P&ID.

The process normally involves:

1. Conditioned oil transfer.
2. Controlled caustic soda dosing.
3. Intensive mixing.
4. Neutralization reaction.
5. Retention, where applicable.
6. Centrifugal separation.

The caustic dosage depends on oil FFA, caustic concentration, residual acidity and the validated process recipe.

### 5.2 Neutralization equipment

Potential equipment includes:

- Caustic preparation tank.
- Caustic storage tank.
- Dosing pump.
- Oil flowmeter.
- Static or high-shear mixer.
- Neutralization vessel.
- Retention vessel.
- Primary separator or disc-stack centrifuge.

### 5.3 Soapstock separation

The neutralization reaction produces soapstock.

A centrifugal separator separates the heavier soapstock phase from the neutralized oil.

Potential monitoring variables:

- Oil feed flow.
- Separator operating status.
- Separator feed temperature.
- Soapstock discharge.
- Oil outlet condition.
- Separator vibration, where instrumented.
- Separator differential pressure, where available.

Soapstock quantity and oil loss should be assessed using measured plant data rather than assumed percentages.

### 5.4 Washing and drying

Depending on the plant configuration, neutralized oil may undergo water washing to remove residual soap and other water-soluble impurities.

The washed oil is then dried, often under vacuum, before bleaching.

Potential equipment:

- Washing-water tank and pump.
- Mixer.
- Wash centrifuge.
- Vacuum dryer.
- Vacuum system.
- Heating equipment.

Potential monitoring variables:

- Wash-water flow.
- Oil temperature.
- Wash-water temperature.
- Centrifuge operating status.
- Residual soap.
- Oil moisture.
- Dryer vacuum pressure.

The number of washing stages and the actual operating conditions remain to be verified.

---

## 6. Physical refining process

### 6.1 Physical-refining pretreatment

The physical route requires effective removal of phospholipids, trace metals and other impurities before high-temperature deodorization.

The process arrangement reported for the plant includes acid conditioning followed by a bleaching and filtration section.

A typical reference sequence is:

Conditioned oil → Vacuum deaeration/drying → Bleaching-earth dosing → Vacuum bleaching → Pressure-leaf filtration → Polishing filtration → Bleached-oil buffer → Deodorizer feed heating.

### 6.2 Vacuum deaeration and drying

The purpose is to reduce air and moisture in the oil before further heating and bleaching.

Potential monitoring variables:

- Oil inlet temperature.
- Oil outlet temperature.
- Vacuum pressure.
- Oil flow.
- Moisture content.
- Vessel level.

### 6.3 Bleaching-earth preparation and dosing

Bleaching earth is added to remove pigments and other impurities.

The quantity required depends on:

- Feedstock type.
- Crude-oil colour.
- Phosphorus.
- Iron and other trace metals.
- Oxidation condition.
- Final product specification.

Potential equipment:

- Bleaching-earth storage.
- Earth preparation or dosing system.
- Feeding screw or dosing device.
- Slurry preparation equipment, where applicable.
- Oil mixing system.

Monitoring variables:

- Earth consumption.
- Oil flow.
- Earth-to-oil ratio.
- Dosing equipment status.
- Earth inventory.

The dosing rate must be evaluated against the applicable feedstock and validated product specification.

### 6.4 Vacuum bleaching

The bleaching section provides the required contact between oil and bleaching earth under controlled conditions.

A Desmet reference installation may use continuous or batch bleaching technology. A Sparbleach-type arrangement is one possible reference, not a confirmed description of the installed equipment.

Potential monitoring variables:

- Bleacher temperature.
- Vacuum pressure.
- Oil level.
- Oil flow.
- Agitator status.
- Residence time.
- Bleaching-earth consumption.
- Steam consumption, where applicable.

### 6.5 Pressure-leaf filtration

Spent bleaching earth must be separated from the bleached oil.

Potential equipment:

- Hermetic pressure-leaf filter.
- Filter pump.
- Filter inlet and outlet pressure instruments.
- Filter cake discharge arrangement.
- Cake drying or blow-down system, where installed.

Important monitoring variables:

- Filter inlet pressure.
- Filter outlet pressure.
- Differential pressure.
- Oil flow.
- Filtration duration.
- Filter cycle count.
- Filter cake quantity, where measured.

Differential pressure can help identify filter loading or developing restrictions. It must be interpreted alongside oil flow and the filter operating cycle.

### 6.6 Polishing filtration

A polishing filter may be installed downstream to capture remaining suspended particles before the oil enters the next process stage.

Monitoring variables include:

- Inlet pressure.
- Outlet pressure.
- Differential pressure.
- Oil flow.
- Filter change or cleaning history.

### 6.7 Bleached-oil buffer and deodorizer feed heating

Filtered oil may enter a buffer tank before being heated for deodorization.

The heat-recovery arrangement may include oil-to-oil heat exchangers and final heating equipment.

Monitoring variables include:

- Buffer tank level.
- Feed-oil flow.
- Feed temperature.
- Heat-exchanger inlet and outlet temperatures.
- Heating-medium flow and pressure.
- Temperature approach across the heat exchanger.

---

## 7. Deodorization and physical deacidification

Deodorization is a critical stage in both refining routes.

In physical refining, it is also the principal stage for removing free fatty acids.

### 7.1 Main functions

- Remove undesirable odour and flavour compounds.
- Remove residual free fatty acids.
- Reduce volatile impurities.
- Achieve the required refined-oil quality.
- Support the required product stability.

### 7.2 Typical process sections

A continuous deodorization installation may include:

1. Oil deaeration.
2. Heat recovery.
3. Final heating.
4. Deodorization or stripping section.
5. Steam injection.
6. Vacuum generation.
7. Vapour separation and condensation.
8. Oil cooling.
9. Product transfer.

The exact arrangement and number of compartments must be verified against the installed Desmet design.

### 7.3 Critical operating variables

| Variable | Engineering significance |
|---|---|
| Deodorizer temperature | FFA stripping and product quality |
| Vacuum pressure | Stripping efficiency |
| Stripping-steam flow | Removal of volatile components |
| Oil residence time | Treatment effectiveness |
| Oil flow | Throughput |
| Heating-medium conditions | Thermal performance |
| Cooling-water conditions | Product cooling |
| Final oil temperature | Storage readiness |

Deodorization performance depends on the combined effect of temperature, pressure, residence time and stripping-steam quantity. These variables must not be assessed independently.

No generic temperature, vacuum or steam-flow value in this guide should be adopted as the operating setpoint for the plant.

### 7.4 Fatty-acid distillate recovery

During physical refining, stripped free fatty acids are condensed and recovered as a distillate, commonly called palm fatty acid distillate (PFAD) when processing palm-based oils.

Monitoring variables may include:

- Distillate flow.
- Distillate tank level.
- Distillate temperature.
- Distillate production rate.
- Feed-oil FFA.
- Finished-oil FFA.

The system should distinguish between actual recovered distillate and calculated estimates.

### 7.5 Finished-oil cooling and storage

After deodorization, oil is cooled through the installed heat-recovery and cooling system before transfer to finished-oil storage.

Monitoring variables:

- Oil outlet temperature.
- Cooling-water temperature.
- Cooling-water flow.
- Product flow.
- Storage-tank level.
- Finished-oil quality results.

---

## 8. Feedstock-specific process considerations

Different oils must not automatically share the same process recipes.

| Feedstock | Typical refining consideration |
|---|---|
| PKO | Physical refining is commonly used; feedstock quality and pretreatment are important |
| Palm oil | Physical refining is widely used; oxidation, phosphorus and contaminant control matter |
| Soybean oil | Chemical refining is common; phosphatide removal is important |
| Cottonseed oil | Refining requirements depend on crude quality, gossypol and other impurities |

These are general industry tendencies, not fixed plant routing instructions.

The actual refinery recipe must be selected from the approved plant process documentation and quality requirements.

---

## 9. Product quality monitoring

The monitoring system should connect process conditions to laboratory and product-quality results.

Potential quality parameters include:

| Quality parameter | Monitoring purpose |
|---|---|
| Free fatty acid (FFA) | Deacidification effectiveness |
| Moisture | Drying and storage quality |
| Phosphorus | Degumming effectiveness |
| Colour | Bleaching and final product quality |
| Peroxide value | Oxidation condition |
| Soap content | Chemical-refining performance |
| Insoluble impurities | Filtration performance |
| Iron and copper | Trace-metal contamination |
| Odour and flavour | Deodorization performance |

Additional contaminant indicators, including 3-MCPD esters and glycidyl esters, may be relevant depending on feedstock, process conditions, customer requirements and applicable regulations.

Laboratory results should retain their sampling time, sample identification, analytical method, units and approval status.

The AI monitoring system must not infer laboratory quality results from process temperature or pressure alone.

---

## 10. Utilities and energy monitoring

The refinery's energy performance depends on the interaction of steam, electricity, water, cooling and vacuum systems.

Potential utility sections:

- Boiler and steam distribution.
- Heating-medium system.
- Cooling-water system.
- Vacuum generation.
- Compressed air.
- Electrical distribution.
- Process-water supply.

Potential monitoring variables:

| Utility | Potential indicators |
|---|---|
| Steam | Pressure, flow, temperature |
| Electricity | kW, kWh, current, voltage |
| Cooling water | Supply and return temperature, flow |
| Vacuum | Pressure and equipment status |
| Compressed air | Pressure and consumption |
| Process water | Flow and consumption |

Energy indicators can be calculated per tonne of oil processed, provided that the reporting period and measurement boundaries are consistent.

---

## 11. Preliminary equipment register

The following is a template, not a verified list of installed equipment.

| Equipment ID | Equipment description | Process area |
|---|---|---|
| REF-TNK-001 | Crude-oil storage tank | Reception |
| REF-PMP-001 | Crude-oil transfer pump | Reception |
| REF-TNK-002 | Acid-conditioning tank | Conditioning |
| REF-AGT-001 | Conditioning-tank agitator | Conditioning |
| REF-DOS-001 | Acid dosing system | Conditioning |
| REF-DOS-002 | Caustic dosing system | Chemical route |
| REF-MIX-001 | Neutralization mixer | Chemical route |
| REF-CEN-001 | Primary separator | Chemical route |
| REF-CEN-002 | Washing separator | Chemical route |
| REF-DRY-001 | Vacuum dryer | Chemical route |
| REF-BLE-001 | Bleaching vessel | Bleaching |
| REF-FLT-001 | Pressure-leaf filter | Filtration |
| REF-FLT-002 | Polishing filter | Filtration |
| REF-HEX-001 | Heat exchanger | Heating |
| REF-DEO-001 | Deodorizer | Deodorization |
| REF-VAC-001 | Vacuum system | Deodorization |
| REF-CND-001 | Vapour condenser | Deodorization |
| REF-TNK-003 | Fatty-acid distillate tank | Recovery |
| REF-TNK-004 | Finished-oil storage tank | Storage |

Equipment identifiers above are project placeholders. They are not claimed to be Desmet's actual tag numbers or the plant's installed equipment IDs.

---

## 12. Instrumentation and monitoring architecture

The project should maintain separate registers for:

1. Equipment IDs.
2. Process variables.
3. Instrument tags.
4. Data-source identifiers.
5. Calculated indicators.

These identifiers must not be treated as interchangeable.

Potential measurement types include:

| Instrument type | Measurement |
|---|---|
| FT | Flow |
| TT | Temperature |
| PT | Pressure |
| LT | Level |
| AT | Analytical measurement |
| PG | Pressure gauge |
| MT | Moisture measurement, if applicable |
| ET | Electrical measurement |

Actual plant tag numbers must be copied from the approved P&IDs or verified instrument register.

The digital platform should capture:

- Tag identifier.
- Measurement name.
- Engineering unit.
- Equipment association.
- Process area.
- Timestamp.
- Data source.
- Quality status.
- Verification status.

---

## 13. Preliminary process calculations

Calculations should only be implemented after confirming their input measurements, units and process boundaries.

### 13.1 Theoretical hourly feed rate

\[
Q=\frac{100}{24}=4.167\text{ MT/h}
\]

This represents the nominal 24-hour average, not measured throughput.

### 13.2 Oil throughput

\[
\text{Oil throughput (MT)}
=
\frac{\text{Oil mass (kg)}}{1000}
\]

### 13.3 Chemical consumption per tonne

\[
\text{Chemical consumption (kg/MT)}
=
\frac{\text{Chemical consumption (kg)}}
{\text{Oil feed (MT)}}
\]

### 13.4 Bleaching-earth consumption

\[
\text{Earth consumption (kg/MT)}
=
\frac{\text{Earth consumed (kg)}}
{\text{Oil processed (MT)}}
\]

### 13.5 Finished-oil recovery

\[
\text{Oil recovery (\%)}
=
\frac{\text{Finished oil mass}}
{\text{Crude oil feed mass}}
\times100
\]

The feed and finished-oil quantities must use the same defined reporting period and consistent mass basis.

### 13.6 Cooling-water temperature rise

\[
\Delta T =
T_{\text{return}}-T_{\text{supply}}
\]

This is a temperature-difference indicator, not a direct measurement of cooling duty.

### 13.7 Filter differential pressure

\[
\Delta P =
P_{\text{inlet}}-P_{\text{outlet}}
\]

The result should be interpreted with flow, filter cycle and operating status.

---

## 14. AI-enabled process monitoring

The initial AI platform should be designed as a read-only decision-support system.

### 14.1 Initial monitoring functions

- Process-variable monitoring.
- Out-of-range detection.
- Missing-data detection.
- Instrument-quality checks.
- Process trend analysis.
- Production and utility reporting.
- Chemical consumption analysis.
- Filter performance monitoring.
- Deodorization performance indicators.
- Laboratory and process-data correlation.
- OT event correlation.

### 14.2 Example monitoring alerts

| Condition | Potential monitoring message |
|---|---|
| Conditioning temperature below approved recipe range | Conditioning temperature review |
| Acid consumption rises per tonne | Acid consumption deviation |
| Caustic consumption rises per tonne | Neutralization consumption review |
| Filter differential pressure increases | Filter loading review |
| Deodorizer vacuum deteriorates | Vacuum performance review |
| Finished-oil FFA exceeds product specification | Product quality review |
| Cooling-water return temperature rises | Cooling performance review |
| Process flow is zero while equipment is reported running | Instrument or operating-state inconsistency |

Alert thresholds must be established from verified process specifications, operating history and approved engineering review.

### 14.3 AI limitations

The system may identify unusual patterns and recommend engineering investigation.

It must not:

- Claim an instrument failure without supporting evidence.
- Confirm a cyberattack from one unusual process measurement.
- Change PLC or DCS setpoints.
- Start or stop pumps, agitators or centrifuges.
- Change chemical dosing.
- Intervene in safety instrumented systems.
- Replace operator or process-engineer decisions.

---

## 15. OT cybersecurity requirements

The refinery monitoring platform must preserve the separation between operational technology and the monitoring environment.

Core principles:

- Read-only data access.
- No direct control commands.
- No PLC or DCS write permissions.
- Approved data interfaces.
- Network segmentation.
- Least-privilege access.
- Authentication and access logging.
- Secure data transmission.
- Time synchronization.
- Backup and recovery.
- Audit trails.

Potential OT security monitoring sources include:

- Firewall logs.
- Engineering workstation events.
- Historian access logs.
- Server authentication events.
- Network connection records.
- PLC/DCS configuration-change records, where authorized and available.

Cybersecurity events must be correlated with process events before drawing conclusions.

---

## 16. Plant documentation required for verification

The following documentation should be obtained, where available.

| Priority | Document | Why it is needed |
|---|---|---|
| 1 | Process Flow Diagram (PFD) | Establishes actual process sequence |
| 2 | Piping and Instrumentation Diagrams (P&IDs) | Identifies equipment, valves and instruments |
| 3 | Equipment list | Establishes installed equipment |
| 4 | Instrument index | Establishes actual tag numbers |
| 5 | Desmet operating manual | Confirms equipment-specific operating principles |
| 6 | Equipment datasheets | Confirms ratings and design limits |
| 7 | Process design basis | Confirms design conditions |
| 8 | Laboratory specifications | Establishes quality requirements |
| 9 | Operating procedures | Establishes approved operating practices |
| 10 | Electrical and control architecture | Supports OT monitoring design |

The installed equipment arrangement, capacities, temperature limits, vacuum limits, flow rates and alarm thresholds must be verified before they are used as plant-specific monitoring rules.

---

## 17. Project development stages

### Stage 1 — Plant process documentation

- Confirm actual Desmet process configuration.
- Obtain PFD and P&IDs.
- Confirm crude-oil and finished-oil capacity basis.
- Identify chemical and physical refining routes.

### Stage 2 — Equipment and instrumentation model

- Develop the equipment register.
- Develop the process-variable dictionary.
- Record installed instrument tags.
- Establish equipment-to-tag relationships.

### Stage 3 — Process calculations

- Establish mass-balance boundaries.
- Define throughput calculations.
- Define chemical and earth consumption indicators.
- Define energy and utility indicators.
- Validate calculation inputs and units.

### Stage 4 — Synthetic monitoring data

- Create realistic synthetic refinery telemetry.
- Label synthetic data clearly.
- Validate data schemas.
- Test missing, invalid and abnormal measurements.

### Stage 5 — Monitoring and analytics

- Implement process monitoring.
- Add anomaly detection.
- Add production reporting.
- Add laboratory-data correlation.
- Add OT security event correlation.

### Stage 6 — Verification and portfolio publication

- Test the complete system.
- Document limitations.
- Review cybersecurity boundaries.
- Publish the project and engineering documentation on GitHub.

---

## 18. Important engineering references

1. Desmet — Oils & Fats Refining: https://www.desmet.com/en/food/oils-fats-refining
2. AOCS — Oil Refining: https://www.aocs.org/resource/oil-refining/
3. AOCS — Deodorization: https://www.aocs.org/resource/deodorization/
4. IFC — Environmental, Health and Safety Guidelines for Vegetable Oil Production and Processing: https://www.ifc.org/content/dam/ifc/doc/2010/2015-vegetable-oil-processing-ehs-guidelines-en.pdf

These references explain general industry principles. They do not establish the as-built configuration of this particular 100 MT/day refinery.

---

## 19. Document conclusion

This guide establishes the preliminary engineering foundation for an AI-enabled monitoring and OT security platform for a Desmet 100 MT/day edible-oil refinery.

The project will use the actual plant configuration as the final engineering reference.

All equipment, instrument tags, process limits, operating recipes and performance calculations must be verified before being represented as approved plant data.

**Final design principle:**

Build the digital refinery around the real refinery—not around assumptions about what a typical refinery should contain.
