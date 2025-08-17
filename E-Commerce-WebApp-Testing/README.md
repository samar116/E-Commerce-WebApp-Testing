# E-Commerce Web Application Testing

## Overview
Tested a demo e-commerce site focusing on **Login**, **Product Search**, **Add to Cart**, and **Checkout** flows.

## Tools & Tech
- Selenium WebDriver (Java), TestNG, Maven
- ChromeDriver
- Bug Tracking: JIRA (example workflow)
- Test Cases: Excel

## How to Run (Automation)
1. Install JDK 11+ and Maven.
2. `mvn -v` to verify Maven is installed.
3. From the `Automation` folder, run: `mvn -Dtest=LoginTest test` or `mvn test`.

## Structure
- `/Manual-Tests/Ecommerce_TestCases.xlsx` — manual test cases
- `/Automation/pom.xml` — Maven config with Selenium + TestNG
- `/Automation/src/test/java/...` — sample tests (login, checkout)

## Notes
These examples are educational and demonstrate QA practices: positive/negative scenarios, assertions, and small page interactions.
