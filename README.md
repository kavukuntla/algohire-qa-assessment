# algohire-qa-assessment
Algohire Technologies – QA Engineer Take-Home Assessment


# Algohire QA Engineer – Take-Home Assessment

## Project Overview
This repository contains QA testing work for the booking application, including exploratory testing, UI test cases, API testing, SQL data-quality analysis, and defect documentation.

## Application Under Test
- Website: https://automationintesting.online/
- API: https://restful-booker.herokuapp.com/
- API Documentation: https://restful-booker.herokuapp.com/apidoc/index.html

## Repository Structure

| Folder | Contents |
|---|---|
| `api/` | Postman collection and environment |
| `automation/` | Automation-related work |
| `evidence/` | Screenshots and supporting evidence |
| `report/` | Product understanding, exploratory testing, bug reports and test strategy |
| `sql/` | SQL queries and data-quality findings |
| `test-cases/` | Excel test case document |

## Testing Coverage
- Product understanding and risk analysis
- Exploratory testing
- UI and functional test cases
- Positive, negative and edge-case API testing
- API authentication and booking operations
- SQL queries and data-quality checks
- Defect reporting
- Test strategy and release readiness

## API Testing
The API scenarios were executed using Postman. The collection includes request and response validations, including status codes and response data.

## SQL Testing
PostgreSQL queries were used to analyse bookings, rooms, guests, payments, and data integrity.

**Note:** SQL findings are based on the assessment-provided sample database and are not assumed to represent the live application's database.

## Known Limitations
- Admin testing was restricted because valid credentials were unavailable.
- The shared test environment may reset data.
- Evidence screenshots are limited.

## Test Data and Security
Only synthetic test data was used. Authentication tokens and passwords should not be committed to this public repository.

