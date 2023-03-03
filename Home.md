# Modulo académico - Pedcard
## Entidades

**LECCIONES** - es la asociación de un espacio horario, un grupo, un instructor y una unidad. debe contener una caja de comentarios, tener un tipo(lección común(las que componen unidades), lección de Viewpoints o de propósito general o review) y las asistencias de estudiantes.

**ESPACIO HORARIO** - debe contener una hora o tiempo y fecha especifica de una o mas lecciones.

**UNIDADES** - contiene varias lecciones, pertenecen a un material, un numero de unidades componen un modulo lectivo calificable en un reporte y contiene temas(cada tema tiene puntos).

**LIBRO o MATERIAL** - puede contener muchas unidades, módulos calificables, temas(cada tema tiene puntos) y Viewpoints.

**ACTIVIDADES** - pueden ser evaluaciones o presentaciones

**CALIFICACIONES DE UNIDADES** - contiene habilidades calificables(pronunciación, gramática, fluidez, vocabulario, comprensión y presentación oral), el identificador del grupo, el estudiante, el instructor(docente) y la unidad.

**SETTINGS DEL REPORTE** - contiene las calificaciones de las unidades para su composición parcial o final, las asistencias acumuladas de las unidades. debe mostrar un mensaje por cada habilidad calificable que varia dependiendo del porcentaje obtenido.

**GENERACION DE REPORTE** - se puede generar reporte de progreso parcial o final del nivel cursado por el estudiante y reporte de asistencias individuales o grupales.

**GRUPOS** - contiene numero de lecciones vendidas, material académico (libro), lecciones por unidad, Viewpoints*, lecciones de review* y el tamaño de los módulos* (* depende de si material o libro requiere). el **Pace** del grupo se calcula curso del mismo. el numero de lecciones vendidas debe ser igual a la suma las lecciones por unidad + Viewpoints + lecciones de review.

**PERSONAS** - pueden pertenecer a uno o mas cursos, pueden tener uno o mas roles.

**ROLES** - roles(estudiante, instructor, administrativo, administrador global) uno o varios rol pueden ser asignados a un usuario de la empresa, cada rol tiene sus alcances permisivos.

**ENTIDAD USUARIO** - seria necesaria para el sign in, el sign out, sign up and forgot password.

**CONTROL DE ACCESO** - **Administrador global**: accede a todas las funcionalidades y módulos del aplicativo. también podrá asignar permisos específicos. **Administrativo e Instructor**: accede a módulos específicos y de su área de funciones (actualizar información en especifico, permisos para ver información, entre otras). genera reportes y certificados.
____________________________________________________________________________________________________

**DASHBOARD/HOME DEL MODULO** - contendrá un espacio en blanco común, un listado de los grupos y acciones determinadas por el rol del usuario(se muestran o no acciones dependiendo de ello).

_ejemplo visual_
![Screenshot_1](https://user-images.githubusercontent.com/105226902/222768094-6dcf1435-45a7-4797-8d73-b47de1c6fd1e.jpg)

**VISTA DENTRO DEL GRUPO/TARJETA PEDAGOGICA(PEDCARD)** - se compone de una fila con el nombre de los integrantes del curso, la cantidad de lecciones que contiene el grupo.

**VISTA DEL INSTRCUTOR** - 
