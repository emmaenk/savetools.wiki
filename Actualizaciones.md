# Actualizaciones

SaveTools se actualiza solo. No tienes que volver a esta página cada semana.

| Plataforma | Cómo se actualiza |
|------------|-------------------|
| **Android** | Desde la v2.3+ la app **avisa y se actualiza sola** cuando sale una versión nueva. |
| **iOS** | Reinstala el `.ipa` más reciente con tu herramienta de Sideload. *(Recuerda: con Apple ID gratuito el certificado dura 7 días.)* |
| **Windows** | Auto-updater integrado: al abrir, busca y ofrece la nueva versión. Instalador firmado. |
| **Mac** | Igual que Windows: busca updates al abrir e instala la nueva versión firmada. |

En **Windows y Mac** puedes activar o desactivar la búsqueda automática en **Ajustes → Actualizaciones → Buscar updates al abrir**.

---

## Versiones actuales

| Plataforma | Versión |
|------------|---------|
| Android | **2.6** |
| iOS | **2.6** |
| Windows | **1.0.1** |
| Mac | **1.0.1** |

Consulta todas las versiones en **[Releases](https://github.com/emmaenk/savetools/releases)**.

## ¿Cómo funciona el updater de escritorio?

Windows y Mac usan el updater de **Tauri** con firma **minisign**: la app consulta un `latest.json` publicado en las *releases* del repo, y solo instala paquetes cuya firma coincide con la clave pública incrustada. Así, una actualización falsa no puede colarse.

---

¿Problemas al actualizar? Mira **[Preguntas frecuentes »](Preguntas-frecuentes)**
