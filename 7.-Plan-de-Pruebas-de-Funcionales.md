
### Registro de usuario

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN01-CP-001 | Verificar que se permita registrar un usuario con todos los campos válidos (username, email, password). | Manual | Exitoso | No se encontraron defectos | Cuenta creada y redirige al espacio de trabajo | Cuenta creada y redirige al espacio de trabajo |
| FN01-CP-002 | Verificar que el sistema rechace el registro cuando el campo username está vacío. | Manual | Exitoso | No se encontraron defectos | Error: el nombre de usuario es obligatorio | Error: el nombre de usuario es obligatorio |
| FN01-CP-003 | Verificar que el sistema rechace el registro cuando el campo email está vacío. | Manual | Exitoso | No se encontraron defectos | Error: el correo electrónico es obligatorio | Error: el correo electrónico es obligatorio |
| FN01-CP-004 | Verificar que el sistema rechace un email sin formato válido (sin '@'). | Manual | Exitoso | No se encontraron defectos | Error: formato de correo inválido | Error: formato de correo inválido |
| FN01-CP-005 | Verificar que el sistema rechace una contraseña con menos de 8 caracteres (7 caracteres). | Manual | Exitoso | No se encontraron defectos | Error: la contraseña debe tener al menos 8 caracteres | Error: la contraseña debe tener al menos 8 caracteres |
| FN01-CP-006 | Verificar que el sistema rechace el registro con el campo contraseña vacío. | Manual | Exitoso | No se encontraron defectos | Error: la contraseña es obligatoria | Error: la contraseña es obligatoria |
| FN01-CP-008 | Verificar que el sistema rechace el registro con un username ya existente. | Manual | No Exitoso | No se encontraron defectos | Error: el nombre de usuario ya está en uso | Error: el nombre de usuario ya está en uso |
| FN01-CP-009 | Verificar que el sistema acepte una contraseña de exactamente 8 caracteres (límite inferior válido). | Manual | Exitoso | No se encontraron defectos | Cuenta creada exitosamente | Cuenta creada exitosamente |

### Inicio de sesión

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN02-CP-001 | Verificar que un usuario registrado pueda iniciar sesión con credenciales válidas. | Manual | Exitoso | No se encontraron defectos | Acceso concedido, redirige al espacio de trabajo | Acceso concedido, redirige al espacio de trabajo |
| FN02-CP-002 | Verificar que el sistema rechace el login cuando el campo username está vacío. | Manual | No Exitoso | Devuelve mensaje general | Error: campo obligatorio | Error: campo obligatorio |
| FN02-CP-003 | Verificar que el sistema rechace el login con una contraseña incorrecta. | Manual | No Exitoso | Devuelve mensaje general | Error: credenciales inválidas | Error: credenciales inválidas |
| FN02-CP-004 | Verificar que el sistema rechace el login con un usuario no registrado. | Manual | No Exitoso | Devuelve mensaje general | Error: credenciales inválidas | Error: credenciales inválidas |
| FN02-CP-005 | Verificar que el sistema rechace el login con el campo password vacío. | Manual | No Exitoso | Devuelve mensaje general | Error: campo obligatorio | Error: campo obligatorio |

### Cierre de sesión

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN03-CP-001 | Verificar que un usuario autenticado pueda cerrar sesión correctamente. | Manual | Exitoso | No se encontraron defectos | Sesión cerrada, redirige a la pantalla de login | Sesión cerrada, redirige a la pantalla de login |
| FN03-CP-002 | Verificar que el sistema redirige al login al intentar acceder a una ruta protegida sin sesión activa. | Manual | No Exitoso | No redirige al login | Redirige a la pantalla de login | Da un fallo |

