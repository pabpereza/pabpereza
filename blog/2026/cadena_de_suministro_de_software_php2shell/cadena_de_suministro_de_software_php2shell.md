---
slug: cadena_de_suministro_de_software_php2shell
title: La cadena de suministro de software es más frágil de lo que crees, caso PHP2Shell
description: Seguimos el parche de PHP2Shell desde php-src hasta tu contenedor, vemos las tres formas en las que se rompe una cadena de suministro de software y cómo saber qué tienes con Syft y Grype.
tags: [seguridad, devsecops, supply-chain, php, docker]
keywords: [cadena de suministro de software, software supply chain security, supply chain attack, php2shell, sbom, syft, grype, imagen docker php, mantenedores open source, bus factor, chainguard embargo, litellm malware, php en firewalls palo alto, financiacion software libre]
authors: pabpereza
date: 2026-12-01
image: ./cadena_de_suministro_de_software_php2shell-miniatura.jpg
---

Octubre y noviembre han sido dos meses negros para la seguridad y, si los miras de cerca, casi todo apunta al mismo sitio: la mayor debilidad es nuestra **cadena de suministro de software** (*software supply chain*). Cuando PHP sacó el parche de PHP2Shell, el fallo más gordo de su historia reciente, ese parche no llegó a tu servidor ese mismo día. A unos les llegó horas después, a otros al día siguiente y a bastantes no les va a llegar nunca.

En este artículo seguimos el viaje de ese parche eslabón a eslabón, desde el repositorio de PHP hasta tu contenedor, veremos las tres formas en las que se rompe una cadena con casos de este mismo año y acabaremos con los comandos para saber qué tienes y de dónde viene.

<!-- truncate -->

