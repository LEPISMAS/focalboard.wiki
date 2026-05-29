# Plan de Pruebas Unitarias para Focalboard

## 1. Visión General

El presente documento define el plan de pruebas unitarias para el proyecto **Focalboard**, una plataforma de gestión colaborativa de proyectos basada en tableros, tarjetas y espacios de trabajo.

Focalboard cuenta con una arquitectura cliente-servidor compuesta principalmente por un backend desarrollado en **Go** y un frontend construido mediante **React y TypeScript**.

La planificación de pruebas unitarias tiene como finalidad establecer una estrategia organizada para validar componentes individuales del sistema, verificando su comportamiento de manera aislada y reduciendo la aparición de defectos durante las siguientes etapas del desarrollo.

Este documento corresponde al **Primer Hito del proyecto**, por lo cual está orientado a la planificación del proceso de pruebas, definición metodológica y selección de herramientas.

---

## 2. Objetivos de las pruebas unitarias

### Objetivo general

Establecer un plan estructurado de pruebas unitarias para Focalboard que permita definir la metodología, herramientas y organización necesarias para validar los componentes principales del sistema.

---

### Objetivos específicos

- Analizar la arquitectura del sistema para identificar los componentes relevantes dentro del proceso de pruebas unitarias.

- Definir una estrategia de pruebas adecuada para una aplicación basada en backend y frontend independientes.

- Seleccionar herramientas compatibles con las tecnologías utilizadas por Focalboard.

- Organizar el proceso de validación considerando módulos principales del sistema.

- Establecer una metodología que permita realizar pruebas aisladas, repetibles y mantenibles.

- Facilitar la detección temprana de defectos durante el ciclo de desarrollo del software.

- Generar una documentación organizada que sirva como referencia para las siguientes etapas del proyecto.

---

## 3. Arquitectura considerada para las pruebas

Debido a la estructura del proyecto, la planificación de pruebas se divide considerando las principales capas que conforman Focalboard.

---

### 3.1 Backend - Go

El backend contiene la lógica principal del sistema, servicios internos y comunicación con los datos.

Las pruebas unitarias estarán orientadas a componentes relacionados con:

- Modelos y estructuras principales del sistema.
- Servicios internos.
- Lógica de negocio.
- Gestión de tableros.
- Gestión de tarjetas.
- Administración de usuarios y permisos.
- Comunicación mediante API REST.

El objetivo dentro del backend es validar unidades específicas del código evitando dependencias externas innecesarias.

---

### 3.2 Frontend - React y TypeScript

El frontend representa la interacción entre el usuario y el sistema.

El proceso de pruebas considera componentes relacionados con:

- Componentes visuales reutilizables.
- Manejo de estados.
- Renderizado de interfaces.
- Interacción con vistas principales.
- Validación del comportamiento esperado de elementos de usuario.

El objetivo es asegurar que los componentes funcionen correctamente de manera independiente.

---

## 4. Metodología de realización

El proceso de pruebas unitarias seguirá una metodología incremental organizada en diferentes etapas.

---

### 4.1 Análisis del sistema

Inicialmente se realizará un estudio de la arquitectura del proyecto para comprender:

- Organización del código fuente.
- Separación de responsabilidades.
- Dependencias existentes.
- Funcionamiento de los módulos principales.

Este análisis permitirá seleccionar adecuadamente las unidades consideradas dentro del proceso de testing.

---

### 4.2 Selección de componentes

Los componentes serán seleccionados tomando en cuenta:

- Importancia dentro del funcionamiento del producto.
- Complejidad de la lógica implementada.
- Impacto sobre funcionalidades principales.
- Independencia respecto a otros módulos.

La finalidad es priorizar aquellas partes donde las pruebas unitarias generen mayor valor.

---

### 4.3 Aislamiento de unidades

Las pruebas unitarias estarán enfocadas en evaluar componentes individuales sin depender directamente de otros elementos del sistema.

Para conseguir este aislamiento se utilizarán mecanismos como:

- Simulación de dependencias.
- Uso de datos controlados.
- Separación entre lógica evaluada y servicios externos.

---

### 4.4 Automatización del proceso

