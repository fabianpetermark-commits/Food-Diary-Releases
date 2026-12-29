# Food Diary – Android releases

This public repository contains published Android release artifacts and update metadata only. The application source code remains in the private `Food-Diary` repository.

## Update manifest

The stable update manifest is `latest.json`.

The app must treat `status: "unreleased"` as “no stable release is available” and must not attempt a download.

A published manifest will have this shape:

```json
{
  "schemaVersion": 1,
  "channel": "stable",
  "status": "released",
  "release": {
    "versionName": "1.0.0",
    "versionCode": 1,
    "minimumVersionCode": 1,
    "publishedAt": "2026-12-30T12:00:00Z",
    "releaseNotes": "https://github.com/fabianpetermark-commits/Food-Diary-Releases/releases/tag/v1.0.0",
    "apk": {
      "fileName": "Food-Diary-1.0.0.apk",
      "url": "https://github.com/fabianpetermark-commits/Food-Diary-Releases/releases/download/v1.0.0/Food-Diary-1.0.0.apk",
      "sha256": "REAL_SHA256_FROM_SIGNED_APK",
      "sizeBytes": 12345678
    }
  }
}
```

All release values must come from the actual signed APK. Never publish placeholder hashes or sizes as a real release.

## Release rules

- Only stable builds originating from the private source repository's `main` branch may be published here.
- APKs must be signed with the production signing key.
- Publish the APK as a GitHub Release asset and update `latest.json` with its exact URL, SHA-256 digest, and byte size.
- Do not commit source code, signing keys, passwords, access tokens, or other secrets here.
- The Android app must verify the downloaded APK's SHA-256 before offering installation.
