# QA Test Strategy – Booking Application

## 1. Testing Approach

The testing approach combines manual, exploratory, API, database, and automation testing.

### Test Pyramid
- **API testing:** Validate endpoints, response codes, request/response data, authentication, and error handling.
- **UI testing:** Validate booking, contact, navigation, and form functionality.
- **Exploratory testing:** Identify usability issues, unexpected behaviour, and edge cases.
- **Database testing:** Validate booking records, payment consistency, relationships, and data integrity.

## 2. Smoke Test Checklist
- Application homepage loads successfully.
- Room listings are displayed.
- Booking form accepts valid details.
- Invalid booking details are handled correctly.
- Contact form accepts valid submissions.
- API health endpoint responds successfully.
- Booking creation and retrieval work correctly.

## 3. Regression Test Checklist
- Verify room availability and date selection.
- Verify booking creation, modification, and retrieval.
- Verify authentication and access restrictions.
- Verify contact form validations.
- Verify API positive, negative, and boundary scenarios.
- Verify database relationships and payment reconciliation.

## 4. Release Readiness Criteria

A release should proceed when:
- Critical and high-severity defects are resolved or formally accepted.
- Smoke tests pass.
- Core booking and contact flows work.
- API regression tests pass.
- No critical data-integrity issues remain.
- Known limitations and risks are documented.

## 5. Test Data and Environment Management

- Use synthetic test data only.
- Avoid real customer information and credentials.
- Use environment variables for API configuration.
- Do not commit authentication tokens or passwords.
- Account for shared test environments that may reset data.
- Create independent test data where possible.

## 6. Quality Metrics

1. **Test execution rate:** Executed test cases / total planned test cases.
2. **Pass rate:** Passed test cases / executed test cases.
3. **Defect leakage:** Defects discovered after release compared with total defects.

## 7. Prioritised Improvements

1. Add server-side validation for booking dates and required fields.
2. Improve error messages for unavailable room dates.
3. Enforce consistent validation across UI and API.
4. Add database constraints for duplicate and orphan records.
5. Improve automated API and UI regression coverage.

## 8. Risks and Limitations

- Admin testing was restricted because valid credentials were not provided.
- Shared environments may reset test data.
- The application database used for SQL analysis is assessment-provided sample data and is not assumed to be the live website database.
- Some behaviours require confirmation from the product owner.
