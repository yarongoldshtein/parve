# Google Play kit – פרווה

Everything needed to publish Parve on Google Play. Images are in this folder; the steps that only the account owner can do are in **Release steps** at the end.

| | |
|---|---|
| App ID | `com.yarongoldshtein.parve` (permanent) |
| Privacy policy | https://yarongoldshtein.github.io/parve/privacy.html |
| Category | Lifestyle |
| Price | Free, no ads, no in-app purchases |
| Upload key | Kept on your computer, outside the repo – back it up (GitHub secrets `UPLOAD_KEYSTORE_BASE64`, `UPLOAD_STORE_PASSWORD`) |

## Store listing (Hebrew, default language: עברית – he-IL)

**App name** (30 max): `פרווה – טיימר בשרי חלבי`

**Short description** (80 max):
```
כמה זמן עוד בשרי? טיימר שמראה מתי אפשר לאכול חלבי, ומתי בשרי אחרי חלב.
```

**Full description:**
```
פרווה עוזרת לדעת מתי אפשר לאכול חלבי אחרי בשר, ובשרי אחרי חלב.

אכלתם עוף או בקר? לוחצים "אכלתי" והטיימר סופר את זמן ההמתנה. כשהזמן עובר מקבלים הודעה: אתם שוב פרווה.

• שלושה טיימרים: עוף, בקר וחלבי, כל אחד עם זמן המתנה משלו (שעה עד שש שעות, או זמן מותאם אישית)
• התחלתם לאכול קודם? בוחרים את שעת ההתחלה, והטיימר נספר ממנה
• סמל קטן בשורת המצב וספירה לאחור בהתראה, עם כפתור עצירה
• ווידג'טים למסך הבית בארבעה גדלים
• אפשר להסתיר טיימרים שלא צריך, ולכבות צליל או רטט
• עובד גם אחרי הפעלה מחדש של הטלפון
• בעברית, בלי פרסומות, בלי חשבון, ובלי שום מידע שיוצא מהטלפון
```

**Graphics**
- App icon: `icon-512.png` (512 × 512)
- Feature graphic: `feature-graphic.png` (1024 × 500)
- Phone screenshots: `screenshots/01…04` (1080 × 1920)

## App content forms

**Data safety**
- Does the app collect or share user data? **No.** The app has no internet access; settings and timers stay on the phone.

**Content rating (IARC questionnaire)**
- Category: *Utility, productivity, communication or other*. Answer **No** to every question (no violence, sexual content, language, drugs, gambling, user interaction, location sharing, or purchases). Expected rating: everyone (3+).

**Target audience:** 18 and over (avoids the extra Families-policy requirements; the app is meant for adults).

**Other declarations**
- Ads: **No ads.**
- App access: **All functionality is available without special access.**
- Permissions: `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM` (optional, for an on-time PARVE notification; the core function is a timer), `RECEIVE_BOOT_COMPLETED` (keeps a running timer after reboot). No foreground-service or location declarations are needed.

## Release steps (account owner)

1. **Create a developer account** at https://play.google.com/console (one-time $25, identity verification).
2. **Create the app:** name `פרווה`, default language Hebrew, *App*, *Free*. Accept the declarations.
3. **Build the bundle:** on GitHub, *Actions → Release (Google Play) → Run workflow*. Download the `parve-release` artifact; upload `app-release.aab`. Keep `mapping.txt` (upload it under *App bundle explorer → Downloads → ReTrace mapping file* so crash reports are readable).
4. **Play App Signing:** accept the default (Google creates and keeps the app-signing key). The bundle you upload is signed with your upload key.
5. **Fill in** *Store listing*, *Privacy policy*, *App content* (the forms above).
6. **Closed test:** new personal accounts must run a closed test with **at least 12 testers for 14 days** before production. Create the track, add testers' Gmail addresses, share the opt-in link.
7. **Apply for production** once the 14 days are over, then roll out.

Each upload needs a higher version code. It's the number of commits, so commit, push, and run the Release workflow again for every new upload.

Installing from Google Play replaces your sideloaded copy only after you uninstall it once (Play's copy is signed with Google's key).
