# TamilRockers

A Flutter-based streaming application for Tamil movies.

## Download

| Platform | Download |
|----------|----------|
| Android | [TamilRockers-android.apk](https://github.com/karmedia/tamilrockers-releases/releases/latest/download/TamilRockers-android.apk) |
| Linux | [TamilRockers-linux.AppImage](https://github.com/karmedia/tamilrockers-releases/releases/latest/download/TamilRockers-linux.AppImage) |

Latest release: [v20260620](https://github.com/karmedia/tamilrockers-releases/releases/tag/v20260620)

## Features

- **Browse Movies A-Z** — Navigate movies alphabetically with letter group tabs (A-C, D-F, etc.)
- **Search** — Find movies by title with instant results
- **Year Filter** — Filter movies by release year
- **Favorites** — Save and manage your favorite movies
- **Latest Updates** — Newly added movies section
- **Movie Posters** — All movies display poster thumbnails
- **Linux Desktop Support** — Full Linux AppImage for desktop use
- **Mobile Support** — Android APK with touch-optimized UI

## Usage

### Android
1. Download the APK from the link above
2. Enable "Install from unknown sources" in your device settings
3. Open the APK and follow the installation prompts
4. Launch TamilRockers and browse available movies

### Linux
1. Download the AppImage
2. Make it executable: `chmod +x TamilRockers-linux.AppImage`
3. Run: `./TamilRockers-linux.AppImage`

## Requirements

- **Android**: Android 7.0 (API 24) or higher
- **Linux**: Linux x86_64 with GTK 3 and libmpv installed

### Linux Dependencies
```bash
sudo apt install libmpv-dev libmpv2 libgtk-3-0 libcairo2 libpango-1.0-0 libgdk-pixbuf2.0-0 libatk1.0-0
```

## Notes

- An internet connection is required for streaming
- Movie data is fetched from remote sources at runtime
- Some movies may take a few seconds to load while the stream URL is resolved
