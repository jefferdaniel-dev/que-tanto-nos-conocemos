# Retos con la IA: cómo lo fui guiando

Esto no salió de un solo prompt. Salió de muchas conversaciones cortas en las que yo decidía qué pedir, probaba y corregía. Aquí están las fases, con lo que pedí, lo que salió mal y cómo se resolvió.

Empecé un jueves. El viernes en la noche ya lo usamos en el evento.

## Mi rol

La IA ejecuta rápido, pero hay que saber qué pedir, qué probar y qué está mal. Mi trabajo fue ese: decidir, revisar y corregir.

## Cómo trabajé con la IA

El juego se fue armando por fases. En cada una decidí qué pedir y qué ajustar.

### La necesidad

**Qué pedí:** una forma de que el público viera la competencia de un juego de parejas que, visto desde afuera, era solo gente escribiendo en tableros.

**Decisión mía:** montar un backend en FastAPI, el front en Vercel y una base de datos era demasiado para una noche. Pregunté si todo podía vivir en un artefacto de Claude.

### Propuesta antes del diseño

**Qué pedí:** una propuesta escrita primero, sin diseñar nada todavía.

**Qué aclaré:** las reglas del sorteo de tandas, la cuarta pareja opcional, el tema visual y que la pantalla grande mostrara lo mismo que los celulares.

### Interfaz y juego

**Qué salió:** tarjetas que se deslizan, una carrera con iniciales de las parejas, la cuarta pareja con un botón sin texto, y la etiqueta de a quién va dirigida cada pregunta.

**Ajustes míos:** que la cuarta pareja solo tuviera el botón, sin texto; que las preguntas siguieran el estilo corto de las que ya tenía; y que el nombre apareciera en la esquina de cada tarjeta.

### Cierre del juego

**Qué pedí:** que la pareja ganadora resaltara de verdad.

**Qué salió:** un podio que reemplaza la carrera, con un versículo (Eclesiastés 4:9, NVI) y las parejas ordenadas por puntos.

**Desempate:** pedí un desempate por rondas con dificultad creciente. Las preguntas las clasificamos por niveles.

### Rediseño

**Qué pedí:** un diseño más romántico y de parejas, conservando el tema oscuro. Se cambiaron los carros de la carrera por casitas sobre la roca, que además tienen un sentido para el público de la iglesia.

### Respaldo en papel

Por si fallaba la aplicación, armamos un PDF con el guion de apertura, las preguntas, quién responde en cada una y una cuadrícula de bien o mal para marcar con lápiz. También pensamos qué hacer con solo dos tableros en el desempate.

## Los retos

Lo que salió mal, cómo se detectó y qué aporté para resolverlo.

### 1. Sincronización: todos ven lo mismo

**El reto:** mi esposa y yo íbamos a usar dos celulares a la vez, y una pantalla grande iba a mostrar el juego.

**Corrección mía:** al principio se entendió que cada pantalla podía ir en una pregunta distinta. Aclaré que no: todos ven lo mismo, cualquiera puede marcar si el otro no lo hizo, pero nadie se adelanta ni se atrasa. Eso definió el diseño del estado compartido.

### 2. Primeros errores que detecté

- Al deslizar la tarjeta no pasaba a la siguiente pregunta. La causa era un manejador de clics que se activaba por error sobre los puntos de navegación. Se corrigió separando esos elementos.
- Al terminar una tanda faltaba una forma de pasar a la siguiente pareja. Se agregó un botón al final.

### 3. Rendimiento y acceso

- En el computador de la pantalla grande, las actualizaciones se veían lentas. Se agregó una consulta periódica de respaldo para que la pantalla se actualizara aunque la conexión en vivo fallara.
- Probé con dos dispositivos simulados y una pantalla para confirmar que todo se sincronizaba.
- Revisamos quién puede editar y quién solo ver, para que el público no pudiera cambiar nombres ni marcar respuestas.

### 4. El error del desempate

**Qué encontré yo:** cuando varias parejas seguían empatadas y se acababan las preguntas, el juego no sabía qué hacer.

**Cómo se resolvió:** cuando no quedan preguntas, las parejas que sigan empatadas con más puntos comparten el primer lugar. El podio lo muestra con una corona en cada una.

**Otro detalle:** el orden de las preguntas de desempate mezclaba niveles. Pedí que primero fueran todas las fáciles, luego las medias y al final las difíciles.
