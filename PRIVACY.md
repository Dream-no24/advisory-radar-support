# Advisory Radar - Privacy Policy

Last updated: 2026-12-04

Advisory Radar is an Atlassian Forge app (Jira) built for Atlassian Codegeist 2026. It matches public security advisories (CISA ICS advisories, CSAF format) against the device inventory a customer already keeps in Jira Assets, and opens Jira work items for affected devices.

## What data the app handles
- Public advisory data: fetched from CISA's public CSAF repository (raw.githubusercontent.com/cisagov/CSAF). No personal data.
- Your Jira Assets objects (device name, model, order number, firmware version, location) and Jira work items it creates or reads. This data is read and written only inside your own Atlassian site through Atlassian's APIs.
- Advisory summaries with your impact result (advisory ID, title, affected device count) that the app publishes to your own Atlassian Teamwork Graph through the optional connector. They stay in your Atlassian organization.
- Small app settings (connection status, last sync time, list of published advisory IDs) in Forge app storage.

## What the app does not do
- It runs entirely on Atlassian's Forge platform. The developer does not operate any server, database or analytics service for this app.
- It does not send your Jira data, device inventory or work items to the developer or to any third party. Its only outbound request is to download public CISA advisory files.
- It does not collect, sell or share personal information, and it does not use cookies or trackers.

## Data location, retention and deletion
Your data stays in your Atlassian site and in Forge storage under Atlassian's data residency and security terms. Uninstalling the app removes its Forge storage. Jira work items and Assets objects remain in your site until you delete them.

## Contact
Questions or deletion requests: open an issue at https://github.com/Dream-no24/advisory-radar-support/issues
