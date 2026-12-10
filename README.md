[build-apk.yml](https://github.com/user-attachments/files/36186759/build-apk.yml)
name: RR_Note APK

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: android-actions/setup-android@v3

      - name: APK yığ
        run: |
          chmod +x gradlew
          ./gradlew assembleRelease --no-daemon --stacktrace

      - name: Adını dəyiş
        run: cp app/build/outputs/apk/release/app-release.apk RR_Note.apk

      - uses: actions/upload-artifact@v4
        with:
          name: RR_Note-apk
          path: RR_Note.apk
