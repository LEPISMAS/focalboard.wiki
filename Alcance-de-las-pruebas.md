# Alcance de las pruebas

## 1. Descripción general

El alcance del presente plan se limita a la planificación de pruebas unitarias sobre componentes individuales del sistema Focalboard. Estas pruebas estarán orientadas a validar el comportamiento interno de funciones, métodos y componentes de manera aislada, sin depender de servicios externos reales ni de flujos completos de integración.

La finalidad es identificar las áreas del sistema que serán consideradas dentro del proceso de validación durante las siguientes etapas del proyecto.

---

## 2. Componentes incluidos

Las pruebas unitarias se enfocarán en los siguientes módulos y áreas funcionales.

### Backend

- API REST.
- Lógica principal de aplicación.
- Gestión de tableros.
- Gestión de tarjetas.
- Gestión de miembros y permisos.
- Procesamiento interno de datos.

### Frontend

- Componentes React principales.
- Panel de trabajo.
- Vistas de tableros.
- Filtros y mecanismos de visualización.
- Componentes asociados a la interacción del usuario.

---

## 3. Componentes excluidos

Los siguientes elementos no forman parte del alcance del presente plan.

- Pruebas de integración entre frontend y backend.
- Pruebas end-to-end.
- Pruebas de rendimiento.
- Pruebas de carga.
- Pruebas de seguridad.
- Compatibilidad avanzada entre navegadores.
- Infraestructura de despliegue.
- Bases de datos en entornos de producción.
- Servicios externos reales.

---

## 4. Justificación del alcance

La delimitación del alcance permite concentrar los esfuerzos de validación en componentes individuales del sistema, facilitando la detección temprana de defectos y la verificación aislada de funcionalidades críticas.

Esta estrategia resulta adecuada para el Primer Hito, ya que permite establecer una base organizada para el desarrollo progresivo de actividades de aseguramiento de la calidad durante los siguientes sprints.