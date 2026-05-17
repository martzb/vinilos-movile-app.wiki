# Sprint 3

## Tareas del Sprint

### HU06 – Ver detalle de coleccionista
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 21 | Crear fragmento de detalle de coleccionista | Brian | Sprint 3 |
| 22 | Mostrar álbumes y artistas favoritos del coleccionista | Brian | Sprint 3 |
| 23 | Mostrar gustos musicales del coleccionista | Ruben | Sprint 3 |
| 24 | Ejecutar pruebas E2E de la vista de detalle de coleccionista | Ruben | Sprint 3 |

### HU07 – Crear un álbum
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 25 | Crear formulario de registro de álbum | Diego | Sprint 3 |
| 26 | Validar campos obligatorios del formulario | Diego | Sprint 3 |
| 27 | Consumir endpoint POST /albums | David | Sprint 3 |
| 28 | Ejecutar pruebas E2E de la creación de álbum | David | Sprint 3 |

### HU08 – Asociar tracks a álbum
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 29 | Crear formulario de registro de tracks | Brian | Sprint 3 |
| 30 | Asociar track a un álbum existente | Brian | Sprint 3 |
| 31 | Consumir endpoint POST /albums/{id}/tracks | David | Sprint 3 |
| 32 | Ejecutar pruebas E2E de la asociación de tracks | David | Sprint 3 |

# Estrategia de Pruebas 
**Recurso:** 
---
## 1. Alcance Crítico (Foco en el Core)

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

---
## 5. Oráculo de Decisión (Falla/Pasa)
* **PASA:** 
* **FALLA:** 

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
| **Standard** (Android 13) | | | 0 | 0 | **PASA** |
| **Old Gen** (Android 9) | | | 0 | 0 | **PASA** |
| **High End** (Android 14) | | | 0 | 0 | **PASA** |

### Distribución de eventos

| Tipo de evento | % |
|---|---|
| Touch (tap/swipe) | |
| Motion | |
| Key | |
| Nav/System | |
| Trackball | |
| Flip | |
| Pinch zoom | |
| Rotation | |
| Otros | |

### Análisis de errores en logcat



**Veredicto:** 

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
| Tiempo arranque app | | | |
| Carga de listas (RecyclerView) | | | |
| Carga de imágenes (Glide) | | | |
| Navegación entre tabs | | | |
| Consumo de memoria | | | |
| Estabilidad bajo Monkey | | | |



---

## Conclusión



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



### Última ejecución exitosa

| Campo | Valor |
|---|---|
| **Job** | |
| **Estado** | |
| **Total de tests** | |
| **Failures** | 0 |
| **Skipped** | 0 |
| **Duración** | |
| **Tasa de éxito** | |
| **Artefacto** | |
| **Ruta del reporte** | |
| **Generado por** | |
| **Retención** | |

### Clases de prueba ejecutadas

| Clase | Tests | Failures | Skipped | Duración | Éxito |
|---|---|---|---|---|---|
| `AlbumDetailScreenTest` | 3 | 0 | 0 | | |
| `AlbumListScreenTest` | 6 | 0 | 0 | | |
| `CollectorListScreenTest` | 3 | 0 | 0 | | |
| `ExampleInstrumentedTest` | 1 | 0 | 0 | | |
| `MusicianDetailScreenTest` | 3 | 0 | 0 | | |
| `MusicianListScreenTest` | 3 | 0 | 0 | | |
| `WelcomeScreenTest` | 5 | 0 | 0 | | |

## Grabación demostración de pruebas


## Backlog Jira Express (Hitos Realizados)
| ID | Tarea | Estado |
| :--- | :--- | :--- |
| `[QA-04]` | | Completado |
| `[AUTO-02]` | | Completado |
| `[QA-05]` | | Completado |
| `[QA-06]` | | Completado |
| `[DOC-02]` | | Completado |
---
> [!TIP]
> **  **
> 

---

# 7. Análisis y Optimización de Consumo de Memoria



## Estrategia de Medición (Perfilamiento)


## Herramientas de Mitigación y Buenas Prácticas


### ¿Cómo mejora Glide la experiencia de memoria en nuestro código?


## Conclusión


---
