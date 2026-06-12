<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Especificación de Pruebas Unitarias</h1><h2>Proyecto: Focalboard</h2><h3>1. Introducción</h3><p>El presente documento describe la especificación de las pruebas unitarias planificadas para el proyecto Focalboard. Estas pruebas tienen como finalidad validar el correcto funcionamiento de componentes individuales del sistema y contribuir al incremento de la cobertura del código fuente.</p><p>Las pruebas se enfocan principalmente en módulos pertenecientes a la lógica de negocio y a la capa de servicios del servidor, los cuales representan funcionalidades críticas para la operación de la plataforma. La ejecución de estas pruebas permitirá detectar errores tempranamente, validar el comportamiento esperado de las funciones y mejorar la mantenibilidad del proyecto.</p><h3>2. Objetivos</h3><h4>Objetivo General</h4><p>Incrementar la cobertura de pruebas unitarias del proyecto Focalboard mediante la implementación de casos de prueba orientados a los módulos más relevantes del sistema.</p><h4>Objetivos Específicos</h4><ul><li><p>Validar el comportamiento de funciones críticas de la aplicación.</p></li><li><p>Verificar el manejo adecuado de errores y condiciones límite.</p></li><li><p>Comprobar la correcta manipulación de datos dentro de los módulos evaluados.</p></li><li><p>Incrementar progresivamente la cobertura de código hasta alcanzar el objetivo establecido para el proyecto.</p></li><li><p>Generar evidencia técnica del proceso de validación realizado.</p></li></ul><h3>3. Alcance</h3><p>Las pruebas unitarias definidas en este documento abarcan módulos pertenecientes a la capa de aplicación y a la capa API del servidor de Focalboard.</p><p>Los módulos seleccionados incluyen funcionalidades relacionadas con:</p><ul><li><p>Gestión de bloques.</p></li><li><p>Gestión de miembros.</p></li><li><p>Importación de información.</p></li><li><p>Exportación de información.</p></li><li><p>Gestión de tableros.</p></li><li><p>Gestión de tarjetas.</p></li></ul><p>No se consideran pruebas de integración, pruebas de interfaz gráfica, pruebas de rendimiento ni pruebas de aceptación de usuario.</p><h3>4. Estrategia de Pruebas</h3><p>La estrategia empleada consiste en evaluar funciones individuales de manera aislada mediante el uso del framework de pruebas integrado en el lenguaje Go.</p><p>Para cada caso de prueba se consideran:</p><ul><li><p>Escenarios válidos.</p></li><li><p>Escenarios inválidos.</p></li><li><p>Condiciones límite.</p></li><li><p>Manejo de errores.</p></li><li><p>Resultados esperados.</p></li></ul><p>Las pruebas se desarrollarán utilizando mocks y estructuras auxiliares cuando sea necesario aislar dependencias externas.</p><h3>5. Casos de Prueba Unitarios</h3>
<h4>Módulo: Blocks</h4>

