# n8n SQA & Test Automation Workflows

A collection of event-driven Software Quality Assurance (SQA), API monitoring, and automated bug-reporting workflows built in **n8n** by **Jannatun Nur Shifa**.

| Workflow | Purpose | Stack |
| :--- | :--- | :--- |
| [API Health Monitor & Bug Logger](./api-health-monitor-bug-logger) | Scheduled API uptime checks with automatic failure logging to Google Sheets | n8n, REST API, Google Sheets |
| [Playwright Failure Webhook Logger](./Playwright%20Failure%20Webhook%20Logger) | Event-driven webhook listener that filters Playwright E2E test failures and logs bug reports to Google Sheets | n8n, Webhooks, Playwright, Google Sheets |
