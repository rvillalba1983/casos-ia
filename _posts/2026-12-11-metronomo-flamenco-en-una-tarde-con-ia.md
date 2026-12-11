---
layout: post
title: "Metrónomo flamenco: de los tangos a 35 palos en una tarde con IA"
date: 2026-12-11 21:00:00 +0100
categories: [casos-de-uso]
tags: [flamenco, musica, metronomo, web, claude, desarrollo]
description: "Crónica de una tarde: un metrónomo web para estudiar y acompañar el compás, que empezó con tangos a las 14:15 y a las 22:00 tenía 35 palos, jaleos con voz propia y 296 marcajes. Qué programó la IA y qué siguió dependiendo del oído de una persona."
image: /assets/img/metronomo/cabecera.png
lang: es
---

<link rel="stylesheet" href="{{ '/assets/css/casos-ia.css' | relative_url }}">

<figure class="post-figura">
  <a href="{{ '/assets/img/metronomo/cabecera.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/metronomo/cabecera.svg' | relative_url }}" alt="Ilustración nocturna del Albaicín con una rueda de compás de 12 tiempos, acentos en 3, 6, 8, 10 y 12, y un metrónomo en el centro, junto al título Metrónomo flamenco"></a>
</figure>

<p class="entradilla">El flamenco se estudia con el compás de fondo, y cada palo tiene el suyo: cuatro tiempos en los tangos, doce en la soleá o las bulerías, con los acentos en sitios distintos. El <strong>Metrónomo flamenco</strong> nació para que cualquiera pueda abrir ese compás en el navegador, sin instalar nada. Esta es la crónica de una sola tarde: a las 14:15 tocaba tangos con sonidos sintéticos y a las 21:59 tenía <strong>35 palos, 296 marcajes y jaleos con voz propia</strong>. La IA escribió el código. Lo que no podía hacer ella es lo que decide si un metrónomo flamenco sirve: <strong>escucharlo</strong>.</p>

<div class="resultado" markdown="0">
  <span class="resultado-titulo">③ El resultado: la web</span>
  <p><strong>Metrónomo flamenco</strong> es gratuito, funciona en el navegador y se puede instalar como app en el móvil o el ordenador.</p>
  <div class="botones">
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-flamenco/" target="_blank" rel="noopener">🪘 Abrir el metrónomo</a>
    <a class="boton secundario" href="https://github.com/rvillalba1983/metronomo-flamenco" target="_blank" rel="noopener">Ver el código</a>
  </div>
</div>

<div class="leyenda" markdown="0">
  Cómo leer este artículo: cada capítulo separa <strong style="color:#b5402a">① el problema</strong>, <strong style="color:#b7791f">② el proceso</strong> y <strong style="color:#2f7d4f">③ la solución</strong>. Las etiquetas distinguen
  <span class="etiqueta hecho">Hecho</span> lo que ya está en la web y
  <span class="etiqueta futuro">Futuro</span> lo que queda pendiente.
</div>

<div class="ficha" markdown="0">
  <div><strong>Proyecto</strong>Metrónomo flamenco, web instalable</div>
  <div><strong>Para qué</strong>Estudiar y acompañar el compás, y compartirlo</div>
  <div><strong>Asistente</strong>Claude</div>
  <div><strong>Tecnología</strong>HTML · JavaScript · Web Audio · Supabase · GitHub Pages</div>
  <div><strong>Desarrollo</strong>11 dic 2026, de 14:15 a 21:59</div>
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/metronomo/mapa-del-caso.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/metronomo/mapa-del-caso.svg' | relative_url }}" alt="Tabla visual con cinco frentes del proyecto (punto de partida, jaleos, sonar a tiempo, crecer y estudiar mejor) y, para cada uno, el problema, el proceso y la solución"></a>
  <figcaption>El caso entero de un vistazo.</figcaption>
</figure>

<figure class="post-figura">
  <a href="{{ '/assets/img/metronomo/cronologia.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/metronomo/cronologia.svg' | relative_url }}" alt="Línea de tiempo de 14:00 a 22:00 con 55 puntos, uno por cambio publicado, agrupados en cinco tramos: primeros pasos, voces y palos, sonar bien, pulir y crecer, y estudiar mejor"></a>
  <figcaption>La tarde, cambio a cambio. Cada capítulo de este artículo es uno de estos cinco tramos.</figcaption>
</figure>

<span class="capitulo-num">Capítulo 1 · 14:15</span>

## Primeros pasos: un compás que se pueda abrir en cualquier sitio

