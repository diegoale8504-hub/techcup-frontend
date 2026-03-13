# Actores del Sistema

## Jugador
- Estudiante.
- Profesor.
- Personal Administrativo.
- Graduado.
- Familiar.
Usuario registrado que puede:
- Crear y gestionar su perfil.
- Unirse a equipos.
- Consultar información del torneo.
- Realizar pagos de inscripción.
- Ser capitan.

## Capitán 
Jugador con permisos adicionales para:
- Crear equipos.
- Invitar jugadores.
- Gestionar el plantel del equipo.

## Organizador
Responsable de la gestión del torneo. Puede:
- Verificar pagos.
- Publicar reglamentos y calendarios.
- Registrar resultados de partidos.
- Gestionar estadísticas y posiciones.

## Administrador
Tiene control total del sistema.

## Arbitro.
Vizualisa la informacion de los partidos a arbitrar.

- Consultar Fecha y hora del partido a arbitrar.
- Cancha en la cual se desarrollará el partido.
- Consultar Equipos que disputarán el partido.


# Requerimientos Funcionales

## RF1 – Registro de usuario

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe permitir que un usuario cree una cuenta proporcionando su información básica. |
| Entradas | Nombre, Correo institucional, Contraseña |
| Proceso| 1. Validar que el correo pertenezca a la universidad. 2. Verificar que el usuario no exista previamente. 3. Almacenar la información en la base de datos. |
| Salidas | Confirmación de registro exitoso. |
| Actores | Estudiante, Profesor, Personal Administrativo, Familiar, Graduado |
| Precondiciones | El usuario no debe estar registrado previamente. El correo debe ser institucional. |



Diagrama de casos de uso:

![img.png](images/registrarse.png)

Historias de usuario:

 - Como estudiante, quiero registrarme con mis datos para poder participar en el torneo.
 - Como profesor, quiero registrarme con mis datos para poder participar en el torneo.
 - Como personal administrativo, quiero registrarme con mis datos para poder participar en el torneo.
 - Como familiar, quiero registrarme con mis datos para poder participar en el torneo.
 - Como graduado, quiero registrarme con mis datos para poder participar en el torneo.


## RF2 – Inicio de sesión


| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe permitir que los usuarios autenticados accedan a su cuenta. |
| Entradas | Correo electrónico, Contraseña |
| Proceso | 1. Validar las credenciales contra la base de datos. 2. Generar sesión activa para el usuario. 3. Redirigir al panel según el rol del usuario. |
| Salidas | Acceso al sistema con vista personalizada según rol. |
| Actores | Estudiante, Profesor, Personal Administrativo, Familiar, Graduado, Administrador, Organizador, Árbitro, Capitán |
| Precondiciones | El usuario debe estar registrado en el sistema. |


Diagrama de casos de uso:

![img.png](images/InicioSesion.png)

Historias de usuario:

 - Como estudiante registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como personal administrativo registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como graduado registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como familiar registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como administrador registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como organizador registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como arbitro registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como capitan registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.
 - Como profesor registrado, quiero iniciar sesion con mi correo y contraseña para acceder a mis funciones segun mi rol.

## RF3 – Perfil de jugador

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe permitir a cada usuario visualizar y editar su perfil de jugador. |
| Entradas | Foto de perfil, Posición en la que juega, Semestre actual, Datos personales adicionales |
| Proceso | 1. El usuario accede a su perfil. 2. Edita los campos deseados. 3. El sistema valida y guarda los cambios. |
| Salidas | Perfil actualizado visible para otros usuarios del sistema. |
| Actores | Jugador |
| Precondiciones | El usuario debe haber iniciado sesión. |

Información del Perfil:
- Nombre completo
- Foto de perfil
- Posición de juego
- Equipo actual
- Semestre / Programa académico
- Estadísticas personales (goles, partidos jugados, tarjetas)

Diagrama de casos de uso:

![img.png](images/perfil%20jugador.png)

Historias de usuario:

 - Como jugador, quiero ver y editar mi perfil para mantener actualizada mi informacion como foto, pocision en la que juego, semestre en el que estoy, etc.

