# Plan de Pruebas Unitarias para Focalboard

## 1. Visión general

El presente documento define el plan de pruebas unitarias aplicado al sistema **Focalboard**, una plataforma colaborativa orientada a la gestión de proyectos mediante tableros, tarjetas y espacios de trabajo.

El propósito del plan es establecer la estrategia, metodología, herramientas y entorno necesario para realizar un proceso organizado de validación unitaria sobre los componentes principales del sistema.

Focalboard posee una arquitectura cliente-servidor conformada principalmente por:

- Backend desarrollado en **Go**.
- Frontend desarrollado con **React y TypeScript**.
- Comunicación mediante servicios internos y API REST.

Debido a esta arquitectura, las pruebas unitarias serán planificadas considerando la separación entre componentes backend y frontend, manteniendo independencia entre las unidades evaluadas.

---

## 2. Objetivos de las pruebas unitarias

### Objetivo general

Definir un plan estructurado de pruebas unitarias para Focalboard que permita establecer la metodología, herramientas, estrategia y ambiente necesario para validar unidades individuales del sistema, contribuyendo a mejorar la calidad y mantenibilidad del software.

---

### Objetivos específicos

- Identificar componentes del sistema adecuados para validación mediante pruebas unitarias.
- Definir una estrategia de pruebas alineada con la arquitectura del producto.
- Seleccionar herramientas compatibles con las tecnologías utilizadas por Focalboard.
- Establecer un ambiente controlado para la ejecución del proceso de pruebas.
- Aplicar principios de aislamiento entre componentes.
- Facilitar la detección temprana de defectos durante el desarrollo.
- Mantener una documentación organizada del proceso de aseguramiento de calidad.

---

## 3. Plan de Pruebas
# Matriz de Trazabilidad: Requisito -> Caso de Prueba - Proyecto Focalboard

Este documento define la **Matriz de Trazabilidad** que mapea las Historias de Usuario (Requisitos Funcionales) con sus respectivos Casos de Prueba (CP) funcionales para el proyecto Focalboard. Permite asegurar que cada funcionalidad implementada cuente con una estrategia de validación de caja negra.

---

# Especificación y Diseño de Pruebas Unitarias - Proyecto Focalboard

Este documento define el diseño detallado y las especificaciones de las **Pruebas Unitarias (PU)** requeridas para el proyecto Focalboard, de acuerdo con las fases de incremento de cobertura detalladas en el **Plan de Pruebas Unitarias**. 

El diseño está dividido en dos partes principales, apuntando a los cuellos de botella identificados: la lógica de negocio del servidor (`server/app`) y los componentes de interacción visual de la interfaz de usuario (`webapp/src/components`), con el objetivo de elevar la cobertura de código del 56% actual al **85%** requerido.

---

## 1. Mapeo General de Pruebas Unitarias

| ID Prueba | Tipo de Unidad | Componente / Paquete | Unidad de Código a Probar (Función/Componente) | Objetivo del Test |
| :--- | :---: | :--- | :--- | :--- |
| **PU-APP-01** | Backend (Go) | `server/app/blocks.go` | `App.CreateBlock` | Validar la inserción de un bloque tipo tarjeta con almacenamiento exitoso. |
| **PU-APP-02** | Backend (Go) | `server/app/blocks.go` | `App.DeleteBlock` | Comprobar que eliminar un bloque inexistente retorne un error controlado `ErrNotFound`. |
| **PU-APP-03** | Backend (Go) | `server/app/members.go` | `App.AddMember` | Verificar la asignación de miembros y auditoría del rol del colaborador. |
| **PU-APP-04** | Backend (Go) | `server/app/import.go` | `App.ImportTrello` | Asegurar que la subida de un JSON corrupto de Trello lance una excepción de parsing. |
| **PU-APP-05** | Backend (Go) | `server/app/export.go` | `App.ExportBoardArchive` | Validar que el empaquetado del archivo comprimido genere la estructura ZIP y JSONL correcta. |
| **PU-UI-01** | Frontend (React) | `webapp/.../CardDetail` | Componente `<CardDetail>` | Verificar que la escritura y clic en enviar comentario dispare la acción de publicación. |
| **PU-UI-02** | Frontend (React) | `webapp/.../BoardView` | Componente `<BoardViewSelector>` | Validar que el clic en la pestaña de vista "Table" cambie el estado de renderizado. |
| **PU-UI-03** | Frontend (React) | `webapp/.../Sidebar` | Componente `<Sidebar>` | Verificar que la lista de tableros del usuario en el store Redux se renderice completamente. |
| **PU-UI-04** | Frontend (React) | `webapp/.../Settings` | Componente `<SettingsDialog>` | Validar que el selector de tema modifique el estado del tema de visualización global (Dark/Light). |
| **PU-UI-05** | Frontend (React) | `webapp/.../Properties` | Componente `<CardPropertyDate>` | Verificar que la selección en el calendario interactivo actualice la propiedad de fecha. |

