---
tags: [busqueda-empleo, perfil]
actualizado: 2026-11-08
---
# Contexto y perfil

## Situación actual
- Desarrollador Mid en DiSí Operaciones (fintech/SOFOM, crédito a PyMEs) desde el **2 de abril de 2024**; entró como Junior y fue ascendido a inicios de 2026. Antes: Probiomed (ene 2023 – ene 2024). Más de 3 años de experiencia en total.
- Ingeniero en Mecatrónica por la UNAM (2017–2022), **titulado con cédula**.
- **Inglés: A2 (básico).** Es la brecha más grande frente al mercado ([[16 Vacantes]]: 87% de las vacantes lo piden).
- Radica en CDMX.
- Pretensión salarial: 30k MXN netos (aclarar siempre bruto/neto y nómina vs. honorarios).
- Stack en DiSí: ASP.NET MVC 5 y .NET Framework 4.8 sobre IIS, con **Oracle y PL/SQL** (corregido el 2026-11-09; antes decía SQL Server, que fue en Probiomed). Además, un servicio de generación de PDFs con Next.js y Puppeteer, implementado con IA (no domina esa tecnología).

## Proyectos en DiSí (para CV y guion de entrevista)
Redactados como logros en [[17 CV]]. **Escala real (Alex, 2026-11-08):** no son módulos sueltos sino productos y áreas completas. El **onboarding** es su trabajo más destacado (tres generaciones hasta una experiencia muy intuitiva). La **originación** es la automatización de toda el área de dictaminación (onboarding, referencias, análisis con Ekatena e innumerables módulos de riesgo). El **crédito revolvente** fue el producto completo (cálculos diarios, alta de créditos y todas sus reglas). La **cobranza** incluye correos y WhatsApp diarios, agenda de llamadas a cada contacto del socio, y visitas presenciales y virtuales. Según Alex, esto es apenas el 20% de lo que ha hecho. **Inventario del código (2026-11-09):** es el desarrollador principal full stack de DisiNet, con 9 áreas que cubren el ciclo completo del crédito; resumen y estrategia de entrevista en [[17 CV]].
- Reestructuración del workflow de la empresa
- Dashboard de gestión de cobranza (APIs de Twilio y Kobra)
- Crédito revolvente completo: cálculos, gestión interna y lado del cliente
- 3 versiones de onboarding centradas en UX/UI
- Gestión del área de originación de crédito (APIs de Ekatena y Google Maps) para dictaminación
- Módulos internos para el área operativa
- Portal del cliente para gestión de líneas de crédito
- Monitoreo de aplicaciones en producción
- Integración de WhatsApp API en el onboarding con validaciones en tiempo real
- Reportes, presentaciones y videos demostrativos de cada desarrollo

## Brechas identificadas
- Fundamentos de C# y .NET moderno (ASP.NET Core en .NET 10 LTS) → teoría en [[10 Teoria de CSharp]]
- Vocabulario técnico
- Integraciones de API hechas con ayuda de IA, nunca de punta a punta solo
- Nunca ha levantado un proyecto desde cero

