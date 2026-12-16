# Denise Bosanko

**Senior QA Automation Engineer · SDET**  
Jacksonville Beach, Florida · [LinkedIn](https://www.linkedin.com/in/denise-bosanko/) · [Email](mailto:deny.bosanko@gmail.com)

I build automated tests for mobile apps, web applications and APIs. Over 20 years in technology, I’ve worked in e-commerce, banking, financial services and telecommunications. I’ve led multicultural teams of up to 18 QA professionals and helped build a quality engineering practice that grew to 56 people.

## What I’m building and testing

I develop **Doora**, a marketplace for cleaning services. Customers book services in one iOS app, providers manage jobs in another, and an admin team can review operations on the web. The source repositories are private.

A question I work on is **what happens when a customer reschedules a booking and payment authentication is interrupted?** I test whether the customer can resume the booking, whether other accounts are kept out and whether an expired booking releases the provider’s time slot.

| Area | What I check | Tools |
| --- | --- | --- |
| iOS | Booking recovery, stale feature flags and location permissions | Swift, SwiftUI, Xcode, Firebase Remote Config |
| Backend | Booking state transitions, account access and database transactions | Node.js, Firestore Emulator, BDD |
| Payments | Authorization, 3D Secure, deferred capture and refunds | Stripe test mode |
| Web | Authenticated end-to-end tests for the admin application | Playwright, GitHub Actions |

### Selected development test runs

- **Booking recovery** — 32 focused tests passed in the customer app’s iOS simulator, including missing configuration values and failed refreshes.
- **Arrival verification** — 28 provider app tests covered cases such as denied permissions, timeouts and inaccurate GPS readings. The backend validation included 72 workflow and regression tests plus 15 transaction and database rules tests.

These figures describe individual development runs. They are not a measure of overall test coverage.

## Additional experience

- **Automation** — Python, TypeScript, JavaScript, pytest, Selenium, Appium, Cypress and Maestro
- **API and performance testing** — REST, Postman, Newman, JMeter and SQL
- **Quality leadership** — regression strategy, mentoring, quality metrics and cross-functional delivery

I’m open to senior QA automation, SDET, mobile QA and quality engineering lead roles. I’m authorized to work in the United States without employer sponsorship.
