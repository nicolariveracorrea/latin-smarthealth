# Latin SmartHealth · sitio publicado (concepto visual interactivo)

Sitio publicado con GitHub Pages: <https://nicolariveracorrea.github.io/latin-smarthealth/>

Es un **concepto visual para la fase de creación de empresas del Hackathon Latin
SmartHealth 2026**, separado del Observatorio de Salud Territorial (PWA v29). No
es una oferta comercial, no representa un servicio en producción y no tiene
backend ni login.

## Datos: qué es real y qué no

- **Solo Perú** tiene datos reales cargados (piloto Perú v29): 25 departamentos,
  3 600 celdas (2014–2025), 7 indicadores, 4 componentes, índice integrador
  52,5 / 100 (dic. 2021, Medio), 8 de 25 territorios en alerta alta (≥60),
  AUC de persistencia 0,915 (600 casos de prueba), sensibilidad 0,954,
  PPV 0,931, Brier 0,077 y brecha territorial 58,2 pts (Loreto 80,7 vs
  Moquegua 22,5). Sin imputación.
- **Colombia**: en integración, sin datos cargados aún.
- **México, Chile, Argentina, Brasil, Ecuador, Bolivia y resto de LatAm**: hoja de
  ruta / expansión planificada, sin datos cargados ni cifras.
- **Modelo de negocio**: propuesto (B2G/B2B); sin clientes, ingresos, convenios,
  alianzas ni financiamiento confirmados. Sin oficinas, empleados ni tamaño de
  mercado inventados.
- Los escenarios son cálculo mecánico del índice descriptivo; no son una
  predicción clínica validada ni una recomendación causal.

## Interacciones

- **Navegación**: `Plataforma`, `Cobertura`, `Impacto`, `Evidencia` y `Contacto`
  hacen scroll suave a secciones reales (`#plataforma`, `#cobertura`,
  `#impacto`, `#evidencia`, `#contacto`) y marcan el enlace activo.
- **CTAs**: `Conocer la plataforma` y `Explorar la plataforma` van a
  `#plataforma`; `Ver evidencia del piloto` abre el modal de evidencia real;
  `Solicitar demo` abre el formulario de demostración; `Descargar one-pager`
  descarga `boceto_startup_latam_empresarial.png`.
- **Cobertura clicable**: chips del hero, leyenda de cobertura y mapa LatAm
  (Perú, Colombia y países de hoja de ruta) abren un detalle honesto por país en
  modal; el estado seleccionado se resalta en el chip/leyenda y en el mapa.
- **ES / EN**: selector de idioma en la nav (y en la portada) que traduce la
  interfaz y las vistas sin recargar; persiste en `?lang=en` (se elimina al
  volver a ES) y en `localStorage`/`sessionStorage`. Las cifras no cambian.
- **Modales accesibles**: un único diálogo reutilizable con `role="dialog"`,
  `aria-modal="true"`, foco atrapado, cierre con X / botón / Escape / clic en
  backdrop, retorno de foco y bloqueo de scroll del body. El contenido largo
  hace scroll interno.
- **Footer**: `Contacto` abre el formulario demo; `Aviso de concepto` abre el
  aviso de límites; `Descargar one-pager` descarga el PNG.

## Límites importantes

- El formulario de contacto es una **demostración local**: no envía datos a
  ningún servidor, no guarda la información y no existe un correo o canal de
  contacto configurado. Al validarlo muestra una confirmación honesta y permite
  **copiar el resumen** al portapapeles y **descargar el one-pager**.
- No hay backend, login falso, envío real, analítica ni datos de usuarios.
- La descarga del one-pager funciona por HTTP/HTTPS (GitHub Pages). Abriendo el
  HTML con `file://`, algunos navegadores abren el PNG en lugar de descargarlo.
- El arte mantiene el diseño corporativo de 1440/1600/1920 px (con
  `viewport width=1600`, que escala la vista en móvil). No se hizo un rediseño
  móvil nativo para no romper el diseño existente; los modales sí tienen reglas
  de una columna para anchos estrechos.
- Vistas: `?vista=main` (defecto), `?vista=header`, `?vista=startup`,
  `?vista=cover`; idioma `?lang=en`.

## Archivos del repo

- `index.html` — sitio standalone (CSS y JS embebidos; sin recursos externos).
- `boceto_startup_latam_empresarial.png` — one-pager descargable (3200×2000).
- `boceto_latin_smarthealth_empresarial.png`, `boceto_header_empresarial.png`,
  `boceto_portada_empresarial.png` — mockups estáticos de referencia.
- `README.md` — este documento.
- `.nojekyll` — publicación directa en GitHub Pages.

Fuente mantenida en el proyecto:
`18_Latin_SmartHealth/empresarial/boceto_empresarial.html` (idéntica a
`pages/index.html`). Capturas de la interacción en
`18_Latin_SmartHealth/capturas_interaccion/`.
