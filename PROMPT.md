# Prompt para reconstruirlo con Claude

Adjunta a la conversación los archivos `SPEC.md`, `ARQUITECTURA.md`, `DISENO.md`, `preguntas.md` y `referencia/tablero.html`. Después pega el siguiente texto.

---

Necesito un marcador en vivo para un juego de parejas. Te adjunto la especificación de las reglas, la arquitectura, el diseño, el banco de preguntas y un archivo HTML de referencia que ya funciona.

Objetivo: reconstruirlo como un artefacto con base de datos en tiempo real, para que dos celulares lo manejen y una pantalla grande lo muestre al público, todos viendo siempre lo mismo.

Antes de escribir código, haz esto:
1. Resume en pocas líneas lo que entendiste de las reglas y de cómo se sincroniza el estado.
2. Dime las dudas que tengas.
3. Espera mi confirmación.

Después construye en este orden y prueba cada paso antes de pasar al siguiente:
1. Nombres de las parejas y selección de pareja.
2. Sorteo de tandas y tarjetas de preguntas deslizables.
3. Sincronización: todos ven la misma pregunta, cualquiera puede marcar, nadie se adelanta, y dos marcas a la vez no cuentan doble.
4. Carrera de casitas y pantalla grande.
5. Desempate por rondas, de fácil a difícil, sin repetir preguntas, con ganadoras compartidas si se acaban.
6. Podio con versículo.
7. Botón para reiniciar.

Cambia las preguntas y los nombres por los de mi actividad: [escribe aquí tus parejas y tus preguntas].

Prueba con dos dispositivos simulados y una pantalla antes de decirme que está listo, y cuéntame qué errores encontraste.

---

Notas:
- La sincronización usa la base de datos del artefacto. Si lo haces fuera de esa plataforma, dile a Claude qué servicio de tiempo real quieres usar.
- Conviene que seas tú quien pruebe y detecte errores. Ahí está la parte difícil de este proyecto.
