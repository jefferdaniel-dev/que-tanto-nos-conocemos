<div align="center">

<img src="docs/readme/portada.svg" alt="¿Qué tanto nos conocemos?: marcador en vivo para un juego de parejas" width="100%">

<p><b>Marcador en vivo para un juego de parejas.</b><br>Dos celulares lo manejan y una pantalla grande lo muestra al público. Construido conversando con Claude, dentro de un artefacto.<br><sub>Casa Sobre la Roca · La casa de Dios, la puerta del cielo</sub></p>

<p>
<img src="https://img.shields.io/badge/HTML5-F7768E?style=flat-square&logo=html5&logoColor=1A1B26" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3-F7768E?style=flat-square&logo=css3&logoColor=1A1B26" alt="CSS3">
<img src="https://img.shields.io/badge/JavaScript-7AA2F7?style=flat-square&logo=javascript&logoColor=1A1B26" alt="JavaScript">
<img src="https://img.shields.io/badge/Claude-BB9AF7?style=flat-square&logo=anthropic&logoColor=1A1B26" alt="Claude">
</p>

<a href="VIDEO.md">🎥 Ver el video</a> · <a href="#-así-se-ve">🎬 Así se ve</a> · <a href="#-el-problema">🎯 El problema</a> · <a href="#-qué-hace">✨ Qué hace</a> · <a href="#️-cómo-funciona">⚙️ Cómo funciona</a> · <a href="#-empezar">🚀 Empezar</a> · <a href="#-retos-con-la-ia">🤖 Retos con la IA</a>

</div>

## 🎬 Así se ve

<p align="center"><img src="video/demo.gif" alt="Demostración del recorrido del juego" width="100%"></p>

Una simulación de unos 55 segundos con parejas ficticias, el celular del moderador y la pantalla grande en vivo. Se ve en [VIDEO.md](VIDEO.md).

## 🎯 El problema

En mi iglesia hicimos una actividad para parejas: se sientan de espaldas, cada uno escribe en un tablero lo que cree que su pareja respondería, y si coinciden, suman un punto.

El problema es que, visto desde afuera, es aburrido. El público solo ve a dos personas escribiendo. No se siente como una competencia.

Pensé que la tecnología podía arreglar eso: un marcador en vivo, con una carrera, que pudiera manejar desde el celular mientras la gente lo veía en una pantalla grande. Pero montarlo a mano, con un backend en FastAPI, el front en Vercel y una base de datos, era demasiado trabajo para una actividad de una noche.

Entonces me pregunté si Claude podía hacerlo todo dentro de un artefacto. Y sí. Empecé el jueves y el viernes en la noche ya lo estábamos usando con las parejas. A la gente le gustó muchísimo.

## ✨ Qué hace

<table>
  <tr>
    <td width="50%">👫 <b>Hasta cuatro parejas</b><br>La cuarta es opcional y se agrega con un botón sin texto.</td>
    <td width="50%">🎲 <b>Sorteo de tandas</b><br>La pareja 1 saca una de tres, la 2 una de las dos que quedan y la 3 recibe la última. La 4 usa siempre una tanda fija.</td>
  </tr>
  <tr>
    <td>👉 <b>Tarjetas que se deslizan</b><br>A la derecha, acertaron; a la izquierda, fallaron.</td>
    <td>🏠 <b>Carrera de casitas sobre la roca</b><br>Cada acierto levanta una parte de la casa de la pareja.</td>
  </tr>
  <tr>
    <td>📡 <b>Sincronización en vivo</b><br>Dos celulares y una pantalla ven la misma pregunta. Cualquiera puede marcar, pero nadie va adelante ni atrás.</td>
    <td>⚖️ <b>Desempate por rondas</b><br>14 preguntas ordenadas de fácil a difícil.</td>
  </tr>
  <tr>
    <td colspan="2">🏆 <b>Podio final</b><br>Con un versículo y soporte para ganadoras compartidas cuando se acaban las preguntas.</td>
  </tr>
</table>

## ⚙️ Cómo funciona

Es una página web (HTML, CSS y JavaScript en un solo archivo) con una base de datos en tiempo real que ofrece la plataforma de artefactos de Claude. No hay un servidor propio. Los detalles están en [ARQUITECTURA.md](ARQUITECTURA.md).

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
    M1[Celular 1<br>moderador] <--> DB[(Base de datos<br>en tiempo real)]
    M2[Celular 2<br>moderador] <--> DB
    DB --> P[Pantalla grande<br>público, solo mira]
    DB -.->|respaldo cada<br>cuatro segundos| P
```

La pregunta actual se deduce del estado compartido: es la primera sin responder de la pareja seleccionada. Por eso nadie puede ir adelantado.

## 🚀 Empezar

1. Descarga este repositorio.
2. Abre una conversación con Claude y adjunta los archivos `.md` y `referencia/tablero.html`.
3. Pega el texto de [PROMPT.md](PROMPT.md).
4. Ajusta las preguntas y los nombres a tu actividad.

La sincronización en vivo depende de la base de datos del artefacto. Si lo montas fuera de esa plataforma, necesitarás tu propio servicio de tiempo real (por ejemplo Supabase o Firebase) en lugar de la parte de datos del archivo de referencia.

## 🧪 Pruebas

Se probaron los escenarios del juego, incluida una simulación con dos dispositivos y una pantalla, y se anotaron los errores encontrados. El detalle y la lista de revisión antes de un evento real están en [PRUEBAS.md](PRUEBAS.md).

## 🤖 Retos con la IA

No salió a la primera, y esa es la parte que más cuenta. La IA ejecutó rápido; yo decidí qué pedir, probé y corregí.

| Reto | Mi aporte |
|---|---|
| Se entendió que cada pantalla podía ir en una pregunta distinta | Aclaré que todos ven lo mismo y nadie se adelanta; eso definió el estado compartido |
| Con parejas empatadas y sin preguntas, el juego no sabía qué hacer | Encontré el error antes del evento; ahora comparten el primer lugar con una corona |
| Las preguntas de desempate mezclaban niveles | Pedí que fueran primero las fáciles, luego las medias y al final las difíciles |

**[Leer las fases y los retos completos →](docs/retos-con-ia.md)**

## 📚 Documentación

| Archivo | Contenido |
|---|---|
| [docs/retos-con-ia.md](docs/retos-con-ia.md) | Mi rol, las fases y los retos con mi aporte |
| [ARQUITECTURA.md](ARQUITECTURA.md) | Frontend, base de datos en tiempo real, sincronización y acceso |
| [SPEC.md](SPEC.md) | Reglas del juego, sorteo, puntuación, desempate y podio |
| [preguntas.md](preguntas.md) | Banco de preguntas por tanda y por nivel de desempate |
| [DISENO.md](DISENO.md) | Tema Tokyo Night, colores y las casitas |
| [PRUEBAS.md](PRUEBAS.md) | Escenarios que se probaron, incluida la simulación de dispositivos |
| [PROMPT.md](PROMPT.md) | Texto para pasárselo a Claude y reconstruirlo |
| [referencia/tablero.html](referencia/tablero.html) | El código completo, con nombres de ejemplo genéricos |
| [VIDEO.md](VIDEO.md) | Página con el video de demostración completo |
| [video/demo.gif](video/demo.gif) | Resumen de 15 segundos del recorrido del juego |

## 📄 Licencia

MIT. Ver [LICENSE](LICENSE).
