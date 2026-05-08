# dynamic-shell-app-content

This repository is the **content payload** for [dynamic-shell-app](https://github.com/boscoad/dynamic-shell-app).

It is served as a public CDN via GitHub raw and is consumed by the mobile app at startup.

## How it works

The mobile app downloads `manifest.json` on every launch. The manifest lists every content file with its SHA-256 hash. Only files whose hash changed since the last sync are re-downloaded — this is called **delta sync**.

## Structure

```
├── manifest.json            ← Auto-generated version index + file hashes
├── config/
│   ├── theme.json           ← Colors, typography, spacing, border-radius
│   └── navigation.json      ← Tab bar structure + modal screens
└── screens/
    ├── home.json
    ├── explore.json
    ├── profile.json
    └── settings.json
```

## Updating content

```bash
# 1. Edit any file
nano screens/home.json

# 2. Regenerate manifest (run from the main app repo)
npm run generate-manifest
# or directly:
node scripts/generate-manifest.js

# 3. Commit and push — the app picks up changes within the cache TTL (1 hour)
git add . && git commit -m "update: <what changed>" && git push
```

## Content Base URL

```
https://raw.githubusercontent.com/boscoad/dynamic-shell-app-content/main
```
