Project 1: Lead Intelligence & Qualification Automation

1. Project Overview

Built a rule-based lead qualification automation workflow using n8n.

The workflow evaluates lead information, calculates an Ideal Customer Profile (ICP) score, categorises leads and sends email notifications for qualifying records.

2. Business Problem

Sales teams spend time manually reviewing leads to identify companies that match their target customer profile.

This project automates the initial qualification process.

3. Technology Stack

- n8n Cloud
- Google Sheets
- JavaScript
- IF node
- Gmail integration

4. Workflow Architecture

1. Manual Trigger – Starts the workflow.
2. Google Sheets – Reads lead records.
3. JavaScript Code – Calculates ICP scores.
4. Google Sheets – Updates lead information.
5. IF Node – Checks whether the score is at least 75.
6. Gmail – Sends notifications for qualifying leads.

5. ICP Scoring Logic

The scoring model evaluates:

- Industry fit
- Company size
- Job-title authority
- Buying intent

Maximum score: 100.

Lead categories:

- Hot: 80–100
- Warm: 50–79
- Cold: Below 50

6. Testing Results

Tested using five fictional lead records.

- Three records passed the IF condition.
- Two records did not pass the condition.
- Three Gmail notifications were received.

These are prototype test results, not actual customer or revenue outcomes.

7. Current Limitations

- Uses fictional test data.
- Requires manual execution.
- Uses rule-based scoring, not an LLM.
- No duplicate notification prevention yet.
- Production error handling needs improvement.

8. Future Improvements

- API-based lead enrichment.
- CRM integration.
- Automated execution triggers.
- Duplicate prevention.
- Optional LLM-based lead research and summarisation.

9. Project Status

Completed – Working MVP