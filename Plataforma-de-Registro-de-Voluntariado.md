# Plataforma de Registro de Voluntariado

## Descripcion del Proyecto

Una ONG requiere una plataforma integral para:
- Registrar voluntarios
- Asignar actividades de voluntariado
- Hacer seguimiento a la participación
- Enviar notificaciones de nuevas actividades
- Guardar historial de voluntariado
- Generar certificados de participación

---

## Documentacion del Proyecto

### 1. Historias de Usuario
Contiene 20 historias de usuario completas que describen todas las funcionalidades del sistema:
- HU_001: Registro de Voluntarios
- HU_002: Asignacion de Actividades
- HU_003: Notificaciones de Nuevas Actividades
- HU_004: Historial de Voluntariado
- HU_005: Seguimiento de Participacion
- HU_006: Control de Asistencia de Estudiantes
- HU_007: Generacion de Certificados
- HU_008: Perfil de Voluntario
- HU_009: Gestion de Actividades
- HU_010: Autenticacion y Autorizacion
- HU_011: Panel de Control (Dashboard)
- HU_012: Exportacion de Reportes
- HU_013: Gestion de Roles y Permisos
- HU_014: Busqueda y Filtros Avanzados
- HU_015: Comunicacion Entre Voluntarios
- HU_016: Evaluacion de Desempeño
- HU_017: Recordatorios y Alertas
- HU_018: Integracion con Calendario
- HU_019: Reporte de Impacto Social
- HU_020: Respaldo y Recuperacion de Datos

Cada historia incluye criterios de aceptacion, flujos principales y flujos alternativos.

# Historias de Usuario - Plataforma de Registro de Voluntariado

---

## HU_001: REGISTRO DE VOLUNTARIOS

**Como** coordinador de la ONG,  
**quiero** registrar nuevos voluntarios en el sistema,  
**para** mantener un base de datos actualizada de los voluntarios disponibles.

### Criterios de aceptacion:
- El sistema debe capturar los siguientes datos: nombre completo, correo electronico, telefono, fecha de nacimiento, direccion y documentacion de identidad.
- Validar que el correo electronico sea unico en la base de datos.
- Validar que el numero de telefono tenga el formato correcto.
- Validar que todos los campos obligatorios sean completados.
- Mostrar un mensaje de confirmacion al registrar exitosamente un voluntario.
- Mostrar un mensaje de error si el voluntario ya existe en la base de datos.
- El sistema debe guardar la fecha de registro automaticamente.

### Flujo principal:
1. El coordinador accede al formulario de registro
2. Completa los campos requeridos
3. El sistema valida los datos
4. El voluntario es registrado en la base de datos
5. Se muestra confirmacion del registro

### Flujos alternativos:
- Si el correo ya existe, se notifica al usuario
- Si los datos son invalidos, se muestran los errores de validacion

---

## HU_002: ASIGNACION DE ACTIVIDADES

**Como** coordinador de la ONG,  
**quiero** asignar actividades a voluntarios,  
**para** organizar y distribuir las tareas de voluntariado.

### Criterios de aceptacion:
- El sistema debe permitir seleccionar voluntarios existentes.
- El sistema debe permitir seleccionar o crear actividades.
- El sistema debe registrar la fecha de asignacion, fecha de inicio y fecha de fin de la actividad.
- El sistema debe validar que la fecha de fin sea posterior a la fecha de inicio.
- Permitir asignar la misma actividad a multiples voluntarios.
- Mostrar una lista de actividades asignadas al voluntario.
- El sistema debe enviar una notificacion al voluntario asignado.
- Permitir modificar la asignacion de una actividad.

### Flujo principal:
1. El coordinador selecciona un voluntario
2. Selecciona o crea una actividad
3. Define las fechas de la asignacion
4. El sistema valida los datos
5. Se asigna la actividad y se notifica al voluntario

### Flujos alternativos:
- Si las fechas son invalidas, se muestra un mensaje de error
- Si el voluntario no existe, se sugiere crear uno nuevo

---

## HU_003: NOTIFICACIONES DE NUEVAS ACTIVIDADES

**Como** voluntario,  
**quiero** recibir notificaciones de nuevas actividades asignadas,  
**para** estar informado en tiempo real sobre mis tareas.

### Criterios de aceptacion:
- El sistema debe enviar notificaciones por correo electronico.
- La notificacion debe incluir: nombre de la actividad, descripcion, fecha de inicio y fecha de fin.
- El sistema debe incluir un enlace para acceder a la actividad en el sistema.
- Permitir al voluntario configurar sus preferencias de notificacion (diarias, instantaneas, semanales).
- Registrar el envio de notificaciones en un registro de auditorias.
- El sistema debe reintentar el envio si falla en el primer intento.
- Validar que el correo electronico del voluntario sea valido antes de enviar.

### Flujo principal:
1. Se asigna una nueva actividad a un voluntario
2. El sistema genera la notificacion
3. Se envia la notificacion por correo electronico
4. Se registra el envio en el sistema

### Flujos alternativos:
- Si el correo electronico es invalido, se marca como no entregado
- Si la notificacion falla, se reintenta automaticamente

---

## HU_004: HISTORIAL DE VOLUNTARIADO

**Como** coordinador de la ONG,  
**quiero** visualizar el historial completo de actividades realizadas por cada voluntario,  
**para** hacer seguimiento a su participacion y tomar decisiones.