## RF4 – Roles de usuario

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe manejar diferentes tipos de usuarios con distintos permisos y vistas personalizadas. |
| Entradas | Tipo de rol asignado al registrar o por el administrador |
| Proceso | 1. Al iniciar sesión, el sistema identifica el rol del usuario. 2. Habilita o restringe las funcionalidades según el rol. 3. Muestra la interfaz correspondiente. |
| Salidas| Interfaz y funcionalidades ajustadas al rol del usuario. |
| Actores | Administrador, Organizador, Capitán, Jugador, Árbitro |
| Precondiciones | El usuario debe estar registrado con un rol definido. |


## RF5 – Creación de equipo

| Campo | Detalle |
|-------|---------|
| Descripción | Un usuario con rol de capitán puede crear un equipo dentro del sistema. |
| Entradas | Nombre del equipo, Logo del equipo, Colores del equipo |
| Proceso | 1. El capitán completa el formulario de creación. 2. El sistema valida que el nombre no esté en uso. 3. Se crea el equipo y se asigna al capitán como líder. |
| Salidas | Equipo creado y visible en el sistema. El capitán queda vinculado como líder del equipo. |
| Actores | Capitán |
| Precondiciones | El usuario debe tener rol de Capitán. El nombre del equipo debe ser único. |


Diagrama de casos de uso:

![img.png](images/CrearEquipo.png)

Historias de usuario:

- Como capitan, quiero crear un equipo con nombre, escudo y colores para inscribir a mi grupo en el torneo.


## RF6 – Búsqueda de jugadores

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe permitir buscar jugadores registrados para invitarlos a un equipo. |
| Entradas | Filtros: Nombre, Posición, Facultad o Programa académico, Semestre |
| Proceso | 1. El capitán accede al buscador de jugadores. 2. Aplica los filtros deseados. 3. El sistema retorna los jugadores que coinciden con los criterios. |
| Salidas | Listado de jugadores que cumplen los filtros aplicados, con opción de invitar. |
| Actores | Capitán |
| Precondiciones | El capitán debe tener un equipo creado. |


Diagrama de casos de uso:

![img.png](images/FiltrarJugadores.png)

Historias de usuario:

- Como capitan, quiero filtrar jugadores sin equipo por posicion, programa y semestre para encontrar perfiles que encajen en mi plantilla.


## RF7 – Invitación a jugadores

| Campo | Detalle |
|-------|---------|
| Descripción | El capitán de un equipo puede enviar invitaciones a jugadores registrados para que se unan al equipo. |
| Entradas | Selección del jugador a invitar |
| Proceso| 1. El capitán selecciona un jugador del buscador. 2. El sistema envía una notificación de invitación al jugador. 3. El jugador acepta o rechaza la invitación. 4. El sistema actualiza el estado de la invitación. |
| Salidas | Invitación enviada con estado actualizado. Si es aceptada, el jugador se une al equipo. |
| Actores | Capitán, Jugador |
| Precondiciones | El jugador no debe pertenecer a otro equipo activo. |


Diagrama de casos de uso:

![img.png](images/Invitar%20jugadores.png)

Historias de usuario:

- Como capitan, quiero enviar invitaciones a jugadores disponibles para conformar mi equipo.



## RF8 – Gestión de plantel

| Campo | Detalle |
|-------|---------|
| Descripción | El capitán puede administrar los jugadores que pertenecen a su equipo. |
| Entradas | Jugador a agregar, eliminar o modificar; nueva posición asignada |
| Proceso | 1. El capitán accede al panel de gestión del plantel. 2. Selecciona la acción (agregar, eliminar, modificar posición). 3. El sistema actualiza el plantel y notifica al jugador afectado. |
| Salidas | Plantel actualizado visible para todos los miembros del equipo. |
| Actores | Capitán |
| Precondiciones | El equipo debe existir y el capitán debe ser el líder del equipo. |



Diagrama de casos de uso:

![img.png](images/GestionarPlantel.png)

Historias de usuario:

- Como capitan, quiero ver y gestionar la lista de jugadores de mi equipo para cumplir las alineaciones reglamentarias.


