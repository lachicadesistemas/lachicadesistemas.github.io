---
layout: post
title: "FreeIPA y 389 Directory Server: el lote crítico de vulnerabilidades que publicó Red Hat y cómo mitigarlas"
subtitle: "Dos fallas CVSS 9.8 (Pass-the-Hash con hashes en cero y fuga de secretos LDAP vía VLV) más una escalada de host a Domain Admin por espacios en blanco en Kerberos"
share-img: /assets/img/freeipa-389ds-cves-2026.png
date: 2026-12-03 11:10:00 -0300
author: Alexia
categories: [seguridad, sysadmin, noticias]
tags: [freeipa, redhat, rhel, 389ds, ldap, kerberos, cve, seguridad, sysadmin, parches]
lang: es
---

![Ilustración: FreeIPA y 389 Directory Server — lote crítico de CVEs](/assets/img/freeipa-389ds-cves-2026.png)

Si administrás infraestructura Linux corporativa con **FreeIPA** (o **Red Hat Identity Management / IdM**), sabés perfectamente que no estamos hablando de un servidor web más: es el corazón de identidades de tu parque. Ahí viven los usuarios, los tickets **Kerberos**, el directorio **LDAP** (**389 Directory Server**), las reglas de `sudo`, los certificados internos, las claves SSH y, en muchos entornos mixtos, los *trusts* con **Active Directory**. Cuando se compromete el servidor de FreeIPA, se compromete el dominio entero.

A fines de noviembre de 2026 (alrededor del 30 de noviembre), Red Hat divulgó no una sola falla, sino **una tanda pesada de vulnerabilidades críticas y altas** que golpean tanto a **FreeIPA** como a su backend **`389-ds-base`**. Entre ellas hay **dos CVSS 9.8**, una **escalada de host enrolado a Domain Admin (CVSS 9.1)** y varios desvíos de controles de acceso y delegación.

Como todavía no había escrito sobre esto en el blog —y entre el ruido de [USB2Shell]({% post_url 2026-12-01-usb2shell-cve-2026-98232-mitigacion-linux %}) y la [alerta de la NSA sobre criptografía]({% post_url 2026-12-03-alerta-nsa-criptografia-post-cuantica-que-hacer-hoy %}) a más de uno se le puede haber pasado—, acá va el desglose completo: **qué falla exactamente en cada CVE, qué despliegues están expuestos de verdad, qué parches aplicar y qué mitigaciones concretas podés meter hoy mientras coordinás ventana de mantenimiento**.

## Resumen rápido del lote

| CVE | Componente | CVSS | Impacto principal | Condición clave |
| --- | --- | --- | --- | --- |
| **`CVE-2026-108122`** | FreeIPA / Samba `passdb` | **9.8** (Crítica) | Bypass de autenticación NTLM (Pass-the-Hash sin contraseña) | `AllowNThash` deshabilitado manualmente + AD trust/Samba activo (no afecta default ni FIPS) |
| **`CVE-2026-115422`** | `389-ds-base` (LDAP VLV) | **9.8** (Crítica) | Fuga byte a byte de atributos secretos vía `contentCount` | Acceso a consultas VLV (en FreeIPA default, una ACI heredada de Solaris puede abrirlo incluso sin autenticación) |
| **`CVE-2026-107934`** | FreeIPA (`krbPrincipalMatch`) | **9.1** (Alta/Crítica) | Escalada de host enrolado / *service principal* a **Domain Admin** | Control de un principal con capacidad de registrar/modificar principales Kerberos |
| **`CVE-2026-109159`** | FreeIPA (ACIs / delegación) | **8.2** (Alta) | Creación de servicios con delegación sin restricciones → robo de TGTs | Principal con permiso de alta de entradas en el directorio |
| **`CVE-2026-115423`** | FreeIPA (ACI `SEARCH`) | **6.5** (Media) | Reconstrucción de verificadores sobre `userPassword` y `krbPrincipalKey` | Usuario autenticado con acceso LDAP |
| **`CVE-2026-90958`** | FreeIPA (SMB / NTLM) | Alta/Media | Fuerza bruta por SMB sin activar *account lockout* de Kerberos | Soporte de AD trust / SMB (`ipa-adtrust-install`) habilitado |
| **`CVE-2026-127038`** | FreeIPA (`rpcserver.py`) | Media | DoS por lecturas sin límite de tamaño en peticiones HTTP | Usuario autenticado (corregido en FreeIPA 4.13.6) |

