# El pipeline

El pipeline está dividido en tres workflows de GitHub Actions:

| Workflow | Cuándo corre | Para qué |
|---|---|---|
| `ci.yml` | En cada push a una rama distinta de `main` y en cada Pull Request hacia `main` | Integración continua: calidad, arquitectura y seguridad |
| `cd.yml` | En cada push a `main`, en cada tag `vX.Y.Z` y manualmente (*Run workflow*) | Vuelve a correr el CI, publica, firma, despliega, verifica y revierte |
| `dora.yml` | Cada lunes o manualmente | Calcula las métricas DORA a partir del historial de `cd.yml` |

```mermaid
flowchart LR
    pr["Push a rama / PR"] --> ci
    main["Push a main / tag vX.Y.Z"] --> ci
    subgraph ci["ci.yml"]
        build["Build, pruebas, cobertura y arquitectura"]
        sast["SAST (CodeQL)"]
        sca["SCA (Trivy)"]
        sec["Secretos (Gitleaks)"]
        img["Imagen Docker y escaneo (Trivy)"]
        build --> img
    end
    ci -->|"solo main o tag"| pub["Publicar en GHCR + SBOM + firma"]
    pub --> dep["Desplegar y verificar (runner dyas)"]
    dep -->|"si falla"| rb["Reversión automática"]
```

## Jobs de `ci.yml`

| Job | Qué hace, en nuestras palabras |
|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compila con Maven, ejecuta las reglas de ArchUnit, las pruebas unitarias y las de integración (Testcontainers con un PostgreSQL real), y mide con JaCoCo la cobertura del paquete `dominio`. Si algo falla o la cobertura baja de 80 %, el job queda en rojo. |
| **SAST (CodeQL)** | Analiza el código fuente buscando patrones inseguros (inyecciones, CSRF desactivado, etc.). El script `umbral-sast.sh` detiene el pipeline si hay un hallazgo con severidad ≥ 7.0 que no esté registrado y justificado en `docs/seguridad.md`. |
| **SCA (dependencias con Trivy)** | Revisa las librerías declaradas en `pom.xml` contra bases de vulnerabilidades conocidas (CVE). Falla si alguna dependencia tiene una vulnerabilidad HIGH o CRITICAL que ya tenga versión corregida. |
| **Secretos (Gitleaks)** | Busca contraseñas, llaves y tokens en **todo el historial** de git (`fetch-depth: 0`), no solo en los archivos actuales. Un solo secreto basta para fallar. |
| **Imagen Docker y escaneo (Trivy)** | Valida el `docker-compose.yml`, construye la imagen y la escanea con Trivy (sistema operativo base más el `.jar`). Falla con vulnerabilidades CRITICAL con corrección. También genera el SBOM. Depende del build. |

## Jobs de `cd.yml`

| Job | Qué hace |
|---|---|
| **CI** | Llama a `ci.yml` completo. Nada se publica si el CI no está en verde. |
| **Publicar la imagen en GHCR** | Construye la imagen, la vuelve a escanear y la publica con dos etiquetas: la versión del `pom.xml` (por ejemplo `1.0.1`) y `sha-<commit>`. Luego **firma el digest** con cosign (firma sin llaves de Sigstore, con la identidad OIDC del workflow) y le adjunta el SBOM. Es el único job con permiso de escritura en el registro. |
| **Desplegar y verificar** | Corre en nuestro **runner autohospedado** (`self-hosted, linux, dyas`) dentro del environment `produccion`. Verifica la firma de la imagen, la despliega **por digest** con Docker Compose, ejecuta la prueba de humo (`smoke-test.sh`) y la prueba de carga del SLO con k6 (`slo.sh`). Si alguno falla, ejecuta la **reversión automática** a la versión anterior. |
| **Reversión manual** | Solo con *Run workflow*. Recibe el tag de una imagen, lo valida, verifica su firma y la vuelve a desplegar con su prueba de humo. |

Los jobs del runner solo corren si la variable del repositorio `DESPLIEGUE` vale `activo`. Además, `concurrency` garantiza un solo despliegue a la vez.

## Umbrales (quality gates)

| Etapa | Detiene el pipeline cuando... |
|---|---|
| Construcción | No compila |
| Arquitectura | Se viola una de las 4 reglas de `ArquitecturaTest` |
| Pruebas unitarias | Falla una prueba o la cobertura del `dominio` es < **80 %** |
| Pruebas de integración | Falla una prueba |
| SAST | Hay un hallazgo con severidad **≥ 7.0** sin tratar |
| SCA | Hay una dependencia con vulnerabilidad **HIGH o CRITICAL con corrección** |
| Secretos | Hay **un** secreto en cualquier commit |
| Imagen | Hay una vulnerabilidad **CRITICAL con corrección** |
| Firma | La imagen no fue firmada por `cd.yml` de este repositorio desde `main` o un tag `vX.Y.Z` |
| Despliegue | El contenedor no queda sano, falla la prueba de humo, o en la carga el **p95 ≥ 500 ms** o los **errores ≥ 1 %** |

Los umbrales viven en el código (`pom.xml`, `perf/slo.js`, `scripts/`), no en la configuración de GitHub. Así el resultado es el mismo en la máquina de cada integrante y en el pipeline.

## Protección de `main`

Creamos el ruleset **`proteger-main`**. Exige Pull Request, **una aprobación** y los **cinco checks del CI** como obligatorios. Nadie puede fusionar a `main` un cambio que no pase todos los controles.

![Ruleset proteger-main activo](images/ruleset-proteger-main.png)

Un Pull Request sano, con todos los checks requeridos en verde y el botón de fusión habilitado:

![Pull Request con todos los checks en verde](images/pr-checks-verdes.png)

Ejecución completa de `cd.yml` en verde, desde el CI hasta **Desplegar y verificar**:

![CD completo en verde](images/cd-verde-main.png)
