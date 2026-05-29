# Arquitectura técnica del plan de pruebas unitarias

## 1. Descripción general

El presente documento describe la arquitectura técnica definida para el proceso de pruebas unitarias aplicado al sistema **Focalboard**.

Mientras el plan de pruebas unitarias establece la organización general del proceso, esta sección profundiza en la estructura interna del producto, identificando capas, componentes, herramientas y mecanismos técnicos necesarios para realizar una validación adecuada del software.

Focalboard presenta una arquitectura cliente-servidor compuesta principalmente por:

- Backend desarrollado en **Go**.
- Frontend desarrollado mediante **React y TypeScript**.
- Comunicación mediante servicios y API REST.
- Administración de información mediante modelos internos y persistencia de datos.

El diseño técnico busca mantener pruebas:

- Independientes.
- Automatizadas.
- Reutilizables.
- Mantenibles durante la evolución del proyecto.

---

## 2. Arquitectura general considerada

El proceso de pruebas se organiza respetando la separación de responsabilidades existente dentro del proyecto.

La estructura general considerada es:

```text
Focalboard

├── Backend (Go)
│
│   ├── Model
│   │     └── Entidades principales
│   │
│   ├── App
│   │     └── Lógica de negocio
│   │
│   ├── API
│   │     └── Comunicación cliente-servidor
│   │
│   ├── Services
│   │     └── Servicios internos
│   │
│   └── Utils
│         └── Funciones auxiliares
│

└── Frontend (React + TypeScript)

    ├── Components
    │       └── Elementos visuales

    ├── Store
    │       └── Estado global

    ├── Views
    │       └── Pantallas principales

    └── Utils
            └── Funciones auxiliares
```

Esta separación permite definir pruebas enfocadas en unidades específicas sin depender del funcionamiento completo del sistema.

---

## 3. Arquitectura técnica Backend

El backend concentra la lógica principal del sistema, por lo que representa una de las áreas más importantes dentro del proceso de pruebas.

Tecnologías utilizadas:

- Go Testing Package.
- Testify.
- Gomock.

---

## 3.1 Capa de modelos

La capa de modelos contiene las estructuras fundamentales utilizadas por Focalboard.

Su validación está orientada a:

- Correcta creación de entidades.
- Manipulación de propiedades.
- Relaciones internas.
- Transformación de información.
- Consistencia de datos.

---

### Block

Ubicación considerada:

```text
server/model/block_test.go
```

Los bloques representan una de las entidades principales de Focalboard, utilizadas para construir tableros, tarjetas y elementos internos.

#### TestGenerateBlockIDs

Propósito técnico:

Validar la generación y actualización correcta de identificadores internos utilizados por los bloques.

Aspectos evaluados:

- Generación de IDs únicos.
- Actualización de referencias internas.
- Relación entre elementos padre e hijo.
- Mantenimiento de estructuras relacionadas.

---

#### TestStampModificationMetadata

Propósito técnico:

Comprobar la actualización correcta de información asociada a modificaciones realizadas sobre un bloque.

Aspectos considerados:

- Usuario responsable del cambio.
- Fecha de modificación.
- Actualización de metadatos internos.

---

### Card

Ubicación considerada:

```text
server/model/card_test.go
```

Las tarjetas representan unidades principales de información dentro de los tableros.

#### TestCardCreation

Valida la creación estructural de tarjetas dentro del sistema.

Considera:

- Inicialización de datos.
- Valores predeterminados.
- Relaciones internas.

---

#### TestCardProperties

Evalúa la administración de propiedades dinámicas asociadas a tarjetas.

Considera:

- Campos personalizados.
- Actualización de valores.
- Transformación de información.

---

#### TestCardValidation

Verifica reglas relacionadas con la consistencia de información almacenada.

---

## 3.2 Capa de aplicación

La capa de aplicación contiene la lógica principal que coordina las operaciones del usuario.

Ubicación:

```text
server/app/
```

---

### Gestión de tableros

Archivo:

```text
boards_test.go
```

#### TestCreateBoard

Objetivo:

Validar el proceso interno relacionado con la creación de tableros.

Aspectos técnicos:

- Inicialización del tablero.
- Configuración inicial.
- Asociación con usuarios.
- Creación de estructuras requeridas.

---

#### TestUpdateBoard

Evalúa operaciones relacionadas con modificaciones realizadas sobre tableros existentes.

---

#### TestDeleteBoard

Evalúa el comportamiento asociado a la eliminación de tableros y elementos relacionados.

---

### Gestión de bloques

Archivo:

```text
blocks_test.go
```

