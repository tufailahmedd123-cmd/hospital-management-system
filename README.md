# CarePulse Hospital Management System

A client-side hospital administration interface prototype written in HTML, CSS and JavaScript with Chart.js, a local seed-data module and browser-local state. It demonstrates how administrative dashboards and reporting workflows could be organized. The repository was originally exported from Google AI Studio.

## Demonstration media

**Educational prototype only; not clinical or production software.** The media below comes from an isolated, locally reviewed copy using fictional aggregate data only; it does not represent a verified live deployment or healthcare operation. The currently public app source is unchanged by this documentation update; never enter real patient records, credentials or personal information.

- [Aggregate dashboard screenshot](docs/media/01-dashboard-aggregate.png)
- [Sample aggregate chart](docs/media/02-dashboard-chart.png)
- [30-second UI and JavaScript walkthrough](docs/media/Tufail_CarePulse_HMS_30s_UI_and_Code.mp4)

The reviewed local copy adds demo-only warnings; those app-source edits are held for separate security and privacy review.

## Browser smoke checks

- Local page and module assets loaded.
- Built-in demo Admin sign-in opened the dashboard.
- Dashboard aggregate cards and chart sections rendered.
- Reports & Analytics navigation opened the report interface.
- No uncaught JavaScript errors observed in the limited workflow.

Tested against source tree 2cd4438 plus the proposed notice edits on 26 December 2026 in an isolated Chromium browser. Chart.js was loaded from a local 4.4.2 copy during testing (the original markup requests 4.4.1). Screenshots show aggregate demo information only; individual records, contact fields and IDs are excluded. External calls were blocked except approved static UI assets.

## Limitations and safety

This is not medical software, an actual hospital system or a clinically validated tool. Do not enter real patient information, medical records, personal details or reused passwords. Full CRUD, authentication, authorization, billing calculations, data integrity and clinical workflows were not comprehensively validated. Any production deployment would require secure backend infrastructure, role-based authorization, encryption, audit logging, privacy/compliance review and independent testing. The source includes AI-assisted tooling; this README does not claim unaided authorship.
