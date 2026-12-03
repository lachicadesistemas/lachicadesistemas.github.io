---
layout: post
title: "Alerta urgente de la NSA sobre cifrado: qué cambió en tres días y qué podemos hacer hoy en nuestros servidores"
subtitle: "Del rumor viral sobre RSA-2048 al aviso PP-26-4956 y el comunicado de ocho gigantes tech: medidas concretas en SSH, TLS, VPNs e inventario criptográfico"
share-img: /assets/img/alerta-nsa-pqc.png
date: 2026-12-03 10:30:00 -0300
author: Alexia
categories: [seguridad, sysadmin, noticias]
tags: [criptografia, post-cuantica, nsa, ssh, tls, openssl, wireguard, debian, goldendog, ia, seguridad, sysadmin]
lang: es
---

![Ilustración: Alerta NSA y criptografía post-cuántica — qué hacer hoy](/assets/img/alerta-nsa-pqc.png)

Hace apenas tres días publiqué [*"No, RSA-2048 no está roto"*]({% post_url 2026-11-30-no-rsa-2048-no-esta-roto %}) para bajar la espuma frente a los rumores de fines de noviembre: un comentario sacado de contexto de Scott Aaronson, un tuit sin pruebas de Elon Musk y el malentendido con el lanzamiento del CIRG. En ese momento, con la información pública sobre la mesa, todo lo verificable apuntaba a optimizaciones contra **RSA-1024**, un récord con GPUs sobre **RSA-896** y *preprints* teóricos todavía lejos de la práctica.

Bueno: **en 72 horas el tablero cambió bastante**.

Entre el 1 y el 3 de diciembre aparecieron hechos nuevos que ya no son chismes de X: la **NSA** publicó un aviso formal empujando una transición urgente hacia criptografía post-cuántica, y **ocho de las empresas tecnológicas más grandes del mundo** firmaron un comunicado conjunto respaldándolo tras haber recibido *briefings* privados.

Como me gusta ser honesta con lo que escribo, prefiero publicar esta actualización como artículo aparte antes que retocar el anterior por atrás: **qué se sabía hace tres días sigue siendo cierto sobre los rumores de noviembre, pero hoy tenemos información nueva que nos obliga a pasar de "armar un plan a futuro" a ejecutar controles concretos en equipos que ya tenemos en producción**.

## Qué pasó exactamente (y qué seguimos sin saber)

Separando hechos verificados de especulación, esto es lo que ocurrió esta semana:

