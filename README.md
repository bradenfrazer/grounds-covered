# grounds-covered

The public support site for Grounds Covered, a private coffee journal for
iPhone. Plain HTML and CSS, no build step, no JavaScript, no third-party
requests.

- `index.html` — Support URL
- `privacy/index.html` — Privacy Policy URL
- `styles.css` — shared by both pages

## First publish

1. Create a **public** repository named `grounds-covered` on GitHub with no
   README or license, so the first push has somewhere to go.
2. From this folder:

   ```sh
   git init -b main
   git add .
   git commit -m "Add support and privacy pages"
   git remote add origin git@github.com:<username>/grounds-covered.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then save.
5. Wait for the first deployment, then check both URLs:
   - `https://<username>.github.io/grounds-covered/`
   - `https://<username>.github.io/grounds-covered/privacy/`
6. Paste them into App Store Connect:
   - **App Information → Support URL**
   - **App Privacy → Privacy Policy URL**

GitHub Pages adds HTTPS automatically. Allow a few minutes for the certificate
on the first deployment.

## Change the contact address

The address appears in both HTML files:

```sh
grep -rn "bradenfrazer+support@gmail.com" .
```

Every result should be intentional. The same address is set in the app at
`grounds-covered-ios/Grounds Covered/Grounds Covered/Core/Support/SupportContact.swift`,
which drives the Settings row. Keep the site and the app in agreement.

## Keep three things aligned

The policy text, the App Privacy answers in App Store Connect, and the app's
`PrivacyInfo.xcprivacy` describe the same data. If one changes, change the
others:

- Precise location
- Photos or videos
- Other user content (shop names, drink names, notes, ratings)

All three are declared as linked to identity, not used for tracking, collected
for App Functionality.

## Preview locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Check both pages in light and dark appearance, at a phone width, and with the
keyboard alone (Tab and Return should open each question).
