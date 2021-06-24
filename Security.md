# Security

Security plays a very important role in this project. This document lists the various manual and automation tasks that can be performed to ensure the safety and security of the user of the program.

## Manual

Program code is created and verified by collective intelligence. Changes made by a team member are reviewed by another team member before being pushed into production. After continuous manual analysis, automatic security tests are run on the program code to ensure that the program code is secure before it is put into production.

### Checklist:

- Token
  - Every database transaction has a TOKEN
  - SHA256 encryption for TOKEN generation
  - TOKEN is set to expire in an hour
- Encryption and validation of usernames, passwords and messages
- Two-stage identification
  - Oauth authentication
- All encryption keys in the ENV file
- Extremely accurate tests for all database functionalities

## Automation

Github Actions runs all security tests automatically. Before being put into production, the automation indicates whether all tests have been passed. If a certain test fails, the automation reports this. Once everything is fixed, the tests are run again, and when they go through, the program is secure and ready to be push into production.

