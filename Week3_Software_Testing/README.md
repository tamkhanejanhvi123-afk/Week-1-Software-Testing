# Week 3 – Software Testing and Bug Reporting

## Project Overview

This project contains Week 3 manual software testing activities completed as part of my Software Testing Internship.

Two demo e-commerce websites were tested:

1. SauceDemo – https://www.saucedemo.com/
2. DemoBlaze – https://www.demoblaze.com/

The main objective was to identify bugs, test website functionality, check form validation, examine cart and checkout operations, and perform basic mobile testing.

## Testing Environment

- Testing Type: Manual Testing
- Devices: Laptop and Mobile Phone
- Browser: Google Chrome (laptop; confirm mobile browser separately)
- Websites: SauceDemo and DemoBlaze

## Folder Structure

```text
Week3_Software_Testing/
│
├── README.md
├── Week3_Bug_Report.docx
│
├── Screenshots/
│
└── Bug_Reports/
```

## Confirmed Bugs Identified

### BUG-001: SauceDemo Checkout Proceeds with an Empty Cart

- Module: Shopping Cart / Checkout
- Expected Result: Checkout should not proceed when the cart is empty.
- Actual Result: The checkout overview page opens and displays a total of $0.00.

### BUG-002: DemoBlaze Place Order Form Opens with an Empty Cart

- Module: Shopping Cart / Checkout
- Expected Result: The website should prevent checkout when no products are available.
- Actual Result: The Place Order form opens even when the cart is empty.

### BUG-003: DemoBlaze Contact Form Accepts Empty Submission

- Module: Contact Form
- Expected Result: Required-field validation should appear when email and message fields are empty.
- Actual Result: A thank-you message appears even when both fields are empty.
- Verification: The issue was reproduced twice.

## Additional Observations Requiring Verification

### OBS-001: Delayed Cart Update on DemoBlaze

The confirmation message appears immediately after clicking Add to Cart, but the product appears in the cart after a delay. Further timing tests are required.

### OBS-002: Alphabetic Postal Code Accepted on SauceDemo

The checkout accepts alphabetic characters such as ABCXYZ in the postal-code field. This requires requirement verification because postal-code formats vary by country.

## Functional Tests Passed

The following features worked correctly during testing:

- SauceDemo product sorting.
- Adding and removing products.
- Cart badge updates.
- First Name validation during checkout.
- DemoBlaze add-to-cart functionality.
- DemoBlaze product deletion.
- DemoBlaze Name and Credit Card validation.
- DemoBlaze category navigation.
- DemoBlaze cart total calculation.
- Basic mobile display and navigation checks on both websites.

## Bug Life Cycle

The bug life cycle starts when a tester identifies an issue and reports it as New. The developer reviews and assigns the bug for fixing. After correction, the status changes to Fixed. The tester performs retesting to verify the correction. If the issue is resolved, it is marked Closed. If the issue still exists, it is reopened for further correction.

## Conclusion

This Week 3 activity provided practical experience in manual website testing and bug reporting. Testing was performed on two demo e-commerce websites using laptop and mobile devices. Three reproducible functional issues were identified and documented. Two additional observations were recorded for further verification.

This activity improved my understanding of test execution, bug identification, expected and actual results, severity, priority, and software testing documentation.

## Author

Janhvi Sanjay Tamkhane