## RF9 – Visualización de alineación

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe permitir al capitán definir y visualizar la alineación del equipo para los partidos. |
| Entradas | Jugadores seleccionados del plantel, posiciones en el campo |
| Proceso | 1. El capitán selecciona los jugadores titulares y suplentes. 2. Asigna posiciones en el campo. 3. El sistema guarda y muestra la alineación visualmente. |
| Salidas | Vista gráfica de la alineación del equipo sobre el campo de juego. |
| Actores | Capitán, Jugador |
| Precondiciones | El equipo debe tener al menos el número mínimo de jugadores reglamentarios. |


Diagrama de casos de uso:

![img.png](images/Definir%20alineacion.png)

Historias de usuario:

- Como capitan, quiero definir y ver la alineacion de mi equipo para planificar la tactica del juego.


## RF10 – Baja de jugador

| Campo | Detalle |
|-------|---------|
| Descripción | Un jugador puede solicitar darse de baja de su equipo actual para quedar disponible y unirse a otro. |
| Entradas | Solicitud de baja por parte del jugador |
| Proceso | 1. El jugador solicita su baja desde su perfil. 2. El sistema notifica al capitán. 3. El capitán confirma o el sistema aprueba automáticamente tras un período. 4. El jugador queda desvinculado del equipo. |
| Salidas | Jugador desvinculado del equipo y disponible para nuevas invitaciones. |
| Actores | Jugador, Capitán |
| Precondiciones | El jugador debe pertenecer a un equipo activo. |


Diagrama de casos de uso:

![img.png](images/SolicitarBaja.png)

Historias de usuario:

- Como jugador quiero solicitar salirme del equipo para poder jugar con otro.


## RF11 – Carga de comprobante

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe permitir a los capitanes cargar comprobantes de pago de inscripción. |
| Entradas | Archivo de comprobante (imagen o PDF), monto pagado, fecha de pago |
| Proceso | 1. El capitán accede al módulo de pagos. 2. Carga el archivo del comprobante. 3. El sistema almacena el archivo y lo marca como pendiente de verificación. |
| Salidas | Comprobante cargado con estado "Pendiente" y notificación al organizador. |
| Actores | Capitán, Organizador |
| Precondiciones | El equipo debe estar creado. El torneo debe estar en período de inscripción. |


Formatos permitidos
- Imagen
- PDF

Diagrama de casos de uso:

![img.png](images/Comprobante%20pago.png)

Historias de usuario:

- Como capitan quiero subir el comprobante de pago para que el organizador pueda verificarlo.


## RF12 – Verificación de pago

| Campo | Detalle |
|-------|---------|
| Descripción | El organizador debe poder revisar y verificar los comprobantes de pago cargados por los capitanes. |
| Entradas | Comprobante cargado, decisión del organizador (aprobar o rechazar), motivo de rechazo |
| Proceso | 1. El organizador accede al panel de pagos pendientes. 2. Revisa el comprobante cargado. 3. Aprueba o rechaza indicando el motivo. 4. El sistema actualiza el estado y notifica al capitán. |
| Salidas | Estado del pago actualizado. Notificación enviada al capitán. |
| Actores | Organizador, Capitán |
| Precondiciones | Debe existir al menos un comprobante en estado "Pendiente". |

Estados del pago
- Pendiente
- Aprobado
- Rechazado

Diagrama de casos de uso:

![img.png](images/Verificacion%20Comprobante.png)

Historias de usuario:

- Como organizador quiero revisar los comprobantes de pago y cambiar su estado para controlar las inscripciones.


## RF13 – Notificación de estado

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe notificar automáticamente al capitán cuando el estado de su pago cambie. |
| Entradas | Cambio de estado del pago por parte del organizador |
| Proceso | 1. El organizador modifica el estado del pago. 2. El sistema genera una notificación automática. 3. La notificación es enviada al capitán del equipo. |
| Salidas | Notificación recibida por el capitán con el nuevo estado y, en caso de rechazo, el motivo. |
| Actores | Capitán, Organizador |
| Precondiciones | Debe existir un pago con cambio de estado registrado. |


Diagrama de casos de uso:

![img.png](images/Recibir%20Notificacion.png)

Historias de usuario:

- Como capitan, quiero recibir una notificacion cuando el estado  de mi pago cambie para saber si mi equipo esta inscrito.


