# Ajustes propuestos

1. **Ajuste:** Añadir una historia de ordenación por defecto del listado (o completar la US-004-Consulta y filtrado de tareas) con una regla concreta para priorizar las tareas relevantes para hoy.
   **Motivo:** El PRD lo exige, pero la US-004-Consulta y filtrado de tareas solo cubre consulta, filtros y estado vacío; sin una regla acordada no se puede implementar ni verificar ese comportamiento.

2. **Ajuste:** Convertir el spike técnico de Google Calendar en un habilitador previo a US-008-Conexión de cuenta de Google-- US-009-Sincronización de tareas fechadas --US-010-Reflejo de tareas completadas o eliminadas en el calendario, que fije la representación del evento (fecha/hora/zona horaria), el tratamiento de tareas completadas y eliminadas, y el contrato de reintentos. Mantener la sincronización inversa fuera del MVP hasta resolver dicho spike.
   **Motivo:** El propio PRD señala estas decisiones como riesgo y deja sin especificar qué significa «marcar» un evento. Además, la sincronización bidireccional no está comprometida: la dirección MVP es FlowSync → Google Calendar.

3. **Ajuste:** Acotar US-008-Conexión de cuenta de Google exclusivamente a conectar y guardar de forma segura la autorización OAuth; trasladar la creación o actualización de eventos de su tercer criterio a US-009-Sincronización de tareas fechadas.
   **Motivo:** Conectar una cuenta y sincronizar tareas son capacidades distintas y la dependencia de OAuth queda más clara. También hace visible el requisito de proteger los tokens de Google, hoy no verificable en ninguna historia.

4. **Ajuste:** Añadir un habilitador de privacidad y aislamiento: cada operación de tareas, exportación y sincronización debe operar solo sobre los datos del usuario autenticado.
   **Motivo:** Es un requisito explícito del MVP y es esencial antes de habilitar listados, CSV y tokens de Google, pero ninguna historia actual lo convierte en un criterio comprobable.