1. **El aviso de la NSA (`PP-26-4956`):** la agencia estadounidense publicó [*"Immediate Actions to Push Toward Post-Quantum"*](https://media.defense.gov/2026/Dec/01/2003837944/-1/-1/1/PP-26-4956-DECEMBER-2026-IMMEDIATE-ACTIONS-TO-PUSH-TOWARD-POST-QUANTUM.PDF), dirigido originalmente a operadores de Sistemas de Seguridad Nacional (NSS), pidiendo acelerar ya mismo la migración hacia el perfil **CNSA 2.0** (ML-KEM-1024, ML-DSA-87, AES-256 y SHA-384/512). El documento menciona explícitamente que laboratorios de IA de frontera revelaron *"descubrimientos recientes"* al gobierno de EE.UU. que impactan la seguridad de ciertos sistemas criptográficos en uso.
2. **El comunicado de ocho gigantes tech:** como reportó [Axios](https://www.axios.com/2026/12/03/tech-giants-join-us-in-urgent-encryption-warning), **Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle** se sumaron con una declaración conjunta inédita pidiendo acelerar la adopción de criptografía post-cuántica cuanto antes.
3. **La reacción de Matthew Prince (CEO de Cloudflare):** sin dar detalles técnicos por confidencialidad, fue inusualmente directo en redes: *"No ignoren esto. No lo subestimen. Sí, nos informaron sobre algo. Sí, es algo grande."* También sugirió que, por precaución, las organizaciones asuman riesgo sobre criptografía asimétrica tradicional (RSA y curva elíptica) y piensen el cambio no solo como "post-cuántico" sino como *"post-IA"*.
4. **La aclaración oficial del gobierno de EE.UU.:** en paralelo, la declaración conjunta de la ONCD, la NSA y CISA aclaró que estos avances **no representan una amenaza inmediata y generalizada** contra el cifrado desplegado hoy. Tampoco se publicaron detalles técnicos, *papers* ni pruebas de quiebre.

### El debate abierto: ¿qué algoritmos están realmente bajo presión?

Sin detalles técnicos públicos, la comunidad criptográfica tuvo que leer entre líneas el propio documento de la NSA. Ahí apareció un matiz importantísimo que **nos obliga a corregir una de las recomendaciones del post del 30 de noviembre**:

- **Filippo Valsorda** (referente en criptografía y mantenedor de las bibliotecas criptográficas de Go) publicó [*"What to Make of the NSA Advisory"*](https://words.filippo.io/nsa-advisory/), donde observa un detalle llamativo: al listar qué algoritmos marcar en la auditoría como no conformes, el aviso de la NSA deja afuera a todas las curvas elípticas que no sean **P-384 o P-521**, y también marca **EdDSA**. Como las revelaciones vienen de laboratorios de IA y no de computadoras cuánticas, su lectura es que podría haber un avance **clásico** relevante sobre **curvas elípticas de 256 bits** (**P-256, X25519 y Ed25519**), mientras que parámetros más grandes como RSA ≥ 3072 o P-384 siguen tolerados temporalmente como puente (*stopgaps* de CNSA 1.0).
- **Matthew Prince**, en cambio, recomendó no confiarse y asumir exposición general tanto en RSA como en curvas elípticas.

¿Qué implica esto respecto de [mi post anterior]({% post_url 2026-11-30-no-rsa-2048-no-esta-roto %})? Dos cosas claras:

- **RSA-2048 sigue sin tener un quiebre público demostrado** (y la propia NSA mantiene RSA-3072+ como puente temporal).
- **Pero el consejo de "usá Ed25519 y quedate tranquilo" ya no alcanza por sí solo.** Si justo las curvas de 256 bits están bajo escrutinio, depender únicamente de criptografía clásica de 256 bits —en especial para tráfico que alguien puede grabar hoy y descifrar después (*Harvest Now, Decrypt Later*)— dejó de ser una apuesta cómoda.

## Por qué los intercambios híbridos sirven de verdad (y no son solo "para ganar tiempo")

En redes empezó a circular la idea de que la criptografía híbrida post-cuántica "solo sirve para ganar tiempo". Técnicamente, **es especulación** y además confunde cómo funciona un esquema híbrido.

En un intercambio de claves híbrido —como **`mlkem768x25519-sha256`** en SSH o **`X25519MLKEM768`** en TLS 1.3— se combinan dos primitivos basados en problemas matemáticos completamente distintos: una curva elíptica clásica (X25519) y un mecanismo basado en retículos (*lattices*, ML-KEM, estandarizado por el NIST en FIPS 203). Para descifrar la sesión, un atacante tiene que romper **ambos**.

Dicho en criollo: **aunque X25519 quedara roto mañana por la mañana, una conexión que negoció `mlkem768x25519-sha256` o `X25519MLKEM768` sigue protegida por ML-KEM**. Y a la inversa, si mañana apareciera un defecto en ML-KEM, seguiría cubierto por la parte clásica. Por eso activar KEX híbrido hoy es la medida de mejor relación costo/beneficio que tenemos a mano.

---

## Qué medidas concretas tomar hoy en equipos existentes

La idea acá no es salir corriendo a romper producción ni recompilar todo desde cero a las tres de la mañana, sino atacar primero **lo que ya soporta mejoras reales con cero o mínimo riesgo operativo**.

### 1. SSH: auditar KEX híbrido (servidor y cliente)

En SSH es donde más rápido podés verificar dónde estás parado. En cada servidor, revisá versión, algoritmos soportados y qué está efectivamente habilitado en `sshd`:

```bash
ssh -V
ssh -Q kex | grep -Ei 'mlkem|sntrup'
sudo /usr/sbin/sshd -T | grep -i '^kexalgorithms'
```

Y no te olvides de probar **desde tus clientes y bastiones** qué se está negociando de verdad en una sesión real (de nada sirve actualizar el servidor si tu notebook o tu *jump host* tiene un OpenSSH viejo):

```bash
ssh -v usuario@servidor exit 2>&1 | grep -i 'kex: algorithm'
```

**Qué deberías buscar:**

- **Ideal:** **`mlkem768x25519-sha256`**, disponible desde **OpenSSH 9.9** y **habilitado por defecto desde OpenSSH 10.0** (ya viene de fábrica en **Debian 13 *Trixie* / GoldenDog Linux 2** y **RHEL 10.1+**).
- **Aceptable en parques un poco más viejos:** **`sntrup761x25519-sha512`** (OpenSSH 9.0+, presente por ejemplo en Debian 12 y Ubuntu 24.04). También es un híbrido post-cuántico (Streamlined NTRU Prime + X25519).
- **La trampa más común en producción:** guías viejas de *hardening* o roles de Ansible/Puppet que fijaron a mano una línea `KexAlgorithms` en `/etc/ssh/sshd_config` hace cuatro años y **terminan excluyendo los algoritmos híbridos** que tu paquete de OpenSSH ya soporta. Si tenés `KexAlgorithms` hardcodeado, revisalo: o bien dejás el valor por defecto en OpenSSH 9.9+/10+, o sumás `mlkem768x25519-sha256` (y `sntrup761x25519-sha512` si convivís con clientes más antiguos) al principio de la lista.

**¿Y las claves SSH (host keys y claves de usuario)?**

OpenSSH **10.6** habilitó por defecto **`ssh-mldsa44-ed25519`**, un algoritmo de firma híbrido post-cuántico (ML-DSA-44 + Ed25519). El problema práctico es que requiere soporte en cliente **y** servidor, y todavía no está en los repositorios estables de distribuciones como Debian 13 o RHEL 10.

Con la incertidumbre actual, **no conviene salir hoy a rotar todas las claves de producción a un esquema que tu parque todavía no soporta**. Probalo en laboratorio si querés ir ganando terreno, y en producción hacé lo que sí suma ya:
- limpiá cualquier clave RSA menor a 3072 bits que quede olvidada,
- sacá el puerto 22 de internet abierta (dejalo detrás de una VPN o un bastión actualizado).

### 2. TLS (web, balanceadores, proxies y correo)

Para tráfico HTTPS, APIs y correo con STARTTLS, el objetivo inmediato es habilitar **TLS 1.3** con intercambio de claves híbrido **`X25519MLKEM768`** (y, si querés cubrirte también con el perfil de nivel más alto de CNSA 2.0, sumar **`SecP384r1MLKEM1024`**). Lo mejor de todo: **esto funciona con tus certificados actuales**, sin necesidad de reemitirlos.

Primero verificá qué soporta el OpenSSL de tus servidores:

```bash
openssl version
openssl list -tls-groups | grep -i mlkem
```

El soporte nativo de `X25519MLKEM768` y `SecP384r1MLKEM1024` llegó en **OpenSSL 3.5+** (incluido de base en **Debian 13 *Trixie* / GoldenDog Linux 2** y **RHEL 10.1+**, donde además `X25519MLKEM768` viene habilitado por defecto en la política criptográfica `DEFAULT`).

En **Nginx** sobre un sistema con OpenSSL 3.5+, podés priorizar los grupos híbridos manteniendo *fallbacks* clásicos para no romper clientes legados:

```nginx
ssl_protocols TLSv1.3 TLSv1.2;
ssl_ecdh_curve X25519MLKEM768:SecP384r1MLKEM1024:X25519:secp384r1;
```

Y verificar desde la terminal que el servidor efectivamente negocia el grupo híbrido:

```bash
openssl s_client -connect tu-dominio.com:443 -groups X25519MLKEM768 -tls1_3 -brief
```

**¿Qué hacés si tenés servidores con Debian 12, RHEL 9, Ubuntu 22.04/24.04 o *appliances* que no tienen OpenSSL 3.5?**

No hace falta compilar OpenSSL a mano ni migrar todo el sistema operativo esta semana. El atajo más limpio y probado en infraestructura existente es **terminar TLS en un *reverse proxy* o balanceador moderno adelante** —por ejemplo un Nginx o HAProxy corriendo sobre Debian 13 / RHEL 10, un proxy en Go moderno como Caddy, o un borde tipo Cloudflare—. Con eso cubrís el tramo expuesto a internet con `X25519MLKEM768` hoy mismo, mientras planificás las actualizaciones de los *backends* sin apuro.

### 3. VPNs: atención especial a WireGuard (e IPsec)

Acá hay un punto que suele pasarse por alto cuando solo miramos SSH y web:

- **WireGuard** es fantástico por su simplicidad, pero **usa X25519 fijo y no tiene agilidad criptográfica**. Si las curvas de 256 bits estuvieran efectivamente debilitadas, el tráfico de túneles WireGuard grabado en tránsito quedaría expuesto. Por suerte tiene dos mitigaciones concretas **hoy mismo**:
  1. **Nativa y rápida (`PresharedKey`):** WireGuard trae un campo `PresharedKey` para una clave simétrica de 256 bits por par (`wg genpsk`). Cuando está configurada, el tráfico queda protegido por la mezcla del intercambio X25519 **y** esa clave simétrica sobre ChaCha20-Poly1305: aunque alguien rompa X25519, sigue sin poder descifrar el túnel sin la PSK.
  2. **Automatizada con [Rosenpass](https://rosenpass.eu/):** si gestionás muchos nodos y rotar PSKs a mano no escala, Rosenpass corre en paralelo a WireGuard, negocia secretos post-cuánticos (ML-KEM + Classic McEliece) y los inyecta automáticamente en el *slot* de `PresharedKey` cada pocos minutos, sin modificar WireGuard.
- **IPsec (strongSwan / libreswan):** asegurate de operar sobre **IKEv2** y revisá si tu versión ya soporta *Post-quantum Preshared Keys* (PPK, RFC 8784) o intercambio híbrido en IKEv2 (RFC 9370). Si todavía no, al menos salí de grupos Diffie-Hellman viejos y preferí P-384 donde los extremos lo soporten.

### 4. Inventario criptográfico y aislamiento (la tarea de fondo que más vale)

El punto número uno del aviso `PP-26-4956` de la NSA —incluso para quienes no operamos sistemas militares— es el más realista de todos: **inventariar dónde vivimos dependiendo de criptografía y marcar qué NO se puede actualizar**.

Si administrás infraestructura en una empresa o institución, arrancaría una planilla o ticket de relevamiento esta misma semana cubriendo:

- **Servicios externos e internos:** TLS (web, APIs, correo, bases de datos), SSH, VPNs, Wi-Fi corporativo (802.1X).
- **Confianza e identidad:** PKI interna, autoridades certificantes (CAs), certificados de larga duración, registros **DKIM** de correo, firma de código, paquetes e imágenes de contenedores.
- **La zona difícil:** firmware, BIOS/UEFI, placas de gestión remota (**BMC, iDRAC, iLO**), switches, firewalls y *appliances* propietarios cuyos fabricantes rara vez sacan actualizaciones criptográficas rápidas.

Con ese mapa en la mano, ordená por **vida útil del secreto** (todo lo que viaja por redes no confiables y debe seguir siendo confidencial dentro de 5 o 10 años va primero) y **aislá lo que no se puede actualizar**: si un equipo viejo no soporta TLS 1.3 híbrido ni OpenSSH moderno, sacalo de exposición directa y encapsulalo en una VLAN aislada o detrás de proxies/VPNs que sí tengan protección post-cuántica.

### 5. Qué NO conviene hacer hoy

Tan importante como saber qué tocar es saber qué **no** tocar todavía:

- **No salgas a rotar masivamente todas tus claves SSH ni tus certificados TLS públicos.** Mientras no haya detalles técnicos publicados ni soporte estándar de certificados ML-DSA en la PKI pública de navegadores, rotar a las apuradas solo te genera trabajo doble y riesgo de cortes.
- **No apagues TLS 1.2 ni los *fallbacks* clásicos a ciegas.** Primero habilitá los híbridos como preferencia, medí en logs quién sigue cayendo en protocolos viejos y recién después endurecé.

### ¿Y cómo queda GoldenDog Linux 2 frente a todo esto?

Para quienes me preguntan por **GoldenDog Linux 2** —la distribución que desarrollo, basada en **Debian 13 (*Trixie*)**—: **con lo que sabemos hasta el momento, está bien parada de base y "segura" para este escenario actual**.

Verificado directamente sobre una instalación de **GoldenDog Linux 2.2.1 GA**:

```text
$ ssh -V
OpenSSH_10.0p2 Debian-7+deb13u4, OpenSSL 3.5.9 29 Sep 2026

$ sudo /usr/sbin/sshd -T | grep -i '^kexalgorithms'
kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521

$ ssh -v usuario@localhost exit 2>&1 | grep 'kex: algorithm'
debug1: kex: algorithm: mlkem768x25519-sha256

$ openssl version
OpenSSL 3.5.9 29 Sep 2026 (Library: OpenSSL 3.5.9 29 Sep 2026)

$ openssl list -tls-groups | grep -i mlkem
...:MLKEM512:MLKEM768:MLKEM1024:SecP256r1MLKEM768:X25519MLKEM768:SecP384r1MLKEM1024
```

En resumen, sin tocar nada de base:

- Hereda de *Trixie* **OpenSSH 10.0p2**, con el intercambio híbrido post-cuántico **`mlkem768x25519-sha256`** **habilitado y negociado por defecto** (y `sntrup761x25519-sha512` como respaldo, siempre que no pises `KexAlgorithms` a mano con una configuración heredada).
- Incluye **OpenSSL 3.5.9** en repositorios estables, con soporte nativo para **`X25519MLKEM768`** y **`SecP384r1MLKEM1024`** en TLS 1.3 sin depender de compilaciones ni proveedores externos.

Como en cualquier otra distro moderna, la recomendación sigue siendo mantener los paquetes al día y aplicar las mismas buenas prácticas a nivel configuración (habilitar los grupos híbridos en Nginx/proxies si exponés servicios y sumar `PresharedKey` o Rosenpass si corrés túneles WireGuard). Cuando Debian incorpore futuras actualizaciones de OpenSSH/OpenSSL (por ejemplo para firmas híbridas `ssh-mldsa44-ed25519`), van a bajar de forma transparente como siempre.

## En resumen

Entre el lunes y hoy pasamos de rumores sin fuente en redes sociales a un aviso oficial de la NSA respaldado por los principales actores de la nube y la IA. Sigue sin haber pánico justificado ni evidencia de un colapso inmediato de internet, pero el margen para patear la criptografía post-cuántica "para 2030" claramente se achicó.

La receta sensata para quienes administramos sistemas sigue siendo cabeza fría y manos a la obra: **verificar KEX híbrido en SSH, activar `X25519MLKEM768` en TLS (o poner un proxy moderno adelante), blindar WireGuard con PSK/Rosenpass, empezar ya el inventario criptográfico y no romper producción rotando claves antes de tiempo**.

---

**Fuentes y lecturas recomendadas:**
- **Post anterior en este blog:** [No, RSA-2048 no está roto (30 de noviembre de 2026)]({% post_url 2026-11-30-no-rsa-2048-no-esta-roto %})
- **NSA (PDF oficial):** [Immediate Actions to Push Toward Post-Quantum — PP-26-4956 (diciembre de 2026)](https://media.defense.gov/2026/Dec/01/2003837944/-1/-1/1/PP-26-4956-DECEMBER-2026-IMMEDIATE-ACTIONS-TO-PUSH-TOWARD-POST-QUANTUM.PDF)
- **Axios:** [Tech giants join U.S. in urgent encryption warning (3 de diciembre de 2026)](https://www.axios.com/2026/12/03/tech-giants-join-us-in-urgent-encryption-warning)
- **Filippo Valsorda:** [What to Make of the NSA Advisory (2 de diciembre de 2026)](https://words.filippo.io/nsa-advisory/)
- **OpenSSH:** [Notas de lanzamiento y soporte post-cuántico (`mlkem768x25519-sha256` y `ssh-mldsa44-ed25519`)](https://www.openssh.org/releasenotes.html)
- **OpenSSL:** [Soporte nativo de ML-KEM y grupos híbridos TLS 1.3 en OpenSSL 3.5+](https://openssl-library.org/post/2025-04-08-openssl-35-final-release/)
- **Rosenpass:** [Intercambio de claves post-cuántico para WireGuard](https://rosenpass.eu/)