### Criterios de aceptacion:
- El sistema debe mostrar todas las actividades asignadas a un voluntario con sus fechas.
- Mostrar el estado de cada actividad (pendiente, en progreso, completada, cancelada).
- Permitir filtrar el historial por fecha, estado o tipo de actividad.
- Mostrar el total de horas de voluntariado.
- Mostrar el total de actividades completadas.
- Permitir exportar el historial en formato PDF.
- Mostrar observaciones o comentarios sobre el desempeño del voluntario en cada actividad.

### Flujo principal:
1. El coordinador selecciona un voluntario
2. El sistema muestra su historial de actividades
3. El coordinador puede filtrar o exportar los datos
4. Se visualiza el resumen de participacion

### Flujos alternativos:
- Si el voluntario no tiene historial, se muestra un mensaje indicando que no hay datos

---

## HU_005: SEGUIMIENTO DE PARTICIPACION

**Como** coordinador de la ONG,  
**quiero** registrar la asistencia y participacion de voluntarios en actividades,  
**para** evaluar su compromiso.

### Criterios de aceptacion:
- El sistema debe permitir marcar la asistencia (presente/ausente).
- El sistema debe registrar la hora de llegada y salida.
- Permitir agregar observaciones sobre la participacion del voluntario.
- El sistema debe calcular automaticamente las horas trabajadas.
- Permitir registrar el nivel de desempeño (excelente, bueno, regular, deficiente).
- Validar que solo se pueda registrar asistencia en la fecha de la actividad.
- Permitir modificar registros de asistencia solo por el coordinador.

### Flujo principal:
1. Se abre la actividad a calificar
2. Se marca la asistencia del voluntario
3. Se registran horas y observaciones
4. Se asigna un nivel de desempeño
5. Se guarda el registro

### Flujos alternativos:
- Si ya existe un registro de asistencia, se permite actualizar
- Si la actividad ya paso, se muestra una advertencia

---

## HU_006: CONTROL DE ASISTENCIA DE ESTUDIANTES

**Como** coordinador academico,  
**quiero** registrar la asistencia de un grupo de estudiantes durante una semana,  
**para** generar un resumen del cumplimiento y tomar decisiones academicas.

### Criterios de aceptacion:
- El sistema debe usar una constante DIAS_SEMANA = 5 y NUM_ESTUDIANTES = 4.
- Utilizar vectores para registrar asistencia (P = presente, A = ausente) por estudiante y dia.
- Se debe capturar la asistencia usando un ciclo (uno por estudiante y otro por dia).
- Validar que el valor ingresado sea correcto (P o A).
- Despues de llenar los datos, se debe mostrar:
  - Total de asistencias por estudiante.
  - Estudiantes que asistieron todos los dias.
  - Dias con mayor numero de ausencias.
- Un menu de opciones debe permitir al usuario:
  1. Ver asistencia individual
  2. Ver resumen general
  3. Volver a registrar
  4. Salir

### Flujo principal:
1. El coordinador inicia el registro de asistencia
2. Ingresa la asistencia para cada estudiante por cada dia
3. El sistema valida cada entrada (P o A)
4. Se muestra el resumen con las estadisticas
5. El usuario accede al menu de opciones

### Flujos alternativos:
- Si ingresa un valor invalido, se solicita ingresar nuevamente
- Si selecciona "Volver a registrar", se reinicia el proceso
- Si selecciona "Ver asistencia individual", se muestra el detalle

---

## HU_007: GENERACION DE CERTIFICADOS

**Como** voluntario,  
**quiero** obtener certificados de participacion en actividades,  
**para** comprobar mi contribucion como voluntario.

### Criterios de aceptacion:
- El sistema debe generar certificados automaticamente al completar una actividad.
- El certificado debe incluir: nombre del voluntario, nombre de la actividad, fechas de participacion y total de horas.
- El certificado debe incluir el logo y nombre de la ONG.
- Permitir descargar el certificado en formato PDF.
- El sistema debe generar un codigo unico para verificar la autenticidad del certificado.
- Permitir al coordinador visualizar y descargar certificados de cualquier voluntario.
- El sistema debe registrar la fecha de generacion del certificado.

### Flujo principal:
1. Un voluntario completa una actividad
2. El sistema genera automaticamente el certificado
3. El voluntario puede descargarlo en PDF
4. Se registra la generacion en la base de datos

### Flujos alternativos:
- El coordinador puede generar certificados manualmente si es necesario
- Si falta informacion, el sistema muestra un mensaje de error

---

## HU_008: PERFIL DE VOLUNTARIO

**Como** voluntario,  
**quiero** ver y actualizar mi perfil con mis datos personales,  
**para** mantener mi informacion actualizada.

### Criterios de aceptacion:
- El sistema debe permitir visualizar todos los datos del perfil del voluntario.
- Permitir actualizar informacion personal (telefono, direccion, correo electronico).
- Validar cambios en correo electronico (no debe existir otro voluntario con ese correo).
- Mostrar el historial de actividades del voluntario en su perfil.
- Mostrar el total de horas acumuladas.
- Permitir descargar un resumen de participacion.
- Registrar la fecha y hora de la ultima actualizacion del perfil.
- El voluntario no debe poder cambiar su numero de identidad.

