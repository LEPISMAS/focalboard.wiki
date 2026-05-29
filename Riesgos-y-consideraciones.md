# Riesgos y consideraciones

## 1. Descripción general

Todo proceso de pruebas unitarias puede verse afectado por factores técnicos, organizativos y de planificación que dificulten la correcta ejecución de las actividades previstas.

La identificación temprana de riesgos permite anticipar posibles inconvenientes y establecer medidas preventivas que contribuyan al cumplimiento de los objetivos del proyecto.

---

## 2. Riesgos identificados

### Complejidad de la arquitectura del sistema

Focalboard es un sistema compuesto por múltiples módulos interconectados entre sí, lo que puede dificultar la identificación y aislamiento de componentes adecuados para pruebas unitarias.

**Impacto:** Medio

**Medida preventiva:**

- Realizar un análisis previo de la arquitectura.
- Priorizar módulos claramente delimitados.
- Documentar dependencias relevantes.

---

### Dependencias externas

Algunos componentes pueden depender de servicios, configuraciones o recursos externos que dificulten la validación aislada de funcionalidades.

**Impacto:** Alto

**Medida preventiva:**

- Utilizar mecanismos de simulación.
- Emplear dobles de prueba cuando sea necesario.
- Mantener el aislamiento de los componentes evaluados.

---

### Curva de aprendizaje de herramientas

La utilización de herramientas de testing puede requerir tiempo adicional de estudio y adaptación por parte de los integrantes del equipo.

**Impacto:** Medio

**Medida preventiva:**

- Revisar documentación oficial.
- Analizar ejemplos existentes en el repositorio.
- Compartir conocimiento dentro del equipo.

---

### Cambios en el repositorio

Durante el desarrollo del proyecto pueden producirse modificaciones en la estructura del código o en los componentes seleccionados inicialmente.

**Impacto:** Medio

**Medida preventiva:**

- Mantener actualizada la documentación.
- Revisar periódicamente los módulos priorizados.
- Ajustar la planificación cuando sea necesario.

---

### Limitaciones de tiempo

El cronograma académico puede restringir el tiempo disponible para actividades de análisis, implementación y documentación.

**Impacto:** Alto

**Medida preventiva:**

- Priorizar módulos críticos.
- Distribuir responsabilidades de forma equilibrada.
- Realizar seguimiento continuo del avance.

---

## 3. Consideraciones para el proceso de pruebas

Durante la planificación y ejecución de las pruebas unitarias se considerarán los siguientes aspectos:

- Mantener la independencia entre las pruebas.
- Evitar dependencias innecesarias entre componentes evaluados.
- Documentar adecuadamente los módulos seleccionados.
- Utilizar herramientas compatibles con las tecnologías del sistema.
- Mantener consistencia entre la documentación y el repositorio.

---

## 4. Seguimiento de riesgos

Los riesgos identificados serán revisados periódicamente durante el desarrollo del proyecto.

En caso de detectarse nuevas situaciones que puedan afectar el proceso de pruebas unitarias, estas serán incorporadas a la documentación y evaluadas por el equipo para determinar las acciones correspondientes.

---

## 5. Conclusión

La gestión de riesgos constituye una actividad fundamental dentro de la planificación de pruebas unitarias, ya que permite anticipar dificultades potenciales y mejorar la capacidad de respuesta del equipo frente a situaciones que puedan afectar la calidad del proceso de testing.

La identificación temprana de estos riesgos contribuirá a desarrollar un proceso de validación más organizado y eficiente.