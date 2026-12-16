# MailShield AI — Spam Email Detector

A responsive, browser-only educational spam email classification project.

## Features
- Email text input and one-click analysis
- Multinomial Naive Bayes classifier implemented in JavaScript
- Spam / likely-not-spam prediction and estimated confidence
- Suspicious-word indicators and recent session history
- Responsive mobile/desktop layout
- No server and no external libraries required

## Run locally
Open `index.html` in a modern browser. No installation is required.

## Publish free with GitHub Pages
1. Create a **public** GitHub repository, for example `mailshield-ai`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then Save.
6. Wait for deployment; use the URL shown in the Pages section.

Official guide: https://docs.github.com/en/pages/quickstart

## Important model limitations
This is a learning prototype trained on a tiny, hand-written example corpus embedded in the JavaScript. It is useful for demonstrating the Naive Bayes concept and testing the interface, but it is **not** a production-grade email security product. Its confidence is a model score, not a calibrated guarantee. It may misclassify messages. A stronger version should be trained and evaluated on a large, licensed, labelled dataset with precision, recall, F1-score, and a held-out test set.

## Privacy
Email text is processed in the browser and is not sent to a server by this project. Avoid pasting real private emails, passwords, OTPs, or financial information into public demos.