---

## 2. Especificación de Pruebas Unitarias del Backend (Go)

A continuación se detallan los casos de prueba diseñados para la lógica de negocio del servidor en Go (`server/app`).

### PU-APP-01: Creación de Bloque de Tarjeta Exitosa (`CreateBlock`)
* **Unidad Bajo Prueba:** `App.CreateBlock(block *model.Block, userID string)`
* **Precondición:** El usuario creador existe y la sesión es válida.
* **Mocks Configurados:** 
  * Mock `Store.CreateBlock(block)` configurado para retornar `nil` (sin error) y asignar un ID aleatorio.
* **Datos de Entrada (Parámetros):**
  * `block`: Puntero a objeto `model.Block` con tipo `"card"`, título `"Nueva Tarea"`, parentID `"board-1"`.
  * `userID`: `"user-admin-1"`.
* **Secuencia Lógica / Pasos:**
  1. Instanciar la estructura `App` inyectando el mock del `Store`.
  2. Invocar `CreateBlock` pasando el bloque y el ID de usuario.
* **Aserciones (Criterio de Aceptación):**
  * `assert.NoError(t, err)`: No debe retornar error.
  * `assert.NotEmpty(t, returnedBlock.ID)`: El ID de la tarjeta debe haber sido generado.
  * `assert.Equal(t, "Nueva Tarea", returnedBlock.Title)`: El título debe coincidir.

### PU-APP-02: Retorno de Error al Eliminar un Bloque Inexistente (`DeleteBlock`)
* **Unidad Bajo Prueba:** `App.DeleteBlock(blockID string, modifiedBy string)`
* **Precondición:** Ninguna.
* **Mocks Configurados:**
  * Mock `Store.GetBlock(blockID)` configurado para retornar `nil` (objeto nulo) y un error del tipo `ErrNotFound`.
* **Datos de Entrada:**
  * `blockID`: `"invalid-block-uuid-9999"`.
  * `modifiedBy`: `"user-editor-1"`.
* **Secuencia Lógica:**
  1. Invocar `DeleteBlock` con el ID inexistente.
* **Aserciones:**
  * `assert.Error(t, err)`: Debe retornar un error.
  * `assert.True(t, model.IsErrNotFound(err))`: El error debe ser específicamente de tipo "No Encontrado".

### PU-APP-03: Asociación Exitosa de Miembro a Tablero (`AddMember`)
* **Unidad Bajo Prueba:** `App.AddMember(boardID string, userID string, role string)`
* **Precondición:** El tablero `"board-1"` y el usuario `"user-2"` existen en el sistema.
* **Mocks Configurados:**
  * Mock `Store.AddMember(membership)` retorna `nil` (éxito).
  * Mock `AuditService.LogAddMember(...)` registra el evento en el log.
* **Datos de Entrada:**
  * `boardID`: `"board-1"`, `userID`: `"user-2"`, `role`: `"Editor"`.
* **Aserciones:**
  * `assert.NoError(t, err)`.
  * El mock de `AuditService` debe verificar que la función fue llamada exactamente una (1) vez.

### PU-APP-04: Excepción de Formato en Importador de Trello (`ImportTrello`)
* **Unidad Bajo Prueba:** `App.ImportTrello(reader io.Reader, workspaceID string)`
* **Precondición:** N/A.
* **Datos de Entrada:** `[]byte("{ invalid json data ... }")` provisto como flujo de entrada.
* **Secuencia Lógica:**
  1. Pasar el JSON corrupto a través del lector de entrada (`io.Reader`).
  2. Llamar a `ImportTrello`.
* **Aserciones:**
  * `assert.Error(t, err)`: Debe fallar en la etapa de parsing de JSON.
  * Las llamadas a `Store.SaveBlock` nunca deben ocurrir (cero interacciones).

### PU-APP-05: Validación de Estructura de Exportación (`ExportBoardArchive`)
* **Unidad Bajo Prueba:** `App.ExportBoardArchive(boardID string, writer io.Writer)`
* **Precondición:** El tablero `"board-1"` contiene 2 tarjetas.
* **Mocks Configurados:**
  * Mock `Store.GetBoard("board-1")` retorna el objeto tablero.
  * Mock `Store.GetBlocksForBoard("board-1")` retorna un array con 2 bloques.