## Cómo aprende Alex
- **No asumir vocabulario.** Cada término técnico se define antes de usarlo y se desglosa hasta los fundamentos (de la CPU hacia arriba), con analogías de la vida diaria y anclas a lo que sí conoce: las apps de DiSí y el [[05 Arbol de fundamentos]]. Ojo: trabaja con IIS y `web.config` pero no conocía sus conceptos; explicarlos antes de usarlos como ancla.
- **Definición de entrevista primero** (2026-10-19): cada concepto clave empieza con una definición corta, lista para decirla en una entrevista, y después viene la explicación desde los fundamentos que la justifica.
- **No conoce Node.js ni Next.js** (2026-10-13). Solo los tocó en la generación de PDFs con Puppeteer, implementada con IA; no sirven como ancla: no usarlos para explicar nada.
- 2026-10-13, dudas sobre la sección 1 de [[10 Teoria de CSharp]]: qué son el SDK y el runtime, qué es una CLI, qué significa compilar, qué hace el CLR más allá de su definición, qué es y qué contiene una DLL. Respondidas al reescribir esa sección desde cero.
- 2026-10-13, más dudas: qué es IIS, qué es el heap, qué es IntelliSense → [[15 Dudas resueltas]].
- 2026-10-13, primera evaluación: 6.9 de 10 en la sección 1 de la teoría. Patrón: contesta solo la primera parte de las preguntas compuestas → [[14 Evaluaciones]].
- 2026-10-19, dudas de la sección 2: si `Program.cs` lo genera el compilador, qué es un método, qué es `Main` y el punto de entrada, solución vs. proyecto, paquetes resueltos, el `.pdb` → [[15 Dudas resueltas]]. Evaluación: 5.3; el patrón de contestar solo la primera parte se repite ([[14 Evaluaciones]]).
- 2026-10-24, laboratorio 2: 7.5, su mejor calificación; ya contesta todas las partes. Confunde todavía **momentos** (compilar vs. ejecutar) y **piezas** (SDK vs. TFM) ([[14 Evaluaciones]]).
- 2026-10-24, dudas en el laboratorio 3: cómo imprimir en C#, qué es `checked` (no lo había entendido de la sección 3.11) → [[15 Dudas resueltas]].
- **Sabe usar, no sabe explicar** (2026-10-24): en el laboratorio 3 usó `List<object>`, `foreach`, `switch` como expresión con patrones de tipo, tuplas y `ToString()`, pero no puede explicarlos. Al llegar a cada tema, explicarlo desde cero como si no lo conociera y conectarlo con su código ([[12 Clase Primer proyecto por CLI]]). Temas: sección 4 (`foreach`, `switch`), semana 2 (`object`, `ToString`), semana 3 (colecciones, genéricos, patrones de tipo, tuplas).
- 2026-11-30, examen previo de redes ([[14 Evaluaciones]]): buena intuición de **para qué sirve** cada pieza (IP, puerto, DNS), pero no de **cómo funciona**. Dijo que `localhost` es un puerto: otra vez el patrón de confundir **piezas** que van juntas (máquina vs. puerto, como SDK vs. TFM). Huecos: TCP/UDP y NAT.
- 2026-11-30, duda en el bloque 2 de redes: qué es IPv4 (la clase usaba el término antes de definirlo) → respondida en [[18 Clase 1 Redes e Internet]].
- Usa las técnicas de estudio de [[11 Clase 0.1 Datos]] y el sistema de repaso de [[13 Plan de memorizacion]] para retener a largo plazo.

## Lo que dice el mercado
- Sondeo del 2026-11-08 en [[16 Vacantes]]: la pretensión de 30k netos está en la mediana de un .NET mid en CDMX. El **inglés** es el filtro más grande (87% de las vacantes lo piden). Lo más pedido que falta: CI/CD, Azure, .NET Core, IA, AWS, microservicios, React/Angular, Web API y pruebas; casi todo lo cubre el plan entre las semanas 6 y 11. Su stack actual (.NET Framework, MVC, jQuery) es lo que menos se menciona (6 a 8%).

## Herramientas y repos del plan
- IDE: Visual Studio 2026 con .NET 10 LTS; sugerencias de Copilot apagadas durante el plan.
- Repos de GitHub: `plan-dotnet` (ejercicios, semanas 1 a 5), `SolicitudesApi` (API de portafolio, semanas 6 a 11) y `GcalPlan` (integración con Google Calendar, semana 8).
- Horario: ~12 h por semana (detalle en [[03 Plan para huir de DiSi]] y [[04 Calendario dia por dia]]).

## Objetivo
- **Dominar la web y sus protocolos** (2026-11-30): Alex quiere entender todo lo que pasa en una petición web. Ruta acordada en 7 bloques que siguen los niveles 1 a 7 del [[05 Arbol de fundamentos]]: redes mínimas, DNS, HTTP a fondo, HTTPS/TLS, servidores (IIS, proxies), APIs REST y autenticación, y lo moderno (HTTP/2 y 3, WebSockets, CORS). Meta medible: contar sin mirar qué pasa al escribir una URL y diagnosticar dónde falla. Bloque 1 en [[18 Clase 1 Redes e Internet]].
- Corto plazo: puesto .NET mid-senior con 30k MXN netos.
- Después del plan: llegar a senior siguiendo [[07 Ruta a NET senior]].
