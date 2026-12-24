# AI-built app launch checklist

A free, practical checklist for founders shipping apps built with AI tools (Lovable, Bolt, Cursor, Replit, v0, Base44 and others). AI gets you to a working demo fast. This list covers what usually breaks when real users arrive.

Maintained by [Drytis](https://drytis.com): build software with AI, finished by real engineers.

---

## 1. Logins and accounts
- [ ] Sign-up, login and logout work on mobile and desktop
- [ ] Password reset links expire and can only be used once
- [ ] Login and reset endpoints are rate limited
- [ ] Sessions end after logout and after a password change
- [ ] Error messages don't reveal which emails have accounts

## 2. Data and permissions
- [ ] Every API route checks *who* is asking, not just whether they're logged in
- [ ] User A cannot read or edit user B's data by changing an ID in the URL
- [ ] Database row-level security / access rules are switched on
- [ ] Admin pages are protected on the server, not only hidden in the UI
- [ ] Automatic database backups are on, and a restore has been tested

## 3. Payments
- [ ] Payments are confirmed on the server (webhooks), not only in the browser
- [ ] Double taps and retries can't charge a customer twice
- [ ] Failed cards, refunds and cancelled subscriptions are handled
- [ ] Live keys are used in production, test keys everywhere else
- [ ] Prices and totals are calculated on the server

## 4. Secrets and security
- [ ] No API keys or secrets in front-end code or the repo
- [ ] Environment variables are set for production (not copied from preview)
- [ ] File uploads are size- and type-limited
- [ ] Inputs are validated on the server
- [ ] Dependencies are updated and scanned for known vulnerabilities

## 5. Errors and reliability
- [ ] Users see a helpful error message, never a blank screen
- [ ] Errors are logged and someone gets alerted
- [ ] Slow third-party APIs have timeouts and retries
- [ ] Capacity limits are enforced (stock, slots, bookings, daily limits)
- [ ] The app has been tested with realistic data and more than one user at once

## 6. Launch basics
- [ ] Custom domain with HTTPS
- [ ] Privacy policy and terms pages
- [ ] Basic analytics installed
- [ ] Page titles, descriptions and a sitemap for search engines
- [ ] A rollback plan if the release goes wrong

---

## Post-launch: your first 7 days
1. Watch error logs daily
2. Check sign-ups and payments end to end once a day
3. Read every support message
4. Fix the top 3 issues before adding features
5. Confirm backups are running
6. Review slow pages and queries
7. Ask 5 real users what confused them

---

### Want an engineer to run this for you?
Drytis engineers review, test and secure AI-built apps before launch. **[Start building free](https://studio.drytis.ai/register)** or read more on the [Drytis blog](https://drytis.com/blog/).

More guides:
- [Launch checklist for Lovable, Bolt or Cursor apps](https://drytis.com/blog/ai-built-app-launch-checklist/)
- [Why AI-built apps break in production](https://drytis.com/blog/why-ai-built-apps-break-in-production/)
- [AI-generated authentication vs Auth0](https://drytis.com/blog/ai-generated-authentication-vs-auth0/)

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Share it freely with credit to Drytis.