#### TestGetBlocks

Evalúa la recuperación de información relacionada con bloques.

#### TestInsertBlocks

Comprueba la inserción y registro de nuevos bloques.

#### TestPatchBlocks

Valida modificaciones parciales aplicadas sobre estructuras existentes.

#### TestDeleteBlocks

Evalúa operaciones de eliminación y actualización de dependencias.

---

### Gestión de archivos

Archivo:

```text
files_test.go
```

Pruebas consideradas:

- TestUploadFile.
- TestGetFile.
- TestCopyCardFiles.
- TestDeleteFile.

Objetivo técnico:

Validar operaciones asociadas al manejo de archivos utilizados dentro de tarjetas y tableros.

---

### Autenticación y permisos

Archivo:

```text
auth_test.go
```

Pruebas consideradas:

- TestAuthenticateUser.
- TestTokenGeneration.
- TestSessionManagement.
- TestPermissionChecks.

Aspectos evaluados:

- Validación de identidad.
- Administración de sesiones.
- Control de permisos.
- Restricción de operaciones.

---

# 4. Arquitectura técnica Frontend

El frontend representa la capa de interacción directa con el usuario.

Tecnologías consideradas:

- Jest.
- React Testing Library.
- jsdom.

---

## 4.1 Componentes React

La validación se orienta a comprobar el comportamiento independiente de componentes.

---

### Vista Kanban

Componentes:

- Kanban.
- KanbanCard.
- KanbanColumn.

Aspectos considerados:

- Renderizado correcto.
- Organización de columnas.
- Representación de tarjetas.
- Cambios visuales ante actualización de datos.

---

### Vista Tabla

Componentes:

- Table.
- TableRow.
- TableHeader.
- TableCalculations.

Aspectos considerados:

- Presentación estructurada.
- Ordenamiento.
- Representación de información.

---

### Detalle de tarjeta

Componentes:

- CardDetail.
- CardDetailContents.
- CardDetailProperties.
- CommentsList.

Objetivo:

Verificar la correcta visualización y manipulación de información perteneciente a una tarjeta.

---

## 4.2 Gestión del estado

El manejo del estado permite sincronizar la información utilizada por los componentes.

Aspectos considerados:

- Actualización del estado.
- Transformación de datos.
- Comunicación entre componentes.
- Separación entre lógica y presentación.

---

# 5. Pruebas de integración consideradas

Además de las pruebas unitarias, se considera una futura validación de integración entre componentes principales.

Áreas consideradas:

## Integración Backend

- Comunicación API - Servicios.
- Servicios - Modelos.
- Gestión de persistencia.

## Integración Frontend

- Componentes y estado.
- Eventos de usuario.
- Actualización de vistas.

Estas pruebas permiten validar la colaboración entre diferentes unidades del sistema.

---

# 6. Estrategia de datos de prueba

## Backend

Se considera utilizar:

- Test factories.
- Datos simulados.
- Mock de dependencias.
- Configuraciones reutilizables.

## Frontend

Se considera utilizar:

- Mock Store.
- Mock DOM.
- Datos representativos.
- Simulación de interacción del usuario.

---

# 7. Objetivos de cobertura

La cobertura será utilizada como referencia para analizar el alcance del proceso de pruebas.

| Área | Cobertura objetivo |
|---|---|
| Modelos Backend | 90%+ |
| Lógica Backend | 85%+ |
| Servicios Backend | 85%+ |
| Componentes React | 80%+ |
| Utilidades Frontend | 90%+ |
| Estado de aplicación | 85%+ |

La cobertura será interpretada junto con la calidad de las pruebas implementadas.

---

# 8. Métricas técnicas consideradas

Para evaluar la evolución del proceso se consideran métricas como:

- Porcentaje de cobertura alcanzada.
- Cantidad de módulos validados.
- Tiempo de ejecución.
- Fallos detectados.
- Estabilidad después de cambios.
- Mantenimiento requerido.

---

# 9. Mantenimiento del proceso

Las pruebas deberán evolucionar junto con el sistema.

Actividades consideradas:

- Actualización ante cambios funcionales.
- Eliminación de pruebas obsoletas.
- Refactorización de pruebas existentes.
- Reutilización de componentes auxiliares.
- Documentación continua.

---

# 10. Conclusión

La arquitectura técnica definida permite adaptar el proceso de pruebas unitarias a la estructura real de Focalboard.

La división entre backend y frontend facilita organizar las pruebas según responsabilidades, utilizando herramientas especializadas para cada tecnología.

Este enfoque permite construir un proceso de aseguramiento de calidad escalable, mantenible y alineado con la evolución del producto.

