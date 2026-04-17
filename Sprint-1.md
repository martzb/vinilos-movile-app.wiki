# Sprint 1

## Tareas del Sprint

### HU01 – Consultar catálogo de álbumes
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 1 | Crear fragmento de lista de álbumes | Ruben | Sprint 1 |
| 2 | Consumir endpoint GET /albums | Ruben | Sprint 1 |
| 3 | Mostrar portada, nombre y artista en cada tarjeta | Diego | Sprint 1 |
| 4 | Ejecutar pruebas E2E de la vista de catálogo | Diego | Sprint 1 |

### HU02 – Ver detalle de un álbum
| # | Tarea | Responsable | Sprint |
|---|---|---|---|
| 5 | Crear fragmento de detalle de álbum | David | Sprint 1 |
| 6 | Implementar navegación desde el listado al detalle | David | Sprint 1 |
| 7 | Mostrar tracks, artista, año y descripción del álbum | Brian | Sprint 1 |
| 8 | Ejecutar pruebas E2E de la vista de detalle de álbum | Brian | Sprint 1 |

## Arquitectura

### Diagrama de clases

![Copia de Diagrama de clases V2](https://github.com/user-attachments/assets/1f6b88c8-b6c6-4ca7-9bfc-cf5eabbf26ac)

#### Decisiones de diseño

##### Separación de responsabilidades:

* Los Modelos contienen únicamente atributos y relaciones del dominio (álbumes, artistas, coleccionistas, tracks).

* Los ViewModels concentran la lógica de negocio y exponen métodos para consultar, filtrar, crear o actualizar datos.

* Las Views se limitan a mostrar la información y a invocar métodos del ViewModel.

#### Consistencia con MVVM:

* Se garantiza que la vista nunca interactúe directamente con los modelos.

* Los ViewModels actúan como puente, manteniendo la aplicación escalable y mantenible.

### Diagrama de componentes
<img width="4000" height="650" alt="Diagrama Componentes Vinilos (2)" src="https://github.com/user-attachments/assets/d196b6fa-7c2d-41c7-b0f3-f0a15cd7991b"/>

#### Decisiones de diseño
* Cada entidad del dominio (Album, Artista, Coleccionista, Track) cuenta con un repositorio dedicado que actúa como único punto de acceso a los datos para el ViewModel. El repositorio encapsula la lógica de decisión entre dos fuentes: la API REST a través de VinilosApiService (datos en línea) y la base de datos local Room a través de AlbumDao (caché offline). Esta decisión evita que el ViewModel conozca el origen concreto de los datos, lo que reduce el acoplamiento entre capas y facilita las pruebas unitarias al permitir sustituir cualquier fuente por un doble de prueba sin modificar la lógica de presentación.

* Cada ViewModel declara sus atributos de estado como MutableLiveData de acceso privado (p. ej. _albumes) y los expone públicamente solo como LiveData de solo lectura (p. ej. albumes). Esta asimetría garantiza que únicamente el propio ViewModel puede mutar el estado, mientras que los Fragments de la capa View únicamente pueden observarlo.

* Para cada lista de dominio se definió un Adapter independiente (AlbumAdapter, ArtistaAdapter, ColeccionistaAdapter), desacoplado del Fragment que lo usa. Los Fragments delegan en el adaptador exclusivamente la responsabilidad de transformar una lista de entidades en vistas infladas, mientras que ellos mismos se limitan a observar el LiveData del ViewModel y a llamar a submitList(). Esta decisión respeta el principio de responsabilidad única dentro de la propia capa View y hace que cada adaptador sea reutilizable en más de un Fragment sin duplicar lógica de presentación.

#### Consistencia con MVVM
* Ningún ViewModel del diagrama contiene referencias a Fragments, Adapters ni a objetos del framework de UI de Android (Context, View, FragmentManager). La comunicación desde el ViewModel hacia la Vista ocurre exclusivamente a través del mecanismo reactivo de LiveData.

* El diagrama muestra que las dependencias fluyen en un único sentido: la capa View conoce al ViewModel, el ViewModel conoce al Repository, y el Repository conoce al DAO y al ApiService. Ninguna capa inferior referencia a una capa superior. Esta unidireccionalidad es la garantía estructural de que el patrón MVVM se aplica de forma coherente

---

## Pipeline de integración continua

El proyecto cuenta con un pipeline de GitHub Actions que automatiza pruebas, construcción y publicación de releases.

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/73a7bd11-c561-4320-8c48-6db900955a36" />

### Flujo general

```
Push / PR a main o develop
        ↓
┌─────────────────────────┐
│   JOB 1: Tests y Build  │
│  · Compila el proyecto  │
│  · Ejecuta unit tests   │
│  · Ejecuta pruebas E2E  │
│    (Espresso en emulador│
│     API 34)             │
└────────────┬────────────┘
             │ (si tests pasan)
             ▼
┌─────────────────────────┐
│  JOB 2: APK Release     │
│  · Firma el APK con el  │
│    keystore almacenado  │
│    en GitHub Secrets    │
│  · Verifica que el APK  │
│    fue generado         │
│  · Sube el APK como     │
│    artefacto temporal   │
└────────────┬────────────┘
             │ (solo workflow_dispatch)
             ▼
┌─────────────────────────┐
│  JOB 3: Release y Merge │
│  · Incrementa versión   │
│    en build.gradle.kts  │
│  · Crea rama release_vX │
│  · Merge release → main │
│  · Crea GitHub Release  │
│    con changelog auto   │
│  · Adjunta el APK       │
│    firmado al release   │
│  · Merge main → develop │
│  · Elimina rama release │
└─────────────────────────┘
```

### Cuándo se ejecuta cada job

| Evento | Tests y Build | APK Release Check | Release y Merge |
|--------|:---:|:---:|:---:|
| Push a `develop` | ✅ | ✅ | ❌ |
| Push a `main` | ✅ | ✅ | ❌ |
| Pull Request a `main` | ✅ | ✅ | ❌ |
| Ejecución manual (`workflow_dispatch`) | ✅ | ✅ | ✅ |

### APK instalable

El APK generado en cada release está firmado con el keystore del proyecto y puede instalarse directamente en cualquier dispositivo Android habilitando **"Instalar desde fuentes desconocidas"** en Ajustes → Seguridad.

Los secrets de firma (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`) están almacenados en GitHub Secrets y nunca se exponen en el código.

---

## Despliegue del backend

### Railway fork del repositorio

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/c6aa3e5c-835f-44de-8494-45ec64864b6f" />

<img width="1010" height="580" alt="image" src="https://github.com/user-attachments/assets/565a61e6-dcbd-4d4d-91b8-37a9a926d3b7" />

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
| **Keep Doing** — Seguir haciendo | | | | |
| **More of** — Hacer más | | | | |
| **Less of** — Hacer menos | | | | |
| **Stop Doing** — Dejar de hacer | | | | |
| **Start Doing** — Empezar a hacer | | | | |

---

## Conclusión general

> _Completar al finalizar la retrospectiva grupal._

---

## Evidencia de reuniones W1

### Reunión semana 1 — Sprint 1

- **Fecha:** 13 de Abril 2026
- **Horario:** 21:00 – 22:00
- **Medio:** Google Meet / Teams
- **Asistentes:** Rubén Camargo, Diego Rojas, David Rojas, Brian Martínez

**Agenda:**
1. Asignación de historias
2. Priorización y Distribución de tareas

**Evidencia:** 
https://drive.google.com/file/d/1CPIq2WrIAPWwtrsRxA3PJxedS8MgSd1h/view?usp=sharing

---
