# Week 4 – Automation Testing

## Project Overview
This week, I explored browser automation testing using TestCase Studio, a Chrome extension.

The testing was performed on the SauceDemo website.

**Website:** https://www.saucedemo.com/

## Tool Used
- TestCase Studio (Chrome Extension)
- Google Chrome
- Windows 10

## Test Case Name
Week4_Login_AddToCart_Automation

## Test Scenario
1. Open the SauceDemo website.
2. Enter the username.
3. Enter the password.
4. Click the Login button.
5. Add Sauce Labs Backpack to the shopping cart.
6. Open the shopping cart.
7. Verify the selected product.

## Test Execution
The recorded test scenario was replayed three times.

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| Run 1 | One product in cart | One product displayed | Pass |
| Run 2 | One product in cart | One product displayed | Pass |
| Run 3 | One product in cart | One product displayed | Pass |
| Negative Login Test | Invalid login rejected | Error message displayed | Pass |

## Negative Testing
An incorrect password was entered with a valid username to check the login validation functionality.

The application rejected the login and displayed an error message.

## Automation vs Manual Testing
- Automation is useful for repetitive test cases.
- Login and shopping cart tests are suitable for automation.
- Manual testing is useful for checking the user interface.
- Exploratory testing requires human observation.
- Automation saves time when repeating test cases.

## Learning Outcomes
- Learned browser action recording.
- Practised replaying recorded test steps.
- Understood positive and negative testing.
- Learned to export recorded JavaScript steps.
- Improved test documentation skills.

## Files Included
- Exported JavaScript test file.
- Test execution screenshots.
- Cart verification screenshot.

## Conclusion
This task helped me understand browser-based test recording and replay using TestCase Studio. I gained practical experience in recording user actions, checking test results, and documenting automation testing activities.