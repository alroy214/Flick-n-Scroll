# Flick-n-Scroll

A native Android photo browser demonstrating paginated image loading and a simple, scrollable gallery.

![Java](https://img.shields.io/badge/Java-Android-3DDC84) ![Status](https://img.shields.io/badge/Status-Portfolio-64748b)

## Features

- Scrollable photo grid with incremental loading.
- Full-size image viewing in a dedicated activity.
- Image loading and caching with Glide.
- Native Android views and adapters.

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

A small tutorial project from 2021, preserved as an example of native Android development and image pagination. Not actively maintained.
