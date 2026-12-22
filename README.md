# Latin SmartHealth · copia local para GitHub Pages

Copia de trabajo de `pages/` (repositorio `latin-smarthealth`, rama `main`).
**Esta revisión está solo en local: no se ha hecho commit ni push y no se ha
publicado.** El documento de instrucciones no forma parte del sitio. Cuando se
apruebe publicar, GitHub Pages sirve este directorio bajo
`https://nicolariveracorrea.github.io/latin-smarthealth/` (`.nojekyll` incluido).

Es un **concepto visual estático** de inteligencia sanitaria territorial para
Latinoamérica, separado del Observatorio de Salud Territorial (PWA v29). No es
una oferta comercial, no representa un servicio en producción y no tiene
backend, login, analítica, rastreo ni recursos externos (CSS, JS, iconos y SVG
van embebidos). Incluye comparador de territorios, **Más información**
(`#informacion`) y **Planes y pagos** (`#pagos`) como propuesta no vinculante.

## Abrir la copia local

La forma más fiel a GitHub Pages es servir `pages/` por HTTP:

```bash
cd /home/nicolas/Documents/Doctorado_Salud_Publica/18_Latin_SmartHealth/pages
python3 -m http.server 8781
# abrir http://127.0.0.1:8781/
```

También se puede abrir `pages/index.html` con el navegador (`file://`): la
página funciona, pero algunos navegadores abren el PNG de descarga en lugar de
descargarlo; por HTTP/HTTPS la descarga funciona. En GitHub Pages todo queda
bajo `/latin-smarthealth/` y las rutas relativas funcionan igual.

## Recorrido útil para una secretaría de salud (< 1 minuto)

1. **Inicio**: la portada muestra el comparador antes de los módulos. La acción
   principal “Probar el piloto de Perú” y “Comparar territorios” llevan a
   `#comparar`; “Probar piloto” en la cabecera hace lo mismo. No hay registro.
2. **Comparar**: elige Territorio A y Territorio B (25 departamentos; inicial
   Loreto y Moquegua) con los selectores nativos. Lee “Diferencia de 58,2 puntos
   del índice”, el territorio con el índice más alto, los valores/niveles junto a
   cada barra (escala fija 0–100) y el siguiente paso. Puedes intercambiar,
   restablecer o copiar el resumen (si el portapapeles falla, aparece un cuadro
   de texto seleccionable). Si eliges el mismo territorio dos veces se muestra
   “Elige un territorio diferente” y se oculta la brecha.
3. **Evidencia**: “Ver evidencia del piloto” (junto al resultado o en el hero)
   abre la ficha accesible con cifras, fuentes, límites y escenarios mecánicos.
   Al cerrar con Escape o con los botones se conserva la selección y el foco
   vuelve al botón que abrió el diálogo.
4. **Módulos**: en `#plataforma`, las 5 tarjetas abren una ficha con “Datos que
   usa”, “Qué permite hoy” y “Límite”. “Sala de decisión” abre el comparador
   conservando la selección y la brecha; “Evidencia y gobernanza” abre la
   evidencia. “Evidencia del piloto” (en resultados) es la ficha del piloto.
5. **Cobertura**: en el mapa LatAm y en los botones de país, Perú abre su ficha
   real; Colombia muestra “En integración” sin cifras; México, Chile, Argentina,
   Brasil, Ecuador, Bolivia y el resto aparecen como “Expansión prevista”, sin
   datos cargados. Solo los marcadores de Perú y Colombia son enfocables por
   teclado; los adornos del mapa son decorativos y no capturan clics.
6. **Más información**: desde la nav (“Información”) o el footer (“Más
   información”) se llega a `#informacion`: “Cómo funciona” en 4 pasos
   (integración de datos → índice de riesgo → evidencia/analítica → decisiones),
   qué datos usa y cobertura (Perú, Colombia, resto), metodología y límites
   honestos, y 7 preguntas frecuentes en `<details>/<summary>` operables con
   clic, Enter y Espacio (sin registro).
