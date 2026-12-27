# Immortzll

This repository is configured to build a Java/Gradle project into JAR files with GitHub Actions.

## Add your source project

Upload the complete Gradle project to the repository root. It must include:

- `gradlew` (the Gradle wrapper script)
- `gradle/wrapper/gradle-wrapper.jar`
- `gradle/wrapper/gradle-wrapper.properties`
- `build.gradle` or `build.gradle.kts`
- `settings.gradle` or `settings.gradle.kts` when used by the project
- Your source files and resources (usually in `src/main/`)

Do not upload only the Java source folder: the Gradle build files and wrapper are required to resolve dependencies and package the project.

## Build and download the JAR

1. Push or upload the completed project to the `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build JAR** and open the newest run.
4. Once the run succeeds, download the **Immortzll-jars** artifact from the run's Artifacts section.

You can also start a build manually with **Actions → Build JAR → Run workflow**.

The workflow uses Java 21, runs `./gradlew --no-daemon clean build`, and stores generated JAR files from Gradle's `build/libs` folders for 14 days. Source and Javadoc JARs are excluded.

> The repository currently contains the build workflow and this guide, but not the actual source project. The workflow will skip cleanly until Gradle build files are uploaded.