### Flujo principal:
1. El voluntario accede a su perfil
2. Visualiza sus datos personales
3. Edita los campos que desea actualizar
4. El sistema valida los cambios
5. Se guardan los cambios exitosamente

### Flujos alternativos:
- Si intenta cambiar a un correo que ya existe, se muestra error
- Si cancela la edicion, los datos no se actualizan

---

## HU_009: GESTION DE ACTIVIDADES

**Como** coordinador de la ONG,  
**quiero** crear, modificar y eliminar actividades,  
**para** mantener un catalogo actualizado de tareas disponibles.

### Criterios de aceptacion:
- El sistema debe permitir crear nuevas actividades con: nombre, descripcion, tipo, ubicacion, horario y numero de voluntarios requeridos.
- Validar que el nombre de la actividad sea unico.
- Permitir modificar los datos de una actividad mientras no haya voluntarios asignados.
- Permitir marcar una actividad como inactiva en lugar de eliminarla.
- El sistema debe mostrar una lista de todas las actividades con filtros por tipo y estado.
- Mostrar el numero de voluntarios asignados a cada actividad.
- El sistema debe validar que al menos haya un nombre y descripcion.
- Registrar quien creo y cuando se creo cada actividad.

### Flujo principal:
1. El coordinador accede a la seccion de actividades
2. Selecciona crear nueva actividad
3. Completa los datos de la actividad
4. El sistema valida los datos
5. La actividad se registra en el sistema
6. Se muestra confirmacion

### Flujos alternativos:
- Si el nombre de la actividad ya existe, se muestra error
- Si se intenta eliminar una actividad con voluntarios asignados, se sugiere desactivarla
- Si cancela la creacion, no se guarda nada

---

## HU_010: AUTENTICACION Y AUTORIZACION

**Como** usuario del sistema,  
**quiero** acceder al sistema con credenciales de usuario y contrasena,  
**para** asegurar que solo usuarios autorizados usen la plataforma.

### Criterios de aceptacion:
- El sistema debe solicitar usuario y contrasena para acceder.
- La contrasena debe cumplir con criterios de seguridad (minimo 8 caracteres, mayuscula, numero, caracter especial).
- El sistema debe implementar control de intentos fallidos (maximo 5 intentos, bloqueo temporal).
- Las contrasenas deben ser almacenadas con hash seguro (no en texto plano).
- El sistema debe permitir recuperar contrasena mediante correo electronico.
- Cada usuario debe tener un rol (administrador, coordinador, voluntario).
- El sistema debe mantener sesiones activas durante 30 minutos sin actividad.
- Registrar todos los intentos de acceso en auditoria.

### Flujo principal:
1. El usuario accede a la pagina de login
2. Ingresa su usuario y contrasena
3. El sistema valida las credenciales
4. Se inicia sesion y redirige al dashboard
5. Se registra el acceso en auditoria

### Flujos alternativos:
- Si las credenciales son incorrectas, se muestra error
- Si la cuenta esta bloqueada, se sugiere recuperar contrasena
- Si olvido la contrasena, puede usar la opcion "Recuperar contrasena"

---

## HU_011: PANEL DE CONTROL (DASHBOARD)

**Como** coordinador de la ONG,  
**quiero** ver un panel con resumen de informacion importante,  
**para** tener una vision general del estado de la plataforma.

### Criterios de aceptacion:
- El dashboard debe mostrar: total de voluntarios registrados, actividades activas, actividades completadas este mes.
- Mostrar el numero de voluntarios por tipo de actividad.
- Mostrar las actividades proximas (proximas 7 dias).
- Mostrar los voluntarios con mayor participacion.
- Mostrar estadisticas de asistencia general (promedio porcentual).
- Permitir seleccionar rango de fechas para ver estadisticas.
- Mostrar graficos de tendencias de participacion.
- El dashboard debe cargar en menos de 3 segundos.

### Flujo principal:
1. El coordinador inicia sesion
2. Se muestra automaticamente el dashboard
3. El coordinador visualiza las estadisticas principales
4. Puede hacer clic en elementos para ver detalles

### Flujos alternativos:
- Si no hay datos disponibles, se muestra mensaje informativo
- Si selecciona un rango de fechas diferente, se actualizan los graficos

---

## HU_012: EXPORTACION DE REPORTES

**Como** coordinador de la ONG,  
**quiero** exportar reportes de voluntarios y actividades en diferentes formatos,  
**para** analizar datos en herramientas externas.

### Criterios de aceptacion:
- El sistema debe permitir exportar en formatos: PDF, Excel (XLSX) y CSV.
- Permitir seleccionar que datos incluir en el reporte.
- Permitir seleccionar rango de fechas para el reporte.
- El reporte debe incluir filtros aplicados en su descripcion.
- Los archivos descargados deben incluir marca de tiempo en el nombre.
- El sistema debe mostrar progreso de generacion para reportes grandes.
- Validar que el reporte tenga al menos un dato antes de exportar.
- Registrar cada exportacion en auditoria.

### Flujo principal:
1. El coordinador accede a reportes
2. Selecciona el tipo de reporte deseado
3. Configura filtros y rango de fechas
4. Selecciona el formato de exportacion
5. El sistema genera y descarga el archivo
6. Se registra la exportacion

