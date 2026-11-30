---
tags: [busqueda-empleo, clase, arbol-nivel-1]
actualizado: 2026-11-30
---
> Bloque 1 de la ruta para dominar la web: nivel 1 del [[05 Arbol de fundamentos]] (en el plan original tocaba el lun 19 y el sáb 24 oct de [[04 Calendario dia por dia]]) · usa lo de [[11 Clase 0.1 Datos]] · prepara HTTP (nivel 2) y el servidor local de [[06 Clase OAuth 2.0]] · qué es IIS: [[15 Dudas resueltas]] · tarjetas en [[13 Plan de memorizacion]] · términos a [[08 Glosario]] · Versión en PDF: [[18 Clase 1 Redes e Internet.pdf]]

# Clase 1: Redes e Internet

**Duración:** 3 sesiones de 1.5 h (4.5 h) · **Nivel 1 del árbol** · **Bloque 1 de la ruta web**

Cada vez que abres una app de DiSí, tu computadora encuentra a un servidor entre millones, abre una conexión con él y le manda datos que llegan completos y en orden, aunque viajen por decenas de máquinas que nunca has visto. Esta clase explica cómo pasa eso, **hasta justo antes de HTTP**. Al terminar podrás contar en voz alta qué pasa desde que escribes una dirección en el navegador hasta que la conexión con el servidor queda abierta. Esa es la primera mitad de la pregunta de entrevista más famosa de la web: *"¿Qué pasa cuando escribes una URL y presionas Enter?"*

**Qué no es esta clase:** no es un curso de redes para administradores (configurar routers, cablear, certificaciones). Es lo que un desarrollador necesita para entender la web y diagnosticar cuando algo no conecta.

## Cómo vas a estudiar esta clase

Igual que [[11 Clase 0.1 Datos]]: con examen previo, bloques cortos, pausas de recuperación y Feynman al final. Las técnicas están explicadas al final de esa clase.

| Sesión | Bloques | Qué te llevas |
| --- | --- | --- |
| **Sesión 1** (1.5 h) | Examen previo · Bloque 1: qué es una red · Bloque 2: IP · Bloque 3: puertos | Cómo se encuentran dos programas en dos máquinas |
| **Sesión 2** (1.5 h) | Bloque 4: capas y encapsulamiento · Bloque 5: TCP y UDP · Bloque 6: MAC y red local | Cómo viajan los datos sin perderse |
| **Sesión 3** (1.5 h) | Bloque 7: subredes, gateway, NAT y DHCP · Bloque 8: DNS · Bloque 9: el viaje completo | Cómo sale tu dato a Internet y regresa |

Minuto a minuto. **Los tiempos de cada bloque incluyen su práctica en PowerShell.**

| Minuto | Sesión 1 | Sesión 2 | Sesión 3 | Técnica |
| --- | --- | --- | --- | --- |
| 0–5 | Examen previo | Volcado de memoria de la sesión 1 | Volcado de memoria de las sesiones 1 y 2 | Pretest / recuperación activa |
| Primer foco | 5–40 · Bloques 1 y 2 (10 + 25 min) | 5–30 · Bloque 4 (25 min) | 5–30 · Bloque 7 (25 min) | Bloque de foco |
| Pausa de recuperación | 40–45 | 30–35 | 30–35 | Recuperación activa |
| Segundo foco | 45–75 · Bloque 3 (30 min) | 35–60 · Bloque 5 (25 min) | 35–55 · Bloque 8 (20 min) | Práctica deliberada |
| Pausa sin pantalla | 75–80 | 60–65 | 55–60 | Descanso real |
| Tercer foco | — | 65–80 · Bloque 6 (15 min) | 60–75 · Bloque 9 (15 min) | Fragmentación |
| Diagnóstico | — | — | 75–80 · "La app no abre" | Aplicación |
| 80–90 | Feynman y glosario | Feynman y glosario | Feynman y glosario | Técnica Feynman |

**Marcado como opcional:** las 7 capas de OSI completas y la lista larga de puertos. Léelas, pero no las memorices en esta pasada; lo obligatorio está señalado en cada bloque.

**Regla:** las prácticas se hacen en tu computadora, en **PowerShell** (la terminal de Windows que ya usaste con `dotnet`). Todos los comandos de esta clase solo **leen** información; no cambian nada. Puedes correrlos en la PC de DiSí, pero **no copies a la bóveda IPs ni nombres de servidores de DiSí**: son datos internos de la empresa.

---

## Examen previo (5 min, al inicio de la sesión 1)

Contesta en papel **antes** de leer. Equivocarte aquí es parte del método.

1. ¿Qué es una dirección IP?
2. Si ya tienes la IP de una máquina, ¿para qué necesitas además un puerto?
3. ¿Qué es `localhost`?
4. ¿Qué hace el DNS?
5. ¿Qué diferencia hay entre TCP y UDP?
6. ¿Por qué alguien en Internet no puede conectarse directo a tu laptop de casa?
7. Sin hablar de HTTP: ¿qué pasa cuando escribes una dirección en el navegador?

---

# Sesión 1. Cómo se encuentran dos programas

## Bloque 1. Qué es una red (10 min)

### Red

Una **red** son dos o más computadoras conectadas para intercambiar datos. La conexión puede ser un cable, una señal de Wi-Fi o fibra óptica; lo que viaja siempre son **bits** (lo que viste en [[11 Clase 0.1 Datos]]): pulsos eléctricos en un cable, ondas de radio en el Wi-Fi, pulsos de luz en la fibra.

**Internet** es una **red de redes**: millones de redes (la de tu casa, la de DiSí, la de Google) conectadas entre sí. Nadie es dueño de Internet completa; cada quien es dueño de su pedazo y todos aceptan las mismas reglas.

### Protocolo

> **Definición para entrevista: ¿qué es un protocolo?**
> Un **protocolo** es un conjunto de **reglas acordadas** sobre cómo dos partes se comunican: **qué se dice, en qué orden y en qué formato**. Si las dos partes siguen el mismo protocolo, se entienden aunque sean de fabricantes distintos.
>
> *Ejemplo:* HTTP es el protocolo con el que el navegador le pide páginas a un servidor; TCP es el protocolo que garantiza que esos datos lleguen completos.

**Analogía:** una llamada telefónica tiene protocolo aunque nadie lo escriba: quien contesta dice "¿bueno?", el que llama se identifica, hablan por turnos y se despiden antes de colgar. Si alguien contesta y se queda callado, la comunicación se rompe aunque la línea funcione. Las computadoras necesitan lo mismo, pero escrito con precisión total, porque no pueden improvisar.

Las reglas de los protocolos de Internet están publicadas en documentos llamados **RFC** (*Request for Comments*). Por ejemplo, TCP está definido en el RFC 9293. No los vas a leer ahora, pero en entrevista suena bien saber que existen.

### Cliente y servidor

> **Definición para entrevista: ¿qué es el modelo cliente-servidor?**
> Es la forma de organizar una comunicación donde un programa, el **cliente**, **pide**, y otro, el **servidor**, **espera peticiones y responde**. Cliente y servidor son **papeles**, no tipos de computadora: el mismo programa puede ser servidor de unos y cliente de otros.
>
> *Ejemplo:* tu navegador es cliente del IIS de DiSí; la app que corre en ese IIS es, a su vez, cliente de la base de datos Oracle.

Una **computadora servidor** es solo una computadora dedicada a correr programas servidores, normalmente sin pantalla y encendida 24 horas. No tiene nada mágico: tu laptop puede ser servidor. De hecho, cuando corres una app en Visual Studio con IIS Express, tu laptop es el servidor y tu navegador el cliente, en la misma máquina.

**En DiSí la cadena completa es:** navegador (cliente) → IIS con tu app (servidor para el navegador) → la app abre su propia conexión a Oracle (cliente de la base de datos) → Oracle (servidor). Una sola página puede involucrar varios pares cliente-servidor.

## Bloque 2. La dirección IP (25 min)

### Qué es

> **Definición para entrevista: ¿qué es una dirección IP?**
> Es el **número que identifica a una máquina dentro de una red**, para que los datos sepan a dónde ir. **IP** significa *Internet Protocol*, el protocolo que se encarga de llevar datos de una máquina a otra a través de varias redes. En IPv4 son **4 bytes**, escritos como 4 números de 0 a 255 separados por puntos.
>
> *Ejemplo:* `192.168.1.10` es una IP típica de una computadora en una casa.

**Analogía:** la IP es el **domicilio** de la máquina. Una carta necesita domicilio para llegar; un dato necesita IP. Y como en las cartas, cada envío lleva dos domicilios: el de **destino** y el de **origen** (el remitente), para que la respuesta sepa regresar.

### Qué significa IPv4

*(Duda de Alex al estudiar este bloque, 30 nov.)*

