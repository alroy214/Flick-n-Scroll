# Flick-n-Scroll

A native Android gallery prototype exploring incremental loading of remote photos without blocking the UI, with a scroll-driven grid and a dedicated image viewer.

![Java](https://img.shields.io/badge/Java-Android-3DDC84) ![Status](https://img.shields.io/badge/Status-Portfolio-64748b)

## Engineering approach

- **Pagination:** the grid adapter requests additional Flickr results as the user approaches the end of the loaded collection.
- **Data flow:** background JSON retrieval, URL extraction and UI-thread adapter updates.
- **Rendering:** recycled grid views with Glide-backed image loading, placeholders and a separate full-size image activity.

## Tech stack

Java · Android SDK · AndroidX · Glide · Gradle

## Getting started

Clone the repository and open it in Android Studio. Sync the Gradle project and run the `app` configuration on an emulator or Android device with internet access.

```bash
git clone https://github.com/alroy214/Flick-n-Scroll.git
```

The original project targets Android API 30 (minimum API 16). Its historical dependencies and image service integration may require updates to build or run today.

### Flickr configuration

Supply your own Flickr API key using the `FLICKR_API_KEY` environment variable or in your user-level `~/.gradle/gradle.properties` (not in the repository). Without a key, the gallery cannot fetch photos. A current build has not been verified. Never commit a key. The key is embedded in the compiled APK, so this is a local development configuration, not secret storage for production distribution. Use a server-side integration if a confidential credential is required.

## Project status

A 2021 tutorial-based experiment, preserved as an example of native Android data loading and rendering. Not actively maintained.
