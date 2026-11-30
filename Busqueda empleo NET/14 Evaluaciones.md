---
tags: [busqueda-empleo, evaluaciones]
actualizado: 2026-11-30
---
> Registro de cada vez que Alex contesta preguntas de repaso o de entrevista y Claude lo califica · los conceptos débiles entran al [[13 Plan de memorizacion]] · dudas en [[15 Dudas resueltas]] · perfil en [[02 Contexto y perfil]] · avance en [[01 Bitacora]]

# Evaluaciones

Cada evaluación registra la calificación, lo que faltó y una tarjeta por cada error. Las tarjetas de errores se repasan con más frecuencia que las demás: son tus puntos débiles.

## Resumen

| Fecha | Tema | Calificación | Conceptos débiles |
| --- | --- | --- | --- |
| 2026-11-30 | [[18 Clase 1 Redes e Internet]], examen previo (antes de estudiar) | **Línea base, sin calificación:** 2 bien, 2 casi, 1 parcial, 1 error, 1 sin respuesta | `localhost` no es un puerto; TCP y UDP; NAT como razón de que no entren a tu laptop |
| 2026-10-24 | [[12 Clase Primer proyecto por CLI]], laboratorio 2 | **45 / 60 (7.5)** | `TargetFramework` no es la versión del SDK; `Main` se genera al compilar, no al ejecutar; qué guarda el `.pdb` |
| 2026-10-19 | [[10 Teoria de CSharp]], sección 2 (repaso) | **16 / 30 (5.3)** | Qué genera el compilador (no es `Program.cs`), qué hay en `obj`, por qué `bin` y `obj` no van a Git |
| 2026-10-13 | [[10 Teoria de CSharp]], sección 1 (repaso) | **55 / 80 (6.9)** | Código máquina por arquitectura, qué trae el SDK y qué va en producción, qué hace el host vs. el CLR, qué contiene una DLL nativa y el manifiesto |

---

## 2026-11-30 · Examen previo de la clase 1: Redes e Internet

Las 7 preguntas del examen previo de [[18 Clase 1 Redes e Internet]], contestadas **antes de estudiar**. No se califican: sirven de línea base para comparar con las 10 preguntas de entrevista al terminar las 3 sesiones, y para saber qué bloques leer con más atención.

### Respuestas de Alex (textuales)

1. Una direccion IP es la identificacion de mi equipo en la red, ya sea local o en internet
2. el puerto es necesario para llegar a algun lugar o aplicacion en concreto
3. localhost es un puerto abierto en mi equipo
4. el dns traduce los nombres de las direcciones ip
5. no se que son
6. me imagino que hay un firewall protegiendo los accesos de la red a mi laptop
7. espero una respuesta de un servidor que resuelva el nombre de la url y me lleve al servidor web

### Diagnóstico

| # | Pregunta | Estado | Qué ya sabías | Qué falta o se corrige | Bloque |
| --- | --- | --- | --- | --- | --- |
| 1 | ¿Qué es una IP? | Bien | Identifica a tu equipo, y notaste que hay red local e Internet (la idea de IP privada y pública) | Que es un **número**: en IPv4, 4 bytes | 2 |
| 2 | ¿Para qué el puerto si ya tienes la IP? | Bien | La idea central: el puerto lleva a una **aplicación** concreta | Por qué hace falta: en una máquina hay muchos programas usando la red al mismo tiempo, y un servidor **escucha** en un puerto conocido | 3 |
| 3 | ¿Qué es `localhost`? | Error | Que tiene que ver con tu propio equipo | **Corrección:** `localhost` **no es un puerto**: es el **nombre de tu propia máquina**, con la IP `127.0.0.1`, y lo que mandas ahí no sale a la red. En `localhost:44300`, `localhost` es la máquina y `44300` es el puerto: son dos piezas distintas | 2 |
| 4 | ¿Qué hace el DNS? | Casi | Traduce entre nombres e IPs | Precisa la dirección: traduce **un nombre de dominio a una IP** (`google.com` → `142.250.190.14`), y lo hace preguntando por niveles (raíz, `.com`, servidor autoritativo) | 8 |
| 5 | ¿TCP vs. UDP? | Sin respuesta | — | Es el bloque nuevo para ti: TCP abre conexión y entrega los bytes en orden, reenviando lo perdido; UDP manda sin conexión ni reenvíos | 5 |
| 6 | ¿Por qué no pueden entrar directo a tu laptop? | Parcial | Un firewall puede bloquear conexiones, y eso es cierto | La razón principal es **NAT**: tu laptop tiene IP **privada** y el router solo deja entrar respuestas a conexiones que alguien de adentro abrió. Aunque no hubiera firewall, una conexión que nadie de adentro abrió no tiene a quién entregarse | 7 |
| 7 | ¿Qué pasa al escribir una dirección? | Casi | El orden correcto de las dos primeras grandes etapas: primero DNS y luego el servidor web | Lo que pasa entre una y otra: el puerto 443, el SYN de TCP, la ruta hacia la puerta de enlace, NAT y el handshake. Es el bloque 9 completo | 9 |

