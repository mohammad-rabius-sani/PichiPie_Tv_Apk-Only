# PichiPie TV 📺

A powerful, feature-rich Android/Android TV application for streaming Live TV (IPTV) and Video On Demand (VOD) content through M3U playlists, JSON sources, and EPG (Electronic Program Guide) feeds.

**Current Version:** 2.1 | **Release Date:** August 2026

---

## 🎯 Overview

PichiPie TV is an open-source IPTV streaming client designed for both mobile and TV devices (optimized for Leanback/Android TV). It provides a seamless, ad-free experience for consuming live television, movies, and series from multiple content sources with an intuitive interface, comprehensive channel management, and advanced playback controls.

### Key Highlights
- 🚀 **10x Faster Loading** with optimized parsing engine
- 📡 **1,000+ Live Channels** from 4 major broadcast networks
- 🎬 **10,000+ Movies & Series** in Cinematic Vault
- 🔍 **Smart Search & Filtering** across categories, languages, and quality
- 📺 **Native Android TV** interface (Leanback-optimized)
- 📱 **Mobile Friendly** with gesture controls
- 🛑 **Watch History & Resume** playback from where you left off
- ⭐ **Favorites & Recent** channels tracking
- 🎨 **Cyber-Glass UI** with smooth animations
- 🔄 **Auto-Update** mechanism for staying current

---

## ✨ Features

### 📺 Live TV Streaming
- **Multi-Source Support:** Stream from M3U playlists and custom JSON APIs
- **1000+ Live Channels:** Access content from PichiPie Live, Toffee, CricHD, and Jio TV
- **Electronic Program Guide (EPG):** View upcoming programs via XMLTV feeds
- **Channel Management:** Create favorites, access recent channels, organize by categories
- **Smooth Playback:** Hardware-accelerated video playback via ExoPlayer (Media3)

### 🎬 Cinematic Vault (Movies & Series)
- **10,000+ Titles:** Browse movies and series with metadata
- **Multi-Field Filtering:** Filter by language, dub type, quality, genre, and more
- **Smart Search:** Instant search across large collections
- **Category Organization:** Auto-grouped by genre, language, broadcast source
- **4K Stream Support:** High-quality playback for supported content

### 🎚️ Playback Controls
- **Gesture Navigation (Mobile):** Swipe for brightness, volume, and channel switching
- **D-Pad Control (TV):** Full Leanback remote compatibility
- **Audio Enhancement:** Loudness boost up to 200% with `LoudnessEnhancer`
- **Customizable Buffering:** Small, Balanced, or Large buffer strategies
- **Adaptive Bitrate:** Smart stream quality adaptation
- **Auto-Retry:** Automatic reconnection with exponential backoff (3 retries)

### 🎯 User Experience
- **Watch History:** Automatic tracking of watched content
- **Resume Playback:** Continue from where you left off
- **Favorites System:** Quick access to preferred channels
- **Multi-Playlist Support:** Load and switch between multiple sources
- **Smart Back Navigation:** Context-aware back button behavior
- **Loading Animations:** Cyber-glass animated loading states

### 🔐 Security & Performance
- **Code Obfuscation:** ProGuard/R8 minification for release builds
- **Efficient Parsing:** Pre-compiled regex engines for 10x faster M3U parsing
- **Memory Management:** Optimized buffering to prevent OOM on low-RAM devices
- **Secure HTTPS:** All network communications encrypted

---

## 🏗️ Architecture

### System Design

```mermaid
graph TB
    A[SplashActivity] -->|Fetch & Parse| B[PlaylistLoader]
    B -->|HTTP Request| C[OkHttp Network Layer]
    C -->|Raw M3U/JSON| D[Parsers]
    D -->|Channel Objects| E[SharedPreferences Cache]
    E -->|Load UI| F[MainActivity / MovieBrowserActivity]
    F -->|User Selection| G[PlayerActivity]
    G -->|Stream URL + Headers| H[ExoPlayer]
    H -->|Adaptive Playback| I[Video Output]
    
    style A fill:#ff6b6b
    style G fill:#4ecdc4
    style H fill:#45b7d1
```

### Core Components

