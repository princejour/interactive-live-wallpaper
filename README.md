# Interactive Live Wallpaper

A modern Kotlin Android Live Wallpaper application with interactive animations and particle effects.

## Features

- 🎨 Interactive particle animations
- 📱 Smooth performance optimized for all Android versions
- 🎯 Touch-responsive wallpaper
- 🔧 Easy customization and extension
- 💾 State persistence

## Requirements

- Android 5.0+ (API Level 21)
- Kotlin 1.8+
- Android Gradle Plugin 8.0+

## Project Structure

```
app/
├── src/main/
│   ├── AndroidManifest.xml
│   ├── java/com/example/wallpaper/
│   │   ├── WallpaperService.kt         # Main wallpaper service
│   │   ├── WallpaperEngine.kt          # Drawing engine
│   │   ├── ParticleSystem.kt           # Particle effects
│   │   └── utils/
│   │       ├── ColorUtils.kt
│   │       └── MathUtils.kt
│   └── res/
│       ├── values/
│       │   ├── strings.xml
│       │   └── colors.xml
│       └── drawable/
build.gradle.kts
settings.gradle.kts
```

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/princejour/interactive-live-wallpaper.git
cd interactive-live-wallpaper
```

### Build and Run

```bash
# Build the project
./gradlew build

# Run on device/emulator
./gradlew installDebug

# Run tests
./gradlew test
```

### Set as Live Wallpaper

1. Build and install the APK
2. Go to Settings → Display → Wallpaper
3. Select "Interactive Live Wallpaper"
4. Tap "Set wallpaper"

## Configuration

Edit wallpaper settings in the preferences:

- **Animation Speed**: Adjust particle movement speed
- **Particle Count**: Control number of particles
- **Color Theme**: Choose from available themes
- **Touch Interaction**: Enable/disable touch response

## Architecture

### WallpaperService

The main service that manages the wallpaper lifecycle.

### WallpaperEngine

Handles the drawing surface and animation loop using `SurfaceView`.

### ParticleSystem

Manages particle generation, physics, and rendering.

## Development

### Adding New Features

1. Create a new Kotlin file in the appropriate directory
2. Implement the feature
3. Add tests in `src/test/`
4. Update documentation

### Code Style

- Follow Kotlin conventions
- Use meaningful variable names
- Add KDoc comments for public APIs

## Troubleshooting

### Wallpaper doesn't appear

- Ensure the app has runtime permissions
- Check logcat for errors: `adb logcat | grep wallpaper`
- Try uninstalling and reinstalling

### Performance issues

- Reduce particle count
- Lower animation speed
- Check device temperature

## Dependencies

- AndroidX AppCompat
- Kotlin Standard Library
- AndroidX Lifecycle

## License

MIT License - See LICENSE file for details

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