**Lectura general:** tienes buena intuición de **para qué sirve** cada pieza (IP, puerto, DNS), aunque todavía no sabes **cómo funciona**. Los huecos de verdad son transporte (TCP y UDP) y la salida a Internet (NAT, gateway). El error de la 3 es el mismo patrón de **piezas** de evaluaciones anteriores (SDK vs. TFM): mezclar dos partes que van juntas, aquí la máquina y el puerto. Lee con más atención los bloques **2, 5 y 7**.

### Tarjetas de los errores

#flashcards/fundamentos/1-redes/errores ¿localhost es un puerto?::No; es el nombre de tu propia máquina (IP 127.0.0.1). En localhost:44300, localhost es la máquina y 44300 el puerto
#flashcards/fundamentos/1-redes/errores ¿Por qué no pueden entrar directo a tu laptop: solo por el firewall?::No; sobre todo por NAT: tu laptop tiene IP privada y el router solo deja entrar respuestas a conexiones abiertas desde adentro

---

## 2026-10-24 · Laboratorio 2: explorar el proyecto

Preguntas del laboratorio 2 de [[12 Clase Primer proyecto por CLI]], contestadas después de crear `Semana01`.

### Respuestas de Alex (textuales)

1. Dice net10.0 y es la version del SDK
2. No veo el metodo main en program.cs porque dotnet lo crea al ejecutar la aplicacion.
3. Semana 01.deps.json lista las dependencias del proyecto. Semana01.dll es el ensamblado del proyecto. Semana01.exe es el lanzador del proyecto. Semana01.pdb contiene los breakpoint y stacktrace del proyecto. Semana01.runtimeconfig.json tiene las instrucciones de que runtime se requiere para el proyecto y dependencias
4. Aparecio la carpeta Release
5. se volvieron a crear porque el run compila  vuelve a generarlos, tengo la duda si run ejecuta ademas build internamente
6. No aparecen porque el gitignore que se creo con la base ne dotnet excluye todo lo que los repositorios dotnet deben excluir.

### Calificación

| # | Pregunta | Calif. | Qué estuvo bien | Qué faltó o se corrige |
| --- | --- | --- | --- | --- |
| 1 | ¿Qué dice `TargetFramework` y qué significa? | 5/10 | Leíste bien el valor: `net10.0` | **Corrección:** no es la versión del SDK. Es el **TFM**: la versión de .NET **para la que compilas**, que decide qué bibliotecas tienes y qué runtime necesitará el programa. El SDK es otra cosa: tienes el SDK 10.0.401, y con él podrías compilar un proyecto con `net8.0` |
| 2 | ¿Dónde está `Main` y por qué no lo ves? | 4/10 | Que `Main` existe aunque no esté escrito | **Corrección:** no se crea **al ejecutar**, sino **al compilar** (`dotnet build`): Roslyn agrega la clase `Program` y el método `Main` dentro del IL de la `.dll`. Al ejecutar, el CLR solo **busca** ese `Main` que ya está en la `.dll` |
| 3 | Archivos de `bin/Debug/net10.0` y para qué sirve cada uno | 8/10 | `.dll`, `.exe` y `deps.json`, exactos | El `.pdb` no **contiene** breakpoints ni stack traces: contiene la **correspondencia entre el IL y tus líneas de código**, y eso es lo que **permite** usar breakpoints y que el stack trace diga el número de línea. Las dependencias están en `deps.json`, no en `runtimeconfig.json`: este solo dice qué versión del runtime se necesita |
| 4 | ¿Qué carpeta apareció con `-c Release`? | 10/10 | `bin/Release` (con su subcarpeta `net10.0`) | — |
| 5 | ¿Qué pasó al borrar `bin` y `obj` y hacer `dotnet run`? ¿Por qué? | 9/10 | Se regeneraron porque `run` compila | Tu duda es correcta: `dotnet run` hace **restore + build + ejecutar** ([[15 Dudas resueltas]]). Por eso también se regeneró `obj` |
| 6 | ¿Aparecen `bin` y `obj` en `git status`? ¿Por qué? | 9/10 | El `.gitignore` de .NET los excluye | Para la respuesta completa, nombra la regla: el `.gitignore` contiene las líneas `bin/` y `obj/` |