🎥 Vídeo completo, con capítulos para saltar a la parte que te interese:
[https://youtu.be/cgU9_zLH44E](https://youtu.be/cgU9_zLH44E)

[![La cadena de suministro de software es más frágil de lo que crees (caso PHP2Shell)](https://img.youtube.com/vi/cgU9_zLH44E/maxresdefault.jpg)](https://www.youtube.com/watch?v=cgU9_zLH44E)

## Qué es la cadena de suministro de software

Es todo lo que hay entre el código que escribe otra persona y lo que corre en tu producción: el proyecto original, quien lo empaqueta para tu sistema, la imagen de contenedor de la que partes, tus dependencias y tu propio Dockerfile.

Un recordatorio rápido del caso. **PHP2Shell** es una ejecución remota de código sin login en el propio intérprete de PHP, en todas las versiones desde 2012, y ya había intentos de ataque antes de que existiera el parche. Tienes el detalle en el [resumen de vulnerabilidades de octubre](/blog/resumen_vulnerabilidades_octubre_2026). La pregunta que nos interesa aquí es otra: si el parche existe, ¿por qué no ha llegado a todos?

## El viaje del parche, eslabón a eslabón

![La cadena de suministro de PHP, de php-src a tu contenedor](./02-chain-web.gif)

### El origen, php-src

Arriba del todo está el *upstream*, el código fuente de PHP en GitHub. Unas pocas decenas de personas hacen casi todo el trabajo, y la PHP Foundation paga a una docena escasa. Es el lenguaje que hay detrás de buena parte de la web.

De ahí salen las versiones oficiales, pero solo para las ramas con soporte. Si estás en **PHP 8.1 o anterior** (EOL, *end of life*, fin de vida), no hay versión oficial parcheada.

### Los empaquetadores

Es el eslabón que más pasa desapercibido. En un servidor no te bajas PHP de php.net y lo compilas: haces un `apt install` o un `dnf install`. Y para tener PHP moderno o versiones viejas parcheadas, las dos grandes familias de Linux dependen de dos personas con nombre y apellido:

- **Ondřej Surý** en Debian y Ubuntu, con su famoso repositorio, que mantiene en su tiempo libre.
- **Remi Collet** en Red Hat, Alma o Rocky. Trabaja en Red Hat, pero su repositorio es un proyecto personal.

Con PHP2Shell, Surý sacó los paquetes el mismo día y además parcheó ramas que ya nadie soporta oficialmente. Remi los tuvo al día siguiente. Un tiempazo para una persona sola, pero es un día entero con un fallo que ya se intentaba explotar.

### La imagen oficial de PHP en Docker Hub

Aquí seguro que estás tú. La imagen oficial la mantienen **dos personas y un bot** que hace casi todo el trabajo. El día del parche las etiquetas nuevas aparecieron vacías durante horas: el `docker pull` daba error. Lo arreglaron esa misma noche, pero durante ese rato el parche existía y no podías bajarlo.

Y las imágenes de 8.1 para atrás no se reconstruyeron. Se siguen descargando, eso sí. Sin parche.

### Tus dependencias y tu Dockerfile

Luego vienen Composer y Packagist, su registro de paquetes, con casi medio millón de librerías. Y al final, tu Dockerfile y tu aplicación.

> Aunque actualices PHP en el servidor, tus contenedores siguen con la imagen vieja. El PHP de un contenedor va dentro de la imagen, así que toca reconstruir todas las imágenes y volver a desplegar.

Así que tenemos varios eslabones, cada uno llega a una hora distinta y casi todos dependen de muy poca gente.

## Las tres formas en las que se rompe una cadena

### 1. Falta de recursos

El fallo de PHP2Shell no salió de la nada. Un desarrollador del núcleo vio indicios en 2024, pero todas las soluciones rompían algo y no se conocía forma de atacarlo, así que se quedó parado. La propia PHP Foundation lo ha llamado un fallo estructural, por cómo decidía su equipo de seguridad y por la falta de recursos.

Es lo que se llama el **bus factor**, el factor autobús: cuántas personas tienen que desaparecer para que un proyecto se pare. En muchos eslabones de esta cadena, la respuesta es una.

![Una torre de software moderno apoyada en un proyecto pequeño que mantiene una sola persona](./08-tower-web.gif)

### 2. Errores de proceso

Cuando se descubre un fallo así se hace una **divulgación coordinada** (un embargo): el proyecto avisa en privado a distribuciones y empaquetadores, todos preparan su parche y se publica a la vez a una hora pactada. Con PHP2Shell, **Chainguard**, una empresa de imágenes de contenedor endurecidas, publicó sus imágenes parcheadas más de seis horas antes de esa hora.

![Línea temporal del embargo de PHP2Shell y la publicación adelantada de Chainguard](./05-embargo-web.gif)

Hay dos posturas y las dos tienen su parte de razón:

- **La PHP Foundation**: cualquier atacante podía estudiar el arreglo en esas imágenes mientras el resto del mundo esperaba, y a esa hora no había ningún exploit público que funcionara.
- **Chainguard**: ya había ataques reales, así que sacarlo antes protegía a la gente. Aun así, su CEO pidió disculpas por el estrés que causó a los mantenedores.

Más que buscar culpables, es un buen ejemplo de lo difícil que es coordinar algo así.

### 3. Ataques

El mismo día que salía el parche de PHP, **LiteLLM**, una librería de Python que mucha gente usa de pasarela hacia los modelos de IA, apareció con malware en PyPI y en sus imágenes de Docker, incluida `latest`. Los atacantes usaron tokens de GitHub robados a varios mantenedores y lanzaron el pipeline oficial de publicación contra un fork con un nombre casi idéntico. El repositorio oficial estaba limpio; lo envenenado era lo que se publicaba, y lo que hacía era llevarse claves de la nube y API keys.

Es el patrón de casi todos los ataques de este año: **no rompen el registro, roban la identidad de quien publica**. El paquete sale con credenciales legítimas y todas las comprobaciones de "¿esto lo ha publicado quien dice?" dan que sí. En PHP pasó algo muy parecido en mayo con los paquetes de traducciones de laravel-lang. Y el clásico es xz-utils, donde alguien se pasó más de dos años ganándose la confianza de un mantenedor solitario y quemado para colarle una puerta trasera. Fíjate cómo vuelve la primera forma: la falta de recursos es la puerta por la que entra el ataque.

## El eslabón que no tenías en el inventario

A la semana del parche, PHP2Shell ya se usaba para atacar **firewalls de Palo Alto**. Su interfaz web de gestión usa PHP: los atacantes entraban por ahí en los equipos que la tenían expuesta y lo encadenaban con un fallo del kernel de Linux para hacerse root. Cisco, Citrix, F5 o Siemens también han tenido que sacar parches para sus equipos.

![PHP escondido dentro de firewalls y otros appliances de red](./07-appliances-web.gif)

Así que la pregunta "¿usas PHP?" tiene trampa. Puedes no tener ni una línea de PHP y tenerlo en los dispositivos que protegen tu red, esperando a que el fabricante saque su propio parche.

## Práctica, saber qué tienes con Syft y Grype

Vamos con lo que puedes hacer tú. Usaremos dos herramientas de Anchore: **Syft**, que genera el **SBOM** (*Software Bill of Materials*, la lista de ingredientes de una imagen), y **Grype**, que busca vulnerabilidades en esa lista.

```bash
brew install syft grype   # o los binarios de sus repositorios en GitHub
grype db update
```

### La lista de ingredientes

```bash
syft --from registry php:8.1-fpm                                     # tabla en pantalla
syft --from registry php:8.1-fpm -o cyclonedx-json=sbom-81.cdx.json  # el inventario guardado
syft --from registry php:8.1-fpm | grep -i php
```

Salen cerca de 180 componentes en una imagen que no has elegido pieza a pieza. Y entre ellos `php-cli` y `php-fpm`, aunque PHP no viene de ningún paquete de Debian: se compila en el Dockerfile de la imagen oficial y Syft lo reconoce por el propio ejecutable. Ojo, no todos los escáneres lo ven; en mis pruebas Trivy solo listaba los paquetes de Debian. Cada escáner ve unas cosas, lo importante es saber qué no ve el tuyo.

> En macOS, `syft php:8.1-fpm` a secas (leyendo del Docker local) se me quedó colgado. Con `--from registry` tarda segundos, y desde un `docker save` exportado a `.tar` (`syft docker-archive:php81.tar`), menos todavía.

### Las vulnerabilidades, desde el inventario

```bash
grype sbom:sbom-81.cdx.json | grep -E 'NAME|php-'
```

Aparecen los dos CVE de PHP2Shell en `php-cli` y en `php-fpm`, marcados como **Critical** y con `(kev)`, es decir, en el catálogo de vulnerabilidades explotadas de la CISA. La columna *FIXED IN* solo trae otras ramas (8.2, 8.3, 8.4 y 8.5): para la 8.1 no hay versión arreglada.

Si repites lo mismo con `php:8.4-fpm`, no sale ningún CVE de PHP. Y aquí está la gracia del SBOM: lo guardas con cada release y, cuando salga el próximo PHP2Shell, la pregunta "¿lo tenemos en algún sitio?" se responde con un `grype sbom:` en segundos, sin volver a descargar ni reconstruir nada.

### Tus dependencias de Composer

```bash
syft dir:.    # lee composer.lock, transitivas incluidas
grype dir:.   # vulnerabilidades de esas dependencias, con su versión arreglada
```

Pides un paquete y salen nueve: las dependencias de tus dependencias, cada una un eslabón más. Desde Composer tienes también `composer audit`, y las versiones recientes ya bloquean por defecto la instalación de versiones con avisos de seguridad.

### Fijar la imagen base y reconstruir

```dockerfile
FROM php:8.4.27-fpm@sha256:<digest>
```

```bash
docker buildx imagetools inspect php:8.4.27-fpm | grep -m1 Digest   # sacar el digest
docker compose build --pull   # sin --pull, Docker reutiliza la base que tenía en caché
```

Fijar por versión y digest te dice exactamente qué despliegas, pero un digest fijo no se actualiza solo. Sin Renovate o Dependabot detrás, es congelar las vulnerabilidades.

### El escáner también es un eslabón

En marzo de 2026 comprometieron Trivy y reescribieron casi todas las etiquetas de su GitHub Action: quien la usaba por etiqueta ejecutó malware sin cambiar ni una línea. Así que la Action del escáner, por **SHA completo** del commit:

```yaml
- uses: anchore/scan-action@27805bf3b4e84b4a5c980df22ed233c00390a439  # v7.4.2
  with:
    image: mi-app:${{ github.sha }}
    severity-cutoff: critical
    only-fixed: true
    fail-build: true
```

```bash
# La línea con ^{} es el commit; la otra es el objeto de la etiqueta anotada y no sirve
git ls-remote https://github.com/anchore/scan-action.git 'refs/tags/v7.4.2*'
```

Si quieres ir más a fondo con SBOM, firma de imágenes y análisis de dependencias, lo tienes en el curso de DevSecOps:

- [Qué es un SBOM, generarlo con Syft y firmar la imagen con Cosign](/docs/cursos/devsecops/sbom_y_firma_de_imagenes_inventario_con_syft_y_firma_con_cosign)
- [Análisis de dependencias vulnerables (SCA) con Trivy, Dependabot y Renovate](/docs/cursos/devsecops/analisis_de_dependencias_vulnerables_sca_con_trivy_dependabot_y_renovate)
- [Escanear imágenes de contenedor con Trivy](/docs/cursos/devsecops/escanear_imagenes_de_contenedor_con_trivy_cves_severidades_y_gates)

## Quién paga todo esto

¿Qué pasaría si el software libre desapareciera mañana? Un estudio de Harvard calculó que a las empresas les costaría unos **8,8 billones de dólares** volver a escribirlo. Y casi todo ese valor sale de muy poca gente: el 5 % de los desarrolladores genera más del 90 %.

![La balanza entre el valor del software libre y lo que se invierte en mantenerlo](./09-funding-web.gif)

En el otro lado de la balanza, la PHP Foundation, la que paga a quienes arreglan fallos como este, se mueve con unos setecientos mil dólares al año. La de Python, con unos cinco millones. Y Alemania, de los pocos países que pone dinero público en esto, unos diecisiete millones de euros al año. Aunque la cifra de Harvard estuviera inflada diez veces, la balanza seguiría igual de descompensada.

## Conclusiones

Después de seguir este parche de punta a punta, lo que más me ha llamado la atención no es el fallo en sí, sino lo poca gente que hay detrás de cada eslabón: dos empaquetadores, dos personas y un bot en Docker Hub, una docena pagada en el núcleo. Si trabajas con contenedores, la parte que más depende de ti es saber qué llevas dentro y reconstruir cuando toca; un SBOM guardado y un `grype` en el pipeline te ahorran muchas horas el día que salga el siguiente.

La otra parte también está en nuestra mano. Si en tu empresa facturáis con PHP, con Debian o con cualquier pieza de esta cadena, tratad de contribuir a los proyectos de los que dependéis, ya sea con dinero o con código. Por ejemplo, patrocinando a [Ondřej Surý](https://github.com/sponsors/oerdnj) o a la [PHP Foundation](https://opencollective.com/phpfoundation).

¿Sabías de dónde venía el PHP, el Python o el Node de tus contenedores? Y si os interesa un laboratorio más completo, con la cadena entera, SBOM, firma y verificación metidos en un pipeline, decídmelo en los comentarios del vídeo.

## Fuentes

- [PHP Foundation sobre el parche de PHP2Shell](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/)
- [La historia de Ondřej Surý y PHP2Shell (HeroDevs)](https://www.herodevs.com/blog-posts/the-php2shell-story-the-manwho-keeps-php-running)
- [La disputa del embargo con Chainguard (The New Stack)](https://thenewstack.io/php2shell-chainguard-embargo-dispute/)
- [LiteLLM comprometido en PyPI y Docker (Datadog Security Labs)](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-docker)
- [Paquetes laravel-lang secuestrados (BleepingComputer)](https://bleepingcomputer.com/news/security/laravel-lang-packages-hijacked-to-deploy-credential-stealing-malware)
- [PHP2Shell en firewalls (CSA de Singapur)](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-157/)
- [xkcd 2347, Dependency](https://xkcd.com/2347/)