## RF14 – Historial de pagos

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe permitir consultar el historial completo de pagos realizados durante el torneo. |
| Entradas | Filtros: estado del pago, equipo, fecha |
| Proceso | 1. El organizador accede al módulo de historial de pagos. 2. Aplica filtros según necesidad. 3. El sistema muestra el listado de pagos con sus estados. |
| Salidas | Listado filtrado de pagos con su estado, equipo, monto y fecha. |
| Actores | Organizador |
| Precondiciones | Deben existir registros de pagos en el sistema. |

Diagrama de casos de uso:

![img.png](images/Historial%20de%20pagos.png)

Historias de usuario:

- Como organizador, quiero ver el historial completo de pagos con filtros para controlar elm estado financiero del torneo.



## RF15 – Publicación de calendario

| Campo | Detalle |
|-------|---------|
| Descripción | El organizador puede publicar el calendario oficial del torneo con fechas, horarios y canchas. |
| Entradas | Fechas de los partidos, horarios, canchas asignadas, equipos enfrentados |
| Proceso | 1. El organizador crea o actualiza el calendario desde el panel de administración. 2. El sistema valida que no haya conflictos de horario o cancha. 3. Se publica y se notifica a los participantes. |
| Salidas | Calendario publicado y visible para todos los usuarios. Notificaciones enviadas. |
| Actores | Organizador, Jugador, Capitán, Árbitro |
| Precondiciones | Los equipos inscritos deben estar confirmados con pago aprobado. |

Diagrama de casos de uso:

![img.png](images/publicar%20calendario.png)

Historias de usuario:

- Como organizador, quiero publicar el calendario del torneo con fechas, horarios y canchas para que los participantes esten informados.


## RF16 – Publicación del reglamento

| Campo | Detalle |
|-------|---------|
| Descripción | El organizador puede publicar y actualizar el reglamento oficial del torneo. |
| Entradas | Documento del reglamento, versión del reglamento |
| Proceso | 1. El organizador carga o edita el reglamento desde el panel. 2. El sistema guarda la nueva versión y la publica. 3. Se notifica a todos los participantes del cambio. |
| Salidas | Reglamento publicado y accesible para todos los usuarios. |
| Actores | Organizador, Jugador, Capitán |
| Precondiciones | El organizador debe haber iniciado sesión. |


Diagrama de casos de uso:

![img.png](images/Publicar%20Reglamento.png)

Historias de usuario:

- Como organizador, quiero publicar y actualizar el reglamento oficial para que todos los participantes se enteren.


## RF17 – Registro de partidos

| Campo | Detalle |
|-------|---------|
| Descripción | El organizador puede registrar los resultados de los partidos disputados. |
| Entradas | Equipos participantes, marcador final, goles por jugador, tarjetas (amarillas/rojas), fecha del partido |
| Proceso | 1. El organizador accede al partido correspondiente. 2. Ingresa el marcador y los eventos (goles, tarjetas). 3. El sistema actualiza estadísticas, tabla de posiciones y notifica a los equipos. |
| Salidas | Resultado registrado. Estadísticas y tabla de posiciones actualizadas automáticamente. |
| Actores | Organizador |
| Precondiciones | El partido debe estar programado en el calendario. |

Datos Que se registran:
- Equipos participantes
- Marcador
- Fecha del partido

Diagrama de casos de uso:

![img.png](images/registrar%20resultados.png)

Historias de usuario:

- Como organizador, quiero registrar el resultado de cada partido con marcador, goles por jugador y tarjetas para mantener las estadisticas actualizadas.

## RF18 – Tabla de posiciones

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe calcular y mostrar automáticamente la tabla de posiciones actualizada del torneo. |
| Entradas | Resultados de los partidos registrados |
| Proceso | 1. El sistema recalcula los puntos, diferencia de goles y estadísticas de cada equipo tras cada resultado registrado. 2. Ordena los equipos según los criterios de clasificación. 3. Publica la tabla actualizada. |
| Salidas | Tabla de posiciones ordenada y actualizada en tiempo real. |
| Actores | Todos los usuarios |
| Precondiciones | Deben existir partidos con resultados registrados. |

Criterios
- Puntos
- Diferencia de goles
- Partidos ganados

Diagrama de casos de uso:

![img.png](images/tabla%20de%20posiciones.png)

Historias de usuario:

- Como usuario quiero ver la tabla de posiciones actualizada para conocer el estado del torneo.