**Total: 45 / 60 → 7.5 de 10.** Es tu mejor calificación hasta ahora (6.9 y 5.3 en las anteriores).

**Lo bueno:** **contestaste todas las partes** de cada pregunta. El patrón de contestar a medias no apareció esta vez.

**Lo que hay que fijar:** dos confusiones de **momento** y de **pieza**: cuándo se genera `Main` (al compilar, no al ejecutar) y qué es `net10.0` (el TFM, no el SDK). Son las mismas ideas que la pregunta 1 de la evaluación del 19 oct, así que van como tarjetas de error.

### Tarjetas de los errores

#flashcards/csharp/lab-primer-proyecto/errores ¿TargetFramework net10.0 es la versión del SDK?::No; es el TFM, la versión de .NET para la que compilas. El SDK es la herramienta (por ejemplo, 10.0.401)
#flashcards/csharp/lab-primer-proyecto/errores ¿Cuándo se genera el método Main de los top-level statements?::Al compilar (dotnet build): Roslyn lo agrega al IL de la .dll. Al ejecutar, el CLR solo lo busca
#flashcards/csharp/lab-primer-proyecto/errores ¿Qué contiene exactamente el .pdb?::La correspondencia entre el IL y tus líneas de código; eso permite breakpoints y números de línea en el stack trace
#flashcards/csharp/lab-primer-proyecto/errores ¿Dónde están las dependencias del programa: deps.json o runtimeconfig.json?::En deps.json; runtimeconfig.json solo dice qué versión del runtime se necesita

---

## 2026-10-19 · Sección 2 de la teoría de C#

Primera lectura de la sección 2 (anatomía de un proyecto), antes del laboratorio.

### Respuestas de Alex (textuales)

1. genera el programa.cs y el método main
2. en bin está el programa en IL, un lanzador un json con la especificación de la versión a utilizar
3. en . Net framework se listan todos los archivos y en core no

### Calificación

| # | Pregunta | Calif. | Qué estuvo bien | Qué faltó o se corrige |
| --- | --- | --- | --- | --- |
| 1 | ¿Qué genera el compilador a partir de los top-level statements? | 5/10 | El método `Main` | **Corrección:** `Program.cs` no lo genera el compilador; lo crea la plantilla de `dotnet new console` y es tu código fuente. El compilador genera la **clase `Program`** y el método **`Main`** que envuelven tus líneas, y eso queda dentro del IL de la `.dll` |
| 2 | ¿Qué hay en `bin` y qué en `obj`? ¿Por qué no se suben a Git? | 4/10 | `bin`: la `.dll` con IL, el `.exe` lanzador y el `.runtimeconfig.json` con la versión del runtime | Faltó el `.pdb`. **No contestaste las otras dos partes:** `obj` tiene los archivos intermedios de la compilación (por ejemplo, `project.assets.json` con los paquetes resueltos); y no se suben a Git porque **se regeneran solos en cada build**: subirlos solo agrega peso y conflictos |
| 3 | ¿Qué cambia entre un `.csproj` de .NET Framework y uno de .NET 10? | 7/10 | En .NET Framework se listan todos los archivos y en el moderno no | Faltó decir por qué: el formato **estilo SDK** incluye automáticamente todos los `.cs` de la carpeta, así que el archivo queda en unas pocas líneas. Ojo con el nombre: desde .NET 5 ya no se llama "Core", sino **.NET** a secas |

**Total: 16 / 30 → 5.3 de 10.**

**Lo bueno:** el contenido de `bin` y la diferencia del `.csproj` los tienes claros.

**Patrón que se repite:** otra vez contestaste solo la primera parte de una pregunta compuesta. La pregunta 2 tenía tres partes (`bin`, `obj` y Git) y contestaste una. Es el mismo patrón de la evaluación del 13 oct ([[02 Contexto y perfil]]). Antes de responder, numera las partes de la pregunta en tu hoja.

