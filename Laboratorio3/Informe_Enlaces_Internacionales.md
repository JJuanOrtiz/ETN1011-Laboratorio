# LABORATORIO 3
# ENLACES INTERNACIONALES DE INTERNET EN BOLIVIA

**Asignatura:** ETN-1011 — Sistemas de Comunicación II  
**Carrera:** Ingeniería Electrónica  
**Universidad:** Universidad Mayor de San Andrés (UMSA)  
**Estudiante:** Juan L. Ortiz Aliaga  
**Lugar:** La Paz, Bolivia  
**Fecha:** Diciembre de 2026

---

# 1. INTRODUCCIÓN

Internet está formado por redes interconectadas que permiten el intercambio de información a escala mundial. Su funcionamiento depende de infraestructura física, sistemas autónomos (ASN), protocolos de enrutamiento como BGP y mecanismos de distribución de contenido.

En este laboratorio se analiza la conectividad internacional de Bolivia, se identifican operadores y sus relaciones de interconexión, se realizan consultas DNS y pruebas de conectividad, y se investiga la presencia de plataformas digitales y proveedores CDN.

# 2. OBJETIVOS

## 2.1. Objetivo general

Analizar la infraestructura de conectividad internacional de Internet en Bolivia mediante herramientas de consulta de redes, enrutamiento, DNS y distribución de contenido.

## 2.2. Objetivos específicos

- Identificar enlaces terrestres y cables submarinos relacionados con Bolivia.
- Reconocer ASN de operadores nacionales y plataformas digitales.
- Analizar relaciones BGP y puntos de intercambio de tráfico.
- Realizar consultas DNS y pruebas de ping.
- Investigar la presencia de CDN y plataformas digitales en Bolivia.

# 3. DESARROLLO DEL LABORATORIO

## 3.1. EJERCICIO 1 — Infraestructura de conectividad internacional

Mediante el mapa de infraestructura de la ATT se identificaron dos recorridos terrestres:

| N.º | Recorrido observado |
|---|---|
| 1 | Puerto Suárez – Santa Cruz – Cochabamba – La Paz – Desaguadero |
| 2 | Tambo Quemado – La Paz – Oruro – Potosí – Tarija – Yacuiba |

También se identificaron dos sistemas de cables submarinos:

| Cable submarino | Océano | Punto de conexión |
|---|---|---|
| PAN-AM | Pacífico | Arica, Chile |
| MONET | Atlántico | Santos, Brasil |

**Análisis:** Bolivia depende de enlaces terrestres hacia países vecinos para acceder a infraestructuras internacionales y sistemas de cables submarinos. El mapa permite identificar recorridos, pero no demuestra la propiedad, capacidad o utilización de cada enlace por un operador específico.

## 3.2. EJERCICIO 2 — Identificación de sistemas autónomos (ASN)

Un sistema autónomo (AS) es un conjunto de redes IP administradas bajo una política de enrutamiento común. Cada uno se identifica mediante un ASN.

**Operadores nacionales:**

| Organización | ASN |
|---|---:|
| ENTEL | AS6568 |
| AXS | AS26210 |
| COMTECO | AS27839 |
| COTAS | AS25620 |
| TIGO | AS27882 |

**Plataformas digitales:**

| Organización | ASN |
|---|---:|
| Google / YouTube | AS15169 |
| Netflix | AS2906 |
| Meta / Facebook | AS32934 |
| TikTok / ByteDance | AS396986 |

**Información consultada en LACNIC RDAP:**

| Campo | ENTEL | AXS |
|---|---|---|
| ASN | AS6568 | AS26210 |
| Tipo de asignación | Direct allocation | Direct allocation |
| Fecha de registro | 28/05/1996 | 25/07/2002 |
| Última modificación | 11/08/2016 | 27/07/2021 |

**Análisis:** Los ASN permiten identificar las redes autónomas que participan en el enrutamiento global. LACNIC proporciona información sobre el registro y la administración de estos recursos.

## 3.3. EJERCICIO 3 — Análisis de relaciones BGP e interconexión

Se seleccionó ENTEL (AS6568) para analizar sus vecinos BGP mediante BGP.Tools.

| Parámetro | Resultado |
|---|---:|
| Peers | 52 |
| Upstreams | 4 |
| Downstreams | 20 |
| Cone | 31 |

