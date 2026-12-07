# Client requirements — Marcando Ando website

Source: text sent by Javiera, CEO of Marcando Ando, received 2026-10-23.
The original is in Spanish and is reproduced verbatim in the second half of this
document. The first half is an English summary and the open questions. If the
two disagree, the original wins. Specs in `specs/` are derived from this
document and refer back to it.

Reference site she likes: <https://uniformesgirasol.cl/> (not yet reviewed).

## Summary (English)

**Goal.** A website for Marcando Ando ("Marcamos tus ideas") that shows the
catalog of personalized products and finished work, and makes quoting and
buying easy. It should feel creative, close, happy and personal.

**Visual identity.** Use the official logo and the brand colors: pink, teal,
yellow, purple and navy. Prefer white or light backgrounds so products stand
out. Cheerful, modern and tidy, not overloaded. Real photos of real products.

**Home page.** Logo; navigation (products, quote, offers, finished work,
contact); a main collage image of personalized products; a prominent
"Cotizar por WhatsApp" button at the bottom left; at the end, a link to
Instagram, a contact email (she does not have one yet) and WhatsApp again.

**Catalog.** Ten categories: bottles, t-shirts, hoodies, pencil cases, socks,
school products, gifts, products for courses and graduating classes,
products for special dates, clothing labels. New categories and products can
be added without redesigning the site. Each product has a name, real photos,
a description, a reference or "from" price, personalization options (for
example a mockup saying "your logo or design here") and size, color and
material information where relevant. Prices are editable from the admin.

*Changed 2026-10-31 by Javiera's feedback (below): no categories; only two groups,
"Productos" and "Packs".*

**Product page.** Photos, available designs, detailed description, price,
personalization options (including the print size), minimum quantities if any
and a quote button. A product can have several variants (for example a bottle
with different designs, names, colors and themes).

**Gallery of designs and finished work** (especially important). Finished
products, individual graphic designs, grouped by theme: schools and courses,
personalized gifts, sports teams, Christmas and other special dates. New
designs are added constantly. Each design can relate to one or more catalog
products (for example a class design used on a bottle, a pencil case, a
t-shirt or a hoodie).

**Schools and courses section.** Gifts for teachers and classmates, products
for school generations, bottles with names, pencil cases, class t-shirts and
hoodies, designs for school activities, graduations and farewells. Parents
and course representatives should easily find ideas for group gifts.

**Functional requirements.** Responsive (phone, tablet, computer); simple
navigation; catalog by category; product search; filters by product type and
theme; direct WhatsApp buttons; Instagram integration; admin panel to add
products and edit prices, photos and descriptions; new categories; updatable
gallery; image optimization for fast loading; basic SEO; own domain; SSL.

**Quotes and orders.** First stage: the site works mainly as a catalog and
quoting channel, and a cart "only if it is not complex". The customer picks a
product and is sent to WhatsApp. The message should be pre-filled with product
name, chosen variant or design, quantity and requested personalization.
Example: "Hola, quisiera cotizar 20 botellas personalizadas para mi curso. Me
interesa el diseño que aparece en la web."

**Contact.** WhatsApp +56 9 8266 1835 (`https://wa.me/56982661835`), Instagram
`Marcando_ando`, a floating WhatsApp button, a direct Instagram link and an
optional contact form.

**Administration.** She must not depend on the designer for each change. The
admin must let her add and delete products, change prices, photos and
descriptions, create categories, highlight products, add designs to the
gallery and mark products as available or temporarily unavailable. The
developer must also teach her to use it.

**Technical and commercial scope requested.** Design and development, mobile
adaptation, domain setup, hosting, SSL certificate, forms and contact links,
speed optimization, basic SEO, training to manage the site, delivery of
access and ownership of the site, and information about maintenance and
renewal costs.

## Open questions

These need an answer from Javiera or a decision by the developer before the
related spec can be approved.

