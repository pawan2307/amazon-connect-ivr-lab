# ☎️ Amazon Connect Business Hours & VIP Routing Flow

![AWS](https://img.shields.io/badge/AWS-Amazon_Connect-FF9900?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Learning-blue)
![Status](https://img.shields.io/badge/Status-Educational-green)

## 📖 Project Overview

This project demonstrates an Amazon Connect contact flow
that uses business hours, queue-based routing, and VIP
customer prioritization.

The example is designed for beginners learning
Amazon Connect contact flow development.

## 🎯 Features

- Automated welcome message
- Contact flow logging
- Business hours validation
- Queue-based routing
- VIP caller identification
- Contact priority adjustment
- Queue transfer
- Basic error handling

## ☎️ How the Contact Flow Works

### Step 1: Incoming Call

A customer calls the contact center.

Amazon Connect starts the inbound contact flow.

### Step 2: Enable Logging

Block: Update flow logging behavior

Logging is enabled to support troubleshooting.

### Step 3: Play Welcome Message

Block: Play prompt

The customer hears:

"Welcome to Sample Company. Please stay connected
to learn about our services."

### Step 4: Check Business Hours

Block: Check hours of operation

The flow checks whether the configured
business hours are currently open.

| Condition | Routing |
|---|---|
| Open | Primary Queue |
| Closed | Fallback Queue |
| Error | Primary Queue |

### Step 5: Set Working Queue

Block: Set working queue

During business hours, the flow selects
the Primary Queue.

Outside business hours, it selects
the Fallback Queue.

### Step 6: Configure Agent UI

Block: Set event hooks

The primary queue path configures
a sample agent UI flow.

### Step 7: Identify VIP Callers

Block: Compare

Amazon Connect checks the caller's phone number.

The example uses a fictional VIP phone number.

| Condition | Action |
|---|---|
| VIP number matches | Change routing priority |
| Number does not match | Continue normal routing |

### Step 8: Update Priority

Block: Change routing priority

For a matching VIP caller, the flow
sets the contact priority to 1.

### Step 9: Transfer to Queue

Block: Transfer to queue

The customer is transferred to the
previously selected queue.

An eligible available agent can then
receive the interaction.

## 🔄 Routing Summary

| Scenario | Expected Behavior |
|---|---|
| Business hours open | Primary Queue |
| Business hours closed | Fallback Queue |
| VIP caller during open hours | Priority updated to 1 |
| Regular caller during open hours | Normal priority |
| Welcome prompt error | Disconnect |
| Queue selection error | Disconnect |
| Queue at capacity | Return to business hours check |
| Other transfer error | Return to Primary Queue selection |

## 🧩 Amazon Connect Blocks Used

1. Update flow logging behavior
2. Play prompt
3. Check hours of operation
4. Set working queue
5. Set event hooks
6. Compare
7. Change routing priority
8. Transfer to queue
9. Disconnect

## 📁 Sample Flow JSON

[View Sample Business Hours and VIP Routing Flow](sample-business-hours-vip-routing.json)

## 🧪 Recommended Test Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| TC-01 | Call during business hours | Primary Queue |
| TC-02 | Call outside business hours | Fallback Queue |
| TC-03 | VIP caller during business hours | Priority set to 1 |
| TC-04 | Regular caller | No priority change |
| TC-05 | Queue configuration error | Error path executes |
| TC-06 | Queue at capacity | Business hours checked again |
| TC-07 | Agent UI hook fails | Transfer path continues |

All scenarios require validation in a test environment.

## ⚠️ Important Limitations

This JSON is a sanitized educational example.

- Resource ARNs are fictional.
- The JSON is not ready for direct production import.
- Queue and operating-hours resources must be configured.
- The flow does not contain an IVR keypad menu.
- VIP prioritization applies only to the primary queue path.
- Transfer error paths may cause repeated routing attempts.
- No maximum retry limit is implemented.
- The sample has not been validated as production-ready.

## 🔐 Security

This repository uses fictional account identifiers,
phone numbers, and resource references.

Never upload real customer information,
credentials, or confidential company configurations.

## 👨‍💻 Author

**Pawan Yadav**

Cloud Contact Center Enthusiast

Amazon Connect | Genesys Cloud | Cisco UCCE | Python

⭐ If this example helps you learn Amazon Connect,
consider starring the repository!
