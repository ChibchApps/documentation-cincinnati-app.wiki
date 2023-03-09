# Modulo académico - Pedcard
## Entidades

**LECCIONES** - es la asociación de un espacio horario, un grupo, un instructor y una unidad. debe contener una caja de comentarios, tener un tipo(lección común(las que componen unidades), lección de Viewpoints o de propósito general o review) y las asistencias de estudiantes.

**ESPACIO HORARIO** - debe contener una hora o tiempo y fecha especifica de una o mas lecciones. debe ir asociado a lección y posiblemente a un grupo.

**UNIDADES** - contiene varias lecciones, pertenecen a un material o libro, un numero de unidades componen un modulo lectivo calificable en un reporte y contiene temas(cada tema tiene puntos).

**LIBRO o MATERIAL** - puede contener muchas unidades, módulos calificables, temas(cada tema tiene puntos) y Viewpoints. debe estar asociado a un grupo y a un nivel.

**NIVEL** - puede estar asociado a un materia o libro

**ACTIVIDADES** - pueden ser evaluaciones o presentaciones, debe estar asociada lecciones.

**CALIFICACIONES DE UNIDADES (NOTAS)** - contiene habilidades calificables(pronunciación, gramática, fluidez, vocabulario, comprensión y presentación oral), el identificador del grupo, el estudiante, el instructor(docente) y la unidad.

**SETTINGS DEL REPORTE** - contiene las calificaciones de las unidades para su composición parcial o final, las asistencias acumuladas de las unidades. debe mostrar un mensaje por cada habilidad calificable que varia dependiendo del porcentaje obtenido.

**ENTIDAD MENSAJE** - contiene mensajes que se mostraran en el reporte dependiendo del porcentaje obtenido de las habilidades calificables(pronunciación, gramática, fluidez, vocabulario, comprensión y presentación oral), también, los mensajes de descripción del nivel actual cursado (este se puede ver al final del reporte de progreso) debe ir asociado a reporte de progreso y al grupo 

**GENERACION DE REPORTE** - se puede generar reporte de progreso parcial o final del nivel cursado por el estudiante y reporte de asistencias individuales o grupales. debe contener los promedios equivalentes de cada item y va asociado con los settings del reporte, unidades, persona o usuario, grupo y mensaje.

**GRUPOS** - contiene numero de lecciones vendidas, material académico (libro), lecciones por unidad, Viewpoints*, lecciones de review* y el tamaño de los módulos* (* depende de si material o libro requiere). el calculo de lecciones por unidad se realiza con las lecciones vendidas entre el numero de unidades del material. el numero de lecciones vendidas debe ser igual a la suma las lecciones por unidad + Viewpoints + lecciones de review. debe ir asociado con usuario, pace y control de notas.

**PACE (paso o ritmo)** - debe ir asociado a un grupo. esto indica el estado en el que se encuentra el grupo (behind(atrasado) ahead(adelantado) on pace(ritmo normal))

**PERSONAS** - pueden pertenecer a uno o mas cursos, pueden tener uno o mas roles.

**ROLES** - roles(estudiante, instructor, administrativo, administrador global) uno o varios rol pueden ser asignados a un usuario de la empresa, cada rol tiene sus alcances permisivos. debe ir asociado a usuario y/o persona.

**ENTIDAD USUARIO** - seria necesaria para el sign in, el sign out, sign up and forgot password. debe almacenar la información de registro de cada usuario, va unida con la entidad persona.

**CONTROL DE ACCESO** - **Administrador global**: accede a todas las funcionalidades y módulos del aplicativo. también podrá asignar permisos específicos. **Administrativo e Instructor**: accede a módulos específicos y de su área de funciones (actualizar información en especifico, permisos para ver información, entre otras). genera reportes y certificados.