<div class="bloque bloque-problema" markdown="1">
Para estudiar flamenco hace falta llevar el compás, y para llevarlo hay que oírlo muchas veces y a distintas velocidades. Lito quería un metrónomo que **cualquiera pudiera abrir y usar**, sin instalar ni pagar nada, y que no se quedara en un clic: que sonara a palmas, cajón y nudillos, con los acentos de cada palo.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> La primera versión llegó a las 14:15 con **tangos**: un motor de sonido sobre el reloj de audio del navegador, marcajes para estudio, cante y baile, sonidos sintetizados, botón *tap* para marcar la velocidad y un modo de **secuencia por minutos** para encadenar tramos.

Nueve minutos después ya había **seis palos más**: tientos, soleá, alegrías, bulerías, seguiriya y fandangos, con tres marcajes cada uno. Cada palo se muestra con su propia cuenta; las bulerías, por ejemplo, se cuentan desde el 12.
</div>

<div class="bloque bloque-solucion" markdown="1">
Una web en GitHub Pages con los siete palos principales. Sonaba, pero sonaba a ordenador.
</div>

<span class="capitulo-num">Capítulo 2 · 15:26</span>

## Voces y palos: fuera la voz robótica

<div class="bloque bloque-problema" markdown="1">
Los jaleos, esos «¡olé!» o «¡arsa!» que animan el compás, los decía la **voz sintética del sistema**. Y sonaba robótica. Lito pidió quitarla.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> La IA buscó grabaciones libres de jaleos sueltos y no las encontró: en Freesound solo había directos mezclados con guitarra y palmas. Así que cambió el planteamiento: **que la propia web grabe**. Ahora graba desde el micrófono, recorta los silencios, iguala el volumen y guarda cada toma. Después llegaron la subida de notas de voz del móvil y la grabación de palmas, cajón y nudillos propios.

