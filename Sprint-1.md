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
<img width="4000" height="680" alt="Diagrama Componentes Vinilos (1)" src="https://github.com/user-attachments/assets/aed94251-6d4c-4a92-a49f-370eaa7cb4fc" />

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