> **Definición para entrevista: ¿qué es IPv4?**
> **IPv4** es la **versión 4 del protocolo IP**: el conjunto de reglas con el que se mandan datos de una máquina a otra por Internet, publicado en 1981 y todavía el más usado. Sus direcciones miden **32 bits** (4 bytes) y se escriben como 4 números de 0 a 255: `192.168.1.10`. Su sucesor es **IPv6**, con direcciones de 128 bits.

Desmenuzado:

- **IP** es un **protocolo** (bloque 1): las reglas de cómo se escribe el domicilio de origen y destino en cada envío y cómo se pasa de red en red.
- **v4** es simplemente su **número de versión**, como Windows 10 y Windows 11. Las versiones 1 a 3 fueron experimentos de los años setenta y nunca se usaron en el mundo real; la 4 fue la primera que se adoptó en todo Internet. El número 5 se usó para otro protocolo experimental, por eso la siguiente versión es la **6**.
- Cuando alguien dice **"una IPv4"** se refiere a **una dirección** que sigue las reglas de esa versión: los 4 números con puntos. El protocolo es IPv4; la dirección es una dirección IPv4.

**Analogía:** es como el formato de los domicilios en México. El formato (calle, número, colonia, código postal) es el protocolo; "Insurgentes Sur 123, Del Valle, 03100" es una dirección escrita con ese formato. Si cambia el formato (por ejemplo, códigos postales más largos), cambia la versión, pero la idea de "domicilio" sigue siendo la misma.

**Dónde lo ves:** en `ipconfig`, la línea "Dirección IPv4" es tu dirección en la versión 4. Debajo casi siempre aparece también una "Dirección IPv6 de vínculo local": tu computadora habla **las dos versiones a la vez** (a eso se le llama *dual stack*), y usa la que entienda el otro lado.

### Por qué cada número va de 0 a 255

Ya lo sabes por la clase 0.1: una IPv4 son **4 bytes** = 32 bits, y un byte guarda de 0 a 255. Cada uno de los 4 números (se llaman **octetos**, porque son 8 bits) es un byte.

| Escrita | Octeto 1 | Octeto 2 | Octeto 3 | Octeto 4 |
| --- | --- | --- | --- | --- |
| `192.168.1.10` | `11000000` | `10101000` | `00000001` | `00001010` |

La computadora no ve "192.168.1.10"; ve 32 bits seguidos. La notación con puntos es solo para que los humanos la lean.

### IPv4 se acabó: IPv6

32 bits dan 2³² ≈ **4,300 millones** de direcciones. Parecen muchas, pero hay más dispositivos que eso en el mundo (celulares, laptops, televisiones, cámaras). Las IPv4 libres se agotaron alrededor de 2011–2015. Hay dos soluciones, y las dos se usan hoy:

1. **IPv6:** direcciones de **128 bits** (16 bytes), escritas en hexadecimal en 8 grupos de 4 dígitos: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`. Da 2¹²⁸ direcciones: más que granos de arena en la Tierra. Fíjate que usa hexadecimal, lo de la clase 0.1: cada grupo de 4 dígitos hex son 2 bytes.
2. **IP privadas + NAT:** reutilizar las mismas direcciones dentro de cada red local. Es el truco que más vas a ver; lo explica el bloque 7.

### IP pública y privada

Ciertos rangos de IPv4 están **reservados para redes privadas**: se pueden repetir en millones de casas y oficinas porque **nunca salen a Internet**.

| Rango privado | Dónde lo ves |
| --- | --- |
| `10.0.0.0` a `10.255.255.255` | Redes de empresas grandes y nubes |
| `172.16.0.0` a `172.31.255.255` | Empresas, Docker |
| `192.168.0.0` a `192.168.255.255` | Casas y oficinas pequeñas |

> **Definición para entrevista: ¿IP pública vs. privada?**
> Una **IP privada** solo existe dentro de una red local y se repite en otras redes; una **IP pública** es única en todo Internet y es la que ven los demás. Tu laptop tiene una IP privada; tu router tiene la pública y la comparte con todos los dispositivos de tu casa.

**Ejemplo:** tu laptop y la de tu vecino pueden tener las dos `192.168.1.10` sin conflicto, porque cada una vive en su propia red. Hacia Internet, cada casa sale con la IP pública de su router.

### localhost

> **Definición para entrevista: ¿qué es localhost?**
> Es el nombre que siempre apunta a **la propia máquina**, con la IP `127.0.0.1` (*loopback*, "lazo de regreso"). Lo que mandas a localhost **nunca sale a la red**: el sistema operativo lo regresa a ti mismo. Sirve para que un programa hable con otro en la misma computadora.
>
> *Ejemplo:* cuando depuras en Visual Studio y el navegador abre `https://localhost:44300`, el navegador y IIS Express están en tu laptop y se hablan sin tocar la red.

En IPv6, localhost es la dirección que tiene todo en cero excepto un 1 al final (`0:0:0:0:0:0:0:1`, que se escribe abreviada).

**Por qué importa:** en el ejercicio de OAuth ([[06 Clase OAuth 2.0]]) tu programa de consola abrirá un pequeño servidor en `127.0.0.1` para recibir la respuesta de Google. Google le dice al navegador "ve a `127.0.0.1`", y como el navegador está en tu laptop, la respuesta llega a tu propio programa.

### Práctica (5 min)

Abre PowerShell y escribe:

```powershell
ipconfig
```

Busca tu adaptador activo (Wi-Fi o Ethernet) y anota en papel, no en la bóveda:

| Línea de `ipconfig` | Qué es | Lo verás en |
| --- | --- | --- |
| Dirección IPv4 | Tu IP **privada** | Este bloque |
| Máscara de subred | Qué IPs están en tu misma red | Bloque 7 |
| Puerta de enlace predeterminada | La IP de tu router | Bloque 7 |

Luego:

```powershell
ping 127.0.0.1
```

`ping` manda un mensaje pequeño de "¿estás ahí?" y mide cuánto tarda la respuesta. Contra `127.0.0.1` responde en menos de 1 ms porque el mensaje nunca salió de tu computadora.

### Pausa de recuperación (5 min)

Cierra la clase. Escribe de memoria: qué es una red, un protocolo, cliente y servidor, una IP, por qué 0–255, pública vs. privada y localhost. Compara y marca lo que faltó.

## Bloque 3. Puertos (30 min)

### El problema

La IP lleva los datos **hasta la máquina**. Pero en una máquina corren muchos programas que usan la red al mismo tiempo: el navegador con 10 pestañas, Teams, Outlook, OneDrive. Cuando llega un dato, ¿a cuál de todos le toca?

### La solución

> **Definición para entrevista: ¿qué es un puerto?**
> Es un **número de 0 a 65,535** que identifica a **qué programa** de una máquina va dirigido un dato. La IP lleva los datos a la máquina correcta; el puerto, al programa correcto dentro de ella. Un servidor **escucha** en un puerto fijo y conocido para que los clientes sepan dónde encontrarlo.
>
> *Ejemplo:* un servidor web escucha en el puerto 443 para HTTPS; Oracle escucha normalmente en el 1521.

**Analogía:** la IP es la **dirección del edificio**; el puerto es el **número de departamento**. El cartero (la red) lleva la carta al edificio; el número de departamento dice a qué puerta tocar.

**¿Por qué hasta 65,535?** Porque el número de puerto se guarda en **16 bits**: 2¹⁶ = 65,536 combinaciones, de 0 a 65,535. Es el ejercicio extra 5 de la clase 0.1.

### Puertos que debes conocer

**Obligatorios:** 80, 443, 53 y 1521. **Repaso opcional:** el resto de la tabla.

| Puerto | Protocolo | Para qué | Dónde lo ves |
| --- | --- | --- | --- |
| **80** | HTTP | Web sin cifrar | Sitios viejos; redirigen a 443 |
| **443** | HTTPS | Web cifrada | Todas las apps de DiSí en producción |
| **53** | DNS | Traducir nombres a IPs | Bloque 8 |
| **22** | SSH | Terminal remota en servidores Linux | Servidores en la nube |
| **3389** | RDP | Escritorio remoto de Windows | Cuando entras a un servidor de DiSí |
| **1521** | Oracle | Base de datos Oracle | La cadena de conexión de tus apps |
| **1433** | SQL Server | Base de datos SQL Server | Lo que usabas en Probiomed |
| **25 / 587** | SMTP | Enviar correo | Notificaciones por correo |

**Ancla en DiSí:** la **cadena de conexión** a Oracle (el texto en el `web.config` de tu app con el que la app sabe a qué base de datos conectarse) trae un `HOST` y un `PORT`, casi siempre `1521`. Ahora sabes qué significa cada uno: `HOST` es la máquina (su nombre o su IP) y `PORT` es el programa de Oracle dentro de esa máquina. Ábrela en tu PC para comprobarlo, pero no la copies a la bóveda.

Los puertos de 0 a 1023 se llaman **puertos bien conocidos** y están reservados para servicios estándar. Si en una URL no escribes puerto, el navegador usa el del protocolo: `https://` usa 443 y `http://` usa 80. Por eso casi nunca ves puertos en las URLs, salvo en desarrollo (`localhost:44300`).

