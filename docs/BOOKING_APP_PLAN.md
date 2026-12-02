# Sapphire Stayss booking and accounts app: project plan

## Context
- Sapphire Stayss is a 7-room resort in Yelagiri, Tamil Nadu. Website: https://sapphirestayss.in (static site, GoDaddy cPanel, behind Cloudflare).
- About 70 bookings a month: more than 60% are direct (WhatsApp or phone, 50% UPI advance), the rest come through Booking.com (the only OTA whose inventory needs updating).
- Today everything is manual: one person updates inventory, records advances and closes rooms on Booking.com. A double booking has already happened.
- Users: the owner and one manager, both on Android.

## Goal
A simple, free phone app (a PWA installed from Chrome) that:
1. Keeps one correct record of all bookings and stops double bookings.
2. Keeps proper accounts of money received and deductions.

## Hard constraints
- No paid software: no PMS, no channel manager, no Razorpay, no paid WhatsApp bot.
- Do not read bank emails or SMS. Payments are recorded by hand.
- No expense tracking. Only income, plus Booking.com commission and other necessary deductions.
- Keep it simple. Manual steps are fine if they are quick.
- Never ask for passwords or secret links in chat. The owner enters them in the app's settings.

## Rooms (7 physical rooms; prices include breakfast and GST, same rate every day)
| Room | ₹/night | Units |
|---|---|---|
| Deluxe Villa | 5,050 | 1 |
| Deluxe Family Suite | 5,050 | 1 |
| Family Room with Garden View | 3,950 | 1 |
| Double or Twin Room with Mountain View | 2,850 | 1 |
| Double Room with Mountain View | 2,750 | 2 |
| King Room with Mountain View | 2,550 | 1 |

- Check-in and check-out: 12 noon.
- Policies: 50% advance; free cancellation up to 3 days before arrival.

## How it works
**Direct booking**
- The manager taps an empty calendar cell and enters name, phone, guests and rate (about 20 seconds).
- The app blocks any overlapping booking.

**Booking.com bookings**
- Booking.com emails go to sapphirestayin@gmail.com. A Google Apps Script polls every 5 minutes and sends them to the app.
- The emails only contain the reservation number and check-in date (no room, no check-out):
  - New booking: subject `Booking.com - New booking! (<res no>, <check-in date>)`.
  - Cancellation: subject `Booking.com - Canceled booking! (<res no>, <check-in date>)`.
  - Guest messages come from `...@guest.booking.com` and include the guest name, check-in and check-out.
  - "Reservation without credit card details" in a new-booking email means the guest pays at the property.
- If calendar sync is not active, the app creates a card with "add room + nights" (2 taps). Cancellations free the room automatically.

**Calendar sync (Booking.com iCal, free)**
- Booking.com exports each room's calendar, which gives room and dates automatically.
- The app exports direct bookings; Booking.com imports them every 2 hours and closes those dates.
- The app marks a direct booking "✓ Closed on Booking.com" when the export confirms it.
- For bookings within 7 days or on weekends, the app reminds the manager to tap "Import now" or close the room in Pulse.
- Eligibility requires one unit per room type. The owner must ask Booking.com support to split the Double Room (2 units) into two room types. Until then, the app uses email plus a manual "Close on Booking.com" to-do that stays red until ticked.

**Payments**
- Recorded by hand: advance and balance, mode (UPI, cash, bank or card), date, who received it, optional reference.
- Holds expire if no advance arrives within a set number of hours.

## Accounts
- **Per-booking bill:**
  - room (rate × nights), plus extras (campfire, cake and decor, food, extra mattress), minus a discount with a reason
  - total, then paid, then balance due
- **Deductions, to show the net kept:**
  - GST included in the price (if registered)
  - Booking.com commission (% set in settings)
  - GST on commission
  - TCS/TDS (only if Booking.com collects payment)
  - refunds (following the 3-day rule)
- **Daily:** a "cash collected today" total that the manager confirms. Spending is not tracked.
- **Monthly report:**
  - gross received, GST, commission and deductions, refunds, net kept
  - split by direct vs Booking.com, cash vs UPI, and rooms vs extras
  - occupancy (weekday and weekend), average rate, balances owed
- **Exports and documents:** Excel or CSV export for the accountant; PDF receipt or invoice with a running number, shared on WhatsApp.
- **Controls:**
  - nothing is deleted (void or cancel with a reason)
  - an audit log of who changed what and when
  - owner and manager roles (only the owner edits closed days, changes prices or sees full reports)
  - a month lock

## Extras
- **Today screen:** arrivals, departures, balances to collect, rooms to clean, guest requests.
- **One-tap WhatsApp:** `wa.me` links with a prefilled message for the advance request, confirmation, directions and thank-you plus review link. The user presses send. No bot.

## Tech (all free)
- Frontend: PWA (HTML, CSS, JS), installable on Android, with push notifications.
- Backend: Cloudflare Workers + D1 (SQLite). Cloudflare Access handles login for the 2 users. The domain is already on Cloudflare.
- Email reading: a Google Apps Script on the business Gmail that posts parsed Booking.com emails to the Worker.
- iCal: the Worker fetches Booking.com export links every 15 minutes and serves an import `.ics` per room.

## Build rounds
| Round | Scope |
|---|---|
| A | Calendar, bookings, clash blocking, bills with extras and discounts, payments, refunds, logins and roles |
| B | Booking.com email import, iCal sync, commission and deductions, Today screen, WhatsApp buttons |
| C | Receipts and invoices, monthly report, Excel export, month lock, backups |
| Later | Guest self-booking page on the website, own WhatsApp bot on Meta Cloud API (optional) |

## Open questions
1. Is the resort GST-registered? (Rooms up to ₹7,500 a night are normally 5%; confirm with the accountant.)
2. Do Booking.com guests pay at the property, or does Booking.com collect? What is the commission %?
3. Extras price list.
4. Deluxe Villa and Suite: 4 or 5 guests? Booking.com says 5, the website says 4.
5. The UPI ID for advance messages, and the hold time.
6. Existing future bookings to import? Does the accountant use Tally or Excel?