Código | Método | Escenario | Descripción | Resultado
-- | -- | -- | -- | --
PU-BLK-01 | TestInsertBlock | success scenario | Verifica que se inserte correctamente un bloque cuando el tablero existe y la operación de almacenamiento es exitosa. | PASSED
PU-BLK-02 | TestInsertBlock | error scenario | Verifica que se retorne un error cuando falla la inserción del bloque en el almacenamiento. | PASSED
PU-BLK-03 | TestPatchBlocks | patchBlocks success scenario | Verifica que la actualización masiva de bloques se realice correctamente cuando los bloques existen y la operación es válida. | PASSED
PU-BLK-04 | TestPatchBlocks | patchBlocks error scenario | Verifica que se retorne un error cuando no se encuentran los bloques a actualizar. | PASSED
PU-BLK-05 | TestDeleteBlock | success scenario | Verifica que un bloque pueda eliminarse correctamente y que se generen las notificaciones correspondientes. | PASSED
PU-BLK-06 | TestDeleteBlock | error scenario | Verifica que se retorne un error cuando falla la eliminación del bloque. | PASSED
PU-BLK-07 | TestUndeleteBlock | success scenario | Verifica que un bloque eliminado pueda restaurarse correctamente desde el historial. | PASSED
PU-BLK-08 | TestUndeleteBlock | error scenario | Verifica que se retorne un error cuando falla la restauración de un bloque eliminado. | PASSED
PU-BLK-09 | TestInsertBlocks | success scenario | Verifica la inserción correcta de múltiples bloques pertenecientes al mismo tablero. | PASSED
PU-BLK-10 | TestInsertBlocks | error scenario | Verifica que se retorne un error cuando falla la inserción de alguno de los bloques. | PASSED
PU-BLK-11 | GetBlocks | boardID vacío | Verifica que se retorne una lista vacía cuando no se proporciona un identificador de tablero. | PASSED
PU-BLK-12 | GetBlocks | filtro por tipo y padre | Verifica que se obtengan únicamente los bloques que coinciden con el tipo y padre especificados. | PASSED
PU-BLK-13 | GetBlocks | filtro solo por tipo | Verifica que se recuperen correctamente todos los bloques de un tipo determinado. | PASSED
PU-BLK-14 | GetBlocks | filtro solo por padre | Verifica que se recuperen correctamente los bloques hijos de un padre específico. | PASSED
PU-BLK-15 | DuplicateBlock | tablero existente | Verifica la duplicación correcta de un bloque y la copia de archivos asociados. | PASSED
PU-BLK-16 | DuplicateBlock | tablero inexistente | Verifica que se retorne un error cuando el tablero no puede ser recuperado. | PASSED
PU-BLK-17 | PatchBlock | actualización exitosa | Verifica que un bloque sea actualizado correctamente y se emitan las notificaciones correspondientes. | PASSED
PU-BLK-18 | PatchBlock | error de almacenamiento | Verifica que se retorne un error cuando la actualización falla en la capa de persistencia. | PASSED
PU-BLK-19 | InsertBlock | inserción exitosa | Verifica que el bloque se almacene correctamente y se registren las métricas correspondientes. | PASSED
PU-BLK-20 | InsertBlock | error de inserción | Verifica que se retorne un error cuando la inserción falla. | PASSED
PU-BLK-21 | InsertBlocks | lista vacía | Verifica que una lista vacía de bloques retorne un resultado válido sin errores. | PASSED
PU-BLK-22 | InsertBlocks | múltiples tableros | Verifica que se retorne el error ErrBlocksFromMultipleBoards cuando los bloques pertenecen a tableros distintos. | PASSED
PU-BLK-23 | DeleteBlock | bloque existente | Verifica la eliminación correcta de un bloque existente. | PASSED
PU-BLK-24 | DeleteBlock | bloque inexistente | Verifica que intentar eliminar un bloque inexistente no genere error. | PASSED
PU-BLK-25 | GetLastBlockHistoryEntry | historial existente | Verifica que se recupere correctamente la última versión histórica de un bloque. | PASSED
PU-BLK-26 | GetLastBlockHistoryEntry | historial vacío | Verifica que se retorne nil cuando no existen registros históricos. | PASSED
PU-BLK-27 | UndeleteBlock | restauración exitosa | Verifica la recuperación de un bloque eliminado y la propagación de eventos asociados. | PASSED
PU-BLK-28 | UndeleteBlock | historial inexistente | Verifica que no se produzca error cuando no existe historial para restaurar. | PASSED
PU-BLK-29 | GetBlockCountsByType | consulta exitosa | Verifica que se obtenga correctamente el conteo de bloques agrupados por tipo. | PASSED
PU-BLK-30 | GetBlocksForBoard | consulta exitosa | Verifica la recuperación completa de bloques pertenecientes a un tablero. | PASSED
PU-BLK-31 | notifyBlockChanged | servicio deshabilitado | Verifica que no se envíen notificaciones cuando el servicio de notificaciones está deshabilitado. | PASSED
PU-BLK-32 | notifyBlockChanged | usuario sistema | Verifica que no se generen notificaciones para operaciones realizadas por SystemUserID. | PASSED
PU-BLK-33 | getBoardAndCard | bloque perteneciente a tarjeta | Verifica que se identifique correctamente la tarjeta y tablero asociados a un bloque. | PASSED
PU-BLK-34 | getBoardAndCard | jerarquía inválida | Verifica que el límite de profundidad evite ciclos infinitos en la jerarquía de bloques. | PASSED
PU-BLK-35 | getBoardAndCard | padre inexistente | Verifica que la ausencia de un bloque padre no genere errores y se retorne información parcial válida. | PASSED



<h4>Módulo: Boards</h4>