7. **Planes y pagos**: desde la nav (“Pagos”) o el footer (“Pagos”) se llega a
   `#pagos`. Muestra 3 planes propuestos no vinculantes (“Piloto territorial”,
   “Institución” y “Red regional / multipaís”) con para quién son, qué incluyen
   (propuesta), CTA “Solicitar enlace de pago” y precio “A cotizar · propuesta
   económica por definir” (sin montos inventados). Al pulsar el CTA se abre un
   modal honesto: la pasarela está pendiente de aprobación, no se ha procesado
   ningún pago y no se piden datos de tarjeta; permite copiar la propuesta de
   piloto o “Solicitar cotización” (lleva a Contacto). No hay inputs de tarjeta,
   formularios ni cobros simulados.
8. **Contacto**: no hay correo institucional aprobado. La sección “Contacto”
   muestra la propuesta de piloto como texto seleccionable y el botón “Copiar
   propuesta de piloto”; la confirmación es solo “Texto copiado. Aún no se ha
   enviado” (EN: “Text copied. Nothing has been sent yet.”). No hay formulario,
   campos personales, envío ni peticiones de red; si el portapapeles falla, se
   indica cómo copiar manualmente.
9. **Equipo y piloto**: solo muestra las funciones (ingeniería de datos y
   validación académica). No hay nombres, fotos, afiliaciones ni canales hasta
   que el equipo los apruebe.
10. **Idioma**: el selector ES/EN conserva territorio, vista, sección, foco y
    scroll; actualiza `<html lang>`, títulos, etiquetas, niveles, errores y
    textos accesibles. Números: ES 52,5 / 58,2 / 0,915; EN 52.5 / 58.2 / 0.915.
11. **Ficha imprimible para inversores**: abre “Ficha para inversores” o
    `?vista=startup` y pulsa “Imprimir / Guardar como PDF” (llama a
    `window.print()`). Se imprime una ficha HTML A4 de una página en el idioma
    seleccionado, con fuentes, fecha y límites; el texto es seleccionable. Los
    PDF de referencia están en `../capturas_revision/ficha_A4_es.pdf` y
    `ficha_A4_en.pdf`.

## Datos, versión y límites

| Dato | Valor |
|---|---|
| Piloto / versión | Perú v29; fuentes oficiales declaradas: MINSA, SINADEF, INEI (ENAHO/ENAPRES), OEFA, SENAMHI |
| Cobertura real | Solo Perú: 25 departamentos, 3 600 celdas territorio-mes (25 dept × 144 meses), 7 indicadores, 4 componentes, sin imputación |
| Base / corte / evaluación | Base 2014–2025 · corte del índice diciembre de 2021 · evaluación temporal 2021–2022 |
| Índice integrador nacional | 52,5 / 100 (Medio, dic. 2021) publicado; la media simple de los 25 valores redondeados es 52,448 y no se usa para corregir el 52,5 |
| Niveles exactos | Bajo <45 · Medio ≥45 y <60 (leyenda “45–59,9”) · Alto ≥60 |
| Alerta alta | 8 de 25 territorios ≥60 (dic. 2021) |
| Brecha territorial | 58,2 puntos: Loreto 80,7 (Alto) vs Moquegua 22,5 (Bajo) |
| Validación de persistencia | AUC-ROC 0,915; sensibilidad 0,954; PPV 0,931; Brier 0,077; 600 casos de prueba; 25 departamentos; 2021–2022 |
| Escenarios mecánicos (línea base 52,5) | PM2.5 −20 % → 50,2 (alertas 8→5); pobreza −20 % → 49,9 (8→6); mortalidad −20 % → 49,0 (8→4); combinado 20/10/10 → 47,2 (8→3) |
| Colombia | En integración: sin datos cargados aún, sin cifras ni mapa |
| México, Chile, Argentina, Brasil, Ecuador, Bolivia y resto | Expansión prevista: sin datos cargados ni cifras |

Notas de honestidad (también visibles en `#informacion` y su FAQ):

- Las celdas de 3 600 son **combinaciones territorio-mes**, no 3 600
  observaciones por indicador.
- El AUC 0,915 es la **referencia de persistencia** en 600 casos de prueba; no
  es «91,5 % de precisión de la IA» ni una predicción clínica. Los modelos
  ambientales evaluados no superaron esa referencia.