* **Datos de Entrada:**
  * `boardID`: `"board-1"`.
  * `writer`: Instancia de `bytes.Buffer` para capturar el flujo de salida.
* **Aserciones:**
  * `assert.NoError(t, err)`.
  * Comprobar que los primeros bytes escritos en el buffer correspondan a la cabecera mágica de un archivo comprimido ZIP (`PK\003\004`).

---

## 3. Especificación de Pruebas Unitarias del Frontend (React/Jest)

A continuación se detallan los casos de prueba de interacción diseñados para los componentes del frontend (`webapp/src/components`).

### PU-UI-01: Envío de Comentario en Componente `<CardDetail>`
* **Componente Bajo Prueba:** `<CardDetail card={mockCard} />`
* **Precondición:** El componente se monta correctamente dentro de un proveedor mock de Redux.
* **Mocks Configurados:**
  * Mock de la función despachadora de Redux (`useAppDispatch`).
  * API local mockeada para interceptar `postComment`.
* **Datos de Entrada / Interacción:**
  * Simular tipeo de texto `"Listo para revisión"` en el cuadro `<textarea placeholder="Write a comment..."/>`.
  * Simular clic en el botón `<button>Send</button>`.
* **Secuencia Lógica:**
  1. Renderizar el componente con una tarjeta de ejemplo.
  2. Encontrar el input por su placeholder.
  3. Modificar su valor.
  4. Encontrar y hacer clic en el botón de enviar.
* **Aserciones:**
  * El mock de la llamada API `postComment` debe ser invocado con la cadena `"Listo para revisión"`.
  * El valor del `<textarea>` en el DOM debe retornar a una cadena vacía `""` tras el envío.

### PU-UI-02: Cambio de Vista en Componente `<BoardViewSelector>`
* **Componente Bajo Prueba:** `<BoardViewSelector views={mockViews} activeView={mockViews[0]} />`
* **Precondición:** Hay dos vistas en el mock: 0 (Kanban) y 1 (Table).
* **Mocks Configurados:** Mock de la acción de cambio de vista del Store Redux.
* **Datos de Entrada / Interacción:**
  * Clic en el elemento de pestaña de la interfaz con el rol de botón y nombre `"Table"`.
* **Aserciones:**
  * Verificar que se dispare el evento callback de selección `onChangeView` pasando el ID de la vista de Tabla.

### PU-UI-03: Carga de Tableros en `<Sidebar>`
* **Componente Bajo Prueba:** `<Sidebar />`
* **Precondición:** El Store Mock de Redux está inicializado con un estado que contiene dos tableros activos: `[{id: "b1", title: "Sprint 1"}, {id: "b2", title: "Planificación"}]`.
* **Datos de Entrada:** N/A.
* **Secuencia Lógica:**
  1. Renderizar el Sidebar encapsulado en un `BrowserRouter` de pruebas.
* **Aserciones:**
  * `expect(screen.getByText("Sprint 1")).toBeInTheDocument()`: Debe estar presente en el DOM.
  * `expect(screen.getByText("Planificación")).toBeInTheDocument()`: Debe estar presente en el DOM.

### PU-UI-04: Seteo de Tema Oscuro en `<SettingsDialog>`
* **Componente Bajo Prueba:** `<SettingsDialog />`
* **Precondición:** El diálogo de opciones de configuración global está abierto en pantalla.
* **Datos de Entrada / Interacción:**
  * Hacer clic sobre el menú desplegable "Theme".
  * Hacer clic sobre la opción de texto "Dark".
* **Aserciones:**
  * Validar que se dispare la acción de Redux `setTheme` con el payload `"dark"`.
  * Comprobar que la clase CSS del contenedor raíz o elemento body cambie a `.theme-dark`.

### PU-UI-05: Modificación de Fecha Límite en `<CardPropertyDate>`
* **Componente Bajo Prueba:** `<CardPropertyDate value={null} onChange={mockOnChange} />`
* **Precondición:** El selector de fecha se visualiza inicialmente como "Empty".
* **Datos de Entrada / Interacción:**
  * Clic en la caja de la propiedad para desplegar el calendario interactivo.
  * Simulación de clic sobre el elemento DOM del día `"15"`.
* **Aserciones:**
  * El mock de la función callback `mockOnChange` debe recibir un objeto de tipo Date que represente el día 15 del mes actual.
