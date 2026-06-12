# Plan de Pruebas de Integración — Focalboard

**Proyecto:** Focalboard (Open Source Project Management Tool)  
**Equipo:** LEPISMAS  
**Asignatura:** Pruebas de Software  
**Docente:** Ing. Robert Edison Arisaca Mamani  
**Fecha:** 12/06/2026  

| Versión | Autor(es)        | Descripción                                             | Fecha      |
|---------|------------------|---------------------------------------------------------|------------|
| 1.0     | Equipo LEPISMAS  | Versión inicial del plan de pruebas de integración      | 12/06/2026 |

---

## Tabla de Contenidos

1. [Introducción](#1-introducción)  
   1.1. [Propósito](#11-propósito)  
   1.2. [Alcance](#12-alcance)  
   1.3. [Referencias](#13-referencias)  
   1.4. [Definiciones y Acrónimos](#14-definiciones-y-acrónimos)  
2. [Arquitectura del Sistema y Puntos de Integración](#2-arquitectura-del-sistema-y-puntos-de-integración)  
   2.1. [Diagrama de Componentes](#21-diagrama-de-componentes)  
   2.2. [Interfaces Identificadas](#22-interfaces-identificadas)  
3. [Estrategia de Pruebas de Integración](#3-estrategia-de-pruebas-de-integración)  
   3.1. [Enfoque General](#31-enfoque-general)  
   3.2. [Técnica de Integración](#32-técnica-de-integración)  
   3.3. [Criterios de Entrada y Salida](#33-criterios-de-entrada-y-salida)  
4. [Entorno de Pruebas](#4-entorno-de-pruebas)  
   4.1. [Configuración](#41-configuración)  
   4.2. [Herramientas](#42-herramientas)  
   4.3. [Datos de Prueba](#43-datos-de-prueba)  
5. [Casos de Prueba de Integración](#5-casos-de-prueba-de-integración)  
   5.1. [INT-01: Autenticación — API REST ↔ Servicio Auth ↔ Store](#51-int-01-autenticación--api-rest--servicio-auth--store)  
   5.2. [INT-02: Gestión de Tableros — API REST ↔ App ↔ Store ↔ WebSocket](#52-int-02-gestión-de-tableros--api-rest--app--store--websocket)  
   5.3. [INT-03: Gestión de Tarjetas y Bloques — API ↔ App ↔ Store](#53-int-03-gestión-de-tarjetas-y-bloques--api--app--store)  
   5.4. [INT-04: Permisos — API ↔ PermissionsService ↔ Store](#54-int-04-permisos--api--permissionsservice--store)  
   5.5. [INT-05: Compartición de Tableros — API ↔ Sharing ↔ Store](#55-int-05-compartición-de-tableros--api--sharing--store)  
   5.6. [INT-06: Categorías y Barra Lateral — API ↔ App ↔ Store](#56-int-06-categorías-y-barra-lateral--api--app--store)  
   5.7. [INT-07: Importación y Exportación — API ↔ App ↔ FileSystem ↔ Store](#57-int-07-importación-y-exportación--api--app--filesystem--store)  
   5.8. [INT-08: Suscripciones y Notificaciones — API ↔ NotifyService ↔ Store ↔ WebSocket](#58-int-08-suscripciones-y-notificaciones--api--notifyservice--store--websocket)  
   5.9. [INT-09: Búsqueda — API ↔ App ↔ Store (Full-Text)](#59-int-09-búsqueda--api--app--store-full-text)  
   5.10. [INT-10: Frontend ↔ Backend — OctoClient ↔ API REST](#510-int-10-frontend--backend--octoclient--api-rest)  
6. [Matriz de Trazabilidad](#6-matriz-de-trazabilidad)  
7. [Riesgos y Mitigaciones](#7-riesgos-y-mitigaciones)  
8. [Cronograma Propuesto](#8-cronograma-propuesto)  
9. [Criterios de Aceptación](#9-criterios-de-aceptación)  
10. [Conclusiones](#10-conclusiones)  

---

## 1. Introducción

### 1.1. Propósito

El presente documento define el **plan de pruebas de integración** para el proyecto Focalboard. Su objetivo es verificar que los módulos y componentes del sistema —desarrollados y validados de forma individual mediante pruebas unitarias y funcionales— funcionen correctamente cuando interactúan entre sí.

Este plan complementa el trabajo previamente realizado por el equipo LEPISMAS:

- **Informe de Pruebas Unitarias:** Validó 106 casos sobre componentes aislados del backend en Go (capa API, modelos, servicios internos), alcanzando un 82.5% de éxito en los 97 casos ejecutados.
- **Informe de Pruebas Funcionales:** Verificó las funcionalidades principales del sistema desde la perspectiva del usuario final mediante pruebas manuales de caja negra.

Las pruebas de integración se sitúan entre ambos niveles: verifican que las interfaces entre módulos transmitan datos correctamente, que los flujos de negocio que cruzan múltiples capas produzcan los resultados esperados y que los contratos entre componentes se cumplan en un entorno real.

### 1.2. Alcance

El plan abarca las siguientes integraciones del sistema Focalboard:

| Capa / Componente        | Integraciones cubiertas                                                       |
|--------------------------|-------------------------------------------------------------------------------|
| **API REST** (`server/api/`)       | Interacción con la capa App, validación de autenticación, permisos y respuestas HTTP |
| **App (Lógica de negocio)** (`server/app/`) | Orquestación entre Store, servicios de permisos, notificaciones y WebSocket |
| **Store** (`server/services/store/`) | Persistencia en SQLite (modo Personal Server), operaciones CRUD reales con la base de datos |
| **Auth** (`server/auth/`, `server/services/auth/`) | Flujo completo de registro, login, sesiones y tokens |
| **WebSocket** (`server/ws/`)       | Notificaciones en tiempo real de cambios en tableros y bloques |
| **Client Go** (`server/client/`)   | Cliente HTTP que consume la API REST del servidor |
| **Frontend** (`webapp/src/`)       | Comunicación entre componentes React y el backend vía `OctoClient` |
| **Permisos** (`server/services/permissions/`) | Verificación de roles y acceso a nivel de tablero y equipo |
| **Notificaciones** (`server/services/notify/`) | Integración del servicio de notificaciones con Store y WebSocket |

**Fuera del alcance:**
- Pruebas de rendimiento y carga.
- Pruebas de seguridad especializadas (penetration testing).
- Integración con Mattermost Plugin (requiere infraestructura Mattermost).
- Pruebas sobre bases de datos PostgreSQL y MySQL (se utilizará SQLite en modo Personal Server).

### 1.3. Referencias

| Documento / Recurso                                  | Ubicación                                                                 |
|------------------------------------------------------|---------------------------------------------------------------------------|
| Repositorio Focalboard (fork LEPISMAS)               | `https://github.com/MamaniLord/focalboard`                               |
| Informe de Pruebas Unitarias — LEPISMAS              | Wiki del repositorio                                                      |
| Informe de Casos de Pruebas Funcionales — LEPISMAS   | Wiki del repositorio                                                      |
| Documentación API Swagger                            | `server/swagger/docs/html/index.html`                                     |
| Tests de integración existentes del proyecto         | `server/integrationtests/`                                                |
| Tests Cypress E2E existentes                         | `webapp/cypress/integration/`                                             |
| Documentación oficial de Go Testing                  | `https://pkg.go.dev/testing`                                              |
| Documentación de Cypress                             | `https://docs.cypress.io`                                                 |

### 1.4. Definiciones y Acrónimos

| Término             | Definición                                                                                       |
|----------------------|--------------------------------------------------------------------------------------------------|
| **Block**            | Unidad atómica de datos que representa tableros, tarjetas, vistas o contenido                    |
| **Board**            | Tablero de gestión de tareas; puede ser público (Open) o privado (Private)                       |
| **Card**             | Tarjeta dentro de un tablero, es un tipo especial de Block                                       |
| **BoardView**        | Configuración de visualización (Kanban, Tabla, Calendario, Galería)                              |
| **OctoClient**       | Cliente REST en TypeScript para comunicación frontend → backend                                  |
| **Store**            | Capa de abstracción de persistencia de datos (interfaz con SQLite/PostgreSQL/MySQL)               |
| **SQLStore**         | Implementación concreta del Store usando SQL                                                     |
| **App**              | Capa de lógica de negocio que orquesta operaciones entre API, Store y servicios                   |
| **Mutator**          | Patrón del frontend para actualizaciones optimistas con soporte de undo/redo                     |
| **WebSocket (WS)**   | Canal de comunicación en tiempo real para notificaciones de cambios                              |
| **SUT**              | System Under Test (sistema bajo prueba)                                                          |

---

## 2. Arquitectura del Sistema y Puntos de Integración

### 2.1. Diagrama de Componentes

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FRONTEND (webapp/)                           │
│  ┌──────────┐   ┌──────────┐   ┌───────────┐   ┌───────────────┐  │
│  │Components│──▶│ Mutator  │──▶│OctoClient │──▶│  HTTP/WS      │  │
│  │ (React)  │   │(undo/redo)│  │(REST Client)│  │  Connection   │  │
│  └──────────┘   └──────────┘   └───────────┘   └───────┬───────┘  │
└─────────────────────────────────────────────────────────┼──────────┘
                                                          │
                                              HTTP REST / WebSocket
                                                          │
┌─────────────────────────────────────────────────────────┼──────────┐
│                        BACKEND (server/)                 ▼          │
│  ┌───────────┐   ┌─────────┐   ┌──────────────────────────────┐   │
│  │  API      │──▶│  App    │──▶│         Services              │   │
│  │ (Handlers)│   │ (Logic) │   │  ┌──────┐ ┌────────┐ ┌────┐  │   │
│  │ gorilla/  │   │         │   │  │ Auth │ │Permisos│ │ WS │  │   │
│  │  mux      │   │         │   │  └──┬───┘ └───┬────┘ └─┬──┘  │   │
│  └─────┬─────┘   └────┬────┘   └──────┼────────┼────────┼─────┘   │
│        │              │               │        │        │          │
│        │              ▼               ▼        ▼        │          │
│        │         ┌─────────────────────────────────┐    │          │
│        │         │     Store (Interfaz)             │    │          │
│        │         │  ┌──────────────────────────┐   │    │          │
│        │         │  │   SQLStore (SQLite)       │   │    │          │
│        │         │  └──────────────────────────┘   │    │          │
│        │         └─────────────────────────────────┘    │          │
│        │                       │                        │          │
│        │                       ▼                        │          │
│        │              ┌──────────────┐                  │          │
│        │              │  Base de     │                  │          │
│        │              │  Datos       │                  │          │
│        │              │  (SQLite)    │                  │          │
│        │              └──────────────┘                  │          │
│        └────────────────────Notify──────────────────────┘          │
└────────────────────────────────────────────────────────────────────┘
```

### 2.2. Interfaces Identificadas

A partir del análisis del código fuente del repositorio, se identificaron las siguientes interfaces críticas entre componentes:

| ID    | Interfaz                              | Origen              | Destino               | Protocolo / Mecanismo        |
|-------|---------------------------------------|----------------------|-----------------------|------------------------------|
| IF-01 | API Handlers → App                    | `server/api/`        | `server/app/`         | Llamada directa Go           |
| IF-02 | App → Store                           | `server/app/`        | `server/services/store/` | Interfaz `store.Store`    |
| IF-03 | API → Auth Service                    | `server/api/`        | `server/services/auth/`  | Llamada directa Go        |
| IF-04 | API → Permissions Service             | `server/api/`        | `server/services/permissions/` | Interfaz `PermissionsService` |
| IF-05 | App → WebSocket Server                | `server/app/`        | `server/ws/`          | Broadcast interno            |
| IF-06 | App → Notify Service                  | `server/app/`        | `server/services/notify/` | Cola asíncrona            |
| IF-07 | Client HTTP → API REST                | `server/client/`     | `server/api/`         | HTTP REST (JSON)             |
| IF-08 | OctoClient → API REST                 | `webapp/src/octoClient.ts` | `server/api/`   | HTTP REST (JSON)             |
| IF-09 | Mutator → OctoClient                  | `webapp/src/mutator.ts` | `webapp/src/octoClient.ts` | Llamada TypeScript      |
| IF-10 | React Components → Redux Store        | `webapp/src/components/` | `webapp/src/store/` | Redux Toolkit                |
| IF-11 | Store → Base de Datos (SQLite)        | `server/services/store/sqlstore/` | SQLite DB   | SQL                    |

---

## 3. Estrategia de Pruebas de Integración

### 3.1. Enfoque General

Se adoptará un enfoque de **integración incremental ascendente (bottom-up)**, comenzando por las capas más internas del sistema y avanzando hacia las interfaces externas:

1. **Nivel 1 — Store ↔ Base de Datos:** Verificar que las operaciones del `SQLStore` persistan y recuperen datos correctamente desde SQLite.
2. **Nivel 2 — App ↔ Store ↔ Services:** Verificar que la lógica de negocio orqueste correctamente las operaciones con el Store y los servicios (Auth, Permisos, Notificaciones).
3. **Nivel 3 — API ↔ App (con servidor real):** Verificar los flujos completos a través del Client HTTP contra un servidor Focalboard levantado con base de datos en memoria.
4. **Nivel 4 — Frontend ↔ Backend (E2E):** Verificar flujos completos de usuario donde el frontend React interactúa con el backend a través de la interfaz web.

### 3.2. Técnica de Integración

Se utilizarán las siguientes técnicas según el nivel de prueba:

| Nivel | Técnica                        | Descripción                                                                                          |
|-------|--------------------------------|------------------------------------------------------------------------------------------------------|
| 1     | Pruebas con DB en memoria      | Se ejecutan operaciones del Store contra una instancia SQLite en memoria (`file::memory:`)            |
| 2     | Pruebas con servicios reales   | Se instancian App, Store y servicios auxiliares reales (sin mocks) para validar la orquestación       |
| 3     | Pruebas con servidor levantado | Se usa el framework existente en `server/integrationtests/` que levanta un servidor HTTP completo y ejecuta pruebas a través del `client.Client` de Go |
| 4     | Pruebas Cypress E2E            | Se ejecutan pruebas automatizadas con Cypress contra un servidor Focalboard local (`localhost:8088`)  |

> **Nota sobre infraestructura existente:** El repositorio de Focalboard ya incluye un framework de pruebas de integración en `server/integrationtests/` con `clienttestlib.go` que provee `SetupTestHelper()`, autenticación de dos usuarios (`user1`, `user2`), y helpers para verificar códigos HTTP. Los nuevos casos se construirán **extendiendo este framework**, no reemplazándolo.

### 3.3. Criterios de Entrada y Salida

**Criterios de Entrada:**
- Las pruebas unitarias del backend (Go) pasan exitosamente (`go test ./...`).
- Las pruebas unitarias del frontend (Jest) pasan exitosamente.
- El servidor Focalboard puede compilarse y arrancarse sin errores (`make prebuild && make`).
- Los datos de prueba y usuarios necesarios pueden crearse programáticamente.

**Criterios de Salida:**
- Todos los casos de prueba de integración han sido ejecutados.
- Al menos el **90%** de los casos ejecutados son exitosos.
- Los defectos críticos (severidad alta) encontrados están documentados.
- No existen defectos bloqueantes sin resolver que impidan flujos principales.

---

## 4. Entorno de Pruebas

### 4.1. Configuración

| Elemento                  | Detalle                                                                |
|---------------------------|------------------------------------------------------------------------|
| Sistema operativo         | Windows 11 Home / Ubuntu Linux                                        |
| Modo de ejecución         | Focalboard Personal Server (standalone)                                |
| Base de datos             | SQLite en memoria (`file::memory:?cache=shared&_busy_timeout=5000`)    |
| URL del servidor          | `http://localhost:8088` (Cypress) / puerto dinámico (Go integration)   |
| Lenguaje backend          | Go 1.19+                                                              |
| Lenguaje frontend         | TypeScript / React                                                     |
| Framework de pruebas Go   | `testing` nativo + `testify/require`                                   |
| Framework E2E             | Cypress 10+                                                            |
| Navegador para E2E        | Microsoft Edge / Chromium                                              |

### 4.2. Herramientas

| Herramienta                | Propósito                                                            |
|----------------------------|----------------------------------------------------------------------|
| `go test`                  | Ejecución de pruebas de integración en Go                            |
| `go test -cover`           | Medición de cobertura de código                                      |
| `server/client/client.go`  | Cliente HTTP Go para interactuar con la API del servidor             |
| `clienttestlib.go`         | Framework helper para levantar servidor de pruebas y gestionar usuarios |
| Cypress                    | Automatización de pruebas E2E en navegador                           |
| `cypress/support/`         | Comandos custom (`cy.apiInitServer`, `cy.apiResetBoards`, etc.)      |
| Captura de pantalla        | Evidencia visual para pruebas manuales de UI                         |
| Git / GitHub               | Control de versiones y registro de resultados                        |

### 4.3. Datos de Prueba

Los datos de prueba se crearán de forma programática al inicio de cada suite de pruebas, aprovechando el helper existente:

```go
// Ejemplo: Setup del entorno de integración con dos usuarios
th := SetupTestHelper(t).InitBasic()
defer th.TearDown()

user1 := th.GetUser1()  // username: "user1", password: "Pa$$word"
user2 := th.GetUser2()  // username: "user2", password: "Pa$$word"
```

**Usuarios predefinidos para las pruebas:**

| Usuario   | Rol esperado       | Propósito                                       |
|-----------|--------------------|-------------------------------------------------|
| `user1`   | Propietario/Admin  | Crear tableros, gestionar permisos               |
| `user2`   | Miembro/Viewer     | Validar accesos restringidos y colaboración       |
| Anónimo   | Sin autenticación  | Verificar rechazo de accesos no autorizados       |

---

## 5. Casos de Prueba de Integración

### 5.1. INT-01: Autenticación — API REST ↔ Servicio Auth ↔ Store

**Objetivo:** Verificar que el flujo completo de autenticación funcione correctamente a través de las capas API, Auth Service y Store de sesiones.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                | Precondiciones                        | Resultado Esperado                                                    | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|-----------------------------------------|---------------------------------------|-----------------------------------------------------------------------|-----------|
| INT-01-01  | Registrar un usuario nuevo vía API y verificar que se persista en el Store                                 | API (`/api/v2/register`) → App → Store  | Servidor levantado, DB vacía          | Usuario creado en BD, respuesta HTTP 200 con datos del usuario        | Alta      |
| INT-01-02  | Iniciar sesión con el usuario registrado y verificar que se genere un token de sesión válido                | API (`/api/v2/login`) → Auth → Store    | Usuario `user1` registrado            | Token de sesión válido, sesión creada en BD, cookie configurada       | Alta      |
| INT-01-03  | Acceder a un endpoint protegido con token válido y verificar acceso concedido                              | API → Auth (validación de token)        | Sesión activa de `user1`              | Respuesta HTTP 200, datos retornados correctamente                    | Alta      |
| INT-01-04  | Acceder a un endpoint protegido sin token y verificar rechazo                                              | API → Auth (validación de token)        | Sin sesión                            | Respuesta HTTP 401 Unauthorized                                       | Alta      |
| INT-01-05  | Cambiar contraseña vía API y verificar que el nuevo password funcione en el siguiente login                 | API (`/api/v2/users/.../changepassword`) → Auth → Store | Sesión activa de `user1` | Contraseña actualizada en BD, login exitoso con nueva contraseña      | Media     |
| INT-01-06  | Cerrar sesión vía API y verificar que el token quede invalidado para peticiones subsiguientes               | API → Auth → Store (DeleteSession)      | Sesión activa de `user1`              | Sesión eliminada de BD, siguiente petición con ese token retorna 401  | Alta      |
| INT-01-07  | Registrar usuario con datos duplicados y verificar que Store rechace la operación y API retorne error      | API → App → Store (constraint unique)   | Usuario `user1` ya existe             | Respuesta HTTP 200 con error o HTTP 409, usuario no duplicado en BD   | Media     |

### 5.2. INT-02: Gestión de Tableros — API REST ↔ App ↔ Store ↔ WebSocket

**Objetivo:** Verificar el ciclo de vida completo de los tableros a través de las capas del sistema, incluyendo notificación en tiempo real.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                          | Precondiciones                         | Resultado Esperado                                                          | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------|----------------------------------------|-----------------------------------------------------------------------------|-----------|
| INT-02-01  | Crear un tablero vía API y verificar que se persista en la BD con todos sus campos                         | API → App (`CreateBoard`) → Store → DB            | `user1` autenticado                    | Tablero con ID generado, `createdBy` = user1, tipo correcto, persistido     | Alta      |
| INT-02-02  | Crear un tablero y verificar que se cree automáticamente la membresía del propietario                      | API → App → Store (Board + BoardMember)           | `user1` autenticado                    | BoardMember con rol `admin` creado para `user1`                             | Alta      |
| INT-02-03  | Obtener tableros del equipo y verificar que solo retorne tableros donde el usuario es miembro               | API → App → Store (GetBoardsForUserAndTeam)       | `user1` con 2 tableros, `user2` con 1 | `user1` obtiene solo sus tableros, no los privados de `user2`               | Alta      |
| INT-02-04  | Actualizar el título de un tablero vía PATCH y verificar persistencia y respuesta                          | API → App (`PatchBoard`) → Store                  | Tablero existente de `user1`           | Título actualizado en BD, respuesta con tablero actualizado                 | Media     |
| INT-02-05  | Eliminar un tablero vía API y verificar eliminación lógica (soft delete) en la BD                          | API → App (`DeleteBoard`) → Store                 | Tablero existente de `user1`           | Campo `deleteAt` > 0 en BD, tablero no aparece en listados                 | Alta      |
| INT-02-06  | Duplicar un tablero y verificar que se copien bloques, propiedades y membresías                            | API → App (`DuplicateBoard`) → Store              | Tablero con tarjetas y propiedades     | Nuevo tablero con copia de bloques, IDs distintos, membresía del creador    | Media     |
| INT-02-07  | Crear un tablero y verificar que el cambio se notifique vía WebSocket a clientes conectados                | API → App → Store + App → WS (Broadcast)          | `user2` suscrito al equipo vía WS      | `user2` recibe evento de creación de tablero por WebSocket                  | Media     |

### 5.3. INT-03: Gestión de Tarjetas y Bloques — API ↔ App ↔ Store

**Objetivo:** Verificar la integración en la gestión de tarjetas (cards) y bloques de contenido, que son las entidades centrales de Focalboard.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                      | Precondiciones                              | Resultado Esperado                                                        | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|-----------------------------------------------|---------------------------------------------|---------------------------------------------------------------------------|-----------|
| INT-03-01  | Crear una tarjeta dentro de un tablero vía API y verificar que se persista como Block de tipo `card`       | API → App (`CreateCard`) → Store              | Tablero existente, `user1` autenticado      | Block con `type=card`, `boardId` correcto, campos generados               | Alta      |
| INT-03-02  | Obtener tarjetas de un tablero y verificar que incluyan propiedades personalizadas                         | API → App → Store (GetCards + propiedades)    | Tablero con tarjetas y propiedades          | Array de tarjetas con campo `properties` poblado correctamente            | Alta      |
| INT-03-03  | Actualizar propiedades de una tarjeta vía PATCH y verificar que el Store refleje los cambios               | API → App (`PatchCard`) → Store               | Tarjeta existente con propiedades           | Propiedades actualizadas en BD, respuesta refleja cambios                 | Media     |
| INT-03-04  | Insertar un bloque de contenido (texto, imagen, checkbox) dentro de una tarjeta y verificar relación padre | API → App (`InsertBlock`) → Store             | Tarjeta existente                           | Bloque con `parentId` = ID de la tarjeta, tipo correcto                   | Alta      |
| INT-03-05  | Eliminar una tarjeta y verificar que sus bloques hijos también se marquen como eliminados                  | API → App (`DeleteBlock`) → Store             | Tarjeta con bloques hijos                   | Tarjeta y bloques hijos con `deleteAt` > 0                               | Alta      |
| INT-03-06  | Restaurar una tarjeta eliminada y verificar que se recupere junto con sus bloques hijos                    | API → App (`UndeleteBlock`) → Store           | Tarjeta previamente eliminada               | Tarjeta y bloques hijos con `deleteAt` = 0                               | Media     |
| INT-03-07  | Crear un tablero con bloques en lote (`CreateBoardsAndBlocks`) y verificar atomicidad de la operación      | API → App → Store (transacción)               | `user1` autenticado                         | Tablero y bloques creados atómicamente o ninguno (rollback si falla)      | Alta      |

### 5.4. INT-04: Permisos — API ↔ PermissionsService ↔ Store

**Objetivo:** Verificar que el sistema de permisos funcione correctamente integrando la capa API con el servicio de permisos y la información de membresías almacenada en el Store.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                            | Precondiciones                                    | Resultado Esperado                                                  | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|---------------------------------------------------|---------------------------------------------------------------------|-----------|
| INT-04-01  | Un usuario `viewer` intenta editar un tablero y verificar que el sistema rechace la operación              | API → Permissions → Store (BoardMember role)        | `user2` agregado como `viewer` al tablero         | HTTP 403 Forbidden, tablero sin cambios en BD                       | Alta      |
| INT-04-02  | Un usuario `editor` edita un tablero y verificar que el sistema permita la operación                       | API → Permissions → Store                           | `user2` agregado como `editor` al tablero         | HTTP 200, cambios persistidos correctamente                         | Alta      |
| INT-04-03  | Un usuario `admin` del tablero agrega un nuevo miembro y verificar la persistencia de la membresía         | API → App → Permissions → Store (AddMember)         | `user1` es admin del tablero                      | Nuevo BoardMember creado en BD con rol asignado                     | Alta      |
| INT-04-04  | Un usuario no miembro intenta acceder a un tablero privado y verificar rechazo                             | API → Permissions → Store                           | Tablero privado de `user1`, `user2` sin membresía | HTTP 403 Forbidden                                                  | Alta      |
| INT-04-05  | Cambiar el rol de un miembro de `viewer` a `editor` y verificar que los permisos se actualicen             | API → App → Store (UpdateBoardMember)               | `user2` es `viewer`                               | Rol actualizado en BD, `user2` ahora puede editar                   | Media     |
| INT-04-06  | Eliminar membresía de un usuario y verificar que pierde acceso inmediatamente                              | API → App → Store (DeleteMember) + Permissions      | `user2` es miembro del tablero                    | Membresía eliminada, siguiente GET al tablero retorna 403           | Media     |
| INT-04-07  | Verificar que un tablero público (tipo `Open`) sea accesible para cualquier miembro del equipo             | API → Permissions → Store                           | Tablero tipo `Open` en el equipo                  | Cualquier usuario del equipo puede ver el tablero (HTTP 200)        | Media     |

### 5.5. INT-05: Compartición de Tableros — API ↔ Sharing ↔ Store

**Objetivo:** Verificar la integración del sistema de compartición pública de tableros.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados               | Precondiciones                      | Resultado Esperado                                                    | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|----------------------------------------|-------------------------------------|-----------------------------------------------------------------------|-----------|
| INT-05-01  | Habilitar compartición pública de un tablero y verificar que se genere un token de compartición en el Store | API → App (`UpsertSharing`) → Store    | Tablero de `user1`, sin compartir   | Registro `Sharing` creado en BD con token único, `enabled=true`       | Alta      |
| INT-05-02  | Acceder a un tablero compartido con token válido sin autenticación y verificar respuesta                   | API (ruta pública) → Store (Sharing)   | Tablero con sharing habilitado      | HTTP 200 con datos del tablero                                        | Alta      |
| INT-05-03  | Acceder a un tablero compartido con token inválido y verificar rechazo                                     | API (ruta pública) → Store (Sharing)   | Token de sharing incorrecto         | HTTP 401 o HTTP 404                                                   | Alta      |
| INT-05-04  | Deshabilitar compartición y verificar que el acceso público se revoque                                     | API → App → Store (UpsertSharing)      | Tablero previamente compartido      | Sharing `enabled=false` en BD, acceso público retorna error           | Media     |

### 5.6. INT-06: Categorías y Barra Lateral — API ↔ App ↔ Store

**Objetivo:** Verificar la integración en la gestión de categorías de la barra lateral, que permiten organizar los tableros por agrupaciones personalizadas.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                    | Precondiciones                           | Resultado Esperado                                                  | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------|------------------------------------------|---------------------------------------------------------------------|-----------|
| INT-06-01  | Crear una categoría vía API y verificar persistencia en Store                                              | API → App (`CreateCategory`) → Store        | `user1` autenticado                      | Categoría creada en BD con nombre, teamID y userID correctos        | Alta      |
| INT-06-02  | Mover un tablero a una categoría personalizada y verificar la asociación en el Store                       | API → App → Store (CategoryBoards)          | Categoría y tablero existentes           | Relación CategoryBoard creada, sidebar muestra tablero en categoría | Media     |
| INT-06-03  | Obtener categorías del sidebar y verificar que incluyan los tableros asociados                             | API → App → Store (GetUserCategoryBoards)   | Categorías con tableros asignados        | Array de categorías con campo `boardIDs` poblado                    | Alta      |
| INT-06-04  | Eliminar una categoría y verificar que los tableros se muevan a la categoría por defecto                   | API → App → Store                           | Categoría personalizada con tableros     | Categoría eliminada, tableros reasignados a categoría default       | Media     |
| INT-06-05  | Reordenar categorías y verificar que el nuevo orden se persista                                            | API → App → Store                           | Múltiples categorías creadas             | Orden actualizado en BD, siguiente GET retorna en nuevo orden       | Baja      |

### 5.7. INT-07: Importación y Exportación — API ↔ App ↔ FileSystem ↔ Store

**Objetivo:** Verificar que los flujos de importación y exportación de tableros funcionen correctamente integrando la API, la lógica de negocio, el sistema de archivos y el Store.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                       | Precondiciones                          | Resultado Esperado                                                      | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------|-----------------------------------------|-------------------------------------------------------------------------|-----------|
| INT-07-01  | Exportar un tablero vía API y verificar que se genere un archivo con el formato correcto                   | API → App (`ExportBoardArchive`) → Store → FS  | Tablero con tarjetas y bloques          | Archivo generado, contiene JSON con tablero, bloques y metadatos        | Alta      |
| INT-07-02  | Importar un archivo de respaldo previamente exportado y verificar que se recreen las entidades en el Store | API → App (`ImportBoardArchive`) → Store       | Archivo de exportación válido           | Tablero y bloques recreados en BD con nuevos IDs                        | Alta      |
| INT-07-03  | Exportar e importar un tablero completo (roundtrip) y verificar integridad de datos                        | API → App → Store (Export + Import)            | Tablero con propiedades y tarjetas      | Tablero importado tiene mismo contenido que el original                  | Alta      |
| INT-07-04  | Intentar importar un archivo con formato inválido y verificar que el sistema lo rechace sin corromper datos | API → App → Store                              | Archivo con formato corrupto            | Error descriptivo, ninguna entidad parcialmente creada en BD            | Media     |
| INT-07-05  | Subir un archivo adjunto a una tarjeta y verificar que se almacene y sea recuperable                       | API (`/files`) → App → FileSystem + Store      | Tarjeta existente                       | Archivo almacenado en `filespath`, referencia en BD, descargable vía API | Media     |

### 5.8. INT-08: Suscripciones y Notificaciones — API ↔ NotifyService ↔ Store ↔ WebSocket

**Objetivo:** Verificar la integración del sistema de suscripciones con el servicio de notificaciones y la persistencia.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                        | Precondiciones                               | Resultado Esperado                                                | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------|----------------------------------------------|-------------------------------------------------------------------|-----------|
| INT-08-01  | Crear una suscripción a un tablero vía API y verificar persistencia en el Store                            | API → App (`CreateSubscription`) → Store        | Tablero existente, `user1` autenticado       | Suscripción creada en BD con subscriberType y subscriberID        | Alta      |
| INT-08-02  | Obtener suscripciones del usuario y verificar coherencia con las creadas                                   | API → App → Store (GetSubscriptions)            | Suscripciones previamente creadas            | Array con suscripciones activas del usuario                       | Media     |
| INT-08-03  | Eliminar una suscripción y verificar que se elimine del Store                                              | API → App (`DeleteSubscription`) → Store        | Suscripción activa                           | Suscripción eliminada de BD                                       | Media     |
| INT-08-04  | Modificar un bloque en un tablero suscrito y verificar que se genere un notification hint                  | App (`InsertBlock`) → Store → NotifyService     | `user2` suscrito al tablero                  | NotificationHint creado en BD tras la modificación                | Media     |

### 5.9. INT-09: Búsqueda — API ↔ App ↔ Store (Full-Text)

**Objetivo:** Verificar que la funcionalidad de búsqueda integre correctamente la API con la lógica de consulta en el Store.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados             | Precondiciones                            | Resultado Esperado                                                   | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|--------------------------------------|-------------------------------------------|----------------------------------------------------------------------|-----------|
| INT-09-01  | Buscar tableros por título y verificar que retorne solo los tableros accesibles al usuario                 | API → App (`SearchBoardsForUser`) → Store | Tableros con títulos diversos          | Solo tableros donde `user1` es miembro o son públicos                | Alta      |
| INT-09-02  | Buscar con un término que no coincide con ningún tablero y verificar respuesta vacía                       | API → App → Store                    | Tableros existentes                       | Array vacío, HTTP 200                                                | Media     |
| INT-09-03  | Buscar tableros y verificar que los resultados respeten los permisos (no mostrar tableros privados ajenos) | API → App → Store + Permissions      | Tableros privados de otro usuario         | Resultados no incluyen tableros privados donde no se es miembro      | Alta      |
| INT-09-04  | Buscar con caracteres especiales y verificar que no cause errores en la capa de Store                      | API → App → Store (SQL query)        | Servidor funcionando                      | Respuesta válida (vacía o con resultados), sin error SQL             | Media     |

### 5.10. INT-10: Frontend ↔ Backend — OctoClient ↔ API REST

**Objetivo:** Verificar la integración end-to-end entre el frontend React y el backend Go a través de las pruebas Cypress E2E, validando que los flujos de usuario completen su ciclo a través de todas las capas.

| ID         | Caso de Prueba                                                                                             | Componentes Involucrados                          | Precondiciones                       | Resultado Esperado                                                     | Prioridad |
|------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------|--------------------------------------|------------------------------------------------------------------------|-----------|
| INT-10-01  | Registrar un usuario desde la interfaz web y verificar que pueda iniciar sesión                            | UI (RegisterPage) → OctoClient → API → Store      | Servidor Focalboard corriendo        | Registro exitoso, login exitoso, espacio de trabajo visible            | Alta      |
| INT-10-02  | Crear un tablero desde la interfaz y verificar que aparezca en la barra lateral                            | UI (AddBoard) → Mutator → OctoClient → API → Store → WS | Usuario autenticado           | Tablero creado, aparece en sidebar sin recargar página                 | Alta      |
| INT-10-03  | Crear una tarjeta en la vista Kanban y verificar que se persista y sea editable                            | UI (KanbanCard) → Mutator → OctoClient → API → Store | Tablero existente con vista Board | Tarjeta creada, editable al hacer clic, datos persistidos              | Alta      |
| INT-10-04  | Cambiar de vista (Board → Table) y verificar que se carguen las mismas tarjetas en diferente layout        | UI (ViewMenu) → Mutator → OctoClient → API → Store | Tablero con tarjetas existentes   | Mismas tarjetas visibles en formato tabla                              | Media     |
| INT-10-05  | Aplicar un filtro en una vista y verificar que solo se muestren las tarjetas que cumplen la condición       | UI (FilterComponent) → Redux → OctoClient → API   | Tarjetas con propiedades diversas    | Solo tarjetas filtradas son visibles, sin errores de consola           | Media     |
| INT-10-06  | Cerrar sesión desde el menú de usuario y verificar redirección a login e invalidación de acceso            | UI (SidebarUserMenu) → OctoClient → API → Auth    | Sesión activa                        | Sesión cerrada, redirección a `/login`, acceso posterior denegado      | Alta      |

---

## 6. Matriz de Trazabilidad

La siguiente matriz vincula los requisitos funcionales (del catálogo de pruebas existente) con los casos de prueba de integración, garantizando cobertura completa.

| Requisito Funcional                       | Casos de Integración Relacionados                       |
|-------------------------------------------|---------------------------------------------------------|
| RF-001.1 Registro de usuario              | INT-01-01, INT-01-07, INT-10-01                         |
| RF-001.2 Inicio de sesión                 | INT-01-02, INT-01-03, INT-01-04, INT-10-01              |
| RF-001.3 Cierre de sesión                 | INT-01-06, INT-10-06                                    |
| RF-001.4 Cambio de contraseña             | INT-01-05                                               |
| RF-004.1 Crear tablero                    | INT-02-01, INT-02-02, INT-10-02                         |
| RF-004.2 Editar tablero                   | INT-02-04, INT-04-01, INT-04-02                         |
| RF-004.3 Eliminar tablero                 | INT-02-05                                               |
| RF-004.4 Duplicar tablero                 | INT-02-06                                               |
| RF-008.1 Crear tarjeta                    | INT-03-01, INT-03-07, INT-10-03                         |
| RF-008.2 Editar tarjeta                   | INT-03-02, INT-03-03                                    |
| RF-008.3 Eliminar y restaurar tarjeta     | INT-03-05, INT-03-06                                    |
| RF-009.1 Añadir propiedad personalizada   | INT-03-02, INT-03-03                                    |
| RF-010.1 Bloques de contenido             | INT-03-04                                               |
| RF-011.1 Crear y seleccionar vista        | INT-10-04                                               |
| RF-011.2 Filtrar, ordenar, agrupar        | INT-10-05                                               |
| RF-012.1 Gestionar categorías             | INT-06-01, INT-06-02, INT-06-03, INT-06-04, INT-06-05  |
| RF-007.1 Enlace de compartición           | INT-05-01, INT-05-02, INT-05-03, INT-05-04             |
| RF-014.1 Buscar tableros                  | INT-09-01, INT-09-02, INT-09-03, INT-09-04             |
| RF-015.1 Exportar tablero                 | INT-07-01, INT-07-03                                    |
| RF-015.2 Importar archivo de respaldo     | INT-07-02, INT-07-03, INT-07-04                         |
| RF-006.1 Añadir miembro al tablero        | INT-04-03                                               |
| RF-006.2 Editar rol de miembro            | INT-04-05, INT-04-06                                    |
| RF-010.3 Adjuntar archivos                | INT-07-05                                               |
| RF-013.1 Suscribirse a actualizaciones    | INT-08-01, INT-08-02, INT-08-03, INT-08-04             |

---

## 7. Riesgos y Mitigaciones

| ID   | Riesgo                                                                             | Probabilidad | Impacto | Mitigación                                                                                                 |
|------|------------------------------------------------------------------------------------|--------------|---------|------------------------------------------------------------------------------------------------------------|
| R-01 | Dependencias entre pruebas: un caso falla y afecta los subsiguientes               | Media        | Alto    | Cada caso utiliza `SetupTestHelper` y `TearDown` para aislar el estado de la base de datos                 |
| R-02 | Entorno de un solo usuario limita pruebas de colaboración multi-usuario             | Media        | Medio   | El framework existente soporta `user1` y `user2`; se aprovechará para simular colaboración                 |
| R-03 | Pruebas de WebSocket son difíciles de verificar determinísticamente                 | Alta         | Medio   | Se usarán timeouts controlados y se verificará el estado en BD como evidencia indirecta del broadcast       |
| R-04 | Cambios en la API del proyecto pueden invalidar los casos de prueba                 | Baja         | Alto    | Los casos se basan en la API v2 documentada en Swagger; se revisará el changelog antes de ejecutar          |
| R-05 | Cypress puede presentar flakiness en pruebas E2E                                   | Media        | Medio   | Se utilizarán retries configurables, `cy.wait` selectivos y aserciones con timeout extendido               |
| R-06 | SQLite en memoria no refleja exactamente el comportamiento de PostgreSQL/MySQL      | Baja         | Bajo    | Se documenta esta limitación; pruebas con otros motores quedan fuera del alcance                            |

---

## 8. Cronograma Propuesto

| Fase                                              | Duración Estimada | Responsable      |
|---------------------------------------------------|-------------------|------------------|
| Revisión del plan y preparación del entorno        | 1 día             | Equipo LEPISMAS  |
| Desarrollo de casos Nivel 1 (Store ↔ DB)           | 2 días            | Equipo LEPISMAS  |
| Desarrollo de casos Nivel 2 (App ↔ Store)          | 2 días            | Equipo LEPISMAS  |
| Desarrollo de casos Nivel 3 (API con servidor)     | 3 días            | Equipo LEPISMAS  |
| Desarrollo de casos Nivel 4 (Cypress E2E)          | 2 días            | Equipo LEPISMAS  |
| Ejecución y documentación de resultados            | 2 días            | Equipo LEPISMAS  |
| Elaboración del informe final                      | 1 día             | Equipo LEPISMAS  |
| **Total estimado**                                 | **13 días**       |                  |

---

## 9. Criterios de Aceptación

El plan de pruebas de integración se considerará ejecutado satisfactoriamente cuando se cumplan los siguientes criterios:

1. **Cobertura de interfaces:** Al menos el 80% de las interfaces identificadas en la sección 2.2 han sido ejercitadas por al menos un caso de prueba.
2. **Tasa de éxito:** Al menos el 90% de los casos de prueba ejecutados son exitosos.
3. **Defectos documentados:** Todos los defectos encontrados están documentados con:
   - Severidad (Crítica / Alta / Media / Baja).
   - Componentes involucrados.
   - Pasos para reproducir.
   - Resultado esperado vs. obtenido.
4. **Evidencia:** Cada caso ejecutado tiene evidencia asociada (log de `go test`, captura de Cypress, o screenshot).
5. **Regresión:** Ninguno de los defectos corregidos tras las pruebas unitarias ha reaparecido en las pruebas de integración.

---

## 10. Conclusiones

Este plan de pruebas de integración establece una estrategia sistemática para verificar que los módulos del sistema Focalboard —previamente validados de forma aislada mediante pruebas unitarias y funcionales— interactúen correctamente cuando operan en conjunto.

Se identificaron **11 interfaces críticas** entre los componentes del sistema y se diseñaron **52 casos de prueba** distribuidos en 10 áreas funcionales, cubriendo desde la integración más básica (Store ↔ Base de Datos) hasta los flujos completos de usuario (Frontend ↔ Backend).

El plan se apoya en la infraestructura de pruebas existente del proyecto (`server/integrationtests/`, Cypress E2E), lo que garantiza su viabilidad y reduce el esfuerzo de implementación. La estrategia incremental ascendente permite detectar defectos de integración en las capas más internas antes de escalar a flujos más complejos.

La ejecución de este plan complementará los resultados de las pruebas unitarias (82.5% de éxito sobre 97 casos ejecutados) y las pruebas funcionales, proporcionando una visión integral de la calidad del sistema y una mayor confianza en su correcto funcionamiento como un todo integrado.