- El índice es un **cálculo descriptivo del proyecto**, no una métrica oficial ni
  validación independiente, y no se atribuye a una entidad oficial. El 52,5
  nacional coincide con el promedio simple de los componentes nacionales
  publicados (68, 50, 46 y 46), pero la fórmula, los pesos y la precisión deben
  confirmarse con el equipo (pendiente).
- Los escenarios son cálculos mecánicos sin efectos causales; no asignan
  presupuestos ni tratamientos.
- No hay clientes, ingresos, convenios, alianzas ni financiamiento confirmados;
  el modelo B2G/B2B y los planes son hipótesis/propuestas no vinculantes. Sin
  logos institucionales.
- Los 25 valores viven en una **única colección local** embebida en el JS
  (`window.LSH.territories`); los selectores, las barras, los títulos/aria del
  mapa de Perú y la brecha se generan desde ahí. El HTML no repite los valores
  del mapa.

## Más información (`#informacion`)

Sección propia con `<h2 id="informacion-title" tabindex="-1">Más información</h2>`
(en inglés “Learn more”) y enlace en la nav (“Información” / EN “About”) y en el
footer (“Más información”). Incluye:

- **Cómo funciona** en 4 pasos ordenados: Integración de datos → Índice de
  riesgo → Evidencia y analítica → Decisiones.
- **Datos que usa y cobertura**: Perú piloto real v29 (25 departamentos, 3 600
  celdas territorio-mes, 7 indicadores, 4 componentes, base 2014–2025, corte
  diciembre de 2021, evaluación 2021–2022, sin imputación); Colombia “En
  integración”; México, Chile, Argentina, Brasil, Ecuador, Bolivia y resto
  “Expansión prevista”. Sin cifras inventadas.
- **Metodología y límites**: índice descriptivo 0–100 con 4 componentes, cálculo
  mecánico sin causalidad, AUC 0,915 de persistencia en 600 casos (no precisión
  de IA), modelos ambientales no superaron, sin atribuir el cálculo a entidad
  oficial.
- **FAQ** con 7 `<details><summary>` (“¿Qué es Latin SmartHealth?”, “¿Qué datos
  usa?”, “¿Es una entidad oficial?”, “¿Puedo comparar países?”, “¿Qué significa
  el índice?”, “¿Qué mide el AUC?”, “¿Cómo se contrata o paga?”), operable con
  teclado y ratón.

## Planes y pagos (`#pagos`)

Planes **propuestos, no vinculantes**, con precios a cotizar (no hay tarifas,
montos, clientes ni ingresos inventados):

| Plan | Para quién (propuesta) | Qué incluye (propuesta) | Precio | CTA |
|---|---|---|---|---|
| **Piloto territorial** | Secretarías o equipos de salud pública que quieren evaluar el enfoque en un territorio antes de ampliar su uso | Comparador de los 25 territorios del piloto Perú v29; ficha de evidencia, metodología y límites; lectura acompañada de resultados para revisar fuentes y fecha | A cotizar · propuesta económica por definir | Solicitar enlace de pago |
| **Institución** | Instituciones sanitarias, aseguradoras o equipos de gobierno que revisan indicadores territoriales de forma recurrente | Licenciamiento institucional propuesto del observatorio y sus módulos; analítica territorial, evidencia y gobernanza de datos como hipótesis; acompañamiento metodológico sujeto a definición | A cotizar · propuesta económica por definir | Solicitar enlace de pago |
| **Red regional / multipaís** | Organismos regionales, multilaterales o redes que prevén comparar países cuando existan datos homologados | Arquitectura multi‑país prevista y estándar de integración; preparación para comparar solo con datos verificados por país; gobernanza regional y reporte como propuesta (hoy solo Perú tiene datos reales v29) | A cotizar · propuesta económica por definir | Solicitar enlace de pago |

Estado de pagos (honesto):

- **No hay pasarela conectada ni cobros en este sitio.** El botón “Solicitar
  enlace de pago” abre un modal que indica que la pasarela está pendiente de
  aprobación, que **no se ha procesado ningún pago** y que no se solicitarán
  datos de tarjeta. No hay inputs de tarjeta, formularios, logos de medios de
  pago, datos bancarios ni cobros simulados.
- **Métodos previstos** solo como texto: “tarjeta o transferencia · integración
  pendiente / a definir”.