### Cambio de contraseña

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN04-CP-001 | Verificar que el usuario pueda cambiar su contraseña ingresando datos correctos. | Manual | Exitoso | No se encontraron defectos | Contraseña actualizada exitosamente | Contraseña actualizada exitosamente |
| FN04-CP-002 | Verificar que el sistema rechace el cambio de contraseña cuando la contraseña actual es incorrecta. | Manual | Exitoso | No se encontraron defectos | Error: la contraseña actual es incorrecta | Error: la contraseña actual es incorrecta |
| FN04-CP-003 | Verificar que el sistema rechace una nueva contraseña menor a 8 caracteres. | Manual | Exitoso | No se encontraron defectos | Error: la contraseña debe tener al menos 8 caracteres | Error: la contraseña debe tener al menos 8 caracteres |

### Crear tablero

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN05-CP-001 | Verificar que se pueda crear un tablero vacío con un título válido. | Manual | Exitoso | No se encontraron defectos | Tablero creado con una vista por defecto | Tablero creado con una vista por defecto |
| FN05-CP-002 | Verificar el comportamiento al crear un tablero sin escribir título. | Manual | Exitoso | No se encontraron defectos | El tablero se crea con título 'Untitled board' por defecto | El tablero se crea con título 'Untitled board' por defecto |
| FN05-CP-003 | Verificar que se pueda crear un tablero con título, descripción e icono. | Manual | No Exitoso | No deja modificar ningún icono, no permite añadir descripción. | Tablero creado con título, descripción e icono visibles | Tablero creado con título, descripción e icono visibles |
| FN05-CP-004 | Verificar que se pueda crear un tablero con título de un solo carácter (límite inferior válido). | Manual | Exitoso | No se encontraron defectos | Tablero creado correctamente con título 'A' | Tablero creado correctamente con título 'A' |

### Editar tablero

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN06-CP-001 | Verificar que se pueda editar el título de un tablero existente. | Manual | Exitoso | No se encontraron defectos | Título actualizado a 'Proyecto Actualizado' para todos los miembros | Título actualizado a 'Proyecto Actualizado' para todos los miembros |
| FN06-CP-002 | Verificar que se pueda añadir una descripción a un tablero existente. | Manual | No Exitoso | No permite editar descripción | Descripción guardada y visible en el tablero | Descripción guardada y visible en el tablero |
| FN06-CP-003 | Verificar que al vaciar el título del tablero se muestre 'Untitled board'. | Manual | Exitoso | No se encontraron defectos | Se muestra 'Untitled board' como título por defecto | Se muestra 'Untitled board' como título por defecto |

### Eliminar tablero

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN07-CP-001 | Verificar que un administrador pueda eliminar un tablero con confirmación. | Manual | Exitoso | No se encontraron defectos | Tablero eliminado, desaparece de la barra lateral | Tablero eliminado, desaparece de la barra lateral |
| FN07-CP-002 | Verificar que al cancelar la eliminación, el tablero permanece. | Manual | Exitoso | No se encontraron defectos | Tablero no se elimina, permanece en la barra lateral | Tablero no se elimina, permanece en la barra lateral |
| FN07-CP-003 | Verificar que un usuario con rol Editor no pueda eliminar un tablero. | Manual | Pendiente | Requiere configuración de múltiples usuarios con diferentes roles | La opción 'Delete board' no está disponible | [Pendiente de verificación] |

### Duplicar tablero

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN08-CP-001 | Verificar que se pueda duplicar un tablero con tarjetas y propiedades. | Manual | Exitoso | No se encontraron defectos | Nuevo tablero creado con las mismas tarjetas, propiedades y vistas | Nuevo tablero creado con las mismas tarjetas, propiedades y vistas |
| FN08-CP-002 | Verificar que se pueda duplicar un tablero vacío. | Manual | No Exitoso | No permite duplicar sin tarjetas | Nuevo tablero creado con la misma estructura pero sin tarjetas | Nuevo tablero creado con la misma estructura pero sin tarjetas |

### Restaurar tablero eliminado

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN09-CP-001 | Verificar que se pueda restaurar un tablero recién eliminado. | Manual | No Exitoso | No se mostró el mensaje “Undo” | Tablero restaurado con su contenido y miembros originales | Tablero restaurado con su contenido y miembros originales |

