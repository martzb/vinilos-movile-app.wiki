# Sprint 2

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

```text

```