# Arquitectura

## En una frase

Una página web de un solo archivo (HTML, CSS y JavaScript) conectada a una base de datos en tiempo real que ofrece la plataforma de artefactos de Claude. No hay servidor propio.

## Piezas

| Pieza | Qué hace |
|---|---|
| Interfaz | Tres vistas del mismo archivo: panel del moderador (celular), pantalla grande (público) y ajustes |
| Estado compartido | Documento de configuración y colecciones de respuestas |
| Sincronización | Suscripciones en vivo, más una consulta de respaldo cada cuatro segundos |
| Acceso | Quienes colaboran pueden escribir; quien solo mira no puede modificar |

## Modelo de datos

- `game/config`: nombres de las parejas, si hay cuarta pareja, qué tanda tiene cada pareja, cursor de la pregunta actual, estado del desempate y preguntas de desempate ya usadas.
- `res/c{pareja}q{pregunta}`: resultado de cada pregunta (acertó o falló).
- `tb/k{pregunta}c{pareja}`: resultado de cada pregunta de desempate por pareja.

## Cómo se mantiene todo igual en todas las pantallas

- La pregunta actual se **deriva** del estado: es la primera sin responder de la pareja seleccionada. Nadie guarda "en qué pregunta voy", así que nadie puede ir adelantado.
- Una protección impide marcar dos veces la misma pregunta cuando dos personas pulsan casi a la vez.
- Las escrituras van en cola, una a la vez, con el último que escribe como ganador.
- El estado local se actualiza primero (respuesta inmediata) y se confirma en la base de datos después.

## Rendimiento

En la pantalla grande las actualizaciones tardaban. Se añadió una consulta periódica de respaldo con espera creciente si la base de datos limita las lecturas. Con la conexión en vivo desactivada, la pantalla se actualizó en uno o dos segundos en las pruebas.

## Acceso y seguridad

- Por defecto, quienes colaboran escriben y el resto solo lee.
- Quien no ha iniciado sesión no ve datos.
- Para que otra persona marque, hay que darle acceso de colaboradora al artefacto.
- Si lo montas fuera de la plataforma, necesitarás tus propias reglas de acceso.

## Si lo reconstruyes fuera de la plataforma

La parte de datos usa la interfaz de la plataforma de artefactos. Para otro entorno, cambia esas llamadas por las de un servicio de tiempo real, como Supabase Realtime o Firebase. La lógica del juego (derivar la pregunta actual, protección contra doble marca, desempate) no depende de la plataforma.
