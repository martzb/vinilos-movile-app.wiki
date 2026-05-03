# Sprint 2

---

## Release v1.0.1

Publicado automáticamente por el pipeline CI.

### Información del release

| Campo | Valor |
|---|---|
| **Tag** | `v1.0.1` |
| **Publicado** | 3 de Mayo 2026 |
| **Release URL** | [github.com/martzb/vinilos-movile-app/releases/tag/v1.0.1](https://github.com/martzb/vinilos-movile-app/releases/tag/v1.0.1) |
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

Se añade el proyecto con su respectiva credencial a SonarQube Cloud para mayor facilidad a continuación se visualiza el estado general en calidad del aplicativo: 

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/3e868254-2237-4532-9446-066765318467" />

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

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/7871d5ed-3c9c-4bcd-a88c-b20f407da665" />

---

### Quality Gate Status

El Quality Gate pasó por tres estados durante el historial del proyecto hasta quedar en verde:

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/bec364e7-2e37-4631-ac3e-1a5298d0367d" />

| Estado | Descripción |
|---|---|
| `Failed` | Estado inicial — cobertura insuficiente y issues presentes |
| `Warning` | Estado intermedio durante iteraciones anteriores |
| `Passed` | Estado final tras los tests añadidos — **Quality Gate en verde** |

El evento registrado por SonarCloud fue: **"Quality Gate: Green (was Red)"**.

### Coverage — Líneas cubiertas

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/ed5fc3f2-9d8e-4905-9ff0-f988fc712343" />

El gráfico muestra un salto abrupto en las líneas cubiertas ("Covered Lines") alrededor de las 10:00 AM, pasando de ~0 a ~300 líneas. Ese punto corresponde exactamente al push del commit con los 83 tests nuevos. Las "Lines to Cover" se mantuvieron estables (~480), lo que confirma que no se eliminó código sino que se aumentó la cobertura.

### Issues

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/92e5f9e4-20a1-4938-9b54-76ebea98b21c" />

El proyecto pasó de **4 issues a 0** tras el análisis. El issue eliminado fue el dead code detectado por el compilador en `AlbumDisplayUtils.kt`: el check `first is Map<*, *>` que siempre evaluaba a `false` porque `performers` ya está tipado como `List<Performer>`.

### Security Issues

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/0034ee68-b287-4da3-8c61-9c57a8398582" />

Línea plana en **0** durante todo el historial del proyecto. No se introdujeron ni existían vulnerabilidades de seguridad.

### Duplicated Lines

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/e0fa05de-97d2-4a23-ba78-ac1f530b18f6" />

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

# Retrospectiva Starfish

> **Iteración evaluada:** Inception

> **Objetivo:** Analizar el desempeño del equipo durante la iteración inicial, identificando fortalezas, debilidades y oportunidades de mejora para optimizar el trabajo en las siguientes iteraciones.

>
> **Insumos utilizados:**
> - Resultados de la coevaluación entre los miembros del equipo
> - Percepción general del equipo sobre el proceso de trabajo

---

| Sección | Brian Martínez | David Rojas | Diego Rojas | Rubén Camargo |
|---|---|---|---|---|
| **Keep Doing** — Seguir haciendo | - Realizar las tareas a su debido tiempo| - Realizar las tareas a su debido tiempo <br> -Informar por posibles retrasos |-Mantener el enfoque para resolver problemas técnicos <br> -Seguir documentando con la misma claridad | - Liderar la definición técnica del proyecto (pipeline CI/CD, arquitectura, backlog) <br> - Documentar decisiones con alto nivel de detalle y claridad |
| **More of** — Hacer más | - Atender a tiempo las tareas asignadas | -Tener mas iniciativa en el planteamiento de las actividades |-Participar mas activamente en discusiones técnicas del equipo <br> -Proponer mas mejoras en procesos o arquitectura | - Compartir más el conocimiento técnico con el equipo (pair programming, walkthroughs del pipeline) |
| **Less of** — Hacer menos | - No esperar el fin de semana para realizar las tareas | -No dialogar tanto con el equipo, ya que reduce la sinergia en el desarrollo de las actividades |-Reducir el sobreanálisis o sobreesfuerzo en tareas que no lo requiere<br> -Evitar aislarnos demasiado en el trabajo individual | - Asumir menos trabajo en solitario sin delegar partes al equipo |
| **Stop Doing** — Dejar de hacer | - No verificar las entregas asignadas | -No pedir ayuda en tareas, para terminar las tareas mas rapidamente |-No dejar tareas abiertas sin visibilidad para el equipo<br> -No recargar el trabajo buscando un mejor balance entre todos | - Evitar centralizar decisiones de infraestructura sin socializar las opciones primero |
| **Start Doing** — Empezar a hacer | - Comunicar avances a tiempo | -Realizar tareas con Pair Programing cuando tenga dificultades en la realizacion de alguna |-Comunicar avances y bloqueos de forma más seguida<br> -Pedir feedback de forma temprana | - Crear espacios cortos (15 min) para explicar al equipo las piezas de CI/CD y arquitectura que configuró |

---

## Conclusión general

El equipo demostró capacidad técnica para entregar las historias del Sprint 1 en tiempo, 
pero identificó como área de mejora prioritaria la **comunicación continua durante la ejecución**. 
La tendencia al trabajo individual generó silos de conocimiento y redujo la sinergia entre miembros. 
Para el siguiente sprint, el equipo se compromete a socializar avances y bloqueos de forma frecuente, 
practicar pair programming en tareas complejas y distribuir más equitativamente las decisiones técnicas, 
con el objetivo de construir un equipo más cohesionado y con conocimiento compartido.