| Component | Purpose | Technology |
|-----------|---------|------------|
| **SplashActivity** | Entry point, update check, playlist loading | Kotlin Coroutines |
| **MainActivity** | Browse live TV channels with Leanback UI | AndroidX Leanback |
| **PlayerActivity** | Stream playback with OSD and controls | Media3 ExoPlayer |
| **MovieBrowserActivity** | VOD browsing with search and filtering | RecyclerView + Leanback |
| **PlaylistLoader** | Async fetching and caching | OkHttp + Coroutines |
| **M3UParser** | Fast M3U playlist parsing | Regex + String utilities |
| **ToffeeJsonParser** | Custom JSON source parsing | Gson |
| **EpgManager** | EPG fetching and program guide | XmlTV parsing |
| **UpdateChecker** | Version checking and update notifications | Remote JSON + Intent routing |

### Data Flow

1. **App Launch** → SplashActivity checks for updates
2. **Playlist Load** → PlaylistLoader fetches M3U/JSON from remote source
3. **Parsing** → M3UParser converts raw data into Channel objects
4. **Caching** → Channels stored in SharedPreferences for offline access
5. **UI Display** → MainActivity renders channels in Leanback grid
6. **Playback** → PlayerActivity initializes ExoPlayer with stream URL and headers
7. **User Interaction** → Gestures/D-Pad controls volume, brightness, channels
8. **Persistence** → Watch history, favorites, resume positions saved to SharedPreferences

---

## 🛠️ Technology Stack

| Technology | Version | Role |
|-----------|---------|------|
| **Kotlin** | 1.8+ | Primary language |
| **Android SDK** | API 21-34 | Core framework |
| **Android Gradle Plugin** | Latest | Build system |
| **Media3 (ExoPlayer)** | 1.2.1 | Video playback |
| **Media3 FFmpeg** | 1.2.1+1 | Software codec decoding |
| **AndroidX Leanback** | 1.0.0 | TV UI framework |
| **OkHttp3** | 4.12.0 | HTTP client |
| **Kotlin Coroutines** | 1.7.3 | Async operations |
| **Glide** | 4.16.0 | Image loading/caching |
| **Gson** | 2.10.1 | JSON serialization |
| **Vite** | 5.1.4 | Website build (optional) |
| **React 18** | 18.2.0 | Website UI (optional) |

---

## 📁 Project Structure

```
PichiPie Apk/
├── app/
│   ├── build.gradle.kts          # App-level Gradle config
│   ├── proguard-rules.pro        # ProGuard obfuscation rules
│   └── src/main/
│       ├── AndroidManifest.xml   # App manifest & permissions
│       ├── java/com/pichipie/tv/
│       │   ├── model/            # Data classes (Channel, Movie, EpgProgram)
│       │   ├── parser/           # M3UParser, ToffeeJsonParser, XmlTvParser
│       │   ├── presenter/        # Leanback TV UI presenters
│       │   ├── util/             # EpgManager, PlaylistLoader, UpdateChecker
│       │   ├── *Activity.kt      # UI Controllers & Activities
│       │   └── PichiPieApp.kt    # Application base class
│       └── res/
│           ├── layout/           # XML UI layouts
│           ├── values/           # Colors, strings, themes, styles
│           ├── drawable/         # Icons & drawable resources
│           └── mipmap/           # App launcher icons
├── gradle/
│   └── wrapper/                  # Gradle wrapper
├── website/                      # Web companion (React + Vite)
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── Icon/                         # Asset generation scripts
├── build.gradle.kts              # Project-level Gradle config
├── settings.gradle.kts           # Module definitions
├── gradle.properties             # Gradle properties
├── TECHNICAL_DOCUMENTATION.md    # Detailed technical docs
├── PichiPie_Advanced_Developer_Report.md
├── RELEASE_NOTES.md              # Latest release info
└── README.md                     # This file
```

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio** (Jellyfish or newer)
- **JDK 11+**
- **Android SDK** (API 34 for compilation, API 21+ runtime support)
- **Gradle 8.0+**

