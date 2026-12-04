# AI-Enabled Desmet 100 MT/Day Refinery Monitoring and OT Security Platform

## 1. Project Overview

An engineering-led, read-only industrial process monitoring and defensive Operational Technology (OT) cybersecurity project for a Desmet edible-oil refinery.

The project establishes an engineering and data foundation for monitoring refinery operations, process measurements, equipment performance, product quality, energy consumption and future OT cybersecurity integration.

The refinery has a reported nominal capacity of 100 metric tonnes per day.

## 2. Preliminary Plant Design Basis

| Parameter | Preliminary information |
|---|---|
| Refinery technology | Desmet |
| Nominal capacity | 100 MT/day |
| Theoretical average feed rate | 4.167 MT/hour |
| Refining routes | Chemical and physical |
| Configuration | Flexible refining arrangement, as reported |
| Feedstocks | PKO, palm oil, soybean oil and cottonseed oil |
| Monitoring architecture | Read-only |

The capacity basis, actual process configuration, installed equipment and instrumentation remain subject to verification against approved plant documentation.

## 3. Initial Process Scope

The proposed monitoring scope includes:

- Crude-oil reception and conditioning.
- Acid conditioning and degumming.
- Chemical neutralization.
- Soapstock separation and oil washing.
- Vacuum drying.
- Bleaching and filtration.
- Physical deacidification and deodorization.
- Fatty-acid distillate recovery.
- Finished-oil cooling and storage.
- Utilities and energy monitoring.
- Refinery quality and performance analysis.

Chemical and physical refining routes will be modelled separately where their process requirements differ.

## 4. Engineering Documentation

The initial engineering documentation includes:

- `docs/engineering/desmet-100tpd-refinery-guide.md`
- `docs/engineering/chemical-refining-process-basis.md`

The Desmet refinery guide establishes the preliminary process, equipment, instrumentation, calculations and monitoring reference.

The chemical refining document describes the preliminary chemical-refining process basis, including acid conditioning, downstream caustic dosing, neutralization, separation, washing and drying.

Further engineering documents will be developed as plant information becomes available.

## 5. Architecture and Operational Boundaries

The platform is intended for read-only monitoring and analysis.

It will not:

- Issue PLC or SCADA control commands.
- Start or stop production equipment.
- Change process operating conditions.
- Intervene in safety instrumented systems.
- Independently diagnose process failures or confirm cyberattacks.

All monitoring outputs are intended to support engineering investigation and operational decision-making.

## 6. Data and Verification Principles

- Actual measurements, calculated values and simulated data will remain explicitly distinguishable.
- Synthetic telemetry will never be represented as real plant data.
- Proposed equipment and instrument identifiers will not be represented as confirmed installed plant tags.
- Engineering calculations will require documented bases, assumptions and validation.
- Plant operating limits will require approved documentation or engineering verification.
- Automated tests and verification evidence will support software development.

Evidence classifications will distinguish user-reported information, engineering assumptions, design references, document-verified information and field-verified information.

## 7. Development Roadmap

1. Establish the preliminary refinery engineering basis.
2. Verify actual process configuration and equipment.
3. Develop the equipment register and process-flow diagrams.
4. Develop the process-variable dictionary and instrumentation model.
5. Establish process calculations and mass-balance boundaries.
6. Generate clearly labelled synthetic refinery telemetry.
7. Implement data-quality checks and process monitoring.
8. Develop AI-assisted anomaly detection and performance reporting.
9. Integrate defensive OT cybersecurity monitoring.
10. Test, document and publish the completed project.

## 8. Relationship to the Extraction Project

This is a separate refinery project.

The existing AI-enabled PKC solvent-extraction monitoring project remains a standalone deliverable.

Any future integration between extraction and refining will be treated as a separately designed development phase.

## 9. Current Development Status

**Initial engineering foundation established.**

The preliminary Desmet 100 MT/day refinery guide and chemical refining process basis have been created.

The next development stage is verification of the actual plant process arrangement, equipment register and instrumentation using available plant documentation.

The project is not yet connected to live plant systems.

---

**Engineering principle:** Build the digital refinery around the verified plant configuration, not around unconfirmed assumptions.
