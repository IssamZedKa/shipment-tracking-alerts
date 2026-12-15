# Shipment Tracking + Alerts — Logistics Automation Demo

A workflow automation demo for freight forwarders and sea/land transport companies: track container and truck shipments, score delay risk before the customer asks, and generate ready-to-send customer updates in English and Arabic.

**Live demo:** https://issamzedka.github.io/shipment-tracking-alerts/
**Portfolio:** https://issamzedka.github.io/issam-services/

## What it does

- **Sea + land shipment form** — container/truck reference, customer, origin, destination, carrier, cargo, ETD/ETA, status, current location, known delay, weight, and risk factors (port congestion, customs inspection, weather, traffic, missing documents, equipment issues).
- **Animated automation workflow** — shipment captured → status checked → delay risk scored → customer updated.
- **Delay-risk scoring (0–100)** — based on ETA pressure, known delay hours, customs stage, and selected risk factors, with clear reasons and a recommended next action (alert + escalate, monitor, or routine update).
- **Status timeline** — sea stages (booking → loaded → departed → in transit → arrived → customs → out for delivery → delivered) and land stages (booking → pickup/loaded → departed → in transit → arrived hub → border/customs → out for delivery → delivered), with the current stage highlighted.
- **Revised ETA** — original ETA adjusted by known delay hours.
- **Customer updates in English and Arabic** — personalised email/WhatsApp-ready message with status, location, revised ETA, and tone matched to risk level. One-click copy, RTL Arabic display.
- **Operations dashboard** — 5 sample shipments (sea and land), total / high-risk / in-transit / delivered / average-delay stats, click any shipment to load it into the tracker.
- **CSV export** — `shipment-tracking.csv` with route, dates, status, delay, and risk score for Excel/Sheets/TMS import.

## Why transport companies need it

Customers chase freight forwarders for updates when shipments are late. This workflow flips that: the system detects delay risk early, alerts the operations team, and sends the customer a professional update before they complain — fewer calls, fewer surprises, more trust.

## Tech

Single-file HTML/CSS/JavaScript, no dependencies. Dark-green professional theme, fully responsive for phone and laptop, HTML-escaped user input, light vibration feedback on mobile.

In production this connects to carrier tracking APIs, GPS/telematics, email/WhatsApp, and a CRM or TMS.

## Author

Issam — AI automation & e-commerce specialist. Portfolio: https://issamzedka.github.io/issam-services/
