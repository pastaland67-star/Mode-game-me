# TeamVisuals 2.1.0

Minecraft 1.12.2 client mod built with Forge and RetroFuturaGradle.

## Build

GitHub Actions runs `./gradlew --no-daemon clean build` on pushes and pull requests.
The workflow uses Java 17 to run modern Gradle; the RetroFuturaGradle Java toolchain
is configured for Java 8 bytecode.

The resulting JAR is uploaded as the `TeamVisuals-Forge-1.12.2` Actions artifact.

## Notes

- Existing visual modules, menu layout, resource assets and configuration keys are retained.
- PvP logic is implemented only through normal client-side game/controller behavior.
- No packet spoofing or anti-cheat evasion is included.
