# ☎️ Amazon Connect HR IVR Setup Guide

## Project Overview

This project demonstrates a beginner-friendly
HR Helpdesk IVR using Amazon Connect.

## IVR Menu

| Input | Department |
|---|---|
| 1 | Payroll |
| 2 | Benefits |
| 3 | Recruitment |
| 4 | General HR |

## Step 1: Create Contact Flow

1. Open Amazon Connect.
2. Navigate to Routing > Flows.
3. Create a new flow.
4. Name it HR-Helpdesk-IVR-Lab.

## Step 2: Configure Welcome Prompt

Add a Play prompt block.

Prompt:

"Welcome to the HR Helpdesk."

## Step 3: Configure Customer Input

Add a Get customer input block.

Prompt:

"For Payroll, press 1.
For Benefits, press 2.
For Recruitment, press 3.
To speak with HR, press 4."

Configure DTMF options 1, 2, 3 and 4.

## Step 4: Configure Queue Routing

Create four queues:

- Payroll
- Benefits
- Recruitment
- General HR

For each menu option:

1. Set the selected department as a contact attribute.
2. Set the appropriate working queue.
3. Transfer the contact to the queue.

## Step 5: Handle Invalid Input

Configure an invalid-input and timeout path.

Play an error message and return to the menu.

Set a retry limit to avoid an infinite loop.

## Step 6: Test the IVR

Test the following scenarios:

- Press 1: Payroll
- Press 2: Benefits
- Press 3: Recruitment
- Press 4: General HR
- Invalid input
- No input
- Queue unavailable

## Security

Use fictional examples only.
Never publish credentials or customer data.
