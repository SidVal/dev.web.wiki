# Accesibilidad y Velocidad

## Velocidad

### Texto visible

* Asegúrate de que el texto permanece visible mientras se carga la fuente web

>Utiliza la característica de CSS "font-display" para que los usuarios vean el texto mientras se carga la fuente web. _[Más info](https://web.dev/font-display?utm_source=lighthouse&utm_medium=unknown)_

* Otras referencias
  * [Cómo Utilizar Icon Fonts de WordPress de Forma Correcta (Mejor Desempeño)](https://kinsta.com/es/blog/icon-fonts-de-wordpress/)

## UX

### `aria-hidden="true"`
Importante para tener en cuenta de introducir este código en elementos que no queremos que los navegadores tengan en cuenta dichos elementos cuando visibilizan la página si el lector no está "leyendo" (por ejemplo a través de navegadores web que leen en voz alta el contenido).

### `msapplication-tap-highlight`
Encontré un meta tag que nunca había leído: `<meta name="msapplication-tap-highlight" content="no">`
Y googleando, llegué a un artículo que dice: [Haz que tu sitio sea táctil](https://developers.google.com/web/fundamentals/design-and-ux/input/touch?hl=es), es muy interesante lo que dice ahí, así que habría que tenerlo en cuenta.
