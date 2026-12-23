# BookingsXP for Google Tag Manager

A Google Tag Manager tag template for [BookingsXP](https://bookingsxp.com), the booking widget and conversion tracking add-on for Microsoft Bookings.

- **Floating booking button**: adds a "Book now" button that opens your Microsoft Bookings page as a widget, using a saved BookingsXP widget ID or just your public Bookings link.
- **Loader only**: loads the BookingsXP script for widgets already on your page.

Either way, every booking step is pushed to the `dataLayer` as `bookingsxp.<name>`, for example `bookingsxp.booking_completed`, with the service, time and booking reference. Use a Custom Event trigger on `bookingsxp.booking_completed` to fire GA4, Google Ads or any other tag when someone books.

## Set up
1. In Google Tag Manager, open **Templates → Tag Templates → Search Gallery** and add **BookingsXP**.
2. Create a tag from it, enter your widget ID (from the BookingsXP dashboard) or your Microsoft Bookings page link, and fire it on **All Pages**.
3. For conversions, add a Custom Event trigger `bookingsxp.booking_completed`. The Data Layer Variables are listed in the [GTM guide](https://bookingsxp.com/docs/gtm-ga4).

## Permissions
- Injects `https://bookingsxp.com/embed/v1.js`.
- Calls `window.BookingsXP.render`.
- Logs to the console in debug mode only.

BookingsXP is an offering by Cognesio. It is independent and not affiliated with or endorsed by Microsoft or Google. Support: hello@bookingsxp.com