**NOVEDADES(programación y gestión de horario)** - contendrá las eventualidades que surjan desde los grupos, los docentes, los estudiantes y el centro de idiomas, se contemplan 2 tipos de novedades (restrictiva e informativa) y es posible agregar otros tipos. novedad de ejemplo (el instructor x esta restringido para dictar clase a x grupo, el grupo x cancela clases del día x, el instructor x se enfermo) estas novedades se deben registrar previamente y tendrán efecto aplicable a un día, un rango de fecha o fecha indefinida.  

**SESION** -  debe estar asociada a un grupo, un instructor y una novedad. _posiblemente también a una unidad_ 

**SEGUIMIENTO-AUDITORIA** - contendrá un registro (fecha y usuario) de los cambios realizados a un grupo creado y las novedades creadas
____________________________________________________________________________________________________

## Vistas
_ejemplos visuales_

**INICIO DE SESION USUARIO** - mostrará un form de inicio de sesión básico. 

![Screenshot_3](https://user-images.githubusercontent.com/105226902/223757594-7ee4d945-9704-4771-a425-656b9890b38b.jpg)


**DASHBOARD/HOME DEL MODULO** - contendrá un espacio en blanco común, un listado de los grupos y acciones determinadas por el rol del usuario(se muestran o no acciones dependiendo de ello).


![Screenshot_1](https://user-images.githubusercontent.com/105226902/222768094-6dcf1435-45a7-4797-8d73-b47de1c6fd1e.jpg)

**VISTA DEL ADMINISTRATIVO** - contendrá un espacio para acceder a los módulos que tengan permitido, en donde se visualizaran en la parte superior en forma de fila tipo botones con lista desplegable de navegación, y acceso a las vistas que tengan permiso

**VISTA DEL INSTRUCTOR** - mostrara un espacio con acceso directo a los grupos asignados los cuales serán marcados con un color que identifique su estado de pace y  de desplegara la vista de la lecciones con posibilidad de modificar solo las lecciones asignadas. a un lado de acceso directo tendrán un botón que almacenara el link de la clase virtual y lo redireccionara a la plataforma de video conferencia cuando se cumpla la hora de inicio de la clase, donde este será el encargado de iniciar la sesión. tendrá un espacio donde se mostrara los grupos asignados para el día siguiente

**VISTA DE LA LECCION** - en esta vista el instructor podrá iniciar y finalizar la lección. así mismo, ingresar y guardar la información recopilada de la clase (asistencias, actividades y caja de comentarios).

**VISTA DENTRO DEL GRUPO/TARJETA PEDAGOGICA(PEDCARD)** - se compone de una fila con el nombre de los integrantes del curso, la cantidad de lecciones que contiene el grupo (donde se vean las asignadas y no asignadas) en forma de columna.

**VISTA DEL HORARIO** - aquí se mostrara un listado de los grupos que toman clase el día siguiente al día de creación del horario de clases y el listado de instructores disponibles, en donde se procederá a hacer la asignación instructor con grupo y se tendrá en cuenta las novedades y la sesión.

**VISTA DEL CONTROL DE NOTAS** - se mostrara un filtro para ubicar el grupo y la unidad. luego se despliega en forma de columna los estudiantes pertenecientes al grupo, y el una fila se adicionara el valor para cada habilidad calificable
![Screenshot_4](https://user-images.githubusercontent.com/105226902/223848183-c0cbf780-4d3d-45ac-a866-1ec4e69af564.jpg)


**VISTA DEL ESTUDIANTE** - se mostrara un espacio donde se visualizara el curso al cual pertenece, junto con los detalles del mismo. tendrán un botón que almacenara el link de la clase virtual y lo redireccionara a la plataforma de video conferencia cuando se cumpla la hora de inicio de la clase.

**VISTA DE NOVEDADES** - esta vista debe tener una opción desplegable donde aparezcan los tipos de novedades y se pueda seleccionar. dependiendo del tipo de novedad deberá aparecer una acción, restringir instructores con grupos o registrar cambios o novedades de programación de grupos

**VISTA DEL REPORTE** -  

**VISTA DE LA SESION** - 


