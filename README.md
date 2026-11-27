# grounds-covered

The public support site for Grounds Covered, a private coffee journal for
iPhone. Plain HTML and CSS, no build step, no JavaScript, no third-party
requests.

- `index.html` — Support URL
- `privacy/index.html` — Privacy Policy URL
- `styles.css` — shared by both pages

## Publishing

Live, built from `main` / root by GitHub Pages:

- Support: <https://bradenfrazer.github.io/grounds-covered/>
- Privacy: <https://bradenfrazer.github.io/grounds-covered/privacy/>

To update, edit the files, commit, and push to `main`. Pages rebuilds in about a
minute:

```sh
git add .
git commit -m "Update the support page"
git push
```

The repository is public and Pages is already enabled (Settings → Pages →
**Deploy from a branch**, `main`, `/ (root)`). GitHub Pages adds HTTPS
automatically.

Both URLs still need to be pasted into App Store Connect once the app record
exists:

- **App Information → Support URL**
- **App Privacy → Privacy Policy URL**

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
`PrivacyInfo.xcprivacy` all say the same thing: **the app collects no data.**
There is no server and no third-party SDK; the journal lives in the user's
private CloudKit database, which the developer cannot read. App Store Connect
should therefore answer "No" to data collection, and the manifest's
`NSPrivacyCollectedDataTypes` should stay empty.

If a backend, analytics, crash reporting, advertising SDK, or shared CloudKit
database is ever added, update all three in the same release. A manifest that
declares data while the questionnaire says "none" (or the reverse) is the kind
of mismatch review checks for.

## Preview locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Check both pages in light and dark appearance, at a phone width, and with the
keyboard alone (Tab and Return should open each question).
