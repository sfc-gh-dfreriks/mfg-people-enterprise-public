# People Enterprise — public demo

A static, no-login build of the **People Enterprise** app (manufacturing use case 16), deployed to GitHub Pages:

**https://sfc-gh-dfreriks.github.io/mfg-people-enterprise-public/**

Across every entity and HR system, how does the workforce move, where do attrition and regretted exits concentrate, how long do roles
stay open and what does that cost in overtime, how is pay positioned against ranges and between women and men, where do sickness and
engagement warn early, where will retirements hit, and who does payroll still pay after they have left? The live version runs on
Snowflake (dbt on Snowflake, dynamic tables, a semantic view and a Cortex Agent). This site is a read-only snapshot of it. **All data is
synthetic.**

## Landscape

Apex Flow Technologies, five company codes, group currency USD, about 4,000 employees. Two HR landscapes feed one canonical model; each
SAP slot can be switched between SAP ECC, SAP S/4HANA and SAP Business Data Cloud.

| Slot | In this snapshot | Company codes | Main tables |
|---|---|---|---|
| SAP A | SAP HCM on ECC 6.0 of the acquired Fortaleza group | BR01 Campinas (BRL), CA01 Toronto (CAD) | PA0000 / PA0001 / PA0002 / PA0007 / PA0008, PA2001, HRP1000 / HRP1001 / HRP1008, T710, HRPY_RGDIR + payroll RT |
| SAP B | SuccessFactors Employee Central via SAP BDC data products | US01 Houston (USD), DE01 Stuttgart (EUR), MX01 Monterrey (MXN) | LegalEntity, Department, PerPersonal, EmpJob, EmpCompensation, PayRange, JobRequisition, PerformanceRating, LearningAssignment |

**Augmentation sources** (vendor examples; every feed is synthetic): a payroll provider (ADP style) and time and attendance (UKG style) for
the group, applicant tracking (Greenhouse style) for the acquired entities, an engagement survey (Qualtrics style) and FX rates.

## Pages

Executive Overview, Headcount & Movements, Attrition, Recruiting, Labour Cost & Overtime, Compensation, Pay Equity, Absence, Engagement,
Talent & Performance, Learning & Compliance, Retirement Risk, Payroll Audit, plus Data Sources, Field Mapping, SAP Metadata, Sources &
Lineage, Pipeline in 3D and Ask Cortex (pre-generated answers).

## What the data shows (headcount at 31 Oct 2026, flows over the last 12 months)

- MX01 production loses about 31% of its people a year, after manager-support scores fell from 66% to 48% in the October 2025 survey.
- DE01 pays women about 8% less than men in the same grade (under 2% elsewhere).
- US01 production overtime runs at about 16% of base pay while its production roles take over 100 days to fill.
- CA01 takes twice as long as the other entities to fill a role.
- BR01 is paid at a median 92% of range midpoint, against 104-106% elsewhere.
- 57% of US01 engineering's voluntary leavers were rated 4 or 5.
- 40% of DE01 maintenance is 58 or older.
- The payroll provider paid 33 MX01 leavers after their termination date: about USD 224K.

In this static build, filters, Apply (dbt rebuild) and free-text Cortex questions are disabled; every page and the suggested questions work.