### Tarjetas de los errores

#flashcards/csharp/s2-anatomia-proyecto/errores ¿Quién crea Program.cs?::La plantilla de dotnet new console; el compilador no lo genera <!--SR:!2026-10-22,3,250-->
#flashcards/csharp/s2-anatomia-proyecto/errores ¿Qué genera el compilador a partir de los top-level statements?::La clase Program y el método Main, dentro del IL de la .dll <!--SR:!2026-10-20,1,230-->
#flashcards/csharp/s2-anatomia-proyecto/errores ¿Qué hay en la carpeta obj?::Archivos intermedios de la compilación, como project.assets.json con los paquetes resueltos <!--SR:!2026-10-22,3,250-->
#flashcards/csharp/s2-anatomia-proyecto/errores ¿Por qué bin y obj no se suben a Git?::Porque se regeneran en cada build; subirlos solo agrega peso y conflictos <!--SR:!2026-10-20,1,230-->
#flashcards/csharp/s2-anatomia-proyecto/errores ¿Por qué el .csproj moderno es tan corto?::Es estilo SDK: incluye automáticamente todos los .cs de la carpeta <!--SR:!2026-10-20,1,230-->
#flashcards/csharp/s2-anatomia-proyecto/errores ¿Cómo se llama hoy .NET Core?::Desde .NET 5, simplemente .NET <!--SR:!2026-10-20,1,230-->

---

## 2026-10-13 · Sección 1 de la teoría de C#

Primera lectura, sin haber hecho todavía el laboratorio.

### Respuestas de Alex (textuales)

1. El codigo maquina es el lenguaje que utiliza el procesador de mi computadora para ejecutar instrucciones. es en bytes, binario.
2. compilar es traducir un programa de un lenguaje a otro revisando si existen errores sintacticos o semanticos. La diferencia es que una surge al momento de compilar (lo veo yo como desarrollador) y el otro es en tiempo de ejecución (lo ve el usuario que utiliza la aplicacion)
3. Compila en dos etapas porque primero lo traduce en intermediate lenguaje y despues el jit lo traduce a codigo maquina cuando se necesite en tiempo de ejecucion por el clr. gano compatibilidad y optimizacion y metadatos.
4. runtime es el codigo necesario o software para ejecutar una aplicacion de .net. en otro contexto es el tiempo de ejecucion de una aplicacion, que puedo interpretar como el momento en el que el programa corre.
5. el sdk trae ademas el software necesario para desarrollar aplicaciones y probarlas. trae librerias utiles y ademas un compilador para compilar el proytecto
6. un cli es una interfaz de comandos de texto que puede ejecutar metodos de un sdk o programa y vs no lo sustituye porque la interfaz grafica ejecuta al final las instrucciones en comandos de texto
7. el clr revisa el runtime a ejecutar, lo ejecuta, seguido del dll, mediante jit ejecuta lo que se mande a llamar, administra la memoria, expeciones e hilos
8. una dll nativa trae instrucciones directas del sistema operativo y uno de .net trae IL para ser ejecutado por un runtime de .net. un ensamblado contiene informacion de que aplicacion lo ejecuta, codigo il, metadatos, info de version y recursos.

### Calificación