---

## Los tres platos fuertes, explicados en criollo

### 1. `CVE-2026-108122` (CVSS 9.8): el hash NT todo en ceros

Esta es de esas fallas irónicas que aparecen justamente cuando alguien intenta endurecer un servidor.

En FreeIPA, cuando tenés configurado soporte de *trust* con Active Directory / Samba (`ipa-adtrust-install`), el sistema guarda hashes NT en el atributo **`ipaNTHash`**. Algunos equipos de seguridad deshabilitan manualmente la generación de hashes NT (quitando `AllowNThash` de la configuración global) para reducir exposición a NTLM.

El bug está en lo que hace FreeIPA a partir de ese momento: **cuando un usuario cambia su contraseña con la generación de hashes NT desactivada, en lugar de dejar el atributo `ipaNTHash` sin definir, FreeIPA escribe un valor predecible compuesto íntegramente por ceros**. Para colmo, el backend **`passdb` de Samba** de FreeIPA acepta ese hash en ceros sin validar que sea legítimo.

**El resultado:** cualquier atacante remoto que conozca un nombre de usuario válido puede hacer **Pass-the-Hash por NTLM contra Samba y autenticarse como ese usuario sin saber su contraseña**. En servidores con *trusts* de Active Directory, eso puede derivar en suplantación de cuentas privilegiadas y manipulación de configuraciones *cross-forest*.

**Bajar la espuma donde corresponde:** antes de salir corriendo a apagar todo, revisá si tu caso aplica. **NO** estás afectado si:
- dejaste la configuración por defecto de FreeIPA (`AllowNThash` habilitado),
- no tenés instalado el soporte de AD trust / Samba (`ipa-adtrust-install`), o
- corrés el servidor en **modo FIPS** (donde NTLM está directamente deshabilitado).

### 2. `CVE-2026-115422` (CVSS 9.8): fuga de secretos LDAP por VLV en `389-ds-base`

Si la anterior dependía de una configuración particular, esta pega directo en el motor LDAP que sostiene a FreeIPA y Red Hat Directory Server: **`389-ds-base`**.

El fallo vive en la función **Virtual List View (VLV)**, que sirve para paginar y ordenar resultados grandes de búsquedas LDAP. Al construir la lista de candidatos, `389-ds-base` **evaluaba los filtros de búsqueda antes de aplicar los controles de acceso (ACIs) a nivel de atributo**, y devolvía en los metadatos de la respuesta el campo **`contentCount`** (la cantidad de entradas que coincidieron).

En términos prácticos, eso convierte a VLV en un **oráculo de canal lateral**: un cliente que no tiene permiso de lectura sobre un atributo protegido (como hashes de contraseñas o claves Kerberos) puede mandar consultas sucesivas con filtros de ordenamiento (`>=`, `<=`) y mirar si `contentCount` cambia o no, reconstruyendo el secreto **byte a byte**.

**Por qué llega a CVSS 9.8 en FreeIPA:** en despliegues *standalone* de 389-DS, VLV suele quedar restringido a usuarios autenticados. Sin embargo, en instalaciones por defecto de FreeIPA existe una **ACI heredada de compatibilidad con Solaris** que puede dejar las consultas VLV abiertas incluso de forma **anónima**, permitiendo que un atacante remoto sin credenciales con acceso a los puertos LDAP extraiga material criptográfico sensible y termine tomando control completo del dominio.

A esto se suma **`CVE-2026-115423`** (CVSS 6.5) del lado de FreeIPA: una ACI pensada para permitir comprobar simplemente si `userPassword` o `krbPrincipalKey` estaban presentes otorgaba en realidad permisos amplios de `SEARCH` a cualquier usuario autenticado, habilitando también la reconstrucción vía filtros de ordenamiento.

### 3. `CVE-2026-107934` (CVSS 9.1): de host enrolado a Domain Admin metiendo espacios

Esta es una joyita de libro de texto sobre cómo una pequeña discrepancia entre dos capas destruye toda una frontera de seguridad.

Para evitar que dos identidades choquen dentro de un mismo *realm* Kerberos, FreeIPA utiliza la regla de coincidencia **`krbPrincipalMatch`** para verificar unicidad de nombres de principales. El problema: **`krbPrincipalMatch` no realizaba la normalización de espacios en blanco insignificantes definida en RFC 4517**.

