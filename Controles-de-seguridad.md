# Controles de seguridad

El pipeline tiene cuatro *quality gates* de seguridad. Para demostrar que **detienen** el pipeline, y no solo reportan, hicimos un Pull Request por cada uno introduciendo un problema a propósito. Todos quedaron **bloqueados** y los **cerramos sin fusionar**.

| Ejercicio | Rama | Control que lo detuvo | Resultado |
|---|---|---|---|
| 1. Dependencia vulnerable | `ejercicio1-sca` | SCA (Trivy) e Imagen (Trivy) | ❌ Bloqueado |
| 2. Llave en la configuración | `ejercicio2-secretos` | Secretos (Gitleaks) | ❌ Bloqueado |
| 3. Regla de arquitectura rota | `ejercicio3-arquitectura` | Build / ArchUnit | ❌ Bloqueado ([ver detalle](Arquitectura-verificada)) |
| 4. Hallazgo de SAST sin tratar | `ejercicio4-sast` | SAST (CodeQL) | ❌ Bloqueado |

Cada check aparece dos veces en los PR, `(push)` y `(pull_request)`, porque el CI corre por el push a la rama y por el Pull Request.

---

## Ejercicio 1: dependencia con una vulnerabilidad conocida (SCA)

Agregamos al `pom.xml` la librería `commons-text` en la versión **1.9**:

![Cambio en pom.xml](images/ej1-diff-pom.png)

Trivy la detectó con la vulnerabilidad **CVE-2022-42889** ("Text4Shell"), severidad **CRITICAL**, corregida en la versión 1.10.0. Permite ejecución remota de código mediante interpolación de variables. Lo comprobamos también en local con `scripts/sca.sh`:

![Trivy encuentra CVE-2022-42889](images/ej1-trivy-cve.png)

En el Pull Request fallaron **SCA** e **Imagen Docker y escaneo**. El segundo falla porque la librería vulnerable quedó empaquetada dentro del `app.jar` de la imagen. El botón de fusión quedó deshabilitado:

![Ejercicio 1: PR bloqueado por SCA e Imagen](images/ej1-pr-bloqueado.png)

**Cómo se corrige:** subir a `commons-text` 1.10.0 o superior, o quitar la dependencia si no se usa.

---

## Ejercicio 2: una llave en un archivo de configuración (secretos)

Agregamos a `application.properties` una línea `notificaciones.api-key=<32 caracteres>`. La llave era **inventada**, generada con `openssl rand -hex 16`. Gitleaks la detectó con la regla `generic-api-key`:

![Ejercicio 2: PR bloqueado por Gitleaks](images/ej2-pr-bloqueado.png)

Después **borramos la línea en otro commit**. Gitleaks **siguió fallando**, porque revisa todo el historial del PR y el primer commit todavía contiene la llave:

![Ejercicio 2: Gitleaks sigue fallando después de borrar la línea](images/ej2-sigue-fallando.png)

**Lección:** si un secreto real llega a un commit, borrarlo no basta. Hay que **rotarlo** (invalidarlo en el proveedor y generar uno nuevo) y, si es necesario, reescribir el historial. Por eso los secretos del proyecto viven en **GitHub Secrets** del environment `produccion` y nunca en el código.

---

## Ejercicio 3: regla de arquitectura rota

Detallado en [Arquitectura verificada](Arquitectura-verificada). ArchUnit detectó que el dominio dependía de `org.springframework.util.StringUtils`.

---

## Ejercicio 4: un hallazgo de SAST sin tratar

CodeQL reporta el hallazgo **H-01**: `java/spring-disabled-csrf-protection`, severidad **8.8**, en `SeguridadConfig.java`, porque la protección CSRF está desactivada. Es un riesgo aceptado y justificado en `docs/seguridad.md`: la API es *stateless*, usa HTTP Basic y solo acepta `application/json`. Está registrado como excepción en `.github/codeql/excepciones-sast.txt`.

En la rama `ejercicio4-sast` **borramos esa excepción**. El quality gate de SAST encontró el hallazgo como `[PENDIENTE]` y detuvo el pipeline:

![Ejercicio 4: log del quality gate de SAST](images/ej4-sast-log.png)

![Ejercicio 4: job SAST en rojo](images/ej4-sast-rojo.png)

**Lección:** una excepción solo es válida si el hallazgo está registrado con su justificación. Quitar el registro sin corregir el código deja el pipeline en rojo, así que no se puede "silenciar" un hallazgo sin dejar rastro.

---

## Dependabot

Dependabot está activo en **Settings → Code security** (alertas y actualizaciones de seguridad). Complementa al SCA: Trivy **bloquea** el cambio en el pipeline y Dependabot **propone** automáticamente los PR de actualización de dependencias e imágenes base.