## RF19 – Llaves eliminatorias

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe generar y mostrar el cuadro de llaves de las fases eliminatorias del torneo. |
| Entradas | Equipos clasificados a la fase eliminatoria, semillas de clasificación |
| Proceso | 1. El organizador activa la fase eliminatoria. 2. El sistema genera automáticamente los enfrentamientos según clasificación. 3. Las llaves se publican y actualizan conforme avanzan las rondas. |
| Salidas | Cuadro de llaves visual con equipos enfrentados por ronda. |
| Actores | Usuarios |
| Precondiciones | La fase de grupos debe haber concluido con la tabla de posiciones definida. |


Diagrama de casos de uso:

![img.png](images/consultar%20llaves.png)

Historias de usuario:

- Como usuario quiero ver el cuadro de llaves de eliminacion para informarme de los equipos que se enfrentaran en cada ronda.


## RF20 – Estadísticas del torneo

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe mostrar estadísticas generales del torneo actualizadas en tiempo real. |
| Entradas | Resultados y eventos registrados en los partidos |
| Proceso | 1. El sistema consolida los datos de todos los partidos registrados. 2. Calcula rankings de goleadores, equipos con más victorias, etc. 3. Publica las estadísticas en un módulo accesible para todos. |
| Salidas | Panel de estadísticas con rankings y métricas del torneo. |
| Actores | Todos los usuarios |
| Precondiciones | Deben existir resultados registrados en el sistema. |


Ejemplos
- Goleadores
- Equipos con más victorias
- Partidos jugados

Diagrama de casos de uso:

![img.png](images/consultar%20llaves.png)

Historias de usuario:

- Como usuario quiero ver el cuadro de llaves de eliminacion para informarme de los equipos que se enfrentaran en cada ronda.


## RF21 – Historial de torneos

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe almacenar y permitir consultar la información de torneos anteriores. |
| Entradas | Selección del torneo a consultar, filtros por año o categoría |
| Proceso | 1. El usuario accede al módulo de historial. 2. Selecciona el torneo de interés. 3. El sistema muestra los resultados, campeón, estadísticas y tabla final de ese torneo. |
| Salidas | Información completa del torneo seleccionado: campeón, tabla final, goleadores, resultados. |
| Actores | Todos los usuarios |
| Precondiciones | Deben existir torneos finalizados registrados en el sistema. |


Diagrama de casos de uso:

![img.png](images/Historial%20de%20torneos.png)

Historias de usuario:

- Como usuario quiero consultar los torneos anteriores con sus resultados para ver el historial de las competencias.


## RF22 – Noticias y comunicados

| Campo | Detalle |
|-------|---------|
| Descripción | El organizador puede publicar noticias y comunicados oficiales visibles en el feed principal del sistema. |
| Entradas | Título, contenido del comunicado, imagen opcional |
| Proceso | 1. El organizador redacta y publica el comunicado desde el panel. 2. El sistema lo publica en el feed principal. 3. Se envía una notificación a todos los usuarios registrados. |
| Salidas | Comunicado publicado en el feed principal. Notificación enviada a los usuarios. |
| Actores | Organizador, Todos los usuarios |
| Precondiciones | El organizador debe haber iniciado sesión. |

Diagrama de casos de uso:

![img.png](images/Notificacion%20y%20comunicados.png)

Historias de usuario:

- Como organizador quiero publicar noticias y comunicados en el feed principal para mantener informados a los participantes.


## RF23 – Notificaciones push

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe enviar notificaciones en tiempo real a los usuarios ante eventos relevantes del torneo. |
| Entradas | Evento disparador (cambio de pago, nuevo resultado, actualización de calendario, comunicado) |
| Proceso | 1. El sistema detecta un evento relevante. 2. Genera la notificación correspondiente. 3. La envía a los usuarios afectados en tiempo real. |
| Salidas | Notificación recibida por el usuario en la aplicación. |
| Actores | Todos los usuarios |
| Precondiciones | El usuario debe tener notificaciones habilitadas en su cuenta. |


Ejemplos
- Confirmación de pago
- Cambios en el calendario
- Resultados de partidos

Diagrama de casos de uso:

![img.png](images/Notificaciones.png)

Historias de usuario:

- Como usuario quiero recibir notificaciones sobre proximos partido y resultados para estar siempre informado.

## RF24 – Interfaz de incentivos

| Campo | Detalle |
|-------|---------|
| Descripción | El sistema debe mostrar incentivos, reconocimientos y recompensas para los jugadores y equipos destacados del torneo. |
| Entradas | Estadísticas del torneo, resultados acumulados |
| Proceso | 1. El sistema calcula automáticamente los jugadores y equipos destacados. 2. Asigna insignias o reconocimientos según criterios predefinidos. 3. Muestra los incentivos en el perfil del jugador y en el panel general. |
| Salidas | Insignias y reconocimientos visibles en perfil de jugador y panel del torneo. |
| Actores | Jugador, Organizador |
| Precondiciones | Deben existir estadísticas registradas en el sistema. |


# 4. Matriz de Trazabilidad

| ID | Requerimiento | Actor Principal | Prioridad | Complejidad |
|----|---------------|-----------------|-----------|-------------|
| RF1 | Registro de usuario | Jugador | Alta | Media |
| RF2 | Inicio de sesión | Todos | Alta | Baja |
| RF3 | Perfil de jugador | Jugador | Alta | Media |
| RF4 | Roles de usuario | Administrador | Alta | Alta |
| RF5 | Creación de equipo | Capitán | Alta | Media |
| RF6 | Búsqueda de jugadores | Capitán | Media | Media |
| RF7 | Invitación a jugadores | Capitán | Media | Media |
| RF8 | Gestión de plantel | Capitán | Alta | Media |
| RF9 | Visualización de alineación | Capitán | Media | Alta |
| RF10 | Baja de jugador | Jugador | Media | Baja |
| RF11 | Carga de comprobante | Capitán | Alta | Media |
| RF12 | Verificación de pago | Organizador | Alta | Media |
| RF13 | Notificación de estado | Capitán | Alta | Baja |
| RF14 | Historial de pagos | Organizador | Media | Baja |
| RF15 | Publicación de calendario | Organizador | Alta | Media |
| RF16 | Publicación del reglamento | Organizador | Alta | Baja |
| RF17 | Registro de resultados | Organizador | Alta | Media |
| RF18 | Tabla de posiciones | Todos | Alta | Media |
| RF19 | Llaves eliminatorias | Todos | Media | Alta |
| RF20 | Estadísticas del torneo | Todos | Media | Media |
| RF21 | Historial de torneos | Todos | Baja | Media |
| RF22 | Noticias y comunicados | Organizador | Media | Baja |
| RF23 | Notificaciones push | Todos | Alta | Alta |
| RF24 | Interfaz de incentivos | Jugador | Baja | Alta |


# 5. Requerimientos No Funcionales

## RNF1 – Registro con correo institucional

El sistema solo permitirá registros con correos institucionales de la universidad.



## RNF2 – Rendimiento

El sistema debe responder a las solicitudes del usuario en **menos de 3 segundos** bajo condiciones normales de uso.



## RNF3 – Disponibilidad

El sistema debe estar disponible **24/7** durante el desarrollo del torneo.


## RNF4 – Usabilidad

La interfaz debe ser intuitiva y permitir que los usuarios realicen las acciones principales de forma rápida y sencilla.



## RNF5 – Seguridad – Autenticación

El sistema debe implementar mecanismos de autenticación:
- Hash de contraseñas
- Manejo seguro de sesiones



## RNF6 – Seguridad – Datos

La información de los usuarios debe almacenarse de manera segura para proteger los datos personales.



## RNF7 – Mantenibilidad

El sistema debe diseñarse con una arquitectura modular que facilite futuras modificaciones y mantenimiento.



## RNF8 – Compatibilidad

El sistema debe funcionar correctamente en los principales navegadores web.

- Chrome
- Firefox
- Edge
- Safari



## RNF9 – Responsividad

La interfaz del sistema debe adaptarse correctamente a diferentes dispositivos.

- Computadores
- Tablets
- Teléfonos



## RNF10 – Portabilidad

El sistema debe poder desplegarse en diferentes entornos de servidor sin modificaciones significativas.



## RNF11 – Internacionalización

El sistema debe permitir la posibilidad de soportar múltiples idiomas en futuras versiones.
