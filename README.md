name: Build Note Timer APK 

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Set up Gradle 8.9
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Extract project
        run: unzip -q NoteTimerAndroid_study_background.zip
      - name: Build debug APK
        working-directory: NoteTimerAndroid
        run: gradle --no-daemon assembleDebug
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: NoteTimer-debug-apk
          path: NoteTimerAndroid/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
