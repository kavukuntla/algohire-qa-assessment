# Algohire QA Engineer Assessment – Bug Reports

## Test Environment
- Website: https://automationintesting.online/
- API: https://restful-booker.herokuapp.com/
- API tool: Postman
- Database: PostgreSQL (DB Fiddle)
- Browser: Chrome
- OS: Windows
- Test data: Synthetic data only

---

## BUG-01: Website allows booking dates in the past

**Area:** Booking – Date validation  
**Severity:** Medium  
**Priority:** P2  
**Source:** Exploratory UI testing

**Steps to Reproduce:**
1. Open the booking website.
2. Select dates that are already in the past.
3. Select an available room.
4. Complete the reservation form.

**Expected Result:**  
The application should prevent users from booking dates in the past.

**Actual Result:**  
The application allowed a reservation for past dates.

**Impact:**  
Users may create reservations for dates that have already passed.

---

## BUG-02: Unavailable dates allow users to continue to reservation form

**Area:** Booking – Availability validation  
**Severity:** Medium  
**Priority:** P2  
**Source:** Exploratory UI testing

**Steps to Reproduce:**
1. Open the booking website.
2. Select dates shown as unavailable.
3. Continue with the booking process.

**Expected Result:**  
Users should not be allowed to proceed with unavailable dates.

**Actual Result:**  
The application allowed navigation to the reservation form. Submitting the reservation resulted in a 409 response.

**Impact:**  
This creates a confusing user experience and allows users to complete a form for dates that cannot be booked.

---

## BUG-03: Contact form accepts alphabetic phone numbers

**Area:** Contact form – Input validation  
**Severity:** Low  
**Priority:** P3  
**Source:** Exploratory UI testing

**Steps to Reproduce:**
1. Open the contact form.
2. Enter alphabetic characters in the phone number field.
3. Fill in the other required fields with valid synthetic data.
4. Submit the form.

**Expected Result:**  
The phone field should validate the accepted phone number format.

**Actual Result:**  
The form accepted values such as ABCDEFGHIJK and returned a successful submission response.

**Impact:**  
Invalid contact information may be stored, depending on the application's phone number requirements.

**Note:** Confirm the intended phone format with the product team.

---

## BUG-04: API returns Internal Server Error when firstname is missing

**Area:** API – Booking validation  
**Severity:** High  
**Priority:** P1  
**Source:** API testing

**Endpoint:** POST /booking

**Steps to Reproduce:**
1. Send a POST request to /booking.
2. Provide a valid JSON body but omit the firstname field.
3. Submit the request.

**Expected Result:**  
The API should return a clear 4xx validation response explaining that firstname is required.

**Actual Result:**  
The API returned 500 Internal Server Error.

**Impact:**  
Invalid client input results in a server error instead of a controlled validation response.

---

## BUG-05: API accepts an invalid booking date range

**Area:** API – Booking date validation  
**Severity:** Medium  
**Priority:** P2  
**Source:** API testing

**Endpoint:** POST /booking

**Steps to Reproduce:**
1. Send a POST request to /booking.
2. Provide check-in date 2026-03-20.
3. Provide checkout date 2026-03-18.
4. Submit the request.

**Expected Result:**  
The API should reject a booking where checkout is earlier than check-in.

**Actual Result:**  
The API returned HTTP 200 and created a booking.

**Impact:**  
Invalid booking date ranges can enter the system.

---

## BUG-06: API accepts a booking with zero total price

**Area:** API – Booking data validation  
**Severity:** Medium  
**Priority:** P2  
**Source:** API testing

**Endpoint:** POST /booking

**Steps to Reproduce:**
1. Send a POST request to /booking.
2. Provide otherwise valid booking details.
3. Set totalprice to 0.
4. Submit the request.

**Expected Result:**  
The API should validate whether zero is an acceptable booking price and reject it if the business rules require a positive amount.

**Actual Result:**  
The API returned HTTP 200 and created the booking.

**Impact:**  
Bookings with potentially invalid price values may be stored.

**Note:** Confirm the business rule for zero-priced bookings.

---

## BUG-07: Duplicate room numbers exist in the database

**Area:** Database – Data integrity  
**Severity:** Medium  
**Priority:** P2  
**Source:** SQL data audit

**Steps to Reproduce:**
1. Query the rooms table.
2. Group records by room_number.
3. Identify room numbers appearing more than once.

**Expected Result:**  
Room numbers should be unique if they identify individual physical rooms.

**Actual Result:**  
Room number 101 appears against two different room records (IDs 1 and 6).

**Impact:**  
Duplicate room identifiers may cause confusion in room allocation and reporting.

**Recommendation:**  
Confirm the uniqueness rule and enforce a database constraint if required.

---

## BUG-08: Captured payments do not reconcile with booking total

**Area:** Database – Payment reconciliation  
**Severity:** High  
**Priority:** P1  
**Source:** SQL data audit

**Steps to Reproduce:**
1. Join bookings and payments using booking_id.
2. Sum captured payments for each booking.
3. Compare the captured payment total with the booking total.

**Expected Result:**  
Captured payments should reconcile with the corresponding booking amount, subject to the payment business rules.

**Actual Result:**  
Booking ID 2 has a booking total of 7500, but two captured payments total 15000.

**Impact:**  
Duplicate or excess captured payments may cause financial reconciliation problems.

**Recommendation:**  
Investigate duplicate payment records and add appropriate payment validation and reconciliation controls.

**Note:** This finding is from the synthetic assessment database, not the live website database.
