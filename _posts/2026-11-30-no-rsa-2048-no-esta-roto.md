---
layout: post
title: "No, RSA-2048 no está roto"
subtitle: "Cómo un comentario de Scott Aaronson, un tuit de Elon Musk sin pruebas y un par de papers reales se convirtieron en pánico criptográfico"
share-img: /assets/img/rsa-2048-no-esta-roto.png
date: 2026-11-30 10:30:00 -0300
author: Alexia
categories: [seguridad, noticias, sysadmin]
tags: [rsa, criptografia, seguridad, ia, post-cuantica, sysadmin]
lang: es
---

![Ilustración: No, RSA-2048 no está roto](/assets/img/rsa-2048-no-esta-roto.png)

> **Actualización (3 de diciembre de 2026):** tres días después de publicar este artículo, la NSA emitió un aviso urgente (`PP-26-4956`) respaldado por ocho gigantes tecnológicos pidiendo acelerar la migración a criptografía post-cuántica tras revelaciones privadas de laboratorios de IA. Aunque sigue sin haber evidencia de un quiebre inmediato ni pruebas contra RSA-2048, el escenario cambió lo suficiente como para matizar el punto 2 (sobre curvas de 256 bits como Ed25519) y detallar medidas concretas. Podés leer la continuación en **[Alerta urgente de la NSA sobre cifrado: qué cambió en tres días y qué podemos hacer hoy en nuestros servidores]({% post_url 2026-12-03-alerta-nsa-criptografia-post-cuantica-que-hacer-hoy %})**.

Lo digo en el título y lo repito en la primera línea para ahorrarnos el susto: **no, la inteligencia artificial no rompió el cifrado RSA-2048**. Tu home banking, tus conexiones HTTPS, tus claves SSH de 2048 o 4096 bits y los certificados de tus servidores no acaban de quedar expuestos de un día para el otro.

Sin embargo, si estos días abriste X, Reddit o algún grupo de sistemas, seguro te cruzaste con titulares apocalípticos asegurando que un laboratorio de IA habría descubierto cómo factorizar números gigantes en tiempo polinómico y que "se terminó internet tal como la conocemos".

Como me gusta que este blog sirva para bajar la espuma y separar hechos de humo, vamos a desarmar el rumor pieza por pieza: **de dónde salió, quién lo amplificó sin mostrar un solo dato, qué sí pasó de verdad este año en criptoanálisis con IA y qué deberíamos hacer quienes administramos infraestructura**.

## Cómo nació el rumor: anatomía de un teléfono descompuesto

El pánico de esta última semana de noviembre de 2026 no apareció de la nada. Fue la suma de tres episodios casi simultáneos que internet mezcló en la misma licuadora.

### 1. El comentario de Scott Aaronson

El 24 de noviembre, en la sección de comentarios de su blog (*Shtetl-Optimized*), un lector le preguntó al teórico de la computación **Scott Aaronson** qué chances veía de que algún laboratorio de IA hubiera resuelto la factorización de enteros en tiempo polinómico (*Factoring in P*, el escenario matemático que efectivamente rompería RSA).

Aaronson contestó que había escuchado *"muchos, muchos rumores de que uno o ambos laboratorios están sentados sobre Factoring in P"*, pero agregó de inmediato una frase clave: **"no sé cuánto crédito darles"**.

Adivinen cuál de las dos mitades de la cita recorrió el mundo.