### El cliente también usa un puerto

Cuando tu navegador se conecta al puerto 443 de un servidor, la respuesta tiene que regresar a **tu** navegador, no a Teams. Para eso, el sistema operativo le asigna al navegador un **puerto temporal** (*puerto efímero*), un número alto al azar, en Windows entre 49,152 y 65,535. Ese puerto vive solo mientras dura la conexión.

> **Definición para entrevista: ¿qué identifica a una conexión?**
> Cuatro datos: **IP de origen, puerto de origen, IP de destino y puerto de destino**. Por eso un mismo servidor puede atender miles de conexiones en el mismo puerto 443: cada cliente llega desde una IP o un puerto distinto, y la combinación de los cuatro es única.

Un **socket** es el punto de conexión de un programa: una IP más un puerto. Es la palabra que vas a ver en la documentación de .NET (`System.Net.Sockets`) y en errores como `SocketException`.

### IIS y los puertos

IIS (el servidor web de Windows, explicado en [[15 Dudas resueltas]]) es el programa que **escucha** en los puertos 80 y 443 de los servidores de DiSí. A cada sitio de IIS se le configura un **binding** (enlace): la combinación de **IP, puerto y nombre de host** en la que ese sitio atiende. Así, un mismo servidor puede tener varios sitios en el puerto 443, uno por cada nombre de dominio. Los bindings se configuran en el **Administrador de IIS**, no en `web.config`: el `web.config` configura **la aplicación** (cadenas de conexión, autenticación, reglas), y el binding configura **dónde escucha el sitio**.

Un detalle útil: en Windows, quien realmente escucha en el puerto 443 no es el proceso de tu app (`w3wp.exe`) sino un componente del sistema operativo llamado **HTTP.sys**, que recibe la conexión y se la pasa a IIS. Por eso, si buscas quién usa el puerto 443 en un servidor IIS, aparece el proceso **System** (PID 4).

### Práctica (10 min)

```powershell
netstat -ano
```

`netstat` lista las conexiones y los puertos abiertos de tu máquina. Cada fila tiene:

| Columna | Qué significa |
| --- | --- |
| Proto | TCP o UDP (sesión 2) |
| Dirección local | Tu IP y tu puerto |
| Dirección remota | La IP y el puerto del otro lado |
| Estado | `LISTENING` (escuchando: es un servidor esperando), `ESTABLISHED` (conexión abierta), `TIME_WAIT` (conexión recién cerrada) |
| PID | El número del proceso (programa en ejecución) dueño del puerto |

Ejercicios:

1. Encuentra una fila `ESTABLISHED` con puerto remoto `443`. Es tu navegador hablando con un servidor web. ¿Qué puerto local tiene? (Debe ser uno alto, efímero.)
2. Filtra solo los que escuchan: `netstat -ano | findstr LISTENING`. Esos son servidores corriendo en tu laptop.
3. Toma el PID de alguna fila y averigua qué programa es: `tasklist /FI "PID eq 1234"` (cambia 1234 por el tuyo).
4. Comprueba si un servidor acepta conexiones en un puerto: `Test-NetConnection google.com -Port 443`. Si dice `TcpTestSucceeded : True`, el puerto está abierto y alguien escucha.

### Cierre de la sesión 1: Feynman (10 min)

En voz alta, 2 minutos, como si se lo explicaras a alguien que no programa: **cómo un dato encuentra a tu navegador entre todas las computadoras del mundo y todos los programas de tu laptop**. Usa IP, puerto, cliente, servidor y localhost. Al glosario: **protocolo, IP, puerto, localhost, socket**.

---

# Sesión 2. Cómo viajan los datos sin perderse

Antes de leer: 5 minutos escribiendo de memoria todo lo de la sesión 1.

## Bloque 4. Capas y encapsulamiento (25 min)

### El problema

Mandar una página web por la red implica muchos problemas distintos a la vez: qué pide el navegador, a qué programa va, a qué máquina va, cómo cruza cada cable o antena, qué pasa si se pierde un pedazo. Si un solo protocolo resolviera todo, sería enorme, y cambiar el Wi-Fi por fibra obligaría a reescribir el navegador.

### La solución: capas

> **Definición para entrevista: ¿qué es el modelo de capas?**
> Es dividir la comunicación en **capas**, cada una con **un solo problema que resolver**, que **usa el servicio de la capa de abajo** y **le da servicio a la de arriba**, sin saber cómo funcionan las demás por dentro. Así se puede cambiar una capa (Wi-Fi por cable) sin tocar las otras (el navegador sigue igual).
>
> *Ejemplo:* HTTP no sabe si viaja por Wi-Fi o por fibra; solo le entrega sus datos a TCP y confía en que lleguen.

**Analogía: mandar un paquete por paquetería.** Tú escribes una carta (el contenido). La metes en un sobre con nombre del destinatario (a quién va dentro de la casa). La paquetería mete el sobre en una caja con el domicilio (a qué casa va). El camión mete la caja con otras y la lleva por carretera. Tú no sabes qué ruta toma el camión; el chofer no sabe qué dice tu carta. Cada quien hace su parte.

### El modelo TCP/IP: 4 capas

Es el modelo con el que **realmente funciona** Internet:

| Capa | Qué problema resuelve | Protocolos | Dirección que usa |
| --- | --- | --- | --- |
| **Aplicación** | Qué se dicen los programas | HTTP, DNS, SMTP (correo) | Nombres (`google.com`) |
| **Transporte** | A qué **programa** va y con qué garantías | TCP, UDP | **Puerto** |
| **Internet** | A qué **máquina** va, cruzando varias redes | IP | **IP** |
| **Acceso a red** | Cómo pasa la señal dentro de **una** red local | Ethernet (cable), Wi-Fi | **MAC** (bloque 6) |

Fíjate en la última columna: cada capa tiene su propia forma de dirección. Es la clave para recordarlas.

### Encapsulamiento

Al enviar, cada capa **envuelve** los datos de la capa de arriba agregándoles su propio **encabezado** (*header*): un pedazo de datos al inicio con la información que esa capa necesita. Al recibir, cada capa quita su encabezado y le pasa el resto a la de arriba.

```mermaid
flowchart TB
    A["Aplicación: la petición HTTP"] --> B["Transporte: se agrega el encabezado TCP con los puertos"]
    B --> C["Internet: se agrega el encabezado IP con las IPs de origen y destino"]
    C --> D["Acceso a red: se agrega el encabezado Ethernet o Wi-Fi con las MAC"]
    D --> E["Bits viajando: electricidad, luz u ondas de radio"]
```

> **Definición para entrevista: ¿qué es el encapsulamiento?**
> Es que **cada capa envuelve los datos de la capa de arriba con su propio encabezado** antes de pasarlos a la de abajo, como una carta dentro de un sobre dentro de una caja. El receptor los desenvuelve en orden inverso.

Por eso se dice que **"HTTP viaja sobre TCP, que viaja sobre IP"**: literalmente, la petición HTTP va adentro de un segmento TCP, que va adentro de un paquete IP. Y cuando veas HTTPS en el nivel 6 del árbol, entre HTTP y TCP se mete una capa más: **TLS**, el cifrado.

### Paquetes

Los datos no viajan de un solo golpe. Se parten en trozos de unos **1,500 bytes** como máximo. A cada trozo, en la capa de Internet, se le llama **paquete**. Una página de 2 MB viaja como más de mil paquetes; cada uno lleva sus encabezados completos y **puede tomar un camino distinto** por Internet. El receptor los vuelve a juntar.

### El modelo OSI: 7 capas

Es un modelo **teórico** más detallado. Casi nadie lo implementa tal cual, pero **en entrevistas se menciona mucho** ("eso es un problema de capa 7", "un balanceador de capa 4"). Basta con saber cómo se corresponde con TCP/IP:

| # | Capa OSI | Equivale en TCP/IP a |
| --- | --- | --- |
| 7 | Aplicación | Aplicación |
| 6 | Presentación (formato, cifrado) | Aplicación |
| 5 | Sesión | Aplicación |
| 4 | Transporte | Transporte |
| 3 | Red | Internet |
| 2 | Enlace de datos | Acceso a red |
| 1 | Física | Acceso a red |

**Para memorizarlas de abajo hacia arriba** (Física, Enlace, Red, Transporte, Sesión, Presentación, Aplicación): *"**F**ui **E**n **R**ápido **T**ren **S**in **P**agar **A**siento"*.

**Obligatorio:** las tres que más vas a oír, **capa 3** (IP, routers), **capa 4** (TCP/UDP, puertos) y **capa 7** (HTTP). La lista completa y la frase son **repaso opcional**.

### Pausa de recuperación (5 min)

Escribe de memoria las 4 capas de TCP/IP, qué resuelve cada una y qué dirección usa. Después, la frase de las 7 capas de OSI.

