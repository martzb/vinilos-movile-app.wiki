# Equipo de trabajo

Nombre completo | Correo electrónico
-- | --
Rubén Eduardo Camargo Ortegón | r.camargoo@uniandes.edu.co
Diego Alejandro Rojas Diaz | da.rojasd1@uniandes.edu.co
David Rojas Jimenez | d.rojasj2@uniandes.edu.co
Brian Enrique Martinez Guevara | be.martinezg1@uniandes.edu.co

***

# Acuerdos y reglas del equipo
1. Puntualidad: Nos conectaremos 5 minutos antes de cada reunión.
1. Responsabilidad: Cada integrante cumplirá con sus tareas asignadas en el tiempo establecido.
1. Comunicación: Usaremos un canal oficial (WhatsApp/Discord) para informar avances o bloqueos.
1. Respeto: Escucharemos y valoraremos las ideas de todos los miembros.
1. Compromiso: Revisaremos el trabajo antes de entregarlo para asegurar calidad.

# Horarios de trabajo
Reunión obligatoria: Lunes: 20:30 – 22:00.
Reunión adicional (opcional): Jueves: 20:30 – 22:00.
Medio: Virtual (Google Meet / Teams)

***

# Product Backlog

El backlog de producto fue construido con base en las 8 historias de usuario proporcionadas.
Se priorizaron primero las funcionalidades de consulta (catálogo y detalles), ya que permiten entregar valor temprano al usuario.
Posteriormente se incluyeron funcionalidades de exploración (artistas y coleccionistas) y finalmente las funcionalidades de creación y edición (crear álbum y asociar tracks).
La distribución en sprints se realizó considerando la complejidad y el valor incremental del producto.

ID | Historia de Usuario | Descripción | Prioridad | Puntos | Sprint | Tareas
-- | -- | -- | -- | -- | -- | --
HU01 | Consultar catálogo de álbumes | Ver lista de álbumes disponibles | Alta | 3 | Sprint 1 | - Crear vista lista<br>- Consumir API<br>- Mostrar álbumes
HU02 | Ver detalle de un álbum | Ver información detallada de un álbum | Alta | 3 | Sprint 1 | - Crear vista detalle<br>- Navegación desde lista<br>- Mostrar datos
HU03 | Consultar listado de artistas | Ver lista de artistas | Media | 2 | Sprint 2 | - Crear vista artistas<br>- Consumir API<br>- Listar artistas
HU04 | Ver detalle de artista | Ver información detallada de artista | Media | 3 | Sprint 2 | - Vista detalle artista<br>- Navegación<br>- Mostrar info
HU05 | Consultar coleccionistas | Ver lista de coleccionistas | Media | 2 | Sprint 2 | - Vista coleccionistas<br>- Consumir API<br>- mostrar información básica
HU06 | Ver detalle de coleccionista | Ver gustos de coleccionista | Media | 3 | Sprint 3 | - Vista detalle<br>- Mostrar álbumes asociados<br>- Mostrar gustos musicales
HU07 | Crear un álbum | Agregar álbum al sistema | Alta | 5 | Sprint 3 | - Formulario<br>- Validaciones<br>- Enviar datos
HU08 | Asociar tracks a álbum | Agregar canciones a un álbum | Alta | 5 | Sprint 3 | - Formulario tracks<br>- Relación con álbum<br>- Guardar información

***

**Total puntos: 26**


# Tareas por historia de usuario
## HU01 – Consultar catálogo de álbumes
* Crear vista lista de álbumes
* Consumir API de álbumes
* Mostrar información básica (nombre, artista, imagen)

## HU02 – Ver detalle de álbum
* Crear vista de detalle
* Implementar navegación desde listado
* Mostrar información completa

## HU03 – Consultar artistas
* Crear vista listado de artistas
* Consumir API
* Mostrar lista

## HU04 – Ver detalle de artista
* Crear vista detalle
* Mostrar información del artista
* Navegación desde listado

## HU05 – Consultar coleccionistas
* Crear vista listado
* Consumir API
* Mostrar información básica

## HU06 – Ver detalle de coleccionista
* Crear vista detalle
* Mostrar gustos musicales
* Relacionar con álbumes

## HU07 – Crear álbum
* Crear formulario
* Validar datos
* Enviar información al backend

## HU08 – Asociar tracks a álbum
* Crear formulario de tracks
* Asociar tracks a álbum
* Guardar información

***

# Distribución por sprints
* Sprint 1: HU01, HU02
* Sprint 2: HU03, HU04, HU05
* Sprint 3: HU06, HU07, HU08

***

# Estrategia de trabajo
El equipo trabajará bajo un enfoque iterativo, donde cada sprint entregará funcionalidades funcionales del producto.
* Las tareas serán asignadas equitativamente según complejidad.
* Se hará seguimiento semanal en reuniones.
* Se usará el tablero de GitHub para control de avances.
* Cada integrante reportará bloqueos oportunamente.

# Diseño UX/UI
Se desarrollará un prototipo de media fidelidad que incluirá:
* Pantalla de catálogo de álbumes.
* Pantalla de detalle de álbum.
* Listado de artistas.
* Detalle de artista.
* Listado de coleccionistas.
* Detalle de coleccionista.
* Formulario de creación de álbum.
* Formulario de asociación de tracks.

El diseño será navegable y representará el flujo completo de las 8 historias de usuario.