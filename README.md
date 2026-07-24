[README-contrato-tres-compromisos.md](https://github.com/user-attachments/files/30332636/README-contrato-tres-compromisos.md)
# Contrato de comunicación · Tres compromisos

Actividad de cierre para convertir lo trabajado en el curso en un **compromiso personal, concreto y revisable**. Cada persona ordena una lista de compromisos, se queda con dos, **escribe un tercero con sus propias palabras** y genera con ellos su contrato para imprimir y firmar.

Archivo: `contrato-tres-compromisos.html` · Herramienta web autónoma (un solo archivo, sin dependencias que instalar).

Es **individual**: cada hermana hace el suyo («yo me comprometo a…»).

---

## Qué es

Tres pasos:

1. **Recuperar el contexto (opcional).** Dos campos para traer lo trabajado esa mañana: su **punto más frío en el termómetro de la escucha** y **el canal que acordaron como «el oficial»** en el semáforo. Si los rellena, aparecerán en el contrato como el porqué de sus compromisos.
2. **Ordenar y elegir.** Diez compromisos se ordenan por prioridad —arrastrando o con flechas ▲▼—. **Los dos primeros** pasan al contrato. Debajo, un bloque destacado para **escribir el tercero con sus propias palabras**: el que más compromete.
3. **Generar el contrato.** Nombre, comunidad, fecha, los tres compromisos con su **micro-acción editable** («en la práctica…»), la **fecha de revisión** y **quién se lo va a preguntar**, más el espacio de firma. Listo para imprimir o guardar en PDF.

## Los diez compromisos de la lista

Destilan los cuatro temas del curso, para que el contrato cierre el círculo:

- **Escucha:** escuchar hasta el final · estar presente cuando alguien me habla.
- **Confianza:** hablar con la persona (no de ella) · cumplir lo que digo · reconocer mis errores a tiempo · guardar lo que se me confía.
- **Canales:** poner cada cosa en su canal · cerrar el círculo.
- **Comunicación sensible:** cuidar a quien tiene menos acceso o distinta lengua · preguntar antes de suponer.

Son un punto de partida: el tercer compromiso, el propio, es el que de verdad ancla.

## Para quién

Formación en comunicación interna, comunidades y equipos. Pensada como **cierre**: recoge y compromete lo visto en las herramientas anteriores (escucha, confianza, canales, comunicación sensible).

## Cómo usarlo

- **Abrir en local:** doble clic en `contrato-tres-compromisos.html` → se abre en el navegador.
- **En una sesión:** publícalo en línea (ver más abajo) y comparte el enlace o un código QR para que cada persona haga el suyo en su dispositivo.
- **Avisa antes de empezar:** que tengan a mano su lectura del termómetro y el canal acordado, para rellenar los campos de contexto. Las herramientas no comparten datos entre sí, así que esos dos datos se copian a mano.
- **Guardar / firmar:** el botón *Imprimir / Guardar PDF* produce el contrato para firmar. Un aviso salta si se intenta imprimir sin poner el nombre.

> **URL publicada:** `https://xiskya.github.io/contrato/`
> Publicada en GitHub Pages. Si algún día cambias esa dirección, habrá que regenerar su QR.

## Detalles de diseño

- **El tercer compromiso lo escribe ella.** Del listado pasan solo dos: lo que uno redacta compromete mucho más que lo que elige de un menú.
- **Micro-acciones editables.** El «en la práctica…» viene pre-rellenado como sugerencia, pero se puede reescribir con nombre y hora concretos: ahí está la diferencia entre un propósito y un plan.
- **Revisión con persona, no solo con fecha.** El contrato dice a quién le ha pedido que se lo pregunte ese día. Una revisión sin nadie detrás no ocurre.
- **Firma de acompañamiento:** una segunda firma —«una hermana que me acompaña a sostenerlo»—, porque un compromiso se sostiene mejor si alguien lo sabe. Puede quitarse (ver personalización).

## Personalizar

- **Los compromisos de la lista:** array `COMMITMENTS` al principio del `<script>`. Cada uno tiene el texto (`t`) y su micro-acción sugerida (`m`). Puedes reescribirlos, quitarlos o añadir más: el número de posiciones se ajusta solo.
- **Cuántos pasan del listado:** constante `TOP` (por defecto `2`). Si la subes a 3, el tercero propio se sumaría como cuarto: ajusta también los textos de la cabecera y de la línea de corte.
- **La fecha de revisión por defecto:** función `generate()` (línea `review.setMonth(...)`).
- **Los campos de contexto:** en el HTML, bloque `<div class="ctx">` (ids `ctxCold` y `ctxChannel`). Si no usas las otras herramientas, puedes eliminarlo entero.
- **El texto del contrato y las firmas:** en el HTML, dentro de `<section id="contractScreen">`. Para dejar una sola firma, borra el segundo `<div class="slot">` dentro de `.c-sign`.
- **Colores y tipografía:** variables `:root` al principio del CSS (`--gold`, `--accent`, etc.).

## Publicar y compartir

Rápido y gratis con **Netlify Drop**: arrastra el archivo a `app.netlify.com/drop` y obtienes una URL al instante. También sirven GitHub Pages, Cloudflare Pages o tu propio WordPress. Con la URL, genera un **código QR** para proyectar en la sesión.

## Privacidad

La herramienta **no guarda ni envía nada**. El contrato se rellena y se imprime en el propio dispositivo; al recargar la página, lo escrito desaparece. La copia que vale es la que cada una imprime o guarda en PDF. No hay servidor, cuentas ni registro.

## Uso

Libre para formación. Adáptalo, tradúcelo o intégralo en tus materiales según lo necesites.

## Nota de accesibilidad

El **arrastrar** funciona bien en ordenador; en el móvil, el método fiable para reordenar son las **flechas ▲▼** (por eso están siempre disponibles). Así la actividad funciona también para quienes tienen menos soltura con el táctil.
