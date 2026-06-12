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

## 1. Matriz de Trazabilidad Consolidada

| ID Requisito (HU) | Nombre del Requisito | ID Caso de Prueba (CP) | Nombre del Caso de Prueba | Tipo de Prueba | Estado de Ejecución |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **HU-01** | Creación de Tableros | **CP-01-01** | Creación exitosa de un tablero en blanco | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-01-02** | Creación de tablero a partir de plantilla "Project Tasks" | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-01-03** | Creación de tablero a partir de plantilla "Meeting Agenda" | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-02** | Edición de Metadatos del Tablero | **CP-02-01** | Modificación del título del tablero | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-02-02** | Modificación de la descripción del tablero | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-02-03** | Selección de un emoji como icono de tablero | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-03** | Archivo y Eliminación de Tableros | **CP-03-01** | Eliminación permanente de tablero con confirmación | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-03-02** | Archivar un tablero activo | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-03-03** | Restaurar un tablero archivado | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-04** | Creación de Tarjetas | **CP-04-01** | Creación de tarjeta en una columna desde vista Kanban | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-04-02** | Creación de tarjeta (fila) en vista de Tabla | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-05** | Edición de Título y Descripción | **CP-05-01** | Modificación del título de una tarjeta | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-05-02** | Redacción de descripción usando formato Markdown | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-06** | Comentarios en Tarjetas | **CP-06-01** | Publicar comentario válido en una tarjeta | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-06-02** | Validación de envío de comentario vacío | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-07** | Gestión de Archivos Adjuntos | **CP-07-01** | Subir archivo adjunto válido (Imagen/PDF) | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-07-02** | Descarga de un archivo adjunto desde la tarjeta | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-07-03** | Eliminación de un archivo adjunto | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-08** | Movimiento de Tarjetas (Drag & Drop) | **CP-08-01** | Arrastrar tarjeta entre columnas en Kanban (cambio estado) | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-08-02** | Reordenar tarjetas verticalmente en la misma columna | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-09** | Gestión de Múltiples Vistas | **CP-09-01** | Creación de una nueva vista tipo Calendario | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-09-02** | Alternar entre vistas (Kanban, Tabla, Calendario) | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-10** | Filtrado Dinámico de Tarjetas | **CP-10-01** | Aplicar un filtro por propiedad única (ej. Priority) | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-10-02** | Aplicar filtros múltiples combinados con lógica "AND" | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-11** | Ordenamiento de Tarjetas (Sorting) | **CP-11-01** | Ordenar tarjetas por fecha de entrega de forma ascendente | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-11-02** | Configurar ordenamiento múltiple (Prioridad + Fecha) | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-12** | Agrupación y Visibilidad de Columnas | **CP-12-01** | Cambiar agrupación (Group by) de estado a prioridad | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-12-02** | Ocultar y mostrar columnas en la vista Kanban | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-13** | Propiedades Personalizadas | **CP-13-01** | Crear nueva propiedad de tablero (Multi-select) | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-13-02** | Cambiar tipo de propiedad existente (ej. Text a URL) | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-14** | Valores de Propiedades | **CP-14-01** | Asignación de fecha usando el selector de calendario | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-14-02** | Crear y asignar nueva opción con color en propiedad Select | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-15** | Autenticación de Usuarios | **CP-15-01** | Registro de usuario nuevo con datos válidos | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-15-02** | Intento de registro con contraseña de longitud inválida | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-15-03** | Inicio de sesión exitoso con credenciales correctas | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-15-04** | Cierre de sesión exitoso | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-16** | Invitación y Roles | **CP-16-01** | Generación de enlace de invitación al tablero | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-16-02** | Unión de un nuevo miembro vía enlace y validación de rol | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-16-03** | Cambio de rol de un colaborador (Viewer a Editor) | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-17** | Perfil e Idioma | **CP-17-01** | Cambio de tema visual de la interfaz a modo oscuro | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-17-02** | Modificación del idioma del usuario a español | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-18** | Exportación de Tableros | **CP-18-01** | Exportar tablero completo a archivo `.boardarchive` | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-18-02** | Exportar tarjetas de tablero a formato CSV | Funcional (Caja Negra) | Pendiente (Manual) |
| **HU-19** | Importación de Tableros | **CP-19-01** | Importar tablero desde archivo `.boardarchive` | Funcional (Caja Negra) | Pendiente (Manual) |
| | | **CP-19-02** | Importar datos de un tablero exportado desde Trello | Funcional (Caja Negra) | Pendiente (Manual) |

---

## 2. Detalle de Casos de Prueba (Objetivo y Expectativa)

Para cada caso de prueba de la matriz, se establece el objetivo de la prueba y el resultado esperado:

### Módulo: Gestión de Tableros (HU-01 a HU-03)
* **CP-01-01 (Crear Tablero Vacío):** 
  * *Objetivo:* Validar que un usuario pueda inicializar un tablero sin información previa.
  * *Resultado Esperado:* Se añade un nuevo tablero con título "Untitled" en la barra lateral izquierda y la sección central se muestra en blanco.
* **CP-01-02 (Crear Tablero desde Plantilla):**
  * *Objetivo:* Verificar que al seleccionar la plantilla "Project Tasks", el tablero se genere con columnas como *To Do*, *In Progress*, *Done* y tarjetas preestablecidas.
  * *Resultado Esperado:* Tablero creado exitosamente con la estructura y las 3 a 5 tarjetas de demostración correspondientes a la plantilla.
