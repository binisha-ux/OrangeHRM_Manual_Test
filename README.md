# OrangeHRM Manual Testing

Manual testing of the OrangeHRM web application, a human resource management system.

## Application under test

- **URL:** https://opensource-demo.orangehrmlive.com
- **Version:** OrangeHRM OS 5.9.1
- **Environment:** Google Chrome on Windows

## Scope

| Module | What was covered |
|---|---|
| Login | Valid and invalid login, empty fields, password masking, SQL injection, forgot password |
| Dashboard | Loading after login |
| Admin | Add, search, edit and delete users |
| PIM | Add, search, edit and delete employees |
| Leave | Leave list, search filters, applying for leave |

## Testing types

Smoke, functional, negative and security (basic input checks).

## Project files

| File | Description |
|---|---|
| [Test_Plan.md](Test_Plan.md) | Testing objective, scope and approach |
| [Test_Scenario_OrangeHRM.xlsx](Test_Scenario_OrangeHRM.xlsx) | Test scenarios with type and priority |
| [Test_Case_OrangeHRM.xlsx](Test_Case_OrangeHRM.xlsx) | Test cases with steps and results |
| [RTM_OrangeHRM.xlsx](RTM_OrangeHRM.xlsx) | Requirement Traceability Matrix |
| [Bug_Report_OrangeHRM.xlsx](Bug_Report_OrangeHRM.xlsx) | Defects found |
| [Test_Summary_Report.md](Test_Summary_Report.md) | Results and conclusion |

## Note

The application is a public demo shared by many users, so test data and settings may change between runs.

## Author

Binisha Guragain