### Crear tablero desde plantilla

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN10-CP-001 | Verificar que se pueda crear un tablero desde la plantilla 'Project Tasks'. | Manual | Exitoso | No se encontraron defectos | Tablero creado con propiedades Status, Priority y vistas predefinidas | Tablero creado con propiedades Status, Priority y vistas predefinidas |
| FN10-CP-002 | Verificar que se pueda crear un tablero desde la plantilla 'Meeting Agenda'. | Manual | Exitoso | No se encontraron defectos | Tablero creado con propiedades de reuniones y tarjetas de ejemplo | Tablero creado con propiedades de reuniones y tarjetas de ejemplo |
| FN10-CP-003 | Verificar que se pueda previsualizar una plantilla antes de crearla. | Manual | Exitoso | No se encontraron defectos | Se muestra una vista previa de la estructura de la plantilla | Se muestra una vista previa de la estructura de la plantilla |

### Crear tarjeta

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN11-CP-001 | Verificar que se pueda crear una tarjeta con título válido. | Manual | Exitoso | No se encontraron defectos | Tarjeta creada y visible en la columna correspondiente | Tarjeta creada y visible en la columna correspondiente |
| FN11-CP-002 | Verificar el comportamiento al crear una tarjeta sin escribir título. | Manual | Exitoso | No se encontraron defectos | Tarjeta creada con título 'Untitled' | Tarjeta creada con título 'Untitled' |
| FN11-CP-003 | Verificar que se pueda crear una tarjeta y asignar propiedades (Status, Priority). | Manual | Exitoso | No se encontraron defectos | Tarjeta creada con propiedades asignadas visibles en la vista | Tarjeta creada con propiedades asignadas visibles en la vista |
| FN11-CP-004 | Verificar que se puedan crear múltiples tarjetas consecutivas. | Manual | Exitoso | No se encontraron defectos | Tres tarjetas creadas y visibles en el tablero | Tres tarjetas creadas y visibles en el tablero |

### Editar tarjeta

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN12-CP-001 | Verificar que se pueda editar el título de una tarjeta existente. | Manual | Exitoso | No se encontraron defectos | Título actualizado a 'Tarea revisada' | Título actualizado a 'Tarea revisada' |
| FN12-CP-002 | Verificar que se pueda cambiar una propiedad de tipo Select en una tarjeta. | Manual | Exitoso | No se encontraron defectos | Propiedad actualizada y tarjeta movida en la vista Kanban | Propiedad actualizada y tarjeta movida en la vista Kanban |
| FN12-CP-003 | Verificar que se pueda añadir contenido al cuerpo de una tarjeta. | Manual | Exitoso | No se encontraron defectos | Contenido guardado automáticamente | Contenido guardado automáticamente |

### Eliminar y restaurar tarjeta

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN13-CP-001 | Verificar que se pueda eliminar una tarjeta existente. | Manual | No Exitoso | No aparece opción “Undo” | Tarjeta eliminada, opción Undo visible | Tarjeta eliminada, opción Undo visible |
| FN13-CP-002 | Verificar que se pueda restaurar una tarjeta eliminada usando Undo. | Manual | No Exitoso | No aparece opción “Undo” | Tarjeta restaurada en su posición original | Tarjeta restaurada en su posición original |

### Añadir propiedad personalizada

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN14-CP-001 | Verificar que se pueda añadir una propiedad tipo Text. | Manual | Exitoso | No se encontraron defectos | Propiedad 'Responsable' visible en todas las tarjetas | Propiedad 'Responsable' visible en todas las tarjetas |
| FN14-CP-002 | Verificar que se pueda añadir una propiedad tipo Select con opciones. | Manual | Exitoso | No se encontraron defectos | Propiedad 'Prioridad' con opciones disponibles en todas las tarjetas | Propiedad 'Prioridad' con opciones disponibles en todas las tarjetas |
| FN14-CP-003 | Verificar que se pueda añadir una propiedad tipo Date. | Manual | Exitoso | No se encontraron defectos | Propiedad 'Fecha Límite' con selector de fecha en todas las tarjetas | Propiedad 'Fecha Límite' con selector de fecha en todas las tarjetas |
| FN14-CP-004 | Verificar que se pueda añadir una propiedad tipo Number. | Manual | Exitoso | No se encontraron defectos | Propiedad 'Puntos' que acepta valores numéricos | Propiedad 'Puntos' que acepta valores numéricos |
| FN14-CP-005 | Verificar que se pueda añadir una propiedad tipo Checkbox. | Manual | Exitoso | No se encontraron defectos | Propiedad 'Completado' con casilla en todas las tarjetas | Propiedad 'Completado' con casilla en todas las tarjetas |

