Notes on solving iOS login for Google Firebase:

- Problem: Google blocks embedded browsers from logging in

Simple solution:
- Login (to iOS layer) using Firebase Auth Library
- Intercept the real login request, and present the native Google login.
- Get the auth token, and pass to the WKWebView to log in.

## Code

```swift
func handleGoogleLogin(webView: WKWebView) {
            guard let clientID = FirebaseApp.app()?.options.clientID else {
                return
            }
            
            // Create Google Sign In configuration object.
            let config = GIDConfiguration(clientID: clientID)
            GIDSignIn.sharedInstance.configuration = config
            
            guard let rootViewController = self.webView?.window!.rootViewController else {
                print("Error: No root view controller found")
                return
            }
            
            GIDSignIn.sharedInstance.signIn(withPresenting: rootViewController) { result, error in
                if let error = error {
                    print("Error signing in: \(error.localizedDescription)")
                    return
                }
                
                guard let result = result else {
                    print("No result found after sign in")
                    return
                }
                
                let user = result.user
                guard let idToken = user.idToken else {
                    print("ID token is nil")
                    return
                }
                
                // Load the URL with the ID token as a query parameter
                let loginUrlString = "https://instacalc.com/login.html?idToken=\(idToken.tokenString)"
                print(loginUrlString)
                if let loginUrl = URL(string: loginUrlString) {
                    DispatchQueue.main.async {
                        self.webView?.load(URLRequest(url: loginUrl))
                    }
                }
            }
        }

func webView(_ webView: WKWebView, decidePolicyFor navigationAction: WKNavigationAction, decisionHandler: @escaping (WKNavigationActionPolicy) -> Void) {
            guard let url = navigationAction.request.url else {
                decisionHandler(.cancel)
                return
            }
            
            guard url.scheme?.lowercased() == "http" || url.scheme?.lowercased() == "https" else {
                decisionHandler(.allow)
                return
            }
            
            let host = url.host?.lowercased()
            
            if url.absoluteString.contains("/__/auth/handler"),
               url.absoluteString.contains("providerId=google.com"),
               url.absoluteString.contains("authType=signIn") {
                decisionHandler(.cancel)
                handleGoogleLogin(webView:webView)
                return
            }
            
            if allowedHosts.contains(where: { host?.contains($0) == true }) {
                decisionHandler(.allow)
            }
            else {
                DispatchQueue.main.async {
                    let safariViewController = SFSafariViewController(url: url)
                    safariViewController.delegate = self // Set the delegate
                    if let windowScene = UIApplication.shared.connectedScenes.first as? UIWindowScene,
                       let window = windowScene.windows.first {
                        window.rootViewController?.present(safariViewController, animated: true, completion: nil)
                    }
                }
                
                decisionHandler(.cancel)
            }
        }
```

In `login.html`:

```js
// if ?idToken=<> is in the URL, use it to sign in
            let urlParams = new URLSearchParams(window.location.search);
            let idToken = urlParams.get('idToken');
            if (idToken) {
                document.getElementById("debug").classList.remove("hidden");
                // debug("Processing ID token: " + idToken);
                processGoogleIdToken(idToken);
            }

            function debug(msg) {
                document.getElementById("debug").innerHTML += msg + "<br/>";
            }

            function processGoogleIdToken(idToken) {
                const cred = firebase.auth.GoogleAuthProvider.credential(idToken);

                firebase.auth().signInWithCredential(cred)
                    .then(function (userCredential) {
                        // User signed in successfully
                        const user = userCredential.user;

                        window.location.href = "/";
                        // debug('User signed in: ' + user.uid);
                        // Perform any additional actions or UI updates
                    })
                    .catch(function (error) {
                        // Handle any errors during sign-in
                        debug('Error signing in:' + error?.message);
                    });
            }
```