---
tags: [busqueda-empleo, indice]
actualizado: 2026-11-30
---
# Búsqueda de empleo .NET — Índice

Proyecto para conseguir un puesto como desarrollador .NET mid-senior y llegar a senior, reforzando fundamentos técnicos en paralelo. Instrucciones para Claude: [[CLAUDE]].

**Regla más estricta — la memoria es un grafo:** la memoria del proyecto es esta bóveda completa; cada nota es un nodo y cada `[[enlace]]` una arista. Cada dato se guarda en la nota que le corresponde según la tabla de abajo y se enlaza a las notas relacionadas. Nunca se concentra la memoria en un solo `.md` (ni en [[01 Bitacora]], ni en [[CLAUDE]], ni en un resumen nuevo). Un dato sin nodo se vuelve una nota nueva, enlazada desde este índice y desde al menos una nota relacionada.

**Regla de profundidad:** toda teoría o clase define cada término antes de usarlo y baja hasta los fundamentos; las dudas de Alex se registran en [[02 Contexto y perfil]] ("Cómo aprende Alex") y se responden en la nota de la que salieron o, si esa nota no se debe tocar, en [[15 Dudas resueltas]]. Cada vez que Alex contesta preguntas, se califica en [[14 Evaluaciones]]; todo se repasa con [[13 Plan de memorizacion]].

**Regla de estructura:** todo vive en la raíz, sin subcarpetas. Cada documento existe **una sola vez** como nota `.md`; si viene de un artifact de Claude o del generador del calendario, tiene además **un solo** `.pdf` con el mismo nombre. Las notas 08 y 09 son tuyas y no llevan PDF. La teoría de C# (10) y las **clases** (`NN Clase …`) se escriben en el repo y su `.pdf` se genera con `clase_pdf.py`. Las imágenes llevan el número de la nota que las usa.

**Datos únicos del proyecto** (si cambian, se cambian en todos los archivos): ~12 h por semana (lun 1.5 h teoría, mar–jue 1.5 h código, vie 1 h búsqueda, sáb 4 h teoría, dom 45 min repos y revisión) · plan del 5 oct al 27 dic de 2026 · árbol de 8 niveles (0 a 7), ~28 h de teoría · Visual Studio 2026 + .NET 10 LTS · repos `plan-dotnet`, `SolicitudesApi` y `GcalPlan` · pretensión 30k MXN netos.

## Árbol de archivos

```
Busqueda empleo NET/
├── 00 Indice.md                         ← este archivo: árbol, reglas y datos únicos
├── 01 Bitacora.md                       ← registro fechado de decisiones y pendientes
├── 02 Contexto y perfil.md              ← punto de partida, experiencia, salario, brechas
├── 03 Plan para huir de DiSi.md / .pdf  ← plan de 12 semanas (original en Claude Docs)
├── 04 Calendario dia por dia.md / .pdf  ← qué hacer cada día (GENERADO por calendario_render.py)
├── 05 Arbol de fundamentos.md / .pdf    ← niveles 0 a 7 antes de OAuth (original en Claude Docs)
│   └── 05 diagrama arbol.png
├── 06 Clase OAuth 2.0.md / .pdf         ← clase completa de OAuth (original en Claude Docs)
│   └── 06 diagrama flujo oauth.png
├── 07 Ruta a NET senior.md / .pdf       ← 12 temas después del plan (original en Claude Docs)
│   └── 07 diagrama flujo aplicacion.png
├── 08 Glosario.md                       ← tus términos (lo llenas tú; meta: 100)
├── 09 Registro de aplicaciones.md       ← una fila por vacante (lo llenas tú los viernes)
├── 10 Teoria de CSharp.md / .pdf         ← teoría del lenguaje, 20 min al inicio de cada día de código
├── 11 Clase 0.1 Datos.md / .pdf         ← clase del lun 5 oct con técnicas de estudio (PDF GENERADO por clase_pdf.py)
├── 12 Clase Primer proyecto por CLI.md / .pdf ← laboratorio del mar 6 oct: proyecto, tipos, desbordamiento
├── 13 Plan de memorizacion.md / .pdf    ← sistema de repaso a largo plazo (tarjetas, rutina, exámenes acumulados)
├── 14 Evaluaciones.md                   ← calificaciones, conceptos débiles y tarjetas de errores
├── 15 Dudas resueltas.md                ← dudas fuera de clase, con respuesta y tarjetas
├── 16 Vacantes.md                       ← sondeos del mercado: sueldos, modalidad, tecnologías y vacantes que empatan
├── 17 CV.md / .docx / .pdf              ← CV: decisiones, texto vigente y versiones (el .docx y el .pdf los genera cv_docx.js)
├── 18 Clase 1 Redes e Internet.md / .pdf ← bloque 1 de la ruta web (nivel 1 del árbol): IP, puertos, capas, TCP/UDP, NAT, DNS
├── calendario_datos.py                  ← contenido día por día del calendario (fuente)
├── calendario_render.py                 ← genera 04 Calendario .md + .pdf
├── clase_pdf.py                         ← genera el .pdf de una nota de clase (pandoc + Chrome)
├── cv_docx.js                           ← genera 17 CV.docx (paquete npm docx); luego se exporta a PDF
├── CLAUDE.md                            ← reglas para cualquier sesión de Claude
├── README.md                            ← portada del repositorio
└── .gitignore
```

