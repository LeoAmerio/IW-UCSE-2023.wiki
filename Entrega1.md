
### 1. El Proyecto 
Este proyecto trata de un sitio web de gestion para medicos y sus asistentes, donde cada medico podra tener una propia cuenta donde vera todos sus pacientes y podra acceder de manera mas rapida a sus historiales clinicos. Y para los asistentes/secretarios podran ver una vista general de los medicos con los que trabaja para poder realizar distintas acciones como asignar un turno a un paciente con un medico, mover la fecha de una consulta o dar de baja un turno. La principal motivacion de este proyecto es poder acercar una solucion digital a un mundo que aun en gran parte se moviliza a lapiz y papel y llamadas telefonicas ademas de agilizar el acceso a la informacion en caso de emergencias.

### 2. Analisis Competitivo
> [Docturno](https://www.docturno.com/): Es la mejor esteticamente y la mas amigable con el usuario por su facilidad a la hora de solicitar turno, ademas de que es la unica que cuenta con un chatbot para consultas. Sus principales desventajas radican en que la seccion de filtros es confusa ya que la funcionalidad de los filtros no es la mejor ( por ejemplo para filtrar por ubicacion, debes escribir el nombre completo de tu ciudad, no lanza sugerencias a medida que vas escribiendo, rafae indicara que no hay ciudades con ese nombre. Y si conseguiste filtrar bien por ubicaciones el problema se replica en la seccion de 'Nombre' ya que Martfor no existe cuando hay un medico llamado Martfortt, por 1 o 2 letras ya podrias no encontrar a tu medico o creer que no se encuentra en el sitio web), ademas que su mapa de medicos no muestra a todos en el y si en una lista de medicos, ingresas al perfil de uno de ellos, ese perfil no tiene un boton de volver atras, con lo cual te obliga a volver al inicio, teniendo que repetir el proceso de busqueda y filtrado.

> [Turnosmedicosonline](https://www.turnosmedicosonline.com/turnos/index.php/turnos): Es gratuita, con una gran cantidad de medicos asociados a ella. Aunque su seccion de filtros es mala ( recarga automaticamente por cada cuadro que se completa, interrumpiendo al usuario y quitandole sentido al boton de buscar ), no permite desde la misma web crear una cuenta ni como medico ni como usuario comun y muy pocos medicos cuentan con la opcion 'Soliciar turno'.

> [Doctoralia](https://www.doctoraliar.com/): Muy buena UI, muy similar a docturno, contiene un mapa completo con las ubicaciones de los medicos y en cuanto a la vista de perfil de medico o centro medico contiene la mejor de los 3 casos analizados, muy completo perfil, aparentemente personalizable donde uno puede encontrar desde la experiencia de un medico, reseñas de otros pacientes ( incluida una valoracion echa por otros especialistas ), direcciones en caso de haber mas de una, y reservas online. Aunque cuanta con el mismo defecto de que los perfiles no cuentan con boton de volver atras, ademas que cada ves que la pagina se recarga muestra un recuadro azul, cuyas opciones dentro son opcionales y se puede cerrar, esto se torna molesto si se recarga reiteradas veces la pagina ( podria ocurrir al querer ingresar a 3 perfiles y volver al inicio ) y muestra la paginacion a partir de 18 medicos, lo cual se podria considerar excesivo dado el tamaño que ocupa la carta de cada medico y el scroll largo que genera hasta llegar al paginador, que tampoco permite mostrar cantidad de medicos por pagina que quiere ver, parece ser un numero fijo. 

### 3.
* **Clases de usuarios:** La aplicacion es apuntada a un publico bastante general que a partir de una edad aproximada de 17/18 años hasta edades ya muy adultas. 
   * **Perfiles de Usuarios:** 
      * Padre/Madre: El principal usuario que nos encontramos en este tipo de sitios es el padre/madre que busca una solucion facil y rapida, teniendo en cuenta que por lo general cuentan con tiempo limitado la mayor parte del tiempo, para poder acceder a un turno medico para ellos o sus hijos sin tener que acudir al lugar o llamar ( lo que en ocaciones tambien incurre en una perdida de tiempo innecesaria ) solo para agendar una fecha.
      * Joven Adulto: Persona de 16 17 años en adelante que busca comenzar a independizarse de sus padres y hacerse cargo de sus asuntos personales de forma autonoma
      * Adulto mayor: Este tipo de perfil por lo general tiende a tener dificultades de movimiento, por lo cual evitar tramites innecesarios es crucial para ellos.

### 4.
### Escenario de Uso 1: Agendar una cita médica de forma rápida y conveniente
_Necesidad:_ Un padre/madre joven que necesita programar una cita médica para su hijo que está enfermo y no desea perder tiempo llamando por teléfono o yendo personalmente al consultorio.
_**Pasos para Resolver la Necesidad:**_
1. Ingresar a la página web del sitio de gestión médica.
2. Iniciar sesión con las credenciales de usuario.
3. En la vista principal, seleccionar la opción de "Agendar Cita".
4. Elegir el médico que se necesita visitar, basado en la especialidad y disponibilidad.
5. Seleccionar la fecha y hora deseada para la cita, visualizando las opciones disponibles en el calendario.
6. Confirmar la cita y recibir una notificación de confirmación por correo electrónico o mensaje de texto.
7. En caso de emergencia, tener acceso instantáneo a la información médica previa del paciente para compartir con el médico en la consulta.

### Escenario de Uso 2: Gestión de turnos y consultas por parte de un asistente/secretario
_Necesidad:_ Un asistente/secretario de un médico necesita administrar y coordinar las citas y consultas de múltiples pacientes y médicos de manera eficiente.
_Pasos para Resolver la Necesidad:_
1. Ingresar al sitio de gestión médica con las credenciales de asistente/secretario.
2. Acceder a la vista general de médicos asignados al asistente.
3. Visualizar las citas programadas para cada médico y su disponibilidad.
4. Asignar nuevos turnos a los pacientes, seleccionando al médico y una hora disponible.
5. Reagendar o modificar una cita existente según la solicitud del paciente o del médico.
6. Cancelar una cita si es necesario, con la opción de notificar al paciente automáticamente.
7. Actualizar el historial de consultas y tratamientos del paciente después de cada visita.

### Escenario de Uso 3: Acceso simplificado a historiales clínicos para adultos mayores
_Necesidad:_ Un adulto mayor con dificultades de movimiento y que necesita un seguimiento médico regular busca acceder a su historial clínico y agendar citas sin tener que desplazarse físicamente.
_Pasos para Resolver la Necesidad:_
1. Abrir el navegador y acceder al sitio web de gestión médica.
2. Iniciar sesión en la cuenta personal del paciente.
3. Visualizar la lista de citas programadas y recordatorios de consultas.
4. Acceder al historial clínico completo, incluyendo diagnósticos, tratamientos anteriores y resultados de exámenes.
5. Agendar nuevas citas médicas eligiendo un médico y una fecha conveniente.
6. Solicitar asistencia si se enfrenta a dificultades técnicas a través de la función de soporte en línea.
7. Tener la tranquilidad de que en caso de emergencia, los médicos tendrán acceso rápido a su historial clínico y podrán brindar el tratamiento adecuado.