### Flujos alternativos:
- Si la generacion tarda mucho, se puede hacer en segundo plano y notificar por correo
- Si no hay datos con los filtros seleccionados, se muestra advertencia

---

## HU_013: GESTION DE ROLES Y PERMISOS

**Como** administrador del sistema,  
**quiero** crear roles y asignar permisos a los usuarios,  
**para** controlar que cada usuario solo puede hacer lo que le corresponde.

### Criterios de aceptacion:
- El sistema debe tener roles predefinidos: administrador, coordinador, voluntario, auditor.
- Permitir crear roles personalizados.
- Cada rol debe tener permisos especificos asignados.
- El sistema debe permitir habilitar/deshabilitar permisos por rol.
- Validar que un usuario sea administrador antes de hacer cambios de roles.
- Mostrar una matriz de permisos para cada rol.
- Registrar quien hizo cambios en roles y permisos.
- Permitir revocar un rol inmediatamente.

### Flujo principal:
1. El administrador accede a gestion de roles
2. Selecciona un rol existente o crea uno nuevo
3. Configura los permisos del rol
4. Asigna usuarios al rol
5. Se guardan los cambios

### Flujos alternativos:
- Si intenta eliminar el rol de administrador, se muestra advertencia
- Si cambia los permisos de un rol, se aplica a todos los usuarios con ese rol

---

## HU_014: BUSQUEDA Y FILTROS AVANZADOS

**Como** coordinador de la ONG,  
**quiero** buscar y filtrar voluntarios y actividades con criterios avanzados,  
**para** encontrar rapidamente la informacion que necesito.

### Criterios de aceptacion:
- Permitir busqueda por: nombre, correo electronico, numero de identidad, telefono.
- Permitir filtros por: tipo de actividad, rango de fechas, estado, nivel de desempeño.
- La busqueda debe ser en tiempo real (autocomplete).
- Mostrar numero de resultados encontrados.
- Permitir ordenar resultados por: nombre, fecha, horas totales.
- Permitir guardar busquedas frecuentes.
- El sistema debe resaltar los terminos buscados en los resultados.
- La busqueda debe diferenciar entre mayusculas y minusculas (case-insensitive).

### Flujo principal:
1. El coordinador accede a la seccion de busqueda
2. Ingresa criterios de busqueda
3. El sistema muestra resultados filtrados
4. El coordinador puede hacer clic en un resultado
5. Se visualiza el detalle

### Flujos alternativos:
- Si la busqueda no devuelve resultados, se muestra mensaje
- Si hay muchos resultados, se muestran en paginas

---

## HU_015: COMUNICACION ENTRE VOLUNTARIOS

**Como** coordinador de la ONG,  
**quiero** permitir que los voluntarios se comuniquen entre si sobre actividades,  
**para** facilitar la coordinacion de grupos.

### Criterios de aceptacion:
- El sistema debe tener un sistema de mensajes interno.
- Permitir crear grupos de chat por actividad.
- Permitir enviar mensajes privados entre voluntarios.
- El coordinador puede monitorear los mensajes (con privacidad controlada).
- Mostrar notificaciones cuando hay nuevos mensajes.
- Permitir eliminar mensajes solo por el autor (dentro de 24 horas).
- El sistema debe registrar todos los mensajes para auditoria.
- Permitir ver historial de conversaciones por 90 dias.

### Flujo principal:
1. El voluntario accede a la seccion de mensajes
2. Selecciona un grupo de actividad o contacto
3. Visualiza el historial de mensajes
4. Escribe y envia un nuevo mensaje
5. El mensaje se entrega al destinatario

### Flujos alternativos:
- Si el grupo no existe, el coordinador lo crea
- Si el destinatario esta inactivo, se marca como pendiente

---

## HU_016: EVALUACION DE DESEMPEÑO

**Como** coordinador de la ONG,  
**quiero** evaluar el desempeño de los voluntarios tras completar actividades,  
**para** reconocer su compromiso y areas de mejora.

### Criterios de aceptacion:
- El sistema debe permitir calificar el desempeño en una escala de 1 a 5 estrellas.
- Permitir agregar comentarios o feedback sobre el desempeño.
- El sistema debe calcular automaticamente el promedio de desempeño.
- Mostrar historial de evaluaciones del voluntario.
- Permitir filtrar voluntarios por rango de calificacion.
- Solo el coordinador puede crear evaluaciones.
- El sistema debe notificar al voluntario sobre su evaluacion (resumen, no detalles).
- Registrar la fecha y quien hizo la evaluacion.

### Flujo principal:
1. La actividad se marca como completada
2. El coordinador accede a evaluar desempeño
3. Selecciona el voluntario y la actividad
4. Asigna calificacion y agrega comentarios
5. Se guarda la evaluacion
6. El voluntario recibe notificacion

### Flujos alternativos:
- Si el voluntario ya fue evaluado en esa actividad, se permite actualizar
- Si la actividad no existe, se muestra error

---

## HU_017: RECORDATORIOS Y ALERTAS

**Como** coordinador de la ONG,  
**quiero** recibir recordatorios y alertas sobre eventos importantes,  
**para** no olvidar actividades criticas.

