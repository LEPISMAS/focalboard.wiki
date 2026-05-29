# Plan de Pruebas Unitarias

## 1. Introducción
El presente documento establece la planificación estratégica para la ejecución de pruebas unitarias en el sistema **Focalboard**, un gestor de tareas de código abierto basado en una arquitectura cliente-servidor. La finalidad principal de este plan es evaluar los componentes específicos del sistema mediante pruebas aisladas que validen el correcto funcionamiento de la lógica de negocio, garantizando la estabilidad del código base y la mitigación temprana de regresiones tanto en el backend (Go) como en el frontend (React con TypeScript).

La organización de los módulos seleccionados abarca desde la capa de la API REST del servidor y la lógica de aplicación central, hasta los componentes gráficos de la interfaz de usuario responsables de la gestión de tableros, tarjetas y flujos de trabajo locales. Las pruebas se ejecutarán utilizando el framework nativo de Go para el servidor y el entorno de Jest/jsdom para la aplicación web. Este plan corresponde formalmente al **Hito 1 del proyecto**, enfocándose de manera exclusiva en la planificación, el diseño estratégico de los casos de prueba, la delimitación de criterios de ingeniería y la estructuración del entorno técnico que soportará el sustento del trabajo del equipo de control de calidad (QA).

---

## 2. Objetivo General
Documentar, estructurar y delimitar el plan de pruebas unitarias para el repositorio de Focalboard, estableciendo un marco metodológico e instruccional que permita validar el correcto funcionamiento y la estabilidad del software en sus módulos críticos, asegurando un umbral mínimo de cobertura de código y la correcta simulación de dependencias a través de componentes mock.

---

## 3. Objetivos Específicos
* **Aislar y clasificar los módulos candidatos:** Identificar los componentes de mayor complejidad lógica y criticidad en Focalboard (tales como controladores de API, manejo de membresías, renderizado del panel central y filtros de vistas).
* **Definir el ecosistema tecnológico de pruebas:** Establecer las herramientas, frameworks, librerías de aserciones y utilidades de simulación (*mocking*) adecuadas para entornos Go y React/TypeScript.
* **Establecer métricas de aceptación de ingeniería:** Fijar condiciones estrictas de entrada y salida para el proceso de testing, incluyendo un estándar mínimo del 80% de cobertura (*code coverage*) en archivos seleccionados.
* **Secuenciar el flujo cronológico de ejecución:** Organizar los casos de prueba de manera lógica, priorizando los servicios base del backend antes de los componentes interactivos de la interfaz de usuario.
* **Estructurar el repositorio de evidencias:** Definir el mecanismo de recolección de logs, reportes automatizados y trazas del detector de condiciones de carrera (*race detector*) para auditar el avance del Sprint.

---

## 4. Alcance General

El plan se enfoca estrictamente en la validación aislada de funciones, métodos y componentes individuales, abstrayendo cualquier interacción externa real mediante dobles de prueba.

### 4.1 Componentes Incluidos en el Alcance

| Capa del Sistema | Módulo / Componente Candidato | Archivos / Rutas de Referencia | Descripción del Alcance de la Prueba |
| :--- | :--- | :--- | :--- |
| **Backend (Go)** | Capa de API REST (`api.API`) | `server/api/api.go` | Validación de enrutamiento de llamadas, control de formatos de petición/respuesta y códigos de estado HTTP para usuarios, categorías y búsqueda. |
| **Backend (Go)** | Lógica Central (`app.App`) | `server/app/app.go` | Pruebas unitarias sobre la orquestación y manipulación de bloques de datos y configuraciones centrales del espacio de trabajo. |
| **Backend (Go)** | Operaciones de Archivos | `server/files_test.go` | Verificación de funciones de lectura/escritura (`GetFileReader`, `SaveFile`) usando dobles de prueba para la interfaz `FileBackend`. |
| **Backend (Go)** | Miembros de Tablero | `server/boards_test.go` | Validación del método `AddMemberToBoard`, control de lógica de permisos, herencia de accesos y asignación de roles. |
| **Frontend (TSX)**| Componente `Workspace` | `webapp/src/workspace.tsx` | Verificación del ciclo de vida y la carga inicial coordinada de tableros, vistas y propiedades del espacio de trabajo. |
| **Frontend (TSX)**| Componente `ViewHeader` | `webapp/src/viewHeader.tsx` | Prueba de la lógica condicional que controla los filtros acumulativos, el ordenamiento dinámico y los agrupamientos según la vista activa. |
| **Frontend (TSX)**| Componente `CenterPanel` | `centerPanel.test.tsx` | Pruebas de renderizado de tarjetas e interacciones utilizando contenedores simulados (`DndProvider` e `IntlProvider`). |
| **Frontend (TSX)**| Componente `CardDetail` | `cardDetail.test.tsx` | Validación del estado interno del diálogo, flujo de comentarios, visualización de atributos personalizados y asincronía. |

### 4.2 Componentes Excluidos del Alcance
> ⚠️ **Nota de exclusión:** Todo elemento que requiera comunicación viva o infraestructura real queda fuera de este plan unitario y se delega a fases posteriores (Pruebas de Integración y End-to-End con Cypress).

