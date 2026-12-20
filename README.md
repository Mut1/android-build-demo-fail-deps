# Android Gradle build test repo

Android Gradle project for dependency resolution failure verification: it declares a dependency that is only available from a local Maven repository (mavenLocal()) and not from any public Maven repository.

- Gradle Wrapper 8.13
- AGP 8.13.x
- compileSdk / targetSdk / minSdk 35
- JDK 17 target

Build:

```bash
./gradlew assembleRelease
```
