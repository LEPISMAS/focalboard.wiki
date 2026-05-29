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
## 5. Arquitectura técnica Frontend

El frontend representa la capa de interacción directa entre el usuario y Focalboard.

Al estar desarrollado mediante **React y TypeScript**, la arquitectura del plan de pruebas unitarias considera la validación de componentes independientes y unidades encargadas de controlar la presentación e interacción del sistema.

Herramientas consideradas:

- Jest.
- React Testing Library.
- jsdom.

Estas herramientas permiten evaluar componentes visuales dentro de un ambiente controlado, sin requerir la ejecución completa de la aplicación.

---

### 5.1 Componentes React

Los componentes React representan unidades reutilizables encargadas de construir la interfaz de usuario.

La validación de estos componentes busca comprobar:

- Correcto renderizado de información.
- Manejo adecuado de propiedades.
- Cambios visuales según el estado.
- Respuesta ante interacción del usuario.

---

### Vista Kanban

La vista Kanban representa una de las funcionalidades principales del sistema, permitiendo visualizar tarjetas distribuidas dentro de columnas de trabajo.

Componentes considerados:

- Kanban.
- KanbanCard.
- KanbanColumn.

Aspectos considerados:

- Renderizado correcto de columnas.
- Representación de tarjetas.
- Organización visual de información.
- Actualización frente a cambios de estado.

---

### Vista Tabla

La vista de tabla permite visualizar información organizada mediante filas y columnas.

Componentes considerados:

- Table.
- TableRow.
- TableHeader.
- TableCalculations.

Aspectos considerados:

- Presentación estructurada de datos.
- Organización de información.
- Actualización dinámica de elementos.
- Manejo de datos mostrados al usuario.

---

### Detalle de tarjeta

El detalle de tarjeta permite visualizar y modificar información asociada a una tarea específica dentro del tablero.

Componentes considerados:

- CardDetail.
- CardDetailContents.
- CardDetailProperties.
- CommentsList.

Aspectos considerados:

- Visualización correcta de información.
- Actualización de propiedades.
- Manejo de comentarios.
- Representación del contenido asociado.

---

## 6. Gestión del estado del Frontend

La gestión del estado permite mantener sincronizada la información utilizada por los diferentes componentes de la aplicación.

Dentro del plan de pruebas unitarias se considera validar unidades relacionadas con:

- Actualización de estados internos.
- Transformación de información.
- Comunicación entre componentes.
- Separación entre lógica y presentación.

El objetivo es comprobar que los cambios internos del sistema sean gestionados correctamente sin depender de toda la interfaz completa.

---

## 7. Gestión de dependencias entre componentes

Las pruebas unitarias requieren que cada unidad sea evaluada de manera independiente.

Por esta razón, dentro de la arquitectura técnica del plan se considera el manejo adecuado de dependencias entre componentes.

---

### Aislamiento Backend

Para la capa backend se consideran mecanismos como:

- Interfaces.
- Objetos simulados.
- Datos controlados.
- Separación de servicios externos.

Esto permite validar componentes individuales sin depender de elementos como almacenamiento, comunicación externa u otros servicios.

---

### Aislamiento Frontend

Para la capa frontend se considera:

- Simulación del entorno del navegador.
- Estados controlados.
- Datos representativos.
- Simulación de eventos de usuario.

Esto permite comprobar componentes React sin necesidad de ejecutar la aplicación completa.

---

## 8. Estrategia de datos de prueba

Los datos utilizados durante las pruebas deben ser controlados para garantizar resultados consistentes y repetibles.

---

### Backend

Se considera utilizar:

- Test factories.
- Datos simulados.
- Mock de dependencias.
- Configuraciones reutilizables.

Esto facilita la creación de escenarios controlados para validar unidades específicas.

---

### Frontend

Se considera utilizar:

- Mock Store.
- Mock DOM.
- Datos representativos.
- Simulación de interacción del usuario.

El objetivo es representar condiciones necesarias para validar componentes manteniendo independencia.

---

## 9. Objetivos de cobertura

La cobertura será utilizada como una métrica de referencia para evaluar qué porcentaje del código está siendo considerado dentro del proceso de pruebas unitarias.

Los valores definidos representan objetivos esperados durante la implementación progresiva del proceso.

| Área evaluada | Cobertura objetivo |
|-------------|-------------------|
| Modelos Backend | 90%+ |
| Lógica de negocio Backend | 85%+ |
| Servicios Backend | 85%+ |
| Componentes React | 80%+ |
| Utilidades Frontend | 90%+ |
| Gestión de estado | 85%+ |

La cobertura no será considerada únicamente como cantidad de código ejecutado, sino que será analizada junto con la calidad y utilidad de las pruebas desarrolladas.

---

## 10. Métricas técnicas consideradas

Para realizar seguimiento al proceso de pruebas unitarias se consideran diferentes indicadores técnicos.

Métricas consideradas:

- Porcentaje de cobertura alcanzada.
- Cantidad de componentes validados.
- Cantidad de pruebas automatizadas.
- Tiempo requerido para ejecutar pruebas.
- Errores detectados durante el proceso.
- Evolución de estabilidad del proyecto.

Estas métricas permitirán analizar la efectividad del proceso y realizar mejoras continuas durante el desarrollo.

---

## 11. Mantenimiento del proceso de pruebas

Debido a que Focalboard es un producto en constante evolución, las pruebas unitarias deben mantenerse alineadas con los cambios realizados en el código fuente.

Actividades consideradas:

- Actualización de pruebas ante nuevas funcionalidades.
- Modificación frente a cambios internos.
- Eliminación de pruebas obsoletas.
- Reutilización de componentes auxiliares.
- Documentación de cambios importantes.

El mantenimiento permite evitar que las pruebas pierdan valor conforme el sistema crece.

---

## 12. Conclusión

La arquitectura técnica del plan de pruebas unitarias permite adaptar la estrategia de calidad a la estructura real de Focalboard.

La separación entre backend y frontend facilita organizar la validación según las responsabilidades de cada componente, utilizando herramientas adecuadas para cada tecnología.

El uso de aislamiento mediante mocks, datos controlados, objetivos de cobertura y métricas permite establecer un proceso de pruebas más mantenible y escalable.

Este diseño proporciona una base técnica para aplicar pruebas unitarias de manera organizada durante las siguientes fases del proyecto.