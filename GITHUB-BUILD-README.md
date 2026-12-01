# Build the PS2 emulator APK on GitHub (no tools required on your PC)

This repository is based on Ametrine, an Android PS2 emulator app using the ARMSX2 core. The APK is compiled on GitHub Actions; your PC does not need Android Studio, Java, SDK, NDK, or Gradle installed.

## Upload this project to GitHub
1. Create a new **public** GitHub repository.
2. Upload all files and folders from this ZIP to the repository root. The build workflow clones the ARMSX2 core itself; no Git submodule setup is needed. Ensure `.github/workflows/build-apk.yml` is uploaded (GitHub's web uploader may not easily handle hidden folders; use the repository's **Add file > Create new file** to create the workflow if needed, or upload from a ZIP extracted with hidden folders visible).
3. Commit the files to `main`.

## Get the APK
1. Open the repository's **Actions** tab.
2. Select **Build Android APK**.
3. Click **Run workflow** if the workflow is not triggered by the push.
4. Wait for the green check mark. If it fails, open the run and download logs.
5. At the bottom of a successful run, download **MaxPaynePS2-debug-apk** from Artifacts.

The app is a general PS2 emulator; it is not preloaded with Max Payne, BIOS, or game ISO files. Supply BIOS and games you legally own through the app. This workflow is provided as an untested build configuration; first CI run may reveal upstream/dependency issues.