## Qué se actualiza y cuándo

| Cuando pasa esto… | Se modifican estos archivos (todos, en el mismo momento) |
| --- | --- |
| Cualquier cambio en la memoria del proyecto | El dato va **en su nodo** (el archivo afectado de esta tabla), enlazado con `[[ ]]` a sus notas relacionadas; `01 Bitacora` solo lleva una entrada fechada que enlaza a ese nodo. Nunca todo en un solo `.md` |
| Cambia un dato de perfil (salario, experiencia, CV, brechas, cómo aprende, dudas nuevas) | `02 Contexto y perfil` + `01 Bitacora`; si afecta al CV, también `17 CV` (borrador e historial de versiones) |
| Cambia el plan | `03 Plan para huir de DiSi.md` + `.pdf` (y el original en Claude Docs si la sesión lo permite); si cambian días, horas o tareas también el calendario; + `01 Bitacora` |
| Cambia el calendario (días, horas, tareas) | Editar `calendario_datos.py` y correr `python calendario_render.py` (regenera `04` `.md` + `.pdf`); si cambia el resumen semanal, `03 Plan` `.md` + `.pdf`; + `01 Bitacora` |
| Cambia el árbol de fundamentos | `05 Arbol de fundamentos.md` + `.pdf` (+ `05 diagrama arbol.png` si cambia el diagrama); + `01 Bitacora` |
| Cambia la clase de OAuth | `06 Clase OAuth 2.0.md` + `.pdf` (+ su diagrama); + `01 Bitacora` |
| Cambia o se agrega teoría de C# | `10 Teoria de CSharp.md` (la sección de cada semana se escribe antes de que empiece) y regenerar su `.pdf` con `python clase_pdf.py "10 Teoria de CSharp"`; si cambia qué sección toca qué día, también `calendario_datos.py` y regenerar `04`; + `01 Bitacora` |
| Se crea o cambia una clase | `NN Clase ….md` con el siguiente número libre, enlazada a su día del calendario (`calendario_datos.py` + regenerar `04`) y a su rama del árbol; correr `python clase_pdf.py "NN Clase …"` para su `.pdf`; agregarla a este índice y a `CLAUDE.md`; + `01 Bitacora` |
| Alex contesta preguntas de repaso o un examen | Fila en el resumen y detalle en `14 Evaluaciones` (con tarjetas de errores); si aparece un patrón, `02 Contexto y perfil`; + `01 Bitacora` |
| Surge una duda | Se responde en la nota de origen o, si no se debe tocar, en `15 Dudas resueltas` (con tarjetas); se registra en `02 Contexto y perfil`; + `01 Bitacora` |
| Cambia el sistema de repaso | `13 Plan de memorizacion.md` y regenerar su `.pdf`; + `01 Bitacora` |
| Alex estudia una unidad nueva (sección, clase o laboratorio) | Sus tarjetas llevan al inicio de cada línea la etiqueta de su mazo `#flashcards/<área>/<unidad>`; se agrega a la tabla de mazos y al registro de unidades de `13 Plan de memorizacion` (y su `.pdf`); errores y dudas de esa unidad van en sus submazos `…/errores` y `…/dudas`; + `01 Bitacora` |
| Se hace un sondeo de vacantes | Sección nueva, con fecha, arriba en `16 Vacantes`; si cambian las brechas o la pretensión, también `02 Contexto y perfil`; + `01 Bitacora` |
| Cambia la ruta a senior | `07 Ruta a NET senior.md` + `.pdf` (+ su diagrama); + `01 Bitacora` |
| Se crea un documento nuevo | `NN Nombre.md` (+ `.pdf` y `NN diagrama ….png` si aplica) con el siguiente número libre; agregarlo al árbol, a las notas de este índice y a `CLAUDE.md`; + `01 Bitacora` |
| Cambian las reglas de trabajo | Este índice + `CLAUDE.md` + `01 Bitacora` |
| Se renombra o renumera un archivo | Actualizar todos los `[[enlaces]]` de la carpeta, este índice y `CLAUDE.md` |
| Termina una semana del plan | Marcar casillas en `04 Calendario`; entrada en `01 Bitacora` con avance y dudas |
| Aprendes un término nuevo | Fila en `08 Glosario` |
| Aplicas a una vacante o avanza un proceso | Fila en `09 Registro de aplicaciones`; si cambia la pretensión o el CV, también `02 Contexto` |