- El modal reutiliza el flujo de Contacto: “Copiar propuesta de piloto” copia el
  mismo texto y muestra “Texto copiado. Aún no se ha enviado” (EN “Text copied.
  Nothing has been sent yet.”), con selección manual si el portapapeles falla;
  “Solicitar cotización” cierra el modal y lleva a `#contacto`.
- **Configuración de enlaces reales** (para cuando exista una pasarela/enlaces
  aprobados): vacía por defecto y expuesta en:

  ```js
  window.LSH.paymentLinks = { piloto: "", institucion: "", regional: "" };
  // o por plan: window.LSH.paymentLinks.piloto = "https://...";
  ```

  El clic lee la configuración en ese momento. Si el valor es una URL `http(s)`
  válida, abre ese enlace en una pestaña nueva (`noopener,noreferrer`) sin abrir
  el modal; si está vacío o no es `http(s)`, abre el modal honesto. Configurar
  un enlace no procesa pagos por sí mismo: el cobro real requiere pasarela,
  credenciales y aprobación legal/comercial (pendiente). En producción los
  enlaces deben quedar vacíos hasta esa aprobación; las pruebas usan una URL
  simulada (`https://example.org/...`) sin cambiar producción.

## Canal disponible y datos personales

- **No existe un correo o canal institucional aprobado** en el proyecto:
  `window.LSH.contactEmail === ''`. Por eso Contacto solo copia la propuesta
  (“Queremos explorar una prueba de Latin SmartHealth con datos territoriales
  agregados. Nos interesa acordar el indicador, la cobertura y la forma de
  evaluar la utilidad del piloto.”) y no hay `mailto:`, formulario ni envío.
- Si en el futuro se aprueba un correo, la función
  `window.LSH.buildMailto(email, subject, body)` ya construye un borrador
  `mailto:` codificado para añadir “Preparar correo” y copia de la dirección.
- **No se recogen datos personales.** La única persistencia es la preferencia de
  idioma (`lsh_lang` en `localStorage`/`sessionStorage`) y el parámetro `?lang=`
  en la URL. La página no ejecuta peticiones de red al interactuar (verificado).
- **Equipo**: nombres, fotos, afiliaciones y canales no están aprobados; la
  sección “Equipo y piloto” muestra solo funciones. Pendiente de aprobación.
- **Pagos**: no se piden ni almacenan datos de tarjeta, cuentas bancarias ni
  datos personales; hoy no existe pasarela (pendiente de aprobación).

## Rutas y vistas

| Ruta | Resultado |
|---|---|
| `/` o `?vista=main` | Vista principal: hero, comparador, cobertura, módulos, resultados, modelo, Más información, equipo, Planes y pagos y contacto |
| `?vista=header` | Solo cabecera + hero + mapa de cobertura (con navegación a `#seccion` de la vista principal) |
| `?vista=startup` | Ficha para inversores/instituciones + botón “Imprimir / Guardar como PDF” (A4, 1 página) |
| `?vista=cover` | Portada oscura para diapositiva, con CTA “Probar el piloto de Perú” |
| `?lang=en` | Interfaz en inglés (sin `lang` o `lang=es`: español) |

Enlaces directos de ejemplo: `?vista=main&lang=en#comparar`,
`?lang=es#plataforma`, `?lang=es#informacion`, `?lang=es#pagos` y
`?lang=en#pagos`.

- Anclas: `#plataforma`, `#comparar`, `#cobertura`, `#modelo` (se conserva el
  alias histórico `#impacto`), `#evidencia`, `#informacion`, `#pagos`,
  `#equipo`, `#contacto`.
- La nav tiene **7 enlaces** (Plataforma, Cobertura, Modelo, Evidencia,
  Información, Pagos, Contacto) + CTA “Probar piloto” = 8 ítems. Hasta 1099 px
  (incluye 1024) se usa menú desplegable accesible con `aria-expanded`, Escape y
  retorno de foco; desde 1100 px caben los 7 enlaces + CTA sin solaparse. El
  footer incluye “Más información” y “Pagos”.