### Crear y seleccionar vista

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN15-CP-001 | Verificar que se pueda crear una vista Board (Kanban). | Manual | Exitoso | No se encontraron defectos | Vista Kanban creada con columnas según propiedad de agrupación | Vista Kanban creada con columnas según propiedad de agrupación |
| FN15-CP-002 | Verificar que se pueda crear una vista Table. | Manual | Exitoso | No se encontraron defectos | Vista de tabla creada con columnas mostrando propiedades | Vista de tabla creada con columnas mostrando propiedades |
| FN15-CP-003 | Verificar que se pueda crear una vista Gallery. | Manual | Exitoso | No se encontraron defectos | Vista de galería creada mostrando tarjetas en cuadrícula | Vista de galería creada mostrando tarjetas en cuadrícula |
| FN15-CP-004 | Verificar que se pueda crear una vista Calendar. | Manual | Exitoso | No se encontraron defectos | Vista de calendario creada mostrando tarjetas en las fechas correspondientes | Vista de calendario creada mostrando tarjetas en las fechas correspondientes |
| FN15-CP-005 | Verificar que se pueda cambiar entre vistas existentes. | Manual | Exitoso | No se encontraron defectos | La vista seleccionada se muestra correctamente | La vista seleccionada se muestra correctamente |

### Filtrar, ordenar y agrupar tarjetas

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN16-CP-001 | Verificar que se puedan filtrar tarjetas por propiedad Select (Status). | Manual | Exitoso | No se encontraron defectos | Solo se muestran las tarjetas con Status 'In Progress' | Solo se muestran las tarjetas con Status 'In Progress' |
| FN16-CP-002 | Verificar que se puedan ordenar tarjetas por título ascendente. | Manual | Exitoso | No se encontraron defectos | Tarjetas ordenadas alfabéticamente de A a Z | Tarjetas ordenadas alfabéticamente de A a Z |
| FN16-CP-003 | Verificar que se puedan agrupar tarjetas por propiedad de selección. | Manual | Exitoso | No se encontraron defectos | Tarjetas agrupadas en columnas por prioridad | Tarjetas agrupadas en columnas por prioridad |
| FN16-CP-004 | Verificar que se pueda combinar filtro y orden simultáneamente. | Manual | Exitoso | No se encontraron defectos | Solo tarjetas 'To Do' mostradas en orden Z-A | Solo tarjetas 'To Do' mostradas en orden Z-A |

### Añadir bloques de contenido a tarjeta

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN17-CP-001 | Verificar que se pueda añadir texto simple al contenido de una tarjeta. | Manual | Exitoso | No se encontraron defectos | Texto guardado automáticamente | Texto guardado automáticamente |
| FN17-CP-002 | Verificar que el texto con formato Markdown se renderice correctamente. | Manual | Exitoso | No se encontraron defectos | Texto renderizado con negrita, cursiva y código | Texto renderizado con negrita, cursiva y código |
| FN17-CP-003 | Verificar que se pueda añadir una lista de verificación (checkbox). | Manual | Exitoso | No se encontraron defectos | Lista de verificación creada con items desmarcados | Lista de verificación creada con items desmarcados |
| FN17-CP-004 | Verificar que se pueda insertar una línea divisoria. | Manual | Exitoso | No se encontraron defectos | Línea divisoria visible entre los bloques de contenido | Línea divisoria visible entre los bloques de contenido |

