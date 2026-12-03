# LABORATORIO 3
# Enlaces Internacionales de Internet en Bolivia

**Asignatura:** ETN-1011 — Sistemas de Comunicación II  
**Carrera:** Ingeniería Electrónica  
**Universidad:** Universidad Mayor de San Andrés (UMSA)  
**Estudiante:** Juan L. Ortiz Aliaga  
**Gestión:** 2026

---

## 1. Introducción

Internet es una infraestructura global formada por redes interconectadas que permiten el intercambio de información entre usuarios, instituciones y empresas. La conectividad internacional de Bolivia depende de enlaces terrestres, cables submarinos, operadores de telecomunicaciones y acuerdos de interconexión entre sistemas autónomos.

En este laboratorio se estudian los principales elementos que intervienen en la conectividad internacional de Internet en Bolivia. Se identifican infraestructuras de transporte, sistemas autónomos (ASN), relaciones de enrutamiento BGP, registros DNS y parámetros de latencia.

También se analiza la participación de redes de distribución de contenido (CDN), que permiten acercar determinados servicios y contenidos a los usuarios finales.

## 2. Objetivos

### 2.1. Objetivo general

Analizar la infraestructura de conectividad internacional de Internet en Bolivia mediante la identificación de enlaces, sistemas autónomos, relaciones BGP, consultas DNS y mediciones de latencia.

### 2.2. Objetivos específicos

- Identificar enlaces terrestres y cables submarinos relacionados con la conectividad internacional de Bolivia.
- Reconocer los sistemas autónomos de operadores bolivianos y redes de contenido.
- Examinar relaciones de tránsito y peering mediante información pública de BGP y PeeringDB.
- Consultar registros DNS de dominios bolivianos y analizar sus respuestas.
- Medir la latencia y pérdida de paquetes mediante herramientas de diagnóstico de red.
- Investigar la presencia de redes CDN y su relación con los proveedores de Internet.

## 3. Desarrollo del laboratorio

# Ejercicio 1. Infraestructura internacional de Internet en Bolivia

### 3.1. Identificación de enlaces terrestres

Mediante la observación del mapa de infraestructura de telecomunicaciones se identificaron dos segmentos terrestres relacionados con la conectividad internacional de Bolivia.

| N.º | Recorrido terrestre observado |
|---|---|
| 1 | Puerto Suárez – Santa Cruz – Cochabamba – La Paz – Desaguadero |
| 2 | Tambo Quemado – La Paz – Oruro – Potosí – Tarija – Yacuiba |

Estos recorridos permiten reconocer conexiones terrestres que enlazan diferentes regiones del país con puntos fronterizos y posibles conexiones hacia redes internacionales.

### 3.2. Identificación de cables submarinos

Se identificaron dos sistemas de cable submarino relevantes para la conectividad regional:

| Cable submarino | Océano | Punto de llegada identificado |
|---|---|---|
| PAN-AM (Pan American) | Pacífico | Arica, Chile |
| MONET | Atlántico | Santos, Brasil |

Los cables submarinos constituyen una parte fundamental de la infraestructura internacional de Internet, ya que transportan grandes volúmenes de información entre países y continentes.

### 3.3. Análisis

Bolivia no posee salida directa al mar, por lo que depende de infraestructura terrestre y de conexiones internacionales a través de países vecinos para acceder a los sistemas de cable submarino.

Los mapas permiten identificar recorridos y puntos de conexión, pero no demuestran por sí solos la propiedad de la infraestructura, su capacidad disponible, el operador que la utiliza ni el recorrido exacto de los paquetes de Internet.

# Ejercicio 2. Sistemas autónomos (ASN)

### 3.4. Identificación de sistemas autónomos

Un sistema autónomo (AS) es un conjunto de redes IP administradas por una organización que utiliza una política de enrutamiento común. Cada sistema autónomo se identifica mediante un número denominado ASN (Autonomous System Number).

