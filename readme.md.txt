# 🚦 Ops Jaanu – Task 28  
## Transition Audit Logging with Conditional Status Update (n8n + Postgres + Slack)

This workflow implements a dynamic status transition system with full audit logging and alerting.

It validates whether a requested status transition is allowed, logs the attempt in an audit table, and then either:

• ✅ Updates the event status (if allowed)  
• 🚨 Sends a Slack alert (if not allowed)

All logic is orchestrated using n8n with PostgreSQL as the rule engine and Slack for operational alerts.

---

## 🧠 What This Workflow Does

1. Accepts an event payload
2. Fetches current status from `ops_events`
3. Checks transition validity in `ops_transition_rules`
4. Logs every transition attempt into `ops_transition_audit`
5. Branches:
   - TRUE → Updates status
   - FALSE → Sends Slack alert

---

## 🧪 Toggle-Based Testing

To simulate TRUE/FALSE behavior without modifying the database:

Inside the **Edit Fields** node:

toggle = "true"


OR

toggle = "false"


This controls branching in the `If` node.

No database rule changes required for testing.

---

## 🗄 Required Tables

You must create these tables in PostgreSQL:

### ops_events
Stores event records.

### ops_transition_rules
Defines allowed transitions.

### ops_transition_audit
Logs every transition attempt.

---

## 🔐 Credentials Setup (Important)

Credentials are intentionally removed from this workflow for security reasons.

Before running:

- Add your own PostgreSQL credentials in n8n.
- Add your own Slack credentials.
- Update Slack Channel ID to your own channel.
- Use your own database name and user.

This project will NOT run without configuring your credentials.

---

## ⚙️ Tech Stack

- n8n (workflow automation)
- PostgreSQL (rule engine + audit logging)
- Slack API (alerting)

---

## 🎯 Learning Outcome

This task demonstrates:

- Dynamic rule validation via database
- Audit trail logging
- Controlled branching
- Operational alerting
- Secure credential handling
- Production-style automation architecture

---

## 👨‍💻 Built With Intent

Made by **Suraj**  
with mentorship from **Agent Jaanu** <3
