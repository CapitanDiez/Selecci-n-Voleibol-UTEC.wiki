## 2. Definición de objetivos
 
### 2.1 Objetivo general
 
Desarrollar una aplicación web con arquitectura MVC que permita gestionar jugadores, entrenamientos, asistencias, partidos, torneos y reportes de la selección de voleibol de la UTEC, con control de acceso por rol y persistencia en una base de datos PostgreSQL (Supabase).
 
### 2.2 Objetivos particulares
 
1. Implementar autenticación de usuarios y control de acceso por rol (entrenador, capitán y coordinación deportiva).
2. Registrar y administrar jugadores con validación de campos, matrícula única y número de playera único por rama, así como cambio de estado (activo / baja) conservando el historial.
3. Generar automáticamente cada lunes los 4 entrenamientos del horario fijo por rama y permitir programar entrenamientos extra sin empalmes.
4. Registrar la asistencia (presente, falta o justificada) evitando duplicados, y calcular el porcentaje de asistencia y los jugadores en estado de "posible baja" (12 entrenamientos sin asistir).
5. Registrar partidos, competencias, disponibilidad de jugadores y convocatorias a torneo.
6. Filtrar la información por rama (femenil / varonil) en todo el sistema.
7. Generar reportes general, individual y para coordinación, con descarga en PDF.
8. Proteger la información mediante sesiones, validación de entradas y contraseñas con hash.