# Plan de Pruebas Unitarias

## 1. Introducción

El presente documento establece la planificación estratégica para la ejecución de pruebas unitarias en el sistema Focalboard, un gestor de tareas de código abierto basado en una arquitectura cliente-servidor. La finalidad principal de este plan es evaluar los componentes específicos del sistema mediante pruebas aisladas que validen el correcto funcionamiento de la lógica de negocio, garantizando la estabilidad del código base y la mitigación temprana de regresiones tanto en el backend desarrollado en Go como en el frontend desarrollado en React con TypeScript.

La organización de los módulos seleccionados abarca desde la capa de la API REST del servidor y la lógica de aplicación central, hasta los componentes gráficos de la interfaz de usuario responsables de la gestión de tableros, tarjetas y flujos de trabajo locales. Las pruebas se ejecutarán utilizando el framework nativo de Go para el servidor y el entorno de Jest con jsdom para la aplicación web.

Este plan corresponde formalmente al Hito 1 del proyecto y se enfoca exclusivamente en la planificación, el diseño estratégico de los casos de prueba, la delimitación de criterios de ingeniería y la estructuración del entorno técnico que soportará el trabajo del equipo de control de calidad.

---

## 2. Objetivo General

Documentar, estructurar y delimitar el plan de pruebas unitarias para el repositorio de Focalboard, estableciendo un marco metodológico que permita validar el correcto funcionamiento y la estabilidad del software en sus módulos críticos, asegurando un umbral mínimo de cobertura de código y la correcta simulación de dependencias mediante componentes mock.

---

## 3. Objetivos Específicos

- Identificar los componentes de mayor complejidad lógica y criticidad en Focalboard, incluyendo controladores de API, manejo de membresías, renderizado del panel central y filtros de vistas.

- Establecer las herramientas, frameworks, librerías de aserciones y utilidades de simulación adecuadas para entornos Go y React con TypeScript.

- Definir criterios estrictos de entrada y salida para el proceso de testing, incluyendo una cobertura mínima del 80 % en los archivos seleccionados.

- Organizar el flujo de ejecución de pruebas priorizando los servicios principales del backend antes de los componentes interactivos del frontend.

- Definir el mecanismo de recolección de logs, reportes automatizados y trazas del detector de condiciones de carrera para auditar el avance del proyecto.

---

## 4. Alcance General

El plan se enfoca estrictamente en la validación aislada de funciones, métodos y componentes individuales, abstrayendo cualquier interacción externa real mediante dobles de prueba.

### 4.1 Componentes Incluidos en el Alcance

| Capa del Sistema | Módulo o Componente | Archivo o Ruta | Descripción del Alcance |
| :--- | :--- | :--- | :--- |
| Backend (Go) | API REST (`api.API`) | `server/api/api.go` | Validación de enrutamiento de llamadas, control de formatos de petición y códigos de estado HTTP. |
| Backend (Go) | Lógica Central (`app.App`) | `server/app/app.go` | Verificación de la orquestación y manipulación de datos centrales del sistema. |
| Backend (Go) | Operaciones de Archivos | `server/files_test.go` | Pruebas de lectura y escritura utilizando dobles de prueba sobre `FileBackend`. |
| Backend (Go) | Miembros de Tablero | `server/boards_test.go` | Validación de permisos, accesos y asignación de roles mediante `AddMemberToBoard`. |
| Frontend (TSX) | Workspace | `webapp/src/workspace.tsx` | Verificación de la carga inicial de tableros, vistas y propiedades. |
| Frontend (TSX) | ViewHeader | `webapp/src/viewHeader.tsx` | Validación de filtros, ordenamientos y agrupamientos dinámicos. |
| Frontend (TSX) | CenterPanel | `centerPanel.test.tsx` | Renderizado de tarjetas e interacciones mediante contenedores simulados. |
| Frontend (TSX) | CardDetail | `cardDetail.test.tsx` | Validación del flujo de comentarios, atributos personalizados y asincronía. |

### 4.2 Componentes Excluidos del Alcance

Los siguientes elementos no forman parte del alcance de este plan debido a que requieren integración con infraestructura real o corresponden a fases posteriores del proyecto:

- Sincronización en tiempo real mediante WebSockets.
- Persistencia física sobre motores PostgreSQL, MySQL o SQLite en producción.
- Pruebas End-to-End integrando cliente y servidor en un navegador real.
- Evaluaciones de rendimiento, pruebas de carga y pruebas de seguridad de infraestructura.
- Compatibilidad avanzada entre navegadores.

---

## 5. Estrategia y Entorno Tecnológico

Las pruebas se ejecutarán de manera automatizada utilizando scripts definidos dentro del entorno de desarrollo del repositorio forkeado.

### 5.1 Ecosistema de Herramientas de Testing

```text
[Entorno de Pruebas Unitarias de Focalboard]

├── Backend (Go)
│   ├── Framework: Native testing package
│   ├── Aserciones: Testify
│   └── Mocks: Gomock / Mock de store.Store
│
└── Frontend (React / TypeScript)
    ├── Framework Runner: Jest + @swc/jest
    ├── Entorno: jsdom
    └── Utilidades: @testing-library/react y redux-mock-store
```

### 5.2 Comandos de Ejecución Técnica

#### Ejecución de pruebas en Backend

```bash
make server-test
```

Este comando ejecuta las pruebas unitarias del backend utilizando `go test`, incluyendo las banderas `-race` para detección de condiciones de carrera y `-coverprofile` para generación de cobertura.

#### Ejecución de pruebas en Frontend

```bash
make webapp-test
```

Este comando ejecuta la suite de pruebas configurada en Jest dentro de la carpeta `webapp`, generando reportes automáticos de cobertura.

---

## 6. Criterios de Ingeniería de Software

Con el objetivo de garantizar un proceso de pruebas consistente, verificable y auditable, se establecen los siguientes criterios mínimos.

### 6.1 Criterios de Entrada

1. El entorno de desarrollo debe contar con las versiones requeridas de Go, Node.js y npm.

2. Las dependencias del proyecto deben descargarse correctamente mediante `go mod download`, `make prebuild` y `npm install`.

3. El entorno de pruebas debe configurarse mediante la variable `FOCALBOARD_UNIT_TESTING=1`.

4. El proyecto debe compilar completamente sin errores sintácticos ni problemas de tipado antes de ejecutar las pruebas.

### 6.2 Criterios de Salida

1. Todas las pruebas unitarias deben finalizar exitosamente sin fallos.

2. Los módulos críticos definidos en el alcance deben alcanzar una cobertura mínima del 80 %.

3. Las validaciones de calidad y estilo deben ejecutarse correctamente mediante `npm run check` y `make server-lint`.

4. Los reportes de cobertura y evidencias generadas deben almacenarse correctamente para futuras auditorías.

---

## 7. Menú de Navegación del Proyecto

- [Introducción](#1-introducción)
- [Objetivo General](#2-objetivo-general)
- [Objetivos Específicos](#3-objetivos-específicos)
- [Alcance General](#4-alcance-general)
- [Estrategia y Entorno Tecnológico](#5-estrategia-y-entorno-tecnológico)
- [Criterios de Ingeniería de Software](#6-criterios-de-ingeniería-de-software)

---