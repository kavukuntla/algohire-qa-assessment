
# Product Understanding – Hotel Booking Website

## 1. User Types and Their Goals

### Guest
- Browse available rooms and view room details.
- Check room availability for selected dates.
- Make a reservation by entering personal and booking details.
- Contact the property owner with questions.

### Property Owner / Admin
- Manage room information and room availability.
- View and manage guest bookings.
- Review and respond to guest messages.
- Maintain accurate booking information.

Note: Admin workflows are inferred from the assessment requirements because admin access was not available during testing.

### Potential Guest
- Compare room types, prices and facilities.
- Check whether the property meets their requirements.
- Decide whether to book or contact the owner.

## 2. Core User Flows

### Browsing Rooms
1. Open the website.
2. View the available rooms.
3. Select a room.
4. Review room details, price and facilities.

### Booking a Room
1. Select check-in and check-out dates.
2. Check room availability.
3. Enter guest details.
4. Submit the reservation.
5. Verify the booking confirmation.

### Contacting the Owner
1. Open the contact section.
2. Enter name, email, phone number and message.
3. Submit the form.
4. Verify the success response.

### Admin Management
1. Open the admin login page.
2. Authenticate using valid credentials.
3. Manage rooms, bookings and messages.
4. Save changes and verify that updates are reflected.

Admin workflow could not be fully verified because login attempts returned 401 Unauthorized.

## 3. Top 5 Product Risks

| Rank | Risk | Business / Guest Impact |
|---|---|---|
| 1 | Incorrect room availability | Guests may attempt to book unavailable rooms or miss valid bookings. |
| 2 | Incorrect booking dates or confirmation | Guests may receive incorrect reservations, causing confusion and loss of trust. |
| 3 | Booking data not saved correctly | Reservations may be lost or contain incorrect information. |
| 4 | Contact form accepts invalid information | The owner may receive unusable guest contact details. |
| 5 | Admin cannot manage bookings or messages | The owner may be unable to operate the property effectively. |

## 4. Assumptions

- Guests can browse rooms without logging in.
- A successful reservation should display a confirmation.
- Check-out must be later than check-in.
- Room availability should be checked before confirming a reservation.
- Admin users require authentication to access management features.
- Guest contact information should be validated before submission.

## 5. Questions for the Product Owner

1. Can guests modify or cancel an existing booking?
2. How is room availability updated after a booking?
3. Can multiple guests reserve the same room for overlapping dates?
4. What are the rules for booking date validation?
5. What permissions are available to different admin users?
6. Are there specific validation rules for guest phone numbers and email addresses?
7. What should happen if a booking request fails?

## 6. Testing Environment

- Product: Hotel booking practice website
- Website: https://automationintesting.online/
- Browser: Chrome
- Operating System: Windows
- Device: Laptop

Admin access was restricted during testing, so admin functionality is documented as an unverified workflow rather than confirmed behaviour.
