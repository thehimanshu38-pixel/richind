# RICHIND Website Starter

This package contains a responsive frontend starter for the RICHIND-style e-learning platform.

## Pages
- `index.html` — Home
- `courses.html` — Course listing
- `dashboard.html` — Student dashboard
- `checkout.html` — Checkout UI
- `admin.html` — Admin dashboard UI

## Backend integration
The UI is ready to connect to the Laravel backend architecture discussed earlier:
- Authentication
- Courses / Lessons
- Enrollment
- Razorpay Checkout + server-side verification
- Affiliate commissions
- Wallet
- Withdrawals
- Certificates

The checkout button is intentionally a frontend placeholder. Connect it to the previously created `CheckoutController` and Razorpay verification endpoint before accepting real payments.

## Run
Open `index.html` in a browser, or serve the folder with any static web server.

For production, move the frontend into your Laravel Blade/Vite structure and connect the forms/controllers to the database.