| # | Pregunta | Calif. | Qué estuvo bien | Qué faltó o se corrige |
| --- | --- | --- | --- | --- |
| 1 | Código máquina y por qué x64 no corre en ARM64 | 6/10 | Son instrucciones del procesador, en bytes | **No contestaste la segunda parte:** cada familia de procesador tiene su propio código máquina; los mismos bytes significan otra cosa en ARM64 |
| 2 | Qué es compilar; error de compilación vs. de ejecución | 9/10 | Traducir revisando errores sintácticos y semánticos; cuándo aparece cada error | Falta "**antes** de ejecutar" y "el programa **completo**". El error de ejecución no solo lo ve el usuario: lo distingue el **momento** en que ocurre |
| 3 | Por qué dos etapas; qué ganas y qué pagas | 7/10 | IL, luego JIT dentro del CLR; ganas portabilidad, optimización y metadatos | **No dijiste qué pagas:** la primera llamada a cada método espera al JIT (arranque más lento). "Compatibilidad" se dice **portabilidad**: la misma `.dll` corre en cualquier sistema y procesador |
| 4 | Qué es un runtime; ejemplo fuera de .NET | 8/10 | Los dos sentidos, bien explicados | Faltó el ejemplo: la **JVM** de Java. Y qué lo forma en .NET: CLR + BCL + host |
| 5 | Qué trae el SDK; qué va en producción | 6/10 | Trae lo necesario para desarrollar y un compilador | Nombra las piezas: **Roslyn, MSBuild, plantillas, NuGet, la CLI y un runtime**. Las "librerías útiles" (la BCL) vienen en el runtime, no son lo que distingue al SDK. **No contestaste:** en producción se instala solo el runtime |
| 6 | Qué es una CLI; por qué Visual Studio no la reemplaza | 7/10 | Interfaz de comandos de texto; Visual Studio usa por debajo lo mismo | Una CLI ejecuta **comandos**, no "métodos" (método es otra cosa en C#). Faltó la razón más fuerte: **se puede automatizar** (servidores sin pantalla, GitHub Actions) y es igual en todos los sistemas |
| 7 | Qué hace el CLR al ejecutar | 6/10 | JIT de lo que se llama, memoria, excepciones, hilos | **Corrección:** el CLR no "revisa el runtime a ejecutar"; eso lo hace el **host** (`dotnet.exe`), que lee `runtimeconfig.json` y carga el CLR. Faltaron: cargar el ensamblado y buscar `Main`, preparar el **heap** y el **GC**, y la verificación de tipos |
| 8 | DLL nativa vs. ensamblado; qué contiene un ensamblado | 6/10 | IL, metadatos, versión, recursos; el ensamblado lo ejecuta el runtime | **Corrección:** una DLL nativa trae **código máquina para la CPU**, no "instrucciones del sistema operativo". El manifiesto no dice qué aplicación lo ejecuta: dice **su propia identidad** (nombre, versión, cultura, firma) y **de qué otros ensamblados depende**. Faltaron los encabezados PE y CLI |

**Total: 55 / 80 → 6.9 de 10.**

**Lo bueno:** entendiste la idea central de cada concepto en una sola lectura, y las respuestas 2 y 4 ya sirven para una entrevista.

**Patrón a corregir:** en 4 de 8 preguntas contestaste solo la primera parte. En una entrevista, contestar a medias se nota más que equivocarse. Antes de responder, cuenta cuántas cosas te están preguntando.

### Tarjetas de los errores


#flashcards/csharp/s1-plataforma-net/errores ¿Por qué un programa compilado para x64 no corre en ARM64?::Cada familia de procesador tiene su propio código máquina; los mismos bytes significan otra cosa <!--SR:!2026-10-20,2,230-->
#flashcards/csharp/s1-plataforma-net/errores ¿Qué pagas por compilar en dos etapas (IL + JIT)?::Un arranque más lento: la primera llamada a cada método espera al JIT <!--SR:!2026-10-20,2,230-->
#flashcards/csharp/s1-plataforma-net/errores ¿Cómo se llama la ventaja de que la misma .dll corra en cualquier sistema?::Portabilidad <!--SR:!2026-10-20,2,230-->
#flashcards/csharp/s1-plataforma-net/errores ¿Qué piezas distinguen al SDK del runtime?::Roslyn, MSBuild, plantillas, cliente de NuGet y la CLI dotnet <!--SR:!2026-10-19,1,210-->
#flashcards/csharp/s1-plataforma-net/errores ¿Qué se instala en un servidor de producción?::Solo el runtime (en IIS, el Hosting Bundle) <!--SR:!2026-10-19,1,210-->
#flashcards/csharp/s1-plataforma-net/errores ¿Quién lee runtimeconfig.json y carga el CLR?::El host (dotnet.exe o el .exe lanzador), no el CLR <!--SR:!2026-10-20,2,210-->
#flashcards/csharp/s1-plataforma-net/errores ¿Qué contiene una DLL nativa?::Código máquina para una CPU específica <!--SR:!2026-10-19,1,210-->
#flashcards/csharp/s1-plataforma-net/errores ¿Qué dice el manifiesto de un ensamblado?::Su propia identidad (nombre, versión, cultura, firma) y de qué ensamblados depende <!--SR:!2026-10-19,1,210-->
#flashcards/csharp/s1-plataforma-net/errores ¿Cuál es la mejor razón para usar la CLI aunque exista Visual Studio?::Se puede automatizar en servidores sin pantalla (CI) y es igual en todos los sistemas <!--SR:!2026-10-19,1,210-->