## Bloque 5. TCP y UDP (25 min)

Los dos protocolos de la capa de transporte. Los dos usan puertos; la diferencia es **qué garantías dan**.

### El problema que resuelve TCP

La capa de Internet (IP) hace **su mejor esfuerzo**, pero **no garantiza nada**: un paquete se puede perder (un router saturado lo tira), llegar duplicado o llegar desordenado (el paquete 5 llega antes que el 4, porque tomó un camino más corto). Para una página web, un estado de cuenta o un pago, eso es inaceptable.

> **Definición para entrevista: ¿qué es TCP?**
> **TCP** (*Transmission Control Protocol*) es el protocolo de transporte que entrega a la aplicación un **flujo de bytes en orden y sin duplicados**. Primero **establece una conexión** (el *three-way handshake*), luego **numera** los bytes, el receptor **confirma** lo que recibió y lo que no se confirma **se reenvía**. Si la red falla demasiado, TCP **no puede forzar la entrega**: la conexión se corta y la aplicación recibe un error. HTTP/1.1 y HTTP/2 viajan sobre TCP.

### Cómo lo garantiza

1. **Numeración:** cada byte enviado lleva un número de secuencia. Si llegan desordenados, el receptor los acomoda por número.
2. **Confirmación (ACK, *acknowledgement*):** el receptor avisa "ya recibí hasta el byte tal".
3. **Reenvío:** si el emisor no recibe confirmación en un tiempo, vuelve a mandar ese pedazo.
4. **Control de flujo:** el receptor avisa cuánto puede recibir, para que el emisor no lo sature.

**Analogía:** mandar un libro por correo **en hojas sueltas numeradas**, con un amigo que te manda un mensaje por cada bloque que recibe: "me llegaron hasta la 40". Si pasa mucho tiempo sin que confirme la 41, la vuelves a mandar. Él las ordena por número aunque lleguen revueltas.

### El three-way handshake

Antes de mandar datos, TCP **abre la conexión** con tres mensajes. Sirve para que los dos lados confirmen que el otro existe, que puede responder, y para acordar los números de secuencia iniciales. Puede fallar: si nadie escucha en ese puerto, el servidor rechaza la conexión, y si un firewall tira el SYN, el cliente espera hasta agotar el tiempo.

```mermaid
sequenceDiagram
    participant C as Tu navegador
    participant S as Servidor IIS
    C->>S: SYN (quiero conectarme, mi numeración empieza en 100)
    S->>C: SYN-ACK (va, recibí tu 100, mi numeración empieza en 300)
    C->>S: ACK (recibí tu 300)
    Note over C,S: Conexión abierta, ya pueden viajar datos
```

> **Definición para entrevista: ¿qué es el three-way handshake?**
> Son los **tres mensajes con los que TCP abre una conexión**: el cliente manda **SYN** (sincronizar), el servidor responde **SYN-ACK** (sincronizo y confirmo) y el cliente responde **ACK** (confirmo). Al terminar, los dos lados saben que el otro está vivo y acordaron cómo numerar los datos.

**Consecuencia práctica:** abrir una conexión cuesta **un viaje de ida y vuelta** completo antes de mandar el primer dato. Si el servidor está lejos (100 ms de ida y vuelta), eso son 100 ms perdidos en cada conexión nueva. Por eso los navegadores reutilizan conexiones, y por eso en .NET se recomienda **reutilizar un solo `HttpClient`** en vez de crear uno por petición (lo verás en ASP.NET Core).

Para cerrar, TCP usa otro intercambio (FIN y ACK). Después del cierre, la conexión queda un rato en estado `TIME_WAIT`, el que viste en `netstat`.

### UDP: rápido y sin garantías

> **Definición para entrevista: ¿qué es UDP?**
> **UDP** (*User Datagram Protocol*) trae **menos mecanismos incorporados** que TCP: manda cada mensaje **sin abrir conexión, sin numerar, sin confirmar y sin reenviar**. Un mensaje puede perderse, duplicarse o llegar desordenado, y si eso importa, **la aplicación se encarga**. Es más ligero, pero que resulte más rápido **depende del caso**. Se usa cuando un dato tardío ya no sirve (video, voz) o cuando la aplicación quiere controlar sus propias garantías.

| | TCP | UDP |
| --- | --- | --- |
| Conexión | Sí, con handshake | No |
| Llegan todos | Reenvía lo perdido; si no puede, la conexión falla con error | No reenvía; si importa, lo hace la aplicación |
| En orden | Garantizado | No garantizado |
| Costo | Handshake al inicio y confirmaciones constantes | Menos mecanismos; el rendimiento real depende del caso |
| Analogía | Correo certificado con acuse de recibo | Volantes lanzados desde un avión |
| Se usa en | Web (HTTP 1.1 y 2), correo, bases de datos (Oracle, SQL Server), escritorio remoto | DNS, videollamadas, juegos en línea, transmisiones en vivo |

**¿Por qué una videollamada usa UDP?** Si se pierde un pedazo de imagen de hace medio segundo, reenviarlo no sirve: ese momento ya pasó. Es mejor seguir con el siguiente cuadro. En un pago, en cambio, perder un byte es inaceptable.

**Para el bloque 7 de la ruta:** HTTP/3, la versión más nueva de HTTP, ya no viaja sobre TCP sino sobre **QUIC**, un protocolo construido encima de UDP que implementa sus propias garantías, con un handshake más rápido. Por ahora basta con saber que existe.

### Práctica (5 min)

En `netstat -ano`, busca filas con `UDP`. Fíjate que **no tienen estado** (`ESTABLISHED`, `LISTENING`): UDP no tiene conexiones que vigilar.

## Bloque 6. MAC y la red local (15 min)

### El problema

La IP sirve para cruzar Internet de red en red. Pero dentro de **una** red local (tu casa, el piso de una oficina), los dispositivos están conectados al mismo switch o al mismo Wi-Fi y necesitan una forma de entregarse los datos **directamente**, de un aparato a otro.

### La dirección MAC

> **Definición para entrevista: ¿qué es una dirección MAC?**
> Es el **identificador físico de una tarjeta de red**: **6 bytes** grabados de fábrica, escritos en hexadecimal (`00-1A-2B-3C-4D-5E`). Sirve para entregar datos **dentro de una misma red local**; no cruza routers. La IP dice a qué máquina va el dato en todo Internet; la MAC, a qué aparato se le entrega en el tramo actual.

Otra vez la clase 0.1: 6 bytes son 12 dígitos hexadecimales (2 por byte). Los primeros 3 bytes identifican al fabricante.

**Analogía:** la IP es el domicilio final escrito en la caja; la MAC es **el nombre del siguiente cartero** al que se la entregas. La caja cruza la ciudad pasando de mano en mano: el domicilio final no cambia, pero el "a quién se la entrego ahora" cambia en cada tramo.

### Switch

Un **switch** es el aparato que conecta los dispositivos de una red local por cable. Lee la **MAC de destino** de cada dato y lo manda solo por el cable donde está ese dispositivo. En tu casa, el switch viene dentro del mismo módem que te dio tu proveedor de Internet.

### ARP: de IP a MAC

Si tu laptop quiere mandarle algo a la impresora (`192.168.1.20`), sabe su IP pero no su MAC. Entonces pregunta a toda la red local: *"¿quién tiene la IP 192.168.1.20? Dime tu MAC"*. La impresora responde. Ese protocolo se llama **ARP** (*Address Resolution Protocol*), y la laptop guarda la respuesta en una tabla para no preguntar cada vez.

### Práctica (5 min)

```powershell
ipconfig /all
arp -a
```

En `ipconfig /all`, la "Dirección física" es la MAC de tu tarjeta. En `arp -a` ves la tabla de IPs y MACs que tu laptop ya conoce; busca la IP de tu puerta de enlace (tu router) y su MAC.

### Cierre de la sesión 2: Feynman (10 min)

En voz alta, 2 minutos: **cómo viaja una página web desde el servidor hasta tu laptop sin perderse**. Usa capas, encapsulamiento, paquete, TCP, handshake y MAC. Al glosario: **capa, encapsulamiento, paquete, TCP, UDP, handshake, MAC**.

---

# Sesión 3. Cómo sale tu dato a Internet y regresa

Antes de leer: 5 minutos escribiendo de memoria todo lo de las sesiones 1 y 2.

## Bloque 7. Subred, gateway, NAT y DHCP (25 min)

### Subred y máscara

Cuando tu laptop va a mandar un paquete, lo primero que decide es: **¿el destino está en mi misma red local, o está afuera?** Si está en la misma red, se lo entrega directo (con ARP y MAC). Si está afuera, se lo entrega al router para que lo saque. Para decidirlo usa la **máscara de subred**.

