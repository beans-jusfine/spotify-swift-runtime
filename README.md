# Spotify iOS 15 Swift runtime extractor (v2)

This workflow is a diagnostic extractor for the real arm64 iPhoneOS
`libswift_StringProcessing.dylib` shipped with Xcode 16.4. It searches both
`usr/lib/swift/iphoneos` and the legacy `usr/lib/swift-5.0/iphoneos` layout,
following symlinks, and rejects simulator binaries and text-based SDK stubs.

## Use

1. In the temporary GitHub repository created for the Spotify compatibility work,
   replace `.github/workflows/extract-swift-stringprocessing.yml` with the YAML
   in this package.
2. Commit the change.
3. Open **Actions** → **Extract iOS StringProcessing Runtime** → **Run workflow**.
4. If it succeeds, download the `swift-stringprocessing-iphoneos-xcode16.4-v2`
   artifact ZIP and upload it here.
5. If it fails, copy the complete log from **Find and validate the device runtime**.

The workflow does not modify Spotify or create a patched IPA. We still need to
inspect the dylib's platform, minimum OS, dependencies, and required exports
before embedding it in the app.
