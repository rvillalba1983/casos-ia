---
layout: post
title: "Un kit musical de 8 apps para músicos, hecho con IA"
date: 2026-12-21 13:00:00 +0100
categories: [casos-de-uso]
tags: [musica, metronomo, afinador, web, claude, desarrollo]
description: "Cuatro metrónomos, un afinador, un reproductor para practicar, un repertorio para el directo y lecciones de teoría sobre el mástil: ocho apps gratuitas que comparten una sola base de código. Qué necesita un músico, qué programó la IA y qué decidió, grabó y probó una persona."
image: /assets/img/kit-musical/cabecera.png
lang: es
---

<link rel="stylesheet" href="{{ '/assets/css/casos-ia.css' | relative_url }}">

<figure class="post-figura">
  <a href="{{ '/assets/img/kit-musical/cabecera.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/kit-musical/cabecera.svg' | relative_url }}" alt="Ilustración con el título Un kit musical y ocho círculos con iconos propios (rueda de compás, claves, guitarra, batería, aguja de afinador, cinta, lista y mástil) alrededor de un sello de cera con el número 8"></a>
</figure>

<p class="entradilla">Un músico que estudia necesita muchas cosas a la vez: llevar el compás, afinar, practicar con sus canciones, preparar un concierto y entender lo que toca. Normalmente eso son cinco o seis apps distintas, de pago y que no se hablan entre ellas. Este caso cuenta cómo nació un <strong>kit de ocho apps gratuitas</strong> que se abren en el navegador, funcionan sin conexión y comparten una sola base de código. La IA escribió el código. La idea, los contenidos, los sonidos grabados y la última palabra con el instrumento en la mano fueron de <strong>una persona</strong>.</p>

<div class="resultado" markdown="0">
  <span class="resultado-titulo">③ El resultado: las ocho apps</span>
  <p>Gratis, en el navegador y en 62 idiomas. Todas se pueden instalar como app en el móvil o el ordenador.</p>
  <div class="botones">
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-flamenco/" target="_blank" rel="noopener">Metrónomo flamenco</a>
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-latino/" target="_blank" rel="noopener">Metrónomo latino</a>
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-cancion-autor/" target="_blank" rel="noopener">Metrónomo de canción de autor</a>
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-estilos/" target="_blank" rel="noopener">Metrónomo de estilos</a>
    <a class="boton" href="https://rvillalba1983.github.io/afina/" target="_blank" rel="noopener">Afina</a>
    <a class="boton" href="https://rvillalba1983.github.io/practica/" target="_blank" rel="noopener">Practica</a>
    <a class="boton" href="https://rvillalba1983.github.io/directo/" target="_blank" rel="noopener">Directo</a>
    <a class="boton" href="https://rvillalba1983.github.io/aprende/" target="_blank" rel="noopener">Aprende</a>
  </div>
</div>

<div class="leyenda" markdown="0">
  Cómo leer este artículo: cada capítulo es una necesidad del músico y separa <strong style="color:#b5402a">① el problema</strong>, <strong style="color:#b7791f">② el proceso</strong> y <strong style="color:#2f7d4f">③ la solución</strong>. Las etiquetas distinguen
  <span class="etiqueta hecho">Hecho</span> lo que ya funciona en las apps y
  <span class="etiqueta futuro">Futuro</span> lo que solo está estudiado.
</div>

<div class="ficha" markdown="0">
  <div><strong>Proyecto</strong>Kit musical: ocho apps web hermanas</div>
  <div><strong>Para quién</strong>Músicos que estudian, practican o tocan en directo</div>
  <div><strong>Asistente</strong>Claude</div>
  <div><strong>Tecnología</strong>HTML · JavaScript · Web Audio · IndexedDB · Supabase · GitHub Pages</div>
  <div><strong>Licencia</strong>Código propio 0BSD, libre para cualquier uso</div>
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/kit-musical/mapa-del-caso.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/kit-musical/mapa-del-caso.svg' | relative_url }}" alt="Tabla visual con seis necesidades (el compás, afinar, practicar, tocar en directo, la teoría y una sola base) y, para cada una, el problema, el proceso y la solución"></a>
  <figcaption>El caso entero de un vistazo: una fila por necesidad del músico.</figcaption>
