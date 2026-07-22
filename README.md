[README-contrato-tres-compromisos.md](https://github.com/user-attachments/files/30250782/README-contrato-tres-compromisos.md)
# Contrato de comunicación · Tres compromisos

Actividad de cierre para convertir lo trabajado en el curso en un **compromiso personal, concreto y revisable**. Cada persona ordena diez compromisos por prioridad, se queda con los tres primeros y genera con ellos su propio contrato para imprimir y firmar.

Archivo: `contrato-tres-compromisos.html` · Herramienta web autónoma (un solo archivo, sin dependencias que instalar).

Es **individual**: cada hermana hace el suyo («yo me comprometo a…»).

---

## Qué es

Dos pasos:

1. **Ordenar.** Diez compromisos de comunicación se ordenan del más importante (arriba) al menos, **arrastrándolos o con flechas ▲▼**. Los tres primeros se resaltan y una línea de corte marca que solo esos pasan al contrato.
2. **Generar el contrato.** Un botón crea el contrato personal con esos tres: nombre, comunidad, fecha, cada compromiso con su **micro-acción concreta** («en la práctica…»), una **fecha de revisión**, y espacio de firma. Listo para imprimir o guardar en PDF.

## Los diez compromisos

Destilan los cuatro temas del curso, para que el contrato cierre el círculo:

- **Escucha:** escuchar hasta el final · estar presente cuando alguien me habla.
- **Confianza:** hablar con la persona (no de ella) · cumplir lo que digo · reconocer mis errores a tiempo · guardar lo que se me confía.
- **Canales:** poner cada cosa en su canal · cerrar el círculo.
- **Comunicación sensible:** cuidar a quien tiene menos acceso o distinta lengua · preguntar antes de suponer.

## Para quién

Formación en comunicación interna, comunidades y equipos. Pensada como **cierre**: recoge y compromete lo visto en las herramientas anteriores (escucha, confianza, canales, comunicación sensible).

## Cómo usarlo

- **Abrir en local:** doble clic en `contrato-tres-compromisos.html` → se abre en el navegador.
- **En una sesión:** publícalo en línea (ver más abajo) y comparte el enlace o un código QR para que cada persona haga el suyo en su dispositivo.
- **Guardar / firmar:** el botón *Imprimir / Guardar PDF* produce el contrato para firmar a mano. Un aviso salta si se intenta imprimir sin poner el nombre.

> URL publicada: _(pégala aquí cuando la subas a Netlify)_
> Al publicarla, genera su código QR con esa dirección.

## Detalles de diseño

- **Firma de acompañamiento:** el contrato incluye una segunda firma —«una hermana que me acompaña a sostenerlo»—, porque un compromiso se sostiene mejor si alguien lo sabe. Puede quitarse (ver personalización).
- **Fecha de revisión:** se pre-rellena a un mes vista. Un compromiso que nadie revisa se apaga; por eso la revisión es parte del contrato, no un extra.

## Personalizar

- **Los diez compromisos:** array `COMMITMENTS` al principio del `<script>`. Cada uno tiene el texto (`t`) y su micro-acción (`m`). Puedes reescribirlos, quitarlos o añadir más: el número de posiciones se ajusta solo.
- **La fecha de revisión por defecto:** función `generate()` (línea `review.setMonth(...)`).
- **El texto del contrato y las firmas:** en el HTML, dentro del bloque `<section id="contractScreen">`. Para dejar una sola firma, borra el segundo `<div class="slot">` dentro de `.c-sign`.
- **Colores y tipografía:** variables `:root` al principio del CSS (`--gold`, `--accent`, etc.).

## Publicar y compartir

Rápido y gratis con **Netlify Drop**: arrastra el archivo a `app.netlify.com/drop` y obtienes una URL al instante. También sirven GitHub Pages, Cloudflare Pages o tu propio WordPress. Con la URL, genera un **código QR** para proyectar en la sesión.

## Privacidad

La herramienta **no guarda ni envía nada**. El contrato se rellena y se imprime en el propio dispositivo; al recargar la página, lo escrito desaparece. La copia que vale es la que cada una imprime o guarda en PDF. No hay servidor, cuentas ni registro.

## Uso

Libre para formación. Adáptalo, tradúcelo o intégralo en tus materiales según lo necesites.

## Nota de accesibilidad

El **arrastrar** funciona bien en ordenador; en el móvil, el método fiable para reordenar son las **flechas ▲▼** (por eso están siempre disponibles). Así la actividad funciona también para quienes tienen menos soltura con el táctil.
