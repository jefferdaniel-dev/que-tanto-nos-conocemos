
# ¿Qué tanto nos conocemos?

Marcador en vivo para un juego de parejas. Dos celulares lo manejan y una pantalla grande lo muestra al público. Construido conversando con Claude, dentro de un artefacto.

> Casa Sobre la Roca · La casa de Dios, la puerta del cielo

![Demostración del recorrido del juego](video/demo.gif)

## La necesidad

En mi iglesia hicimos una actividad para parejas: se sientan de espaldas, cada uno escribe en un tablero lo que cree que su pareja respondería, y si coinciden, suman un punto.

El problema es que, visto desde afuera, es aburrido. El público solo ve a dos personas escribiendo. No se siente como una competencia.

Pensé que la tecnología podía arreglar eso: un marcador en vivo, con una carrera, que pudiera manejar desde el celular mientras la gente lo veía en una pantalla grande. Pero montarlo a mano, con un backend en FastAPI, el front en Vercel y una base de datos, era demasiado trabajo para una actividad de una noche.

Entonces me pregunté si Claude podía hacerlo todo dentro de un artefacto. Y sí. Empecé el jueves y el viernes en la noche ya lo estábamos usando con las parejas. A la gente le gustó muchísimo.

## Video

Una simulación de unos 55 segundos con parejas ficticias, el celular del moderador y la pantalla grande en vivo.

https://github.com/user-attachments/assets/6d20d1ad-5e37-4300-a999-bcddf7c5428c

## Qué hace

- Hasta cuatro parejas. La cuarta es opcional y se agrega con un botón sin texto.
- Sorteo de tandas de preguntas: la pareja 1 saca una de tres, la pareja 2 una de las dos que quedan y la pareja 3 recibe la última. La pareja 4 usa siempre una tanda fija.
- Tarjetas de preguntas que se deslizan: a la derecha, acertaron; a la izquierda, fallaron.
- Una carrera de casitas sobre la roca: cada acierto levanta una parte de la casa de la pareja.
- Sincronización en vivo entre dos celulares y una pantalla: todos ven la misma pregunta. Cualquiera puede marcar, pero nadie puede ir adelante ni atrás.
- Desempate por rondas, con 14 preguntas ordenadas de fácil a difícil.
- Podio final con un versículo y soporte para ganadoras compartidas cuando se acaban las preguntas.

## Cómo está hecho

Es una página web (HTML, CSS y JavaScript en un solo archivo) con una base de datos en tiempo real que ofrece la plataforma de artefactos de Claude. No hay un servidor propio. Los detalles están en [ARQUITECTURA.md](ARQUITECTURA.md).

## Cómo se fue construyendo

No salió a la primera, y esa es la parte que más cuenta. Tuve que decidir qué pedir, probar y corregir. El error del desempate, por ejemplo, lo encontré yo antes del evento. Las fases, los retos y cómo se resolvieron están en [PROCESO.md](PROCESO.md).

## Qué hay aquí

| Archivo | Contenido |
|---|---|
| [PROCESO.md](PROCESO.md) | Fases, retos, errores y cómo se resolvieron |
| [ARQUITECTURA.md](ARQUITECTURA.md) | Frontend, base de datos en tiempo real, sincronización y acceso |
| [SPEC.md](SPEC.md) | Reglas del juego, sorteo, puntuación, desempate y podio |
| [preguntas.md](preguntas.md) | Banco de preguntas por tanda y por nivel de desempate |
| [DISENO.md](DISENO.md) | Tema Tokyo Night, colores y las casitas |
| [PRUEBAS.md](PRUEBAS.md) | Escenarios que se probaron, incluida la simulación de dispositivos |
| [PROMPT.md](PROMPT.md) | Texto para pasárselo a Claude y reconstruirlo |
| [referencia/tablero.html](referencia/tablero.html) | El código completo, con nombres de ejemplo genéricos |
| [Video completo](https://github.com/user-attachments/assets/6d20d1ad-5e37-4300-a999-bcddf7c5428c) | Video de demostración completo |
| [video/demo.gif](video/demo.gif) | Resumen de 15 segundos del recorrido del juego |

## Cómo reconstruirlo con tu propio Claude

1. Descarga este repositorio.
2. Abre una conversación con Claude y adjunta los archivos `.md` y `referencia/tablero.html`.
3. Pega el texto de [PROMPT.md](PROMPT.md).
4. Ajusta las preguntas y los nombres a tu actividad.

La sincronización en vivo depende de la base de datos del artefacto. Si lo montas fuera de esa plataforma, necesitarás tu propio servicio de tiempo real (por ejemplo Supabase o Firebase) en lugar de la parte de datos del archivo de referencia.

## Licencia

MIT. Ver [LICENSE](LICENSE).
