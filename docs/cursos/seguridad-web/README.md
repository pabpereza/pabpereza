---
title: 🕸️ Curso de Seguridad web gratuito - atacar y defender aplicaciones web en Python y Node.js
description: >-
  Curso gratuito de seguridad web en español. Aprende a explotar y a corregir los
  fallos del OWASP Top 10 2025 con OWASP Juice Shop y VAmPI, con ejemplos de
  código vulnerable y su arreglo en Flask y Express.
keywords:
  - seguridad web
  - curso seguridad web gratis
  - web application security
  - owasp top 10 2025
  - owasp juice shop
  - vampi vulnerable api
  - pentesting web desde cero
  - hacking etico aplicaciones web
  - seguridad en python flask
  - seguridad en node express
  - inyeccion sql xss csrf
  - seguridad web vs devsecops
  - curso seguridad web en español
  - seguridad web paso a paso
tags:
  - seguridad-web
  - seguridad
  - owasp
  - pentesting
  - cursos
sidebar_label: 🕸️ Seguridad web
image: 'https://pabpereza.dev/img/banner_devsecops.png'
---

# Curso de Seguridad web

Bienvenido al curso de Seguridad web, gratuito y en español. La idea es aprender a defender una aplicación web de la única forma que funciona de verdad: rompiéndola primero.

En cada capítulo hay un fallo real que vamos a explotar con nuestras manos, la explicación de por qué funciona y el código que lo arregla. Los ejemplos de código van en **Python (Flask)** y **Node.js (Express)**, y donde aporta, el mismo fallo en los dos.

:::tip ¿Necesitamos conocimientos previos?

Saber qué es una petición HTTP y haber escrito alguna aplicación web, aunque sea pequeña. No hace falta haber hecho nunca pentesting (pruebas de intrusión): empezamos por cómo se ve una petición por dentro.

:::