### Criterios de aceptacion:
- El sistema debe enviar recordatorio 24 horas antes de una actividad.
- Enviar alerta si un voluntario no se presenta a una actividad.
- Alertar si hay actividades sin voluntarios asignados.
- Permitir configurar alertas personalizadas por evento.
- Las alertas pueden ser por correo electronico o notificacion en el sistema.
- Permitir silenciar alertas por un periodo de tiempo.
- Mostrar centro de notificaciones en la interfaz.
- Registrar todas las alertas enviadas.

### Flujo principal:
1. Un evento importante se aproxima
2. El sistema genera una alerta
3. Se envia por los canales configurados
4. El coordinador recibe la notificacion
5. Puede hacer clic para ver detalles

### Flujos alternativos:
- Si el coordinador silencia alertas, no recibe notificaciones durante ese tiempo
- Si configura alertas personalizadas, solo recibe notificaciones de esos eventos

---

## HU_018: INTEGRACION CON CALENDARIO

**Como** voluntario,  
**quiero** ver mis actividades en un calendario,  
**para** organizar mejor mis tiempos.

### Criterios de aceptacion:
- El sistema debe mostrar un calendario con todas las actividades asignadas.
- Permitir ver actividades por dia, semana o mes.
- Mostrar detalles de la actividad al hacer clic en el calendario.
- Permitir descargar el calendario en formato iCal para sincronizar con aplicaciones externas.
- El calendario debe mostrar colores diferentes segun el estado de la actividad.
- Permitir establecer recordatorios personales en el calendario.
- El calendario debe ser responsive en dispositivos moviles.
- Mostrar indicador de actividades no confirmadas.

### Flujo principal:
1. El voluntario accede a su calendario
2. Selecciona la vista (dia, semana, mes)
3. Visualiza sus actividades en el calendario
4. Hace clic en una actividad para ver detalles
5. Puede descargar el calendario si lo desea

### Flujos alternativos:
- Si no hay actividades en la fecha, se muestra vacio
- Si hay conflicto de horarios, se muestra advertencia

---

## HU_019: REPORTE DE IMPACTO SOCIAL

**Como** administrador de la ONG,  
**quiero** generar reportes de impacto social del voluntariado,  
**para** demostrar el valor de nuestras actividades a donantes y aliados.

### Criterios de aceptacion:
- El sistema debe calcular: horas totales de voluntariado, numero de personas beneficiadas, actividades realizadas.
- Permitir segmentar reportes por tipo de actividad, periodo de tiempo.
- Mostrar demograficos de voluntarios (edad, genero, profesion).
- Calcular ratio de voluntarios retenidos vs nuevos.
- Mostrar tendencias de participacion en graficos.
- Permitir exportar reportes en formato PDF con diseno profesional.
- Incluir testimonios de voluntarios en el reporte.
- Permitir comparar impacto entre diferentes periodos.

### Flujo principal:
1. El administrador accede a reportes de impacto
2. Selecciona el periodo y parametros deseados
3. El sistema genera el reporte con graficos
4. Puede exportar a PDF o compartir
5. Se registra la generacion del reporte

### Flujos alternativos:
- Si no hay datos en el periodo, se muestra mensaje informativo
- Si selecciona rangos de fechas muy amplios, puede tardar mas en generar

---

## HU_020: RESPALDO Y RECUPERACION DE DATOS

**Como** administrador del sistema,  
**quiero** realizar respaldos periodicos de la base de datos,  
**para** asegurar que los datos no se pierdan en caso de desastre.

### Criterios de aceptacion:
- El sistema debe realizar respaldos automaticos diariamente.
- Permitir realizar respaldos manuales bajo demanda.
- Mostrar el historial de respaldos realizados con fecha y tamano.
- Permitir restaurar la base de datos a un punto especifico en el tiempo.
- Validar la integridad del respaldo antes de completar.
- Los respaldos deben ser cifrados y guardados en almacenamiento seguro.
- Mostrar notificacion de respaldo completado o fallido.
- Permitir eliminar respaldos antiguos segun politica de retencion.

### Flujo principal:
1. El sistema ejecuta respaldo programado o manual
2. Se genera el archivo de respaldo
3. Se valida la integridad
4. Se cifra y almacena
5. Se registra en el historial
6. Se envia confirmacion

### Flujos alternativos:
- Si el respaldo falla, se reintenta automaticamente
- Si el almacenamiento es insuficiente, se alerta al administrador



### 2. Escenarios de Calidad
Contiene 25 escenarios de calidad que definen riesgos de seguridad, rendimiento y disponibilidad:

**Seguridad (EC001-EC023):**
- EC001: Entrada Invalida a la Base de Datos
- EC003: Acceso No Autorizado a Informacion Personal
- EC005: Integridad de Certificados
- EC013: Inyeccion SQL
- EC014: Ataque de Fuerza Bruta
- EC015: Vulnerabilidades en Dependencias
- EC018: Ataques de Phishing
- EC020: Seguridad de Sesiones
- EC023: Control de Acceso por Rol

**Disponibilidad y Rendimiento:**
- EC004: Disponibilidad del Sistema
- EC008: Rendimiento de Reportes
- EC016: Escalabilidad y Rendimiento
- EC024: Actualizaciones del Sistema

**Integridad y Confiabilidad:**
- EC002: Perdida de Datos de Voluntarios
- EC006: Validacion de Datos de Entrada
- EC009: Consistencia de Datos
- EC010: Recuperacion Ante Desastres
- EC022: Sincronizacion de Datos
- EC025: Control de Cambios