* **Sincronización en tiempo real:** Eventos distribuidos a través de WebSockets (`ws.Server` y `WSClient`).
* **Persistencia física en BD:** Conexiones directas o transacciones reales sobre motores PostgreSQL, MySQL o instancias en producción de SQLite (se reemplazan con abstracciones sobre la interfaz `store.Store`).
* **Pruebas de interfaz de extremo a extremo (E2E):** Flujos de navegación realistas integrando cliente y servidor en un navegador vivo.
* **Pruebas no funcionales:** Evaluación de rendimiento bajo estrés, pruebas de carga concurrente, compatibilidad física entre navegadores (*cross-browser*) y análisis avanzados de vulnerabilidades de seguridad en la infraestructura de red.

---

## 5. Estrategia y Entorno Tecnológico

Las pruebas se ejecutarán de forma automatizada mediante scripts definidos en el entorno de desarrollo del repositorio forkeado.

### Plan de Pruebas Unitarias

#### 1. Introducción
El presente documento establece la planificación estratégica para la ejecución de pruebas unitarias en el sistema **Focalboard**, un gestor de tareas de código abierto basado en una arquitectura cliente-servidor. La finalidad principal de este plan es evaluar los componentes específicos del sistema mediante pruebas aisladas que validen el correcto funcionamiento de la lógica de negocio, garantizando la estabilidad del código base y la mitigación temprana de regresiones tanto en el backend (Go) como en el frontend (React con TypeScript).

La organización de los módulos seleccionados abarca desde la capa de la API REST del servidor y la lógica de aplicación central, hasta los componentes gráficos de la interfaz de usuario responsables de la gestión de tableros, tarjetas y flujos de trabajo locales. Las pruebas se ejecutarán utilizando el framework nativo de Go para el servidor y el entorno de Jest/jsdom para la aplicación web. Este plan corresponde formalmente al **Hito 1 del proyecto**, enfocándose de manera exclusiva en la planificación, el diseño estratégico de los casos de prueba, la delimitación de criterios de ingeniería y la estructuración del entorno técnico que soportará el sustento del trabajo del equipo de control de calidad (QA).

---

#### 2. Objetivo General
Documentar, estructurar y delimitar el plan de pruebas unitarias para el repositorio de Focalboard, estableciendo un marco metodológico e instruccional que permita validar el correcto funcionamiento y la estabilidad del software en sus módulos críticos, asegurando un umbral mínimo de cobertura de código y la correcta simulación de dependencias a través de componentes mock.

---

#### 3. Objetivos Específicos
* **Aislar y clasificar los módulos candidatos:** Identificar los componentes de mayor complejidad lógica y criticidad en Focalboard (tales como controladores de API, manejo de membresías, renderizado del panel central y filtros de vistas).
* **Definir el ecosistema tecnológico de pruebas:** Establecer las herramientas, frameworks, librerías de aserciones y utilidades de simulación (*mocking*) adecuadas para entornos Go y React/TypeScript.
* **Establecer métricas de aceptación de ingeniería:** Fijar condiciones estrictas de entrada y salida para el proceso de testing, incluyendo un estándar mínimo del 80% de cobertura (*code coverage*) en archivos seleccionados.
* **Secuenciar el flujo cronológico de ejecución:** Organizar los casos de prueba de manera lógica, priorizando los servicios base del backend antes de los componentes interactivos de la interfaz de usuario.
* **Estructurar el repositorio de evidencias:** Definir el mecanismo de recolección de logs, reportes automatizados y trazas del detector de condiciones de carrera (*race detector*) para auditar el avance del Sprint.

---

#### 4. Alcance General

El plan se enfoca estrictamente en la validación aislada de funciones, métodos y componentes individuales, abstrayendo cualquier interacción externa real mediante dobles de prueba.

##### 4.1 Componentes Incluidos en el Alcance

| Capa del Sistema | Módulo / Componente Candidato | Archivos / Rutas de Referencia | Descripción del Alcance de la Prueba |
| :--- | :--- | :--- | :--- |
| **Backend (Go)** | Capa de API REST (`api.API`) | `server/api/api.go` | Validación de enrutamiento de llamadas, control de formatos de petición/respuesta y códigos de estado HTTP para usuarios, categorías y búsqueda. |
| **Backend (Go)** | Lógica Central (`app.App`) | `server/app/app.go` | Pruebas unitarias sobre la orquestación y manipulación de bloques de datos y configuraciones centrales del espacio de trabajo. |
| **Backend (Go)** | Operaciones de Archivos | `server/files_test.go` | Verificación de funciones de lectura/escritura (`GetFileReader`, `SaveFile`) usando dobles de prueba para la interfaz `FileBackend`. |
| **Backend (Go)** | Miembros de Tablero | `server/boards_test.go` | Validación del método `AddMemberToBoard`, control de lógica de permisos, herencia de accesos y asignación de roles. |
| **Frontend (TSX)**| Componente `Workspace` | `webapp/src/workspace.tsx` | Verificación del ciclo de vida y la carga inicial coordinada de tableros, vistas y propiedades del espacio de trabajo. |
| **Frontend (TSX)**| Componente `ViewHeader` | `webapp/src/viewHeader.tsx` | Prueba de la lógica condicional que controla los filtros acumulativos, el ordenamiento dinámico y los agrupamientos según la vista activa. |
| **Frontend (TSX)**| Componente `CenterPanel` | `centerPanel.test.tsx` | Pruebas de renderizado de tarjetas e interacciones utilizando contenedores simulados (`DndProvider` e `IntlProvider`). |
| **Frontend (TSX)**| Componente `CardDetail` | `cardDetail.test.tsx` | Validación del estado interno del diálogo, flujo de comentarios, visualización de atributos personalizados y asincronía. |

