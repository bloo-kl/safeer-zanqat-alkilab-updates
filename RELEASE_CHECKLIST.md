# Manual APK release checklist

Use this checklist for every public release. Do not publish a build just because CI succeeded.

## 1. Select and approve the build

- [ ] Identify the exact successful build run and source commit in the private repository.
- [ ] Download the APK artifact from that run.
- [ ] Verify the APK package ID is `com.safeer.studklab`.
- [ ] Install and manually review the APK on a test device.
- [ ] Obtain explicit approval before publishing.

## 2. Prepare release metadata

- [ ] Confirm the app version name and version code from the approved APK.
- [ ] Calculate SHA-256 from the exact APK file that will be uploaded.
- [ ] Write accurate release notes.
- [ ] Prepare `latest.json` using `manifest.example.json` as the format reference.
- [ ] Replace every example value and checksum placeholder. Never publish the example manifest as live update metadata.

## 3. Publish the GitHub Release

- [ ] Create a GitHub Release in this public repository.
- [ ] Use a version tag such as `v1.2.0`.
- [ ] Attach the approved APK, using the filename referenced by `downloadUrl`.
- [ ] Publish the release.
- [ ] Verify the release page and APK asset are publicly accessible without signing in.
- [ ] Verify the downloaded APK's SHA-256 matches the recorded checksum.

## 4. Publish update metadata

- [ ] Publish the completed `latest.json` at the agreed public URL.
- [ ] Verify its JSON fields and public accessibility.
- [ ] Verify that `downloadUrl` points to the exact APK asset from this release.
- [ ] Verify the checksum against the APK asset one more time.

## Important

- This repository currently contains documentation and an example manifest only.
- No APK release or live `latest.json` has been published yet.
- The app is not connected to this repository by these documentation changes.
- The current in-app update check must be reviewed and updated separately before it can validate SHA-256 or download/install APKs internally.
