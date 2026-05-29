# Diseño técnico de pruebas unitarias

## 1. Descripción general

Este documento describe el diseño técnico definido para la implementación del proceso de pruebas unitarias sobre el sistema **Focalboard**.

El objetivo es establecer una estructura detallada de validación considerando la arquitectura real del proyecto, sus módulos principales y las tecnologías utilizadas en cada capa del sistema.

Focalboard presenta una arquitectura cliente-servidor compuesta principalmente por:

- Backend desarrollado en Go.
- Frontend desarrollado con React y TypeScript.
- Comunicación mediante API REST.
- Gestión de datos mediante servicios internos.

El diseño de pruebas considera la validación independiente de componentes, utilizando aislamiento de dependencias, automatización y organización modular.

---

# 2. Arquitectura general de pruebas

## 2.1 Backend - Go

La estrategia del backend estará basada en:

- Go Testing Package como framework principal.
- Testify para manejo de aserciones.
- Gomock para simulación de interfaces.
- Table-driven tests para evaluar múltiples escenarios utilizando estructuras reutilizables.

La organización seguirá la separación de responsabilidades existente en el proyecto:

```text
server/

├── model/
│   └── Validación de entidades principales
│
├── app/
│   └── Lógica de negocio
│
├── api/
│   └── Comunicación REST
│
├── services/
│   └── Servicios internos
│
└── utils/
    └── Funciones auxiliares
```

---

## 2.2 Frontend - React / TypeScript

La estrategia frontend considera:

- Jest como framework principal.
- React Testing Library para componentes.
- jsdom para simulación del navegador.
- Factory patterns para generación de datos controlados.

Organización considerada:

```text
webapp/src/

├── components/
│
├── pages/
│
├── store/
│
└── utils/
```

---

# 3. Diseño técnico Backend

## 3.1 Capa de modelos

La capa de modelos representa las entidades principales utilizadas dentro del sistema.

El objetivo es validar:

- Manipulación correcta de estructuras.
- Transformaciones internas.
- Relaciones entre objetos.
- Reglas asociadas a entidades.

---

## Block

Archivo asociado:

```text
server/model/block_test.go
```

Validaciones consideradas:

### TestGenerateBlockIDs

Objetivo:

Validar la generación y actualización correcta de identificadores asociados a bloques.

Aspectos considerados:

- Creación de identificadores únicos.
- Actualización de referencias internas.
- Relación entre BoardID y ParentID.
- Manejo de estructuras anidadas.
- Conservación de relaciones entre bloques.

---

### TestStampModificationMetadata

Objetivo:

Verificar el correcto manejo de información relacionada con modificaciones del bloque.

Considera:

- Actualización de usuario modificador.
- Registro temporal de modificación.
- Conservación de información existente.

---

## Card

Archivo asociado:

```text
server/model/card_test.go
```

Validaciones consideradas:

### TestCardCreation

Orientado a comprobar la creación correcta de tarjetas dentro del sistema.

### TestCardProperties

Evalúa la manipulación de propiedades dinámicas asociadas a tarjetas.

### TestCardValidation

Considera reglas internas relacionadas con la consistencia de tarjetas.

---

## Properties

Validaciones consideradas:

### TestPropertyTypeValidation

Comprueba el manejo adecuado de los diferentes tipos de propiedades.

### TestPropertyOptionOperations

Evalúa operaciones relacionadas con opciones configurables.

---

# 4. Capa de aplicación Backend

La capa de aplicación contiene la lógica principal de negocio.

---

## Gestión de tableros

Archivo:

```text
server/app/boards_test.go
```

Diseño considerado:

### TestCreateBoard

Validación del proceso de creación de tableros.

Aspectos:

- Inicialización correcta.
- Configuración inicial.
- Asociación de información requerida.

---

### TestUpdateBoard

Validación del proceso de actualización de información.

---

### TestDeleteBoard

Validación de eliminación y manejo asociado de recursos relacionados.

---

## Gestión de bloques

Archivo:

```text
server/app/blocks_test.go
```

Diseño considerado:

### TestGetBlocks

Obtención y procesamiento de bloques asociados.

### TestInsertBlocks

Creación de nuevos bloques dentro del sistema.

