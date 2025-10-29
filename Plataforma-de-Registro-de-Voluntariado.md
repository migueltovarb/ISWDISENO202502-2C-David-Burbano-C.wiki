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

### 1. [Historias de Usuario](./docs/HISTORIAS_DE_USUARIO.md)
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

### 2. [Escenarios de Calidad](./docs/ESCENARIOS_DE_CALIDAD.md)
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

Cada escenario incluye fuente, estimulo, artefacto, ambiente, respuesta y medidas de respuesta.

---

## Estructura de Archivos

```
PlataformaRegistroVoluntariado/
├── README.md                                    (Este archivo)
├── docs/
│   ├── HISTORIAS_DE_USUARIO.md                 (20 historias completas)
│   └── ESCENARIOS_DE_CALIDAD.md                (25 escenarios completos)
```

---

## Como Usar Esta Documentacion

### Para Desarrolladores:
1. Consultar las Historias de Usuario para entender los requisitos funcionales
2. Revisar los Escenarios de Calidad para entender los requisitos no-funcionales
3. Usar ambas como base para la planificacion de sprints

### Para Coordinadores:
1. Usar las Historias de Usuario para orientar el desarrollo
2. Revisar los Escenarios de Calidad para validar que se cumplan los requisitos

### Para Testers:
1. Usar los criterios de aceptacion de cada Historia como casos de prueba
2. Usar los Escenarios de Calidad para pruebas de seguridad y rendimiento

---

## Informacion de la Documentacion

**Version:** 1.0  
**Fecha de Creacion:** 25 de Octubre de 2025  
**Confidencialidad:** Publica  
**Licencia:** Proyecto academico sin derechos de autor

