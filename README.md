# Insurance Claim Management System (Salesforce)

A Salesforce CRM application designed to digitize and automate the end-to-end insurance lifecycle—from policy registration and claim submission to document verification, assessor review, approval routing, payment settlement, and automated email notifications.

## Data Model (Custom Objects)
* *Insurance Policy:* Stores policy details, policy types, coverage amounts, validity dates, and policyholder lookup records.
* *Claim:* Tracks submitted claims, claim amounts, incident dates, and real-time claim statuses (Submitted, Approved, Settled).
* *Claim Assessor:* Manages assigned assessors responsible for evaluating submitted claims.
* *Claim Approval:* Tracks approval decisions and payout authorizations.
* *Payment:* Records settlement disbursements and payment statuses.
* *Document Verification:* Tracks verification status of supporting documents attached to claims.

## Process Automation (Salesforce Flows)
* *Screen Flows:*
  * Register New Insurance Policy: Guided form to onboard new policies into the system.
  * Submit Insurance Claim: Guided form allowing policyholders to submit new claims linked to active policies.
* *Record-Triggered Flows:*
  * Claim Status Automation: Automatically updates claim status to Submitted on creation, Approved upon approval, and Settled when payment is completed.
  * Approval Routing: Routes claims for review and updates related records automatically.
* *Schedule-Triggered Flows:*
  * Pending Claim Reminder: Daily automated email reminders sent to claim owners for pending claims.
  * Overdue Claim Review Alert: Daily notifications alerting claim assessors about overdue claim reviews.
  * Daily Payment Confirmation Email: Automated email confirmations sent to policyholders once claim payments are processed.

## Data Integrity & Security
* *Validation Rules:* Prevents invalid claim dates, duplicate policy-and-date claims, and out-of-policy submissions.
* *Record Types & Page Layouts:* Customized Lightning record pages and Home page integration for quick access to Screen Flows.

## Tech Stack
* *Platform:* Salesforce Lightning Platform (Developer Edition)
* *Tools:* Salesforce Flow Builder, Custom Objects & Relationships, Validation Rules, VS Code, Salesforce CLI, GitHub