Entre los sistemas autónomos observados se encontraron:

- AS6762 — Telecom Italia Sparkle.
- AS3356 — Lumen (Level 3).
- AS12956 — Telxius.
- AS266757 — Satelital Telecomunicaciones.
- AS267685 — Sirio Telecomunicaciones.

**Relaciones seleccionadas:**

| ASN | Organización | Relación probable |
|---|---|---|
| AS3356 | Lumen (Level 3) | Tránsito |
| AS267685 | Sirio Telecomunicaciones | Peering |

La clasificación se basa en las relaciones observadas públicamente y no confirma contratos comerciales.

### Consulta en PeeringDB

La información de ENTEL presentó los siguientes datos:

| Parámetro | Resultado |
|---|---|
| Organización | Entel S.A. – EntelNet |
| ASN | AS6568 |
| Tráfico declarado | 1–5 Tbps |
| Política general | Selective |
| Protocolos | IPv4 e IPv6 |

**Puntos de intercambio identificados:**

| IXP | Ubicación | Capacidad declarada |
|---|---|---:|
| Equinix São Paulo | Brasil | 100 Gbps |
| PIT Peru Lima | Perú | 200 Gbps |
| PIT Bolivia | Bolivia | 20 Gbps |

La presencia de ENTEL y Google en puntos de intercambio no demuestra necesariamente una sesión BGP directa entre ambos.

### Consulta en RIPEstat

Se analizó el prefijo `166.114.16.0/20`.

| Parámetro | Resultado |
|---|---|
| ASN de origen | AS6568 |
| Organización | ENTEL |
| RIR | LACNIC |
| País | Bolivia |
| Estado | ALLOCATED |
| Visibilidad | 100 % de 322 RIS full peers |

En BGPlay se observó el siguiente AS_PATH:

`216285 8280 3356 6568`

La secuencia muestra la propagación de una ruta BGP hacia el sistema autónomo de origen AS6568. No representa necesariamente el recorrido físico de los paquetes.

**Conclusión:** Las herramientas permitieron identificar relaciones BGP, políticas de peering, puntos de intercambio y prefijos anunciados por ENTEL.

## 3.4. EJERCICIO 4 — Consultas DNS y pruebas de conectividad

Las mediciones se realizaron mediante la conexión de Sirio Telecomunicaciones.

| Parámetro | Resultado |
|---|---|
| Servidor DNS | ns1.sirio.com.bo |
| Dirección IP | 160.20.225.14 |
| Herramientas | nslookup, Resolve-DnsName y ping |

### Resultados de consultas DNS

| Dominio | Resultado principal |
|---|---|
| impuestos.bo | Dominio inexistente según Sirio y Google DNS; Cloudflare presentó tiempo de espera agotado |
| umsa.bo | A: 200.7.161.56; AAAA: 2801:104:dc:a161::a56 |
| entel.bo | No se obtuvo dirección IPv4 en la consulta realizada |
| www.entel.bo | A: 190.129.60.166 |
| farmacorp.com | A: 23.227.38.65 |

Para `umsa.bo` también se identificaron servidores NS (`marte.umsa.bo` y `jupiter.umsa.bo`), registros MX de Google y registros TXT de verificación y configuración SPF.

Para `entel.bo` se identificaron servidores NS (`ns.entelnet.bo` y `ns2.entelnet.bo`) y un servidor MX de Microsoft.

### Resultados de ping

Se realizaron pruebas con cinco paquetes por destino.

| Dominio | IP | Enviados | Recibidos | Pérdida | Promedio |
|---|---|---:|---:|---:|---:|
| umsa.bo | 200.7.161.56 | 5 | 5 | 0 % | 21 ms |
| www.entel.bo | 190.129.60.166 | 5 | 5 | 0 % | 14 ms |
| farmacorp.com | 23.227.38.65 | 5 | 5 | 0 % | 84 ms |
| entel.bo | No obtenida | — | — | — | No medido |
| impuestos.bo | No resuelto | — | — | — | No medido |

**Análisis:** Los dominios UMSA, www.entel.bo y Farmacorp respondieron sin pérdida de paquetes. El menor tiempo promedio fue el de `www.entel.bo`, con 14 ms, mientras que `farmacorp.com` presentó 84 ms.