### Adjuntar archivos a tarjeta

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN18-CP-001 | Verificar que se pueda adjuntar una imagen válida (PNG). | Manual | Exitoso | No se encontraron defectos | Imagen adjuntada y visible en la tarjeta | Imagen adjuntada y visible en la tarjeta |
| FN18-CP-002 | Verificar el comportamiento al intentar adjuntar un archivo de 0 bytes. | Manual | Pendiente | Comportamiento depende de la configuración del servidor | Error o archivo no adjuntado | [Pendiente de verificación] |

### Gestionar categorías en la barra lateral

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN19-CP-001 | Verificar que se pueda crear una categoría con nombre válido. | Manual | Exitoso | No se encontraron defectos | Categoría 'Proyectos Activos' visible en la barra lateral | Categoría 'Proyectos Activos' visible en la barra lateral |
| FN19-CP-002 | Verificar que se pueda renombrar una categoría existente. | Manual | Exitoso | No se encontraron defectos | Categoría renombrada a 'Proyectos Q3' | Categoría renombrada a 'Proyectos Q3' |
| FN19-CP-003 | Verificar que se pueda eliminar una categoría existente. | Manual | Exitoso | No se encontraron defectos | Categoría eliminada, tableros movidos a la categoría por defecto | Categoría eliminada, tableros movidos a la categoría por defecto |

### Añadir comentarios en tarjetas

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN20-CP-001 | Verificar que se pueda añadir un comentario válido en una tarjeta. | Manual | Exitoso | No se encontraron defectos | Comentario publicado con autor y fecha | Comentario publicado con autor y fecha |
| FN20-CP-002 | Verificar que un comentario con formato Markdown se renderice correctamente. | Manual | Exitoso | No se encontraron defectos | Comentario renderizado con formato (negrita y cursiva) | Comentario renderizado con formato (negrita y cursiva) |
| FN20-CP-003 | Verificar que el sistema no permita enviar un comentario vacío. | Manual | Exitoso | No se encontraron defectos | El comentario no se publica, botón deshabilitado o error | El comentario no se publica, botón deshabilitado o error |
| FN20-CP-004 | Verificar que se pueda eliminar un comentario propio. | Manual | Exitoso | No se encontraron defectos | Comentario eliminado de la tarjeta | Comentario eliminado de la tarjeta |

### Generar enlace de compartición

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN21-CP-001 | Verificar que se pueda activar el enlace de compartición pública. | Manual | Exitoso | No se encontraron defectos | Enlace público generado y mostrado | Enlace público generado y mostrado |
| FN21-CP-002 | Verificar que se pueda desactivar el enlace de compartición. | Manual | No Exitoso | No existe Toggle | Enlace invalidado, acceso público revocado |  |
| FN21-CP-003 | Verificar que se pueda acceder al tablero mediante el enlace público. | Manual | No Exitoso | No se puede ver el tablero sin estar logeado | Tablero visible en modo solo lectura | Tablero no visible |

### Buscar tableros

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN22-CP-001 | Verificar que se pueda buscar un tablero existente por título completo. | Manual | Exitoso | No se encontraron defectos | Tablero 'Mi Proyecto' aparece en los resultados | Tablero 'Mi Proyecto' aparece en los resultados |
| FN22-CP-002 | Verificar que la búsqueda parcial devuelva resultados correctos. | Manual | Exitoso | No se encontraron defectos | Tablero 'Mi Proyecto' aparece en los resultados | Tablero 'Mi Proyecto' aparece en los resultados |
| FN22-CP-003 | Verificar que una búsqueda sin coincidencias no muestre resultados. | Manual | Exitoso | No se encontraron defectos | No se muestran resultados | No se muestran resultados |

