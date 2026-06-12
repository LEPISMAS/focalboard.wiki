<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Especificación de Pruebas Unitarias</h1><h2>Proyecto: Focalboard</h2><h3>1. Introducción</h3><p>El presente documento describe la especificación de las pruebas unitarias planificadas para el proyecto Focalboard. Estas pruebas tienen como finalidad validar el correcto funcionamiento de componentes individuales del sistema y contribuir al incremento de la cobertura del código fuente.</p><p>Las pruebas se enfocan principalmente en módulos pertenecientes a la lógica de negocio y a la capa de servicios del servidor, los cuales representan funcionalidades críticas para la operación de la plataforma. La ejecución de estas pruebas permitirá detectar errores tempranamente, validar el comportamiento esperado de las funciones y mejorar la mantenibilidad del proyecto.</p><h3>2. Objetivos</h3><h4>Objetivo General</h4><p>Incrementar la cobertura de pruebas unitarias del proyecto Focalboard mediante la implementación de casos de prueba orientados a los módulos más relevantes del sistema.</p><h4>Objetivos Específicos</h4><ul><li><p>Validar el comportamiento de funciones críticas de la aplicación.</p></li><li><p>Verificar el manejo adecuado de errores y condiciones límite.</p></li><li><p>Comprobar la correcta manipulación de datos dentro de los módulos evaluados.</p></li><li><p>Incrementar progresivamente la cobertura de código hasta alcanzar el objetivo establecido para el proyecto.</p></li><li><p>Generar evidencia técnica del proceso de validación realizado.</p></li></ul><h3>3. Alcance</h3><p>Las pruebas unitarias definidas en este documento abarcan módulos pertenecientes a la capa de aplicación y a la capa API del servidor de Focalboard.</p><p>Los módulos seleccionados incluyen funcionalidades relacionadas con:</p><ul><li><p>Gestión de bloques.</p></li><li><p>Gestión de miembros.</p></li><li><p>Importación de información.</p></li><li><p>Exportación de información.</p></li><li><p>Gestión de tableros.</p></li><li><p>Gestión de tarjetas.</p></li></ul><p>No se consideran pruebas de integración, pruebas de interfaz gráfica, pruebas de rendimiento ni pruebas de aceptación de usuario.</p><h3>4. Estrategia de Pruebas</h3><p>La estrategia empleada consiste en evaluar funciones individuales de manera aislada mediante el uso del framework de pruebas integrado en el lenguaje Go.</p><p>Para cada caso de prueba se consideran:</p><ul><li><p>Escenarios válidos.</p></li><li><p>Escenarios inválidos.</p></li><li><p>Condiciones límite.</p></li><li><p>Manejo de errores.</p></li><li><p>Resultados esperados.</p></li></ul><p>Las pruebas se desarrollarán utilizando mocks y estructuras auxiliares cuando sea necesario aislar dependencias externas.</p><h3>5. Casos de Prueba Unitarios</h3>
<h4>Módulo: Blocks</h4>

Código | Función de Prueba | Escenario | Descripción | Resultado
-- | -- | -- | -- | --
PU-BRD-01 | TestInsertBlock | success scenario | Verifica que se inserte correctamente un bloque cuando el tablero existe y la operación de almacenamiento es exitosa. | PASSED
PU-BRD-02 | TestInsertBlock | error scenario | Verifica que se retorne un error cuando falla la inserción del bloque en el almacenamiento. | PASSED
PU-BRD-03 | TestPatchBlocks | patchBlocks success scenario | Verifica que la actualización masiva de bloques se realice correctamente cuando los bloques existen y la operación es válida. | PASSED
PU-BRD-04 | TestPatchBlocks | patchBlocks error scenario | Verifica que se retorne un error cuando no se encuentran los bloques a actualizar. | PASSED
PU-BRD-05 | TestDeleteBlock | success scenario | Verifica que un bloque pueda eliminarse correctamente y que se generen las notificaciones correspondientes. | PASSED
PU-BRD-06 | TestDeleteBlock | error scenario | Verifica que se retorne un error cuando falla la eliminación del bloque. | PASSED
PU-BRD-07 | TestUndeleteBlock | success scenario | Verifica que un bloque eliminado pueda restaurarse correctamente desde el historial. | PASSED
PU-BRD-08 | TestUndeleteBlock | error scenario | Verifica que se retorne un error cuando falla la restauración de un bloque eliminado. | PASSED
PU-BRD-09 | TestInsertBlocks | success scenario | Verifica la inserción correcta de múltiples bloques pertenecientes al mismo tablero. | PASSED
PU-BRD-10 | TestInsertBlocks | error scenario | Verifica que se retorne un error cuando falla la inserción de alguno de los bloques. | PASSED

<h4>Módulo: Blocks</h4>







<h3>6. Criterios de Aceptación</h3><p>Un caso de prueba será considerado satisfactorio cuando:</p><ul><li><p>El resultado obtenido coincida con el resultado esperado.</p></li><li><p>No se presenten errores inesperados durante la ejecución.</p></li><li><p>Las validaciones implementadas funcionen correctamente.</p></li><li><p>Se incremente la cobertura de código del módulo evaluado.</p></li></ul><h3>7. Resultados Esperados</h3><p>Se espera que la implementación de los casos de prueba definidos permita incrementar significativamente la cobertura del proyecto, mejorando la calidad del software y proporcionando evidencia objetiva sobre la correcta operación de los módulos seleccionados.</p><p>Asimismo, los resultados obtenidos servirán como base para futuras actividades de mantenimiento y ampliación de la suite de pruebas automatizadas del proyecto.</p></body></html><!--EndFragment-->
</body>
</html>