* **CP-02-01 (Modificar Título):**
  * *Objetivo:* Probar el cambio dinámico del título del tablero.
  * *Resultado Esperado:* Al cambiar el nombre de "Untitled" a "Proyecto Software Hito 2", el encabezado y el elemento de la barra lateral se actualizan de inmediato.
* **CP-03-01 (Eliminar Tablero):**
  * *Objetivo:* Validar el borrado total de un tablero con previo mensaje de alerta.
  * *Resultado Esperado:* Se visualiza un modal de confirmación. Al confirmar, el tablero desaparece de la barra lateral y no es accesible por URL.

### Módulo: Gestión de Tarjetas (HU-04 a HU-08)
* **CP-04-01 (Crear Tarjeta en Kanban):**
  * *Objetivo:* Validar la adición de una tarjeta en una columna específica de la vista Kanban.
  * *Resultado Esperado:* La tarjeta aparece en la parte inferior de la columna seleccionada con el título por defecto "Untitled".
* **CP-05-02 (Descripción con Markdown):**
  * *Objetivo:* Verificar que el campo descripción procese y muestre la sintaxis Markdown.
  * *Resultado Esperado:* El texto descriptivo se renderiza en negritas, listas y bloques de código según lo digitado.
* **CP-06-01 (Añadir Comentario):**
  * *Objetivo:* Comprobar que los comentarios se añaden cronológicamente a la sección de discusión de la tarjeta.
  * *Resultado Esperado:* Comentario visible indicando el usuario creador y la marca temporal "hace unos segundos".
* **CP-07-01 (Subir Adjunto):**
  * *Objetivo:* Probar la carga de un archivo adjunto PDF de 2MB.
  * *Resultado Esperado:* Carga exitosa. Se muestra el nombre del archivo adjunto y el enlace para su descarga dentro del modal de la tarjeta.
* **CP-08-01 (Drag & Drop de Tarjetas):**
  * *Objetivo:* Verificar que al arrastrar una tarjeta de la columna "To Do" a "Done", se modifique el estado de la tarea.
  * *Resultado Esperado:* La tarjeta permanece en la columna "Done" y al abrir la tarjeta, el campo de propiedad "Status" se ha actualizado a "Done".

### Módulo: Vistas de Tablero (HU-09 a HU-12)
* **CP-09-01 (Crear Vista de Calendario):**
  * *Objetivo:* Comprobar la generación de una vista mensual tipo calendario.
  * *Resultado Esperado:* Se crea una pestaña nueva y las tarjetas se muestran posicionadas en las fechas correspondientes.
* **CP-10-01 (Filtrar Tarjetas):**
  * *Objetivo:* Aplicar un filtro para aislar tareas con prioridad alta.
  * *Resultado Esperado:* La interfaz oculta todas las tarjetas cuya propiedad "Priority" sea diferente a "High".
* **CP-11-01 (Ordenar Tarjetas):**
  * *Objetivo:* Ordenar de manera ascendente por la fecha de vencimiento.
  * *Resultado Esperado:* Las tareas se listan de la fecha más antigua/cercana a la más lejana.

### Módulo: Atributos y Propiedades (HU-13 a HU-14)
* **CP-13-01 (Crear Propiedad Multi-select):**
  * *Objetivo:* Añadir un nuevo atributo que admita múltiples selecciones para categorizar tarjetas.
  * *Resultado Esperado:* Se crea la propiedad; al abrir cualquier tarjeta del tablero se muestra el nuevo campo listo para recibir valores.
* **CP-14-02 (Crear Opción Colorida):**
  * *Objetivo:* Añadir una nueva etiqueta de selección con un color personalizado.
  * *Resultado Esperado:* Se guarda la nueva etiqueta (ej. "Frontend") con el color seleccionado y se puede asignar a las tarjetas.

### Módulo: Seguridad e Invitaciones (HU-15 a HU-17)
* **CP-15-01 (Registro de Usuario):**
  * *Objetivo:* Crear un nuevo perfil en el servidor autónomo de Focalboard.
  * *Resultado Esperado:* Registro exitoso y redirección al área de trabajo principal.
* **CP-15-02 (Contraseña Corta):**
  * *Objetivo:* Validar la restricción de seguridad de longitud mínima de clave.
  * *Resultado Esperado:* Mensaje de error indicando que la contraseña no cumple con la longitud mínima de caracteres.
* **CP-16-01 (Generar Enlace de Invitación):**
  * *Objetivo:* Crear un enlace para que otros miembros se sumen al tablero.
  * *Resultado Esperado:* Enlace copiado al portapapeles con un token único de invitación generado por el backend.

### Módulo: Integraciones y Exportación (HU-18 a HU-19)
* **CP-18-01 (Exportar a Boardarchive):**
  * *Objetivo:* Validar la exportación nativa de la base de datos del tablero.
  * *Resultado Esperado:* Descarga de un archivo `.boardarchive` comprimido conteniendo el JSON del tablero y las imágenes adjuntas.
* **CP-19-01 (Importar Boardarchive):**
  * *Objetivo:* Validar la restauración de un tablero desde un archivo `.boardarchive`.
  * *Resultado Esperado:* Reconstrucción completa del tablero en el espacio de trabajo con la misma cantidad de tarjetas, comentarios y adjuntos del respaldo.

