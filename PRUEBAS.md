# Pruebas

Se probó con simulaciones en un navegador automatizado, con una base de datos simulada en memoria compartida entre varias páginas: dos celulares (moderadores) y una pantalla grande.

## Escenarios

| Escenario | Qué se comprueba |
|---|---|
| Nombres | Lo que escribe un celular lo ve el otro y la pantalla |
| Sorteo | Los tres ven la misma tanda sorteada |
| Marcar | Tras marcar un celular, los tres pasan a la siguiente pregunta |
| Cualquiera marca | Si un celular no marca, el otro puede hacerlo |
| Simultáneo | Si dos marcan a la vez, no se cuenta dos veces y los tres quedan en la misma pregunta |
| Deslizar | Deslizar a la derecha o izquierda avanza la tarjeta |
| Cuarta pareja | Aparece con un botón sin texto y usa su tanda fija |
| Pantalla | El modo de pantalla grande cabe en 720p y 1080p |
| Sin conexión en vivo | Con las suscripciones desactivadas, la consulta de respaldo actualiza en uno o dos segundos |
| Desempate | Rondas de dificultad creciente, sin repetir preguntas |
| Empate total | Si todas las parejas siguen empatadas hasta quedarse sin preguntas, el podio las muestra como ganadoras compartidas |
| Podio | Aparece solo cuando termina el desempate |
| Nombres en las tarjetas | La pareja 1 empieza con el hombre y se alterna |

## Errores encontrados y corregidos
- La tarjeta no avanzaba al deslizar.
- El podio se mostraba antes de terminar una ronda de desempate.
- Etiquetas con mayúsculas incorrectas ("Para Los dos").
- Plural incorrecto ("1 puntos").
- El podio quedaba cortado en pantallas de poca altura.
- Con empates repetidos el desempate se quedaba sin preguntas.
- El desempate mezclaba niveles de dificultad.

## Antes de usarlo en un evento real
1. Dar acceso de colaboradora a quien vaya a marcar desde otro celular.
2. Probar con dos celulares y una pantalla.
3. Pulsar "Reiniciar juego" para borrar los datos de prueba.
