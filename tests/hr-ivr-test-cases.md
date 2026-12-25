# 🧪 Amazon Connect HR IVR Testing Checklist

## Project: HR Helpdesk IVR

**Platform:** Amazon Connect  
**Flow:** HR-Helpdesk-IVR-Lab  
**Test Status:** Not Yet Executed

## 📋 Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-01 | Caller presses 1 | Routed to Payroll queue | Not Tested |
| TC-02 | Caller presses 2 | Routed to Benefits queue | Not Tested |
| TC-03 | Caller presses 3 | Routed to Recruitment queue | Not Tested |
| TC-04 | Caller presses 4 | Routed to General HR queue | Not Tested |
| TC-05 | Caller presses 9 | Invalid input message plays | Not Tested |
| TC-06 | Caller provides no input | Timeout message plays | Not Tested |
| TC-07 | Caller enters invalid input repeatedly | Retry limit is enforced | Not Tested |
| TC-08 | No agents are available | Caller receives configured queue treatment | Not Tested |
| TC-09 | Queue transfer fails | Configured error handling executes | Not Tested |
| TC-10 | Valid selection is made | Selected department attribute is saved | Not Tested |

## ✅ Testing Instructions

1. Publish the Amazon Connect contact flow.
2. Associate it with a test phone number.
3. Place a test call.
4. Select each menu option.
5. Verify the expected routing behavior.
6. Review contact attributes and contact records.
7. Record the actual results.
8. Mark each test as Pass or Fail.

## 📊 Test Summary

- Total Test Cases: 10
- Passed: 0
- Failed: 0
- Not Tested: 10

## 🔐 Security

Use test data only.

Do not publish customer phone numbers,
contact records, credentials, or internal configurations.
