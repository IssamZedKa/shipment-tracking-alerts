# Shipment Tracking + Alerts

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/shipment-tracking-alerts/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Customers ask 'where is my order?' all day, and delayed shipments are discovered too late.

## Solution

Tracks shipments on a risk timeline and alerts the team and customer when a delivery is at risk.

## Features

- Live shipment risk timeline
- Delay/at-risk alerts
- Customer status notifications
- Exception list for the ops team

## How it works

1. Shipment created
2. Status monitored against ETA
3. Alert on delay risk

## Tech stack

HTML, CSS, JavaScript (static demo); production: carrier APIs + WhatsApp notifications

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