¿Cómo se explota? Un atacante que controla un *service principal* (por ejemplo, un servidor Linux ya unido al dominio) puede registrar un principal con el mismo nombre que una cuenta protegida —como `admin@REALM`— pero con **espacios al principio, al final o duplicados**.
- El control de unicidad lo ve como una cadena diferente y **lo deja crear**.
- Después, el **KDC**, las comparaciones nativas de LDAP y el mapeo SASL-a-DN tratan esos espacios como insignificantes y **terminan resolviéndolo contra la identidad privilegiada**, entregando tickets Kerberos con control administrativo sobre todo el dominio.

---

## El resto de la tanda que también conviene parchar

Aunque las tres de arriba se llevan los titulares, en el mismo paquete de divulgaciones entraron tres bugs que en entornos corporativos también duelen:

- **`CVE-2026-109159` (CVSS 8.2):** un principal del directorio que solo tiene permiso para agregar entradas nuevas puede crear un *service principal* Kerberos configurado con **delegación sin restricciones** saltándose los filtros `targattrfilters`. Si algún usuario privilegiado se autentica contra ese servicio (de forma legítima o inducida), el atacante cosecha su **TGT** y puede suplantarlo.
- **`CVE-2026-90958`:** en entornos con AD trust / SMB habilitado, los intentos fallidos de autenticación por SMB/NTLM **no incrementaban el contador de bloqueo (*account lockout*) de Kerberos**, permitiendo ataques de fuerza bruta ilimitados contra contraseñas de usuarios por SMB.
- **`CVE-2026-127038`:** en `rpcserver.py`, ciertos puntos de entrada (`WSGIExecutioner.wsgi_execute()` y `extract_query()`) leían el cuerpo de las peticiones sin validar un límite de tamaño, permitiendo a un usuario autenticado agotar la memoria del servidor (DoS). Fue corregido en **FreeIPA 4.13.6**, publicado el 30 de noviembre.

---

## Qué sistemas están afectados y cómo actualizar

El impacto recae sobre **los servidores de FreeIPA / Red Hat IdM y cualquier servidor que corra `389-ds-base`** (RHEL 7 ELS, 8, 9 y 10, Red Hat Directory Server 11 y 12, Fedora y derivados/clones como Rocky Linux o AlmaLinux, además de instalaciones de FreeIPA o 389-DS en Debian/Ubuntu).

> **Aclaración rápida para entornos mixtos:** si en tus escritorios o servidores Debian / GoldenDog Linux solo tenés instalado el **cliente** (`freeipa-client`) apuntando a un IdM en RHEL o Fedora, el riesgo crítico está del lado de los **servidores de directorio/IdM** (`ipa-server` + `389-ds-base`), que son los que hay que priorizar hoy.

### En RHEL (y clones compatibles)

Red Hat publicó erratas específicas para esta tanda —entre ellas **`RHSA-2026:105882`** y **`RHSA-2026:105884`** para FreeIPA (`CVE-2026-108122`, `CVE-2026-107934`, `CVE-2026-109159`, etc.), y **`RHSA-2026:105342`** para `389-ds-base` (`CVE-2026-115422`).

Primero revisá qué versiones tenés instaladas y qué actualizaciones trae tu canal:

```bash
rpm -q ipa-server freeipa-server 389-ds-base
sudo dnf check-update --security ipa-server 389-ds-base
```

Para aplicar los parches (siempre arrancando por una réplica de pruebas o no-primaria, con respaldo previo vía `ipa-backup` como manda la buena práctica):

```bash
sudo ipa-backup
sudo dnf update ipa-server 389-ds-base
```

### En Fedora, upstream y otras distros

- Verificá que `389-ds-base` quede en una versión corregida (**`3.0.8+`** o **`3.1.6+`**, o el *backport* correspondiente de tu distro).
- Actualizá los paquetes de `freeipa-server` a la última versión de mantenimiento de tu rama (en upstream la serie **4.13.x** avanzó a **4.13.6** el 30 de noviembre).

---

## Diagnóstico y mitigaciones inmediatas si hoy no podés reiniciar

Si por ventana de cambios no podés aplicar los RPMs hoy mismo, hay controles concretos que te bajan el riesgo drásticamente en pocos minutos:

### 1. Verificar y mitigar `CVE-2026-108122` (hashes NT en cero)

