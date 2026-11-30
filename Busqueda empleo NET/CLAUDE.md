# CLAUDE.md — Proyecto "Búsqueda de empleo .NET" de Alex

Instrucciones para Claude en cualquier sesión que trabaje en este repositorio. Léelas completas antes de tocar un archivo.

## Qué es este proyecto

Plan personal de Alex (desarrollador full stack .NET, Mid Senior en DiSí Operaciones, CDMX) para:

1. Reforzar fundamentos técnicos durante 12 semanas (5 oct – 27 dic 2026), sin vibe coding.
2. Conseguir un puesto .NET mid-senior (pretensión: 30k MXN netos).
3. Después, llegar a senior siguiendo `07 Ruta a NET senior.md`.

Empezó en una sesión de Cowork (30 sep – 5 oct 2026) y se trasladó a este repositorio, que incluye la bóveda completa de Obsidian. La historia completa de decisiones está en `01 Bitacora.md`.

## Reglas que no se rompen

0. **LA REGLA MÁS ESTRICTA: la memoria es un grafo.** La memoria del proyecto es la bóveda completa: cada nota es un nodo y cada `[[enlace]]` es una arista. Al actualizar la memoria, cada dato se escribe en **la nota que le corresponde** según la tabla "Qué se actualiza y cuándo" de `00 Indice.md`, y se conecta con `[[enlaces]]` a las notas relacionadas. **Nunca** se concentra la memoria en un solo `.md`: ni en la bitácora, ni en este archivo, ni en una nota resumen nueva. Si un dato no tiene nodo, se crea una nota nueva (siguiente número libre) enlazada desde el índice y desde al menos una nota relacionada; no puede quedar huérfana. Esta regla está por encima de todas las demás.
1. **`00 Indice.md` manda.** Contiene el árbol de archivos, la tabla "qué se actualiza y cuándo" y los **datos únicos del proyecto** (horario, fechas, niveles, IDE, repos, salario). Antes de cualquier cambio, consulta esa tabla y actualiza **todos** los archivos que indica, en el mismo commit.
2. **Todo en la raíz, sin subcarpetas ni duplicados.** Cada documento existe una sola vez como `.md`; si viene de Claude Docs, del generador del calendario o es teoría, clase o el plan de memorización (`clase_pdf.py`), tiene además un solo `.pdf` con el mismo nombre. Excepción: el CV tiene además su `.docx` editable (`cv_docx.js`). Imágenes con el número de su nota (`05 diagrama arbol.png`). Nunca crear copias resumen.
3. **Bitácora en cada cambio.** Toda decisión o cambio relevante se anota en `01 Bitacora.md`, con fecha, lo más reciente arriba. La bitácora solo registra *qué* cambió y enlaza con `[[ ]]` a la nota donde vive el dato; el dato en sí va en su propio nodo (regla 0).
4. **Coherencia total.** Si cambia un dato único (por ejemplo, las horas por semana), se cambia en todos los archivos, incluidos los PDF. Verifica al final con una búsqueda de términos viejos y de `[[enlaces]]` rotos.
5. **Idioma:** español, tono directo y cálido.
6. **Modo tutor en el código del plan.** Alex escribe el código de sus ejercicios (`plan-dotnet`, `SolicitudesApi`, `GcalPlan`). Claude explica, revisa y pregunta, pero **no le da el código**. Si no puede explicar una línea, no está terminada. Esta regla aplica a los ejercicios del plan, no al mantenimiento de este repo.
7. **Profundidad al enseñar.** Toda teoría o clase define cada término antes de usarlo y baja hasta los fundamentos, con analogías de la vida diaria y anclas a las apps de DiSí (explicando antes IIS, `web.config`, etc.). No usar Node.js, Next.js ni JavaScript como ancla: Alex no los conoce. Nunca asumir vocabulario. Los conceptos clave empiezan con una **definición de entrevista** (corta, en un recuadro) antes de la explicación desde los fundamentos. Ver "Cómo aprende Alex" en `02 Contexto y perfil.md`. Dudas nuevas: se registran en `02` y se responden en la nota de origen o, si esa nota no se debe tocar, en `15 Dudas resueltas.md`. Cuando Alex contesta preguntas de repaso, se califica en `14 Evaluaciones.md` y cada error se vuelve tarjeta.

## Estructura

