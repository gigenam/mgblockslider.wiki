[Read in english](https://github.com/gigenam/mgblockslider/wiki)

# Bienvenido a la Wiki de MG Block Slider!

Aquí puedes aprender a usar y personalizar este simple plugin.

## Índice

- [Primera configuración](#primera-configuración)
- [Opciones](#opciones)
  - [Slides](#slides)
- [Personalizaciones avanzadas](#personalizaciones-avanzadas)
  - [Miniaturas](#Miniaturas)
- [Traducciones](#traducciones)

<br>

## Primera configuración

Una vez que lo instalaste y activaste, puedes ir a una página, o entrada o la
sección de widgets. Dentro, agrega un nuevo bloque y ve a la categoría **multimedia**,
o empieza a buscar **mg block...**

Primera cosa que veras es un bloque en blanco con la opción de modificar el título
y un ícono de **+**. El título es importante no solo para organización, también
para agregar un ID único al slider. Con nombres/IDs únicos puedes agregar múltiples
sliders en un mismo contenido.

Después de eso, es hora de agregar tu primera **tarjeta** haciendo clic en el
ícono **+**. Puedes agregar todas las tarjetas que quieras, pero ten cuidado,
demasiadas pueden afectar al rendimiento de tu sitio.

Después de eso, es hora de agregar tu primer bloque dentro de la **tarjeta**.
Clic en el ícono **+** y selecciona uno de los bloques pre-seleccionados para usar.
¿Qué paso, no puedes encontrar un bloque específico? No te preocupes, estás viendo
los _recomendados_, pero para acceder a _cualquier_ bloque, usa un **grupo** o
**columnas** o cualquier otro bloque que te permita agregar hijos.

De nuevo. Puedes agregar todos los bloques que quieras dentro de una **tarjeta**,
spero para imágenes y videos es recomendable uno por tarjeta.

Ahora, si quieres agregar otra **tarjeta**, has clic en el bloque padre y clic en
el ícono **+** de la esquina inferior derecha.

Esta cosa puede ser muy grande y ocupar mucho espacio en tu editor, verdad? No
te preocupes. Por eso es que tienes dos flechas en las esquinas superiores del
bloque principal del slider.

La **flecha derecha** compacta todas las tarjetas hasta que tocas en una para
editarla. Y se compacta nuevamente cuando tocas en otra parte.

La **flecha izquierda** activará el modo super compacto, y sólo veras el título
del slider (acá es cuando viene bien tener nombres personalizados).

Después de esta primer configuración, puedes guardar y ver como se ve en tu sitio.
Siguiente paso, opciones y configuraciones.

<br>

## Opciones

Tienes un slider listo y funcionando. Ahora es momento de cambiar cosas para
hacerlo un poco más personal.

Selecciona el bloque principal y ve al panel de configuración de la derecha
(si no lo vez, clic en el ícono de engranaje en la esquina superior derecha del
editor).

Ahora tienes unos cuantos paneles. Comencemos de arriba hacia abajo (excluyendo
la ayuda).

<br>

### Navegaciones

**Flechas de navegación**: Agrega o quita las flechas de anterior y siguiente.

**Auto ocultar flechas**: Muestra las flechas solo cuando el puntero pasa por
arriba. O cuando haces clic en móviles.

**Flechas verticales**: Permite controlar la orientación de las flechas.
Puede resultar útil si se selecciona las animaciones verticales. 

**Tipo de flechas**: Puedes seleccionar tres. Por defecto, cubos y círculos.

**Puntos de paginación**: Agrega o quita un punto por cada tarjeta debajo del slider.

**Auto ocultar puntos**: Muestra los puntos solo cuando el puntero pasa por
arriba. O cuando haces clic en móviles.

**Tipo de paginación**: Puedes seleccionar cuatro. Círculos, cubos, círculos con
fondo y cubos con fondo.

**Paginación flotante**: Puedes agregar los controles dentro de las trajetas.

**Posición** (de paginación): Selecciona en que parte del slider quieres agregar
los controles ( arriba | derecha | abajo | izquierda ).

**Navegación con miniaturas**: Si tienes imágenes o videos, puedes mostrar una
navegación debajo del slider con pequeñas vistas previas.

**Auto ocultar miniaturas**: Muestra las imágenes solo cuando el puntero pasa por
arriba. O cuando haces clic en móviles.

**Navegación por gestos**: Cambia las tarjetas con tus dedos en pantallas
táctiles o con las flechas izquierda y derecha del teclado.

<br>

### Animaciones

**Auto comenzar animaciones**: Arranca las animaciones luego de que se cargue la
página.

**Para animaciones al interactuar**: Para las animaciones cuando el puntero pasa
por arriba. O cuando haces clic en móviles.

**Animaciones verticales**: Por defecto, las animaciones son horizontales. Activa
esto para hacerlas verticales.

**Tipo de animación**: Puedes seleccionar cuatro animaciones. Deslizar, desvanecer,
tarjetas, y sin animación (Este último es principalmente para accesibilidad, sólo
cambia las tarjetas de forma instantanea).

**Tipo de transición**: Puedes seleccionar las transiciones CSS por defecto, como
linear, ease, etc. Y agregar personalizadas con `steps()` o `cubic-bezier()`.
Lee más acerca [aquí](https://developer.mozilla.org/es-US/docs/Web/CSS/transition-timing-function#syntax)
(en ingles) y revisa [cubic-bezier.com](https://cubic-bezier.com/) para agregar 
transiciones con solo copiar y pegar.

**Duración entre tarjetas**: Cuantos segundos quieres esperar entre tarjetas.
Siempre agrega un valor mayor que la velocidad de animación.

**Velocidad de animación**: Cuantos segundos va a durar la transición. Siempre
agrega un valor menor que la duración entre tarjetas.

<br>

### Media

**Pausar contenido al perder foco**: Pausa las animaciones cuando el slider no es
visible. Por ejemplo, hiciste suficiente scroll hacia abajo. En caso de tener
videos con reproducción automática, este se va a pausar cuando se cambie de tarjeta
y ya no esté en foco.

**Esperar a terminar los videos**: Previene que la animación automática cambie
de tarjeta cuando hay videos con reproducción automática. Espera hasta que el
video termine y luego cambia de tarjeta.

<br>

### Tema

Puedes cambiar entre controls claros y oscuros.

**Altura mínima automática**: Todas las tarjetas van a tener el mismo alto. Esto
es determinado por la más alta.

En caso que quieras agregar múltiples bloques en una tarjeta con **altura mínima automática**
activada, primero agregar un bloque de **grupo** para prevenir problemas. Con esta
opción activa, cada hijo directo de la tarjeta va a ocupar el 100% del alto.

<br>


### Lightbox

**Abrir contenido en lightbox**: Puedes abrir las tarjetas a tamaño completo.

**Cómo abrir el lightbox**: Selecciona como interactuar con las tarjetas. Tocando en 
cualquier parte de la tarjeta actual, o agregando un botón `+`. El botón es útil
cuando tienes videos, porque si haces clic sobre estos, vas a pausarlo/pararlo.

**Flechas de navegación**: Si activas la navegación, puedes ir cambiando las tarjetas
a tamaño completo.

**Mostrar contador de tarjetas**: Muestra un contador en la esquina superior izquierda
con "Tarjeta actual"/"total de tarjetas". Ex: 2/6.

<br>

### Avanzado

**Restaurar a valores por defecto**: Restaura todas las opciones a sus valores
por defecto. Los cambios serán aplicados al guardar.

<br>

## Tarjetas

Las tarjetas no tienen ninguna opción personalizada. Si quieres agregar fondo o
separación, etc. Modifica los bloques internos que agregues.

Por ejemplo, agrega un párrafo y configura los estilos personalizados de ese.
¿Quieres más separación entre el contenido y el slider? Agrega un bloque de grupo
o similar y configura la separación o alineación.

<br>

## Personalizaciones avanzadas

Bien, modificaste cada opción, pero hay algo que no te gusta, o tu cliente quiere
algo más personal. Vamos a tocar un poco de CSS para cambiar las flechas, poe ejemplo.

Si investigas los archivos del plugin, vas a encontrar imágenes SVG, pero son
usadas como fondo y no puedes cambiar el color. `fill` no funciona. Esto es una
decisión personal para que puedas hacer modificaciones de una forma muy fácil,
ya que sólo tienes que crear tus imágenes (en cualquier formato), y agregarlas
con una sola linea de código.

Vamos a suponer que ya tienes tu tema hijo parta hacer todas las modificaciones
y quieres las flechas personalizadas. Agrega tu imagen al tema y en el archivo
CSS agrega esto:

```css
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__control__arrow {
  /* estilos por defecto. */
  background: url("ruta/a/imagen.ext") no-repeat center/contain;

  /* solo se cambia la imagen. */
  background-image: url("ruta/a/imagen.ext");

  /* agregar color de fondo. */
  background-color: #123456;
}
```

En el caso de las flechas, por defecto, la izquierda tiene `transform: rotate(180deg)`.
De esta forma sólo necesitas una imagen, pero puedes cambiar esto también:

```css
.wp-block-mgblockslider-slider
  .wp-block-mg-block-slider-slider__control__arrow--prev {
  transform: rotate(0);
}
```

Simple y fácil. Sin `!important`, ni tocando JavaScript o PHP.

Pero, digamos que eres un desarrollador avanzado en CSS y sientes que esta ayuda
fue una pérdida de tiempo, puedes ver esto en medio minuto con las herramientas
de desarrollo del navegador. ¿Sabías que también puedes crear tus propias animaciones?

las animaciones de deslizar, desvanecer y tarjetas están todas hechas en css.
Déjame mostrarte con el ejemplo de deslizar (o slide), para que puedas modificarlo
como quieras.

```css
/** Perdón por los selectores largos, es para evitar sobreescrituras. */

.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__container.is-slide .wp-block-mg-block-slider-slide__prev {
  transform: translate3d(-100%, 0, 0);
}
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__container.is-slide .wp-block-mg-block-slider-slide__next {
  transform: translate3d(100%, 0, 0);
}
```

Puedes buscar en el archivo `slider.css`:

- `.wp-block-mg-block-slider-slider__container.is-slide`
- `.wp-block-mg-block-slider-slider__container.is-fade`
- `.wp-block-mg-block-slider-slider__container.is-cards`

Como puedes ver, este slider funciona principalmente con tres clases para transiciones.

- Tarjeta actual (`.wp-block-mg-block-slider-slide__current`)
- Tarjeta anterior (`.wp-block-mg-block-slider-slide__prev`)
- Tarjeta siguiente (`.wp-block-mg-block-slider-slide__next`)

Con estas tres clases puedes crear todo tipo de animaciones. Que te diviertas!

<br>


### Miniaturas

Cuando agregas contenido sin imágenes y tienes la navegación de [miniaturas](#navegaciones)
activada, o cuando agregas videos, verás una vista previa genérica para cada tipo.
Para cambiarlas, ve a la carpeta `img` dentro del plugin, copia las imágenes
`img-thumb.jpg` y `video-thumb.jpg` y pegalas en tu tema. Luego solo tienes
que agregar los siguientes estilos:

```css
/** Imágenes */
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__thumbnails .wp-block-mg-block-slider-slider__thumb--img {
  background: url("ruta/a/img-thumb.jpg") no-repeat center/cover;
}

/** Videos */
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__thumbnails .wp-block-mg-block-slider-slider__thumb--video {
  background: url("ruta/a/video-thumb.jpg") no-repeat center/cover;
}
```

<br>

## Traducciones

Hay una gran variedad de idiomas y variaciones, y puedes crear los tuyos con un
par de copiar y pegar.

Para crear una nueva traducción, necesitas 3 archivos, 1 para el editor y dos para
el sitio público.

Empecemos con el editor, los controles. Ve a la carpeta del plugin y encontraras
una carpeta llamada `languages`. Copia y pega el archivo `mg-block-slider-es_AR-mg-block-slider-slider-editor-script.json` 
y cambia el código de idioma en el nombre. Por ejemplo, para Alemania: 
`mg-block-slider-de_DE-mg-block-slider-slider-editor-script.json`

Luego abre el archivo y cambia el atributo `lang` en la linea 10 con `de_DE` y
todas las cadenas de texto en español.

Ahora para el sitio. La forma más fácil es con la aplicación [PoEdit](https://poedit.net).
Abre el archivo `mg-block-slider-es_AR.po` y guarda con el nuevo código (De nuevo
para Alemán, `mg-block-slider-de_DE.po`). Edita todas las cadenas de texto y salva.
Después de eso, tienes que tener otro archivo igual con la extensión `.mo`.

Como alternativa, puedes usar [Loco Translate](https://wordpress.org/plugins/loco-translate/)
dentro de tu instalación de WordPress para los archivos `.po` y `.mo`.