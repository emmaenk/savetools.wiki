# Instalación

SaveTools se distribuye **fuera de las tiendas oficiales**, con descarga directa. Elige tu plataforma.

- [Android](#android)
- [iOS (iPhone y iPad)](#ios-iphone-y-ipad)
- [Windows](#windows)
- [Mac](#mac)

---

## Android

**Descarga:** [SaveTools.apk](https://github.com/emmaenk/savetools/releases/latest/download/SaveTools.apk) — un solo toque y se baja al teléfono.

1. Descarga el APK en tu teléfono desde el enlace de arriba.
2. Ábrelo. Si Android lo pide, activa **Instalar apps de orígenes desconocidos** para tu navegador o gestor de archivos.
3. Toca **Instalar**.

Desde la versión 2.3+, la app **se actualiza sola** cuando sale una versión nueva.

- **Sistema:** Android 8.0 (API 26) o superior
- **Arquitectura:** `arm64-v8a`
- **Tamaño:** ~59 MB

---

## iOS (iPhone y iPad)

En iOS la app se instala por **Sideload** (no está en la App Store). Está hecha en **Swift / SwiftUI nativo** en un único ejecutable ligero, así que funciona incluso con una **cuenta gratuita de Apple ID**.

**Descarga:** [SaveTools.ipa](https://github.com/emmaenk/savetools/releases/latest/download/SaveTools.ipa)

**Opción A — desde Windows o Mac (Sideloadly):**
1. Abre [Sideloadly](https://sideloadly.io/) y conecta tu iPhone/iPad por cable.
2. Arrastra `SaveTools.ipa` a la ventana.
3. Escribe tu Apple ID y presiona **Start**.

**Opción B — desde el propio iPhone/iPad:**
- Descarga `SaveTools.ipa` y ábrelo en **AltStore**, **SideStore**, **Feather** o **TrollStore**.

**Primera vez que haces Sideload con tu Apple ID:**
1. Ve a **Ajustes › General › Administración de dispositivos y VPN**, toca tu correo y dale a **Confiar**.
2. En iOS 16+, activa **Modo desarrollador** en **Ajustes › Privacidad y seguridad**.

> Con cuenta gratuita de Apple ID el certificado dura **7 días**: tendrás que reinstalar/refrescar la firma cada semana (Sideloadly y AltStore/SideStore lo hacen por ti). Con cuenta de desarrollador de pago dura un año.

- **Sistema:** iOS / iPadOS 16.0+
- **Arquitectura:** `arm64`
- **Tamaño:** ~350 KB

---

## Windows

**Descarga:** [SaveTools-setup.exe](https://github.com/emmaenk/savetools/releases/download/desktop-latest/SaveTools-setup.exe) — instalador ligero con auto-actualización integrada.

1. Descarga y ejecuta el instalador.
2. Como la app viene de fuera de la tienda, **SmartScreen** puede avisar la primera vez: pulsa **Más información → Ejecutar de todas formas**.
3. Listo. La app buscará nuevas versiones sola al abrir.

- **Sistema:** Windows 10 / 11 (64 bits)
- **Arquitectura:** `x86_64`
- **Tamaño:** ~2.7 MB (instalador)

---

## Mac

**Descarga:** [SaveTools.dmg](https://github.com/emmaenk/savetools/releases/download/desktop-latest/SaveTools.dmg) — DMG **universal** (funciona en Apple Silicon e Intel).

1. Abre el `.dmg` y arrastra **SaveTools** a **Aplicaciones**.
2. La primera vez, ábrela con **clic derecho → Abrir** (o desde **Ajustes → Privacidad y seguridad → Abrir de todas formas**) para pasar **Gatekeeper**.
3. Listo. Buscará nuevas versiones sola al abrir.

- **Sistema:** macOS (Apple Silicon e Intel)
- **Arquitectura:** universal (`aarch64` + `x86_64`)
- **Tamaño:** ~8 MB (DMG)

---

Siguiente: **[Guía de uso »](Guía-de-uso)**
