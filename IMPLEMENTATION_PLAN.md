# Implementation and Research Plan

## Product decisions
- Brand: Naija Presidential Audition 2027.
- No login, accounts or persistent user profiles.
- Cover every named presidential candidate on the official list reviewed for the 7 December 2026 snapshot.
- Synthetic representations must be clearly labelled; do not fabricate quotations, policy positions or cloned voices.
- Facts should cite their source, date, source type, relevant time period and editorial status.

## Research methodology
Use INEC, courts, Gazette, legislature records, budgets, audits, NBS, DMO, CBN and other primary datasets first. Supplement with independent academic work and reputable reporting. Campaign sources demonstrate what a campaign claims, not independent proof of delivery.

For every former office-holder, record biography, office timeline, budgets, policy implementation, audit/procurement records, relevant indicators before/during/after tenure, manifestos, legal outcomes and right-of-reply notes. For comparisons, retain definitions, units, geographic coverage and base periods; do not attribute outcomes without causal evidence. Allegations must be distinguished from court findings.

## Current milestone
Responsive static site, candidate directory and filtering, candidate profile modal, sourced DMO state/FCT domestic-debt explorer, speech-to-text input where supported, browser text-to-speech for disclosures, source registry and research backlog.

## Limitations
The site is a prototype. Some candidate profiles have partial sourced summaries; others only have verified listing information. There is no production AI provider, backend, database or generated candidate voice. Debt figures are domestic debt context only, not a full tenure performance assessment. Recheck official INEC sources immediately before launch.

## Official starting sources
- INEC final presidential candidate list, 31 October 2026: https://www.inecnigeria.org/documents/uploads/2026/10/b5af9099-864c-4d5e-924d-e1a2c771c529-final-list-presidential.pdf
- INEC election calendar: https://www.inecnigeria.org/elections/calendar/
- DMO 2024 Annual Report, Table 10.4: https://dmo.gov.ng/dmo-annual-report-statement-of-accounts/6147-2024-dmo-annual-report-and-statement-of-accounts/file
- NBS labour-force microdata catalogue: https://microdata.nigerianstat.gov.ng/index.php/catalog/152/variable/V3
- Budget Office quarterly implementation reports: https://budgetoffice.gov.ng/index.php/resources/internal-resources/reports/quarterly-budget-implementation/quarterly-budget-implementation-reports
- World Bank Nigeria overview: https://www.worldbank.org/ext/en/country/nigeria

## Future milestones
1. Complete independently reviewed dossiers for every candidate.
2. Create structured claims, office timelines, manifestos, citations and legal-outcome records.
3. Build retrieval-based Q&A that always cites sources and declines to invent an answer.
4. Add comparable indicator views with missing-data and methodology disclosures.
5. Complete accessibility, low-bandwidth, privacy, security, moderation and correction processes.