**Nunca:** crear copias resumen de un documento que ya existe, ni subcarpetas, ni editar a mano `04 Calendario dia por dia.md` (se sobrescribe al regenerar).

## Notas
- [[01 Bitacora]] — decisiones y pendientes
- [[02 Contexto y perfil]] — punto de partida
- [[03 Plan para huir de DiSi]] · [[03 Plan para huir de DiSi.pdf|PDF]]
- [[04 Calendario dia por dia]] · [[04 Calendario dia por dia.pdf|PDF]]
- [[05 Arbol de fundamentos]] · [[05 Arbol de fundamentos.pdf|PDF]]
- [[06 Clase OAuth 2.0]] · [[06 Clase OAuth 2.0.pdf|PDF]]
- [[07 Ruta a NET senior]] · [[07 Ruta a NET senior.pdf|PDF]]
- [[08 Glosario]] — tus términos
- [[09 Registro de aplicaciones]] — vacantes y procesos
- [[10 Teoria de CSharp]] · [[10 Teoria de CSharp.pdf|PDF]] — teoría del lenguaje para los días de código
- [[11 Clase 0.1 Datos]] · [[11 Clase 0.1 Datos.pdf|PDF]] — clase del lunes 5 oct
- [[12 Clase Primer proyecto por CLI]] · [[12 Clase Primer proyecto por CLI.pdf|PDF]] — laboratorio del martes 6 oct
- [[13 Plan de memorizacion]] · [[13 Plan de memorizacion.pdf|PDF]] — cómo repasar para no olvidar
- [[14 Evaluaciones]] — calificaciones y conceptos débiles
- [[15 Dudas resueltas]] — dudas fuera de clase
- [[16 Vacantes]] — sondeos del mercado de vacantes .NET
- [[17 CV]] · [[17 CV.pdf|PDF]] — CV: formato, texto vigente y versiones
- [[18 Clase 1 Redes e Internet]] · [[18 Clase 1 Redes e Internet.pdf|PDF]] — bloque 1 de la ruta web: redes hasta TCP

## Originales en Claude Docs
| Nota | Enlace |
| --- | --- |
| 03 Plan para huir de DiSi | https://claude.ai/code/artifact/bc0d4a59-6825-49e1-937f-078e8fb92d27 |
| 05 Arbol de fundamentos | https://claude.ai/code/artifact/06402dff-f253-4fb4-bfcd-5a113e910c97 |
| 06 Clase OAuth 2.0 | https://claude.ai/code/artifact/4e829660-4189-4331-89b4-d2fae7c5a36b |
| 07 Ruta a NET senior | https://claude.ai/code/artifact/c2dac5ec-cad9-4fd6-b607-ff5c7e9544a2 |