> **Definición para entrevista: ¿qué es una subred y su máscara?**
> Una **subred** es un grupo de IPs que forman una misma red local. La **máscara** dice **cuántos bits del inicio de la IP identifican a la red**; el resto identifica a cada máquina dentro de ella. En notación **CIDR**, `192.168.1.0/24` significa "las IPs cuyos primeros 24 bits son los de 192.168.1": de `192.168.1.0` a `192.168.1.255`.

Con binario se ve claro. La máscara `255.255.255.0` (la que viste en `ipconfig`) son 24 unos seguidos de 8 ceros:

| | Octeto 1 | Octeto 2 | Octeto 3 | Octeto 4 |
| --- | --- | --- | --- | --- |
| Máscara `255.255.255.0` | `11111111` | `11111111` | `11111111` | `00000000` |
| Qué significa | Red | Red | Red | Máquina |

Los bits en 1 son la **parte de red** (igual para todos en la subred); los bits en 0, la **parte de máquina**. Con 8 bits de máquina caben 2⁸ = 256 direcciones, de las que 2 están reservadas (la primera nombra a la red y la última sirve para hablarle a todas a la vez), así que quedan **254 para dispositivos**.

**Ejemplo:** tu laptop es `192.168.1.10/24`.
- ¿`192.168.1.20` está en tu red? Los primeros 3 octetos coinciden → **sí**, se entrega directo.
- ¿`192.168.2.5`? El tercer octeto es distinto → **no**, va al router.
- ¿`142.250.190.14` (un servidor de Google)? **No**, va al router.

### Router y puerta de enlace

> **Definición para entrevista: ¿qué es un router y qué es el gateway?**
> Un **router** es un aparato que **conecta redes distintas** y decide por dónde mandar cada paquete para acercarlo a su destino. La **puerta de enlace predeterminada** (*default gateway*) es la IP del router de tu red local: **a donde tu máquina manda todo lo que no es de su propia red**.

Internet funciona **salto por salto**: tu router no conoce el camino completo hasta Google; solo sabe a qué otro router pasarle el paquete para acercarlo. El siguiente hace lo mismo, y así, en unos 10 a 20 **saltos** (*hops*), el paquete llega.

Para que un paquete perdido no dé vueltas para siempre, cada paquete IP lleva un contador llamado **TTL** (*Time To Live*): empieza en un número (64 o 128) y **cada router le resta 1**. Si llega a 0, el router lo tira y le avisa al origen. Ese aviso es justo lo que usa `tracert`, como verás en la práctica.

### NAT

Tu laptop tiene IP privada (`192.168.1.10`), y las privadas no pueden salir a Internet. ¿Cómo navegas, entonces?

> **Definición para entrevista: ¿qué es NAT?**
> **NAT** (*Network Address Translation*) es lo que hace tu router para que muchos dispositivos con IP privada compartan **una sola IP pública**. Al salir un paquete, el router **cambia la IP y el puerto de origen** por su IP pública y un puerto suyo, y anota el cambio en una tabla. Cuando llega la respuesta, consulta la tabla y se la regresa al dispositivo correcto.

| Paso | Origen del paquete | Destino |
| --- | --- | --- |
| Tu laptop envía | `192.168.1.10 : 51000` | Google `: 443` |
| El router lo traduce y anota | `IP pública del router : 62001` | Google `: 443` |
| Google responde | Google `: 443` | `IP pública : 62001` |
| El router consulta su tabla y entrega | Google `: 443` | `192.168.1.10 : 51000` |

**Consecuencia importante (pregunta 6 del examen previo):** el router solo deja entrar respuestas a conexiones que **alguien de adentro abrió**. Si alguien de Internet intenta conectarse a tu IP pública sin que tú hayas empezado, el router no tiene en su tabla a quién entregárselo y lo tira. Por eso nadie puede entrar directo a tu laptop, y por eso, para publicar un servidor desde casa, hay que configurar a mano el **reenvío de puertos** (*port forwarding*).

**Por eso OAuth usa `127.0.0.1` en una app de escritorio:** Google no podría llegar a tu laptop desde Internet, pero tu **navegador** sí puede llegar a `127.0.0.1`, porque está en la misma máquina.

### DHCP

¿Quién le dio a tu laptop su IP, su máscara y su gateway? Nadie los escribió a mano.

> **Definición para entrevista: ¿qué es DHCP?**
> **DHCP** (*Dynamic Host Configuration Protocol*) es el protocolo con el que un dispositivo, al conectarse a una red, **recibe automáticamente** su IP, su máscara, su puerta de enlace y los servidores DNS que debe usar. En una casa, el servidor DHCP es el router.

Las IPs de DHCP se **prestan** por un tiempo (*lease*) y pueden cambiar. Los **servidores**, en cambio, suelen tener **IP fija** (configurada a mano), porque los clientes necesitan encontrarlos siempre en la misma dirección.

### Firewall y proxy

> **Definición para entrevista: ¿qué es un firewall?**
> Es un **filtro** que permite o bloquea conexiones según reglas de **IP, puerto, protocolo o dirección** (entrante o saliente). Puede ser un programa en la máquina (el Firewall de Windows) o un aparato en la red.

En un servidor de DiSí, el firewall deja entrar el puerto 443 desde Internet, pero el 1521 (Oracle) solo desde los servidores de las apps. Si una app no puede conectarse a algo, el firewall es de los primeros sospechosos.

Un **proxy** es un intermediario que hace las peticiones **en tu nombre**: tu máquina se conecta al proxy y el proxy se conecta al destino. Las empresas lo usan para filtrar y registrar la navegación. (El entorno en la nube donde Claude trabaja con tu repo sale a Internet por un proxy, y por eso algunos sitios le quedan bloqueados.) Su pariente, el **proxy inverso**, se pone **frente a los servidores** en vez de frente a los clientes; lo verás en el bloque 5 de la ruta, con IIS y los balanceadores.

### Latencia y ancho de banda

| | Qué mide | Analogía | Unidad |
| --- | --- | --- | --- |
| **Latencia** | Cuánto **tarda** un dato en llegar | Cuánto tarda un coche en llegar a Querétaro | Milisegundos (ms) |
| **Ancho de banda** | Cuántos datos **caben** por segundo | Cuántos carriles tiene la carretera | Megabits por segundo (Mbps) |

Más carriles no hacen que el coche llegue antes. Por eso una conexión de 500 Mbps a un servidor en otro continente puede sentirse lenta: con muchas idas y vueltas (handshakes, peticiones pequeñas), **manda la latencia**. Ojo: el ancho de banda se mide en **bits** (Mbps), no en bytes; 100 Mbps son 12.5 MB por segundo.

### Práctica (10 min)

```powershell
tracert google.com
```

`tracert` (*trace route*) muestra los routers por los que pasa tu paquete. Truco: manda paquetes con **TTL 1, luego 2, luego 3…**. El paquete con TTL 1 muere en el primer router, que avisa; el de TTL 2 muere en el segundo; y así va dibujando el camino. Cada línea es un salto, con 3 mediciones de tiempo.

- La **primera** línea es tu router (tu puerta de enlace).
- Las líneas con `*` son routers que no responden a esos avisos; no es un error.
- Fíjate dónde **sube** el tiempo de golpe: suele ser el salto donde el paquete cambia de ciudad o de país.

Y con lo que sabes de `ping`: si `ping` a un servidor falla, **no** significa que el servidor esté caído. Muchos servidores bloquean `ping` con su firewall. Para saber si un servicio está vivo, prueba su puerto: `Test-NetConnection servidor -Port 443`.

### Pausa de recuperación (5 min)

Escribe de memoria: qué decide la máscara, qué es el gateway, cómo hace NAT para que salga tu laptop y por qué no pueden entrar, qué te da DHCP, latencia vs. ancho de banda.

## Bloque 8. DNS (20 min)

### El problema

Las máquinas se encuentran por IP, pero las personas recordamos nombres. Nadie escribe `142.250.190.14` para buscar en Google. Además, las IPs cambian (un servidor se mueve de proveedor), y los nombres deben seguir funcionando.

> **Definición para entrevista: ¿qué es DNS?**
> **DNS** (*Domain Name System*) es el sistema que **traduce nombres de dominio a direcciones IP**. Es una base de datos **distribuida y jerárquica**: ningún servidor sabe todos los nombres; cada nivel sabe a quién preguntarle el siguiente. Funciona normalmente sobre **UDP, puerto 53**.
>
> *Ejemplo:* tu navegador pregunta "¿qué IP tiene `google.com`?" y el DNS responde `142.250.190.14`.

**Analogía:** la **agenda de contactos** de tu celular. Tú buscas "Mamá" y el celular marca el número. Si tu mamá cambia de número, actualizas la agenda y sigues buscando "Mamá".

### Cómo se lee un nombre de dominio

Se lee **de derecha a izquierda**, de lo general a lo particular:

`portal.ejemplo.com.mx`

| Parte | Nombre | Quién la administra |
| --- | --- | --- |
| (punto invisible al final) | Raíz | 13 grupos de servidores raíz en el mundo |
| `mx` | Dominio de nivel superior (TLD) | México (NIC México) |
| `com.mx` | Segundo nivel | NIC México |
| `ejemplo.com.mx` | El dominio de la empresa | La empresa que lo compró |
| `portal` | Subdominio | La empresa decide cuántos crea |

