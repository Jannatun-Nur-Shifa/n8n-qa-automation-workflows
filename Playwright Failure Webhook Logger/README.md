# Automated Playwright Failure Webhook Logger (n8n)

An event-driven Software Quality Assurance (SQA) workflow built in **n8n** that receives real-time E2E test execution payloads from **Playwright** via webhook, filters out passing tests, and automatically logs structured failure reports into **Google Sheets**.

## Workflow Canvas

![n8n Workflow Canvas](./workflow-canvas.png)

## Automated Bug Log Output (Google Sheets)

![Google Sheets Bug Log Output](./bug-log-sheet.png)

## Workflow Architecture

```text
Playwright / CI Webhook (POST) ──▶ If Node (status == "failed") ──▶ Google Sheets (Append Row)
