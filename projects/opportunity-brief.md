# Opportunity Brief

**A standalone service for vetted opportunity snapshots.**

Opportunity Brief is a private briefing service separated from the interactive CareerCoach app. Its documented deployment uses a dedicated local service with its own records, ranking process and website.

## The problem

Unattended collection should not depend on keeping a desktop app open or letting two processes write the same application database. A daily brief also needs to distinguish no qualifying results from an incomplete source run.

## Engineering focus

The design gives the worker its own database and source receipts, then produces immutable snapshots for presentation. Source availability and refresh state accompany results. Optional sources can report a login requirement rather than silently pretending they completed.

## Recorded state

The README documents an installed service independent of CareerCoach. Its current service health and schedule were not exercised for this portfolio. This is a project case study, not an invitation to the private service or a public collection of job-search preferences.

No account sessions, rankings, application records, real opportunity snapshots, server addresses or machine configuration are included.

[Back to the full catalog](../README.md)
