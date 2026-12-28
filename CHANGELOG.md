# Changelog

## 2026-12-28 — BabySteps 2.2.7 (draft, not published; owner approval of the wording needed)

- All languages, policy and terms: document date 28 December 2026; policy scope is BabySteps 2.2.7 and earlier versions still in use.
- Policy: export formats (incl. CSV table and paediatrician report) and copies of photos and videos saved to the phone gallery (section 3); older Family data that the server operator can technically read (section 4, referenced from section 13).
- Terms: CSV table, paediatrician report and gallery copies (section 7); annual subscription and one-time lifetime purchase (section 8).
- Before publication: recheck against the released candidate; the data-deletion page is unchanged.

## 2026-12-24 — BabySteps 2.2.6: Android 7 (draft, not published)

- All languages (BABY-Q11): Android 7 and 7.1 also receive 2.2.6, without a new Apple sign-in for iCloud backup; Google Drive backup stays (policy section 4). Without a working Apple session, in-app data or account deletion on Android 7 does not remove the iCloud backup (policy section 14 and data-deletion pages). Document date unchanged.

## 2026-12-24 — BabySteps 2.2.6 (draft, not published)

- All languages: document date 24 December 2026; family consent paragraph moved to section 11 (with the Article 9(2)(a) note in the translations); 365-day inactivity deletion of family pairing and encrypted sync data (section 12); older-client member names described in section 10; Android 7 note (section 4).
- All languages (MOBILE-D38, decision of 2026-12-16): Maciej Siemiński is the sole data controller on iOS and Android; LICENCEPRO POLSKA Sp. z o.o. appears only as the Google Play organisation account and billing party (policy section 1, terms section 1, data-deletion page). Terms and data-deletion page dated 24 December 2026.
- All languages: the policy is accurate for iOS 2.2.6 and for Android up to 2.2.5, with differences from Android 2.2.6 stated separately: scope note; Apple sign-in for iCloud backup on Android (up to 2.2.5 the single-use session token passes through the operator's return page server, which does not store it); Android 7 receives 2.2.5 (draft marker removed); phone system backup; where to give family consent again.

## 2026-11-14 — translations (BabySteps 2.1.0, document version unchanged)

- Full translations of the privacy policy, terms and data-deletion page into de, es, fr, ja, ko, pt (Brazilian), uk and zh (Simplified): `/<lang>/`, `/<lang>/terms/`, `/<lang>/delete-data/` (the former redirect pages `/de/` ... `/zh/` become full policy pages). Document version stays 14 November 2026 (BabySteps 2.1.0).
- Language switcher and `hreflang` added to the PL/EN pages (no change to PL/EN content); `/pl/`, `/en/`, `#pl`, `#en`, `/terms/#pl|#en`, `/delete-data/` unchanged.
- Each translation carries a note that it is provided for convenience and the Polish version prevails (the existing documents state no binding version; to be confirmed by the owner).

## 2026-11-14 — BabySteps 2.1.0

Document version 14 November 2026 for the privacy policy (PL/EN), the terms and the new data-deletion page `delete-data/`. Publication is the owner's authorized push to `main`; record the public readback separately.

- Privacy policy: sign-in (Apple or Google) is optional and never required; sign-in data held on the server (internal profile ID, Apple/Google provider ID, e-mail or Private Relay address, dates); Sign in with Apple on Android through the browser (token, authorization code and one-time ticket held at most 5 minutes); Apple access revocation attempted on deletion for iPhone and Android sign-in; creating a family space requires Premium or an active trial, joining is free; data-deletion section (`#usuwanie-danych` / `#data-deletion`) covering in-app "Delete my data" without sign-in, e-mail requests for users without the app, and deleting iCloud/Drive copies with provider tools.
- Data-deletion page `delete-data/` (PL/EN, Play Console deletion URL), linked from policy section 14. It lists the four items exactly as on the app screen ("Data on this phone", "All BabySteps backups in iCloud", "All BabySteps backups in Google Drive", "Data on the BabySteps server and family membership"), states that a backup item deletes all BabySteps backups in that provider account including other families' backups, and that backups in another provider account are deleted with the provider's tools.
- Terms: section 4 (family space requires Premium or trial) and section 7 ("Delete my data"); document version 14 November 2026.
- Matching store declarations are drafted in the app sprint file `release/PRIVACY-FORMS-210.md`.

## Earlier unreleased notes

- Prepare the 2026-11-02 PL/EN full-release draft: optional Drive/CloudKit/file backups, encrypted Apple authorization and revocation, family entitlement links, photo retention and metadata retained after account deletion. Publication and final app/backend qualification remain open.

- Complete matching PL/EN Apple CloudKit backup, account binding, cloud key access and separate deletion disclosures; prepare the effective legal-document version for guarded publication.

- Prepare BabySteps service terms in Polish and English, with family/content rights, the actual Drive/key model, phrase-file exports, deletion, store subscriptions, consumer rights and support. Keep the Apple Standard EULA, add privacy-page navigation, and require full review and guarded publication.

- Align the PL/EN privacy draft with the Google Drive backup model: its key is stored beside the backup, Google can access its content, and phrase-encrypted file export is separate. Document optional due date/corrected-age fields and Drive deletion; language entry points target the matching bilingual section. Publication and full privacy acceptance remain gated.

- Add static-site preview, publishing and redirect documentation.
- Record that the site requires no environment variables.

Historical publication entries require verified release notes; the policy content date is not publication evidence.