Se identificaron los siguientes sistemas autónomos:

| Organización o servicio | ASN |
|---|---:|
| ENTEL Bolivia | AS6568 |
| AXS Bolivia | AS26210 |
| COMTECO | AS27839 |
| COTAS | AS25620 |
| TIGO Bolivia | AS27882 |
| Google / YouTube | AS15169 |
| Netflix | AS2906 |
| Meta / Facebook | AS32934 |
| TikTok / ByteDance | AS396986 |

### 3.5. Consulta de información en LACNIC RDAP

Se consultó información de los sistemas autónomos de ENTEL y AXS mediante el servicio RDAP de LACNIC.

| Campo | ENTEL | AXS |
|---|---|---|
| ASN | AS6568 | AS26210 |
| Tipo de asignación | Directa | Directa |
| Fecha de registro | 28/05/1996 | 25/07/2002 |
| Última modificación | 11/08/2016 | 27/07/2021 |
| Representante o titular registrado | Entel S.A. – Entelnet | Edgar del Carpio Oporto |

### 3.6. Identificación de posibles proveedores de tránsito

En la información de vecinos BGP de ENTEL se identificaron los siguientes sistemas autónomos:

| ASN | Organización identificada |
|---|---|
| AS6762 | Telecom Italia Sparkle |
| AS3356 | Lumen Technologies (Level 3) |
| AS12956 | Telxius |
| AS266757 | Satelital Telecomunicaciones S.A.C. |

Estos sistemas autónomos aparecen en la información pública de relaciones de red de ENTEL. Su presencia permite identificar posibles relaciones de conectividad, aunque no demuestra por sí sola los contratos comerciales ni las condiciones del servicio.

# Ejercicio 3. Relaciones BGP y Peering

### 3.7. Consulta de vecinos BGP de ENTEL

Se consultó el sistema autónomo AS6568 en BGP.Tools para identificar sus relaciones con otras redes.

La información consultada mostró:

- Peers: 52.
- Upstreams: 4.
- Downstreams: 20.
- Cone: 31.

Se identificaron dos relaciones de interés:

| Sistema autónomo | Organización | Relación identificada | Clasificación |
|---|---|---|---|
| AS6568 – AS3356 | ENTEL – Lumen | Vecino identificado en la información de tránsito y AS_PATH | Tránsito probable |
| AS6568 – AS267685 | ENTEL – SIRIO TELECOMUNICACIONES S.R.L. | Aparece en la sección Peers de ENTEL | Peering probable |

La clasificación se realiza con base en la información pública observada y no representa una confirmación contractual.

### 3.8. Consulta de PeeringDB

Se consultó la información pública de ENTEL y Google en PeeringDB.

**ENTEL — AS6568**

- Política general de peering: Selective.
- Requisito de múltiples ubicaciones: No.
- Requisito de relación de tráfico: Sí.
- Requisito de contrato: Private only.
- Presencia de peering público identificada en PIT Bolivia, PIT Peru Lima y Equinix São Paulo.

**Google — AS15169**

- Política general de peering: Selective.
- Requisito de múltiples ubicaciones: Preferred.
- Requisito de relación de tráfico: No.
- Requisito de contrato: No necesario.
- Presencia identificada en Equinix São Paulo e IX.br São Paulo.

La información muestra que ENTEL y Google declaran presencia en puntos de intercambio de tráfico. Sin embargo, compartir un mismo IXP no demuestra necesariamente que exista una sesión BGP activa entre ambos sistemas autónomos.

### 3.9. Consulta de RIPEstat

Se seleccionó el prefijo IPv4:

`166.114.16.0/20`

Información observada:

| Parámetro | Resultado |
|---|---|
| Prefijo | 166.114.16.0/20 |
| ASN de origen | AS6568 |
| Organización | Empresa Nacional de Telecomunicaciones S.A. |
| RIR | LACNIC |
| País registrado | Bolivia (BO) |
| Estado | ALLOCATED |
| Fecha de registro | 14/12/1993 |
| Visibilidad observada | 100 % de 322 RIS full peers |

