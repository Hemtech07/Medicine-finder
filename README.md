# The Formulary — Medicine Index

A medicine finder app: search medicines, group by active ingredient, find substitutes, import/export JSON. Data is stored on-device, with optional sync to a private GitHub repo.

## Install on Android (PWA)
1. Host with GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).
2. Open the site URL in Chrome on Android.
3. Menu (⋮) → **Install app** / **Add to Home screen**.
It then opens full-screen like a normal app and works offline.

## Build a real APK (optional, Capacitor)
```
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init Formulary com.example.formulary --web-dir=www
mkdir www && cp index.html sw.js manifest.webmanifest icon-*.png www/
npx cap add android
npx cap sync
npx cap open android   # build the APK in Android Studio
```

## Disclaimer
Personal reference only. Not medical advice.