### Installation & Building

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/PichiPie-TV.git
   cd PichiPie\ Apk
   ```

2. **Open in Android Studio**
   - File → Open → Select project root
   - Allow Gradle sync to complete

3. **Build the app**
   ```bash
   # Debug build
   ./gradlew assembleDebug
   
   # Release build (requires keystore)
   ./gradlew assembleRelease
   ```

4. **Run on device**
   - Connect an Android device or emulator
   - Click "Run" in Android Studio or:
   ```bash
   ./gradlew installDebug
   ```

### Testing on Android TV

Create an Android TV Virtual Device (AVD):
1. Android Studio → Device Manager → Create Virtual Device
2. Select "TV" category → Choose "Android TV 1080p" or similar
3. Select API 30 or higher
4. Run the app on the AVD

---

## 📚 Development Guide

### Adding a New Playlist Source

1. **Create a Parser** (if needed)
   - Extend or create a new parser class in `parser/` directory
   - Implement parsing logic to return `List<Channel>`

2. **Update PlaylistLoader**
   ```kotlin
   // In PlaylistLoader.kt
   when (sourceType) {
       "m3u" -> M3UParser.parse(data)
       "toffee" -> ToffeeJsonParser.parse(data)
       "custom" -> CustomParser.parse(data)
   }
   ```

3. **Register in MainActivity**
   - Add source selection option
   - Trigger playlist load with new source

### Debugging Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Stream won't play | Wrong headers or URL | Check `PlayerActivity.kt` `customHttpDataSourceFactory` - verify User-Agent and Referer headers |
| M3U parsing crashes | Large playlist → OOM | Ensure `M3UParser` uses `BufferedReader.forEachLine()` instead of loading entire file to memory |
| App stutters on load | Parsing on UI thread | Always wrap parser calls in `withContext(Dispatchers.IO)` inside coroutines |
| TV UI unresponsive | Blocking operations | Use coroutines for all I/O; test D-pad navigation on actual TV device |
| Images not loading | Glide misconfiguration | Check `glide-v4.xml` configuration and verify image URLs are accessible |

### Key Files for New Developers

1. **[PlayerActivity.kt](app/src/main/java/com/pichipie/tv/PlayerActivity.kt)**
   - Core playback engine
   - ExoPlayer setup and lifecycle
   - Gesture controls and D-Pad handling
   - OSD (On-Screen Display) management

2. **[PlaylistLoader.kt](app/src/main/java/com/pichipie/tv/util/PlaylistLoader.kt)**
   - Network data fetching
   - M3U/JSON loading
   - Caching logic
   - Error handling

3. **[M3UParser.kt](app/src/main/java/com/pichipie/tv/parser/M3UParser.kt)**
   - Playlist parsing
   - Channel extraction
   - Header injection
   - Performance optimization

4. **[SplashActivity.kt](app/src/main/java/com/pichipie/tv/SplashActivity.kt)**
   - App entry point
   - Update checking
   - Initial load state

### Performance Optimization

#### Parsing Optimization (10x Speedup)
- Use pre-compiled static regex patterns
- Avoid `String.lines()` - use `BufferedReader.forEachLine()`
- Minimize regex matching per line
- Use direct string checks (`startsWith`, `contains`) where possible

#### Memory Management
- Implement Room database caching for parsed channels
- Limit ExoPlayer buffer size on low-RAM devices
- Release resources in `onDestroy()`
- Cancel coroutine scopes properly

#### Network Optimization
- Implement playlist caching with TTL
- Use connection pooling (OkHttp does this by default)
- Add request timeout handling
- Implement exponential backoff for retries

---

## 🔐 Security Considerations

### Current Implementation
- ✅ HTTPS for all remote communications
- ✅ Code obfuscation with ProGuard/R8
- ✅ Keystore-based release signing
- ⚠️ Update verification not implemented (GitHub Pages URL could be spoofed)

### Recommendations
1. **Verify downloaded APKs**: Check signature before installation
2. **Implement certificate pinning** for critical endpoints
3. **Use Android's PackageInstaller API** for safer APK installation
4. **Sanitize M3U data** to prevent injection attacks
5. **Implement update signature verification** against known public key

---

## 📊 Performance Benchmarks

| Operation | Before | After | Improvement |
|-----------|--------|-------|-------------|
| M3U parsing (10,000 lines) | ~5-8 seconds | <1 second | **10x faster** |
| App startup | ~3-4 seconds | <2 seconds | 50% faster |
| Channel grid rendering | 1000+ titles | Real-time | Instant |
| Memory usage (high bitrate) | 200+ MB | <150 MB | 25% reduction |

---

## 🌍 Platform Expansion Roadmap

### Current
- ✅ Android Mobile (API 21+)
- ✅ Android TV (Leanback)

### Planned (Cross-Platform Expansion)

**Feasibility Analysis:**
- **Windows/macOS/Linux:** Highly feasible with cross-platform frameworks
- **iOS/iPadOS:** Feasible but Apple restricts IPTV apps; requires app review compliance

**Recommended Technology: Flutter + media_kit**
- Native performance across all platforms
- Seamless video playback (HLS/DASH/M3U8)
- Single codebase maintenance
- Estimated effort: 4-6 weeks for experienced developer

**Alternative Options:**
1. **Kotlin Multiplatform (KMP) + Compose:** Reuse Kotlin logic, but complex video bridging
2. **React Native/Electron:** Fast development, but resource-heavy (Electron)
3. **Native per-platform:** Highest performance, highest maintenance cost

---

## 📈 Future Enhancements

### Near-term (v2.2-2.3)
- [ ] Room database caching for offline playlist access
- [ ] Advanced EPG search and program recording simulation
- [ ] Cloud playlist synchronization
- [ ] Improved subtitle support (SRT, VTT, embedded)
- [ ] Audio track selection UI
- [ ] Picture-in-Picture (PiP) mode

### Medium-term (v3.0)
- [ ] VPN integration for restricted content
- [ ] Advanced analytics (without tracking PII)
- [ ] Parental controls with PIN protection
- [ ] Custom theme/skin system
- [ ] API for third-party developers
- [ ] Desktop companion app

### Long-term (v4.0+)
- [ ] Cross-platform release (Flutter)
- [ ] Web player version
- [ ] Roku/Fire TV native apps
- [ ] Machine learning-based content recommendations
- [ ] Integrated torrent support (optional)

---

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

1. **Fork** the repository
2. **Create a feature branch** (`git checkout -b feature/AmazingFeature`)
3. **Make your changes** with clear commit messages
4. **Test thoroughly** on both mobile and TV devices
5. **Submit a Pull Request** with detailed description

### Code Style
- Follow Kotlin conventions
- Use meaningful variable names
- Add comments for complex logic
- Ensure all coroutines are properly scoped
- Test UI changes on actual TV device when possible

### Reporting Issues
- Check existing issues first
- Provide detailed reproduction steps
- Include device model, Android version, and app version
- Attach relevant logs (use `adb logcat`)

---

## 📝 License

This project is provided as-is. Please ensure you have proper rights to all content you stream through the application.

---

## 🆘 Support & Documentation

- **Technical Documentation:** See [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)
- **Developer Report:** See [PichiPie_Advanced_Developer_Report.md](PichiPie_Advanced_Developer_Report.md)
- **Release Notes:** See [RELEASE_NOTES.md](RELEASE_NOTES.md)
- **Issues & Discussions:** GitHub Issues (if repository is public)

---

## 🎓 Learning Resources

### Android Development
- [Android Developer Documentation](https://developer.android.com)
- [Kotlin Documentation](https://kotlinlang.org/docs/)
- [ExoPlayer Guide](https://exoplayer.dev)
- [Leanback Library](https://developer.android.com/jetpack/androidx/releases/leanback)

### IPTV/Streaming
- [M3U Playlist Format](https://en.wikipedia.org/wiki/M3U)
- [XMLTV EPG Format](http://xmltv.org/)
- [HLS Specification](https://tools.ietf.org/html/draft-pantos-http-live-streaming)
- [DASH Specification](https://dashif.org/)

---

## 📞 Contact & Community

- **GitHub:** [PichiPie TV Repository](https://github.com/pichipieofficial)
- **Website:** [PichiPie Official](https://pichipieofficial.github.io)
- **Updates:** [Update Server](https://pichipieofficial.github.io/app-update/update.json)

---

## 🙏 Acknowledgments

- **ExoPlayer Team** for the powerful video playback library
- **Android/Jetpack Team** for Leanback and modern Android framework
- **OkHttp & Gson Teams** for robust HTTP and JSON handling
- **Community Contributors** for bug reports and feature suggestions

---

**Made with ❤️ for IPTV enthusiasts worldwide**

*Latest Update: August 2026 | v2.1*