El prefijo aparece anunciado por AS6568, correspondiente a ENTEL Bolivia.

### 3.10. Análisis del AS_PATH mediante BGPlay

Mediante BGPlay de RIPEstat se identificó la siguiente secuencia:

`216285 8280 3356 6568`

Esta secuencia corresponde al AS_PATH observado para el anuncio del prefijo `166.114.16.0/20`.

La secuencia muestra los sistemas autónomos por los que se propaga el anuncio BGP hasta llegar a su origen, AS6568, correspondiente a ENTEL Bolivia. Entre los ASN observados se encuentra AS3356, perteneciente a Lumen Technologies (Level 3).

El AS_PATH representa la ruta de propagación del anuncio BGP y no necesariamente el recorrido físico que siguen los paquetes de datos.

### 3.11. Observación sobre las relaciones BGP

La identificación de vecinos BGP permite reconocer relaciones de enrutamiento entre sistemas autónomos. Sin embargo, estos datos no permiten confirmar directamente contratos comerciales, propiedad de enlaces físicos ni la ruta exacta seguida por el tráfico.

# Ejercicio 4. DNS y mediciones de latencia

### 3.12. Metodología

Se realizaron consultas DNS desde una computadora conectada a la red de Sirio Telecomunicaciones.

Servidor DNS utilizado:

| Parámetro | Resultado |
|---|---|
| Servidor | ns1.sirio.com.bo |
| Dirección IPv4 | 160.20.225.14 |
| Proveedor | Sirio Telecomunicaciones |

Se consultaron los registros A, NS y MX de cuatro dominios. Para los dominios seleccionados también se consultaron registros AAAA, SOA y TXT.

Posteriormente se realizaron pruebas de conectividad mediante el comando `ping`, utilizando cinco paquetes por destino.

### 3.13. Consultas DNS de impuestos.bo

Las consultas A, NS y MX de `impuestos.bo` realizadas mediante el DNS de Sirio devolvieron el resultado:

`Non-existent domain`

Se realizaron consultas adicionales utilizando DNS públicos:

| Servidor DNS | Dirección | Resultado |
|---|---|---|
| Sirio | 160.20.225.14 | Non-existent domain |
| Cloudflare | 1.1.1.1 | DNS request timed out |
| Google | 8.8.8.8 | Non-existent domain |

La respuesta de Cloudflare fue un tiempo de espera agotado, por lo que no se considera una respuesta NXDOMAIN.

La coincidencia entre Sirio y Google indica que ambos resolvers informaron que el dominio no existe en DNS durante las pruebas realizadas.

### 3.14. Consultas DNS de umsa.bo

**Registro A**

| Parámetro | Resultado |
|---|---|
| Dominio | umsa.bo |
| Dirección IPv4 | 200.7.161.56 |

**Registros NS**

| Servidor de nombres |
|---|
| marte.umsa.bo |
| jupiter.umsa.bo |

**Registros MX**

| Prioridad | Servidor de correo |
|---:|---|
| 1 | aspmx.l.google.com |
| 5 | alt1.aspmx.l.google.com |
| 5 | alt2.aspmx.l.google.com |
| 10 | alt3.aspmx.l.google.com |
| 10 | alt4.aspmx.l.google.com |

**Registro AAAA**

`2801:104:dc:a161::a56`

**Registro SOA**

| Parámetro | Resultado |
|---|---|
| Servidor primario | marte.umsa.bo |
| Correo administrativo | admdns.umsa.bo |
| Serial | 2022032371 |
| Refresh | 3600 segundos |
| Retry | 1800 segundos |
| Expire | 604800 segundos |
| TTL predeterminado | 86400 segundos |

**Registros TXT**

