# Build GYRA Frame Window with GitHub Actions

This project includes `.github/workflows/build-android64.yml`.

## Upload the project

1. Create a GitHub repository for this project.
2. Upload the **contents** of the `GYRA-Frame-Window` folder to the repository root. The root must contain `mod.json`, `CMakeLists.txt`, `src/`, and `.github/`.
3. Commit the files to the `main` branch.

## Run the build

The workflow starts automatically after a push to `main`. You can also open the repository's **Actions** tab, choose **Build GYRA Android64**, select **Run workflow**, and start it manually.

## Download the result

When the workflow finishes successfully:

1. Open the completed workflow run in the **Actions** tab.
2. Find **Artifacts** at the bottom of the run summary.
3. Download `GYRA-Frame-Window-Android64`.
4. The artifact should contain the built `.geode` package for Android 64-bit.

The Android `.so` binary is included in the `.geode` package; normally you install the `.geode` file in Geode rather than installing the `.so` separately.

## Important

A successful workflow is required before calling the mod build successful. If the workflow fails, open the failed job and share the first relevant compiler/configuration error. The source has not yet been verified by a full Geode Android64 build or in-game test.
