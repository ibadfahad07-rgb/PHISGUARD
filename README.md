# PhishGuard

A Flutter mobile app that helps people spot phishing links and scam emails before they click.

Paste or share a link (or the text of an email) into PhishGuard and it gives a risk score with plain-English reasons, saves the result to your history, and teaches you the warning signs to look for next time.

## Features

- **Link scanner:** scores a URL from 0 to 100 using rules that catch common phishing tricks: no HTTPS, raw IP addresses instead of domain names, unusually long domains, piles of subdomains, and words like "verify", "login" or "wallet". Every score comes with the reasons behind it.
- **Email scanner:** paste the text of a suspicious email and it flags urgent pressure ("act now"), requests for passwords or bank details, generic greetings, threats, and suspicious links inside the message.
- **Share to PhishGuard:** share a link from any other app straight into the scanner.
- **Scan history:** sign in with Google to keep your past scans, stored per user in Cloud Firestore.
- **Learn:** short guides on recognising phishing, strong passwords and two-factor authentication.

## Built with

- Flutter and Dart
- Firebase Authentication with Google sign-in
- Cloud Firestore
- `receive_sharing_intent` for share-to-app

## Running it

PhishGuard needs your own Firebase project. Its config files are not included in this repository. Full steps are in [SETUP.md](SETUP.md). In short:

```bash
flutter pub get
flutterfire configure   # creates your own Firebase config
flutter run
```

## Limits

PhishGuard uses local rules, not a live threat database, so a "low risk" result is not a guarantee that a link or email is safe. It has been built and tested on Android; iOS has not been verified.

## License

MIT, see [LICENSE](LICENSE).