El enfoque estará orientado hacia pruebas automatizadas que puedan ejecutarse de manera repetitiva durante el ciclo de desarrollo.

Esto permitirá:

- Detectar errores tempranamente.
- Facilitar cambios futuros.
- Reducir problemas durante mantenimiento.
- Incrementar la estabilidad del sistema.

---

## 5. Herramientas seleccionadas

La selección de herramientas se realizó considerando las tecnologías utilizadas por Focalboard.

---

### 5.1 Herramientas Backend

#### Go Testing Package

Framework de pruebas incorporado dentro del lenguaje **Go**.

Permite construir pruebas unitarias para funciones, métodos y componentes internos del backend manteniendo compatibilidad directa con el proyecto.

---

#### Testify

Biblioteca utilizada como complemento del sistema de pruebas de Go.

Proporciona mecanismos de validación mediante aserciones, permitiendo crear pruebas más organizadas, expresivas y mantenibles.

---

#### Gomock

Herramienta utilizada para generar simulaciones de interfaces y dependencias.

Su objetivo es facilitar el aislamiento de componentes durante las pruebas unitarias.

---

### 5.2 Herramientas Frontend

#### Jest

Framework utilizado dentro del ecosistema JavaScript y TypeScript para la creación y organización de pruebas unitarias.

Permite validar lógica asociada a componentes del frontend.

---

#### React Testing Library

Biblioteca orientada a validar componentes desarrollados en React considerando principalmente el comportamiento observado por el usuario.

Favorece pruebas enfocadas en funcionalidad antes que en detalles internos de implementación.

---

#### jsdom

Herramienta que permite simular un entorno de navegador dentro de un ambiente de pruebas.

Esto facilita evaluar componentes web sin requerir un navegador real.

---

## 6. Organización del proceso de pruebas

La organización del proceso seguirá un flujo progresivo durante el desarrollo del proyecto.

---

### Fase 1: Planificación

Actividades consideradas durante el primer hito:

- Investigación del producto seleccionado.
- Análisis inicial del repositorio.
- Identificación de tecnologías utilizadas.
- Definición del enfoque de pruebas.
- Elaboración de documentación técnica.

---

### Fase 2: Preparación técnica

Actividades consideradas para etapas posteriores:

- Configuración del entorno de pruebas.
- Preparación de herramientas seleccionadas.
- Organización de módulos.
- Revisión de dependencias.

---

### Fase 3: Aplicación progresiva

Una vez definido el entorno, el proceso continuará con la implementación progresiva siguiendo la estrategia establecida.

---

## 7. Buenas prácticas consideradas

Durante el proceso de pruebas unitarias se considerarán los siguientes principios:

- Mantener independencia entre pruebas.
- Evitar dependencias innecesarias.
- Utilizar una estructura organizada.
- Mantener nombres claros y descriptivos.
- Documentar los cambios realizados.
- Adaptar las pruebas conforme evolucione el sistema.

---

## 8. Gestión y documentación

Para mantener una correcta organización del proyecto se utilizarán diferentes herramientas colaborativas.

---

### GitHub

Repositorio principal utilizado para almacenar:

- Código fuente del proyecto.
- Documentación técnica.
- Historial de cambios realizados.

---

### GitHub Projects

Herramienta utilizada para organizar actividades mediante un tablero basado en metodología Kanban/Scrum.

Permitirá visualizar el avance del proyecto y distribuir responsabilidades dentro del equipo.

---

### GitHub Wiki

Espacio utilizado para centralizar la documentación del proceso de pruebas.

Contendrá información relacionada con:

- Planificación.
- Alcance definido.
- Herramientas seleccionadas.
- Estrategia aplicada.
- Organización del proyecto.

---

## 9. Conclusión

El plan de pruebas unitarias establece una base organizada para asegurar la calidad del sistema **Focalboard**.

La definición de objetivos, metodología, herramientas y estrategia permitirá que las siguientes etapas del proyecto puedan desarrollarse siguiendo un proceso estructurado y alineado con las características técnicas del software.

La planificación realizada durante este primer hito permitirá mejorar la mantenibilidad del proyecto, facilitar la detección temprana de defectos y contribuir al desarrollo de un producto más confiable.