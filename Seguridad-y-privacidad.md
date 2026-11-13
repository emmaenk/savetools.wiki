# Seguridad y privacidad

## Dónde viven tus datos

- **Sesiones de cuentas:** se guardan **solo en tu dispositivo**. SaveTools no manda tus credenciales a servidores propios.
- **Descargas:** se quedan en tu equipo, en las carpetas que elijas. Nada se sube a ningún lado.
- **Registro:** la lista de descargas se guarda localmente y es tuya.

## Builds reproducibles y firmados

- El **APK**, el **IPA** y los **instaladores de escritorio** se compilan automáticamente con **GitHub Actions** en cada versión — no se suben binarios hechos a mano.
- Los instaladores de **Windows y Mac** van **firmados** y el auto-updater solo acepta paquetes con firma válida (**minisign**).

## Verifica lo que descargas (SHA-256, v2.6)

Compara la huella del archivo que bajaste con estas. Si coinciden, el archivo es íntegro.

**`SaveTools.apk`**
```
c1f6f4245ddeb0d545157dcd49248c92fc8bc0377f9917a597f515dc6f7d6955
```

**`SaveTools.ipa`**
```
59350572b11406ac1e43f3603daa24bdb9c1ae05daa1a5796dd4a76c2ed37077
```

Cómo calcular la huella en tu equipo:

- **Windows (PowerShell):** `Get-FileHash .\SaveTools.apk -Algorithm SHA256`
- **Mac / Linux:** `shasum -a 256 SaveTools.apk`

## Análisis antivirus

Revisa el APK en **[VirusTotal](https://www.virustotal.com/gui/file/c1f6f4245ddeb0d545157dcd49248c92fc8bc0377f9917a597f515dc6f7d6955)**.

## Avisos de las plataformas (son normales)

Como SaveTools viene de **fuera de las tiendas oficiales**, la primera vez puede salir un aviso:

- **Windows (SmartScreen):** *Más información → Ejecutar de todas formas*.
- **Mac (Gatekeeper):** clic derecho → **Abrir** la primera vez.
- **Android:** activa *Instalar apps de orígenes desconocidos* para tu navegador.
- **iOS:** ve a *Ajustes → General → Administración de dispositivos* y toca **Confiar** en tu Apple ID.

---

## Aviso de uso

Descarga únicamente contenido sobre el que tengas derecho. El uso de la app es tu responsabilidad.

---

Volver al **[Índice »](Home)**
