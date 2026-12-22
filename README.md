# CostShare Releases

Official release repository for **CostShare**, an Android app for tracking personal and shared expenses, splitting bills, and settling group balances.

This repository hosts **compiled Android APK installers only**. The application source code is not hosted here. Every official build is published as a GitHub Release with an attached APK.

## Download the latest version

1. Open the [latest release](https://github.com/fanalis93/cost_share_release/releases/latest).
2. Under **Assets**, download the file named `costshare_v<version>.apk` (for example, `costshare_v1.2.0.apk`).
3. Install it on your Android device (see [Installing on Android](#installing-on-android)).

Direct download URLs follow this pattern:

```text
https://github.com/fanalis93/cost_share_release/releases/download/v<version>/costshare_v<version>.apk
```

All releases are listed on the [Releases page](https://github.com/fanalis93/cost_share_release/releases).

## Installing on Android

1. Download the APK on your Android device.
2. Open the downloaded file from your browser's downloads list, notification shade, or the Files app.
3. If Android blocks the install, allow your browser or file manager to install unknown apps:
   - **Settings → Apps → Special app access → Install unknown apps** (the exact path varies by device manufacturer), then enable it for the app you are using to open the APK.
4. Tap **Install**. To update an existing installation, tap **Update** instead.
5. If Google Play Protect shows a warning, continue only if the APK came from this repository.

### Updating an existing install

Installing a newer official APK over an older official build updates the app in place and normally keeps your existing data. Keep these points in mind:

- The package name is `com.costshare.app`.
- Official builds are signed with the same release key, so newer versions can be installed over older ones.
- Do not uninstall the app unless necessary; uninstalling removes local app data.
- Builds signed with a different key cannot be installed over an official build and will fail with "App not installed" or a signature mismatch.

## How in-app updates work

The app's **About** screen checks the `app_config` table in Supabase for the latest Android release:

- If `latest_version` is newer than the version installed on the device, the app shows **Update available** along with the release notes.
- Tapping **Download update** opens the release's GitHub APK URL in the device browser, where you can download and install the APK.
- If the installed version matches the latest published version, the app shows **You're up to date**.
- Native updates are delivered as full APK installs; the app does not install APKs silently.

The current release metadata row has this shape:

```json
{
  "platform": "android",
  "latest_version": "1.2.0",
  "download_url": "https://github.com/fanalis93/cost_share_release/releases/download/v1.2.0/costshare_v1.2.0.apk",
  "notes": "Bug fixes and improvements."
}
```

## Release naming and conventions

| Item | Format | Example |
| --- | --- | --- |
| Git tag | `v<major>.<minor>.<patch>` | `v1.2.0` |
| Release title | `CostShare <version>` | `CostShare 1.2.0` |
| APK asset | `costshare_v<version>.apk` | `costshare_v1.2.0.apk` |
| Platform | Android (`com.costshare.app`) | `android` |

- Version numbers match the app's user-facing `expo.version` (`versionName` on Android).
- Each release contains one APK asset for that version.
- Release notes are shown on the GitHub release page and in the app's update card.
- Older releases remain available for rollback and manual installation.

## Verifying a download

- Download APKs only from the **Releases** page of this repository. Avoid mirrors, forwarded files, or unofficial links.
- Confirm that the release tag and APK filename refer to the same version, for example tag `v1.2.0` and asset `costshare_v1.2.0.apk`.
- Confirm the downloaded file size matches the size shown next to the asset on the release page.
- The app links to `github.com/fanalis93/cost_share_release`, which redirects GitHub-hosted assets through `objects.githubusercontent.com`.

## Troubleshooting

### "App not installed" or installation fails

- The APK may be incomplete; delete it and download it again from the Releases page.
- The existing installation may be signed with a different key (for example, a local development build). Uninstall the existing app to install the official build, keeping in mind that this clears local data.
- Check that your device has enough free storage and meets the app's Android version requirements.

### Browser does not start the install

- Enable **Install unknown apps** for your browser, or open the downloaded file from the Files app.
- If you landed on a release page, expand **Assets** and tap the `.apk` file directly.

### The app does not show an update

- The About screen only shows an update when the published `latest_version` is newer than the installed version.
- Confirm the installed version on the About screen.
- Check your internet connection and reopen the About screen to refresh.
- You can always install the newest APK manually from the Releases page.

### Update downloads but does not install over the old version

- Make sure both builds are official releases from this repository.
- If the signature or package differs, uninstall the old build first. Back up anything important before doing so.

## Publishing a release (maintainers)

Releases are built from the private application repository with EAS and published with its release script. Publishing requires:

- A production APK built from the application repository.
- A fine-grained GitHub token scoped to this repository with **Contents: Read and write**.
- The Supabase project URL and `service_role` key for updating `app_config`.

The release script reads `apps/native/.env.release` (git-ignored):

```sh
GITHUB_RELEASE_REPO=fanalis93/cost_share_release
GITHUB_RELEASE_TOKEN=github_pat_...
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=...
```

Release flow:

1. Bump `expo.version` in the application's `apps/native/app.json`. EAS remote versioning only auto-increments `versionCode`, not `expo.version`.
2. Build the production APK:

   ```sh
   npx eas-cli build --platform android --profile production
   ```

3. Download the APK artifact from the EAS build page.
4. From `apps/native`, publish the APK:

   ```sh
   npm run release:android -- --apk <path-to-apk> --notes "Bug fixes and improvements."
   ```

   Pass `--version <x.y.z>` if `app.json` changed after the APK was built so the tag, asset name, and `app_config.latest_version` match the APK's `versionName`.
5. The script performs these steps:
   - Verifies this repository is public (anonymous APK downloads require a public repository).
   - Creates the `v<version>` release if it does not exist, or updates its title and notes.
   - Deletes an existing `costshare_v<version>.apk` asset for the same version, if present.
   - Uploads the new APK as `costshare_v<version>.apk` with the Android package content type.
   - Upserts the `android` row in Supabase `app_config` with `latest_version`, `download_url`, and `notes`.
   - Prints the APK size, download URL, and updated `app_config` row.
6. Validate the release:
   - An unauthenticated download returns HTTP 200 and the APK's byte size:

     ```sh
     curl -L -o /dev/null -w "%{http_code} %{size_download}\n" <download_url>
     ```

   - An anonymous Supabase client can read the `android` row from `app_config`.
   - The About screen offers the update when `latest_version` is newer than the installed version.

### Publishing notes

- Re-publishing the same version briefly removes the old asset before uploading the replacement. Rerun the command if an upload fails.
- Do not delete older releases; they provide rollback and history, and existing installs may reference older version URLs.
- Never commit GitHub tokens or Supabase service-role keys, and never place secrets in release notes or APK assets.
- `eas build` alone does not publish an APK; the release script must be run against the downloaded artifact.

## Repository contents

This repository contains only this README in its Git history. APK binaries are stored as assets on GitHub Releases rather than committed to the repository tree.

## Support

For installation problems or suspected bugs, contact the maintainer and include the app version shown on the About screen, your Android version, and a description of the issue. Please do not share personal or financial data from the app in public reports.
