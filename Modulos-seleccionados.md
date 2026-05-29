# Módulos seleccionados

## 1. Descripción general

Para la planificación de las pruebas unitarias se han identificado los módulos más relevantes de Focalboard, considerando su importancia dentro de la lógica de negocio, la interacción con los usuarios y el funcionamiento general del sistema.

La selección de estos módulos permitirá enfocar los esfuerzos de validación sobre componentes críticos, facilitando la detección temprana de defectos y la verificación del correcto comportamiento del software.

---

## 2. Módulos seleccionados del Backend

### API REST

Este módulo es responsable de gestionar las solicitudes y respuestas intercambiadas entre el cliente y el servidor.

Su importancia radica en que constituye el principal punto de acceso a las funcionalidades del sistema.

### Lógica principal de aplicación

Contiene las reglas de negocio y los procesos centrales que permiten el funcionamiento de Focalboard.

Este módulo coordina las operaciones relacionadas con tableros, tarjetas y usuarios.

### Gestión de tableros

Permite la creación, modificación y administración de tableros de trabajo.

Representa uno de los componentes fundamentales del sistema debido a que organiza la información utilizada por los usuarios.

### Gestión de tarjetas

Administra las operaciones relacionadas con la creación, edición y seguimiento de tareas dentro de los tableros.

Su correcto funcionamiento es esencial para la gestión del trabajo colaborativo.

### Gestión de miembros y permisos

Controla la asignación de usuarios, roles y permisos dentro de los espacios de trabajo.

Este módulo resulta importante para garantizar una adecuada administración de accesos y responsabilidades.

---

## 3. Módulos seleccionados del Frontend

### Workspace

Corresponde al espacio principal de trabajo donde los usuarios interactúan con tableros, vistas y elementos de gestión.

### Panel central

Permite visualizar y organizar la información principal del sistema mediante tarjetas y listas de trabajo.

### Vistas y filtros

Facilitan la organización, agrupación y búsqueda de información dentro de los tableros.

Su correcta operación mejora la experiencia de navegación y gestión de tareas.

### Detalle de tarjetas

Permite visualizar y administrar información específica asociada a cada tarjeta, incluyendo atributos, comentarios y actividades relacionadas.

---

## 4. Justificación de la selección

Los módulos seleccionados representan componentes centrales para el funcionamiento de Focalboard, ya que concentran gran parte de la lógica de negocio y de la interacción entre el usuario y el sistema.

La validación de estos componentes mediante pruebas unitarias permitirá reducir el riesgo de defectos en funcionalidades críticas y establecer una base sólida para futuras actividades de aseguramiento de la calidad.

---

## 5. Priorización inicial

| Prioridad | Módulo |
|------------|------------|
| Alta | Gestión de tableros |
| Alta | Gestión de tarjetas |
| Alta | API REST |
| Media | Gestión de miembros y permisos |
| Media | Workspace |
| Media | Panel central |
| Media | Vistas y filtros |
| Baja | Componentes visuales secundarios |

La priorización podrá actualizarse conforme avance el análisis técnico del repositorio y se identifiquen nuevos componentes relevantes para el proceso de pruebas.