El dominio principal `entel.bo` no presentó una dirección IPv4 en la consulta realizada, pero su subdominio `www.entel.bo` sí resolvió correctamente. Esto demuestra que un dominio y su subdominio pueden tener configuraciones DNS diferentes.

El TTL DNS indica el tiempo de almacenamiento en caché de un registro, mientras que el TTL IP limita la cantidad de saltos que puede realizar un paquete.

**Conclusión:** Las consultas DNS permitieron identificar registros de los dominios y las pruebas de ping mostraron diferencias en los tiempos de respuesta y la conectividad.

## 3.5. EJERCICIO 5 — Plataformas digitales y redes CDN

Se investigó la presencia de plataformas digitales y proveedores de distribución de contenido en las redes de ENTEL (AS6568) y Sirio (AS267685).

### Plataformas digitales

| Plataforma | ENTEL | Sirio |
|---|---|---|
| Netflix | Caché no verificable | No verificable |
| YouTube / Google | Caché no verificable | No verificable |
| TikTok | No verificable | No verificable |
| Facebook / Meta | Aparece en un listado de redes relacionadas con Meta, pero sin confirmación de caché local | No verificable |

La información pública consultada no permite confirmar que estas plataformas tengan cachés instaladas dentro de las redes de ENTEL o Sirio.

### Proveedores CDN

| Proveedor | ASN de referencia | Característica |
|---|---:|---|
| Cloudflare | AS13335 | CDN global, caché y seguridad web |
| Fastly | AS54113 | Distribución de contenido mediante infraestructura de borde |
| Akamai | AS20940 y AS16625 | Red distribuida para acelerar contenido y aplicaciones |

### Análisis

La presencia de un proveedor CDN en un ASN, una dirección IP o un punto de intercambio no demuestra que exista una caché dentro de un ISP específico.

Para confirmar una caché local se necesita documentación del proveedor de contenido, identificación del operador anfitrión, ubicación del nodo y evidencia técnica de que el tráfico se entrega desde esa infraestructura.

**Conclusión:** Bolivia cuenta con infraestructura de distribución de contenido, pero no se encontró evidencia pública suficiente para confirmar cachés específicas de Netflix, Google, TikTok o Meta dentro de ENTEL y Sirio.

# 4. OBSERVACIONES GENERALES

1. Bolivia depende de enlaces terrestres internacionales y conexiones regionales con sistemas de cables submarinos.
2. Los ASN permiten identificar operadores y plataformas dentro del sistema global de enrutamiento.
3. BGP y PeeringDB permiten analizar relaciones entre redes, pero no demuestran por sí solos contratos comerciales o rutas físicas.
4. Las consultas DNS y las pruebas de ping permiten estudiar la resolución de nombres, la latencia y la pérdida de paquetes.
5. La presencia de CDN en Bolivia no significa que todos los operadores tengan cachés propias de las plataformas digitales.

# 5. CONCLUSIONES GENERALES

1. Se identificaron enlaces terrestres y sistemas de cables submarinos relacionados con la conectividad internacional de Bolivia.
2. Se reconocieron los ASN de operadores nacionales y plataformas digitales, comprendiendo su función en el enrutamiento de Internet.
3. El análisis de ENTEL permitió observar vecinos BGP, puntos de intercambio y prefijos anunciados mediante herramientas especializadas.
4. Las pruebas DNS y ping mostraron diferencias en la resolución de dominios y los tiempos de respuesta de los destinos analizados.
5. El estudio de CDN permitió comprender la importancia de distribuir contenido cerca de los usuarios, aunque no se pudo confirmar la instalación de cachés específicas dentro de ENTEL o Sirio.

En conjunto, el laboratorio permitió comprender cómo la infraestructura física, el enrutamiento, la interconexión entre operadores y las redes CDN contribuyen al funcionamiento de Internet en Bolivia.

# 6. FUENTES DE CONSULTA

1. ATT — https://www.att.gob.bo/
2. LACNIC RDAP — https://rdap.lacnic.net/
3. BGP.Tools — https://bgp.tools/
4. PeeringDB — https://www.peeringdb.com/
5. RIPEstat — https://stat.ripe.net/
6. Cloudflare — https://www.cloudflare.com/
7. Fastly — https://www.fastly.com/
8. Akamai — https://www.akamai.com/
9. Netflix Open Connect — https://openconnect.netflix.com/
10. Internet Society Pulse — https://pulse.internetsociety.org/
