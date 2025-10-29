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

## Definicion
Los escenarios de calidad definen los riesgos de seguridad, rendimiento y disponibilidad del sistema, con sus medidas de respuesta correspondientes.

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