## 1. Descripción general

El presente documento describe la arquitectura técnica definida para el proceso de pruebas unitarias aplicado al sistema **Focalboard**.

Mientras el plan de pruebas unitarias establece la organización general del proceso, esta sección profundiza en la estructura interna del producto, identificando capas, componentes, herramientas y mecanismos técnicos necesarios para realizar una validación adecuada del software.

Focalboard presenta una arquitectura cliente-servidor compuesta principalmente por:

- Backend desarrollado en **Go**.
- Frontend desarrollado mediante **React y TypeScript**.
- Comunicación mediante servicios y API REST.
- Administración de información mediante modelos internos y persistencia de datos.

El diseño técnico busca mantener pruebas:

- Independientes.
- Automatizadas.
- Reutilizables.
- Mantenibles durante la evolución del proyecto.

---

## 2. Arquitectura general considerada

El proceso de pruebas se organiza respetando la separación de responsabilidades existente dentro del proyecto.

La estructura general considerada es:

```text
Focalboard

├── Backend (Go)
│
│   ├── Model
│   │     └── Entidades principales
│   │
│   ├── App
│   │     └── Lógica de negocio
│   │
│   ├── API
│   │     └── Comunicación cliente-servidor
│   │
│   ├── Services
│   │     └── Servicios internos
│   │
│   └── Utils
│         └── Funciones auxiliares
│

└── Frontend (React + TypeScript)

    ├── Components
    │       └── Elementos visuales

    ├── Store
    │       └── Estado global

    ├── Views
    │       └── Pantallas principales

    └── Utils
            └── Funciones auxiliares
```

Esta separación permite definir pruebas enfocadas en unidades específicas sin depender del funcionamiento completo del sistema.

---

## 3. Arquitectura técnica Backend

El backend concentra la lógica principal del sistema, por lo que representa una de las áreas más importantes dentro del proceso de pruebas.

Tecnologías utilizadas:

- Go Testing Package.
- Testify.
- Gomock.

---

## 3.1 Capa de modelos

La capa de modelos contiene las estructuras fundamentales utilizadas por Focalboard.

Su validación está orientada a:

- Correcta creación de entidades.
- Manipulación de propiedades.
- Relaciones internas.
- Transformación de información.
- Consistencia de datos.

---

### Block

Ubicación considerada:

```text
server/model/block_test.go
```

Los bloques representan una de las entidades principales de Focalboard, utilizadas para construir tableros, tarjetas y elementos internos.

#### TestGenerateBlockIDs

Propósito técnico:

Validar la generación y actualización correcta de identificadores internos utilizados por los bloques.

Aspectos evaluados:

- Generación de IDs únicos.
- Actualización de referencias internas.
- Relación entre elementos padre e hijo.
- Mantenimiento de estructuras relacionadas.

---

#### TestStampModificationMetadata

Propósito técnico:

Comprobar la actualización correcta de información asociada a modificaciones realizadas sobre un bloque.

Aspectos considerados:

- Usuario responsable del cambio.
- Fecha de modificación.
- Actualización de metadatos internos.

---

### Card

Ubicación considerada:

```text
server/model/card_test.go
```

Las tarjetas representan unidades principales de información dentro de los tableros.

#### TestCardCreation

Valida la creación estructural de tarjetas dentro del sistema.

Considera:

- Inicialización de datos.
- Valores predeterminados.
- Relaciones internas.

---

#### TestCardProperties

Evalúa la administración de propiedades dinámicas asociadas a tarjetas.

Considera:

- Campos personalizados.
- Actualización de valores.
- Transformación de información.

---

#### TestCardValidation

Verifica reglas relacionadas con la consistencia de información almacenada.

---

## 3.2 Capa de aplicación

La capa de aplicación contiene la lógica principal que coordina las operaciones del usuario.

Ubicación:

```text
server/app/
```

---

### Gestión de tableros

Archivo:

```text
boards_test.go
```

#### TestCreateBoard

Objetivo:

Validar el proceso interno relacionado con la creación de tableros.

Aspectos técnicos:

- Inicialización del tablero.
- Configuración inicial.
- Asociación con usuarios.
- Creación de estructuras requeridas.

---

#### TestUpdateBoard

Evalúa operaciones relacionadas con modificaciones realizadas sobre tableros existentes.

---

#### TestDeleteBoard

Evalúa el comportamiento asociado a la eliminación de tableros y elementos relacionados.

---

### Gestión de bloques

Archivo:

```text
blocks_test.go
```

#### TestGetBlocks

