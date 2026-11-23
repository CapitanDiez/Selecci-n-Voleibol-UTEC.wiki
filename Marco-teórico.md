## 3. Marco teórico
 
**Sistema de información.** Conjunto de elementos que capturan, almacenan, procesan y distribuyen datos para apoyar la toma de decisiones. En este proyecto apoya la administración deportiva de la selección.
 
**Aplicación web.** Software que se ejecuta en un servidor y se usa desde el navegador mediante el protocolo HTTP, sin instalación en el equipo del usuario. Se construye con HTML5, CSS3 y JavaScript en el cliente, y Python en el servidor.
 
**Patrón Modelo-Vista-Controlador (MVC).** Separa la aplicación en tres capas: el *modelo* (acceso y reglas de datos), la *vista* (interfaz) y el *controlador* (recibe peticiones y coordina). Facilita el mantenimiento y el trabajo en equipo. En el proyecto, cada capa se organiza además por tipo de usuario.
 
**web.py.** Microframework de Python para aplicaciones web, con enrutamiento por URL, manejo de sesiones y motor de plantillas integrado.
 
**Base de datos relacional y PostgreSQL.** Modelo que organiza los datos en tablas relacionadas por llaves primarias y foráneas, con restricciones de integridad (`UNIQUE`, `CHECK`, `NOT NULL`). PostgreSQL es un gestor de código abierto que las soporta.
 
**Supabase.** Plataforma *Backend as a Service* que aloja una base de datos PostgreSQL en la nube, utilizada aquí como capa de persistencia.
 
**Control de acceso basado en roles (RBAC).** Esquema de seguridad en el que los permisos se asignan a roles y no a usuarios individuales. Aquí se aplica con el decorador `@requiere_rol(...)`.
 
**Gestión de sesiones y hash de contraseñas.** La sesión mantiene la identidad del usuario entre peticiones; el hash (bcrypt) almacena contraseñas de forma que no puedan leerse directamente.
 
**Tareas programadas.** Procesos que se ejecutan automáticamente en un momento definido; se usan para crear el horario fijo semanal (cada lunes a las 00:00).
 
**Indicadores de asistencia.** Porcentaje de asistencia = (asistencias ÷ entrenamientos realizados) × 100. Permite identificar el desempeño y las posibles bajas.
 
## 4. Soluciones para el problema
 
| Problema | Solución implementada |
|---|---|
| Información dispersa | Base de datos centralizada en Supabase (PostgreSQL) |
| Datos duplicados o inválidos | Validación de formularios y restricciones `UNIQUE` / `CHECK` en la base de datos |
| Pase de lista manual y con errores | Módulo de asistencias que lista solo jugadores activos y bloquea registros duplicados |
| Cálculo manual de porcentajes y bajas | Cálculo automático del porcentaje y marcado de "posible baja" |
| Horarios creados a mano | Scheduler que genera los 4 entrenamientos fijos cada lunes (`scheduler.py` o `generar_semana.py` con cron) |
| Seguimiento de torneos | Módulos de competencias, partidos, disponibilidad y convocatorias |
| Reportes lentos | Módulo de reportes con consulta por rango de fechas y exportación a PDF |
| Acceso sin control | Login, sesiones y RBAC con tres roles diferenciados |
| Contraseñas expuestas | Hash con bcrypt (`scripts/hash_password.py`) |
 
## 5. Aplicaciones similares
 
| Aplicación | Descripción | Diferencia con este sistema |
|---|---|---|
| TeamSnap | Gestión de equipos deportivos: calendario, disponibilidad, mensajes y estadísticas | Genérica y de pago; no maneja el horario fijo semanal ni las reglas propias de la UTEC |
| SportEasy | Organización de equipos: convocatorias, asistencia y comunicación | Enfoque general de clubes; sin roles de coordinación deportiva universitaria |
| Spond | Calendario, asistencia y pagos para clubes y grupos | Orientada a comunicación y cobros más que a reportes de desempeño |
| Heja | Agenda y mensajería para equipos | Sin módulo de torneos ni reportes por jugador |
| Sportlyzer | Seguimiento de asistencia y progreso de atletas en clubes y academias | Más amplia y orientada a academias; no adaptada a las reglas de la selección |
| Hojas de cálculo (Excel / Google Sheets) | Alternativa más común en equipos universitarios | Sin control de acceso, sin validaciones y con cálculos manuales |
 
**Ventaja del sistema propuesto:** está diseñado a la medida de la selección de voleibol de la UTEC, con sus reglas (horario fijo, límite de 12 convocados, posible baja a 3 semanas), sus tres roles y sin costo de licencia.
 