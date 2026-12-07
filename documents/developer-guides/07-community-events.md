# 07 · Módulo de eventos comunitarios

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño
- **Problema:** falta definir alcance operativo, calendario comunitario e interacción con reservas de espacios públicos.
- **Resultado esperado:** modelo de calendario coherente con asambleas y reuniones, con reservas sin solapamiento.
- **Dependencias:** 04 para eventos y espacios por tenant; 06 para cambios de reserva y cancelaciones auditables.

## Brecha original

Especificar el alcance operativo, la integración con el calendario comunitario y la reserva de espacios públicos expresada en la capa de aplicación.

## Contexto actual

El modelo [Event](../../app/Models/Event.php) no expone reglas ni relaciones. El dominio ya distingue reuniones y asambleas, por lo que hay que evitar duplicar su calendario y datos de fecha.

## Propuesta inicial — por validar

Usar `Event` como registro común de calendario con título, descripción, tipo, inicio/fin, organizador, audiencia, estado y lugar. Asambleas y reuniones se vincularían uno-a-uno al evento para conservar atributos propios sin duplicar fechas. Los eventos comunitarios generales no requerirían entidad de asamblea o reunión.

Separar espacios (`Venue`) y reservas (`Reservation`) con rango horario, estado y vínculo al evento. Impedir solapamientos del mismo espacio de manera segura ante concurrencia. Con PostgreSQL, considerar una restricción de exclusión por rango; si se mantienen otros motores, definir una alternativa transaccional equivalente. Guardar timestamps en UTC y mostrar según zona horaria del consejo.

## Alcance y criterios de aceptación

- Definir tipos de evento y su relación con asambleas y reuniones.
- Definir campos, roles de organizador, audiencia, estado, publicación y cancelación.
- Definir espacios reservables, reglas de disponibilidad, aprobaciones y zonas horarias.
- Evitar reservas concurrentes superpuestas, incluidas solicitudes simultáneas.
- Definir participantes/RSVP y notificaciones solo si forman parte del alcance inicial.
- Definir visibilidad de eventos públicos, internos y privados.

## Preguntas abiertas

- ¿Las asambleas y reuniones deben tener siempre un evento asociado?
- ¿Quién puede aprobar reservas de espacios comunitarios o públicos?
- ¿Se necesitan recurrencias, cupos, RSVP o eventos virtuales en la primera versión?
- ¿Qué calendarios externos o notificaciones se requieren?