##### 4.2 Componentes Excluidos del Alcance
> ⚠️ **Nota de exclusión:** Todo elemento que requiera comunicación viva o infraestructura real queda fuera de este plan unitario y se delega a fases posteriores (Pruebas de Integración y End-to-End con Cypress).

* **Sincronización en tiempo real:** Eventos distribuidos a través de WebSockets (`ws.Server` y `WSClient`).
* **Persistencia física en BD:** Conexiones directas o transacciones reales sobre motores PostgreSQL, MySQL o instancias en producción de SQLite (se reemplazan con abstracciones sobre la interfaz `store.Store`).
* **Pruebas de interfaz de extremo a extremo (E2E):** Flujos de navegación realistas integrando cliente y servidor en un navegador vivo.
* **Pruebas no funcionales:** Evaluación de rendimiento bajo estrés, pruebas de carga concurrente, compatibilidad física entre navegadores (*cross-browser*) y análisis avanzados de vulnerabilidades de seguridad en la infraestructura de red.

---

##### 5. Estrategia y Entorno Tecnológico

Las pruebas se ejecutarán de forma automatizada mediante scripts definidos en el entorno de desarrollo del repositorio forkeado.

### 5.1 Ecosistema de Herramientas de Testing




[Entorno de Pruebas Unitarias de Focalboard]
├── Backend (Go)
│    ├── Framework: Native 'testing' package
│    ├── Aserciones: Testify (assert/require)
│    └── Mocks: Gomock / Mock de store.Store
└── Frontend (React / TypeScript)
├── Framework Runner: Jest + @swc/jest (Transpilación)
├── Entorno: jsdom (DOM Virtual)
└── Utilidades: @testing-library/react & redux-mock-store

```

### 5.1 Comandos de Ejecución Técnica
* **Ejecución en Backend:** ```bash
    make server-test
    ```
    *Nota: Internamente invoca `go test` inyectando las banderas `-race` (detector de condiciones de carrera) y `-coverprofile` (recolección de cobertura).*
* **Ejecución en Frontend:**
    ```bash
    make webapp-test
    ```
    *Nota: Ejecuta el suite de pruebas configurado en Jest dentro de la carpeta `webapp/`, generando reportes basados en la configuración de `collectCoverage` en el `package.json`.*

---

## 6. Criterios de Ingeniería de Software

Para garantizar que el proceso de pruebas mantenga un estándar de calidad riguroso y auditable, se definen los siguientes criterios mínimos de aceptación:

### Criterios de Entrada
1.  **Entorno listo:** Estación de trabajo configurada con las versiones requeridas de Go 1.x, Node.js y npm.
2.  **Resolución de dependencias:** Descarga limpia de paquetes mediante `go mod download` para el servidor y ejecución exitosa de `make prebuild` seguido de `npm install` para la aplicación web.
3.  **Aislamiento de variables:** Configuración del entorno de pruebas del servidor mediante la bandera o variable `FOCALBOARD_UNIT_TESTING=1`.
4.  **Compilación limpia:** El código fuente del proyecto debe compilar en su totalidad sin errores sintácticos ni de tipado antes de lanzar los scripts de pruebas.

### Criterios de Salida
1.  **Cero fallos absolutos:** El 100% de los casos de prueba unitaria diseñados e implementados en `make server-test` y `make webapp-test` deben finalizar con estado exitoso (*PASSED*).
2.  **Cobertura de código de software regulatoria:** Los módulos y componentes catalogados como críticos en el alcance deben certificar una cobertura mínima de líneas de código del **80%**, verificada mediante los reportes automatizados de Jest y Go.
3.  **Higiene del código fuente:** Validación de directrices de estilo completada con éxito y sin advertencias críticas (`npm run check` para el frontend y `make server-lint` para el backend).
4.  **Trazabilidad de reportes:** Archivos de cobertura generados correctamente y guardados en el espacio de almacenamiento local del entorno de desarrollo para su posterior auditoría en los entregables del hito.

---

## Menú de Navegación del Proyecto

* [Inicio (Home)](#)
* [Alcance de las Pruebas](alcance-de-las-pruebas)
* [Casos de Prueba Propuestos](casos-de-prueba-propuestos)
* [Herramientas y Entorno de Pruebas](herramientas-y-entorno-de-pruebas)
* [Módulos Seleccionados](modulos-seleccionados)
* [Evidencias del Hito](evidencias-del-hito)

```