Cuando vio el incendio que se había armado, Aaronson salió a bajar el tono. El 27 de noviembre publicó [*"Every call"*](https://scottaaronson.blog/?p=10387), un texto satírico donde parodió las llamadas de periodistas y analistas financieros en pánico durante Acción de Gracias. Allí dejó en claro dos cosas: que los rumores se habían distorsionado como en un juego del teléfono descompuesto, y que aunque cree que hay laboratorios preparando anuncios importantes de **criptoanálisis teórico**, esos avances **no representan un peligro inminente para los sistemas criptográficos desplegados hoy**.

### 2. El tuit de Elon Musk sin aportar pruebas (oh, qué sorpresa)

Con la bola de nieve ya rodando por X —incluyendo especulaciones sobre laboratorios reteniendo descubrimientos bajo leyes de secreto—, apareció **Elon Musk** para aportar su clásica dosis de rigor científico. En respuesta a un hilo que hablaba de rumores sobre el quiebre de RSA-2048, escribió apenas siete palabras:

> *"I've heard this from a few people."* ("Lo escuché de un par de personas.")

Cero *papers*. Cero pruebas. Cero factores primos. Cero contexto técnico. Un comentario al pasar que, saliendo de una cuenta con cientos de millones de seguidores, bastó para que titulares sensacionalistas y cuentas de cripto-pánico dieran por hecho que RSA había muerto esa misma tarde.

### 3. El malentendido del CIRG (`cirg.org`)

Para terminar de armar la tormenta perfecta, en esos mismos días se publicó el sitio del **[Cryptography Incident Review Group (CIRG)](https://cirg.org/)**, un panel independiente integrado por 21 criptógrafos de primer nivel —entre ellos Dan Boneh (Stanford), Matthew Green (Johns Hopkins), Nadia Heninger (UC San Diego / Inria), Vinod Vaikuntanathan y Yael Tauman Kalai (MIT)— creado para evaluar avances en criptoanálisis y asesorar sobre divulgación responsable y resiliencia criptográfica.

El enlace se volvió viral cuando lo compartió en X **Steve Weis**, ingeniero de seguridad de Anthropic, sin demasiado contexto. Como Weis trabaja en Anthropic (y además venía de protagonizar un récord de factorización en septiembre, del que hablamos más abajo), media internet asumió que era el aviso encubierto de que Claude acababa de reventar la criptografía moderna.

El propio Weis tuvo que aclarar enseguida que **no era ningún anuncio oficial de Anthropic** y que el CIRG es un grupo independiente formado a título personal por investigadores para estar preparados *si* algún día llega un quiebre grave, no la confirmación de que haya pasado hoy.

## La regla de oro de RSA: si estuviera roto, se prueba en milisegundos

Antes de pasar a lo que sí ocurrió, conviene recordar una propiedad hermosa de la criptografía asimétrica: **un quiebre de RSA es inmediatamente autoverificable**.

La seguridad de RSA descansa en que multiplicar dos números primos gigantes (`p × q = N`) es trivial, pero hacer el camino inverso —partir de `N` y encontrar `p` y `q`— es computacionalmente inviable a medida que crece el tamaño de la clave.

Si un laboratorio, un investigador o una IA realmente lograra factorizar claves de 2048 bits en tiempo práctico y quisiera demostrarlo, no haría falta misterio ni rumores en redes: **bastaría con publicar los dos factores primos de un número de desafío público**. Cualquier persona con una notebook común podría multiplicarlos en milisegundos y comprobar que el resultado coincide.

Al día de hoy, nadie publicó nada parecido.

## Qué SÍ es cierto (y por qué importa de verdad)

Que el pánico sobre RSA-2048 sea infundado **no significa que no esté pasando nada**. Al contrario: 2026 trajo avances reales y verificables en el cruce entre IA y criptografía. El problema no es la ciencia; es el salto mortal entre lo que dicen los *papers* y lo que terminan diciendo los titulares.

Esto es lo que sí está documentado:

### 1. Récord público en RSA-896 con ayuda de IA y GPUs (septiembre de 2026)

El **19 de septiembre de 2026**, el propio **Stephen A. Weis** publicó los dos factores primos de **RSA-896** (un número de 270 dígitos y 896 bits del histórico *RSA Factoring Challenge*), superando el récord que Eric Lu (Cognition) había marcado apenas 16 días antes con **RSA-260** (862 bits) usando Devin.

¿Qué hizo la IA acá? Weis usó Claude como herramienta de ingeniería para portar el software libre `CADO-NFS` a GPUs y orquestar el cálculo sobre un clúster de hasta 2.048 GPUs, consumiendo unos 30 GPU-años en alrededor de diez días de tiempo ocioso.

**Qué significa y qué no:** no cambió la complejidad matemática del *General Number Field Sieve* (GNFS) ni acerca un ataque viable a RSA-2048. Lo que sí dejó claro es que **RSA-1024 ya está al alcance de actores con flotas de GPUs a escala de centro de datos**.

### 2. DeepMind, UC San Diego e Inria abaratan ataques sobre RSA-1024 (noviembre de 2026)

A comienzos de noviembre, **Google DeepMind**, junto a criptógrafos de **UC San Diego** e **Inria**, publicó investigaciones mostrando que agentes de IA supervisados por humanos lograron optimizar ataques conocidos contra sistemas legados de **RSA-1024**.

En particular, los agentes escribieron y depuraron código para re-ejecutar una falsificación de firmas digitales aprovechando debilidades en el *padding*, reduciendo en **3,5 veces** el tiempo de CPU respecto de trabajos académicos previos (391 *core-years* en menos de cuatro días). También presentaron un enfoque teórico que abarata la factorización por lotes para claves de 1024 bits.

Tanto los investigadores como DeepMind fueron explícitos: **esto aplica estrictamente a RSA-1024**, un tamaño de clave que organismos como el NIST declararon obsoleto hace más de diez años. **Las claves de 2048 bits o mayores siguen siendo seguras frente a estos métodos.**

### 3. El *preprint* de Google Research / Cogentic (25 de noviembre de 2026)

Justo en medio de los rumores, Google Research publicó en su repositorio de GitHub seis *preprints* matemáticos generados de forma autónoma por **Cogentic**, un sistema multiagente de demostración matemática. Uno de ellos lleva un título que, leído a las apuradas, asusta a cualquiera: *"Unconditional Integer Factorization in Time `L_N[1/3, O(1)]`"*.

La clave está en la letra chica matemática: el algoritmo propone cerrar una brecha teórica abierta desde 1992 (probar de manera incondicional, sin supuestos heurísticos, un exponente de `1/3` igual al del GNFS), **pero con una constante interna de 105** —contra aproximadamente **1,92** del GNFS práctico—.

Traducido a criollo: por esa constante enorme dentro de la exponencial, **el algoritmo es astronómicamente más lento que los métodos que ya existen** y completamente inútil para atacar una clave RSA real. Además, los *preprints* todavía están pasando por escrutinio y revisión de la comunidad matemática.

### 4. IA encontrando fallas en esquemas académicos (julio de 2026)

Unos meses antes, en julio, el *Frontier Red Team* de **Anthropic** había publicado resultados donde agentes de IA encontraron debilidades matemáticas en algoritmos criptográficos (no solo bugs de implementación en software): un ataque que redujo a la mitad la seguridad efectiva de **HAWK** —un candidato de firma post-cuántica en evaluación— y mejoras en el criptoanálisis de una versión reducida a 7 rondas de AES-128.

De nuevo: **ningún estándar en producción se vio comprometido** (el AES real usa 10, 12 o 14 rondas, y los estándares post-cuánticos ya finalizados por el NIST como ML-KEM o ML-DSA no se vieron afectados). Pero el mensaje de fondo es real: los modelos de IA están empezando a acelerar el trabajo duro del criptoanálisis.

## Qué nos toca hacer a quienes administramos sistemas

Hace unas semanas escribía sobre [administrar sistemas en la era de los ataques con IA]({% post_url 2026-10-23-administrar-sistemas-en-la-era-de-los-ataques-con-ia %}), y la conclusión acá va en la misma línea: **cero pánico, pero cero dormirse en los laureles**.

Si mantenés servidores, certificados o infraestructura, estas son las cuatro cosas sensatas para hacer hoy (sin salir corriendo a prender fuego nada):

1. **Jubilá cualquier clave RSA-1024 que siga dando vueltas.** Ese sí es un riesgo concreto hoy, no un rumor. Revisá equipos viejos, *appliances* de red, VPNs heredadas, registros **DKIM** de correo y certificados internos que quedaron de otra época. Para auditar rápido un certificado TLS o claves SSH locales:

```bash
# Ver algoritmo y tamaño de clave de un certificado TLS en un servidor
echo | openssl s_client -connect ejemplo.com:443 -servername ejemplo.com 2>/dev/null \
  | openssl x509 -noout -text | grep -E "Public Key Algorithm|Public-Key"

# Revisar el tipo y largo de tus claves SSH locales
for k in ~/.ssh/*.pub; do ssh-keygen -lf "$k"; done
```

2. **Para claves nuevas, preferí criptografía moderna donde puedas.** En SSH, **Ed25519** (`ssh-keygen -t ed25519`) es más rápida, más corta y evita las trampas históricas de RSA; donde necesites RSA por compatibilidad, mínimo **2048 bits** (o 3072/4096 si el caso de uso lo amerita).
3. **Armá tu inventario criptográfico.** Igual que no podés parchear software que no sabés que corre, no podés migrar algoritmos que no tenés relevados. Saber dónde usás RSA, dónde ECDSA, qué bibliotecas TLS tenés (OpenSSL, BoringSSL, GnuTLS) y qué servicios manejan datos que deben seguir siendo confidenciales dentro de diez años es el verdadero primer paso.
4. **Habilitá intercambio de claves híbrido post-cuántico en TLS cuando tu stack ya lo soporte.** OpenSSH moderno (desde 9.0/9.9+ con `sntrup761x25519` y `mlkem768x25519`) y versiones actuales de navegadores, proxies y bibliotecas TLS ya soportan intercambios híbridos que protegen contra el escenario *"capturar hoy, descifrar mañana"*, sin romper compatibilidad.

## En resumen

No estamos ante el colapso de RSA-2048. Estamos ante un recordatorio muy ruidoso de dos cosas igual de ciertas:

- En redes sociales, un rumor mal citado + un tuit sin pruebas de una figura famosa siguen viajando diez veces más rápido que una verificación técnica.
- La IA todavía no rompió la criptografía que sostiene a internet, pero sí está acortando los plazos para el criptoanálisis y dejando a los estándares legados (como RSA-1024) completamente fuera de juego.

Por ahora podemos seguir tomando mate tranquilos, revisar que no quede ningún certificado de 1024 bits olvidado en un rincón y seguir migrando con cabeza fría hacia infraestructura criptoágil.

---

**Fuentes y lecturas recomendadas:**
- **Scott Aaronson (*Shtetl-Optimized*):** [Every call (27 de noviembre de 2026)](https://scottaaronson.blog/?p=10387)
- **Cryptography Incident Review Group (CIRG):** [Sitio oficial del grupo independiente de criptógrafos](https://cirg.org/)
- **Google Research (GitHub):** [Cogentic Research Papers – Integer Factorization (`L_N[1/3, 105]`)](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/integer_factorization/README.md)
- **Anthropic Research:** [Discovering cryptographic weaknesses](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)
- **PostQuantum:** [RSA-896 Factored Using Claude and GPUs (septiembre de 2026)](https://postquantum.com/security-pqc/rsa-896-factored-claude-gpus/)
- **SecurityWeek:** [Google DeepMind's AI Agents Make 1024-Bit RSA Keys Cheaper to Attack](https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/)
- **CyberScoop:** [Cryptography Incident Review Group y los rumores de IA rompiendo cifrado](https://cyberscoop.com/cryptography-incident-review-group-ai-encryption-rumors/)
- **The Guardian:** [Cobertura sobre los rumores de IA, cifrado y la reacción del sector (28 de noviembre de 2026)](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos)
- **Xataka (en español):** [Varios de los criptógrafos más destacados del mundo crean un comité de crisis por los rumores sobre IA y RSA](https://www.xataka.com/seguridad/varios-criptografos-destacados-mundo-crean-comite-crisis-para-dia-que-ia-rompa-cifrado-rsa-hay-quien-dice-que-ha-pasado)
