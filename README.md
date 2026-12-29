name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'
      - run: |
          unzip -q J2ME-Loader-chay-ngam.zip
          cd J2ME-Loader-master
          git clone --depth 1 https://github.com/schellingb/TinySoundFont.git app/src/main/cpp/mmapi_tsf/TinySoundFont
          chmod +x gradlew
          ./gradlew assembleOpenDebug
      - uses: actions/upload-artifact@v4
        with:
          name: apk
          path: J2ME-Loader-master/app/build/outputs/apk/open/debug/*.apk
