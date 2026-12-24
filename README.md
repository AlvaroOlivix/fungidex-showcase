# FungiDex

FungiDex is a native Android app for learning about fungi, exploring mushroom species, and keeping a personal record of field finds. It combines a mycology guide and mushroom catalogue with identification tools, a collection album, and augmented-reality mushroom hunting.

The app's interface and educational content are currently in Spanish.

> **Pre-AI development sample:** FungiDex was developed before generative-AI coding tools were part of the workflow. It is presented as a sample built without AI-assisted or automated code generation. The app's TensorFlow Lite mushroom classifier is product functionality, not a tool used to create the project.

## Screenshots

<p align="center">
  <img src="docs/images/fungidex-home.png" alt="FungiDex mycology home screen" width="250">
  <img src="docs/images/mycology-guide.png" alt="Mycology introduction screen" width="250">
  <img src="docs/images/ai-identification.png" alt="Mushroom identification options" width="250">
</p>

### Profile and developer section

The profile area links to the developer directory and project resources. These emulator captures show the full Settings screen and separate close-ups of both entries.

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

## Links

- [Project website](https://fungidex.aulapragmatica.es/)
- [Google Play listing](https://play.google.com/store/apps/details?id=edu.iesam.fungidex)
The links are maybe not available.