</figure>

<figure class="post-figura">
  <a href="{{ '/assets/img/kit-musical/las-8-apps.jpg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/kit-musical/las-8-apps.jpg' | relative_url }}" alt="Capturas de las ocho apps en un móvil: Metrónomo flamenco, latino, de canción de autor y de estilos arriba; Afina, Practica, Directo y Aprende abajo, cada una con su propio diseño"></a>
  <figcaption>Las ocho apps en el móvil. Cada una tiene su diseño, pero todas comparten el pie con las demás y el selector de idioma.</figcaption>
</figure>

<span class="capitulo-num">Capítulo 1</span>

## Llevar el compás: cuatro metrónomos para cuatro músicas

<div class="bloque bloque-problema" markdown="1">
Un metrónomo de clic sirve para todo y para nada. En flamenco el compás de la soleá tiene 12 tiempos con acentos en sitios concretos. En la salsa manda la clave. En una balada se acompaña con rasgueos, y en el pop, con una batería. Cada música necesita **su compás, sus acentos y sus instrumentos**.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> El primero fue el **Metrónomo flamenco**, que tiene [su propio caso en el blog](https://rvillalba1983.github.io/casos-ia/metronomo-flamenco-en-una-tarde-con-ia/). Su motor de audio, su editor de marcajes y sus secuencias por minutos pasaron después a la base común, y sobre ella nacieron tres hermanos:

- **Metrónomo latino**: de la salsa y el son a la cumbia, el tango o el reguetón, con clave, congas, bongó, güiro y campana. De cada marcaje completo salen solos el «Solo clave», el «Solo conga»… para aprender cada parte por separado.
- **Metrónomo de canción de autor**: balada, folk, vals, bossa, trova, chanson o copla, con rasgueos de cuerdas apagadas, bordones, golpes en la tapa y escobillas. Solo percusión, sin notas, para no pisar la canción.
- **Metrónomo de estilos**: los 20 estilos más escuchados del mundo, elegidos con informes de escucha en plataformas, y lo que no cubren sus hermanos: pop, rock, hip hop, trap, jazz, metal o gospel, con batería y caja de ritmos.

En los cuatro la velocidad va en pulsos por minuto estándar, con la figura al lado, y hay vista en fila, en círculo y en escenario. También comparten una voz opcional que cuenta los tiempos en el idioma de la web, más fuerte en los acentos.

<div class="reparto" markdown="1">
<div markdown="1">
**🤖 La IA**
Escribió el motor común, los marcajes de cada estilo, los sonidos sintetizados y las pruebas de que cada golpe cae en su sitio.
</div>
<div markdown="1">
**👤 La persona**
Decidió qué metrónomos hacían falta y qué estilos entraban, **grabó sonidos y voces** y comprobó cada palo y cada estilo tocando encima.
</div>
</div>
</div>

<div class="bloque bloque-solucion" markdown="1">
**112 palos y estilos y 1.007 marcajes**: 35 palos flamencos, 34 estilos latinos, 23 de canción de autor y 20 de los más escuchados.
</div>

<span class="capitulo-num">Capítulo 2</span>

## Afinar: más que una guitarra

<div class="bloque bloque-problema" markdown="1">
Los afinadores gratuitos suelen pensar en una guitarra con afinación estándar. Pero hay quien toca laúd, violín, ukelele o saxofón, quien usa afinaciones abiertas o quien quiere afinar **su propia voz**.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> **Afina** detecta la nota por el micrófono, en el navegador, con un algoritmo publicado por investigadores y programado desde cero. A partir de ahí se fueron sumando piezas:

- **50 instrumentos** con sus afinaciones más usadas, el La ajustable, temperamentos históricos, aguja o estroboscopio y la nota escrita en los instrumentos transpositores.
- **Afinaciones propias** sin límite, que se comparten con un enlace.
- **Nota y bordón** de referencia, que siguen sonando con el móvil bloqueado.
- **La línea de tu voz**, para ver si cantas afinado.
- **Ejercicios con puntos**: dedos por las cuerdas, escalas, aguantar una nota o distinguir cuál suena más alta. Con racha de días y reto diario.
</div>

<div class="bloque bloque-solucion" markdown="1">
Un afinador para casi cualquier instrumento y para la voz, con ejercicios para calentar.
</div>

<span class="capitulo-num">Capítulo 3</span>

## Practicar con tus canciones: frenar sin desafinar

<div class="bloque bloque-problema" markdown="1">
Para sacar una canción hay que oírla más despacio, repetir el trozo difícil y, a veces, cambiarla de tono para cantarla. Si la frenas sin más, baja el tono y suena como un disco a menos revoluciones.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> **Practica** usa una librería libre de estiramiento de audio, Signalsmith Stretch, para separar la velocidad del tono:

- **Frena sin cambiar el tono** y **cambia el tono sin cambiar la velocidad**, hasta 12 semitonos arriba o abajo.
- **Repite un trozo A-B**, con zoom, trozos guardados y la opción de acelerar un poco en cada vuelta.
- **Saca el tempo** de la canción, o con toques en la pantalla.
- **Graba encima**: tu toma y la canción quedan alineadas y se descargan en WAV, tu toma sola o la mezcla.

Las canciones y las tomas **no salen del aparato**: no se sube nada.
</div>

<div class="bloque bloque-solucion" markdown="1">
Un reproductor de estudio que trabaja con tus propios archivos, sin conexión y sin cuenta.
</div>

<span class="capitulo-num">Capítulo 4</span>

## Tocar en directo: el repertorio en un solo sitio

<div class="bloque bloque-problema" markdown="1">
En un concierto se juntan las letras, los tonos, la cejilla, el tempo de cada tema y el orden de la lista. Todo suele estar en papeles, notas del móvil y la memoria de cada músico.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> **Directo** reúne:

- **Tus canciones** sin límite: tono, tempo, compás, cejilla, duración, notas y letra con acordes.
- **La lista de cada concierto**, en orden y con su duración total.
- **El modo escenario**: la letra en grande, cuenta de entrada, clic, luz al tempo y la letra que baja sola. Se maneja con un **pedal Bluetooth o MIDI**.
- **Armonía rápida**: transportar, calcular la cejilla, escalas con sus acordes y oír acordes y progresiones.

Como en Practica, todo se queda en el aparato.
</div>

<div class="bloque bloque-solucion" markdown="1">
El repertorio y el concierto en una pantalla, y las manos libres para tocar.
</div>

<span class="capitulo-num">Capítulo 5</span>

## Entender la teoría: sobre el mástil y sonando

<div class="bloque bloque-problema" markdown="1">
Mucha gente toca la guitarra sin saber por qué funciona lo que toca. La teoría se suele explicar con diagramas para memorizar, lejos del instrumento.
</div>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> **Aprende** explica la teoría **sobre el mástil de la guitarra** en ocho lecciones. Van del círculo de quintas y cómo se forma un acorde al relativo menor, la dominante o el modo de Mi flamenco con la cadencia andaluza. Cada lección tiene cuatro pasos: Descubre, Mira y escucha, Reto y Úsalo.

Los retos **escuchan la guitarra por el micrófono** y comprueban la nota en el propio navegador, sin grabarla ni enviarla a ningún sitio. También se pueden responder pulsando en la pantalla.

<div class="reparto" markdown="1">
<div markdown="1">
**🤖 La IA**
Programó el mástil, el sonido de guitarra sintetizado, la escucha por micrófono y los retos.
</div>
<div markdown="1">
**👤 La persona**
**Decidió qué contar** en cada lección y cómo, y **probó los retos con su guitarra**.
</div>
</div>
</div>

<div class="bloque bloque-solucion" markdown="1">
Ocho lecciones para quien ya toca algo, con el instrumento en la mano.
</div>

<span class="capitulo-num">Capítulo 6</span>

## Una sola base: ocho apps que se hablan

<div class="bloque bloque-problema" markdown="1">
Ocho apps por separado significan ocho veces el mismo código: el sonido, el idioma, instalarse en el móvil, grabar… Un arreglo habría que hacerlo ocho veces. Y las apps no sabrían nada unas de otras.
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/kit-musical/niveles.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/kit-musical/niveles.svg' | relative_url }}" alt="Esquema en tres niveles: arriba, lo propio de cada una de las ocho apps; en medio, el código de tipo metrónomo y el de utilidades; abajo, la base común a todas"></a>
  <figcaption>Tres niveles de código: lo de todas, lo de cada tipo de app y lo propio de cada una.</figcaption>
</figure>

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta hecho">Hecho</span> El código compartido vive en un repositorio aparte, **«música común»**, y cada app lo carga desde la misma dirección web. Así, **un arreglo en la base llega a todas** en la visita siguiente. Lo que comparten:

- **62 idiomas**. El español es la base, el inglés está revisado a mano y el resto es traducción automática.
- **App instalable y sin conexión**, en ordenador, Android e iPhone.
- **Grabar lo que suena**, con el micrófono a la vez y quitando el eco del altavoz. Lo grabado en un metrónomo aparece en «Mis grabaciones» de Afina o de Practica.
- **Enlaces entre apps**: el tempo que saca Practica se lleva a un metrónomo, y el tono de la canción, al bordón de Afina.
- **Rutinas de práctica**: una lista de pasos de una app a otra, con sus minutos y un botón de «Siguiente paso», que se comparte con un enlace.
- **Recibir audios** compartidos desde otras apps del móvil, en Android.
- El sello **«Creada por Lito»**, con los créditos de cada app y la política de privacidad.

<div class="reparto" markdown="1">
<div markdown="1">
**🤖 La IA**
Separó el código común en niveles, programó los enlaces, las rutinas y las grabaciones compartidas, y tradujo las apps.
</div>
<div markdown="1">
**👤 La persona**
Tuvo **la idea del kit**: que fueran apps hermanas y conectadas. **Decidió el diseño** de cada una y el sello, y pidió las conexiones entre apps.
</div>
</div>
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/kit-musical/conexiones.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/kit-musical/conexiones.svg' | relative_url }}" alt="Esquema: Practica pasa el tempo a los cuatro metrónomos y el tono a Afina; los metrónomos y Afina guardan en Mis grabaciones, desde donde Practica graba encima; las Rutinas encadenan pasos entre apps"></a>
  <figcaption>El kit funciona como un estudio: cada app pasa su trabajo a la siguiente.</figcaption>
</figure>

<div class="bloque bloque-solucion" markdown="1">
Ocho apps con su propia identidad que se comportan como una sola herramienta.
</div>

<div class="bloque bloque-aprendizaje" markdown="1">
La segunda app es la que obliga a ordenar. Con una sola, todo puede estar mezclado. Con dos ya se ve qué es común y qué es propio, y **separarlo a tiempo** fue lo que permitió llegar a ocho sin multiplicar el trabajo.
</div>

<figure class="post-figura">
  <a href="{{ '/assets/img/kit-musical/cifras.svg' | relative_url }}" title="Ver a tamaño completo"><img src="{{ '/assets/img/kit-musical/cifras.svg' | relative_url }}" alt="Cinco cifras: 8 apps, 112 palos y estilos, 1.007 marcajes, 50 instrumentos en el afinador y 62 idiomas"></a>
  <figcaption>Palos, estilos y marcajes contados con el propio código de las apps.</figcaption>
</figure>

<div class="bloque bloque-rigor" markdown="1">
**Sobre las cifras y los límites.** Los palos, estilos y marcajes se han contado ejecutando el código de cada metrónomo. No incluyen los marcajes «Solo…» que se generan solos a partir de los demás. Las **voces que cuentan** los tiempos no las grabó nadie: están generadas con servicios de voz sintética. Las traducciones, salvo el español y el inglés, **son automáticas** y pueden tener errores.
</div>

## Lo que queda pendiente

<div class="bloque bloque-proceso" markdown="1">
<span class="etiqueta futuro">Futuro</span> Está estudiado, pero **no decidido ni empezado**, publicar las apps en **Google Play** y en la **App Store**. Las tiendas serían un escaparate más: las webs seguirían igual. Si se hace, el plan sería empezar por Google Play, más barato y con menos cambios, y dejar Apple para después, probablemente como una sola app que reúna las ocho.
</div>

## Límites que conviene tener presentes

- **En iPhone cada app instalada guarda aparte.** Las grabaciones compartidas no se ven de una app a otra; hay que pasarlas guardándolas en el aparato.
- **El navegador manda.** Seguir sonando con la pantalla bloqueada o recibir audios de otras apps depende de lo que permita cada sistema.
- **El micrófono tiene retraso.** Varía de un móvil a otro; por eso los metrónomos traen un ajuste con toques para que la luz y el sonido vayan juntos.
- **Las pruebas miden el tiempo, no el estilo.** Que un marcaje suene a salsa o a bulerías lo decide quien lo toca.

## Cuatro ideas para tu propio proyecto

<div class="bloque bloque-aprendizaje" markdown="1">
1. **Empieza por una app que funcione.** Las otras siete crecieron sobre lo que el primer metrónomo ya resolvía.
2. **Ordena lo común en cuanto aparezca la segunda.** Un repositorio compartido ahorra repetir cada arreglo ocho veces.
3. **Piensa en el recorrido, no solo en las piezas.** Los enlaces, las grabaciones compartidas y las rutinas son lo que convierte ocho apps en un kit.
4. **Que el último paso sea humano.** La IA programa el afinador y el compás, pero si suena bien lo comprueba alguien con el instrumento.
</div>

## Conclusión

El kit musical demuestra que una persona sola, con ayuda de la IA, puede montar un **conjunto completo de herramientas**: ocho apps, más de mil marcajes y 62 idiomas, gratis y sin instalar nada. Pero el reparto sigue igual que en el resto del blog. **La IA programó, probó y tradujo. La persona tuvo la idea, eligió qué entraba, grabó sonidos y voces, y escuchó cada app con su instrumento.** Sin eso, habría ocho apps que funcionan. Con eso, hay un kit que suena a música.

<div class="resultado" markdown="0">
  <span class="resultado-titulo">Prueba el kit</span>
  <p>Empieza por la que más necesites; desde el pie de cada app se llega a las demás.</p>
  <div class="botones">
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-flamenco/" target="_blank" rel="noopener">Metrónomo flamenco</a>
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-latino/" target="_blank" rel="noopener">Metrónomo latino</a>
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-cancion-autor/" target="_blank" rel="noopener">Metrónomo de canción de autor</a>
    <a class="boton" href="https://rvillalba1983.github.io/metronomo-estilos/" target="_blank" rel="noopener">Metrónomo de estilos</a>
    <a class="boton" href="https://rvillalba1983.github.io/afina/" target="_blank" rel="noopener">Afina</a>
    <a class="boton" href="https://rvillalba1983.github.io/practica/" target="_blank" rel="noopener">Practica</a>
    <a class="boton" href="https://rvillalba1983.github.io/directo/" target="_blank" rel="noopener">Directo</a>
    <a class="boton" href="https://rvillalba1983.github.io/aprende/" target="_blank" rel="noopener">Aprende</a>
    <a class="boton secundario" href="https://github.com/rvillalba1983/musica-comun" target="_blank" rel="noopener">Ver el código común</a>
  </div>
</div>
