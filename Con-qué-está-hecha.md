# Con qué está hecha

SaveTools es **nativo en cada plataforma**, no un envoltorio web único.

## Android
- [Kotlin](https://kotlinlang.org/), Android nativo (`arm64-v8a`).
- `youtubedl-android` + `ffmpeg` para la descarga y conversión.
- Extractor **Comet** nativo para fotos y carruseles de Facebook.

## iOS
- [Swift](https://swift.org/) y **SwiftUI** nativo (`arm64`, iOS 16.0+), en un único ejecutable ligero sin frameworks externos.
- Extractores nativos integrados:
  - **YouTube:** InnerTube + muxer sin pérdida con `AVAssetExportSession` (hasta 4K).
  - **Facebook:** Comet SSR.
  - **Instagram:** API móvil.
  - **TikTok** (HD), **X** y **Telegram**: extractores nativos.
- `WKWebView` para el manejo de cookies/sesión.

## Escritorio (Windows y Mac)
- [Tauri](https://tauri.app/) (Rust + interfaz web).
- **Windows:** instalador **NSIS** (`x86_64`).
- **Mac:** **DMG universal** (`aarch64` + `x86_64`).
- Auto-updater firmado con **minisign**.

## Build
- Todo se compila y empaqueta automáticamente con **GitHub Actions** en cada versión.

---

> El código de las apps de escritorio es privado; las apps móviles y los binarios finales se publican en [Releases](https://github.com/emmaenk/savetools/releases).

Volver al **[Índice »](Home)**
