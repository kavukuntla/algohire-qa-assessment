# Exploratory Testing – Hotel Booking Website

**Application:** https://automationintesting.online/  
**Browser:** Chrome  
**Operating System:** Windows  
**Device:** Laptop  
**Test date:** 6 December 2026  
**Note:** Add the actual time and duration for each session before submission.

---

## Session 1 – Admin Area and Authentication

**Charter:** Explore the admin login and logout behaviour, including empty, invalid and incomplete credentials.

**Heuristic:** Boundary-value testing and state-based testing.

### What I tried
- Opened the `/admin` page.
- Submitted the login form with both fields empty.
- Tried an invalid username and password.
- Tried entering only a username.
- Tried entering only a password.
- Checked the logout behaviour.
- Opened the admin page again after logout and in a private browsing session.

### What I observed
- Login attempts returned HTTP 401 with an "Invalid credentials" message.
- The form did not block submission when fields were empty or only one field was entered.
- A Logout option was visible even when no authenticated session had been established.
- Clicking Logout redirected to the public homepage.
- Opening `/admin` again displayed the login page.

### Questions raised
- Should the login form prevent submission when required fields are empty?
- Why is the Logout option visible before authentication?
- Is there a documented test account for admin access?

### Bugs or concerns
- **Potential UX issue:** Empty and incomplete login forms can be submitted instead of showing client-side required-field validation.
- **Potential UI/state inconsistency:** Logout is visible without an authenticated session.

**Coverage:** Login form, invalid credentials, incomplete inputs, logout navigation and unauthenticated access.

**Not covered:** Successful admin login and authenticated admin functions because valid credentials were not provided.

---

## Session 2 – Booking and Availability

**Charter:** Explore booking date selection, availability handling and reservation form behaviour.

**Heuristic:** Boundary-value testing, state-based testing and error guessing.

### What I tried
- Selected dates in the past.
- Attempted a booking for 1–3 December 2026.
- Checked the behaviour when dates were shown as unavailable.
- Continued from the date selection screen to the reservation form.
- Observed the response when submitting a reservation for unavailable dates.

### What I observed
- The website allowed a booking for past dates.
- A booking for 1–3 December 2026 was accepted during testing.
- Dates displayed as unavailable could still lead to the reservation form.
- Submitting the unavailable-date booking resulted in an HTTP 409 response and an error on the page.

### Questions raised
- Should past dates be disabled in the date picker?
- Should unavailable dates prevent users from proceeding to the reservation form?
- Is the availability check performed again when the reservation is submitted?

### Bugs or concerns
- **Functional issue:** Past dates were accepted during booking.
- **UX issue:** The user could proceed with dates shown as unavailable and only received an error after submission.

**Coverage:** Date selection, past-date handling, availability feedback and reservation submission.

**Not covered:** Successful admin-side booking management.

---

## Session 3 – Contact Form and Input Validation

**Charter:** Explore contact form validation, input boundaries and submission feedback.

**Heuristic:** Boundary-value analysis and error guessing.

### What I tried
- Submitted the form with all fields empty.
- Entered an invalid email address.
- Entered a message shorter than 20 characters.
- Entered a message longer than 2,000 characters.
- Submitted valid synthetic contact details using `qa.test@example.com`.
- Tried phone values containing letters and numbers, and letters only.

### What I observed
- Empty and invalid inputs triggered validation errors.
- Short and long messages were rejected.
- A valid synthetic contact submission returned HTTP 200 and success feedback.
- Phone values containing letters and numbers were accepted.
- A phone value containing only letters was also accepted and the submission returned HTTP 200.

### Questions raised
- Is phone-number validation expected to allow only digits and permitted formatting characters?
- What is the intended maximum message length?
- Should the phone field accept alphabetic characters?

### Bugs or concerns
- **Potential validation issue:** Alphabetic-only phone values were accepted. This needs confirmation against the product's phone-number requirements before being reported as a confirmed defect.

**Coverage:** Required fields, email validation, message length boundaries, phone input and successful submission.

**Not covered:** Email delivery to the owner and message handling in the admin area.

---

## Overall Observations

1. Past booking dates were accepted.
2. Unavailable dates did not prevent the user from reaching the reservation form.
3. The admin login form allowed empty and incomplete submissions.
4. Logout was visible without an authenticated session.
5. The contact form accepted alphabetic-only phone values.

## Limitations

- Valid admin credentials were not available, so authenticated admin workflows could not be explored.
- The website is a shared practice environment and its data may reset.
- Phone-number validation expectations need confirmation.
- Browser Developer Tools network evidence comparing a website action with its API response must be added separately if not already captured.

## Evidence

Add relevant screenshots and network captures to the repository's `evidence/` folder. Use descriptive filenames and link them to the related findings.
