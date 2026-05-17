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