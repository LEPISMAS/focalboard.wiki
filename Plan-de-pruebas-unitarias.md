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

## 3. Metodología de realización de pruebas unitarias

La metodología definida busca organizar el proceso de pruebas mediante etapas progresivas que permitan mantener control sobre las actividades realizadas.

---

### 3.1 Análisis del sistema

Inicialmente se realizará un estudio de la arquitectura de Focalboard considerando:

- Organización del código fuente.
- Tecnologías utilizadas.
- Separación de responsabilidades.
- Componentes principales del sistema.

El análisis permitirá identificar unidades independientes adecuadas para pruebas.

---

### 3.2 Selección de componentes

Los componentes serán seleccionados considerando:

- Importancia dentro del funcionamiento del sistema.
- Complejidad de la lógica implementada.
- Impacto dentro del producto.
- Capacidad de ser evaluados de manera aislada.

---

### 3.3 Aislamiento de unidades

Las pruebas unitarias estarán enfocadas en evaluar componentes individuales sin depender directamente de otros elementos.

Para ello se utilizarán:

- Simulación de dependencias.
- Objetos Mock.
- Datos controlados.
- Separación de responsabilidades.

Esto permite validar únicamente el comportamiento de la unidad evaluada.

---

### 3.4 Automatización

El proceso estará orientado a pruebas automatizadas que puedan ejecutarse repetidamente durante el desarrollo.

La automatización permitirá:

- Detectar defectos tempranamente.
- Reducir validaciones manuales repetitivas.
- Mantener estabilidad ante cambios futuros.

---

## 4. Estrategia de pruebas unitarias

La estrategia definida está orientada a validar pequeñas unidades funcionales del sistema mediante un proceso controlado.

Flujo considerado:

```text
Análisis del componente
          ↓
Preparación del entorno
          ↓
Aislamiento de dependencias
          ↓
Preparación de datos controlados
          ↓
Ejecución automatizada
          ↓
Evaluación del comportamiento
```

Principios aplicados:

- Independencia entre pruebas.
- Ejecución repetible.
- Bajo acoplamiento.
- Organización modular.
- Facilidad de mantenimiento.

---

## 5. Herramientas seleccionadas

Las herramientas fueron seleccionadas tomando como referencia las tecnologías utilizadas por Focalboard.

---

### 5.1 Backend

| Herramienta | Uso |
|---|---|
| Go Testing Package | Framework nativo de Go para creación y ejecución de pruebas unitarias |
| Testify | Librería para mejorar validaciones mediante aserciones |
| Gomock | Creación de objetos simulados para aislar dependencias |

Estas herramientas permiten validar funciones y componentes internos del backend sin depender de servicios externos.

---

### 5.2 Frontend

| Herramienta | Uso |
|---|---|
| Jest | Framework para pruebas unitarias en JavaScript y TypeScript |
| React Testing Library | Validación del comportamiento de componentes React |
| jsdom | Simulación de un navegador dentro del entorno de pruebas |

Estas herramientas permiten evaluar componentes visuales manteniendo independencia respecto a la ejecución completa del sistema.

---

### 5.3 Gestión del proyecto

| Herramienta | Uso |
|---|---|
| GitHub | Control de versiones y repositorio del proyecto |
| GitHub Projects | Organización mediante tablero Kanban/Scrum |
| GitHub Wiki | Documentación del plan de pruebas |

---

## 6. Ambiente de pruebas

El proceso de pruebas unitarias será desarrollado inicialmente dentro de un entorno local controlado.

La elección de este ambiente permite:

- Controlar versiones de herramientas.
- Administrar dependencias.
- Ejecutar pruebas durante el desarrollo.
- Facilitar la depuración de errores.

---

### 6.1 Máquina utilizada para pruebas

El entorno definido corresponde a una estación de trabajo local preparada para la instalación del proyecto, configuración de dependencias y ejecución de herramientas de testing.

| Elemento | Especificación |
|---|---|
| Tipo de entorno | Local |
| Sistema operativo | Windows 11 |
| Arquitectura | 64 bits |
| Procesador | AMD Ryzen 5 5600 |
| Memoria RAM | 16 GB DDR4 |
| Tarjeta gráfica | NVIDIA GeForce RTX 4060 |
| Almacenamiento | SSD M.2 de 1 TB |

Este ambiente proporciona los recursos necesarios para ejecutar pruebas unitarias tanto en backend como frontend.

---

### 6.2 Entorno Backend

| Elemento | Tecnología |
|---|---|
| Lenguaje | Go |
| Framework de pruebas | Go Testing Package |
| Librerías adicionales | Testify, Gomock |

---

### 6.3 Entorno Frontend

| Elemento | Tecnología |
|---|---|
| Entorno JavaScript | Node.js |
| Gestor de paquetes | npm |
| Framework Frontend | React |
| Lenguaje | TypeScript |
| Testing | Jest |
| Component Testing | React Testing Library |

---

### 6.4 Navegadores considerados

Aunque las pruebas unitarias no dependen directamente de un navegador completo, se consideran navegadores para validaciones durante desarrollo.

| Navegador | Uso |
|---|---|
| Google Chrome | Validación principal durante desarrollo |
| Microsoft Edge | Validación secundaria basada en Chromium |

---

## 7. Organización del proceso

La planificación del proceso se divide en fases:

### Fase 1: Planificación

- Análisis del producto.
- Revisión tecnológica.
- Selección de herramientas.
- Documentación inicial.

### Fase 2: Preparación

- Configuración del entorno.
- Instalación de dependencias.
- Organización de módulos.

### Fase 3: Implementación progresiva

- Desarrollo de pruebas unitarias.
- Automatización.
- Mantenimiento continuo.

---

## 8. Buenas prácticas consideradas

Durante el proceso se consideran principios fundamentales de pruebas unitarias:

- Cada prueba debe validar una única responsabilidad.
- Las pruebas deben ser independientes.
- Deben poder repetirse obteniendo resultados consistentes.
- No deben depender de servicios externos.
- Deben mantenerse actualizadas junto con el código fuente.

---

## 9. Glosario

| Término | Descripción |
|---|---|
| Prueba unitaria | Validación enfocada en comprobar una unidad específica de código de manera aislada |
| Unidad de software | Función, método, clase o componente que puede evaluarse individualmente |
| Mock | Objeto utilizado para simular una dependencia real durante una prueba |
| Assertion | Comparación entre un resultado obtenido y uno esperado |
| Backend | Parte del sistema encargada de lógica y procesamiento |
| Frontend | Capa encargada de la interacción visual con el usuario |
| Framework de pruebas | Herramienta utilizada para crear y ejecutar pruebas |
| Automatización | Ejecución de pruebas mediante herramientas sin intervención manual constante |
| Cobertura de código | Métrica que representa qué partes del código son consideradas por pruebas |
| Test Suite | Conjunto organizado de pruebas relacionadas |

---

## 10. Conclusión

El Plan de Pruebas Unitarias para Focalboard establece una estructura organizada para realizar validaciones sobre unidades individuales del sistema.

La definición de metodología, estrategia, herramientas y ambiente permite preparar un proceso de pruebas alineado con la arquitectura real del producto.

Este enfoque facilita la detección temprana de defectos, mejora la mantenibilidad del software y proporciona una base sólida para las siguientes etapas del proyecto.able.