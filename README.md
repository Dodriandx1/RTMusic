# RTMusic

Reproductor de música personal con una interfaz web adaptable y una base inicial para empaquetarlo como aplicación móvil mediante **Capacitor**.

## Descarga de la aplicación

- **Android (APK beta):** [Descargar RTMusic para Android](https://github.com/Dodriandx1/RTMusic/releases/tag/android-beta).
- La descarga se publica automáticamente después de compilar e instalar correctamente la app en el emulador Android.
- **iOS:** el workflow genera una compilación para simulador; no equivale a un IPA instalable en un iPhone. Para distribuir en iPhone hace falta una compilación firmada con Xcode.


> Estado del repositorio: aplicación web existente, configuración Capacitor 7 ampliada para Android e iOS y workflow de GitHub Actions para generar builds de prueba y capturas desde emuladores. Los proyectos nativos se generan durante la compilación automatizada; la reproducción en segundo plano y la integración multimedia nativa siguen pendientes.

## Contenido

- [Qué incluye actualmente](#qué-incluye-actualmente)
- [Estado móvil actual](#estado-móvil-actual)
- [Cómo convertir RTMusic en app para Android e iOS](#cómo-convertir-rtmusic-en-app-para-android-e-ios)
- [Arquitectura recomendada](#arquitectura-recomendada)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Desarrollo y compilación](#desarrollo-y-compilación)
- [Publicación en las tiendas](#publicación-en-las-tiendas)
- [Próximos pasos](#próximos-pasos)

## Qué incluye actualmente

La aplicación web que está en `PlayMusic-apk/www/index.html` ya implementa estas áreas:

- **Principal:** vista de inicio y listado de canciones.
- **Playlists:** creación y gestión de listas de reproducción.
- **Carpetas:** selección de carpetas y archivos de audio locales.
- **Reproductor:** controles de reproducción, canción anterior/siguiente, progreso y mini-reproductor.
- **Favoritos y búsqueda:** organización y localización de canciones.
- **Ajustes:** tema claro/oscuro/automático, personalización visual, volumen, velocidad, repetición, reproducción aleatoria y temporizador de apagado.
- **Ecualizador:** controles de ecualización implementados en la experiencia web.
- **Persistencia local:** preferencias y datos de la aplicación guardados en el almacenamiento local.
- **Biblioteca importada:** las canciones seleccionadas se guardan en IndexedDB para recuperarlas al volver a abrir la app; en Android/iOS se abre el selector de archivos del sistema.

Los formatos anunciados por la interfaz incluyen MP3, WAV, OGG, M4A y FLAC. La reproducción real de cada formato depende del soporte del motor de audio del dispositivo y del navegador/WebView.

## Estado móvil actual

| Elemento | Estado encontrado |
|---|---|
| Interfaz web adaptable | Implementada en un único archivo HTML |
| Capacitor | Configuración inicial, versión 7 |
| Dependencia Android | Declarada en `package.json` |
| Proyecto nativo Android | No está incluido en el repositorio |
| Dependencia iOS | Declarada en `package.json` |
| Proyecto nativo iOS | No está incluido en el repositorio |
| Identificador configurado | `com.marea.reproductor` |
| Nombre configurado | `Play Músic` |
| Compilación automatizada | Workflow `.github/workflows/mobile-build.yml` para Android e iOS Simulator, con publicación de APK beta en Releases |
| Capturas verificadas de Android/iOS | El workflow las genera desde emuladores y las publica en `docs/screenshots/` si ambos builds terminan correctamente |

Por tanto, **la configuración actual no significa que ya existan APK, AAB o IPA listos para distribuir**.

## Cómo convertir RTMusic en app para Android e iOS

La opción más directa es conservar la interfaz actual y completar la integración con Capacitor. Así se comparte la mayor parte del código entre plataformas y se evita mantener dos aplicaciones independientes.

### 1. Generar los proyectos nativos

La dependencia `@capacitor/ios` ya está declarada junto con Android. Los proyectos nativos se generan durante el workflow para evitar mantener archivos generados desactualizados dentro del repositorio.

Para hacerlo localmente desde `PlayMusic-apk`:

```bash
npm install
npx cap add android
npx cap add ios
npx cap sync
```

El proyecto Android se compila con Android Studio. El proyecto iOS se abre y compila con Xcode en macOS.

Antes de generar los proyectos definitivos hay que confirmar el identificador y el nombre de marca que se utilizarán en ambas tiendas. El valor actual `com.marea.reproductor` y el nombre `Play Músic` son los que aparecen en la configuración existente; conviene unificarlos con la identidad final de RTMusic antes de publicar.

### 2. Adaptar el acceso a la música del dispositivo

La aplicación web utiliza selección de archivos/carpetas del navegador. Ese comportamiento no es uniforme en Android e iOS: especialmente, la selección de carpetas mediante `webkitdirectory` no debe ser la única vía para importar música.

La versión móvil debe incorporar selectores nativos de archivos y gestionar correctamente las URI y permisos de cada sistema. También debe probar la importación de varios archivos, la persistencia de las canciones seleccionadas y la recuperación de la biblioteca después de cerrar y abrir la app.

### 3. Implementar reproducción en segundo plano

Para que sea un reproductor móvil completo, hay que añadir y probar:

- Reproducción con la pantalla apagada y al cambiar de aplicación.
- Controles desde la pantalla de bloqueo y el centro de notificaciones.
- Integración con los controles multimedia del sistema (Media Session).
- Gestión de llamadas, interrupciones de audio, auriculares y desconexión Bluetooth.
- Servicio multimedia/foreground service en Android cuando corresponda.
- Capacidades de audio en segundo plano y configuración de la sesión de audio en iOS.

No basta con que el audio funcione mientras la pantalla de la aplicación está abierta: estas funciones necesitan integración y configuración nativas.

### 4. Revisar almacenamiento y compatibilidad

Se debe comprobar que playlists, favoritos, ajustes y biblioteca sobrevivan al reinicio de la aplicación. También hay que revisar los formatos de audio en dispositivos físicos, el consumo de batería, archivos grandes, permisos denegados y archivos eliminados o movidos.

### 5. Preparar pruebas y compilaciones

- Android: probar en emulador y en teléfonos reales; generar APK para pruebas y AAB firmado para Google Play.
- iOS: probar en simulador y en iPhone real; generar el archivo de distribución mediante Xcode.
- Verificar tamaños de pantalla, áreas seguras, orientación, accesibilidad y rendimiento.
- Configurar firma, identificadores, iconos, splash screen y metadatos de las tiendas.

## Arquitectura recomendada

| Capa | Tecnología / responsabilidad |
|---|---|
| Interfaz compartida | HTML, CSS y JavaScript existentes |
| Contenedor móvil | Capacitor 7 |
| Android | Proyecto nativo generado con Capacitor y Android Studio |
| iOS | Proyecto nativo generado con Capacitor y Xcode |
| Archivos locales | Selectores nativos y almacenamiento/URI compatibles con cada plataforma |
| Audio | Motor actual para reproducción en primer plano; integración nativa para segundo plano y controles del sistema |
| Datos | Persistencia local; no es necesario añadir un servidor para una biblioteca personal |

**No recomiendo reescribir todo en React Native o Flutter en esta etapa.** Primero conviene completar y probar la ruta Capacitor, porque ya existe una interfaz web y una configuración inicial compatible con ese enfoque. Una reescritura solo tendría sentido si las pruebas revelan limitaciones importantes de la experiencia nativa.

## Capturas de pantalla

El workflow `.github/workflows/mobile-build.yml` compila el APK Android, construye la app para iOS Simulator y captura la pantalla inicial de ambos emuladores. Si los dos procesos terminan correctamente, publica las imágenes en este repositorio.

**Android**

![RTMusic ejecutándose en el emulador Android](docs/screenshots/android-home.png)

**iOS**

![RTMusic ejecutándose en el simulador de iPhone](docs/screenshots/ios-home.png)

Las primeras imágenes aparecerán después de que finalice correctamente la primera ejecución del workflow. Son capturas de los emuladores, no mockups.

## Desarrollo y compilación

### Requisitos

- Node.js compatible con Capacitor 7.
- GitHub Actions habilitado en el repositorio.
- Android SDK y Java 21 (configurados por el workflow).
- macOS con Xcode (runner de GitHub Actions) para compilar iOS Simulator.
- Un dispositivo físico de cada plataforma para validar audio, permisos y reproducción en segundo plano.

### Compilación automatizada

El workflow se ejecuta al cambiar archivos de `PlayMusic-apk/` o al actualizar el propio workflow. También se puede iniciar manualmente desde **GitHub → Actions → Build Android and iOS → Run workflow**.

Genera los artefactos `rtmusic-android-apk` y `rtmusic-ios-simulator-app`, además de las capturas de pantalla. Si Android pasa la prueba de instalación y arranque, publica `RTMusic-Android-beta.apk` en [Releases](https://github.com/Dodriandx1/RTMusic/releases/tag/android-beta). El paquete iOS generado es para simulador y **no es un IPA listo para App Store**.

### Sincronizar cambios web con los proyectos nativos

Después de modificar los archivos web:

```bash
cd PlayMusic-apk
npm install
npx cap sync
```

### Android

```bash
npx cap open android
```

En Android Studio se puede ejecutar la app en un emulador o dispositivo conectado y generar los paquetes de distribución desde las opciones de compilación.

### iOS

```bash
npx cap open ios
```

En Xcode se selecciona un simulador o dispositivo, se configura la firma y se genera el archivo de distribución. La compilación iOS requiere macOS.

## Publicación en las tiendas

- **Google Play:** cuenta de desarrollador, ficha de la aplicación, política de privacidad si corresponde, pruebas requeridas por Google Play, firma y archivo AAB.
- **Apple App Store:** cuenta Apple Developer, identificador de aplicación, certificados/perfiles de firma, privacidad, revisión de Apple y distribución mediante App Store Connect.

La aprobación no está garantizada por el hecho de compilar la aplicación. Hay que validar las políticas vigentes de cada tienda, especialmente las relacionadas con acceso a archivos, privacidad y reproducción de audio.

## Próximos pasos

- [ ] Definir el nombre e identificador definitivos de RTMusic.
- [x] Configurar la generación automatizada de proyectos Android e iOS de Capacitor.
- [x] Añadir compilación de prueba y capturas de emuladores en GitHub Actions.
- [ ] Implementar importación nativa de archivos de audio.
- [ ] Añadir reproducción en segundo plano y controles del sistema.
- [ ] Verificar persistencia y compatibilidad de formatos.
- [ ] Probar en dispositivos Android y iPhone.
- [ ] Ejecutar y validar el primer workflow de Android e iOS.
- [ ] Implementar reproducción en segundo plano y controles multimedia nativos.
- [ ] Probar en dispositivos físicos y preparar la publicación firmada.

## Licencia

Este proyecto incluye un archivo [LICENSE](LICENSE). Consulta sus términos antes de redistribuirlo o publicarlo.
