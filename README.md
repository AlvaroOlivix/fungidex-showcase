# FungiDex

FungiDex is a native Android app for learning about fungi, exploring mushroom species, and keeping a personal record of field finds. It combines a mycology guide and mushroom catalogue with identification tools, a collection album, and augmented-reality mushroom hunting.

The app's interface and educational content are currently in Spanish.

## Purpose and project status

FungiDex was conceived as a digital field notebook for nature outings: helping users identify mushroom species and record the fungi they find or collect in a personal album with photos, notes, dates, and optional location data. The mycology guide and species catalogue provide supporting reference material.

FungiDex is an educational project actively developed by students from different cohorts of Spain's DAM (Multiplatform Application Development) program. This README documents the app's state and my contributions only up to the end of my participation; development continues, and later cohorts may add or change features.

> **Pre-AI development sample:** FungiDex was developed before generative-AI coding tools were part of the workflow. It is presented as a sample built without AI-assisted or automated code generation. The app's TensorFlow Lite mushroom classifier is product functionality, not a tool used to create the project.

## Screenshots

<p align="center">
  <img src="docs/images/fungidex-home.png" alt="FungiDex mycology home screen" width="250">
  <img src="docs/images/mycology-guide.png" alt="Mycology introduction screen" width="250">
  <img src="docs/images/ai-identification.png" alt="Mushroom identification options" width="250">
  <img src="docs/images/ai-identification-feature.png" alt="AI mushroom classifier screen with the gallery closed" width="250">
</p>

### Profile and developer section

The profile area links to the developer directory and project resources. This emulator capture shows the complete Settings screen, including both entries.

<p align="center">
  <img src="docs/images/profile.png" alt="FungiDex profile screen" width="250">
</p>

## Features

- **Mycology guide** — introductory material on fungi, morphology, edibility, and responsible mushroom gathering.
- **Mushroom catalogue** — browse species, view taxonomy and photos, search, and save bookmarks.
- **Personal mushroom album** — organize albums and field cards with notes, photos, dates, and optional location data.
- **Identification tools** — follow dichotomous keys or use the TensorFlow Lite image-classification model.
- **Augmented-reality hunt** — explore location-based virtual mushroom gathering.
- **Profile and resources** — view developer information, third-party resources, app details, and project links.

> **Safety:** Identification results are informational only. Never eat a mushroom based solely on an app's identification.

## Technologies

- **Language and build:** Kotlin 2.0.21, Android Gradle Plugin 8.7.3, Gradle, and Java 17 for the build environment.
- **Android:** AndroidX, Material Components, View Binding, Navigation Component, Safe Args, ViewModel, and LiveData.
- **Architecture:** feature-oriented, layered structure with presentation, domain use cases/repositories, and local/remote data sources.
- **Dependency injection:** Koin with KSP code generation.
- **Data and services:** Room, Firebase Authentication and Cloud Firestore, Retrofit, OkHttp, and Gson.
- **Machine learning and device features:** TensorFlow Lite, Google Play Services Location, and Coil for image loading.
- **Testing libraries:** JUnit, MockK, AndroidX Test, and Espresso.

The project uses `minSdk 26`, `targetSdk 34`, and `compileSdk 35`.

## AI model training and recognition

The mushroom classifier uses a pre-trained image model based on ResNet50. The original contribution notes describe preparing it with Python scripts and a Jupyter notebook, filtering out damaged images, and converting the Keras `.h5` model to TensorFlow Lite (`.tflite`) for Android. The source dataset was reported to require roughly 75 GB and is not included in this showcase repository.

The current app maps the model's six outputs to five named mushroom species and a **No seta** ("not a mushroom") label. At runtime, it resizes each photo to 224 × 224 pixels, subtracts channel-specific means from its RGB values, runs the TensorFlow Lite model, and applies softmax to display the highest-scoring label and score.

The source dataset, training scripts, exact image counts, train/validation split, training parameters, and evaluation metrics are not included here, so no accuracy or generalization claim is made. Results are informational and must not be used to decide whether a mushroom is safe to eat.

## My work

The following contributions are associated with the **AlvaroOlivix** account in the repository's commit history:

- **Expanded the mycology guide** — developed the guide's text and detail screens and added image zoom support.
- **Built the developer directory** — implemented its feature structure, API integration, data mapping, list navigation, and presentation.
- **Improved developer data handling** — added result-based error handling and a Room-backed cache with a time-to-live.
- **Polished the loading experience** — added skeleton loading feedback to the developer list.

## Getting started

1. Open the project in Android Studio with JDK 17 or newer and Android SDK Platform 35 installed.
2. Add the Firebase configuration file `app/google-services.json` for the `edu.iesam.fungidex` application. This file is intentionally excluded from version control; do not commit credentials or environment-specific Firebase configuration.
3. Sync the project with Gradle and run the `app` configuration on an Android device or emulator (Android 8.0 / API 26 or newer).

To build a debug APK from a terminal:

```shell
./gradlew assembleDebug
```

On Windows, use:

```powershell
.\gradlew.bat assembleDebug
```

## Links

- [Project website](https://fungidex.aulapragmatica.es/)
- [Google Play listing](https://play.google.com/store/apps/details?id=edu.iesam.fungidex)