### La resolución completa

Cuando escribes `portal.ejemplo.com.mx`, la IP se busca en este orden, y se detiene en cuanto alguien la sabe:

1. **Caché del navegador:** ¿ya la buscó hace poco?
2. **Caché del sistema operativo** y el archivo **`hosts`** (`C:\Windows\System32\drivers\etc\hosts`), una lista de nombres e IPs escrita a mano que Windows revisa antes de preguntar a nadie.
3. **El resolvedor:** el servidor DNS que te dio DHCP (el de tu proveedor de Internet, o uno público como `8.8.8.8` de Google o `1.1.1.1` de Cloudflare). Si no la tiene en caché, hace el recorrido por ti:
4. Le pregunta a un **servidor raíz**: "¿`portal.ejemplo.com.mx`?" → "No sé, pero pregúntale a los servidores de `.mx`".
5. Le pregunta a los de **`.mx`** → "Pregúntale a los servidores de `ejemplo.com.mx`".
6. Le pregunta al **servidor autoritativo** de `ejemplo.com.mx` (el que tiene la información oficial del dominio) → "La IP es tal".
7. El resolvedor te la entrega y **guarda la respuesta en caché** el tiempo que indique su **TTL** (aquí, cuántos segundos puede guardarse la respuesta antes de volver a preguntar).

Por el caché, cuando una empresa cambia la IP de su dominio, el cambio tarda en llegar a todos: algunos siguen usando la IP vieja hasta que vence su TTL. A eso se le llama **propagación DNS**.

### Tipos de registro

El servidor autoritativo guarda **registros**, cada uno de un tipo:

| Registro | Qué guarda | Ejemplo de uso |
| --- | --- | --- |
| **A** | La IPv4 del nombre | `portal` → `203.0.113.10` |
| **AAAA** | La IPv6 del nombre | Lo mismo, en IPv6 |
| **CNAME** | Un **alias**: "este nombre es otro nombre" | `www` → `portal.ejemplo.com.mx` |
| **MX** | Qué servidores reciben el **correo** del dominio | Correo de Microsoft 365 o Google |
| **TXT** | Texto libre, usado para **verificaciones** | Demostrar que eres dueño del dominio ante Google o Microsoft |
| **NS** | Qué servidores son los autoritativos del dominio | La delegación de los pasos 5 y 6 |

**Ancla en DiSí:** cuando se publica una landing o un sitio nuevo con su propio subdominio, alguien crea un registro **A** o **CNAME** que apunta al servidor, y en IIS se agrega el **binding** con ese nombre de host. Las dos piezas se necesitan: el DNS lleva al cliente al servidor correcto, y el binding le dice a IIS qué sitio atiende ese nombre.

### Práctica (10 min)

```powershell
nslookup google.com
Resolve-DnsName google.com -Type MX
ipconfig /displaydns
Get-Content C:\Windows\System32\drivers\etc\hosts
```

1. `nslookup` te dice **qué servidor DNS respondió** (tu resolvedor) y la IP. "Respuesta no autoritativa" significa que respondió un **resolvedor sin autoridad sobre ese nombre** (no es el servidor oficial del dominio). Pudo haberle preguntado al autoritativo en ese momento o haber usado su caché; el mensaje no dice cuál de las dos.
2. `Resolve-DnsName` con `-Type MX` muestra los servidores de correo de Google. Prueba también `-Type TXT`.
3. `ipconfig /displaydns` muestra el caché DNS de tu Windows: todo lo que has visitado recientemente, con su TTL restante.
4. El archivo `hosts` probablemente solo tiene comentarios (líneas con `#`). Los desarrolladores lo usan para apuntar un nombre a `127.0.0.1` y probar un sitio en local con su nombre real.

## Bloque 9. El viaje completo, hasta TCP (15 min)

Ya tienes todas las piezas. Esta es la primera mitad de la respuesta a *"¿Qué pasa cuando escribes una URL y presionas Enter?"*, para el caso más común: **HTTPS sobre TCP** (HTTP/1.1 o HTTP/2). Escribes `https://portal.ejemplo.com.mx` en tu laptop de casa:

| # | Qué pasa | Capa | Bloque |
| --- | --- | --- | --- |
| 1 | El navegador lee la dirección: `https` significa puerto **443** | Aplicación | 3 |
| 2 | **DNS** resuelve el nombre: caché del navegador, caché de Windows, `hosts`, resolvedor; si nadie la sabe, raíz → `.mx` → autoritativo. Obtiene el registro **A**: `203.0.113.10` | Aplicación (DNS sobre UDP 53) | 8 |
| 3 | El navegador pide una conexión **TCP** a `203.0.113.10:443`. Windows le asigna un **puerto efímero** (por ejemplo 51000) y genera el **SYN** | Transporte | 3 y 5 |
| 4 | Windows **elige la ruta**: compara con su **máscara**; `203.0.113.10` no está en `192.168.1.0/24`, así que el siguiente salto es la **puerta de enlace** | Internet | 7 |
| 5 | Si no la tiene en su tabla, resuelve con **ARP** la **MAC** del siguiente salto (tu router) y el SYN **sale** por Wi-Fi o cable | Acceso a red | 6 |
| 6 | El router aplica **NAT**: cambia `192.168.1.10:51000` por su IP pública y un puerto suyo, y lo anota | Internet | 7 |
| 7 | El SYN cruza Internet **salto por salto**, de router en router, restando 1 al TTL en cada uno | Internet | 7 |
| 8 | El **firewall** del servidor deja pasar el puerto 443. **HTTP.sys** está escuchando ahí por el **binding** del sitio en IIS y responde **SYN-ACK** | Transporte | 3 y 7 |
| 9 | Tu navegador manda el **ACK**: se completa el handshake y la conexión queda **abierta** (`ESTABLISHED`), identificada por sus 4 datos | Transporte | 3 y 5 |

**La excepción: HTTP/3.** Como viste en el bloque 5, HTTP/3 no usa TCP sino QUIC sobre UDP: los pasos 3, 8 y 9 cambian por el handshake de QUIC, que ya incluye el cifrado. Los pasos de DNS, ruta, MAC, NAT y saltos son iguales.

**Lo que sigue (próximos bloques de la ruta):** por esa conexión se negocia el cifrado **TLS** (nivel 6 del árbol), viaja la petición **HTTP** (nivel 2), IIS se la pasa al proceso de tu aplicación (`w3wp.exe`), y tu aplicación, para armar la respuesta, abre **otra** conexión TCP, ahora como cliente, hacia Oracle en el puerto **1521**. La respuesta regresa por el mismo camino, deshaciendo el NAT en tu router.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant D as DNS
    participant R as Router con NAT
    participant S as Servidor con IIS
    N->>D: ¿Qué IP tiene portal.ejemplo.com.mx?
    D->>N: 203.0.113.10 (registro A)
    N->>R: SYN a 203.0.113.10 puerto 443
    R->>S: SYN, ya con la IP pública como origen
    S->>R: SYN-ACK
    R->>N: SYN-ACK, de vuelta a tu IP privada
    N->>S: ACK (pasando por el router)
    Note over N,S: Conexión TCP abierta. Siguen TLS y HTTP
