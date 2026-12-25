<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-movil.svg">
  <img src="assets/banner.svg" width="100%" alt="Camila Rodríguez. Software Developer, Backend y Full Stack. Python, TypeScript, C# y SQL. Fundadora de Aemi Code.">
</picture>

<p align="right"><sub><b>Español</b> · <a href="README.en.md">English</a></sub></p>

<p align="center">
  <a href="https://aemicodex.com.ar/portfolio"><img src="assets/enlaces/portfolio.svg" height="44" alt="Portfolio IT"></a>
  <a href="mailto:camilardzdev@gmail.com?subject=Oportunidad%20laboral"><img src="assets/enlaces/email.svg" height="44" alt="Email"></a>
  <a href="https://aemicodex.com.ar"><img src="assets/enlaces/aemi-code.svg" height="44" alt="Aemi Code"></a>
  <a href="https://www.instagram.com/aemicodex"><img src="assets/enlaces/instagram.svg" height="44" alt="Instagram"></a>
</p>

## Sobre mí

Soy Camila Rodríguez, técnica en Programación, desarrolladora de software y estudiante de la Licenciatura en Ciberdefensa.

Trabajo sobre todo en backend y full stack: APIs REST, sistemas de gestión y aplicaciones web, con validación de datos, control de acceso y pruebas automatizadas.

