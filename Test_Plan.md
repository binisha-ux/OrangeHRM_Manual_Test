# Test Plan: OrangeHRM

## 1. Objective
To check that the main modules of the OrangeHRM demo application work as expected.

## 2. Application Information
- **Name:** OrangeHRM Demo
- **Type:** Human Resource Management System (HRMS)
- **URL:** https://opensource-demo.orangehrmlive.com/
- **Demo login:** Admin / admin123

## 3. Scope
**In scope:**
- **Login:** Login, logout and error messages
- **Admin:** User management, user roles and organization details
- **Leave:** Leave application, approval and balance
- **PIM:** Adding, searching, editing and deleting employees

**Out of scope:** Other modules, performance testing and security testing

## 4. Features to Be Tested
**Login**
- Valid and invalid login
- Empty field validation
- Password is hidden while typing
- Logout

**Admin**
- Add, search, edit and delete a user
- User role selection
- Required field validation

**Leave**
- Apply for leave
- Approve and reject leave requests
- Leave balance and date validation

**PIM**
- Add, search, edit and delete an employee
- Required field validation

## 5. Test Approach
Manual functional testing with positive and negative test cases.

## 6. Test Environment
- **Browser:** Google Chrome
- **Operating system:** (write yours here)

## 7. Entry Criteria
- The demo site is accessible.
- Test cases are written.

## 8. Exit Criteria
- All test cases are executed.
- All bugs found are reported.

## 9. Deliverables
- Test scenarios
- Test cases
- Bug reports
- Test summary report

## 10. Risks
- The demo is shared, so other users may change data or the password.
- The site may be slow or unavailable.
