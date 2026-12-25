name: Build Minecraft Forge Mod

on:
  workflow_dispatch:
  push:
    paths:
      - 'ElectricGenerator-Forge-1.20.1.zip'
      - '.github/workflows/build.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Download project
        uses: actions/checkout@v4

      - name: Install Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Install Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.1.1'

      - name: Extract project
        run: |
          mkdir extracted
          unzip -q ElectricGenerator-Forge-1.20.1.zip -d extracted
          BUILD_FILE="$(find extracted -name build.gradle -print -quit)"
          if [ -z "$BUILD_FILE" ]; then
            echo "Не знайдено build.gradle"
            exit 1
          fi
          PROJECT_DIR="$(dirname "$BUILD_FILE")"
          echo "PROJECT_DIR=$PROJECT_DIR" >> "$GITHUB_ENV"

      - name: Build mod
        run: gradle build
        working-directory: ${{ env.PROJECT_DIR }}

      - name: Save finished mod
        uses: actions/upload-artifact@v4
        with:
          name: ElectricGenerator-Mod
          path: ${{ env.PROJECT_DIR }}/build/libs/*.jar
          if-no-files-found: error
