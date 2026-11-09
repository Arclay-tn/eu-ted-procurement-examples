# AGENTS.md — Arclay EU Public Data Actors Examples

Public example repository showcasing integrations and client recipes for Arclay's Apify EU Public Data Actors.

## 1. Project Purpose & Scope

- **Repository**: Public client recipes and automation workflows for Apify EU public data actors (TED tenders, Buyer/Supplier intelligence, Funding calls, Safety recalls, Industrial facilities).
- **Security & Integrity**: This repository is public. NEVER commit private actor source code, internal scraping logic, API tokens, or customer data here.

## 2. Directory Layout

- `examples/`: Client code recipes in Python, JavaScript/Node, and cURL.
- `docs/`: Technical use case documentation and buyer workflows.
- `notebooks/`: Jupyter analytical notebooks.
- `crm/`: Integration recipes for CRM lead ingestion.
- `marketing/`: Public-facing dataset documentation and schemas.

## 3. Engineering Conventions

- All examples must run self-contained and validate against published Apify actor input schemas.
- Keep dependencies minimal (`apify-client`, `requests`/`httpx`).
- Keep code clean, modular, and adhering to the 300-line standard.