**Operaciones y Cumplimiento:**
- EC007: Notificaciones Fiables
- EC011: Auditoria y Trazabilidad
- EC012: Compatibilidad con Dispositivos
- EC017: Privacidad y Cumplimiento Normativo
- EC019: Monitoreo y Deteccion de Anomalias
- EC021: Manejo de Errores y Excepciones

# Escenarios de Calidad - Plataforma de Registro de Voluntariado
---

## EC001: ENTRADA INVALIDA A LA BASE DE DATOS

**ID:** EC001  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Atacante |
| **Estimulo** | Entrada a la base de datos sin autorizacion |
| **Artefacto** | Sistema |
| **Ambiente** | En operacion normal y en caso de acceso no autorizado |
| **Respuesta** | La informacion sensible tiene que ser cifrada antes de ser almacenada o transmitida |
| **Medida de Respuesta** | La infraestructura de cifrado debe garantizar un 100% de cobertura de datos sensibles en cada prueba de penetracion o auditoria de seguridad realizada |

---

## EC002: PERDIDA DE DATOS DE VOLUNTARIOS

**ID:** EC002  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Falla del sistema o error operacional |
| **Estimulo** | Falla de hardware o software en la base de datos |
| **Artefacto** | Base de datos |
| **Ambiente** | En operacion normal |
| **Respuesta** | Se debe garantizar la integridad y disponibilidad de los datos de voluntarios |
| **Medida de Respuesta** | Realizar respaldos (backups) diarios de la base de datos y realizar pruebas de restauracion mensuales con una cobertura del 100% de datos |

---

## EC003: ACCESO NO AUTORIZADO A INFORMACION PERSONAL

**ID:** EC003  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Usuario malicioso o empleado no autorizado |
| **Estimulo** | Intento de acceso a informacion personal de voluntarios |
| **Artefacto** | Sistema de gestion de usuarios |
| **Ambiente** | En operacion normal y en caso de acceso no autorizado |
| **Respuesta** | Solo usuarios autorizados pueden acceder a informacion personal de voluntarios |
| **Medida de Respuesta** | Implementar control de acceso basado en roles (RBAC) con auditoria de todos los accesos a datos sensibles. Realizar pruebas de acceso no autorizado trimestralmente |

---

## EC004: DISPONIBILIDAD DEL SISTEMA

**ID:** EC004  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Carga de usuarios o falla de infraestructura |
| **Estimulo** | Aumento de solicitudes concurrentes o caida del servidor |
| **Artefacto** | Plataforma web |
| **Ambiente** | En operacion normal con picos de uso |
| **Respuesta** | El sistema debe estar disponible al menos el 99% del tiempo |
| **Medida de Respuesta** | Implementar escalabilidad horizontal, balanceo de cargas y monitoreo continuo. Realizar pruebas de carga mensuales con incremento simulado de 200% de usuarios concurrentes |

---

## EC005: INTEGRIDAD DE CERTIFICADOS

**ID:** EC005  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Atacante intentando falsificar certificados |
| **Estimulo** | Modificacion no autorizada de certificados de participacion |
| **Artefacto** | Modulo de generacion de certificados |
| **Ambiente** | En operacion normal |
| **Respuesta** | Los certificados deben ser imposibles de falsificar y deben ser verificables |
| **Medida de Respuesta** | Implementar firmas digitales y codigos de verificacion unica en cada certificado. Validar la integridad del 100% de certificados en auditorias de seguridad |

---

## EC006: VALIDACION DE DATOS DE ENTRADA

**ID:** EC006  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Usuario final ingresando datos |
| **Estimulo** | Datos invalidos, incompletos o con formato incorrecto |
| **Artefacto** | Formularios de entrada del sistema |
| **Ambiente** | En operacion normal |
| **Respuesta** | El sistema debe rechazar datos invalidos y notificar al usuario del error especifico |
| **Medida de Respuesta** | Validacion de entrada en cliente y servidor. Cobertura de 100% de campos obligatorios. Pruebas de validacion con datos invalidos para cada formulario |

---

## EC007: NOTIFICACIONES FIABLES

**ID:** EC007  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Sistema de notificaciones |
| **Estimulo** | Falla en el envio de notificaciones por correo electronico |
| **Artefacto** | Servicio de correo electronico |
| **Ambiente** | En operacion normal y con fallos de conectividad |
| **Respuesta** | Las notificaciones de nuevas actividades deben ser entregadas de forma confiable |
| **Medida de Respuesta** | Implementar sistema de reintentos con backoff exponencial. Mantener un registro de notificaciones fallidas. Alcanzar una tasa de entrega del 99.5% en monitoreo mensual |

---

## EC008: RENDIMIENTO DE REPORTES

**ID:** EC008  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Usuario generando reportes |
| **Estimulo** | Solicitud de exportacion de grandes volumenes de datos |
| **Artefacto** | Modulo de reportes y exportacion |
| **Ambiente** | En operacion normal con miles de registros |
| **Respuesta** | Los reportes deben ser generados en tiempo aceptable sin afectar el rendimiento del sistema |
| **Medida de Respuesta** | Implementar paginacion y procesamiento asincrono. Tiempo maximo de generacion de reportes: 30 segundos para volumenes de hasta 100,000 registros. Pruebas de rendimiento mensuales |

---