### TestPatchBlocks

Actualización parcial de información.

### TestDeleteBlocks

Gestión del proceso de eliminación.

---

## Gestión de archivos

Archivo:

```text
server/app/files_test.go
```

Incluye:

- TestUploadFile.
- TestGetFile.
- TestCopyCardFiles.
- TestDeleteFile.

Objetivo:

Validar operaciones relacionadas con recursos adjuntos dentro de tarjetas.

---

## Autenticación

Archivo:

```text
server/app/auth_test.go
```

Incluye:

- TestAuthenticateUser.
- TestTokenGeneration.
- TestSessionManagement.
- TestPermissionChecks.

Objetivo:

Comprobar los procesos relacionados con acceso y autorización dentro del sistema.

---

# 5. Diseño técnico Frontend

## Componentes principales

La validación frontend se centra en verificar componentes React de manera aislada.

---

## Vista Kanban

Componente:

```text
webapp/src/components/kanban/
```

Aspectos considerados:

- Renderizado de columnas.
- Representación de tarjetas.
- Agrupamiento de información.
- Actualización visual ante cambios.

Componentes asociados:

- Kanban.
- KanbanCard.
- KanbanColumn.

---

## Vista Tabla

Considera:

- Table.
- TableRow.
- TableHeader.
- TableCalculations.

Objetivo:

Validar representación estructurada de información.

---

## Detalle de tarjeta

Componentes:

- CardDetail.
- CardDetailContents.
- CardDetailProperties.
- CommentsList.

Objetivo:

Verificar la correcta organización visual y funcional de una tarjeta.

---

## Sidebar y navegación

Componentes:

- Sidebar.
- SidebarBoardItem.
- SidebarCategory.

Orientado a comprobar navegación y representación de elementos del sistema.

---

# 6. Pruebas de integración consideradas

Además de las pruebas unitarias, el diseño contempla una futura validación de interacción entre componentes.

Áreas consideradas:

## Integración de bloques

Incluye:

- Recuperación mediante API.
- Creación.
- Actualización.
- Eliminación.

## Integración de tableros

Considera:

- Operaciones completas sobre tableros.
- Validación de permisos asociados.

## Integración de tarjetas

Considera:

- Flujo completo de operaciones.
- Movimiento entre contextos.

Estas pruebas permitirán verificar la colaboración entre diferentes capas del sistema.

---

# 7. Estrategia de datos de prueba

## Backend

Se considera:

- Factories para generación de entidades.
- Configuraciones reutilizables.
- Simulación de almacenamiento.
- Datos controlados.

## Frontend

Se considera:

- Mock State Store.
- Mock DOM.
- Test factories.
- Snapshots para componentes visuales.

---

# 8. Objetivos de cobertura

La cobertura será utilizada como una métrica de referencia para evaluar el alcance del proceso de pruebas.

Objetivos considerados:

| Área | Cobertura objetivo |
|---|---|
| Modelos Backend | 90%+ |
| Lógica de negocio Backend | 85%+ |
| Servicios Backend | 85%+ |
| Componentes Frontend | 80%+ |
| Utilidades Frontend | 90%+ |
| Estado de aplicación | 85%+ |

La cobertura será analizada junto con la calidad y relevancia de las pruebas implementadas.

---

# 9. Métricas y seguimiento

Durante la evolución del proceso se considerarán métricas como:

- Porcentaje de cobertura alcanzada.
- Cantidad de módulos cubiertos.
- Tiempo de ejecución de pruebas.
- Fallos detectados durante integración continua.
- Evolución de estabilidad del proyecto.

Estas métricas permitirán evaluar la efectividad del proceso de aseguramiento de calidad.

---

# 10. Mantenimiento del proceso de pruebas

El mantenimiento considera:

- Actualización ante cambios funcionales.
- Eliminación de pruebas redundantes.
- Reutilización de componentes auxiliares.
- Actualización de datos de prueba.
- Documentación continua.

---

# 11. Conclusión

El diseño técnico de pruebas unitarias establece una estructura detallada adaptada a la arquitectura real de Focalboard.

La separación entre backend y frontend permite organizar la validación por responsabilidades, facilitando la mantenibilidad del sistema y promoviendo un proceso de calidad escalable.