**Busco trabajo como Backend Developer o Full Stack Developer Junior.** También soy la creadora de [Aemi Code](https://aemicodex.com.ar), donde desarrollo soluciones digitales a medida.

## Tecnologías

**Backend y lenguajes**

<img src="assets/stack/python.svg" height="40" alt="Python">
<img src="assets/stack/typescript.svg" height="40" alt="TypeScript">
<img src="assets/stack/nodejs.svg" height="40" alt="Node.js">
<img src="assets/stack/csharp.svg" height="40" alt="C#">
<img src="assets/stack/dotnet.svg" height="40" alt=".NET">
<img src="assets/stack/javascript.svg" height="40" alt="JavaScript">
<img src="assets/stack/fastify.svg" height="40" alt="Fastify">
<img src="assets/stack/flask.svg" height="40" alt="Flask">
<img src="assets/stack/sqlalchemy.svg" height="40" alt="SQLAlchemy">
<img src="assets/stack/openapi.svg" height="40" alt="OpenAPI">

**Bases de datos**

<img src="assets/stack/postgresql.svg" height="40" alt="PostgreSQL">
<img src="assets/stack/mysql.svg" height="40" alt="MySQL">

**Testing y calidad de software**

<img src="assets/stack/pytest.svg" height="40" alt="pytest">
<img src="assets/stack/vitest.svg" height="40" alt="Vitest">
<img src="assets/stack/playwright.svg" height="40" alt="Playwright">
<img src="assets/stack/xunit.svg" height="40" alt="xUnit">
<img src="assets/stack/eslint.svg" height="40" alt="ESLint">

**Frontend**

<img src="assets/stack/astro.svg" height="40" alt="Astro">
<img src="assets/stack/tailwind-css.svg" height="40" alt="Tailwind CSS">
<img src="assets/stack/html5.svg" height="40" alt="HTML5">
<img src="assets/stack/css3.svg" height="40" alt="CSS3">

**DevOps y herramientas**

<img src="assets/stack/docker.svg" height="40" alt="Docker">
<img src="assets/stack/github-actions.svg" height="40" alt="GitHub Actions">
<img src="assets/stack/git.svg" height="40" alt="Git">

## Proyectos

### 01 · Booking Platform API

**Backend Engineering**

<a href="https://github.com/camilardzdev-prog/booking-platform-api"><img src="assets/proyectos/booking-platform-api.webp" width="380" align="right" alt="Documentación OpenAPI de Booking Platform API: endpoints de disponibilidad y reservas"></a>

API REST multi-tenant de turnos: cada organización administra sus profesionales, servicios, horarios y reservas.

- **Sin reservas dobles:** PostgreSQL rechaza los turnos superpuestos con una restricción de exclusión.
- **Reintentos seguros:** repetir un pedido con la misma `Idempotency-Key` devuelve la reserva original.
- **Permisos por rol** (RBAC) y datos separados por organización.

`TypeScript` `Fastify` `PostgreSQL` `Zod` `Vitest` `Docker`

[Código](https://github.com/camilardzdev-prog/booking-platform-api) · [Arquitectura](https://github.com/camilardzdev-prog/booking-platform-api/blob/main/docs/architecture.md) · [Decisiones técnicas](https://github.com/camilardzdev-prog/booking-platform-api/tree/main/docs/adr)

<br clear="both">

### 02 · Aemi Control de Stock

**Full Stack Business Application**

<a href="https://github.com/camilardzdev-prog/aemi-control-de-stock"><img src="assets/proyectos/aemi-control-de-stock.webp" width="380" align="right" alt="Pantalla de análisis de Aemi Control de Stock con ventas, margen y gráficos de datos ficticios"></a>

Sistema web de stock, ventas y cuentas de clientes para comercios. Es un proyecto de portfolio con datos ficticios.

- **Stock trazable:** cada cambio queda registrado como un movimiento que no se edita.
- **Consulta SQL optimizada:** el informe de un día pasó de 195 a 1,1 ms.<br><sub>Mediana de 15 ejecuciones, 60.000 ventas ficticias, MySQL 8.4. [Cómo se midió](https://github.com/camilardzdev-prog/aemi-control-de-stock/blob/main/docs/CASOS.md).</sub>
- **Cinco roles** y pruebas unitarias, de integración y E2E.

`Python` `Flask` `SQLAlchemy` `MySQL` `JavaScript` `pytest`

[Código](https://github.com/camilardzdev-prog/aemi-control-de-stock) · [Presentación](https://camilardzdev-prog.github.io/aemi-control-de-stock/) · [Arquitectura](https://github.com/camilardzdev-prog/aemi-control-de-stock/blob/main/docs/ARQUITECTURA.md)

<br clear="both">

### 03 · DupliScan

**Desktop Software & File Processing**

<a href="https://github.com/camilardzdev-prog/DupliScan"><img src="assets/proyectos/dupliscan.webp" width="380" align="right" alt="Salida de DupliScan en la terminal: encuentra dos archivos idénticos en la carpeta de ejemplo"></a>

Aplicación de escritorio y línea de comandos que encuentra archivos duplicados por su contenido, aunque tengan otro nombre.

- **Lectura por bloques:** calcula SHA-256 sin cargar el archivo completo en memoria.
- **Menos lecturas:** solo compara archivos del mismo tamaño y confirma byte por byte.
- **No modifica ni borra** ningún archivo.

`C#` `.NET` `Windows Forms` `xUnit`

[Código](https://github.com/camilardzdev-prog/DupliScan)

<br clear="both">

### 04 · Alero Inmobiliaria

**Frontend Web Application**

<a href="https://github.com/camilardzdev-prog/alero-inmobiliaria"><img src="assets/proyectos/alero-inmobiliaria.webp" width="380" align="right" alt="Portada de Alero Inmobiliaria con el buscador de propiedades"></a>

Sitio inmobiliario con buscador de propiedades. Es una demo: la agencia y las propiedades son ficticias.

- **Diseño responsive** con imágenes adaptadas a cada pantalla.
- **Accesibilidad** revisada con axe-core en las pruebas.
- **40 pruebas automatizadas** de búsqueda, navegación, carga y seguridad.

`Astro` `TypeScript` `Tailwind CSS` `Cloudflare Workers`

[Código](https://github.com/camilardzdev-prog/alero-inmobiliaria) · [Ver demo](https://alero-inmobiliaria.camilardzdev.workers.dev)

<br clear="both">

## Aemi Code

Mi marca de desarrollo independiente: sitios web, tiendas online y sistemas a medida.

[aemicodex.com.ar](https://aemicodex.com.ar) · [Consultar por un proyecto](mailto:camilardzdev@gmail.com?subject=Consulta%20para%20Aemi%20Code)