## EC009: CONSISTENCIA DE DATOS

**ID:** EC009  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Operaciones concurrentes en la base de datos |
| **Estimulo** | Multiples usuarios modificando datos simultaneamente |
| **Artefacto** | Base de datos |
| **Ambiente** | En operacion normal con alta concurrencia |
| **Respuesta** | Los datos deben mantenerse consistentes en todo momento |
| **Medida de Respuesta** | Implementar transacciones ACID. Bloqueos optimistas/pesimistas segun corresponda. Pruebas de concurrencia con 100 usuarios simultaneos |

---

## EC010: RECUPERACION ANTE DESASTRES

**ID:** EC010  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Desastre natural o falla catastrofica |
| **Estimulo** | Perdida total de la infraestructura principal |
| **Artefacto** | Centro de datos |
| **Ambiente** | En situacion de desastre |
| **Respuesta** | El sistema debe recuperarse en el menor tiempo posible minimizando la perdida de datos |
| **Medida de Respuesta** | Plan de recuperacion ante desastres (DRP) con RPO maximo de 1 hora y RTO de 4 horas. Simular desastres trimestralmente |

---

## EC011: AUDITORIA Y TRAZABILIDAD

**ID:** EC011  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Actividades del sistema |
| **Estimulo** | Operaciones criticas (creacion, modificacion, eliminacion de datos) |
| **Artefacto** | Sistema de auditoria |
| **Ambiente** | En operacion normal |
| **Respuesta** | Todas las operaciones criticas deben ser registradas y auditadas |
| **Medida de Respuesta** | Registrar usuario, fecha, hora, tipo de operacion y datos modificados para 100% de operaciones criticas. Preservar registros de auditoria por 7 anos minimo |

---

## EC012: COMPATIBILIDAD CON DISPOSITIVOS

**ID:** EC012  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Usuario final accediendo desde diferentes dispositivos |
| **Estimulo** | Acceso desde computadora, tablet o telefono movil |
| **Artefacto** | Interfaz web |
| **Ambiente** | En operacion normal |
| **Respuesta** | La plataforma debe ser totalmente funcional en diferentes dispositivos |
| **Medida de Respuesta** | Diseño responsivo (responsive design). Compatibilidad comprobada con navegadores principales (Chrome, Firefox, Safari, Edge). Pruebas en resolucion minima de 320px de ancho |

---

## EC013: INYECCION SQL

**ID:** EC013  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Atacante mediante entrada de usuario |
| **Estimulo** | Intento de ejecutar codigo SQL malicioso en campos de entrada |
| **Artefacto** | Base de datos y aplicacion web |
| **Ambiente** | En operacion normal |
| **Respuesta** | El sistema debe prevenir la ejecucion de codigo SQL no autorizado |
| **Medida de Respuesta** | Implementar consultas parametrizadas (prepared statements) en 100% de las consultas a BD. Validacion de entrada en cliente y servidor. Auditorias de seguridad mensuales |

---

## EC014: ATAQUE DE FUERZA BRUTA

**ID:** EC014  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Atacante |
| **Estimulo** | Intentos repetidos de acceso con diferentes contrasenas |
| **Artefacto** | Sistema de autenticacion |
| **Ambiente** | En operacion normal |
| **Respuesta** | El sistema debe bloquear intentos de acceso masivos |
| **Medida de Respuesta** | Implementar bloqueo tras 5 intentos fallidos durante 15 minutos. Registrar intentos fallidos. Implementar CAPTCHA tras 3 intentos fallidos. Alertar al administrador sobre patrones sospechosos |

---

## EC015: VULNERABILIDADES EN DEPENDENCIAS

**ID:** EC015  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Librerias o dependencias de terceros |
| **Estimulo** | Descubrimiento de vulnerabilidades en componentes externos |
| **Artefacto** | Dependencias del sistema |
| **Ambiente** | En operacion normal |
| **Respuesta** | El sistema debe mantener todas las dependencias actualizadas y libres de vulnerabilidades conocidas |
| **Medida de Respuesta** | Realizar escaneo de vulnerabilidades semanales. Actualizar dependencias con vulnerabilidades criticas en 24 horas. Mantener registro de todas las dependencias usadas |

---

## EC016: ESCALABILIDAD Y RENDIMIENTO

**ID:** EC016  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Incremento de usuarios y datos en el sistema |
| **Estimulo** | Crecimiento exponencial de voluntarios y actividades |
| **Artefacto** | Base de datos e infraestructura |
| **Ambiente** | En operacion normal con crecimiento |
| **Respuesta** | El sistema debe mantener rendimiento aceptable con incremento de datos |
| **Medida de Respuesta** | Tiempo de respuesta maximo 2 segundos con 10,000 registros. Implementar paginacion y cacheo. Pruebas de carga trimestrales simulando crecimiento de 50% anual |

---

## EC017: PRIVACIDAD Y CUMPLIMIENTO NORMATIVO

**ID:** EC017  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Regulaciones de privacidad de datos |
| **Estimulo** | Requisitos de cumplimiento con leyes de proteccion de datos |
| **Artefacto** | Procesamiento de datos personales |
| **Ambiente** | En operacion normal |
| **Respuesta** | El sistema debe cumplir con regulaciones de privacidad de datos |
| **Medida de Respuesta** | Implementar derecho al olvido (GDPR/LGPD). Consentimiento informado del usuario. Reporte de acceso a datos. Auditoria de privacidad semestral. Cifrado de datos en transito y en reposo |

