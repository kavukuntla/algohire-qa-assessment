
-- Algohire QA Engineer Take-Home Assessment
-- Database: PostgreSQL
-- Purpose: Required SQL queries and data-quality audit

-- =====================================================
-- QUERY 1: Room-wise confirmed bookings and total value
-- =====================================================

SELECT
    r.id,
    r.room_number,
    r.room_type,
    COUNT(b.id) AS confirmed_booking_count,
    COALESCE(SUM(b.totalprice), 0) AS total_booked_value
FROM rooms r
LEFT JOIN bookings b
    ON r.id = b.room_id
    AND LOWER(b.status) = 'confirmed'
GROUP BY r.id, r.room_number, r.room_type
ORDER BY r.id;


-- =====================================================
-- QUERY 2: Guests with more than one booking
-- =====================================================

SELECT
    g.id,
    g.name,
    COUNT(b.id) AS booking_count
FROM guests g
JOIN bookings b
    ON g.id = b.guest_id
GROUP BY g.id, g.name
HAVING COUNT(b.id) > 1
ORDER BY booking_count DESC;


-- =====================================================
-- QUERY 3: Rooms available for the requested stay
-- Stay: 12 March 2026 to 14 March 2026
-- =====================================================

SELECT
    r.id,
    r.room_number,
    r.room_type
FROM rooms r
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.room_id = r.id
      AND LOWER(b.status) = 'confirmed'
      AND b.checkin < DATE '2026-03-14'
      AND b.checkout > DATE '2026-03-12'
)
ORDER BY r.id;


-- =====================================================
-- QUERY 4: Room-wise nights booked during March 2026
-- =====================================================

SELECT
    r.id,
    r.room_number,
    COALESCE(
        SUM(
            GREATEST(
                0,
                LEAST(b.checkout, DATE '2026-04-01')
                - GREATEST(b.checkin, DATE '2026-03-01')
            )
        ), 0
    ) AS nights_booked
FROM rooms r
LEFT JOIN bookings b
    ON r.id = b.room_id
    AND LOWER(b.status) = 'confirmed'
    AND b.checkin < DATE '2026-04-01'
    AND b.checkout > DATE '2026-03-01'
GROUP BY r.id, r.room_number
ORDER BY r.id;


-- =====================================================
-- DATA QUALITY AUDIT
-- =====================================================

-- 1. Duplicate room numbers
SELECT room_number, COUNT(*) AS duplicate_count
FROM rooms
GROUP BY room_number
HAVING COUNT(*) > 1;


-- 2. Invalid booking date ranges
SELECT id, room_id, checkin, checkout
FROM bookings
WHERE checkout <= checkin;


-- 3. Bookings referencing non-existing rooms
SELECT b.id, b.room_id
FROM bookings b
LEFT JOIN rooms r ON r.id = b.room_id
WHERE r.id IS NULL;


-- 4. Bookings referencing non-existing guests
SELECT b.id, b.guest_id
FROM bookings b
LEFT JOIN guests g ON g.id = b.guest_id
WHERE g.id IS NULL;


-- 5. Duplicate guest email addresses
SELECT
    LOWER(TRIM(email)) AS normalized_email,
    COUNT(*) AS duplicate_count
FROM guests
WHERE email IS NOT NULL
GROUP BY LOWER(TRIM(email))
HAVING COUNT(*) > 1;


-- 6. Invalid email addresses
SELECT id, name, email
FROM guests
WHERE email IS NULL
   OR email NOT LIKE '%_@_%._%';


-- 7. Payments that do not reconcile with booking totals
SELECT
    b.id AS booking_id,
    b.totalprice AS booking_total,
    COALESCE(
        SUM(CASE WHEN LOWER(p.status) = 'captured'
                 THEN p.amount ELSE 0 END), 0
    ) AS captured_payment_total,
    COUNT(p.id) FILTER (
        WHERE LOWER(p.status) = 'captured'
    ) AS captured_payment_count
FROM bookings b
LEFT JOIN payments p ON p.booking_id = b.id
GROUP BY b.id, b.totalprice
HAVING COALESCE(
    SUM(CASE WHEN LOWER(p.status) = 'captured'
             THEN p.amount ELSE 0 END), 0
) <> b.totalprice;


-- 8. Orphan payments
SELECT p.id, p.booking_id, p.amount, p.status
FROM payments p
LEFT JOIN bookings b ON b.id = p.booking_id
WHERE b.id IS NULL;


-- 9. Orphan messages
SELECT m.id, m.guest_id, m.subject
FROM messages m
LEFT JOIN guests g ON g.id = m.guest_id
WHERE g.id IS NULL;


-- 10. Rooms with missing or zero prices
SELECT id, room_number, room_type, price
FROM rooms
WHERE price IS NULL OR price <= 0;