Se identificaron cuatro registros TXT relacionados con:

- Verificación de dominio de Google.
- Política SPF para correo electrónico.
- Verificación de dominio de GlobalSign.
- Una segunda verificación de Google.

La política SPF observada fue:

`v=spf1 a mx ip4:200.7.160.201 include:spf.mandrillapp.com include:_spf.google.com -all`

La política SPF permite especificar qué servidores están autorizados para enviar correo electrónico en nombre del dominio.

### 3.15. Consultas DNS de entel.bo

**Registro A**

La consulta no mostró una dirección IPv4 para el dominio raíz `entel.bo`.

**Registros NS**

| Servidor de nombres |
|---|
| ns.entelnet.bo |
| ns2.entelnet.bo |

**Registro MX**

| Prioridad | Servidor de correo |
|---:|---|
| 0 | entel-bo.mail.protection.outlook.com |

**Registro AAAA**

La consulta no mostró una dirección IPv6 para el dominio raíz.

**Registro SOA**

| Parámetro | Resultado |
|---|---|
| Servidor primario | ns.entelnet.bo |
| Correo administrativo | root.entel.bo |
| Serial | 2016101665 |
| Refresh | 3600 segundos |
| Retry | 600 segundos |
| Expire | 604800 segundos |
| TTL predeterminado | 10800 segundos |

**Registro TXT**

`v=spf1 include:spf.protection.outlook.com -all`

Este registro muestra una política SPF que incluye la infraestructura de protección de correo de Microsoft.

### 3.16. Comprobación del subdominio www.entel.bo

Aunque el dominio raíz `entel.bo` no mostró un registro A, se consultó el subdominio `www.entel.bo`.

| Parámetro | Resultado |
|---|---|
| Dominio | www.entel.bo |
| Dirección IPv4 | 190.129.60.166 |
| Registro AAAA | Sin dirección IPv6 mostrada |

El subdominio permitió realizar una prueba de conectividad mediante ping.

### 3.17. Consultas DNS de farmacorp.com

**Registro A**

| Parámetro | Resultado |
|---|---|
| Dominio | farmacorp.com |
| Dirección IPv4 | 23.227.38.65 |

**Registros NS**

| Servidor de nombres |
|---|
| ns1-09.azure-dns.com |
| ns2-09.azure-dns.net |
| ns3-09.azure-dns.org |
| ns4-09.azure-dns.info |

**Registro MX**

| Prioridad | Servidor de correo |
|---:|---|
| 0 | farmacorp-com.mail.protection.outlook.com |

La información DNS muestra el uso de servidores de nombres de Azure DNS y un servidor de correo asociado a la infraestructura de Microsoft.

### 3.18. Comparación de TTL DNS

Mediante PowerShell y el comando `Resolve-DnsName` se obtuvieron los siguientes valores:

| Dominio | Tipo de registro | TTL observado | Dirección IPv4 |
|---|---|---:|---|
| umsa.bo | A | 2921 segundos | 200.7.161.56 |
| farmacorp.com | A | 2652 segundos | 23.227.38.65 |

El TTL (Time To Live) indica durante cuánto tiempo puede conservarse una respuesta DNS en caché antes de necesitar una nueva consulta. Los valores observados pueden variar con el tiempo.

### 3.19. Mediciones de latencia

Se realizaron pruebas de ping utilizando cinco paquetes de 32 bytes desde la conexión de Sirio Telecomunicaciones.

**Resultados obtenidos**

| Dominio | Dirección IP | Paquetes enviados | Recibidos | Pérdida | RTT mínimo | RTT máximo | RTT medio |
|---|---|---:|---:|---:|---:|---:|---:|
| umsa.bo | 200.7.161.56 | 5 | 5 | 0 % | 5 ms | 28 ms | 21 ms |
| www.entel.bo | 190.129.60.166 | 5 | 5 | 0 % | 10 ms | 28 ms | 14 ms |
| farmacorp.com | 23.227.38.65 | 5 | 5 | 0 % | 59 ms | 130 ms | 84 ms |