**⭐ Apoya este contenido gratuito [suscribiéndote en YouTube](https://www.youtube.com/@Pabpereza) y dando una estrella a [este repositorio](https://github.com/pabpereza/pabpereza).**

## El laboratorio del curso

No vamos a montar nada a medida. Usamos dos aplicaciones vulnerables a propósito, conocidas y mantenidas, que se levantan con un `docker run`:

- **[OWASP Juice Shop](https://github.com/juice-shop/juice-shop)**: una tienda online en Node.js y Express con más de cien retos. Es el hilo principal del curso.
- **[VAmPI](https://github.com/erev0s/VAmPI)**: una API REST en Flask con los fallos del OWASP API Security Top 10. Trae un interruptor para arrancarla en modo vulnerable o en modo seguro, así que podemos comparar las dos versiones del mismo código.

```bash
# Juice Shop en http://localhost:3000, con todos los retos activos
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 \
  -e NODE_CONFIG='{"challenges":{"safetyMode":"disabled"}}' \
  bkimminich/juice-shop

# VAmPI vulnerable en el 5002 y segura en el 5003
docker run -d --name vampi -p 127.0.0.1:5002:5000 -e vulnerable=1 erev0s/vampi
docker run -d --name vampi-segura -p 127.0.0.1:5003:5000 -e vulnerable=0 erev0s/vampi

# Rellenar las bases de datos de VAmPI
curl http://localhost:5002/createdb
curl http://localhost:5003/createdb
```

Dentro de un contenedor, Juice Shop desactiva por defecto los retos que serían peligrosos en un servidor compartido (varios XSS, el XXE o la ejecución de código). La variable `NODE_CONFIG` los vuelve a activar: no pasa nada porque publicamos los puertos solo en `127.0.0.1`, así que nadie fuera de nuestra máquina llega a ellos. Nunca lo expongamos así en un servidor público.

Usamos el 5002 y el 5003 porque en macOS el puerto 5000 lo ocupa AirPlay. VAmPI trae su documentación interactiva en `/ui/`.

Juice Shop tiene un **Score Board** escondido que lista todos los retos, y encontrarlo es el primer reto. Cuando un capítulo cite un reto, lo hará con su nombre en inglés, tal y como aparece ahí.

:::warning Solo contra lo nuestro

Todo lo que hacemos en el curso va contra estos laboratorios, en nuestra máquina. Atacar una aplicación sin permiso por escrito de su dueño es delito, aunque "solo estemos mirando".

:::

## Índice del curso

### Módulo 1 · Fundamentos y reconocimiento
* [Cómo funciona y cómo se rompe una aplicación web](101.Http_cookies_owasp.md) — HTTP, cookies, política del mismo origen y el OWASP Top 10:2025 como mapa
* [Proxy de interceptación](102.Proxy_interceptacion.md) — ver y manipular cada petición con mitmproxy y primer escaneo con ZAP
* [Modelado de amenazas con STRIDE](103.Modelado_amenazas_stride.md) — analizar los riesgos antes de escribir código
* [Reconocimiento](104.Reconocimiento.md) — subdominios, endpoints ocultos, APIs y superficie de ataque

### Módulo 2 · Control de acceso, autenticación e identidad
* [Ataques al login](201.Ataques_login.md) — enumeración, fuerza bruta, evasión del rate limiting y recuperación de cuenta
* [Sesiones web](202.Sesiones_web.md) — cookies de sesión, fijación, caducidad y cierre de sesión
* [MFA](203.Mfa_totp_passkeys.md) — TOTP, passkeys y por qué el phishing se salta el MFA débil
* [SSO con OpenID Connect](204.Sso_openid_connect.md) — Keycloak integrado en Flask y en Express
* [Control de acceso](205.Control_acceso_idor.md) — IDOR, BOLA, escalada de privilegios y mass assignment
* [SSRF](206.Ssrf.md) — cuando el servidor hace las peticiones por ti
* [JWT](207.Jwt.md) — firma, algoritmo, caducidad y dónde guardarlo

### Módulo 3 · Inyección
* [Inyección SQL y de comandos](301.Inyeccion_sql_comandos.md) — a mano, con sqlmap y el arreglo con consultas parametrizadas
* [XSS y CSP](302.Xss_csp.md) — reflejado, almacenado y DOM, codificación de salida y Content Security Policy
* [CSRF](303.Csrf.md) — SameSite y tokens

### Módulo 4 · Configuración segura y bastionado
* [Configuración segura del servidor](401.Configuracion_segura.md) — modo debug, errores, cabeceras, CORS y TLS
* [Almacenamiento de contraseñas](402.Almacenamiento_contrasenas.md) — de MD5 a Argon2id y bcrypt
* [WAF y rate limiting](403.Waf_rate_limiting.md) — qué paran y qué no, con ModSecurity y OWASP CRS

### Módulo 5 · Análisis de vulnerabilidades y cadena de suministro
* [Secretos en Git](501.Secretos_git.md) — secretos fuera del código y protección de ramas
* [SAST](502.Sast_semgrep.md) — Semgrep con reglas para Python y Node
* [Dependencias y SBOM](503.Dependencias_sbom.md) — pip-audit, npm audit, versiones sin soporte y SBOM
* [DAST](504.Dast_zap.md) — OWASP ZAP contra la aplicación en marcha
* [IA y código seguro](505.Ia_revision_codigo.md) — revisión asistida, sus riesgos y la inyección de prompts
* [Qué caza cada herramienta](506.Que_herramienta_caza_cada_fallo.md) — de cada fallo del curso a la herramienta que lo detecta
* [Diseño seguro](507.Diseno_seguro.md) — requisitos de seguridad y errores que fallan cerrados

### Módulo 6 · Registro, detección y hoja de ruta
* [Logs y alertas](601.Logs_deteccion.md) — qué registrar sin exponer datos y cómo ver un ataque
* [CrowdSec](602.Crowdsec.md) — detectar y bloquear ataques leyendo los logs
* [OWASP ASVS](603.Asvs_checklist.md) — la lista de comprobación y la hoja de ruta

## Rutas de aprendizaje

Este curso enseña **el fallo**: cómo se explota y cómo se arregla a mano. El [curso de DevSecOps](../devsecops/README.md) enseña **a cazarlo de forma automática** en el pipeline. Se complementan sin pisarse, y en el módulo 5 saltamos de uno a otro.

Si nunca has montado un pipeline, el [curso de DevOps](../devops/README.md) y el de [Docker](../docker/README.md) son buen punto de partida.
