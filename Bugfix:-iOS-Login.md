Notes on solving iOS login for Google Firebase:

- Problem: Google blocks embedded browsers from logging in

Proposed solution:
- Login (to iOS layer) using Firebase Auth Library
- Get auth token
- Send auth token to WkWebView
- WKWebView sends API request to backend, to exchange that token (with iOS audience) for a new custom token
- Login to WKWebView using a custom token