**Resultado de entel.bo:** La prueba de ping al dominio raíz no pudo realizarse porque el nombre de host no se resolvió. Se utilizó `www.entel.bo` para comprobar el servicio web mediante su dirección IPv4.

### 3.20. Análisis de las mediciones

Los resultados muestran diferencias de latencia entre los destinos consultados.

- `umsa.bo` presentó una latencia media de 21 ms y no registró pérdida de paquetes.
- `www.entel.bo` presentó una latencia media de 14 ms y tampoco registró pérdida.
- `farmacorp.com` presentó una latencia media de 84 ms, con una diferencia considerable entre el tiempo mínimo y máximo.

Estas diferencias pueden estar relacionadas con las rutas de enrutamiento, la ubicación de los servidores, la utilización de CDN, los puntos de interconexión y las condiciones de la red durante las pruebas.

Las mediciones de ping representan tiempos de respuesta ICMP y no necesariamente reflejan el tiempo de carga de una página web.

### 3.21. ¿El DNS permite identificar el país donde está alojado un servidor?

No. Las consultas DNS permiten obtener direcciones IP y otros registros asociados a un dominio, pero no determinan directamente la ubicación física del servidor.

Para investigar la ubicación se pueden utilizar bases de datos de geolocalización IP y registros de los operadores. Sin embargo, estos datos son aproximados y pueden verse afectados por el uso de CDN, proxies, balanceadores de carga y direcciones anycast.

---

# Ejercicio 5. CDN y redes de distribución de contenido

**Estado: pendiente de desarrollo.**

En este apartado se analizarán las redes de distribución de contenido y su relación con los proveedores de Internet en Bolivia.

Se investigarán las plataformas Netflix, YouTube, TikTok y Facebook, así como las redes Cloudflare, Fastly y Akamai.

Se diferenciará entre presencia en un punto de intercambio de tráfico, relación BGP observada y existencia de cachés locales confirmadas mediante fuentes específicas.

Los resultados, tablas y conclusiones de este ejercicio se incorporarán una vez finalizada la investigación.

---

## 4. Observaciones generales

1. La conectividad internacional de Bolivia depende de infraestructura terrestre y de conexiones con sistemas de cable submarino ubicados en países vecinos.
2. Los sistemas autónomos permiten identificar las redes que participan en el intercambio de rutas de Internet.
3. Las relaciones BGP y la presencia en IXP proporcionan información sobre interconexión, pero no demuestran por sí solas contratos comerciales ni recorridos físicos.
4. Las consultas DNS permiten analizar la configuración de los dominios, mientras que las pruebas de ping permiten observar tiempos de respuesta y pérdida de paquetes.
5. La presencia de una dirección IP o de una red CDN no permite determinar por sí sola la ubicación física de un servidor o una caché.

## 5. Conclusiones

**Pendientes de completar después del ejercicio 5.**

## 6. Fuentes de consulta

- [ATT Bolivia](https://www.att.gob.bo/)
- [LACNIC](https://www.lacnic.net/)
- [LACNIC RDAP](https://rdap.lacnic.net/rdap/)
- [BGP.Tools](https://bgp.tools/)
- [PeeringDB](https://www.peeringdb.com/)
- [RIPEstat](https://stat.ripe.net/)
- [RIPE NCC BGPlay](https://stat.ripe.net/widget/bgplay)
- [Cloudflare DNS](https://1.1.1.1/)
- [Google Public DNS](https://dns.google/)
- [Microsoft Learn — Resolve-DnsName](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)

---

**Nota:** Los resultados corresponden a las consultas y mediciones realizadas desde la conexión de Sirio Telecomunicaciones. Los valores de DNS y latencia pueden variar según el momento de la consulta, el servidor utilizado y las condiciones de la red.