```

### Historia para recordarlo: el viaje de la carta

> Tu navegador quiere mandarle una carta a la empresa "portal.ejemplo.com.mx", pero el cartero solo entiende **domicilios** (**IPs**). Así que primero busca el domicilio en su **libreta** (caché); como no lo tiene, le pregunta a la **operadora** (el **resolvedor DNS**), que pregunta en la **oficina central del mundo** (raíz), luego en la **oficina de México** (`.mx`) y al final en la **recepción de la propia empresa** (el servidor **autoritativo**), que le da el domicilio exacto.
>
> La carta va para el **departamento 443** del edificio (el **puerto**), y en el remitente se anota el **departamento 51000** de tu casa (el **puerto efímero**), para que la respuesta regrese a ti y no a tu hermano que está en Teams.
>
> Antes de mandar la carta de verdad, el navegador escribe una nota corta: *"¿hay alguien?"* (el **SYN** de **TCP**). Como el domicilio no está en tu colonia (**máscara**), esa nota se la da al **portero de tu edificio** (el **router**, tu **puerta de enlace**), al que encuentra por su nombre (**MAC**). El portero tacha tu departamento y pone el domicilio del edificio (**NAT**), anotando en su libreta a quién regresarle la respuesta. La nota pasa de oficina postal en oficina postal (**saltos**), cada una sin conocer el camino completo. Al llegar, el **vigilante** del edificio de la empresa (el **firewall**) la deja pasar al departamento 443, donde la **recepción** (**IIS**, con **HTTP.sys** escuchando) contesta *"sí, aquí estoy, ¿tú me oyes?"* (**SYN-ACK**), y tu navegador responde *"sí, te oigo"* (**ACK**). Es el **three-way handshake**: a partir de ahí, TCP numera cada hoja para que ninguna llegue revuelta ni repetida.

**Cómo usarla:** cuéntala en voz alta sin mirar, y después cuenta la versión técnica de la tabla. Si te trabas en un paso, vuelve a su bloque.

### Diagnóstico de 5 minutos: "la app no abre"

Un usuario te dice que `portal.ejemplo.com.mx` no abre. Probaste por etapas, de abajo hacia arriba en el viaje, y obtuviste uno de estos tres resultados. Para **cada uno**, di en voz alta **qué comprobaste** (qué pasos del viaje sí funcionan) y **qué revisarías después**:

| Caso | Lo que viste |
| --- | --- |
| **A** | `nslookup portal.ejemplo.com.mx` responde que el nombre no existe o no encuentra el servidor |
| **B** | `nslookup` sí da una IP, pero `Test-NetConnection portal.ejemplo.com.mx -Port 443` termina con `TcpTestSucceeded : False` |
| **C** | `Test-NetConnection` da `TcpTestSucceeded : True`, pero en el navegador la página sigue sin abrir |

Las respuestas están al final. La idea que debes llevarte: **cada prueba que pasa descarta una etapa** del viaje, y la falla está en la primera etapa que no pasa.

### Cierre de la sesión 3: Feynman (10 min)

Cuenta en voz alta, en **3 minutos**, los 9 pasos del viaje, sin mirar. Grábate con el celular y escúchate: donde dudes, ahí está tu hueco. Al glosario: **subred, máscara, CIDR, router, gateway, NAT, DHCP, firewall, proxy, DNS, latencia, ancho de banda**.

---

## Ejercicios extra (práctica intercalada)

Mézclalos; no los hagas en orden.

1. ¿Cuántas direcciones para dispositivos caben en una red `/24`? ¿Y en una `/16`?
2. Tu laptop es `10.0.5.20/16`. ¿`10.0.200.3` está en tu misma red? ¿Y `10.1.0.3`?
3. ¿`172.20.1.1` es IP pública o privada? ¿Y `172.32.1.1`?
4. Escribe `255.255.255.0` en binario. ¿Cuántos bits en 1 tiene?
5. Hiciste `ping` a un servidor y no responde. ¿Ya puedes decir que está caído?
6. En `netstat` ves `TCP 192.168.1.10:51834 203.0.113.10:443 ESTABLISHED`. ¿Quién es cliente, quién es servidor y qué protocolo de aplicación es probablemente?
7. ¿Por qué un servidor de base de datos debería tener IP fija y no por DHCP?
8. Cambiaste el registro A de un dominio hace 10 minutos y a algunos usuarios les sigue abriendo el servidor viejo. ¿Por qué?
9. ¿Qué capa de OSI es TCP? ¿Y IP? ¿Y HTTP?
10. Para una transmisión de video en vivo, ¿TCP o UDP? ¿Y para mandar un estado de cuenta? ¿Por qué?

---

## Preguntas de entrevista

Contéstalas en voz alta en menos de 30 segundos cada una. Si la pregunta tiene varias partes, contesta **todas** (es tu patrón a vigilar, ver [[14 Evaluaciones]]).

1. ¿Qué es un protocolo? Da un ejemplo.
2. ¿Qué es una dirección IP y por qué cada número de una IPv4 va de 0 a 255?
3. ¿Para qué sirve un puerto si ya tienes la IP? Menciona tres puertos conocidos.
4. ¿Qué es localhost y para qué lo usas al desarrollar?
5. Explica el modelo de capas TCP/IP y qué es el encapsulamiento.
6. ¿Diferencia entre TCP y UDP? ¿Cuándo usarías cada uno?
7. ¿Qué es el three-way handshake?
8. ¿Diferencia entre IP pública y privada? ¿Qué hace NAT?
9. ¿Qué es DNS y cómo resuelve un nombre? ¿Qué es un registro A y un CNAME?
10. ¿Qué pasa cuando escribes una URL y presionas Enter? (Por ahora, hasta que se abre la conexión TCP.)

---

## Tarjetas de repaso

Formato del plugin Spaced Repetition de Obsidian, mazo `fundamentos/1-redes` y su submazo `…/dudas` ([[13 Plan de memorizacion]]). Las tarjetas de errores están en [[14 Evaluaciones]].

#flashcards/fundamentos/1-redes ¿Qué es un protocolo? (definición de entrevista)::Un conjunto de reglas acordadas sobre cómo se comunican dos partes: qué se dice, en qué orden y en qué formato
#flashcards/fundamentos/1-redes ¿Qué es Internet?::Una red de redes: millones de redes conectadas entre sí que siguen los mismos protocolos
#flashcards/fundamentos/1-redes ¿Qué es el modelo cliente-servidor? (definición de entrevista)::El cliente pide y el servidor espera peticiones y responde; son papeles, no tipos de máquina
#flashcards/fundamentos/1-redes En DiSí, ¿de quién es cliente tu app que corre en IIS?::De Oracle: para el navegador es servidor, para la base de datos es cliente
#flashcards/fundamentos/1-redes ¿Qué es una dirección IP? (definición de entrevista)::El número que identifica a una máquina en una red para que los datos sepan a dónde ir; en IPv4 son 4 bytes
#flashcards/fundamentos/1-redes ¿Por qué cada número de una IPv4 va de 0 a 255?::Cada número es un byte (un octeto de 8 bits); la IPv4 completa son 32 bits
#flashcards/fundamentos/1-redes/dudas ¿Qué es IPv4? (definición de entrevista)::La versión 4 del protocolo IP, la más usada; direcciones de 32 bits (4 bytes) escritas como 4 números de 0 a 255
#flashcards/fundamentos/1-redes/dudas ¿Qué significa el "v4" de IPv4?::Es el número de versión del protocolo IP; su sucesor es IPv6 (la 5 fue un protocolo experimental)
#flashcards/fundamentos/1-redes/dudas ¿Protocolo IPv4 vs. dirección IPv4?::El protocolo son las reglas para mandar datos entre máquinas; la dirección es el número de 4 bytes que sigue esas reglas
#flashcards/fundamentos/1-redes ¿Cuántos bits tiene una IPv6 y cómo se escribe?::128 bits (16 bytes), en hexadecimal, 8 grupos de 4 dígitos
#flashcards/fundamentos/1-redes ¿Cuáles son los 3 rangos de IP privada?::10.x.x.x · 172.16 a 172.31.x.x · 192.168.x.x
#flashcards/fundamentos/1-redes ¿IP pública vs. privada? (definición de entrevista)::La privada solo existe dentro de una red local y se repite en otras; la pública es única en Internet y la comparte el router
#flashcards/fundamentos/1-redes ¿Qué es localhost? (definición de entrevista)::El nombre de la propia máquina, IP 127.0.0.1 (loopback); lo que se manda ahí nunca sale a la red
#flashcards/fundamentos/1-redes ¿Qué es un puerto? (definición de entrevista)::Un número de 0 a 65,535 que identifica a qué programa de la máquina va un dato; la IP lleva a la máquina y el puerto al programa
#flashcards/fundamentos/1-redes ¿Por qué los puertos llegan hasta 65,535?::Se guardan en 16 bits: 2¹⁶ = 65,536 combinaciones
#flashcards/fundamentos/1-redes Puertos de HTTP, HTTPS y DNS::80, 443 y 53
#flashcards/fundamentos/1-redes Puerto de Oracle::1521
#flashcards/fundamentos/1-redes ¿Qué es un puerto efímero?::El puerto temporal y alto que el sistema operativo le asigna al cliente para que le regrese la respuesta
#flashcards/fundamentos/1-redes ¿Qué 4 datos identifican una conexión TCP?::IP de origen, puerto de origen, IP de destino y puerto de destino
#flashcards/fundamentos/1-redes ¿Qué es un binding de IIS?::La combinación de IP, puerto y nombre de host en la que escucha un sitio; se configura en el Administrador de IIS, no en web.config
#flashcards/fundamentos/1-redes ¿Qué es el modelo de capas? (definición de entrevista)::Dividir la comunicación en capas con un solo problema cada una, que usan a la de abajo y sirven a la de arriba sin conocer su interior
#flashcards/fundamentos/1-redes Las 4 capas de TCP/IP, de arriba hacia abajo::Aplicación, transporte, Internet y acceso a red
#flashcards/fundamentos/1-redes ¿Qué dirección usa cada capa de TCP/IP?::Aplicación: nombres · transporte: puerto · Internet: IP · acceso a red: MAC
#flashcards/fundamentos/1-redes ¿Qué es el encapsulamiento? (definición de entrevista)::Cada capa envuelve los datos de la de arriba con su propio encabezado; el receptor los desenvuelve en orden inverso
#flashcards/fundamentos/1-redes ¿En qué capa de OSI están IP, TCP y HTTP?::IP en la 3, TCP en la 4 y HTTP en la 7
#flashcards/fundamentos/1-redes ¿Qué es un paquete?::Un trozo de datos de hasta unos 1,500 bytes con sus encabezados; cada uno puede tomar un camino distinto
#flashcards/fundamentos/1-redes ¿Qué es TCP? (definición de entrevista)::Protocolo de transporte que entrega un flujo de bytes en orden y sin duplicados: abre conexión, numera, confirma y reenvía; si la red falla demasiado, la conexión se corta con error
#flashcards/fundamentos/1-redes ¿Qué es el three-way handshake? (definición de entrevista)::Los 3 mensajes que abren una conexión TCP: SYN, SYN-ACK y ACK
#flashcards/fundamentos/1-redes ¿Qué es UDP? (definición de entrevista)::Protocolo de transporte con menos mecanismos: sin conexión, no numera, no confirma, no reenvía; si importa, lo hace la aplicación. Más ligero; la velocidad depende del caso
#flashcards/fundamentos/1-redes ¿Qué usa TCP y qué usa UDP?::TCP: web, correo, bases de datos. UDP: DNS, videollamadas, juegos, transmisiones en vivo
#flashcards/fundamentos/1-redes ¿Por qué conviene reutilizar conexiones (y un solo HttpClient)?::Cada conexión nueva paga el handshake: un viaje de ida y vuelta antes del primer dato
#flashcards/fundamentos/1-redes ¿Qué es una dirección MAC? (definición de entrevista)::El identificador físico de una tarjeta de red, 6 bytes en hexadecimal; sirve solo dentro de la red local
#flashcards/fundamentos/1-redes ¿Qué hace ARP?::Pregunta en la red local qué MAC tiene una IP
#flashcards/fundamentos/1-redes ¿Qué es una subred y su máscara? (definición de entrevista)::Un grupo de IPs de una misma red local; la máscara dice cuántos bits del inicio de la IP son la red
#flashcards/fundamentos/1-redes ¿Qué significa 192.168.1.0/24?::Las IPs cuyos primeros 24 bits son 192.168.1: de 192.168.1.0 a 192.168.1.255 (254 para dispositivos)
#flashcards/fundamentos/1-redes ¿Qué es la puerta de enlace predeterminada? (definición de entrevista)::La IP del router de tu red local, a donde tu máquina manda todo lo que no es de su red
#flashcards/fundamentos/1-redes ¿Qué es el TTL de un paquete IP?::Un contador que cada router reduce en 1; al llegar a 0 el paquete se tira. tracert lo usa para dibujar el camino
#flashcards/fundamentos/1-redes ¿Qué es NAT? (definición de entrevista)::El router cambia la IP y el puerto privados de origen por su IP pública y un puerto suyo, y anota el cambio para regresar la respuesta
#flashcards/fundamentos/1-redes ¿Por qué desde Internet no pueden entrar directo a tu laptop?::Por NAT: el router solo deja entrar respuestas a conexiones abiertas desde adentro
#flashcards/fundamentos/1-redes ¿Qué es DHCP? (definición de entrevista)::El protocolo que le da a un dispositivo, al conectarse, su IP, máscara, puerta de enlace y servidores DNS
#flashcards/fundamentos/1-redes ¿Qué es un firewall? (definición de entrevista)::Un filtro que permite o bloquea conexiones por IP, puerto, protocolo o dirección
#flashcards/fundamentos/1-redes ¿Latencia vs. ancho de banda?::Latencia: cuánto tarda un dato en llegar (ms). Ancho de banda: cuántos datos caben por segundo (Mbps)
#flashcards/fundamentos/1-redes ¿Qué es DNS? (definición de entrevista)::El sistema distribuido y jerárquico que traduce nombres de dominio a IPs; normalmente sobre UDP 53
#flashcards/fundamentos/1-redes Orden de búsqueda de una IP en DNS::Caché del navegador, caché de Windows y hosts, resolvedor, raíz, TLD, servidor autoritativo
#flashcards/fundamentos/1-redes ¿Registro A vs. CNAME?::A: el nombre apunta a una IPv4. CNAME: el nombre es alias de otro nombre
#flashcards/fundamentos/1-redes ¿Para qué son los registros MX y TXT?::MX: qué servidores reciben el correo del dominio. TXT: texto libre, sobre todo verificaciones de dueño
#flashcards/fundamentos/1-redes ¿Por qué un cambio de DNS tarda en verse?::Los resolvedores guardan la respuesta en caché hasta que vence su TTL (propagación DNS)
#flashcards/fundamentos/1-redes Si ping no responde, ¿el servidor está caído?::No necesariamente: muchos firewalls bloquean ping. Prueba el puerto con Test-NetConnection
#flashcards/fundamentos/1-redes ¿Qué significa "respuesta no autoritativa" en nslookup?::Que respondió un resolvedor sin autoridad sobre ese nombre; pudo consultar al autoritativo o usar su caché
#flashcards/fundamentos/1-redes "La app no abre": ¿en qué orden pruebas?::DNS (nslookup), luego TCP al puerto (Test-NetConnection -Port 443), luego lo de arriba de TCP (certificado, HTTP, la app). La falla está en la primera etapa que no pasa
#flashcards/fundamentos/1-redes ¿En qué cambia el viaje con HTTP/3?::No usa TCP sino QUIC sobre UDP: cambia el handshake; DNS, ruta, MAC, NAT y saltos son iguales

---

## Respuestas para verificar

Ábrelas solo después de intentarlo.

**Examen previo:** 1) El número que identifica a una máquina en la red (su domicilio); IPv4 son 4 bytes. 2) Porque en una máquina hay muchos programas usando la red; el puerto dice a cuál va el dato. 3) Tu propia máquina, `127.0.0.1`; lo que mandas ahí no sale a la red. 4) Traduce nombres de dominio a IPs. 5) TCP abre conexión y entrega los bytes en orden y sin duplicados, reenviando lo perdido (y si no puede, la conexión falla con error); UDP no abre conexión ni reenvía: tiene menos mecanismos y, si se necesitan garantías, las pone la aplicación. 6) Por NAT: tu laptop tiene IP privada y el router solo deja entrar respuestas a conexiones abiertas desde adentro. 7) Los 9 pasos del bloque 9: DNS resuelve, TCP genera el SYN, Windows elige la ruta (máscara y gateway) y resuelve la MAC, NAT, saltos y se completa el handshake en el puerto 443.

**Extra:** 1) 254 en `/24`; 65,534 en `/16` (2¹⁶ − 2). 2) `10.0.200.3` sí (los primeros 16 bits, `10.0`, coinciden); `10.1.0.3` no (el segundo octeto es distinto). 3) `172.20.1.1` es privada (está entre 172.16 y 172.31); `172.32.1.1` es pública. 4) `11111111.11111111.11111111.00000000`: 24 bits en 1. 5) No: el firewall puede bloquear `ping`. Prueba el puerto del servicio con `Test-NetConnection servidor -Port 443`. 6) Tu laptop (`192.168.1.10`, puerto efímero 51834) es el cliente; `203.0.113.10` en el 443 es el servidor; probablemente HTTPS. 7) Porque los clientes (las apps, en su cadena de conexión) necesitan encontrarlo siempre en la misma dirección; con DHCP podría cambiar. 8) Por el caché: los resolvedores siguen usando la IP vieja hasta que vence el TTL del registro. 9) TCP en la 4, IP en la 3, HTTP en la 7. 10) Video en vivo: UDP, porque reenviar un cuadro viejo no sirve y la rapidez importa más. Estado de cuenta: TCP, porque no se puede perder ni desordenar un solo byte.

**Diagnóstico de 5 minutos:**
- **Caso A, el nombre no resuelve.** Comprobaste que la falla está en la primera etapa, DNS: todavía no hubo ni un SYN. Revisa que el nombre esté bien escrito, el archivo `hosts`, si otros nombres sí resuelven (si ninguno resuelve, el problema es tu resolvedor o tu conexión; si solo ese falla, falta o está mal el registro A o CNAME del dominio).
- **Caso B, resuelve pero TCP al 443 falla.** DNS funciona; la falla está entre tu máquina y el puerto del servidor. Revisa que la IP sea la correcta (una IP vieja por caché o propagación), un firewall o proxy en el camino (el tuyo, el de la red de la empresa o el del servidor), que alguien escuche en ese puerto (el sitio iniciado en IIS y su binding en el 443) y, con `tracert`, hasta qué salto llegas.
- **Caso C, TCP funciona pero la página no abre.** DNS, ruta y transporte están bien: el problema está **arriba de TCP**. Revisa el certificado y el cifrado (TLS, nivel 6), la respuesta HTTP y su código de estado en F12 → Network (nivel 2), y la aplicación: el grupo de aplicaciones detenido, un error al arrancar o que la app no llegue a Oracle en el 1521. Son los próximos bloques de la ruta.