- Al llegar a `#comparar` se marca “Plataforma” como activa y el foco va al
  encabezado; al llegar a `#informacion`/`#pagos` se activa su enlace y el foco
  va al encabezado de la sección. Al volver con el navegador tras navegación
  explícita se recupera sección y foco. El scrollspy no escribe historial; solo
  la navegación explícita usa `history.pushState`.
- Orden en móvil: título → acción → comparación → cobertura → módulos →
  evidencia → modelo → Más información → Equipo y piloto → Planes y pagos →
  Contacto → footer. El cambio ES/EN conserva vista, sección, hash, foco y
  números locales.
- El one-pager descargable (`boceto_startup_latam_empresarial.png`) es el mismo
  archivo en ambos idiomas y se etiqueta como “PNG, español” / “PNG, Spanish”
  (es una exportación estática en español de la iteración anterior a esta
  revisión; la ficha HTML `?vista=startup` es la versión vigente e imprimible).

## Archivos

- `index.html` — sitio standalone (CSS/JS/iconos/SVG embebidos; 443 181 bytes;
  md5 `be5780b8bb6382bc51c19a7efb622e49`, idéntico a
  `../empresarial/boceto_empresarial.html`).
- `boceto_startup_latam_empresarial.png` — one-pager estático descargable (PNG,
  español; 3200×2000).
- `boceto_latin_smarthealth_empresarial.png`, `boceto_header_empresarial.png`,
  `boceto_portada_empresarial.png` — mockups estáticos de referencia de la
  iteración anterior.
- `.nojekyll` — publicación directa en GitHub Pages.
- `../pruebas/` — suite T01–T13, resultados (`resultados_T.json`,
  `resultados_T.log`) y `generar_capturas.js`.
- `../capturas_revision/` — capturas de escritorio/tablet/móvil (emuladas) de
  la vista principal, `startup`, `cover`, Más información, Planes y pagos,
  modales de evidencia/módulo/pago y PDFs A4 ES/EN de la ficha imprimible.
- `../capturas_interaccion/` — capturas históricas de la iteración anterior.

## Pruebas

La suite local T01–T13 (Playwright/Chromium por HTTP) se ejecutó contra esta
copia servida en `http://127.0.0.1:8781/`: **483 de 483 comprobaciones
aprobadas** (T01 11, T02 7, T03 7, T04 9, T05 11, T06 23, T07 14, T08 79, T09 16,
T10 68, T11 26, T12 46, T13 166). Detalle, comandos y alcance en
`../pruebas/README.md`; resumen de capturas en
`../capturas_revision/README.md`.

Verificado además: matriz 360, 390, 768, 820, 1024, 1200, 1366, 1440, 1600 y
1920 px × 4 vistas × ES/EN sin scroll horizontal ni errores; sin texto recortado
en contenedores con `overflow:hidden` en 4 vistas × 2 idiomas × 9 anchos
(incluido 1600); PDF A4 de 1 página con texto seleccionable en ES y EN;
`node --check` del JS embebido OK; 0 peticiones de red al copiar o abrir el
modal de pago.

Límites de la verificación: las pruebas “móvil” son emulación de Chromium (no
teléfono físico), el zoom 200 % se probó como viewport CSS equivalente
(720×450), no se automatiza el diálogo de impresión del sistema, no se probó con
lector de pantalla real y **no hay pago real**: la pasarela no está conectada.

## Pendientes antes de publicar

1. Aprobar el commit/push a `main` de `pages/` (no realizado) y decidir si se
   regenera el PNG descargable con los textos actuales.
2. Aprobar pasarela de pagos, credenciales, cuentas y condiciones comerciales;
   mientras tanto `window.LSH.paymentLinks` permanece vacío y solo se muestra el
   modal de “pago no disponible todavía”. No hay precios publicados: cada plan
   se cotiza con el equipo.
3. Confirmar con el equipo: fórmula, pesos y precisión del índice; relación
   entre el 52,5 publicado y la media simple 52,448; denominador de los 600 casos
   de prueba; fuente/documentación de los componentes.
4. Aprobar un correo/canal de contacto (o mantener solo la copia de propuesta) y
   los nombres, afiliaciones y canales del equipo.
5. Revisión nativa del texto en inglés, prueba en dispositivo físico y con lector
   de pantalla; revisión legal de los textos de planes/pagos antes de publicar.
