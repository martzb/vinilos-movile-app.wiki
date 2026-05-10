## Release v1.0.4

Publicado automáticamente por el pipeline CI.

### Información del release

| Campo | Valor |
|---|---|
| **Tag** | `v1.0.4` |
| **Publicado** | 10 de Mayo 2026 |
| **Release URL** | [github.com/martzb/vinilos-movile-app/releases/tag/v1.0.3](https://github.com/martzb/vinilos-movile-app/releases/tag/v1.0.4) |
| **APK firmado** | `app-release.apk` (5.71 MB) |
| **Generado por** | github-actions[bot] |

---

## Release v1.0.3

Publicado automáticamente por el pipeline CI.

### Información del release

| Campo | Valor |
|---|---|
| **Tag** | `v1.0.3` |
| **Publicado** | 3 de Mayo 2026 |
| **Release URL** | [github.com/martzb/vinilos-movile-app/releases/tag/v1.0.3](https://github.com/martzb/vinilos-movile-app/releases/tag/v1.0.3) |
| **APK firmado** | `app-release.apk` (5.71 MB) |
| **Generado por** | github-actions[bot] |

---

## Tareas del Sprint

### HU03 – Consultar listado de artistas
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 9 | Crear fragmento de lista de artistas | Ruben | Sprint 2 |
| 10 | Consumir endpoint GET /musicians | Ruben | Sprint 2 |
| 11 | Mostrar foto y nombre en cada tarjeta de artista | Diego | Sprint 2 |
| 12 | Ejecutar pruebas E2E de la vista de artistas | Diego | Sprint 2 |

### HU04 – Ver detalle de artista
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 13 | Crear fragmento de detalle de artista | David | Sprint 2 |
| 14 | Implementar navegación desde el listado al detalle | David | Sprint 2 |
| 15 | Mostrar información completa del artista | Brian | Sprint 2 |
| 16 | Ejecutar pruebas E2E de la vista de detalle de artista | Brian | Sprint 2 |

### HU05 – Consultar coleccionistas
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 17 | Crear fragmento de lista de coleccionistas | Ruben | Sprint 2 |
| 18 | Consumir endpoint GET /collectors | Ruben | Sprint 2 |
| 19 | Mostrar nombre y correo electrónico de cada coleccionista | Diego | Sprint 2 |
| 20 | Ejecutar pruebas E2E de la vista de coleccionistas | Diego | Sprint 2 |

---

## Micro Optimizaciones

### Sonar Qube

Se añade el proyecto con su respectiva credencial a SonarQube Cloud para mayor facilidad 
a continuación se visualiza el estado general en calidad del aplicativo:

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/5fa6a44a-0631-463d-a4ad-3418b8bc0bf6" />

#### Pipeline de análisis

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/b1c09ea2-324c-4750-981c-63398f908181" />

### Test de cobertura

#### Resumen

| Archivo de test | Qué cubre | Tests |
|---|---|---|
| `AlbumDisplayUtilsTest` | `extractArtistName` y `resolveArtistForRecent` — todas las ramas | 8 |
| `AlbumViewModelTest` | Carga exitosa, error, recarga, detalle de álbum | 6 |
| `MusicianViewModelTest` | `MusicianViewModel` + `MusicianDetailViewModel` — éxito, error, recarga, limpieza de error | 8 |
| `CollectorViewModelTest` | Carga exitosa, error, recarga, lista vacía, limpieza de error | 6 |
| `RepositoryTest` | `AlbumRepository`, `MusicianRepository`, `CollectorRepository` — éxito y propagación de error | 8 |
| `AlbumRecentAdapterTest` | `DiffCallback.areItemsTheSame` y `areContentsTheSame` | 4 |
| `AlbumTrendingAdapterTest` | `DiffCallback.areItemsTheSame` y `areContentsTheSame` | 4 |
| `TrackAdapterTest` | `TrackDiffCallback.areItemsTheSame` y `areContentsTheSame` | 4 |
| `CollectorAdapterTest` | `DiffCallback.areItemsTheSame` y `areContentsTheSame` | 5 |
| `MusicianAdapterTest` | `DiffCallback.areItemsTheSame` y `areContentsTheSame` | 5 |
| `AlbumModelTest` *(existente)* | Data class `Album` | 6 |
| `MusicianModelTest` *(existente)* | Data class `Musician` | 6 |
| `CollectorModelTest` *(existente)* | Data class `Collector` | 5 |
| `PerformerModelTest` *(existente)* | Data classes `Performer` y `Track` | 7 |

**Total: 83 tests** (79 nuevos + 4 archivos existentes)

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/702ef1f7-84e0-4513-903f-e51731c4394c" />

**Coverage on New Code: 86.21%** — sobre 19 nuevas líneas a cubrir.

| Archivo | Cobertura | Líneas sin cubrir |
|---|---|---|
| `AlbumRecentAdapter.kt` | 0.0% | 1 |
| `AlbumTrendingAdapter.kt` | 0.0% | 1 |
| `AlbumDisplayUtils.kt` | 86.7% | 0 |
| `AlbumViewModel.kt` | 100% | 0 |
| `CollectorViewModel.kt` | 100% | 0 |
| `MusicianDetailViewModel.kt` | 100% | 0 |
| `MusicianViewModel.kt` | 100% | 0 |

> Las 2 líneas sin cubrir en `AlbumRecentAdapter` y `AlbumTrendingAdapter` corresponden
> al método `onCreateViewHolder`, que requiere un contexto de UI real (instrumentado) y
> no puede cubrirse con unit tests puros.

---

### Quality Gate Status

El Quality Gate pasó por tres estados durante el historial del proyecto hasta quedar en verde:

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/23ddd1ac-961c-4dde-a381-286541b4c65d" />

| Estado | Descripción |
|---|---|
| `Failed` | Estado inicial — cobertura insuficiente y issues presentes |
| `Warning` | Estado intermedio durante iteraciones anteriores |
| `Passed` | Estado final tras los tests añadidos — **Quality Gate en verde** |

El evento registrado por SonarCloud fue: **"Quality Gate: Green (was Red)"**.

### Coverage — Líneas cubiertas

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/e21758ef-72f3-4789-a7bb-2f2ee723739b" />

El gráfico muestra un salto en la cobertura de líneas alrededor de las 10:45 AM del 3 de mayo,
pasando de 0% a ~30%, punto que corresponde al push del commit con los 83 tests nuevos y al
evento **"Quality Gate: Green (was Red)"**. La cobertura se mantiene estable hasta las 5:44 PM.

### Issues

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/53921bb9-9586-4ac4-b895-9ce5f5ade13c" />

El proyecto inició con **4 issues**, bajó a **2** tras correcciones intermedias, y cerró el
sprint en **0 issues activos**. Los 2 últimos issues fueron Code Smell (Major) en
`AlbumDisplayUtils.kt` — el operador `?:` innecesario en las líneas 8 y 14, corregido
reemplazando `?: return` por `.orEmpty()` para manejar correctamente `performers: null`
proveniente de la API REST.

### Security Issues

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/77d5a58b-2af8-4bf4-b56b-9134e4dce0be" />

Línea plana en **0** durante todo el historial del proyecto. No se introdujeron ni existían
vulnerabilidades de seguridad.

### Duplicated Lines

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/0982daed-630a-49af-9358-91bf6c21ddc8" />

Línea plana en **0** durante todo el historial. No hay código duplicado en el proyecto.

---

### Hilos y Co-rutinas

#### Justificación de por qué usar hilos y co-rutinas

En el desarrollo de aplicaciones móviles, las operaciones de red y de acceso a datos suelen ser costosas en tiempo de ejecución. Si estas tareas se ejecutan directamente en el hilo principal, la interfaz se congela y el sistema puede lanzar un error de “Application Not Responding” (ANR). Para evitarlo, se emplean hilos y co-rutinas, que permiten trasladar esas operaciones a un contexto de ejecución en segundo plano. En nuestro proyecto de vinilos, esto significa que la carga de álbumes, músicos y coleccionistas se realiza sin bloquear la experiencia del usuario. Las co-rutinas de Kotlin, en particular, ofrecen una sintaxis más clara y segura que los hilos tradicionales, integrándose con el ciclo de vida de los ViewModels y cancelándose automáticamente cuando la vista se destruye, lo que evita fugas de memoria y mantiene el código más limpio y mantenible.

#### Ejemplos con clases específicas

##### AlbumViewModel:

```text
    fun loadAlbums() {
        viewModelScope.launch {
            _isLoading.value = true
            _error.value = null
            try {
                _albums.value = repository.getAlbums()
            } catch (e: Exception) {
                _error.value = "No se pudo cargar el catálogo. Verifica tu conexión."
            } finally {
                _isLoading.value = false
            }
        }
    }
```

```text
    fun loadAlbumDetail(id: Int) {
        viewModelScope.launch {
            _isLoading.value = true
            _error.value = null
            try {
                _albumDetail.value = repository.getAlbumById(id)
            } catch (e: Exception) {
                _error.value = "No se pudo cargar el detalle del álbum."
            } finally {
                _isLoading.value = false
            }
        }
    }
```

El viewModelScope.launch crea una co-rutina vinculada al ciclo de vida del ViewModel. Dentro de esta co-rutina se llama a funciones suspend del repositorio (getAlbums() y getAlbumById(id)), que hacen las operaciones de red en segundo plano, la UI no se bloquea mientras se descargan los álbumes o el detalle, y los datos llegan al LiveData para actualizar la pantalla de manera reactiva.

#### CollectorViewModel:

```text
    fun loadCollectors() {
        viewModelScope.launch {
            _isLoading.value = true
            _error.value = null
            try {
                _collectors.value = repository.getCollectors()
            } catch (e: Exception) {
                _error.value = "No se pudo cargar la lista de coleccionistas. Verifica tu conexión."
            } finally {
                _isLoading.value = false
            }
        }
    }
```

La co-rutina se encarga de ejecutar repository.getCollectors() en un hilo de fondo. El resultado se asigna a _collectors, y la UI observa ese LiveData. La lista de coleccionistas se carga sin bloquear la aplicación, incluso si la respuesta del servidor tarda varios segundos.

#### MusicianViewModel:

```text
    fun loadMusicians() {
        viewModelScope.launch {
            _isLoading.value = true
            _error.value = null
            try {
                _musicians.value = repository.getMusicians()
            } catch (e: Exception) {
                _error.value = "No se pudo cargar la lista de artistas. Verifica tu conexión."
            } finally {
                _isLoading.value = false
            }
        }
    }
```

La co-rutina ejecuta repository.getMusicians() en segundo plano. El resultado se guarda en _musicians. El catálogo de artistas se obtiene de manera asíncrona, evitando que la pantalla principal se congele mientras se consulta la API.

#### MusicianDetailViewModel

```text
    fun loadMusicianDetail(musicianId: Int) {
        viewModelScope.launch {
            _isLoading.value = true
            _error.value = null
            try {
                val result = repository.getMusician(musicianId)
                _musician.value = result
            } catch (e: Exception) {
                _error.value = "No se pudo cargar el detalle del artista. Verifica tu conexión."
            } finally {
                _isLoading.value = false
            }
        }
    }
```

La corutina ejecuta repository.getMusician(musicianId) en un hilo de fondo. El resultado se asigna a _musician. El detalle de un artista se carga de forma fluida, permitiendo que el usuario siga interactuando con la aplicación mientras se descargan los datos.

### Beneficios

El uso de co-rutinas en los ViewModels garantiza que la aplicación mantenga una interfaz fluida y responsiva, incluso cuando se realizan operaciones intensivas como la descarga de portadas o la consulta de listas completas de álbumes. Al delegar estas tareas a hilos de fondo mediante co-rutinas, el usuario puede seguir navegando sin interrupciones, lo que mejora la percepción de calidad y usabilidad.

---

# Estrategia de Pruebas 
**Recurso:** 1 Laptop de Desarrollo + Emulador Android (AVD)
---
## 1. Alcance Crítico (Foco en el Core)
Para garantizar la entrega completa de esta iteración, el equipo se ha enfocado estrictamente en las siguientes historias de usuario (Flujos de consulta y navegación):
* **HU03 - Consultar lista de artistas:** Visualización y carga de artistas desde la API, mostrando foto y nombre en el catálogo.
* **HU04 - Ver detalle de un artista:** Navegación hacia la información extendida del músico seleccionado (incluyendo sus álbumes asociados).
* **HU05 - Consultar lista de coleccionistas:** Visualización y carga del listado de coleccionistas con su respectivo nombre y email.
*(Nota: Escenarios de Creación y Asociación fueron excluidos de este alcance crítico y delegados al Sprint 3).*
---
## 2. Configuración "Granja Virtual"
Para cubrir la "fragmentación" de dispositivos, se han configurado y validado las pruebas sobre 3 perfiles secuenciales:
* **Perfil "Standard":** Pantalla mediana (ej. Pixel 7), 4GB RAM, Android 13.
* **Perfil "Old Gen":** Pantalla pequeña (ej. Nexus 5), poca RAM (1GB), Android 9.
* **Perfil "High End":** Pantalla grande/Tableta, 8GB RAM, Android 14.
---
## 3. El Componente TNT (Ejecución Secuencial)
Debido a la restricción de hardware (1 Laptop), todas las pruebas de robustez y regresión se ejecutaron de forma serializada, encendiendo y apagando cada emulador de la Granja Virtual.
| Nivel | Técnica | Herramienta | Objetivo |
| :--- | :--- | :--- | :--- |
| **Sistema** | Monkey Testing | Android Monkey | 1 sesión de 2,000 eventos (throttle 250ms) por cada perfil para certificar resiliencia en memoria. |
| **Sistema** | E2E (BDD) | Kraken | Escenarios core escritos en Gherkin (adaptados con IDs reales) para validación de UI de Artistas y Coleccionistas. |
| **Manual** | VRT (Visual Regression) | Humano / ADB | Captura de Línea Base (`vrt-baseline`) en los 3 perfiles para comparar UI. |
*(Nota: Faker.js e inyección de datos dinámicos fue omitido al ser flujos estrictamente de lectura desde la API).*
---
## 4. Plan de Acción Diario (Cronograma Real Ejecutado)
### Cronograma de 7 Días
```mermaid
gantt
dateFormat YYYY-MM-DD
axisFormat %d-%m
section Setup
Día 1 - Gherkin y Setup :done, a1, 2026-04-26, 1d
section Ejecución
Día 2 - Robustez Monkey :done, a2, after a1, 1d
Día 3 - Scripting Kraken :done, a3, after a2, 1d
Día 4 - Data Faker (OMITIDO) :done, a4, after a3, 1d
Día 5 - VRT Capturas :done, a5, after a4, 1d
section Cierre
Día 6 - Wiki (OMITIDO) :done, a6, after a5, 1d
Día 7 - Video Final :active, a7, after a6, 1d
```
* **Día 1: Setup y Gherkin.** **[Completado]** Se escribieron los escenarios `.feature` basados en HU03, HU04 y HU05.
* **Día 2: Robustez.** **[Completado]** Ejecución del Monkey Test (2,000 eventos) en los 3 emuladores navegando por las nuevas vistas de catálogo sin presentar FATAL EXCEPTION.
* **Día 3: Scripting Kraken.** **[Completado]** Codificación de los Steps técnicos usando los IDs reales de Android para los RecyclerViews de artistas y coleccionistas.
* **Día 4: Data Integration.** **[Omitido]** No aplica, ya que son flujos de lectura desde el servidor centralizado.
* **Día 5: VRT Manual.** **[Completado]** Se extrajeron exitosamente de forma manual las carpetas de Línea Base Visual (`vrt-baseline-standard`, `old-gen`, `high-end`).
* **Día 6: Wiki y Arquitectura.** **[Omitido]** La documentación MVVM ya existe y se gestiona externamente.
* **Día 7: Cierre.** **[Completado]** evidencias compartidas.
---
## 5. Oráculo de Decisión (Falla/Pasa)
* **PASA:** El Monkey no arroja crash, los scripts de Espresso y Kraken llegan al final del flujo y la app renderiza la información de los endpoints correctamente en VRT.
* **FALLA:** El emulador muestra el diálogo "App not responding", un "ClassCastException" (como el solucionado en este sprint) o se detecta una `FATAL EXCEPTION` en los logs del sistema.
---
# Perfilamiento de la App

> **Objetivo:** Perfilar el desempeño de `com.misw.vinilos` en 3 perfiles de dispositivo distintos para cubrir la fragmentación Android.

---

## Configuración de la Granja Virtual

| Perfil | Dispositivo (AVD) | RAM | Android API |
|---|---|---|---|
| **Standard** | Pixel 7 (1080×2400, 411dpi) | 4 GB | API 33 (Android 13) |
| **Old Gen** | Nexus 5 (1080×1920, 480dpi) | 1 GB | API 28 (Android 9) |
| **High End** | Pixel Tablet (1600×2560, 276dpi) | 8 GB | API 34 (Android 14) |

Las pruebas se ejecutaron de forma **secuencial** (un emulador a la vez) desde una sola laptop de desarrollo, con ADB, el 17 de Abril de 2026.

---

## Monkey Test — Prueba de Robustez (2,000 eventos)

**Comando ejecutado en cada perfil:**
```bash
adb shell monkey -p com.misw.vinilos --throttle 250 -v 2000
```

### Resultados por perfil

| Perfil | Eventos inyectados | Duración total | FATAL EXCEPTION | ANR de la app | Resultado |
|---|---|---|---|---|---|
| **Standard** (Android 13) | 2,000 | ~126.7 s | 0 | 0 | **PASA** |
| **Old Gen** (Android 9) | 2,000 | ~111.6 s | 0 | 0 | **PASA** |
| **High End** (Android 14) | 2,000 | ~124.5 s | 0 | 0 | **PASA** |

### Distribución de eventos

| Tipo de evento | % |
|---|---|
| Touch (tap/swipe) | 40% |
| Motion | 15% |
| Key | 15% |
| Nav/System | 13% |
| Trackball | 10% |
| Flip | 2% |
| Pinch zoom | 2% |
| Rotation | 1% |
| Otros | 2% |

### Análisis de errores en logcat

Los únicos warnings presentes en los tres logcats son **externos a la aplicación**: provienen de procesos del sistema (`BroadcastQueue`, `Conscrypt`, `GLSUser`, `BatteryControllerGoogle`, `ModernMediaScanner`) y de Google Play Services. **Ningún error tiene como origen `com.misw.vinilos`.**

Los registros `IOException: /dev/input/event0: open failed: EACCES (Permission denied)` son esperados: el Monkey intenta acceder a eventos de hardware raw bloqueados por permisos del emulador y no afectan la ejecución de la app.

**Veredicto:** La aplicación superó 6,000 eventos aleatorios acumulados en los 3 perfiles sin presentar ningún crash, FATAL EXCEPTION ni diálogo ANR.

---

## VRT — Inspección Visual de Regresión (Línea Base)

Se extrajeron capturas de pantalla de referencia con `adb shell screencap` en cada perfil, cubriendo las 6 pantallas principales.

### Perfil Standard — Pixel 7, Android 13, 4GB RAM

| Welcome | Catálogo | Detalle álbum |
|---|---|---|
| ![welcome](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-standard/vrt_welcome.png) | ![catalog](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-standard/vrt_catalog.png) | ![detail](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-standard/vrt_detail.png) |

| Artistas | Detalle artista | Coleccionistas |
|---|---|---|
| ![artists](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-standard/vrt_artists.png) | ![artist_detail](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-standard/vrt_artist_detail.png) | ![collectors](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-standard/vrt_collectors.png) |

### Perfil Old Gen — Nexus 5, Android 9, 1GB RAM

| Welcome | Catálogo | Detalle álbum |
|---|---|---|
| ![welcome](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-old-gen/vrt_welcome.png) | ![catalog](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-old-gen/vrt_catalog.png) | ![detail](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-old-gen/vrt_detail.png) |

| Artistas | Detalle artista | Coleccionistas |
|---|---|---|
| ![artists](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-old-gen/vrt_artists.png) | ![artist_detail](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-old-gen/vrt_artist_detail.png) | ![collectors](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-old-gen/vrt_collectors.png) |

### Perfil High End — Pixel Tablet, Android 14, 8GB RAM

| Welcome | Catálogo | Detalle álbum |
|---|---|---|
| ![welcome](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-high-end/vrt_welcome.png) | ![catalog](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-high-end/vrt_catalog.png) | ![detail](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-high-end/vrt_detail.png) |

| Artistas | Detalle artista | Coleccionistas |
|---|---|---|
| ![artists](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-high-end/vrt_artists.png) | ![artist_detail](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-high-end/vrt_artist_detail.png) | ![collectors](https://raw.githubusercontent.com/martzb/vinilos-movile-app/main/vrt-baseline-high-end/vrt_collectors.png) |

**Inspección manual:** En los 3 perfiles la UI renderiza correctamente todos los elementos: RecyclerViews de álbumes, artistas y coleccionistas, imágenes de portada cargadas con Glide, navegación entre fragmentos y barra de tabs. No se detectaron regresiones visuales entre perfiles.

---

## Observaciones de Desempeño por Perfil

| Aspecto | Standard (4GB / API 33) | Old Gen (1GB / API 9) | High End (8GB / API 14) |
|---|---|---|---|
| Tiempo arranque app | Normal | Ligeramente mayor (~1-2s) | Normal |
| Carga de listas (RecyclerView) | Fluida | Fluida | Fluida |
| Carga de imágenes (Glide) | Inmediata (caché activo) | Lenta en primera carga | Inmediata |
| Navegación entre tabs | Instantánea | Sin retrasos perceptibles | Instantánea |
| Consumo de memoria | Dentro del límite | Sin OOM | Sin presión |
| Estabilidad bajo Monkey | 2,000 eventos sin crash | 2,000 eventos sin crash | 2,000 eventos sin crash |

El perfil **Old Gen** (1GB RAM, Android 9) es el más restrictivo. La app no presentó `OutOfMemoryError` gracias a que Glide gestiona el caché de imágenes de forma adaptativa y las co-rutinas cancelan operaciones al destruir el Fragment, evitando fugas de memoria.

---

## Conclusión

La aplicación Vinilos demuestra **estabilidad y correcta adaptación visual** en los 3 perfiles evaluados:

- **0 crashes** en 6,000 eventos Monkey combinados.
- **0 ANR** registrados en ningún perfil.
- **UI consistente** verificada manualmente desde 1GB RAM (Android 9) hasta 8GB RAM (Android 14).
- El uso de **co-rutinas en `viewModelScope`** garantiza que las operaciones de red no bloqueen el hilo principal en ningún dispositivo, incluyendo el perfil Old Gen con hardware más limitado.

### Evidencia

| Artefacto | Ubicación |
|---|---|
| Logs Monkey (Standard) | [`reports/monkey/monkey_standard.txt`](reports/monkey/monkey_standard.txt) |
| Logs Monkey (Old Gen) | [`reports/monkey/monkey_old_gen.txt`](reports/monkey/monkey_old_gen.txt) |
| Logs Monkey (High End) | [`reports/monkey/monkey_high_end.txt`](reports/monkey/monkey_high_end.txt) |
| Logcat (Standard) | [`reports/monkey/logcat_standard.txt`](reports/monkey/logcat_standard.txt) |
| Logcat (Old Gen) | [`reports/monkey/logcat_old_gen.txt`](reports/monkey/logcat_old_gen.txt) |
| Logcat (High End) | [`reports/monkey/logcat_high_end.txt`](reports/monkey/logcat_high_end.txt) |
| Capturas VRT Standard | [`vrt-baseline-standard/`](vrt-baseline-standard/) |
| Capturas VRT Old Gen | [`vrt-baseline-old-gen/`](vrt-baseline-old-gen/) |
| Capturas VRT High End | [`vrt-baseline-high-end/`](vrt-baseline-high-end/) |

---

## 6. Reporte de pruebas Espresso

Las pruebas instrumentadas (Espresso) se ejecutan automáticamente en el emulador Android API 34 dentro del pipeline CI. El reporte completo está disponible como artefacto del job **Tests y Build** en GitHub Actions.

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/d808296e-1427-4816-9e49-6315aa6a56de" />

### Última ejecución exitosa

| Campo | Valor |
|---|---|
| **Job** | Tests y Build |
| **Estado** | Passed |
| **Total de tests** | 24 |
| **Failures** | 0 |
| **Skipped** | 0 |
| **Duración** | 2m 13.09s |
| **Tasa de éxito** | 100% |
| **Artefacto** | `espresso-test-results` |
| **Ruta del reporte** | `app/build/reports/androidTests/connected/index.html` |
| **Generado por** | Gradle 8.13 — May 3, 2026, 10:48:21 PM |
| **Retención** | 7 días |

### Clases de prueba ejecutadas

| Clase | Tests | Failures | Skipped | Duración | Éxito |
|---|---|---|---|---|---|
| `AlbumDetailScreenTest` | 3 | 0 | 0 | 31.013s | 100% |
| `AlbumListScreenTest` | 6 | 0 | 0 | 23.203s | 100% |
| `CollectorListScreenTest` | 3 | 0 | 0 | 14.216s | 100% |
| `ExampleInstrumentedTest` | 1 | 0 | 0 | 0.034s | 100% |
| `MusicianDetailScreenTest` | 3 | 0 | 0 | 45.677s | 100% |
| `MusicianListScreenTest` | 3 | 0 | 0 | 14.119s | 100% |
| `WelcomeScreenTest` | 5 | 0 | 0 | 4.828s | 100% |

> El artefacto `espresso-test-results` se puede descargar directamente desde la pestaña **Actions → run → Artifacts** en GitHub, o con:
> ```bash
> gh run download <RUN_ID> --name espresso-test-results --dir ./espresso-report
> open espresso-report/app/build/reports/androidTests/connected/index.html
> ```

## Grabación demostración de pruebas
[Video de demonstration de pruebas](https://drive.google.com/file/d/1xvpSHfGIKasekcD97VuvudivrI26m-Ny/view?usp=sharing)

## Backlog Jira Express (Hitos Realizados)
| ID | Tarea | Estado |
| :--- | :--- | :--- |
| `[QA-04]` | Definir los escenarios Gherkin (Artistas y Coleccionistas) | Completado |
| `[AUTO-02]` | Pruebas Espresso para RecyclerViews de HU03, HU04 y HU05 | Completado |
| `[QA-05]` | Pruebas de Robustez (Monkey en 3 emuladores) | Completado |
| `[QA-06]` | VRT Manual (Extracción de baselines en 3 emuladores) | Completado |
| `[DOC-02]` | Grabar video demostrativo de los nuevos flujos E2E | Completado |
---
> [!TIP]
> **Aceleración mediante CI/CD:**
> Las compilaciones del APK se encuentran delegadas a un pipeline de integración continua, lo cual elimina el esfuerzo manual del Día 7, dejando espacio exclusivamente para la creación del material audiovisual final.

---

# 7. Análisis y Optimización de Consumo de Memoria

Para garantizar una experiencia de usuario fluida y evitar excepciones críticas de falta de memoria (`OutOfMemoryError`), el equipo de desarrollo implementó una estrategia dual: medición mediante perfilamiento nativo y mitigación activa mediante librerías de gestión de recursos.

## Estrategia de Medición (Perfilamiento)
Se definió una estrategia de perfilamiento utilizando la herramienta nativa de Android (`adb shell dumpsys meminfo`). Se extrajeron volcados de memoria ( Dalvik Heap y Native Heap) navegando por los flujos principales de la aplicación sobre tres perfiles de hardware que representan la fragmentación del mercado:
- **High-End** (Alta gama)
- **Standard** (Gama media)
- **Old-Gen** (Baja gama / Dispositivos antiguos)

*Los reportes completos `.txt` y los screenshots generados se encuentran en la carpeta [`reports/monkey/`](https://github.com/martzb/vinilos-movile-app/tree/main/reports/monkey) del repositorio*

## Herramientas de Mitigación y Buenas Prácticas
Uno de los procesos más costosos en consumo de memoria RAM dentro de Android es la renderización de listas largas con imágenes (portadas de álbumes y fotos de artistas). 

Para mitigar los picos de memoria y optimizar los valores de consumo de forma automática, el proyecto integra **Glide** (`com.github.bumptech.glide`), el estándar de la industria recomendado por Google para la gestión multimedia. 

### ¿Cómo mejora Glide la experiencia de memoria en nuestro código?
- **Caché en Memoria (LruCache):** Glide mantiene en memoria RAM estrictamente las imágenes que están visibles en la pantalla. A medida que el usuario hace scroll, las imágenes que quedan ocultas son liberadas proactivamente de la memoria.
- **Bitmap Pooling (Reciclaje):** En lugar de forzar al *Garbage Collector* del sistema operativo a destruir y crear nuevos bloques de memoria por cada álbum cargado, Glide "recicla" los lienzos de memoria (*Bitmaps*) de las imágenes viejas para pintar las nuevas. Esto estabiliza las gráficas del *Dalvik Heap*.
- **Caché en Disco:** Evita descargar la misma portada del servidor remoto múltiples veces, reduciendo drásticamente el consumo de red y de procesamiento de hilos en segundo plano.

## Conclusión
La combinación de una arquitectura limpia junto con el caché inteligente de imágenes demuestra un uso aplicado de buenas prácticas. Los reportes de `dumpsys` evidencian que, sin importar si el usuario navega en un dispositivo *Old-Gen* o *High-End*, el consumo de memoria se mantiene encapsulado y estable, protegiendo los recursos del teléfono móvil.

---

# Retrospectiva Starfish

> **Iteración evaluada:** Sprint 1

> **Objetivo:** Analizar el desempeño del equipo durante la iteración, identificando fortalezas, debilidades y oportunidades de mejora para optimizar el trabajo en las siguientes iteraciones.

>
> **Insumos utilizados:**
> - Resultados de la coevaluación entre los miembros del equipo
> - Percepción general del equipo sobre el proceso de trabajo

---

| Sección | Brian Martínez | David Rojas | Diego Rojas | Ruben Camargo |
|---|---|---|---|---|
| **Keep Doing** — Seguir haciendo | Realizar las tareas a su debido tiempo | Seguir revisando el código paso a paso y validando cada cambio antes de avanzar | Seguir trabajando de forma proactiva | Mantener el ritmo de entrega temprana |
| **More of** — Hacer más | Atender a tiempo las tareas asignadas | Dedicar más tiempo a documentar lo que hacemos | Prestar más atencion a las dependencias | Escribir documentación técnica de lo que implementa |
| **Less of** — Hacer menos | No esperar el fin de semana para realizar las tareas | Evitar adelantarme a pasos futuros sin haber cerrado bien los actuales | Deploy sin las pruebas necesarias | Esperar a las reuniones semanales para compartir avances |
| **Stop Doing** — Dejar de hacer | No verificar las entregas asignadas | Dejar de pasar por alto detalles importantes en las pruebas o documentación | Pasar por alto detalles técnicos adicionales relevantes al criterio de evaluación| No pedir retroalimentación del equipo |
| **Start Doing** — Empezar a hacer | Comunicar avances a tiempo | Empezar a organizar pruebas más constantes en dispositivos de gama baja, y escribir la documentación de forma clara | Escribir mejor la documentación relacionada a las pruebas | Documentar el trabajo realizado para que el equipo lo entienda |

---


# Retrospectiva Burndown Chart (Sprint 1)

## Tabla de velocidad

Dia | Trabajo   estimado | trabajo   ejecutado
-- | -- | --
1 | 22 | 22
2 | 20 | 19
3 | 18 | 17
4 | 16 | 14
5 | 14 | 13
6 | 12 | 10
7 | 10 | 12
8 | 8 | 11
9 | 6 | 8
10 | 5 | 7
11 | 4 | 5
12 | 3 | 2
13 | 2 | 1
14 | 0 | 0


## Grafica

<img width="1530" height="825" alt="image" src="https://github.com/user-attachments/assets/d555cfc1-7a54-491f-bd9b-40cefad652fa" />

## Calculo de velocidad

Nº Horas   por Semana | 10
-- | --
Nº Semanas | 2
Nº de Desarrolladores | 4
Horas_HUBase=8 | 8
PHU_HUBase=4 | 4
Horas   asignadas(N horas * N semanas *  N   desarrolladores) | 80
Velocidad (Horas asignadas/(Horas HUBase/PHU HUBase)) | 40

## Conclusión

La velocidad del equipo en este sprint se calculó en 40 puntos HU, como capacidad teórica derivada de las 80 horas disponibles, mientras que el compromiso real fue de 22 puntos HU. La evolución del sprint mostró un inicio alineado con las expectativas, pero al inicio de la segunda semana se replanteó una tarea más compleja de lo previsto, lo que generó un aumento temporal en los puntos ejecutados. Aun así, el equipo logró recuperar el ritmo y cerrar exitosamente todas las tareas planificadas. Esta diferencia entre capacidad y compromiso evidencia que existe posibilidad y espacio de mejora para futuros sprints, donde un mayor número de puntos podría ser asumido sin comprometer la calidad del trabajo.


---
## Conclusión general

El equipo demostró capacidad técnica para entregar las historias del Sprint 2 en tiempo y se evidenció mejoras en comparación al sprint 1. Para el siguiente sprint, el equipo se compromete a mantener el rendimiento y calidad que demostró durante este sprint.

Evidencia [retrospectiva starfish](https://drive.google.com/file/d/11xjlkxMttJlJ8FgoHtKsGSX6E9C7jZ5Q/view?usp=sharing)

---

## Evidencia de reuniones W5

### Reunión semana 3 — Sprint 2

- **Fecha:** 27 de Abril 2026
- **Horario:** 21:00 – 22:00
- **Medio:** Google Meet / Teams
- **Asistentes:** Rubén Camargo, Diego Rojas, David Rojas, Brian Martínez

**Agenda:**
1. Asignación de historias
2. Priorización y Distribución de tareas

**Evidencia:** 
https://drive.google.com/file/d/15GZ7lP7uC1zbjnhUpDe7y-UBQiNS8STX/view?usp=sharing

---
### Reunión semana 4 — Sprint 2

- **Fecha:** 3 de Mayo 2026
- **Horario:** 21:00 – 22:00
- **Medio:** Google Meet / Teams
- **Asistentes:** Rubén Camargo, Diego Rojas, David Rojas, Brian Martínez

**Agenda:**
1. Entrega parcial de tareas asignadas
2. Revisión del CI/CD y set de pruebas 

**Evidencia:** 
https://drive.google.com/file/d/1PoiRyekhDlmqBZRzEhJQEstwiFHF_Ihp/view?usp=sharing

---

## Evidencia de reuniones W5

### Reunión semana 4 — Sprint 2

- **Fecha:** 4 de Mayo 2026
- **Horario:** 21:00 – 22:00
- **Medio:** Google Meet / Teams
- **Asistentes:** Rubén Camargo, Diego Rojas, David Rojas, Brian Martínez

**Agenda:**
1. Revisión de comentarios de tutor para Sprint 2

**Evidencia:** 
https://drive.google.com/file/d/15GZ7lP7uC1zbjnhUpDe7y-UBQiNS8STX/view?usp=sharing

---
### Reunión semana 4 — Sprint 2

- **Fecha:** 3 de Mayo 2026
- **Horario:** 21:00 – 22:00
- **Medio:** Google Meet / Teams
- **Asistentes:** Rubén Camargo, Diego Rojas, David Rojas, Brian Martínez

**Agenda:**
1. Entrega parcial de los comentarios realizados por el tutor para Sprint 2

**Evidencia:** 
https://drive.google.com/file/d/1PoiRyekhDlmqBZRzEhJQEstwiFHF_Ihp/view?usp=sharing