Para que los jaleos no se quedaran en un solo navegador, se guardan en **Supabase**, la misma base de datos que ya usaba otro proyecto del blog, [Siguiente Capítulo](https://rvillalba1983.github.io/casos-ia/siguiente-capitulo-web-para-seguir-series-con-ia/). Cualquiera los oye; subirlos o borrarlos queda para quien tiene permiso.

A la vez llegaron **17 palos más**, agrupados por frecuencia: de la rumba, las sevillanas o los tanguillos a la caña, el martinete o los verdiales.

<div class="reparto" markdown="1">
<div markdown="1">
**🤖 La IA**
Buscó grabaciones libres, programó el grabador y la subida a la web, y escribió los marcajes y los jaleos propios de cada palo nuevo.
</div>
<div markdown="1">
**👤 La persona**
Decidió que la voz robótica no valía y **grabó los jaleos con su voz** desde la propia web.
</div>
</div>
</div>

<div class="bloque bloque-solucion" markdown="1">
Jaleos esporádicos con voz humana, que suenan igual a todo el que abre la web, y 24 palos.
</div>

<div class="bloque bloque-aprendizaje" markdown="1">
Cuando el material que hace falta no existe con licencia libre, **la herramienta puede ayudar a crearlo**. Un grabador dentro de la web resolvió lo que no resolvía ninguna búsqueda.
</div>

<span class="capitulo-num">Capítulo 3 · 17:35</span>

## Sonar bien: a tiempo, con sonidos reales y con cara de Albaicín

<div class="bloque bloque-problema" markdown="1">
Un metrónomo que se atrasa no sirve. Y en una web puede pasar: si el ordenador se ocupa un momento con otra cosa, los golpes salen tarde y se amontonan, mientras la luz que marca el tiempo sigue a lo suyo. Además, los sonidos sintéticos se notaban y la página, con pestañas, era incómoda.
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/metronomo/a-tiempo.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/metronomo/a-tiempo.svg' | relative_url }}" alt="Dos esquemas de un compás de 12: arriba, con el reloj del navegador, los golpes se retrasan y se amontonan mientras la luz sigue; abajo, con el reloj de audio, golpes y luz coinciden"></a>
  <figcaption>El problema de fondo de cualquier metrónomo web, y la solución que usa este.</figcaption>
</figure>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> El motor programa cada golpe **unas décimas de segundo por delante** (hoy, 0,3 s) en el reloj de la tarjeta de sonido, no en el del navegador. Si aun así el ordenador se para, salta los golpes perdidos y **recoloca el pulso** en vez de amontonarlos. La luz de cada tiempo se enciende cuando el golpe sale de verdad por los altavoces y con la fuerza real del golpe: fuerte, normal, suave o silencio.

Para comprobarlo no bastaba con escuchar un rato. Claude escribió una **prueba automática** que hace sonar cada palo a su velocidad mínima y máxima, cambiando de marcaje cada 4 compases, y comprueba que cada golpe cae en su sitio, que ninguno llega tarde y que la luz va con lo que suena.

En el mismo tramo llegaron:

- **Sonidos reales de serie**: grabaciones de palmas, cajón y nudillos con licencia CC0 de Freesound, recortadas al ataque, y acentos más marcados.
- Un **editor de marcajes** sobre la rejilla del compás, para crear patrones propios.
- **Plantillas de secuencia** por palo: calentamiento, subida de velocidad, contratiempos, cierres o resistencia.
- Una **app instalable** que funciona sin conexión.
- Un **rediseño inspirado en el Albaicín**: cal, azulejos, arcos y el atardecer con la Alhambra, todo en una sola página.

<div class="reparto" markdown="1">
<div markdown="1">
**🤖 La IA**
Programó el motor, la sincronización de la luz, las pruebas, el editor, las plantillas y la app instalable, y dibujó la interfaz.
</div>
<div markdown="1">
**👤 La persona**
**Decidió el diseño** y su inspiración en el Albaicín, y revisó que los palos y sus acentos sonaran como deben.
</div>
</div>
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/metronomo/la-web-en-el-movil.jpg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/metronomo/la-web-en-el-movil.jpg' | relative_url }}" alt="Captura de la web en un móvil: cabecera nocturna con el Albaicín, botones de los siete palos principales y más palos plegados, y el visor del compás de tangos con sus cuatro tiempos en arcos y la rejilla de golpes" style="max-width:360px;margin:0 auto;display:block"></a>
  <figcaption>La web en el móvil al terminar el día.</figcaption>
</figure>

<div class="bloque bloque-solucion" markdown="1">
Sonido y luz a la par también en sesiones largas, con sonidos de verdad y una página con identidad propia.
</div>

<span class="capitulo-num">Capítulo 4 · 19:12</span>

## Pulir y crecer: cambios pequeños, uno detrás de otro

<div class="bloque bloque-problema" markdown="1">
Con la web en uso aparecieron los detalles. El botón *tap* mezclaba la velocidad vieja con la nueva. En el móvil, la rejilla de los palos de 12 no cabía. Los jaleos de los fandangos no sonaban y nadie sabía por qué. Y lo que guardaba un usuario solo lo veía él.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> Fue el tramo con más cambios: 26 en algo más de hora y media, casi todos pequeños y cada uno revisable por separado en GitHub.

<figure class="post-figura">
  <a href="{{ '/assets/img/metronomo/ciclo.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/metronomo/ciclo.svg' | relative_url }}" alt="Ciclo de cinco pasos: Lito pide, Claude programa y prueba, el cambio se publica en la web y Lito escucha y valida"></a>
  <figcaption>El ciclo de cada cambio. El último paso siempre fue de una persona.</figcaption>
</figure>

Algunos ejemplos:

- **Tap**: hace la media de los últimos golpes y empieza una serie nueva cuando el ritmo cambia más de un 20 %. Con un 35 %, pasar de 120 a 90 todavía mezclaba las dos velocidades.
- **Jaleos que no sonaban**: en fandangos, el marcaje por defecto era de estudio, y los de estudio no llevan jaleos. No era un fallo, pero lo parecía. Ahora un sello en el visor dice si hay jaleos y avisa cuando el marcaje no los lleva.
- **Móvil**: la rejilla de los palos de 12 cabe sin desplazar y los números quedan encima de sus golpes en cualquier pantalla.
- **Comunidad**: cualquiera con sesión puede guardar marcajes, secuencias y sonidos en la web. Todos ven todo y cada uno borra lo suyo.
- **Velocidad** hasta 400 pulsos por minuto.
- **11 palos más**: tarantos, cantiñas, romeras, mirabrás, caracoles, bamberas, alboreá, liviana, cabales, vidalita y zambra. Y en cada palo, marcajes de solo palmas y de solo cajón.
</div>

<div class="bloque bloque-solucion" markdown="1">
35 palos, comunidad abierta y una web que cabe bien en el móvil.
</div>

<div class="bloque bloque-aprendizaje" markdown="1">
Algunos «fallos» eran **decisiones que no se explicaban**, como los jaleos de los fandangos. A veces el arreglo no es cambiar el comportamiento, sino contarlo en pantalla.
</div>

<span class="capitulo-num">Capítulo 5 · 21:20</span>

## Estudiar mejor: lo que se usa en cada sesión

<div class="bloque bloque-problema" markdown="1">
Con tantos palos y marcajes, lo que faltaba ya no era cantidad. Eran cosas pequeñas de cada sesión de estudio. El compás arrancaba de golpe y el primer compás se perdía. La pantalla del móvil se apagaba en el atril. Y con auriculares Bluetooth la luz iba por delante del sonido.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> Antes de seguir añadiendo, Lito y Claude hicieron una **lista de lo que le falta al metrónomo**, ordenada por prioridad y esfuerzo. El primer bloque, el de «estudiar mejor», se hizo esa misma noche:

- **Modo visual**: el fondo se ilumina en cada acento y aparece grande su número, para verlo de lejos. Y una opción **sin sonido**.
- **Velocidades recomendadas** de cada palo encima de la barra de velocidad.
- **Cuenta de entrada**: medio compás o uno entero de nudillos antes de empezar.
- **Pantalla siempre encendida** mientras suena.
- **Ajuste de retraso de la luz** para auriculares Bluetooth.
- Plantillas de **compases en silencio**: el metrónomo calla a ratos y tú sigues marcando. Si al volver el sonido caes en el 1, llevas el compás.
- Plantillas de **N compases y remate**, para ensayar una pieza de longitud fija.
</div>

<div class="bloque bloque-solucion" markdown="1">
Un metrónomo que acompaña la sesión de principio a fin, no solo el compás.
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/metronomo/cifras.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/metronomo/cifras.svg' | relative_url }}" alt="Cinco cifras: 35 palos, 296 marcajes, 352 plantillas de secuencia, 55 cambios de los que 38 son pull requests, y 7 horas y 44 minutos del primer cambio al último"></a>
  <figcaption>Recuento hecho con el propio código del metrónomo al final del día.</figcaption>
</figure>

<div class="bloque bloque-rigor" markdown="1">
**Sobre las cifras.** Los palos, marcajes y plantillas se han contado con el código de la web, no a mano. Las horas son las de los cambios en el repositorio: 7 h 44 min van del primero al último, **no son horas de trabajo medidas**. Las pruebas automáticas comprueban que cada golpe cae en su sitio, pero **no si un marcaje es fiel al palo**: eso lo decide el oído de quien lo conoce.
</div>

## Lo que queda pendiente

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta futuro">Futuro</span> De la lista de lo que falta, por bloques:

- **Móvil de verdad**: seguir sonando con el móvil bloqueado (en iPhone habrá que probarlo), cambiar la velocidad deslizando el dedo, modo horizontal para el atril, vibración en los acentos y un pedal Bluetooth para arrancar y parar.
- **Para el baile**: secuencias con secciones con nombre (salida, llamada, letra, escobilla, remate), zapateado y pandereta, y variantes de palo, empezando por bulerías y sevillanas completas.
- **Con tu voz y tu guitarra**: una voz que cuente del 1 al 12 y un rasgueo de guitarra por palo, **grabados por Lito**.
- **Método**: fichas de cada palo, una ruta de aprendizaje por niveles, un diario de práctica y la web en inglés.

Queda además una decisión de Lito: qué versión del fandango de Huelva se queda.
</div>

## Límites que conviene tener presentes

- **El navegador manda.** Sonar con el móvil bloqueado depende de lo que permita cada sistema; en iPhone, Safari lo limita.
- **Los jaleos dependen de quien grabe.** Sin grabaciones, la web suena con los sonidos de serie, sin voz.
- **Las pruebas miden el tiempo, no el estilo.** Un marcaje puede caer perfecto y no ser fiel al palo.
- **Comunidad sin moderación.** Hoy cada uno borra lo suyo y el autor puede borrarlo todo; con muchos usuarios haría falta algo más.

## Cuatro ideas para tu propio proyecto

<div class="bloque bloque-aprendizaje" markdown="1">
1. **Empieza por lo mínimo que suena.** Un palo bien hecho a las 14:15 dio la base para los otros 34.
2. **Si no existe el material, que lo cree la herramienta.** El grabador de jaleos sustituyó a una búsqueda sin resultados.
3. **Pide a la IA que pruebe lo que no se puede comprobar a ojo.** Un desfase de unos milisegundos no se ve; una prueba automática sí lo detecta.
4. **El juicio final es de quien conoce el oficio.** La IA programa el compás, pero que suene flamenco lo decide quien lo escucha.
</div>

## Conclusión

El Metrónomo flamenco es el caso más rápido del blog: una tarde, 55 cambios y una web que cualquiera puede abrir. La rapidez no vino de que la IA lo hiciera todo sola. Vino de un reparto claro: **la IA programó y probó, y la persona decidió, grabó y escuchó**. Los jaleos llevan voz humana porque alguien decidió que la robótica no valía, y los palos suenan como deben porque alguien que los conoce los revisó. Lo que falta tiene su lista, y lo más diferente de ella, la voz que cuenta y la guitarra, vuelve a depender de lo mismo: de lo que grabe Lito.

<div class="resultado" markdown="0">
  <span class="resultado-titulo">Prueba el metrónomo</span>
  <p>Gratis, en el navegador y sin conexión una vez instalado. Elige un palo, un marcaje y una velocidad, y a estudiar.</p>
  <div class="botones">
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-flamenco/" target="_blank" rel="noopener">🪘 Abrir el metrónomo</a>
    <a class="boton secundario" href="https://github.com/rvillalba1983/metronomo-flamenco" target="_blank" rel="noopener">Ver el código</a>
  </div>
</div>
