# ☁️ Amazon Connect IVR Learning Lab

Welcome to my Amazon Connect learning repository!

This project contains beginner-friendly tutorials,
sample IVR designs, and practical contact center examples.

## 🎯 Project Goals

- Learn Amazon Connect contact flows
- Understand IVR menu configuration
- Configure customer keypad inputs
- Explore queue-based routing
- Practice contact attributes
- Learn basic troubleshooting

## ☎️ Project 1: HR Helpdesk IVR

## 📊 HR IVR Contact Flow Diagram

![Amazon Connect HR IVR Flow](jpeg.jpg)

### Business Scenario

A company wants to automate its HR helpdesk
using Amazon Connect.

When employees call the HR number,
they hear an automated menu.

### IVR Menu

| Press | Department |
|------|------------|
| 1 | Payroll |
| 2 | Benefits |
| 3 | Recruitment |
| 4 | General HR |

### Expected Call Flow

1. Customer calls the HR number.
2. Amazon Connect plays a welcome message.
3. Customer selects an option.
4. Amazon Connect captures the keypad input.
5. The flow identifies the selected department.
6. The call is routed to the appropriate queue.
7. An available agent answers the call.

## 🛠️ Amazon Connect Components

- Inbound Contact Flow
- Play Prompt
- Get Customer Input
- Check Contact Attributes
- Set Contact Attributes
- Set Working Queue
- Transfer to Queue

## 📚 Learning Roadmap

## 📚 Project Documentation

| Resource | Description |
|---|---|
| [📖 HR IVR Setup Guide](docs/hr-ivr-setup.md) | Step-by-step configuration instructions |
| [🧪 HR IVR Testing Checklist](tests/hr-ivr-test-cases.md) | 10 test scenarios with expected results |
| [📊 HR IVR Diagram](jpeg.jpg) | Visual representation of the call flow |


### What's Included?

- ☎️ HR IVR menu configuration
- 🔢 Customer keypad input
- 📞 Department-based queue routing
- ⚠️ Invalid input and timeout handling
- 🧪 Testing scenarios

- [ ] Build HR IVR contact flow
- [ ] Configure customer input
- [ ] Create department queues
- [ ] Configure routing profiles
- [ ] Implement error handling
- [ ] Test all menu options
- [ ] Document results

## 🔐 Security

All examples are educational and use fictional data.

Do not upload production contact flows,
customer information, credentials,
or confidential company configurations.

## 👨‍💻 Author

**Pawan Yadav**

Cloud Contact Center Enthusiast

Amazon Connect | Genesys Cloud | Cisco UCCE | Python