### Exportar tablero

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN23-CP-001 | Verificar que se pueda exportar un tablero con contenido a archivo .boardarchive. | Manual | Exitoso | No se encontraron defectos | Archivo .boardarchive descargado con todo el contenido | Archivo .boardarchive descargado con todo el contenido |
| FN23-CP-002 | Verificar que se pueda exportar un tablero vacío. | Manual | No Exitoso | No se permite exportar sin tarjetas. | Archivo .boardarchive descargado con estructura del tablero | Archivo .boardarchive descargado con estructura del tablero |

### Importar archivo de respaldo

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN24-CP-001 | Verificar que se pueda importar un archivo .boardarchive válido. | Manual | Exitoso | No se encontraron defectos | Tablero importado con tarjetas y propiedades | Tablero importado con tarjetas y propiedades |
| FN24-CP-002 | Verificar que el sistema rechace un archivo con formato inválido. | Manual | Exitoso | No se anade ningun tablero pero no salta un mensaje de error | Error: formato de archivo no válido | Error: formato de archivo no válido |

### Añadir miembro al tablero

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN25-CP-001 | Verificar que se pueda añadir un usuario como Editor de un tablero. | Manual | Pendiente | Requiere múltiples usuarios registrados en el servidor | Usuario añadido como Editor del tablero | [Pendiente de verificación] |
| FN25-CP-002 | Verificar que se pueda añadir un usuario como Viewer de un tablero. | Manual | Pendiente | Requiere múltiples usuarios registrados en el servidor | Usuario añadido como Viewer del tablero | [Pendiente de verificación] |

### Editar rol de miembro

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN26-CP-001 | Verificar que se pueda cambiar el rol de un miembro de Editor a Admin. | Manual | Pendiente | Requiere múltiples usuarios registrados | Rol actualizado, testuser2 ahora es Administrador | [Pendiente de verificación] |
| FN26-CP-002 | Verificar que el sistema impida quitar el último administrador del tablero. | Manual | Exitoso | No se encontraron defectos | Error: debe haber al menos un administrador en el tablero | Error: debe haber al menos un administrador en el tablero |

### Importar desde herramientas externas

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN27-CP-001 | Verificar que se pueda importar un archivo JSON de Trello. | Manual | Pendiente | Requiere archivo de exportación de Trello disponible | Tablero creado con listas y tarjetas de Trello mapeadas | [Pendiente de verificación] |
| FN27-CP-002 | Verificar que se pueda importar un archivo CSV de Asana. | Manual | Pendiente | Requiere archivo de exportación de Asana disponible | Tablero creado con tareas de Asana mapeadas como tarjetas | [Pendiente de verificación] |

### Gestionar plantillas

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN28-CP-001 | Verificar que se pueda guardar un tablero como plantilla. | Manual | Exitoso | No se encontraron defectos | Plantilla creada y visible en el diálogo de creación | Plantilla creada y visible en el diálogo de creación |
| FN28-CP-002 | Verificar que se pueda eliminar una plantilla personalizada. | Manual | Exitoso | No se encontraron defectos | Plantilla eliminada del listado | Plantilla eliminada del listado |

### Seleccionar tipo de propiedad

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN29-CP-001 | Verificar que una propiedad cambiada a tipo Text funcione correctamente. | Manual | Exitoso | No se encontraron defectos | Propiedad cambiada a tipo texto, acepta texto libre | Propiedad cambiada a tipo texto, acepta texto libre |
| FN29-CP-002 | Verificar que una propiedad tipo Select permita configurar opciones. | Manual | Exitoso | No se encontraron defectos | Propiedad cambiada a tipo selección con opciones configurables | Propiedad cambiada a tipo selección con opciones configurables |
| FN29-CP-003 | Verificar que una propiedad tipo Date muestre un selector de calendario. | Manual | Exitoso | No se encontraron defectos | Propiedad cambiada a tipo fecha con selector de calendario | Propiedad cambiada a tipo fecha con selector de calendario |
| FN29-CP-004 | Verificar que una propiedad tipo Checkbox muestre casilla de verificación. | Manual | Exitoso | No se encontraron defectos | Propiedad cambiada a tipo casilla de verificación | Propiedad cambiada a tipo casilla de verificación |
| FN29-CP-005 | Verificar que una propiedad tipo URL muestre un enlace clicable. | Manual | Exitoso | No se encontraron defectos | Propiedad cambiada a tipo URL con enlace clicable | Propiedad cambiada a tipo URL con enlace clicable |

