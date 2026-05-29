# Arquitectura técnica del plan de pruebas unitarias

## 1. Descripción general

El presente documento complementa el Plan de Pruebas Unitarias de **Focalboard**, proporcionando una visión técnica sobre la forma en que las pruebas serán estructuradas considerando la arquitectura interna del sistema.

Mientras el plan principal define los objetivos, metodología y herramientas generales, esta sección describe cómo dichas pruebas pueden organizarse técnicamente sobre los diferentes componentes del producto.

Focalboard utiliza una arquitectura cliente-servidor conformada principalmente por:

- Backend desarrollado en **Go**.
- Frontend construido mediante **React y TypeScript**.
- Comunicación entre capas mediante servicios internos y API REST.
- Gestión de información basada en modelos y estructuras de datos.

La finalidad de esta arquitectura de pruebas es establecer un proceso de validación:

- Modular.
- Independiente.
- Automatizable.
- Escalable.
- Fácil de mantener durante la evolución del software.

---

## 2. Arquitectura general considerada

El diseño del proceso de pruebas unitarias se basa en la separación de responsabilidades existente dentro de Focalboard.

La estructura considerada se divide principalmente en dos grandes capas:

### Backend

Encargado de administrar:

- Lógica de negocio.
- Servicios internos.
- Procesamiento de información.
- Gestión de datos.
- Reglas principales del sistema.

### Frontend

Encargado de administrar:

- Componentes visuales.
- Interacción del usuario.
- Representación de información.
- Gestión del estado de la aplicación.

Esta separación permite definir pruebas unitarias enfocadas en validar unidades específicas sin depender del funcionamiento completo del sistema.

---

## 3. Arquitectura técnica Backend

El backend representa la capa encargada de procesar la lógica principal del sistema.

Para esta capa se consideran las siguientes herramientas:

- Go Testing Package.
- Testify.
- Gomock.

Estas herramientas permiten construir pruebas unitarias automatizadas, utilizar aserciones y simular dependencias externas cuando sea necesario.

---

### 3.1 Capa de modelos

La capa de modelos contiene las entidades principales utilizadas por Focalboard.

El objetivo dentro de esta capa es comprobar:

- Correcta creación de estructuras.
- Manipulación adecuada de información.
- Consistencia de datos.
- Validación de reglas asociadas a entidades.

---

### Block

Los bloques representan una estructura fundamental dentro de Focalboard, utilizados para construir tableros, tarjetas y diferentes elementos internos del sistema.

La validación de este componente permite verificar la correcta administración de identificadores, relaciones y metadatos.

#### TestGenerateBlockIDs

Propósito técnico:

Validar el proceso de generación y actualización de identificadores internos utilizados por los bloques.

Aspectos considerados:

- Generación de identificadores únicos.
- Actualización de referencias internas.
- Relación entre elementos principales y secundarios.
- Mantenimiento de estructuras relacionadas.
- Conservación de consistencia entre bloques.

---

#### TestStampModificationMetadata

Propósito técnico:

Comprobar la actualización correcta de información relacionada con modificaciones realizadas sobre un bloque.

Aspectos considerados:

- Registro del usuario asociado al cambio.
- Actualización temporal del elemento.
- Manejo de metadatos.
- Conservación de información existente.

---

### Card

Las tarjetas representan la unidad principal de trabajo dentro de Focalboard, almacenando información, tareas y propiedades configurables.

La validación de este componente busca asegurar la correcta administración de datos relacionados con una tarjeta.

#### TestCardCreation

Propósito técnico:

Validar el proceso de creación de tarjetas.

Aspectos considerados:

- Inicialización correcta de información.
- Manejo de valores iniciales.
- Asociación con estructuras correspondientes.
- Consistencia de datos creados.

---

#### TestCardProperties

Propósito técnico:

Evaluar la administración de propiedades dinámicas pertenecientes a una tarjeta.

Aspectos considerados:

- Actualización de propiedades.
- Modificación de campos personalizados.
- Transformación de información.
- Manejo de diferentes tipos de valores.

---

#### TestCardValidation

Propósito técnico:

Verificar la consistencia de la información asociada a tarjetas.

Aspectos considerados:

- Validación de datos requeridos.
- Manejo de estructuras internas.
- Control ante información incorrecta.

---

## 4. Capa de aplicación Backend

La capa de aplicación contiene la lógica principal encargada de coordinar las operaciones realizadas dentro del sistema.

Aquí se consideran los componentes con mayor relación con las funcionalidades principales del producto.

---

### Gestión de tableros

Los tableros representan una de las funcionalidades centrales de Focalboard, ya que permiten organizar proyectos y agrupar información.

#### TestCreateBoard

Propósito técnico:

Validar el comportamiento asociado al proceso de creación de tableros.

Aspectos considerados:

- Inicialización del tablero.
- Configuración inicial.
- Asociación de información necesaria.
- Generación correcta de estructuras internas.

---

#### TestUpdateBoard

Propósito técnico:

Evaluar operaciones relacionadas con modificaciones realizadas sobre tableros existentes.

Aspectos considerados:

- Actualización correcta de información.
- Conservación de datos previos.
- Manejo adecuado de cambios.

---

#### TestDeleteBoard

Propósito técnico:

Validar operaciones relacionadas con la eliminación de tableros.

Aspectos considerados:

- Eliminación controlada.
- Actualización de relaciones internas.
- Mantenimiento de consistencia.

---

### Gestión de bloques

La gestión de bloques controla las operaciones relacionadas con la estructura principal utilizada por Focalboard.

#### TestGetBlocks

Evalúa la recuperación correcta de información relacionada con bloques.

#### TestInsertBlocks

Evalúa la creación y almacenamiento de nuevos bloques.

#### TestPatchBlocks

Valida modificaciones parciales aplicadas sobre información existente.

#### TestDeleteBlocks

Evalúa la eliminación controlada de bloques y actualización de relaciones.

---

### Gestión de archivos

La gestión de archivos administra recursos asociados a tarjetas y tableros.

Pruebas consideradas:

- TestUploadFile.
- TestGetFile.
- TestCopyCardFiles.
- TestDeleteFile.

Aspectos considerados:

- Administración de archivos adjuntos.
- Recuperación de recursos.
- Eliminación controlada.
- Manejo correcto de información asociada.

---

### Autenticación y permisos

Este componente permite controlar el acceso y las acciones disponibles dentro del sistema.

Pruebas consideradas:

- TestAuthenticateUser.
- TestTokenGeneration.
- TestSessionManagement.
- TestPermissionChecks.

Aspectos considerados:

- Validación de identidad.
- Administración de sesiones.
- Control de permisos.
- Restricción de operaciones no autorizadas.

---