Código | Función de Prueba | Escenario | Descripción | Resultado
-- | -- | -- | -- | --
PU-BRD-01 | TestAddMemberToBoard | base case | Verifica la adición correcta de un nuevo miembro a un tablero. | PASSED
PU-BRD-02 | TestAddMemberToBoard | existing membership | Verifica que se retorne la membresía existente cuando el usuario ya pertenece al tablero. | PASSED
PU-BRD-03 | TestAddMemberToBoard | synthetic membership | Verifica la conversión de una membresía sintética a una membresía normal. | PASSED
PU-BRD-04 | TestPatchBoard | title patch | Verifica la actualización correcta del título de un tablero. | PASSED
PU-BRD-05 | TestPatchBoard | open board without users | Verifica el cambio de tipo a tablero abierto sin miembros asociados. | PASSED
PU-BRD-06 | TestPatchBoard | private board without users | Verifica el cambio de tipo a tablero privado sin miembros asociados. | PASSED
PU-BRD-07 | TestPatchBoard | open board single user | Verifica el cambio a tablero abierto con un usuario asociado. | PASSED
PU-BRD-08 | TestPatchBoard | private board single user | Verifica el cambio a tablero privado con un usuario asociado. | PASSED
PU-BRD-09 | TestPatchBoard | open board existing member | Verifica el manejo correcto de usuarios que ya poseen membresía. | PASSED
PU-BRD-10 | TestPatchBoard | private board existing member | Verifica el manejo correcto de miembros existentes al cambiar el tipo del tablero. | PASSED
PU-BRD-11 | TestPatchBoard | channel without permission | Verifica que se rechace la operación cuando el usuario no posee permisos sobre el canal. | PASSED
PU-BRD-12 | TestPatchBoard | channel with permission | Verifica la asociación correcta de un canal cuando existen permisos suficientes. | PASSED
PU-BRD-13 | TestPatchBoard | remove channel without permission | Verifica que se rechace la eliminación de un canal cuando no existen permisos suficientes. | PASSED
PU-BRD-14 | TestGetBoardCount | base case | Verifica la obtención correcta de la cantidad total de tableros. | PASSED
PU-BRD-15 | TestBoardCategory | default category creation | Verifica la creación automática de la categoría predeterminada cuando no existe. | PASSED
PU-BRD-16 | TestDuplicateBoard | duplicate board | Verifica la duplicación correcta de un tablero y sus bloques asociados. | PASSED
PU-BRD-17 | TestDuplicateBoard | duplicate template board | Verifica la duplicación de un tablero como plantilla sin asignación de categoría. | PASSED
PU-BRD-18 | TestGetMembersForBoard | base case | Verifica la recuperación de miembros de un tablero. | PASSED
PU-BRD-19 | TestGetMembersForBoard | permission false | Verifica la recuperación de miembros cuando el usuario no posee permisos administrativos. | PASSED
PU-BRD-20 | TestGetMembersForBoard | permission true | Verifica la recuperación de miembros cuando el usuario posee permisos administrativos. | PASSED
PU-BRD-21 | TestGetMembersForUser | base case | Verifica la recuperación de membresías asociadas a un usuario. | PASSED
PU-BRD-22 | TestGetMembersForUser | permission false | Verifica la recuperación de membresías sin permisos administrativos. | PASSED
PU-BRD-23 | TestGetMembersForUser | permission true | Verifica la recuperación de membresías con permisos administrativos. | PASSED








<h3>6. Criterios de Aceptación</h3><p>Un caso de prueba será considerado satisfactorio cuando:</p><ul><li><p>El resultado obtenido coincida con el resultado esperado.</p></li><li><p>No se presenten errores inesperados durante la ejecución.</p></li><li><p>Las validaciones implementadas funcionen correctamente.</p></li><li><p>Se incremente la cobertura de código del módulo evaluado.</p></li></ul><h3>7. Resultados Esperados</h3><p>Se espera que la implementación de los casos de prueba definidos permita incrementar significativamente la cobertura del proyecto, mejorando la calidad del software y proporcionando evidencia objetiva sobre la correcta operación de los módulos seleccionados.</p><p>Asimismo, los resultados obtenidos servirán como base para futuras actividades de mantenimiento y ampliación de la suite de pruebas automatizadas del proyecto.</p></body></html><!--EndFragment-->
</body>
</html>