### Editar valores de propiedad de tarjeta

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN30-CP-001 | Verificar que se pueda asignar un valor numérico válido a propiedad Number. | Manual | Exitoso | No se encontraron defectos | Valor 42 guardado y visible en la vista | Valor 42 guardado y visible en la vista |
| FN30-CP-002 | Verificar que se pueda seleccionar una fecha válida en propiedad Date. | Manual | Exitoso | No se encontraron defectos | Fecha guardada y visible en la vista y calendario | Fecha guardada y visible en la vista y calendario |
| FN30-CP-003 | Verificar que se pueda seleccionar una opción en propiedad Select. | Manual | Exitoso | No se encontraron defectos | Valor 'In Progress' asignado, tarjeta reubicada en Kanban | Valor 'In Progress' asignado, tarjeta reubicada en Kanban |

### Aplicar cálculos en vistas

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN31-CP-001 | Verificar que se pueda aplicar la función Count en una columna de la vista Table. | Manual | Exitoso | No se encontraron defectos | Se muestra el número total de tarjetas | Se muestra el número total de tarjetas |
| FN31-CP-002 | Verificar que se pueda aplicar la función Sum en una columna numérica. | Manual | Exitoso | No se encontraron defectos | Se muestra la suma total de los puntos | Se muestra la suma total de los puntos |

### Consultar equipos

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN32-CP-001 | Verificar que el equipo del usuario sea visible tras iniciar sesión. | Manual | Exitoso | No se encontraron defectos | El equipo del usuario es visible con su nombre | El equipo del usuario es visible con su nombre |

### Restablecer contraseña de usuario (Admin)

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN33-CP-001 | Verificar que el administrador pueda restablecer la contraseña de un usuario. | Manual | Pendiente | Requiere acceso como administrador del servidor | Contraseña restablecida, usuario puede iniciar sesión con la nueva contraseña | [Pendiente de verificación] |
| FN33-CP-002 | Verificar que el sistema rechace restablecer la contraseña de un usuario inexistente. | Manual | Pendiente | Requiere acceso como administrador del servidor | Error: usuario no encontrado | [Pendiente de verificación] |

### Duplicar tarjeta

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN34-CP-001 | Verificar que se pueda duplicar una tarjeta con propiedades y contenido. | Manual | Exitoso | No se encontraron defectos | Nueva tarjeta creada con las mismas propiedades y contenido | Nueva tarjeta creada con las mismas propiedades y contenido |

### Suscribirse a actualizaciones

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN35-CP-001 | Verificar que se pueda suscribir a las actualizaciones de una tarjeta. | Manual | No Exitoso | No existe boton de suscripción | Usuario suscrito, icono indica seguimiento activo |  |
| FN35-CP-002 | Verificar que se pueda cancelar la suscripción de una tarjeta. | Manual | No Exitoso | No existe boton de suscripción | Suscripción cancelada, icono indica no seguimiento |  |

### Reordenar bloques de contenido

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN36-CP-001 | Verificar que se puedan reordenar los bloques de contenido arrastrando y soltando. | Manual | Exitoso | No se encontraron defectos | Bloque reposicionado, nuevo orden persistido | Bloque reposicionado, nuevo orden persistido |

### Ocultar y mostrar tableros en la barra lateral

| ID | Descripción | Tipo | Estado | Defectos | Resultado Esperado | Resultado Obtenido |
|---|---|---|---|---|---|---|
| FN37-CP-001 | Verificar que se pueda ocultar un tablero de la barra lateral. | Manual | Exitoso | No se encontraron defectos | Tablero desaparece de la barra lateral, acceso sigue disponible | Tablero desaparece de la barra lateral, acceso sigue disponible |