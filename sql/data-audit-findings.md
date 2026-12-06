
# Data Quality Audit Findings

## 1. Overview

**Database:** PostgreSQL  
**Scope:** Rooms, guests, bookings, payments and messages  
**Purpose:** Identify data-integrity, validation and reconciliation issues.

The following findings are based on the synthetic database supplied with the assessment. They should not be interpreted as defects in a live production database.

## 2. Findings

### Finding 1: Duplicate room numbers

- **Observation:** Room number 101 occurs twice.
- **Affected room IDs:** 1 and 6.
- **Risk:** Room identification may become ambiguous during booking, reporting and inventory management.
- **Recommendation:** Add a UNIQUE constraint on room_number if room numbers must be unique.

### Finding 2: Invalid booking date ranges

- **Observation:** Booking ID 3 has checkout earlier than check-in.
- **Observation:** Booking ID 4 has the same check-in and checkout date.
- **Risk:** Incorrect booking duration, availability calculations and revenue reporting.
- **Recommendation:** Validate that checkout is strictly later than check-in.

### Finding 3: Orphan room reference

- **Observation:** Booking ID 6 references room_id 9, which does not exist.
- **Risk:** Booking cannot be reliably associated with a room.
- **Recommendation:** Enforce a foreign key from bookings.room_id to rooms.id.

### Finding 4: Orphan guest reference

- **Observation:** Booking ID 7 references guest_id 42, which does not exist.
- **Risk:** Guest and booking records cannot be reliably associated.
- **Recommendation:** Enforce a foreign key from bookings.guest_id to guests.id.

### Finding 5: Duplicate guest email

- **Observation:** The normalized email rahul.verma@example.com appears for guest IDs 1 and 4.
- **Risk:** Duplicate customer profiles and incorrect booking history.
- **Recommendation:** Normalize email addresses and enforce uniqueness where business rules require it.

### Finding 6: Invalid email format

- **Observation:** Guest ID 5, Fatima Khan, has email fatima.khanexample.com.
- **Risk:** Customer communication and account verification may fail.
- **Recommendation:** Add email-format validation before saving guest records.

### Finding 7: Payment reconciliation mismatch

- **Observation:** Booking ID 2 has a booking total of 7,500, but captured payments total 15,000 across two captured payment records.
- **Risk:** Potential duplicate charging and financial reporting inaccuracies.
- **Recommendation:** Investigate duplicate payment processing and implement payment idempotency controls.

### Finding 8: Orphan payment

- **Observation:** Payment ID 7 references booking ID 15, which does not exist.
- **Payment amount:** 4,000.
- **Status:** Captured.
- **Risk:** Captured payment cannot be associated with a valid booking.
- **Recommendation:** Enforce payment-to-booking referential integrity and investigate reconciliation exceptions.

### Finding 9: Orphan message

- **Observation:** Message ID 3 references guest ID 99, which does not exist.
- **Subject:** Refund request.
- **Risk:** Customer communication may become disconnected from the correct guest record.
- **Recommendation:** Validate guest references before saving messages.

### Finding 10: Missing or zero room prices

- **Observation:** Room ID 5 has a NULL price.
- **Observation:** Room ID 7 has a price of zero.
- **Risk:** Incorrect pricing, booking totals and revenue calculations.
- **Recommendation:** Define valid pricing rules and add appropriate NOT NULL and CHECK constraints.

## 3. Additional Payment Reconciliation Observations

The payment reconciliation query also identified:

- Booking ID 8: Booking total 21,000; captured payment total 25,000.
- Booking IDs 3, 4, 7, 10 and 11: No captured payment records.

These records require investigation against the intended payment lifecycle. A missing captured payment is not automatically a defect if the booking is unpaid or payment is pending.

## 4. API Comparison

Two related validation observations were reproduced in the Restful Booker API:

| Test | Actual API response | Observation |
|---|---|---|
| Booking with checkout earlier than check-in | HTTP 200 | Invalid date range was accepted |
| Booking with totalprice = 0 | HTTP 200 | Zero booking total was accepted |

These API tests demonstrate validation gaps in the tested API. The sample SQL database uses a different schema and data model, so these observations are related validation comparisons, not proof that the same records exist in both systems.

## 5. Overall Recommendations

1. Enforce primary key and foreign key constraints.
2. Add validation for booking date ranges.
3. Prevent duplicate room identifiers and guest emails where required.
4. Validate payment amounts and prevent duplicate captured transactions.
5. Add appropriate constraints for room pricing.
6. Introduce automated data-integrity and payment-reconciliation checks.
7. Log and investigate orphan records and inconsistent booking/payment statuses.

## 6. Conclusion

The sample database contains several data-integrity and reconciliation issues that could affect booking accuracy, customer records, room availability and financial reporting.

The findings should be prioritized according to business impact, with payment mismatches, invalid booking dates and orphan references receiving particular attention.
