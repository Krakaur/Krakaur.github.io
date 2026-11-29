# E-portafolio profesional de Dirk Hans Krakaur Floranes

Sitio profesional estático publicado en [krakaur.github.io](https://krakaur.github.io/). Presenta un perfil interdisciplinario orientado a docencia universitaria, tecnologías de la información, informática y sistemas, soporte técnico, redes, datos, inteligencia artificial, gestión y comunicación científica.

## Arquitectura

El sitio usa HTML, CSS y JavaScript nativos, sin bibliotecas de ejecución ni servicios de terceros. Esta decisión reduce superficie de mantenimiento, mejora la estabilidad de GitHub Pages y mantiene el contenido portable.

```text
.
├── index.html              # Contenido semántico y metadatos estructurados
├── 404.html                # Página de error propia
├── assets/
│   ├── app.js              # Navegación, filtros y mejoras progresivas
│   ├── six-sigma-lean.js   # Laboratorios y evaluación formativa del aula abierta
│   ├── six-sigma-games.js  # Motor local de las cinco aplicaciones gamificadas
│   ├── six-sigma-economics.js # Calculadoras de ingeniería económica y cuestionario
│   ├── styles.css          # Sistema visual adaptable e imprimible
│   ├── six-sigma-lean.css  # Sistema visual específico del recurso didáctico
│   ├── six-sigma-games.css # Interfaz del centro de misiones
│   ├── six-sigma-economics.css # Interfaz de la guía económica
│   ├── badges/             # Imágenes gráficas sin metadatos personales
│   ├── qr/                 # QR oficiales o de acceso al buscador SEP
│   ├── favicon.svg
│   └── dirk-hans-krakaur.jpg
├── data/profile.json       # Síntesis pública legible por máquinas
├── data/credentials.json   # Índice verificable de registros profesionales
├── data/digital-credentials.json # Catálogo Credly y Coursera
├── credenciales/           # Trece fichas públicas de verificación
├── credenciales-digitales/ # Nueve emisiones Credly y diecinueve constancias Coursera
├── docencia/
│   └── six-sigma-lean/     # Aula, centro de misiones, plantillas y datos simulados
├── publicaciones/         # Fichas bibliográficas y enlaces a las fuentes editoriales
├── europass/               # Pasarela pública al modelo de acceso selectivo
├── scripts/generate_credentials.py
├── scripts/validate.mjs    # Validación de integridad y privacidad
├── manifest.webmanifest
├── robots.txt
└── sitemap.xml
```

## Desarrollo local

No se requiere instalar dependencias. Desde la raíz del repositorio:

```powershell
py -m http.server 4173
```

Abra `http://127.0.0.1:4173/`. Para ejecutar la verificación automatizada:

```powershell
node scripts/validate.mjs
node --check assets/app.js
node --check assets/six-sigma-lean.js
node --check assets/six-sigma-games.js
node --check assets/six-sigma-economics.js
node scripts/check_external.mjs
```

## Publicación

GitHub Pages publica la rama `main` desde la raíz. Cada actualización confirmada en `main` activa un despliegue del sitio. El flujo de calidad de GitHub Actions valida referencias locales, metadatos, estructura JSON, rutas de verificación y ausencia de datos restringidos.

## Criterio de información pública

La representación académica distingue cédulas profesionales registradas, estudios concluidos con titulación pendiente y programas activos en curso. Los números profesionales se publican deliberadamente porque son el dato necesario para la consulta oficial: tres registros cuentan con una ruta individual SEP y diez utilizan el buscador institucional por número.

El repositorio no contiene cédulas o títulos digitalizados, constancias consolidadas, CURP, firmas, teléfonos, domicilio ni expedientes probatorios. La arquitectura separa el escaparate público; la verificación nativa en SEP, Credly y Coursera; el acceso selectivo y temporal en Europass; y el archivo maestro privado. La pasarela Europass no contiene identificadores internos ni enlaces personales permanentes.

Las imágenes de insignias se obtuvieron de los recursos gráficos públicos indicados por Credly, se redimensionaron localmente y se eliminaron sus metadatos. Los PDF de certificados y los Open Badge personales no se alojan en el repositorio.

La fotografía pertenece al titular del portafolio y se usa exclusivamente como imagen profesional de perfil.

## Recursos docentes abiertos

La subsección [Lean Six Sigma: del problema al control](https://krakaur.github.io/docencia/six-sigma-lean/) desarrolla los 28 temas y subtemas del programa LEG-2503 mediante conceptos, problemas, diez actividades conectadas, cinco laboratorios locales, cuestionario formativo, rúbrica y un proyecto DMAIC. Su [centro de misiones](https://krakaur.github.io/docencia/six-sigma-lean/apps/) incorpora cinco miniaplicaciones cualitativas y cuantitativas con progreso local, retroalimentación explicativa y medición diferencial. La [guía de ingeniería económica](https://krakaur.github.io/docencia/six-sigma-lean/recursos/ingenieria-economica/) conecta el caso de negocio DMAIC con valor temporal, VPN, recuperación y sensibilidad mediante calculadoras locales. El recurso declara la procedencia de las consignas históricas y distingue las adaptaciones didácticas; los datos descargables son simulados y no contienen información de empresas o estudiantes.

## Actualización del Doctorado en Administración

El Doctorado en Administración de Universidad IEXPRO cuenta con título profesional electrónico expedido el 31 de agosto de 2026 y cédula profesional 15870296. La fecha de conclusión de estudios, 30 de agosto de 2025, permanece diferenciada de la fecha del examen y de expedición del título. El Doctorado en Ingeniería del Colegio de Estudios e Investigación del Totonacapan cuenta con la cédula profesional 16031219, expedida el 29 de noviembre de 2026. El expediente reúne trece cédulas. El doctorado de Universidad Mundial conserva estudios concluidos con titulación pendiente y el DSAE UdG continúa en curso.

`data/academic-awards.json` preserva la información del título para la regeneración de la ficha pública. La verificación registral SEP conserva su fecha independiente; el documento oficial íntegro permanece fuera del sitio público y pertenece al archivo privado.

## Publicaciones científicas

La ficha de [Optimización de Procesos en una Planta Cerámica](https://krakaur.github.io/publicaciones/optimizacion-procesos-planta-ceramica/) conserva el DOI editorial `10.64784/320`, la fecha de publicación, el orden de los cuatro autores y el alcance del estudio. Contiene metadatos bibliográficos y enlaces al artículo y al PDF publicados por la revista bajo CC BY 4.0. No aloja cartas administrativas, copias del expediente ni correos personales; los originales se conservan en el respaldo privado.

La presencia del artículo en un perfil o repositorio no se presenta como una nueva publicación ni como prueba de indexación selectiva. Las fichas y el perfil JSON deben conservar un único registro por DOI, y la validación compara título, autoría, fechas, licencia y enlaces entre ambas representaciones.

Las fichas de [análisis de vibraciones con Arduino, MATLAB y FFT](https://krakaur.github.io/publicaciones/vibraciones-arduino-matlab-fft/) y [velocidades críticas en ejes](https://krakaur.github.io/publicaciones/velocidades-criticas-ejes/) corresponden a dos artículos distintos: AXIOM Research (`10.64784/363`, 19 de octubre de 2026) e International Science Journal, TheSci (`10.64784/362`, 18 de octubre de 2026). Ambas conservan el orden editorial de autoría y enlazan el PDF publicado por su respectiva revista. La referencia de TheSci omite volumen y número porque la ficha editorial y el PDF difieren en esos datos.

## Ampliación del perfil — 18 de septiembre de 2026

La actualización incorpora administración y ciencias sociales, formación académica en calidad y Lean Six Sigma, y práctica declarada de IA generativa, ingeniería de prompts, agentes y ciclos de verificación humana. No convierte asignaturas en certificaciones Belt ni herramientas aplicadas en certificaciones externas.

La producción incluye el DOI registrado de Taller de Investigación I (`10.64784/talleri`), enlaces editoriales y textos completos de Tamma Dalama, el artículo de divulgación coescrito **Pobreza: conceptos, fuentes y medición**, y la tesis UABCS cuya versión documental indica enero de 2019. El servicio AAPE/EPAA acredita una dictaminación en 2025, reconocida en 2026. COMIE conserva la aprobación como Asociado Candidato sin atribuir una formalización posterior; CISCIG se presenta como constancia histórica vencida en marzo de 2026.

`data/coursera-certificates.json` y `/formacion-coursera/` reúnen los 48 certificados originales respaldados: cuatro programas y 44 cursos. La selección de 19 certificados de `/credenciales-digitales/` está contenida en ese catálogo, no se suma a él. Antes de generar el catálogo completo se cotejaron los 48 SHA-256 originales y la presencia textual del titular y del identificador en cada PDF; no se afirma una nueva revisión visual de las 48 páginas ni una comprobación remota de cada enlace.