Chequeá si tenés *trusts* de AD configurados y si `AllowNThash` figura en `Config string`:

```bash
ipa config-show | grep -i -E 'Config string|AllowNThash'
ipa trust-find
```

Si tenés AD trust activo **y** habías quitado `AllowNThash`, Red Hat ofrece dos caminos temporales hasta parchar:

1. **Rehabilitar la generación de hashes NT:**
   ```bash
   ipa config-mod --setattr='ipaconfigstring=AllowNThash'
   ```
   **Ojo con este detalle crítico:** volver a activar `AllowNThash` **no arregla las cuentas que ya cambiaron su contraseña mientras estaba deshabilitado y quedaron con `ipaNTHash` en ceros**. Tenés que **forzar un reseteo de contraseña** en cualquier cuenta potencialmente afectada.
2. **Cortar exposición de red:** restringí por firewall los puertos SMB y RPC (**`139/tcp`** y **`445/tcp`**) del servidor IdM para que solo puedan alcanzarlos los controladores de dominio o hosts que estrictamente necesitan el *trust* con AD.

### 2. Mitigar `CVE-2026-115422` y `CVE-2026-115423` (LDAP / VLV)

- **Segmentá LDAP y LDAPS (`389/tcp`, `636/tcp`):** un servidor FreeIPA nunca debería tener LDAP alcanzable desde subredes no confiables ni mucho menos desde internet. Limitá esos puertos solo a los hosts enrolados y redes de administración.
- **Revisá el acceso a VLV y la ACI de `SEARCH`:** tras validar compatibilidad con clientes legados (por ejemplo sistemas Solaris viejos), restringí las consultas VLV únicamente a usuarios autenticados o administrativos y revisá la ACI que concede `SEARCH` sobre `userPassword` y `krbPrincipalKey` hasta que el parche de `389-ds-base` y `ipa-server` quede instalado.

### 3. Contener `CVE-2026-107934` y `CVE-2026-109159` (Kerberos y delegación)

- **Auditá permisos de alta y modificación en el directorio:** verificá qué cuentas o roles tienen permiso para crear nuevas entradas LDAP o modificar atributos de principales Kerberos fuera de los contenedores estándar de hosts y servicios.
- **Revisá principales sospechosos:** aprovechá para auditar si apareció algún *service principal* o alias reciente con espacios raros o delegación sin restricciones que no debería existir (`ipa service-find --all`).

## En resumen

Un solo bug en un directorio de identidades ya justifica mover la agenda; **dos CVSS 9.8 más una escalada de host a Domain Admin en la misma semana** ameritan poner el parcheo de FreeIPA y `389-ds-base` al principio de la cola.

Hacé tu `ipa-backup`, verificá si tenías `AllowNThash` desactivado con AD trust, cerrá puertos `139/445` y `389/636` a lo estrictamente necesario y aplicá las erratas de `ipa-server` y `389-ds-base` cuanto antes.

---

**Fuentes y lecturas recomendadas:**
- **Red Hat Security — CVE-2026-108122:** [FreeIPA predictable all-zero `ipaNTHash` authentication bypass](https://access.redhat.com/security/cve/CVE-2026-108122)
- **Red Hat Security — CVE-2026-115422:** [389 Directory Server VLV attribute disclosure via `contentCount`](https://access.redhat.com/security/cve/CVE-2026-115422)
- **Red Hat Security — CVE-2026-115423:** [FreeIPA overly broad `SEARCH` ACI on password/Kerberos attributes](https://access.redhat.com/security/cve/CVE-2026-115423)
- **Red Hat Security — CVE-2026-107934:** [FreeIPA `krbPrincipalMatch` whitespace normalization privilege escalation](https://access.redhat.com/security/cve/CVE-2026-107934)
- **Red Hat Security — CVE-2026-109159:** [FreeIPA unconstrained delegation `targattrfilters` bypass](https://access.redhat.com/security/cve/CVE-2026-109159)
- **Red Hat Security — CVE-2026-90958:** [FreeIPA SMB/NTLM account lockout bypass](https://access.redhat.com/security/cve/CVE-2026-90958)
- **FreeIPA:** [Notas de lanzamiento de FreeIPA 4.13.6 (30 de noviembre de 2026)](https://www.freeipa.org/release-notes/4-13-6.html)
- **389 Directory Server:** [Proyecto oficial y notas de versión de `389-ds-base`](https://www.port389.org/)