---

## EC018: ATAQUES DE PHISHING

**ID:** EC018  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Atacante mediante correo electronico o mensajes |
| **Estimulo** | Suplantacion de identidad para obtener credenciales |
| **Artefacto** | Sistema de comunicaciones |
| **Ambiente** | En operacion normal |
| **Respuesta** | Proteger a usuarios de intentos de phishing |
| **Medida de Respuesta** | Implementar autenticacion de dos factores (2FA). Validacion de correos de la ONG. Capacitacion trimestral a usuarios sobre phishing. Filtrado de correos sospechosos |

---

## EC019: MONITOREO Y DETECCION DE ANOMALIAS

**ID:** EC019  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Sistema de monitoreo |
| **Estimulo** | Deteccion de comportamientos anormales en el sistema |
| **Artefacto** | Plataforma completa |
| **Ambiente** | En operacion normal |
| **Respuesta** | Detectar y alertar sobre anomalias en tiempo real |
| **Medida de Respuesta** | Monitoreo de CPU, memoria y ancho de banda en tiempo real. Alertas automaticas si recursos exceden 80%. Deteccion de patrones anormales de acceso. Dashboard de salud del sistema con actualizacion cada 5 minutos |

---

## EC020: SEGURIDAD DE SESIONES

**ID:** EC020  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Atacante |
| **Estimulo** | Intento de secuestro de sesion o fijacion de sesion |
| **Artefacto** | Sesiones de usuario |
| **Ambiente** | En operacion normal |
| **Respuesta** | Las sesiones deben ser seguras y no susceptibles a hijacking |
| **Medida de Respuesta** | Generar nuevos session IDs tras login. Usar cookies HttpOnly y Secure. Timeout de sesion a los 30 minutos de inactividad. Invalidar sesion al cambiar contrasena o rol |

---

## EC021: MANEJO DE ERRORES Y EXCEPCIONES

**ID:** EC021  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Sistema en condiciones excepcionales |
| **Estimulo** | Errores en operaciones del sistema |
| **Artefacto** | Manejo de excepciones |
| **Ambiente** | En operacion normal o bajo condiciones de error |
| **Respuesta** | El sistema debe manejar errores sin exponer informacion sensible |
| **Medida de Respuesta** | Mensajes de error genéricos al usuario. Logging detallado de errores internamente. No mostrar stack traces. Registrar 100% de errores criticos para analisis |

---

## EC022: SINCRONIZACION DE DATOS

**ID:** EC022  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Sistemas distribuidos |
| **Estimulo** | Cambios simultaneos en datos desde multiples ubicaciones |
| **Artefacto** | Base de datos replicada |
| **Ambiente** | En operacion normal |
| **Respuesta** | Los datos deben estar sincronizados entre todas las replicas |
| **Medida de Respuesta** | Consistencia eventual con sincronizacion en menos de 5 segundos. Resolver conflictos automaticamente. Auditar diferencias diarias. RTO de 1 hora para resincronizacion completa |

---

## EC023: CONTROL DE ACCESO POR ROL

**ID:** EC023  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Usuario intentando acceder a recursos no autorizados |
| **Estimulo** | Intento de acceso a funcionalidades fuera del rol del usuario |
| **Artefacto** | Sistema de autorizacion |
| **Ambiente** | En operacion normal |
| **Respuesta** | Solo usuarios con rol apropiado pueden acceder a cada funcionalidad |
| **Medida de Respuesta** | Validar rol en cada solicitud. Denegar acceso con codigo 403. Registrar intentos de acceso no autorizado. Auditar cambios de rol. Pruebas de control de acceso mensuales |

---

## EC024: ACTUALIZACIONES DEL SISTEMA

**ID:** EC024  
**Confidencialidad:** Publica  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Nuevas versiones del sistema |
| **Estimulo** | Despliegue de actualizaciones de software |
| **Artefacto** | Plataforma completa |
| **Ambiente** | Durante mantenimiento o actualizaciones |
| **Respuesta** | El sistema debe permitir actualizaciones sin perder datos o funcionalidad |
| **Medida de Respuesta** | Respaldo automatico antes de actualizaciones. Despliegue sin downtime (zero-downtime deployment). Rollback automatico si falla. Notificacion previa a usuarios con 48 horas de anticipacion |

---

## EC025: CONTROL DE CAMBIOS

**ID:** EC025  
**Confidencialidad:** Confidencial  
**Version:** 1.0

| Aspecto | Descripcion |
|---------|-------------|
| **Fuente** | Cambios no autorizados en el sistema |
| **Estimulo** | Modificacion de configuracion o codigo del sistema |
| **Artefacto** | Configuracion del sistema |
| **Ambiente** | En operacion normal |
| **Respuesta** | Todos los cambios deben ser autorizados y registrados |
| **Medida de Respuesta** | Requerir aprobacion para cambios en produccion. Control de versiones (Git) con historial completo. Changelog detallado de cada cambio. Auditoria de cambios con rastreo de quien, que, cuando y por que |



## Informacion de la Documentacion

**Version:** 1.0  
**Fecha de Creacion:** 25 de Octubre de 2025  
**Confidencialidad:** Publica 

