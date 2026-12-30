# Birthday Butler website

Static GitHub Pages site for the Birthday Butler app. The Pages workflow
publishes this repository from pushes to `main` and can also be run manually.

Expected project-site URL:

`https://curleybracketsengineering.github.io/birthdaybutler-site/`

Before enabling public Pages or submitting the app:

- Replace `SUPPORT_EMAIL_TO_BE_CONFIRMED` in `support.html` with a real,
  monitored support inbox (it also serves as the privacy contact).
- Review the privacy policy against the final release and legal/operator details.
- Confirm the product claims, copyright/footer name, support route, and live URLs.
- Configure this repository's GitHub Pages settings to use **GitHub Actions**.
- `images/celebrations-screen.png` is an iPhone 16 / iOS 18.6 simulator capture
  using deterministic sample fixtures.
- `images/parent-recipient-screen.png` is a capture from the parent-link UI test
  on iPhone 16 / iOS 18.6. The test verifies selecting a parent as a child's
  greeting recipient; it does not send a message. Both images use sample data,
  not production-user data, and are not final App Store Connect screenshot assets.

The Pages URLs for the policy and support page will be:

- `/birthdaybutler-site/privacy.html`
- `/birthdaybutler-site/support.html`