1. **Contact email.** She says she does not have one yet. Needed for the
   footer and the optional contact form. **Update 2026-11-22:** a mailbox on
   `@marcandoando.cl` now exists (Zoho Mail, #106). Showing an address on the
   site is a follow-up, once the owner confirms which one (spec 002,
   criterion 15).
2. **Domain name.** ~~Which one, and who registers it?~~ **Resolved
   2026-10-23:** Javiera registered `marcandoando.cl` at NIC Chile, in her
   name. ~~Still open: where its DNS is hosted and which email provider to
   use.~~ **Resolved 2026-11-22:** DNS is hosted on Vercel and email is Zoho
   Mail (see ADR-0001, action item 7, and #106).
3. **WhatsApp link.** The requirements give `wa.me/56982661835`; Instagram
   uses a `w.app/VMJF8o` short link. Confirm which is the canonical one.
4. **Price example.** "Botella metálica, 600 mil" is probably a typo
   (6.000?). Confirm real prices; all prices in CLP.
5. **Cart.** She wants it "only if it is not complex". ~~Decide whether it is in
   the first release.~~ **Decided by the owner 2026-10-23:** not in v1; catalog
   plus WhatsApp quotes only, cart revisited after launch (spec 000).
   **Revisited by the owner 2026-11-16 (issue #171):** a first version of the cart
   that ends in WhatsApp, with no online payment; a total when every item has a
   price, otherwise an estimate labelled as not the total; no image uploads; no cart
   on the company pages; quantity discounts handled in WhatsApp. See spec 006.
6. **"Ofertas" menu item.** The menu lists offers, but nothing else describes
   an offers section. **Working answer 2026-10-23 (owner):** a product flag
   with old and new price, shown in a filtered view (spec 000). Still needs
   Javiera to confirm what she means (discounted products, seasonal promotions).
7. **Admin users.** ~~One admin (Javiera), or several people?~~ **Decided by the
   owner 2026-10-23:** one admin role in v1.
8. **Photos.** Real product photos are needed at good quality. The ones we
   have are Instagram screenshots. Who supplies them and how?
9. **Photos of minors and school crests.** Many existing photos show children
   and school crests. Is it acceptable to publish them? Under what terms?
10. **Costs and ownership.** Hosting, domain renewal and maintenance costs
    (Vercel and Supabase paid plans are likely needed for a business site,
    to be verified), who pays, and how ownership of the accounts is handed
    over.
11. **Reference site.** What exactly does she like about uniformesgirasol.cl
    (look, catalog structure, school focus, ordering flow)? We have not been
    able to open it yet.
12. **Original text.** Section 4 has no heading in the original; the list that
    starts with "La web debe contar con:" appears to be that section
    (functional requirements). Confirm.

## Feedback from Javiera (2026-10-31)

Javiera tried the live site and sent this note to the owner. Her words, verbatim:

> "quiero eliminar las categorías, y que sean solo 2, productos y packs. Los packs son como productos no bundle. Arriba donde dice, Productos Como pedir Colegios y grupos quiero que diga, Productos Packs Como pedir Colegios y grupos"

**Summary (English).** Remove the categories; there are only two groups,
"Productos" and "Packs". A pack is like a product, not a bundle of products. The
header links, which today read "Productos · Cómo pedir · Colegios y grupos",
should read "Productos · Packs · Cómo pedir · Colegios y grupos".

This changes §3B and §7 of the original text (ten categories, "Crear categorías").
Owner decisions on 2026-10-31 that fill the gaps: a pack has the same fields as a
product and no link to other products; the two groups are a fixed type on the
product, not editable groups; themes stay; the header has no "Trabajos" link.
Specs 000, 001, 002 and 004 carry the change (issue #63).

## Feedback from Javiera: product details and a link to share (2026-10-31)

Javiera asked for a detail view per product. Her words, verbatim, in the order she sent them:

> "tengo como hacer click en la imagen y que se abra algo? disponibilidad de colores, tamaños, tallas, características tecnicas"
>
> "y desde ahi puedo enviar un link por ejemplo"
>
> "siempre me preguntan los colores y tengo q mandar una imagen"

**Summary (English).** She asks whether a visitor can click a product's image and
open something that shows the available colors, sizes (tamaños), clothing sizes
(tallas) and technical characteristics, and whether she can send a link to it. Customers
keep asking her which colors exist and she answers by sending an image; a link
would replace that. Owner decisions on 2026-10-31 that fill the gaps: the detail is
a page per product with its own link (option A of the design canvas
https://claude.ai/artifact/7re5R2fp8YvJ4Hxa4Yk99y); colors and sizes are lists, so
the site can show color swatches and size pills. Specs 000, 001 and 002 carry the
change (issue #87).

## Feedback from Javiera: the words "Cotizar" and "Pedir" (2026-10-31)

Javiera reviewed the live site. Her words, verbatim:

> "Cotizar no tiene sentido en la pagina principal, deberia decir "Ver" en vez de cotizar"
>
> "En vez de Cotizar por whatsapp deberia decir Pedir por WhatsApp" (about the product details)

**Summary (English).** On the home page, "Cotizar" makes no sense; it should say
"Ver" instead. On the product details page, "Cotizar por WhatsApp" should say
"Pedir por WhatsApp". She did not mention the hero or the floating button, so they
keep their words. Owner decision on 2026-10-31: each home-page card has one action,
"Ver", which opens the product page (the separate "Ver detalles" link goes away).
Spec 002 carries the change (issue #101).

## Feedback from Javiera: a catalog for companies (2026-11-04)

Javiera sent this to the owner, who relayed it. Her words, verbatim, in the order she
sent them:

> "Arriba, dónde sale producto"
>
> "Quiero otra sección que diga: catálogos empresas"
>
> "Estoy apuntando a b2c"
>
> "Y quiero hacerlo como mi papá b2b"

**Summary (English).** Up in the header, where "Productos" is, she wants another
section called "Catálogos empresas". Today the site is aimed at people (B2C: names,
school courses, gifts); she also wants to sell to companies (B2B), as her father
does. The owner explained the intent on 2026-11-04: the site tells two kinds of
customer apart, people and companies, and each has its own catalog. People keep
today's catalog of products and packs; companies get a different one, also with
products and packs; and the admin can upload products and packs for each.

Owner decisions on 2026-11-04 that fill the gaps: each product or pack belongs to
exactly one catalog, "Personas" or "Empresas"; the company catalog is its own page,
`/empresas`, reached from a header link "Catálogos empresas" placed after "Packs";
company prices are not shown (companies buy in volume, so they quote on WhatsApp);
company buttons use the same WhatsApp number with a message saying the customer
writes for a company. Still open: minimum orders, lead times and invoicing
("factura"), and whether her father's business has a catalog to look at for
structure. Specs 000, 001 and 002 carry the change (issue #107).

## Feedback from Javiera: collections on the home page (2026-11-05)

Javiera sent this to the owner, who relayed it. Her words, verbatim:

> "Necesito secciones en la pagina principal de marcando ando, la actual que dice "productos", es la seccion todos, tb deberia haber una seccion, "especial navidad""especial escolar""

**Summary (English).** She needs sections on the home page. The current one, "Productos", is the "Todos" (all) section. There should also be an "especial navidad" section and an "especial escolar" section. The owner added on 2026-11-05 that the specials hold packs as well as products.

Owner decisions on 2026-11-05: the sections are tabs (collections) above the Productos and Packs sections of the home page ("Todos", "Especial Navidad", "Especial escolar"); choosing one filters both sections; everything stays in "Todos". Still open with Javiera: the exact names and capitalization of the tabs, and whether an item may be in both specials (the spec proposes yes). Specs 000, 001 and 002 carry the change (issue #120).

## Feedback from Javiera: illustrated collection tabs (2026-11-06)

Javiera sent mockup images, not text, which the owner relayed. They are in
`assets/mockups/126/` (reference only, not site images): `tabs-today.jpg` (the tabs as
they are, marked in red), `tabs-mockup.jpg` (the three tabs she wants),
`tab-navidad.jpg` and `tab-todos.jpg` (two of them on their own).

**Summary (English).** Each tab becomes a larger rounded pill with an illustration on
the left and the label on the right: "Todos" with a t-shirt, a bottle and a mug (a
yellow star, a pink heart, yellow sparks); "Especial Navidad" with Santa, a Christmas
tree and a present; "Especial Escolar" with a backpack, books and a pencil. The owner
added on 2026-11-06 that all three pills have a white background, "Todos" included
(in her mockup it is dark). Spec 002 carries the change (issue #126). Decided by the owner on
2026-11-06: the chosen tab is marked with a soft yellow fill, a thicker outline and a
shadow; the label is "Especial Escolar" (her mockup); illustrations about 44 px tall
at 360 px and 56 px at 1280 px.

## Feedback from Javiera: a corporate look for companies (2026-11-12)

Javiera sent this to the owner, who relayed it. Her words, verbatim:

> "quiero que la web de empresas tenga otro look que la web de individuos, que tenga un look mas corporativo"

**Summary (English).** She wants the company site to look different from the site for
individuals, with a more corporate look. She also has a new company logo, "Marcando
Ando · Soluciones corporativas" (a navy wordmark and a gold "M" mark), saved as
`assets/logo-empresas.png`.

Owner decisions on 2026-11-12 (issue #141): the corporate look covers everything a
company sees on the site (`/empresas` and the page of every Empresas item, with their
header and footer); the look is option A of the design options, "Clásico" (white and
light gray, navy and gold, Montserrat headings); the company pages address the visitor
as "usted"; in the people's site, the "Catálogo empresa" link keeps its style and gains
a navy briefcase icon and outline (option 3). Spec 002 carries the change.

## Feedback from Javiera: inviting new Instagram followers (2026-11-15)

Javiera sent this to the owner, who relayed it. Her words, verbatim:

> Hice una campana de meta en instagram y eso me creo nuevos seguidores en instagram, necesito un sistema donde cada uno de esos nuevos seguidores reciba un mensage o un correo con invitandolos a la pagina web de marcando ando

**Summary (English).** She ran a Meta ad campaign on Instagram that brought new
followers to `@marcando_ando`. She wants a system that sends each new follower an
Instagram message or an email inviting them to the Marcando Ando website.

**What Meta allows (checked 2026-11-16, issue #162).** As asked, it cannot be built:
Meta's Instagram API gives only a follower count (no list of followers and no "new
follower" webhook), shares no email addresses, and lets a business message someone only
after that person acts first (a DM, a comment, an ad click). Mass-DM tools that log into
the account break Instagram's terms. What is allowed: an automatic reply with the link
when someone writes; a DM with the link when someone comments a keyword; a next campaign
that sends people to the site or to a DM; and the link in the bio, stories and a pinned
post. The details, links and costs are in issue #162.

**Open questions (for Javiera, through the owner):**

1. What kind of campaign was it: followers (profile visits), messages, traffic or leads?
2. Does she use Meta Business Suite (or the Instagram app's business tools) to answer DMs?
3. Do people write to her by DM after following, or comment on posts?
4. Which of the allowed options does she want, if any (the owner records the choice in
   issue #162)?

## Feedback from Javiera: a "Casual" collection, and "Escolar" (2026-11-19)

Javiera sent this to the owner, who relayed it. Her words, verbatim:

> "Necesito crear otra seccion que se llame casual, tal como especial navidad y especial escolar, pero que diga casual, es para ropa casual para usar en el dia a dia, adicionalmente camba el especial escolar solo por escolar"

**Summary (English).** She needs another section called "Casual", like "Especial
Navidad" and "Especial Escolar", for casual clothes to wear every day. She also wants
"Especial Escolar" renamed to just "Escolar".

Owner decisions on 2026-11-19 (issue #174): "Casual" is a collection tab like the other
two, placed right after "Todos" (it is year-round): Todos, Casual, Especial Navidad,
Escolar; "Escolar" replaces "Especial Escolar" everywhere the name is shown, and its
address does not change; the Casual illustration is drawn as an SVG, option A of the
mockups (a t-shirt, jeans and a cap). Specs 001 and 002 carry the change.

## Original text (Spanish, verbatim)

REQUERIMIENTOS PARA EL DESARROLLO DE LA WEB

Marcando_ando – "Marcamos tus ideas"

1. Objetivo de la página web

Crear una página web para Marcando_ando que permita exhibir nuestro catálogo de productos personalizados, mostrar los diseños realizados y facilitar la cotización y compra de productos.

La web debe transmitir creatividad, cercanía, alegría y personalización.

Queremos que los clientes puedan:

- Catalogo de productos con fotografías y diseños reales e inspirarse con trabajos realizados.
- Solicitar productos personalizados (Carrito)
- Contactarnos directamente por WhatsApp o Instagram.

La página debe ser visualmente atractiva, moderna, intuitiva y fácil de administrar.

2. Identidad visual

La web debe respetar la identidad de Marcando_ando.

- Utilizar nuestro logo oficial.
- Incorporar los colores de nuestra marca: rosado, turquesa, amarillo, morado y azul marino.
- Preferir fondos blancos o claros para destacar los productos.
- Mantener una estética alegre, moderna y ordenada.
- Utilizar fotografías reales de nuestros productos.
- Evitar que la página se vea sobrecargada.

La identidad visual debe ser consistente en todas las secciones.

3. Estructura de la página web

A. Página de inicio

Debe incluir:

- Logo de Marcando_ando.
- Menú de navegación (productos, cotización, ofertas, trabajos realizados contacto)
- Imagen principal atractiva con productos personalizados (cualquiera hora, buscaré un collage)
- Botón destacado abajo a la izquierda de "Cotizar por WhatsApp".
- Acceso a Instagram al final junto con un correo que no tengo aún + WhatsApp de nuevo

B. Catálogo de productos

1. Botellas personalizadas.
2. Poleras personalizadas.
3. Polerones personalizados.
4. Estuches personalizados.
5. Calcetines personalizados.
6. Productos escolares.
7. Regalos personalizados.
8. Productos para cursos y generaciones.
9. Productos para fechas especiales.
10. Etiquetas para ropa

El catálogo debe permitir agregar nuevas categorías y productos sin necesidad de rediseñar la página.

Cada producto debe contar con:

- Nombre del producto.
- Fotografías reales.
- Descripción.
- Precio referencial o precio desde.
- Opciones de personalización (onda un montaje de "tu logo o tu diseño aquí)
- Información sobre tamaños, colores y materiales, cuando corresponda. (Botella metálica, 600 mil por ejemplo)

Los precios deben ser editables desde el administrador de la web.

C. Ficha individual de producto

Al seleccionar un producto, el cliente debe poder acceder a una página con mayor información.

Debe incluir:

- Fotografías del producto.
- Diferentes diseños disponibles.
- Descripción detallada.
- Precio.
- Opciones de personalización (indicar el tamaño del estampado sirve)
- Información sobre cantidades mínimas, si corresponde.
- Botón de cotización.

La ficha debe permitir mostrar diferentes variantes de un mismo producto.

Por ejemplo, una botella puede tener diferentes diseños, nombres, colores y temáticas.

D. Galería de diseños y trabajos realizados

Esta sección es especialmente importante.

Queremos mostrar los diseños que hemos creado y los productos que hemos realizado para nuestros clientes.

La galería debe permitir:

- Mostrar fotografías de productos terminados.
- Mostrar diseños gráficos individuales.
- Agrupar los trabajos por temática.
- Mostrar diseños para colegios y cursos.
- Mostrar regalos personalizados.
- Mostrar productos para equipos deportivos.
- Mostrar productos para Navidad y otras fechas especiales.
- Incorporar nuevos diseños constantemente.

Idealmente, cada diseño debe poder relacionarse con uno o más productos del catálogo.

Por ejemplo, un diseño de una generación escolar podría utilizarse en una botella, un estuche, una polera o un polerón.

E. Sección de productos para colegios y cursos

Crear una sección especial para colegios, cursos y generaciones.

Debe permitir mostrar:

- Regalos para profesores.
- Regalos para compañeros.
- Productos para generaciones escolares.
- Botellas personalizadas con nombres.
- Estuches personalizados.
- Poleras y polerones de curso.
- Diseños para actividades escolares.
- Productos para licenciaturas y despedidas.

La idea es que los apoderados o representantes de los cursos puedan encontrar fácilmente ideas para regalos grupales.

La web debe contar con:

- Diseño responsive, adaptable a celulares, tablets y computadores.
- Navegación sencilla.
- Catálogo organizado por categorías.
- Buscador de productos.
- Filtros por tipo de producto y temática.
- Botones de contacto directo por WhatsApp.
- Integración con Instagram.
- Panel de administración para agregar productos.
- Posibilidad de modificar precios, fotografías y descripciones.
- Posibilidad de agregar nuevas categorías.
- Galería actualizable.
- Optimización de imágenes para una carga rápida.
- Configuración básica de SEO.
- Dominio propio.
- Certificado de seguridad SSL.

5. Cotizaciones y pedidos

En una primera etapa, queremos que la web funcione principalmente como catálogo y canal de cotización y solo si no es complejo, carrito

El cliente debe poder seleccionar un producto y ser dirigido a WhatsApp para realizar su consulta.

Idealmente, el mensaje de WhatsApp debe incluir automáticamente:

- Nombre del producto.
- Variante o diseño seleccionado.
- Cantidad.
- Personalización solicitada.

Ejemplo:

"Hola, quisiera cotizar 20 botellas personalizadas para mi curso. Me interesa el diseño que aparece en la web".

De esta manera, podremos gestionar los pedidos de forma personalizada.

6. Información de contacto

Incluir:

- WhatsApp: +56 9 8266 1835
- Instagram: Marcando_ando
- Botón flotante de WhatsApp.
- Enlace directo a Instagram.
- Formulario de contacto opcional.

Enlace directo a WhatsApp:

https://wa.me/56982661835

7. Administración de la página

Necesitamos que la web sea fácil de administrar y que no dependamos del diseñador para cada modificación.

El administrador debe permitir:

- Agregar productos.
- Eliminar productos.
- Modificar precios.
- Cambiar fotografías.
- Actualizar descripciones.
- Crear categorías.
- Destacar productos.
- Agregar nuevos diseños a la galería.
- Marcar productos como disponibles o temporalmente no disponibles.

También necesitamos que el diseñador nos explique cómo utilizar el administrador.

8. Consideraciones técnicas

Solicitamos que la propuesta incluya:

- Diseño y desarrollo de la página.
- Adaptación para dispositivos móviles.
- Configuración del dominio.
- Hosting.
- Certificado SSL.
- Configuración de formularios y enlaces de contacto.
- Optimización de velocidad.
- Configuración básica de SEO.
- Capacitación para administrar la web.
- Entrega de accesos y propiedad de la página.
- Información sobre costos de mantención y renovación.
