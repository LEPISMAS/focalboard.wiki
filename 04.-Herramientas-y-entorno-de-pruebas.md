# Herramientas y entorno de pruebas

## 1. Descripción general

El proceso de pruebas unitarias requiere un conjunto de herramientas que permitan validar componentes individuales del sistema de manera controlada y repetible.

Debido a que Focalboard está compuesto por una arquitectura cliente-servidor, el entorno de pruebas considera tecnologías orientadas tanto al backend desarrollado en Go como al frontend desarrollado en React con TypeScript.

Las herramientas seleccionadas permitirán apoyar las actividades de validación previstas para los siguientes sprints del proyecto.

---

## 2. Herramientas para el Backend

### Go Testing Package

Corresponde al framework de pruebas incluido de forma nativa en el lenguaje Go.

Su utilización permite organizar y ejecutar pruebas unitarias sobre funciones, métodos y componentes internos del servidor.

### Testify

Es una biblioteca complementaria utilizada para simplificar la validación de resultados esperados mediante mecanismos de aserción.

Su integración facilita la construcción y mantenimiento de pruebas unitarias más legibles y estructuradas.

### Mocks y dobles de prueba

Los dobles de prueba permiten simular dependencias externas y aislar los componentes que serán evaluados durante el proceso de testing.

Su utilización contribuye a reducir la dependencia de servicios reales durante la ejecución de pruebas unitarias.

---

## 3. Herramientas para el Frontend

### Jest

Es el framework principal utilizado para la ejecución de pruebas unitarias en aplicaciones desarrolladas con JavaScript y TypeScript.

Permite organizar suites de prueba y validar el comportamiento de componentes individuales de la interfaz de usuario.

### Testing Library

Proporciona utilidades orientadas a la validación de componentes React desde la perspectiva de interacción del usuario.

Su enfoque facilita la comprobación del comportamiento esperado de los elementos visuales del sistema.

### jsdom

Permite simular un entorno de navegador dentro del proceso de pruebas.

Gracias a esta herramienta es posible evaluar componentes web sin necesidad de utilizar un navegador real.

---

## 4. Herramientas de apoyo al proyecto

### Git

Sistema de control de versiones utilizado para gestionar los cambios realizados durante el desarrollo del proyecto.

### GitHub

Plataforma utilizada para alojar el repositorio, coordinar actividades del equipo y centralizar la documentación del proyecto.

### GitHub Wiki

Herramienta empleada para documentar el plan de pruebas unitarias y los entregables relacionados con el aseguramiento de la calidad.

### GitHub Projects

Utilizado para la organización y seguimiento de tareas mediante tableros de trabajo basados en metodologías ágiles.

---

## 5. Entorno de trabajo

El entorno de pruebas estará compuesto por las tecnologías utilizadas en el desarrollo del sistema, permitiendo mantener coherencia entre el proceso de implementación y las actividades de validación.

### Backend

- Lenguaje Go.
- Arquitectura cliente-servidor.
- Servicios asociados a la lógica de negocio.

### Frontend

- React.
- TypeScript.
- Componentes de interfaz de usuario.
- Gestión de estados y vistas.

---

## 6. Importancia del entorno de pruebas

La correcta selección de herramientas y tecnologías proporciona una base sólida para la ejecución de pruebas unitarias durante las siguientes etapas del proyecto.

Además, permite estandarizar el proceso de validación, facilitar el mantenimiento de las pruebas y mejorar la calidad general del software desarrollado.