| Archivo | Qué es | Cómo se mantiene |
| --- | --- | --- |
| [[00 Indice]] | Árbol, reglas y datos únicos | A mano |
| [[01 Bitacora]] | Decisiones y pendientes | A mano, en cada cambio |
| [[02 Contexto y perfil]] | Punto de partida, proyectos en DiSí, brechas, objetivo | A mano |
| [[03 Plan para huir de DiSi]] / `.pdf` | Plan de 12 semanas | Original en Claude Docs (ver abajo) |
| [[04 Calendario dia por dia]] / `.pdf` | Qué hacer cada día | **Generado**: editar `calendario_datos.py` y correr `calendario_render.py` |
| [[05 Arbol de fundamentos]] / `.pdf` | 8 niveles (0 a 7) antes de OAuth | Original en Claude Docs |
| [[06 Clase OAuth 2.0]] / `.pdf` | Clase completa de OAuth | Original en Claude Docs |
| [[07 Ruta a NET senior]] / `.pdf` | 12 temas después del plan | Original en Claude Docs |
| [[08 Glosario]] | Términos de Alex | Lo llena Alex |
| [[09 Registro de aplicaciones]] | Vacantes y procesos | Lo llena Alex |
| [[10 Teoria de CSharp]] / `.pdf` | Teoría de C# y .NET para los días de código (20 min de lectura al inicio) | A mano; la sección de cada semana se escribe **antes** de que empiece (semanas 2 a 5 pendientes); el `.pdf` se regenera con `clase_pdf.py` en cada cambio |
| [[11 Clase 0.1 Datos]] / `.pdf` | Clase del lun 5 oct (bits, bytes, binario, hex) con técnicas de memorización y tarjetas de repaso | A mano; el `.pdf` se genera con `clase_pdf.py` |
| [[12 Clase Primer proyecto por CLI]] / `.pdf` | Laboratorio del mar 6 oct: preparar `plan-dotnet`, explorar el proyecto, ejercicios de tipos y desbordamiento (enunciados y pistas, sin soluciones) | A mano; el `.pdf` se genera con `clase_pdf.py` |
| [[13 Plan de memorizacion]] / `.pdf` | Sistema de repaso a largo plazo: configuración del plugin Spaced Repetition, **mazos por unidad de estudio** (cada tarjeta empieza con `#flashcards/<área>/<unidad>`), protocolo día 0/1/2/4/8/21, registro de unidades, rutina, historia "El viaje de Program.cs" | A mano; el `.pdf` se genera con `clase_pdf.py` |
| [[14 Evaluaciones]] | Calificaciones de Alex por pregunta, conceptos débiles y tarjetas de errores | En cada evaluación (resumen + detalle) |
| [[15 Dudas resueltas]] | Dudas fuera de clase o de notas que no se deben tocar, con su respuesta y tarjetas | En cada duda nueva |
| [[16 Vacantes]] | Sondeos del mercado de vacantes C# / .NET: sueldos, modalidad, inglés, tecnologías más pedidas, empate con el perfil de Alex y vacantes candidatas | Una sección nueva por sondeo, con fecha |
| [[17 CV]] / `.docx` / `.pdf` | Fuente de verdad del CV: decisiones de formato (una columna, sin foto, apto para ATS), reglas de contenido, texto vigente, defensa en entrevista e historial de versiones | En cada cambio: editar el texto en `17 CV.md`, copiarlo a `cv_docx.js`, correr `node cv_docx.js` y exportar a PDF; fila en el historial |
| [[18 Clase 1 Redes e Internet]] / `.pdf` | Bloque 1 de la ruta para dominar la web (nivel 1 del árbol): red, protocolo, IP, puertos, capas, TCP/UDP, MAC, subred, NAT, DHCP, DNS y el viaje de una URL hasta TCP; 3 sesiones de 1.5 h | A mano; el `.pdf` se genera con `clase_pdf.py` |
| `cv_docx.js` | Genera `17 CV.docx` | Requiere el paquete npm `docx` |
| `calendario_datos.py` | Contenido día por día del calendario | Fuente de verdad del calendario |
| `calendario_render.py` | Genera el PDF y el `.md` del calendario | `pip install reportlab` y `python calendario_render.py` |
| `clase_pdf.py` | Genera el `.pdf` de una nota de clase o de teoría (dibuja los diagramas Mermaid) | Requiere `pandoc` y Chrome: `python clase_pdf.py "11 Clase 0.1 Datos"` |

## Originales en Claude Docs

| Nota | Enlace |
| --- | --- |
| 03 Plan para huir de DiSi | https://claude.ai/code/artifact/bc0d4a59-6825-49e1-937f-078e8fb92d27 |
| 05 Arbol de fundamentos | https://claude.ai/code/artifact/06402dff-f253-4fb4-bfcd-5a113e910c97 |
| 06 Clase OAuth 2.0 | https://claude.ai/code/artifact/4e829660-4189-4331-89b4-d2fae7c5a36b |
| 07 Ruta a NET senior | https://claude.ai/code/artifact/c2dac5ec-cad9-4fd6-b607-ff5c7e9544a2 |

Estos docs viven en la cuenta de Claude de la organización de DiSí. Si tu sesión puede editarlos, cambia el doc y el `.md` + `.pdf` del repo juntos. Si no puede, edita el `.md` del repo, regenera el `.pdf` con lo que tengas disponible (por ejemplo `pandoc`) y anota en la bitácora que el original en Claude Docs quedó desfasado. A partir de este traslado, **el repositorio es la fuente de verdad**.

## Estado al momento del traslado (5 oct 2026)

- Hoy arranca la **semana 1**: 0.1 Datos y 0.2 Hardware (teoría) + `dotnet` CLI, tipos y métodos (código). Detalle en `04 Calendario dia por dia.md`.
- Pendientes abiertos: ver `## Pendientes` en `01 Bitacora.md` (CV con logros, guion de proyectos de DiSí, simulacro técnico, integración con Google Calendar en la semana 8).
- Google Calendar: Alex lo integrará él mismo con la API (OAuth de escritorio, cuenta personal) en la semana 8, repo `GcalPlan`.
- Después del plan: posible enfoque en arquitectura de software (ver `07 Ruta a NET senior.md`).

## Privacidad

Este repo contiene datos personales (pretensión salarial, correo personal, planes de cambio de empleo). Debe ser **privado** y no compartirse con cuentas o equipos de DiSí.
