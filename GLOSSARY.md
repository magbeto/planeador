# Planeador

Planificación de tareas por persona y por día, centrada en proyectar cómo cambian las fechas cuando se reordenan, alargan, insertan o reasignan tareas.

## Personas y calendario

**Empleado**:
Persona que puede ser **Responsable** de tareas; tiene unas **Horas disponibles** por día laborable.
_Avoid_: Recurso, usuario

**Horas disponibles**:
Horas que un **Empleado** puede dedicar a tareas en un día laborable (p. ej., 6).
_Avoid_: Capacidad, jornada

**Día laborable**:
Día de lunes a viernes que no es **Feriado**.
_Avoid_: Día hábil

**Feriado**:
Fecha del calendario en la que nadie trabaja.
_Avoid_: Día festivo, asueto

## Proyectos y tareas

**Proyecto**:
Conjunto ordenado de **Tareas** con un **Kick-off** y unos **Participantes**.

**Kick-off**:
Fecha en la que empieza la primera **Tarea** de un **Proyecto**.
_Avoid_: Fecha de inicio del proyecto

**Participante**:
**Empleado** asignado a un **Proyecto**, entre quienes se reparten sus **Tareas**.

**Tarea**:
Unidad de trabajo con **Estimación** en horas, un **Responsable** y una posición en la **Prioridad**.
_Avoid_: Actividad, ticket

**Estimación**:
Horas que se espera que tome una **Tarea**. Si la tarea "se alarga", lo que cambia es su estimación.
_Avoid_: Duración, esfuerzo

**Responsable**:
**Empleado** que ejecuta una **Tarea**.
_Avoid_: Asignado, dueño

**Prioridad**:
Orden de las **Tareas**; determina en qué secuencia las trabaja cada **Responsable**.
_Avoid_: Ranking, urgencia

**Reparto equitativo**:
Asignación inicial de las **Tareas** de un **Proyecto** a sus **Participantes** en bloques contiguos según la **Prioridad**, buscando que cada uno reciba aproximadamente las mismas horas.
_Avoid_: Round-robin, balanceo

**Interrupción**:
**Tarea** con fecha fija y **Responsable** asignado, de cualquier **Proyecto**, que ocupa esas horas y empuja las tareas posteriores de ese **Responsable**; si cae a mitad de una tarea, esta se pausa y continúa después.
_Avoid_: Urgencia, imprevisto

## Fechas y cambios

**Plan**:
Fechas estimadas de inicio y fin de cada **Tarea**, calculadas a partir del **Kick-off**, la **Prioridad**, las **Estimaciones** y los **Días laborables**, donde las tareas consecutivas comparten día si sobran horas.
_Avoid_: Cronograma, calendario

**Horas sobrantes**:
Horas disponibles que quedan en el día en que termina una **Tarea**; la siguiente tarea del **Responsable** empieza ese mismo día.
_Avoid_: Holgura

**Cambio**:
Modificación que altera el **Plan**: insertar una **Interrupción**, cambiar una **Estimación**, cambiar la **Prioridad** o reasignar el **Responsable**.

**Proyección**:
**Plan** hipotético que resulta de aplicar uno o más **Cambios**, mostrado junto al **Plan** vigente hasta que se acepta o se descarta.
_Avoid_: Simulación, escenario

**Línea base**:
**Plan** anterior que se conserva para comparar cuando se acepta una **Proyección**.

**Reequilibrio**:
Propuesta de la app para pasar **Tareas** de un **Participante** cargado a otro, que el usuario acepta o rechaza.
_Avoid_: Redistribución automática