Evalúa la recuperación de información relacionada con bloques.

#### TestInsertBlocks

Comprueba la inserción y registro de nuevos bloques.

#### TestPatchBlocks

Valida modificaciones parciales aplicadas sobre estructuras existentes.

#### TestDeleteBlocks

Evalúa operaciones de eliminación y actualización de dependencias.

---

### Gestión de archivos

Archivo:

```text
files_test.go
```

Pruebas consideradas:

- TestUploadFile.
- TestGetFile.
- TestCopyCardFiles.
- TestDeleteFile.

Objetivo técnico:

Validar operaciones asociadas al manejo de archivos utilizados dentro de tarjetas y tableros.

---

### Autenticación y permisos

Archivo:

```text
auth_test.go
```

Pruebas consideradas:

- TestAuthenticateUser.
- TestTokenGeneration.
- TestSessionManagement.
- TestPermissionChecks.

Aspectos evaluados:

- Validación de identidad.
- Administración de sesiones.
- Control de permisos.
- Restricción de operaciones.

---

# 4. Arquitectura técnica Frontend

El frontend representa la capa de interacción directa con el usuario.

Tecnologías consideradas:

- Jest.
- React Testing Library.
- jsdom.

---

## 4.1 Componentes React

La validación se orienta a comprobar el comportamiento independiente de componentes.

---

### Vista Kanban

Componentes:

- Kanban.
- KanbanCard.
- KanbanColumn.

Aspectos considerados:

- Renderizado correcto.
- Organización de columnas.
- Representación de tarjetas.
- Cambios visuales ante actualización de datos.

---

### Vista Tabla

Componentes:

- Table.
- TableRow.
- TableHeader.
- TableCalculations.

Aspectos considerados:

- Presentación estructurada.
- Ordenamiento.
- Representación de información.

---

### Detalle de tarjeta

Componentes:

- CardDetail.
- CardDetailContents.
- CardDetailProperties.
- CommentsList.

Objetivo:

Verificar la correcta visualización y manipulación de información perteneciente a una tarjeta.

---

## 4.2 Gestión del estado

El manejo del estado permite sincronizar la información utilizada por los componentes.

Aspectos considerados:

- Actualización del estado.
- Transformación de datos.
- Comunicación entre componentes.
- Separación entre lógica y presentación.

---

# 5. Pruebas de integración consideradas

Además de las pruebas unitarias, se considera una futura validación de integración entre componentes principales.

Áreas consideradas:

## Integración Backend

- Comunicación API - Servicios.
- Servicios - Modelos.
- Gestión de persistencia.

## Integración Frontend

- Componentes y estado.
- Eventos de usuario.
- Actualización de vistas.

Estas pruebas permiten validar la colaboración entre diferentes unidades del sistema.

---

# 6. Estrategia de datos de prueba

## Backend

Se considera utilizar:

- Test factories.
- Datos simulados.
- Mock de dependencias.
- Configuraciones reutilizables.

## Frontend

Se considera utilizar:

- Mock Store.
- Mock DOM.
- Datos representativos.
- Simulación de interacción del usuario.

---

# 7. Objetivos de cobertura

La cobertura será utilizada como referencia para analizar el alcance del proceso de pruebas.

| Área | Cobertura objetivo |
|---|---|
| Modelos Backend | 90%+ |
| Lógica Backend | 85%+ |
| Servicios Backend | 85%+ |
| Componentes React | 80%+ |
| Utilidades Frontend | 90%+ |
| Estado de aplicación | 85%+ |

La cobertura será interpretada junto con la calidad de las pruebas implementadas.

---

# 8. Métricas técnicas consideradas

Para evaluar la evolución del proceso se consideran métricas como:

- Porcentaje de cobertura alcanzada.
- Cantidad de módulos validados.
- Tiempo de ejecución.
- Fallos detectados.
- Estabilidad después de cambios.
- Mantenimiento requerido.

---

# 9. Mantenimiento del proceso

Las pruebas deberán evolucionar junto con el sistema.

Actividades consideradas:

- Actualización ante cambios funcionales.
- Eliminación de pruebas obsoletas.
- Refactorización de pruebas existentes.
- Reutilización de componentes auxiliares.
- Documentación continua.

---

# 10. Conclusión

La arquitectura técnica definida permite adaptar el proceso de pruebas unitarias a la estructura real de Focalboard.

La división entre backend y frontend facilita organizar las pruebas según responsabilidades, utilizando herramientas especializadas para cada tecnología.

Este enfoque permite construir un proceso de aseguramiento de calidad escalable, mantenible y alineado con la evolución del producto.